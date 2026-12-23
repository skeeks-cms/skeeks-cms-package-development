# Background jobs

`skeeks/cms-job` owns universal background jobs: the queue, run history,
progress, artifacts and the worker.

**Verification status.** Verified against `yiisoft/yii2-queue` 2.3.8 installed
through Composer, MariaDB 10.5 and PHP 8.2: the domain layer plus the transport
integration, lane routing, transactional enqueue, isolation, two parallel
workers on one lane and graceful shutdown.

`tests/job-recovery-regression.php` also exercises real Symfony `Process`
timeouts before and after claim, crash redelivery, parent-issued attempt tokens,
isolated worker limits and switching isolation off. Redis/AMQP drivers remain
unverified; delayed crash redelivery currently requires the DB driver.

## Package boundary

The composition packages `cms-basic` and `cms-basic-shop` require
`skeeks/cms-job: ^1.0 || dev-master`. Keep this installation dependency out of
the CMS core, since cms-job itself requires cms. Installing the composition
package does not provision workers; deployments must still arrange consumers
and migrations, and satisfy cms-job's PHP requirement.

Scheduling is only one trigger among manual, API, event and child runs, so the
job core must not live inside `skeeks/cms-agent`; the dependency runs the other
way. `cms-agent` stays a scheduler that pushes jobs.

Domain packages register job types and implement handlers. They must not build
their own queue table, claim loop, backoff or stale-lock sweeper. A
domain-local queue is the failure mode this package exists to remove: the
pattern gets reimplemented per subsystem, each copy without history, progress
or an interface.

Hosting monitoring and lifecycle execution, deployment guards and project-owned
notification routing are documented in cms-hosting/MONITORING-LIFECYCLE-JOBS.md;
scheduled publication progress is documented in cms-hosting/SCHEDULED-JOBS.md.
Keep progress of publishing child runs distinct from their remote completion.

The core depends only on `skeeks/cms` and `skeeks/cms-backend`. It must not
reference a consumer package; a run records its trigger as free-form
`trigger_ref` (`cms_agent:72`) rather than a foreign key, precisely so the core
does not depend on the scheduler.

## Lane ownership

Lane ownership: cms-job registers only `default` and `maintenance`. Consumer
packages register their lanes in `components.jobQueueFactory.queues` together
with real types in `jobRegistry.types`; project configuration can override
them. Do not register speculative domain lanes in the core or empty integrations
in consumers. Workers are deployed explicitly, never started by registration.
Per-type timeout and leaseSeconds determine message TTR; lane TTR is not a
universal execution limit. Regression fixture lanes must stay in test config.

## Migrating an existing domain queue

Publish domain operations directly through cms-job and include the input needed
by the handler in the payload. Keep execution state, active deduplication,
progress and retries on the common job contract instead of maintaining a second
domain queue or mirroring terminal status into it.

Before retiring an existing queue, stop producers and drain consumers. Guard
unfinished work before DDL, preserve required history and leave applied
migrations unchanged. Test fresh installation and upgrade separately. The
owning domain package documents its lane names, retirement migration, external
I/O checks and production cutover.

## Active record base class for high-write tables

Models written on every progress update must extend `yii\db\ActiveRecord`
directly, not `skeeks\cms\base\ActiveRecord`. The shared base attaches:

- `HasTableCache`, which invalidates a cache tag on every save — for a job
  reporting progress roughly once per second per running job that is constant
  cache churn;
- `BlameableBehavior` without `preserveNonEmptyValues`, which overwrites
  `created_by` from the current session; an initiator that must be assigned
  explicitly, including from console, cannot survive it.

Attach `TimestampBehavior` explicitly instead. The same reasoning applies to any
future high-frequency or explicitly-attributed table.

## `save(false)` and default values

A `default` validator never runs under `save(false)`. Infrastructure rows that
are written with validation skipped — job events, artifacts, log-like records —
must obtain `created_at` from `TimestampBehavior`, not from
`[['created_at'], 'default', 'value' => ...]`. This fails at insert time with
`Field 'created_at' doesn't have a default value`, not at review time.

## MySQL/MariaDB constraints that shape the schema

- **No partial unique indexes.** Uniqueness among unfinished rows is expressed
  with a second column that mirrors the key while the row is active and is set
  to `NULL` on completion; `NULL` does not collide in a unique index. The job
  core uses `dedup_key` plus `dedup_active` this way.
- **MariaDB 10.5 has no `SKIP LOCKED`** (added in 10.6). Claiming a run is an
  `UPDATE ... WHERE id = :id AND status = 'queued'` with an affected-rows check:
  the winner is whoever changed the row. Note this covers claiming the *run*;
  reserving a transport *message* is the driver's job, and `yii\queue\db\Queue`
  does it under a `mutex` component, which SkeekS CMS did not previously
  configure. See the fencing section for why a zero affected-rows result is
  ambiguous.
- Index string keys at 190 characters so they fit a `utf8mb4` index.

## Concurrency contracts

- **Mutual exclusion belongs to the data, not to the schedule row.** A boolean
  such as `is_running` on a scheduler row only protects that row from itself;
  a full and an incremental job over the same supplier are different rows over
  the same data. Use a `resource_key` derived from the entity.
- Related native operations may share one installation-level resource lock while
  keeping a distinct dedup key per operation. This serializes different catalog
  updates without discarding one as a duplicate of another; a repeat of the same
  operation still uses skip. Scope keys to the data rather than multiplying jobs
  by historical site fields when an installation operates as one site.
- **A mass periodic publisher must give way to people on a shared lane.** The DB
  transport reserves by `priority`, then id (smaller first), and every push
  defaults to 100. A sweep that publishes one job per object passes a larger
  number (`'priority' => 200`); actions keep the default. Priority alone is not
  enough when a person can request the same job: a pending sweep run absorbs the
  request through the common dedup key and keeps its place at the end. Give the
  urgent push its own `dedupKey` option, keep the common `resourceKey`, and let
  the sweep skip an object with an active urgent run. A running job is never
  interrupted, and long actions still hold a one-worker lane. Example:
  `SiteQueuePolicyService` and `tests/site-queue-priority-db.php` in cms-hosting.
- Resource locks live in their own table keyed by `resource_key`, acquired with
  `INSERT`. The primary key makes the acquisition atomic; a read-then-write
  check would race.
- **Overlap policy is mandatory per type**, not optional. Without `skip` as the
  scheduler default, a short-interval job accumulates dozens of pending copies
  while a long one holds the resource, then runs them all pointlessly. A
  skipped push must be recorded on the active run, otherwise the job silently
  appears not to run at all.
- **Never retry what is not declared idempotent.** An unknown `Throwable` is
  classified as permanent unless the type sets `idempotent = true`, and an
  expired lease times the run out instead of requeueing it: the worker may have
  died after the external call succeeded.
- **Distributed deletion is a state machine, not one `DELETE`.** Delete each
  external replica idempotently, retain the local row while any replica still
  serves the object, and let the domain retry only the missing cleanup. A
  successful primary deletion is not proof that secondaries stopped serving.

## Business result is not the process exit code

A run that processed every item but failed on some of them is
`succeeded_with_warnings`, decided from reporter counters after the handler
returns. Handlers do not set the final status. Swallowing per-item errors and
exiting zero is the defect this replaces.

Per-item errors go to a streamed CSV artifact through
`JobReporterInterface::itemError()`, never to the event table and never to a
dedicated errors table: at import scale that table would outgrow everything
else and be read once.

The cms-export adapter exposes `ExportResult::itemSkipped($id, $reason)` for
expected exclusions such as missing required offer data. `ExportJobResult`
increments skipped and processed counts and records a warning with the product
ID and reason. Do not count an excluded product as successful or hide it by
zeroing errors; unexpected failures still use `itemFinished($id, $error)`.
Deploy the base result and job adapter together with consumers of this method.

## Progress writes must be buffered

A handler may call `advance()` per item. The reporter buffers counters and
issues one `UPDATE` at most once per second, and that same statement extends
the lease — there is no separate heartbeat. Without buffering a 20k-item import
becomes 20k updates of a single row that the UI is simultaneously polling.

Cancellation is cooperative and re-read on the same throttle, not on every
check.

## Reducing load is not the same as slowing down

Throttling (`chunkDelayMs`, `dutyCycle`, `allowedWindow`) lowers the peak but
not the total work. Real reduction comes from the chunk being a first-class
unit: preload lookups once per chunk and open one transaction per chunk instead
of per item. A per-item transaction with per-item lookups is what makes large
imports expensive, and no amount of pacing fixes it.

`ChunkedJobHandler` owns the loop, cursor, throttling, window, cancellation and
self-requeue; a handler implements only `loadChunk`, `processChunk` and
`nextCursor`. Saving the cursor and restarting the process is the intended way
to survive memory growth on large runs, rather than fighting the ActiveRecord
identity map.

The same requeue shares a resource fairly. A long run that holds the
`resource_key` of routine short jobs (a backfill over the mailbox that the
receive job also locks) must not keep it for hours: save the cursor and call
`JobContext::requestRequeue($delay)` after a time slice. The runner releases
the resource lock on requeue, so the short job claims it in the pause; the long
run returns later without spending an attempt. Verified consumer:
`cms-communication` `MailHistoryJobHandler` (two-minute slices, the receive job
`comm.mail.poll` ran between them on the stand).

`requestRequeue()` works by throwing `JobRequeueException`. A cursor handler that
wraps its loop in `catch (\Throwable)` (to clean up and store a reason) must rethrow
that exception first, otherwise every sleep becomes a failure. Verified 2026-12-16
(`cms-hosting` `QuickSiteCertificateJobHandler`, a job that sleeps between polls
of another system for up to hours).

`JobException` subclasses take `($message, $errorCode = null, $code = 0,
$previous = null)`: the previous exception is the fourth argument. Passing it
third (`new JobPermanentException($text, 0, $e)`) raises a `TypeError`, and the
run's error becomes that type error instead of the readable text. Verified
2026-12-16 in `cms-job` and on the stand.

## A user action on an external system: asked-for state plus a coalescing job

When an employee changes something that lives on an external server (move a
letter in the mailbox, set its flag), the web request must not do the I/O and
the screen must not wait for it. Verified pattern (`cms-communication`
`MailboxActions` / `MailServerSync`, job `comm.mail.apply`):

- the request validates the right and writes the *asked-for* state next to
  the confirmed one (`target_role` beside `folder_role`); every list and
  card reads `COALESCE(asked, confirmed)`, so the result shows at once.
  Asking for the confirmed value again cancels a request not done yet;
- it pushes one job per external resource with the same `resourceKey` as the
  receive job of that resource and `overlapPolicy = coalesce`: a running job
  keeps one waiting run beside it. The job reads all asked-for rows when it
  runs, never a list from the payload, so requests made during a run are not
  lost and payloads stay small (thousands of rows per request are fine);
- on success the job writes the new confirmed state from the server's answer
  and clears the request; on refusal it clears the request, keeps the
  confirmed state and stores the reason on the row, and notifies the asking
  employee (`CmsWebNotify`). Nothing is retried blindly: before acting the job
  checks the object is still where the confirmed state says;
- the periodic receive job of the same resource applies leftover requests
  first, as a safety net.

`visibility = transient` deletes a successful run row: check the effect on the
data, not the run history, when verifying such jobs.

## A job that waits by publishing its next check

To wait for an external state (a registrar activating a domain) without a
scheduler entry, the job checks once and, when not ready, pushes its own type
again with `delay` and `attempt + 1`, up to a bound; then it records the
timeout on the domain row and notifies. Verified in `CmsJobComponent::push()`
(23.11.2026): with `overlapPolicy` `skip`/`coalesce` a push whose `dedup_key`
equals that of an active run returns `null`, and the run that publishes is
itself still active. Put the attempt into the dedup key
(`'…finish:'.$id.':'.$attempt`), keep the `resourceKey` per object so two
checks never run at once, and make the completion conditional on the domain
state so a manual "check now" and a scheduled check can both arrive. Mark such a
read-only waiter `visibility = transient`. Domain example:
`cms-hosting/DOMAIN-REGISTRY.md` («Регистрация менеджером»).

## Observing external work with its own lease

When a job hands a long operation to another service that reports progress back
by callbacks (an agent executor working up to hours), do not hold the HTTP
connection for the whole operation. Verified 19.12.2026 (`cms-ai-service`
`RunJobHandler`/`RunBridge`, `skeeks-ai-runner`; tests `run-observer-stand.php`,
`executor-scenarios.mjs`):

- the handler writes a fresh random lease on the domain row *before* posting
  (the remote side may call back before the post returns), posts, and the
  remote side answers "accepted" at once; then the handler calls
  `requestRequeue($pause)` — no worker is held, no attempt is spent;
- callbacks are authorized by the domain row's lease, never by the job's
  `execution_token`: the job is `queued` between observations and gets a new
  token on every claim. Every accepted callback renews a contact time on the row;
- each observation reads the row: finished — return (the job ends); a stop or
  a deadline the remote side ignored — close the row itself; contact stale —
  ask the remote side about this lease and, when it lost the work, rotate the
  lease (the old one is refused from then on) and post again, with a bound on
  deliveries; unreachable for long — close with a reason. The remote side must
  stop by itself without contact for a shorter time than the observer's stale
  limit, so a redelivery never runs beside a still-writing old one;
- a write that must happen once stays behind a claim recorded on the row
  (`agentClaimWrite`): a redelivery that finds it claimed without a result asks
  a person to check instead of repeating;
- unreachable at the first post: transient attempts, and the last attempt closes
  the row with a readable message before failing the job; busy (429/503): requeue
  without spending attempts, up to a bound.

## Legacy console commands

`ConsoleCommandJobHandler` gives history, separated stdout/stderr, exit code
and working cancellation to existing console commands without editing them.
Fine-grained progress is impossible here — the command knows nothing about the
reporter — so it appears only in rewritten handlers.

Three rules that must not be relaxed:

- **Build the command as an array and run it without a shell.** The historical
  agent runner concatenated a free-text database field into `system()`, which
  makes shell metacharacters in an argument executable. Array-form `proc_open`
  removes the shell entirely; the route and every argument are additionally
  validated by pattern, and an allowlist restricts routes where the pusher is
  not necessarily an administrator.
- **Extend the lease while the child runs.** A command running for hours would
  otherwise look abandoned and be reaped.
- **A zero exit code with non-empty stderr is a warning, not a clean success.**
  Legacy commands print per-item failures to stderr and still exit zero; the
  run is marked `succeeded_with_warnings` so it does not look flawless.

Cancellation sends `SIGTERM` to the child and escalates to `SIGKILL` after a
grace period. Marking a row cancelled without signalling the process — the
previous behaviour — leaves the work running.

## Scheduler bridge

A `cms_agent` row with `job_type` pushes a job and returns immediately instead
of running anything; `is_running` is not used on that path. The push carries
`triggerType = schedule`, `triggerRef = cms_agent:{id}`, a dedup key of
`cms_agent:{id}` and `overlapPolicy = skip`, which is what actually prevents a
short-interval agent from stacking up behind a long-running one.

Keep the columns optional. Legacy command-only schedules work without cms-job,
but a schedule with a job type must fail closed if the runtime or type is
missing; never fall back to executing its name as a console command.
The scheduler has no hard Composer dependency on cms-job.

OS-level staggering of the scheduler entry point is infrastructure policy,
separate from application due dates and job delivery. Keep shell delays and OS
locks outside stored schedule commands: changing a command's identity to add a
delay can make the management UI create another scheduler. Hosting owns the
generated cron wrapper and safe installation; cms-agent retains due-date
calculation, and cms-job retains reservations, recovery and execution. The
verified hosting mechanism is documented in
[cms-hosting/CRON-SCHEDULES.md](../../cms-hosting/CRON-SCHEDULES.md).

An OS scheduler-entry lock and job overlap protection solve different problems.
A job-based scheduler can still block in bootstrap or database publication before
returning. Hosting may serialize the whole foreground scheduler invocation before
PHP starts; detached background work must not inherit that entry lock.
When staggering starts, acquire the execution lock after the delay: a prior
scheduler may finish during that delay, so checking at the minute boundary
would incorrectly skip a non-overlapping scheduled start. Keep job
deduplication/resource locks in cms-job, and do not imply that this OS wrapper
also guards direct manual CLI calls. The hosting document above owns wrapper,
capability checks, migration and runtime acceptance details.

Native system schedules are registered in `CmsAgentComponent::$jobs`, keyed by
a stable code, with `jobType`, `jobPayload`, `interval` and `name`. They have no
command and synchronize as `job:<code>` in cms_agent. Synchronization is
transactional and scoped to the current CMS site. Existing commands and their
jobType bridge remain supported. No second schedule table is introduced.

`CmsAgentComponent::getScheduleChanges()` is the read-only configuration diff
used by both the admin load-button count and `loadAgents()`. It returns create and update groups; the legacy delete group stays empty; execution recalculates the diff in
its transaction. Compare only configuration-owned fields, preserve activation
and execution dates/flags, and ignore JSON formatting/object-key order while
preserving payload value types. An entirely empty configuration retains the
legacy no-op behavior. Hide the load button when every group is empty; never infer deletion permission from a missing configuration entry.

The standard admin form exposes executionMode, registered job_type and a JSON
object payload. Lane selection belongs to the type definition. Server-side
validation checks registry membership, job permission and system-field
immutability; the config loader uses its explicit trusted scenario. Existing
broken schedules can be disabled with their routing/payload unchanged, but
cannot be reactivated while invalid. Manual push leaves schedule dates intact
and shares the scheduled push's deduplication key and skip policy.

For domain operations with saved configurations, register a
`CmsAgentComponent::$jobTargets` provider keyed by job type. The consumer
implements `JobTargetProviderInterface`: label/items for the current site,
selected(payload) for editing, and payload(id, siteId) for server-side
resolution. The standard schedule form displays a searchable target choice
and hides JSON for those types. `CmsAgentModel::validateJobTarget` rebuilds the
payload from the selected object; hidden inputs are not an authorization
boundary. Keep domain queries in the consumer, not in cms-agent or cms-job.
Types without a provider retain the JSON form. Preserve unchanged system
payloads and the ability to disable an invalid schedule. The reference consumer
is cms-export; deploy the provider contract and consumer together (cms-agent
3.3 / cms-export 1.1 release line). Queue publication stays asynchronous even
when invoked from a retained legacy CLI route; use supported trigger values
such as `manual`, not a new ad-hoc `console` value.

`CmsAgentComponent::$onHitsEnabled` runs the whole scheduler synchronously from
a web request. Leave the default alone for compatibility, but any project with
a cron or worker container should set it to `false`.

### Upgrading a command schedule in place

For existing package-owned command schedules, keep the original route key in
commands and add jobType/jobPayload. CmsAgentModel resolves this bridge both
from a raw config array and from an instantiated CmsAgent. Existing rows without
stored job_type switch immediately, without loading schedules or modifying
IDs, dates, activation or intervals. An explicit stored job_type still wins.
Moving the same route to jobs under a new job: key instead makes the loader
delete/recreate the system schedule and loses that identity.

Job permissions must name an existing RBAC permission, not an assumed controller
route. For admin-only maintenance in the scheduler, use the same stable
CmsManager::PERMISSION_ROLE_ADMIN_ACCESS contract as the scheduler controller.
A route string absent from authManager hides the button and rejects both status
and manual push, even if that route appears in a package's old role config.
Verify the permission exists and the intended role inherits it at rollout.

The domain package owns its registry type, permission, allowed console route,
resource and deduplication keys, and declares compatible cms-agent/cms-job
dependencies. For a command operating on installation-wide tables, use a shared
key rather than a site or schedule ID. A console command must return nonzero
on failure; a caught exception printed to stdout otherwise produces a false
successful job. Keep backup files private, separate from diagnostic artifacts.

cms-agent/tests/package-command-bridge-smoke.php accepts a package common config
and verifies the bridge, fresh-site registration, preserved schedule state,
route allowlist, cross-site deduplication and missing-runtime rejection on
SQLite in memory. Domain rollout and retention behavior belong in the owning
package's documentation.

### Native handlers retaining legacy schedules

A package may keep a historical commands route key as schedule identity while
binding jobType to a native handler with empty payload. This is only scheduler
compatibility; it does not require ConsoleCommandJobHandler or running a console
route. Keep the type name and accept old harmless payloads during cutover so
already queued run IDs remain executable. Install new classes before the new
registry config and restart consumers; do not rewrite run history.

For direct-file deployment, account for the deployment process umask: mkdir
with mode 0755 under umask 0077 still creates an unreadable 0700 directory.
Explicitly set application source-directory permissions and verify handler
instantiation plus service/SQL readability as the actual application user,
not root, before accepting the rollout.

Extract a domain service shared by the native handler and retained CLI entry
point. Native handlers report actual work through JobReporterInterface and
propagate errors/cancellation. For long streaming work, callbacks must renew
the lease during execution, not only at the beginning and end.

The worker's already instantiated CMS component may hold settings for another
site. When a domain uses site-specific component settings, clone it, restore
callAttributes, set cmsSite from JobContext and clear cmsUser, then apply
getSettings(false). This preserves project defaults while avoiding both stale
site overrides and mutation of shared worker state. Fail if a referenced run
site no longer exists. Do not confuse site-specific retention settings with
the data scope: an installation-wide cleanup still needs a shared lock.

## Administration

The agent index estimates scheduler freshness from all active schedules of the
current site, independently of grid filters and pagination. A next execution
strictly older than 60 seconds is a warning about possible cron failure, not
proof of missing server configuration. No active schedules or missing dates
must not imply healthy execution; timely dispatch does not prove worker health.
The agent grid consumes JobButton's `sx:job-status` event to apply existing
`sx-collection-item--danger`, `--warning` and `--success` classes (failed/timed
out, succeeded with warnings, succeeded). Queued/running/cancelled or absent
runs clear terminal colors. Keep the textual result and reuse backend palette
tokens instead of introducing scheduler-specific status CSS.

The section is labelled «Расписание»; package names and routes remain unchanged.
Its mode/result/current-state filters use `CmsAgentModel::isJobBased` (including
configured command bridges and `job:` markers), and the same active dedup key /
latest key-and-type run selection as JobButton's status endpoint. Active work
takes precedence over older results. Do not filter queued work through the
legacy `cms_agent.is_running` flag, infer success from schedule dates, or disclose
the state of a shared resource occupied by another site. Direct commands have
no recorded result. State filters distinguish running, queued, idle and
unavailable; idle is independent of schedule activation. A request-local batch
snapshot avoids loading full history or querying once per schedule. The separate
history tab continues to use exact trigger references as described below.

The scheduler's read-only `view` uses `BackendModelViewAction`; its `jobs` tab
uses `BackendGridModelRelatedAction` to reuse the job controller's standard
grid and filters. Always constrain that history by both the parent site's
`cms_site_id` and exact `trigger_ref = cms_agent:{id}`. Job type and resource
keys may be shared by other schedules and must not substitute for this link.
Keep the tab optional when cms-job is absent. Legacy direct command executions
have no job-run history; the empty state must explain that distinction.

`AdminCmsJobRunController` extends `BackendModelStandartController`. Four
details are easy to get wrong and were verified in a browser:

- **A model query class must extend `CmsActiveQuery`, not `yii\db\ActiveQuery`,
  whenever the table has `cms_site_id`.** `TBackendModelController::getModel()`
  calls `->cmsSite()` unconditionally in that case, and a plain query fatals.
  When overriding a `CmsActiveQuery` method, keep the parent signature —
  `active($state = true)` and `createdBy($user = null)` — or pick a different
  name. A job query means "unfinished" by `active()`, which is a different
  concept from the `is_active` column, so it is named `unfinished()` instead.
- **Filter fields are `SelectField` with `items`.** There is no
  `elementOptions`; the default `StringFilterField` rejects it and the page
  500s.
- **An integer timestamp column needs an explicit grid column.** The
  auto-column prints the raw value.
- **Do not hand-roll per-record action buttons in a custom card view.**
  Register them as controller model actions with `method`, `request` and
  `confirm`; the standard header renders them with access checks, POST and the
  Ajax runtime. A second set of buttons in the card body only duplicates them.

`StorageFile` exposes `src`, not `url`.

Poll progress from a small dedicated JSON action rather than reloading the
collection, and only while the run is unfinished.
JobButton accepts `primary => true` for the main action of a domain screen;
its default remains the standard secondary button for existing consumers.
JobButton keeps the standard backend `aria-busy` spinner while the reported
run status is `running`, not just during its polling request. Silent polls
must not flash a spinner for queued runs; completion or a failed status check
clears it so the status-retry control remains usable.
After a successful status response, JobButton emits a bubbling `sx:job-status`
DOM event with `detail.run` (including null when no run exists). Consumers may
refresh dependent UI after a newly completed run; compare the initial run id
and terminal state to avoid a reload loop when restoring finished history.
Domain status adapters must prefer a terminal run's `error_message` over its
last `progress_message`. An executor can fail before publishing a final result;
retaining the observer's progress text must not make that failure look active.
Status polling remains read-only; publishing an operation requires a separate
authorized mutation endpoint.

`progress_message` is limited to 255 characters. Domain handlers must keep the
stage summary within that bound and store complete remote diagnostics in the
result/error fields; a failed progress flush can otherwise strand a running row.

Availability checks that require external work enqueue through an authorized POST;
GET status stays read-only. A domain check and its mutation share the same resource
key. Cached check results require target identity, expiry and invalidation after
a newer mutation; failed checks never stand for an empty change set.

For remote operations observed through requeued jobs, local `queued` status may
mean a transport poll is waiting while the remote operation is still running.
For the shared list/card contract, domain handlers put
`_job_execution: {state: "running", observed_at: <Unix integer>}` into the
reported result only after observing real external execution. CmsJobRun's
`displayStatus` and `statusText` use JobDisplayStatus; they never alter the stored
status, claiming, retry, cancellation or technical status filters. The progress
DTO retains raw `status` and adds `displayStatus`/`label`. An observation older
than 120 seconds (or with invalid/future time) displays «Статус уточняется»;
terminal business status always wins. Initial queueing and arbitrary domain
result `status` fields do not imply execution. JobButton prefers displayStatus
over the legacy busy hint, including clearing its spinner for stale observations.
The scoped status DTO may set `busy: true` for an unfinished remote operation;
JobButton then retains its spinner through observer requeues. Terminal
`finished: true` always clears it.
Keep the remote stage in the scoped status DTO and do not reset a domain stepper
to its initial waiting state on every requeue. Derive elapsed time from a stable
operation/run timestamp; show percentages only when actual totals are known.

For local chunk continuations, a handler sets `_job_execution.state` to
`awaiting_continuation` immediately before requeueing a saved cursor. The shared
presentation shows «Ожидает продолжения» while raw status is `queued`; it does
not claim that a worker is currently executing. This waiting state needs no
freshness timestamp. A new claim shows `running`, terminal statuses win, and
initial queued jobs without this explicit marker keep «В очереди». Do not use
the remote `running` observation marker to hide local waiting between chunks.

## Private diagnostic log storage

`jobLogs` (`JobLogStorage`) owns disposable diagnostic files, not CMS uploads.
`JobReporter::addArtifact(TYPE_LOG|TYPE_ERROR_REPORT)` stores a relative `log_path`;
exports and source files remain CMS-storage artifacts. Error CSVs are streamed
in full (the console byte limit must not truncate CSV rows). Each continuation
owns a separate randomly named CSV fragment, including its download name; never
overwrite or append to another delivery's file. Both diagnostic types share
private downloads, retention and orphan/history cleanup. Existing CMS-storage
artifacts are not automatically migrated or deleted. SkeekS common config uses
`@root/console/runtime/cms-jobs/logs`, because web and console have different `@runtime`
aliases. A project override must point every worker, web app and cleanup process
at the same private persistent filesystem with compatible Unix users/groups.

Partition by queue / UTC year/month/day / `intdiv(runId,1000)` / random-suffixed
run filename. Attempt files must not overwrite each other. Console output is
bounded (default 5 MiB) without stopping pipe draining; register metadata before
execution so a killed worker leaves a discoverable log. Backend downloads check
administrative and job-type permission plus site scope, and send private/no-store
responses. Never expose the root through the web server.

The run card previews private logs inside the standard `PjaxLazyLoad` widget.
Read at most the final 256 KiB only in that PJAX request, using the same access,
site and expiry guard as downloads. Strip terminal controls and HTML-escape the
text; keep the preview scrollable (maximum height 320 px), explain truncation,
and retain full download and explicit refresh. Do not embed the entire file in
the initial card HTML or add a publicly accessible file URL.

After lazy rendering, `job-log-stream.js` reads `log-chunk` by artifact ID and
byte offset every three seconds. Initial/reset reads are bounded to 256 KiB,
incremental reads to 64 KiB; base64 keeps split UTF-8/ANSI sequences intact in
transit. The browser retains at most 256 KiB and uses textContent, not HTML.
Every request repeats download authorization/site/expiry checks. Drain remaining
chunks before stopping on a terminal run; abort on detach/pagehide, pause while
hidden, and preserve scroll unless the reader was already at the bottom.

`cms-job/worker/cleanup-logs` expires finished-run logs (default 14 days from
artifact creation), retains metadata, and removes old orphan files. Active runs
are protected. `cleanup` history removes referenced private logs before deleting
rows; direct/cascade deletions may leave orphans for the next log sweep. Existing
CMS-storage logs are neither migrated nor physically deleted by these commands.
Backup exclusions and periodic cleanup are deployment responsibilities.
The release harness verifies private paths, expiry, active-run protection,
orphan cleanup, download authorization and headers on a disposable database.

## Notifications

Job completion publishes a domain event; the core knows nothing about delivery
channels. In-cabinet notification of the result uses `CmsWebNotify` under the
rules in [backend-notifications.md](backend-notifications.md) — do not add a
second notification table or bell for jobs. External channels
(email, push, Telegram) belong to a delivery table in the notification package.

Technical messages such as a single email do not deserve a visible run. They
still need a queue row, so the core marks them `visibility = 'transient'` and
deletes the row on success, keeping it only on final failure.

## Calling another system's console commands

When a job drives a separate system through its console commands (over SSH,
in a container), keep three layers apart, as `cms-hosting` quick sites do
(`QUICK-SITES.md`, verified 2026-12-15):

- the transport only delivers argv and returns the exit code and output; it
  is an interface, chosen per target (a config map) so a stand or a test can
  use a throwaway node or an in-memory double;
- the exit code is printed by the wrapper on its own marker line after the
  command; no marker means the answer is lost — an unknown outcome, never a
  failure or a success;
- the client parses the other system's contract (one JSON document, `ok`,
  `error.code`, documented exit codes) into a typed refusal.

Repeat a lost call only when the other side's contract makes it repeatable
(an external id for create, idempotent enable/disable, "not found" after a
delete counts as done), once, inside the same operation; a second loss stops
the operation for a manual «Повторить». Arguments are escaped one by one and
carry no secrets; values with line breaks are refused.

A step machine over another system's console commands that sets DNS records
(`cms-hosting` wildcard certificate of the quick sites platform, verified
2026-12-16) follows the same layers, plus: the other side starts the long work in
the background and answers at once (start, "what records do you need", "records
set", "result and cleanup"), every command is repeatable, a second start while one
runs returns the running one, and the job adopts a request it finds already
running instead of starting another. Records the job set are tracked in the
cursor and removed on every exit path.

## Checking jobs on a production-copy stand

A local database copied from production lists real servers and real records.
Never run sweeping jobs there (lifecycle, sync, disk usage, cron refresh): they
reach every eligible record. To check a sweeping handler on one record,
register a test type at runtime with `Yii::$app->jobRegistry->add([...])`
whose handler subclasses the real one and narrows `query()` to that record,
push it and run it with `Yii::$app->jobRunner->execute($runId)`; run only the
runs of records the check created. Insert stand servers and their child rows
by SQL when model events would act on a server. Verified 2026-12-15
(`cms-hosting/tests/quick-sites-stand.php`).

Such a stand can reach real external services through the copied
configuration (a DNS API key in the environment, messenger channels of
notifications). For a check that writes to one: insert a separate test
record whose endpoint is a fake (a `php -S` router on a throwaway node), assert
the endpoint of the exact record the code will use before the first call and
stop otherwise; replace the notification sender of the service with an
in-memory one rather than notifying real users; run cursor jobs by calling
`jobRunner->execute()` in a loop, because a requeued run is skipped until its
`available_at`. Verified 2026-12-16 (`cms-hosting/tests/quick-sites-certificates-stand.php`).

Write the output of such a scenario to a file and read the file; never pipe it through
`head`. A closed pipe kills the scenario at its next line of output, before its `finally`
cleanup: the records it created and the settings it switched stay on the stand, and the
next scenario takes them for the initial state. Verified 2026-12-16 (a stand site and the
switched platform domain left behind by an interrupted run).

## Transport boundary

`skeeks/cms-job` owns the business layer; `yiisoft/yii2-queue` owns message
transport only. The split is enforced by keeping every `yii\queue\*` type
inside `src/transport/yii2queue/`. The domain sees two package-owned
interfaces, `JobPublisherInterface` and `JobConsumerInterface`, plus a
package-owned `WorkerOptions` and transport DTO.

Only the run id and an envelope version travel through the queue. Payload,
settings and handlers stay in `cms_job_run`. This is what makes a message
survive a code deploy: an old message always means the same thing — "execute
run N" — and the current code decides what that is from the current row.

`cli\Queue::run()` is internal API of the library and must stay inside the
consumer adapter. The public `cms-job/worker` command is a facade over
`JobConsumerInterface`; internal driver commands must never become part of the
SkeekS contract.

Swapping to `yiisoft/queue` later replaces the publisher, the consumer, the
envelope, the queue configuration and the transport migration, and the
transport integration test has to be rewritten against the new API. The
domain — models, registry, runner, reporter, handlers, locks, business retry,
admin UI, scheduler — must not change. Do not describe this as a three-class
swap.

## Persistent DB worker connection budget

For the complete channel/type/handler registration and enqueue examples, read
the active cms-job [README](https://github.com/skeeks-cms/cms-job/blob/master/README.md)
and [deployment guide](https://github.com/skeeks-cms/cms-job/blob/master/DEPLOYMENT.md).
Register `jobQueueFactory.queues` and `jobRegistry.types` in shared web/console
configuration. The domain package owns the channel, handler and type definition;
publish through `Yii::$app->jobs->push()`, never direct transport-table writes.
Do not copy the package's full tutorial here; keep its examples with its API.

Configuration is loaded at process start, not hot-reloaded. After adding a
channel, changing type TTR or changing concurrency, gracefully restart consumers.
The hosting dispatcher policy discovers the effective configuration and handles
the stop/drain/reconfigure/start transition during reconciliation. Standalone
deployment must arrange it itself. Without `--queues`, a new dispatcher reads
all configured queues; an explicit allowlist must also be updated. Empty queues
can remain in a dispatcher: they cost polling, not resident children.

cms-job also provides a site dispatcher (`cms-job/worker/dispatch`), selected
by the default no-channel `cms-job/worker` command. Explicit `--queue` retains
the single-channel worker and cron remains compatible. Configure `jobWorker`
with `mode` (`dispatcher`/`workers`), `maxProcesses` (10),
`channelConcurrency` (1) and optional `channels` concurrency overrides.
Hosting/deployment owns selecting and draining OS services; it can explicitly
select either command without changing package-level delivery semantics.

The dispatcher is in the yii2-queue adapter: native DB reservation/release,
shared isolated-child lifecycle, attempt fencing, hard TTR and crash handling.
It checks capacity before reserving, rotates channel selection, stops accepting
on signals and drains active children. A local close-on-exec flock excludes a
second dispatcher; it does not constrain workers on other servers or manually
started single-channel consumers. Never replace this with domain-layer polling
or a second SQL reservation implementation. Concurrency counts child jobs, not
idle PHP workers; no child remains resident while its channel is empty.

The native `yii\queue\db\Queue::run()` retains its DB connection while sleeping
between empty polls. The cms-job `DbQueue` adapter now closes MySQL connections
after an empty reservation; `Yii2QueueConsumer` also asks this adapter to close
before launching an isolated child. Reservation and acknowledgement remain with
the library, and the next query reconnects lazily. Other DB drivers keep their
previous lifecycle (closing an in-memory SQLite connection destroys its data).

Keep the adapter as the factory default. An explicit native/custom driver
override retains its own lifecycle. `releaseIdleConnection=false` opts out for
custom session-state/lock requirements. Use nonpersistent PDO connections;
PDO persistent sessions do not provide the same server-side release guarantee.
Increasing polling delay alone never closes a connection. Lane registration
itself opens no connection and starts no worker.

Connection-lifecycle changes belong in the transport adapter. Preserve the
shared connection for transactional publication; never close it inside a
transaction or while a connection-scoped mutex is held. The native reservation
method releases its mutex before returning. Keep all configured lanes covered
when reducing worker counts; one single-lane worker cannot replace five
different lane consumers. Closing idle DB sessions alone does not release the
memory of resident PHP workers.

The opt-in `cms-job/tests/job-idle-connection.php` verifies the effective site
driver, idle reopen/close, transaction rollback, reservation mutex protection,
isolated-child parent-session absence and acknowledgement, and in-process
execution. It uses only a random private transport channel and disables domain
recovery in its minimal application; it must not consume production lanes.

## Atomic enqueue without an outbox

`yii\queue\db\Queue::pushMessage()` writes through `$this->db->createCommand()`.
Give the driver the same `yii\db\Connection` instance the application uses and
the message insert joins the caller's transaction, so the run row and its
message commit or roll back together. A transactional outbox is unnecessary
under those exact conditions and must not be added speculatively.

The property disappears with any broker outside the database. Introducing
Redis or AMQP means introducing an outbox at the same time.

## Fencing: affected rows are ambiguous

Every write to a running job must be conditioned on `execution_token`, not on
the run id: the id survives a takeover, the token does not. After a lease
expires another worker legitimately claims the run while the previous process
may still be alive — hung on a network call rather than dead — and will
otherwise overwrite the new owner's progress and finish its work.

MySQL and MariaDB return the number of **changed** rows, not matched rows. A
fenced `UPDATE` that writes values identical to the stored ones reports zero
even though the row is ours — for example a progress flush in the same second
as the claim, where `lease_until` does not move. Treating zero as lost
ownership aborts healthy jobs intermittently. Resolve the ambiguity with an
explicit ownership check after a zero-row update; it costs one `SELECT` only in
that rare case. The same trap applies to renewing a resource lock.

Renew the resource lock in the same call that renews the lease. A long
operation otherwise loses its lock mid-flight and a parallel job enters the
same resource.

## Retry ownership

For an external long-running operation, a retried observer must retain the
original remote operation identity in its payload. A new cms-job retry row is
not permission to repeat remote side effects. Mark such a handler idempotent
only when the remote starter also deduplicates that identity and survives lost
acknowledgements; observing completion and cancelling execution are separate
capabilities. Domain deployment/recovery requirements belong in the consumer's
runbook (for site releases: cms-hosting/SITE-UPDATES.md).

Business retry belongs to the domain: classification, `maxAttempts` from the
type definition, backoff with jitter, and the idempotency check. Ordinary library
jobs use `attempts = 1`, but `CmsJobEnvelope` implements `RetryableJobInterface`
and permits infrastructure redelivery. With yii2-queue 2.3.8, setting attempts
to one without that envelope override silently acknowledges delivery attempt
two without invoking the runner. Delivery attempts must not consume business
attempts until the run is actually claimed.

The transport still redelivers after a process dies, which is the point. Make
redelivery of the same run id safe by deciding from the run's actual state:
finished means acknowledge and do nothing; running with a live lease means
another worker owns it; running with an expired lease means reclaim only when
the type is idempotent, otherwise `timed_out`, because the result of the
external call is unknown.

Cancelling a queued run only sets the business status. The transport message
stays in the queue and is acknowledged without work on delivery; reliable
removal from an arbitrary transport is not available.

## Requeue must publish exactly one message

Every `running → queued` transition creates exactly one new transport message,
in the same database transaction as the status change. There are five such
transitions and all of them must go through one code path: resource busy,
execution window closed, handler saved a cursor, business retry, and recovery
by the reaper.

Zero messages is the failure that hides: the row sits in `queued`, looks
perfectly normal in the admin list, and nothing will ever wake it. Two messages
runs the operation twice. Neither is caught by a happy-path test, so assert the
message count per run id explicitly, plus that the message delay matches the
row's `available_at` and that a second reap adds nothing.

Do not paper over this with a periodic republish of every queued row: it cannot
distinguish a row that lost its message from one whose message is still waiting,
so it manufactures duplicates. The safety net that does exist
(`JobRunStore::recoverLostMessages()`, run by worker recovery and `reap`) asks the
transport through the optional `JobMessageInspectorInterface` and republishes only
when it answers that no unacknowledged message exists, for rows idle longer than
`lostMessageGrace`, under a conditional row update in the publishing transaction.
A transport that cannot answer returns null and its rows are left alone. Such a
lost row is not harmless: with an active `dedup_key` and `skip`/`coalesce` it
silently swallows every later push of the same resource (seen in production:
per-site queue reconciliation stopped for weeks).

A requeue preserves the run priority and uses the same type-derived TTR
(`timeout + leaseSeconds`) as initial publication, including recovery by the
reaper. Do not silently fall back to lane defaults on subsequent attempts.

A transition that finds the run fenced must publish nothing and change nothing.
Roll the transaction back and let the reaper decide later.

## Check the result of every fenced transition

`finish()` and the requeue path return whether the caller still owned the run.
Ignoring that return value is what turns fencing into decoration: a superseded
worker would still flip the status, publish a retry, raise the completion event
and send the user a notification about an operation another process is at that
moment running. Every call site must branch on the result.

The same applies to renewing the resource lock. Losing the lock is as
disqualifying as losing the run — from that moment a parallel job may already be
inside the resource — so a failed renewal must stop the handler immediately,
through the same mechanism as a lost run.

Fold attempt accounting into the same statement as the status change
(`attempt = attempt + 1`). A separate counter update leaves a window where
another worker claims the row in between and the attempt lands on the wrong
owner. It also removes the changed-rows ambiguity, because an arithmetic
expression always modifies the row.

## Direct `cli\Queue::run()` loses isolation

Isolation in `yii2-queue` lives in `cli\Command`, not in `cli\Queue`: the
command installs a `messageHandler` that spawns `queue/exec` in a child process
with a Symfony `Process` timeout equal to the TTR. Calling `run()` directly —
the natural way to keep the library's command out of the public contract —
silently executes jobs in-process, so a fatal error kills the worker, memory
accumulates between jobs, and TTR becomes advisory.

A package that keeps its own worker facade must therefore install its own
`messageHandler` and its own internal `exec` action. Enforced TTR is the part
that cannot be emulated cooperatively: a wedged handler never reaches a
cancellation check.

The parent generates a random attempt token before spawning the child and
passes it to the internal exec action. Claim/reclaim store that same token.
Hard-timeout finalization requires this original token, never a PID or the
token freshly read from the run. PIDs can collide across containers/hosts.
An absent token fails closed; deploy both sides together and restart workers.

Handle both a nonzero child exit and Symfony's `ProcessSignaledException`:
SIGKILL is an exception from `wait()`, not an ordinary returned exit code.
The recovery test sends real SIGKILL before and after claim; this checks the
signal path, not an actual out-of-memory condition.

If a child dies or times out before claim, acknowledge nothing: release its
DB message reservation with an explicit delay, conditioned on message id,
channel and delivery attempt. Do not merely move `cms_job_run.available_at`;
that does not schedule transport delivery. Return false to the driver so it
does not delete the released row. After a confirmed child exit, the parent
finalizes the claimed run immediately using its original attempt token:
`worker_crashed`, or `cancelled` if cancellation was requested. Only declared
idempotent jobs with attempts left can retry. The lease reaper remains the
fallback when the parent also dies. Never finalize a different owner's token.

The isolated PHP command explicitly inherits the parent's effective
`memory_limit` through `-d`; PHP CLI flags do not automatically propagate to a
new PHP process. `--memoryLimit` remains the between-jobs worker recycling
threshold, not a replacement for PHP's allocation limit.

Count isolated deliveries in the parent, not via child-only AFTER_EXEC events.
Restore messageHandler, loopConfig and event listeners in finally after each
consume call; otherwise a later isolate=false call can still spawn children.

Transition events and the fenced status update are committed in one database
transaction. A stale worker must create neither a false error event nor a
completion event. Unsupported-envelope/unknown-type failures before claim
update queued rows only, with an affected-row check; they must never fail a
currently running owner.

## Unknown envelope version needs a terminal state

Refusing to execute a message whose envelope version is unknown is correct;
acknowledging it and returning is not. The message disappears and the run stays
`queued` forever with nothing left to deliver it. Record a visible terminal
failure on the run instead, so the operation shows up as failed rather than
as permanently pending.

## Overlap policy needs a database constraint

`skip` and `coalesce` promise that a second run will not start. A read-then-
insert check cannot keep that promise against two simultaneous pushes. Back it
with the unique index on the active dedup column, derive a dedup key from the
resource key when the caller supplies none, and treat the resulting integrity
violation as the normal "lost the race" outcome — returning null for `skip` and
`coalesce`, and inserting without the active marker for `queue` and `replace`.

## Transport migration ownership

Before switching from the original combined run/queue storage, stop producers,
drain or explicitly cancel legacy work, then stop old workers. The fencing
migration rejects queued/running rows before DDL: creating an empty transport
table would otherwise strand them. A pre-existing transport table without the
creation migration in history requires manual inspection, never silent adoption.

The package-only release test uses a disposable MariaDB instance and minimal
CMS FK tables. It covers fresh schema, old-history upgrade, unknown-table
collision, both empty and sx_ prefixes, enqueue rollback, and real isolated
workers on every configured lane. This is distinct from a clean Composer
dependency-resolution/install test or installing the whole CMS.

The release test's `--regression` mode passes its private database name to all
test processes through `SKEEKS_JOB_RELEASE_DB`. The fixture validates that name
and uses a fixed disposable DB host, bypassing site configuration in parent and
child alike. `SKEEKS_APP_ROOT` selects the dependency installation, not the DB.
Keep clean-public-dependency verification separate from local-candidate tests:
a scheduler bridge present in shared vendor may still be absent from releases.
The scheduler fixture does not prove its migrations or real storage uploads.

cms-job's consolidated migration owns `cms_queue`. Do not also register the
native yii2-queue migration namespace for this transport. Its valid native
migration chain is an alternative schema owner, not a broken migration format.

cms-job registers only its own migrationPath. Automatic discovery is off by
default; no native queue namespace or special CMS-controller override is needed.
Source loading and registration follow
[package-migrations.md](package-migrations.md); `cms/migrate` now uses original
paths and standard Yii namespace support without a runtime collector.

## Isolation constrains where job types may be declared

A job type registered at runtime exists only in the process that registered it.
The isolated child boots the application again and sees configuration only, so
such a type is unknown there and the run fails as `unknown_job_type`. Job types
belong in configuration; runtime registration is for tests, and those tests must
either disable isolation or use a configured type.

Use a separate test bootstrap/entry script that declares fixture types in both
parent and child. Assert the exact timeout cause and elapsed time, not just a
quick failed status: an unknown fixture type can make a broken timeout test
green. Run process-recovery fixtures on a private channel; old integration
tests using normal lanes require an empty test queue.

Resolve the child's entry script from the application root, not from
`$_SERVER['SCRIPT_FILENAME']` as `cli\Command` does. A worker started from
anything other than `yii` — a test, a maintenance script — would otherwise
re-execute that script instead of the job.

## The public console route is `cms-job/worker`

`cms-job/worker/queues` reports effective factory lane names and registry types,
including lanes without types. `--json` uses schema_version 1 with queues and
unconfigured_types; missing lane references return CONFIG (78). It does not
instantiate transports, query queue storage or report worker liveness. Only
allowlisted descriptive fields are printed, never transport secrets. max_ttr
is derived from type timeout + leaseSeconds, null for lanes without types.

`cms-job/worker` retains continuous listening by default. Shared hosting uses
`cms-job/worker/cron`: the same consumer and isolation, with forced once mode
and bounded defaults (100 deliveries, 50 seconds, 256 MiB). Zero selects the
cron default; positive overrides are allowed. Limits are checked between jobs,
not hard deadlines for the running operation. Hosting execution limits must
allow the current job to finish; long work still needs resumable chunks.

Cron holds a nonblocking local flock per lane in the controller's `cronLockPath`
(default `@root/console/runtime/cms-jobs/locks`). Contention skips consumption
with exit 0. Keep this private directory stable across releases; never unlink
live lock files. Descriptors are close-on-exec and released in finally. This
limits cron overlap on one server, not distributed processing or persistent
workers; do not enable both deployment modes unintentionally. No schema changes
or new domain reservation mechanism are involved. Cron requires PHP CLI and
child-process support; do not silently disable isolation or use a web hit.
Deployment examples and housekeeping remain in cms-job's `DEPLOYMENT.md`.

Register the module under the dashed id and keep the camelCase id working.
Worker routes end up in Supervisor and systemd unit files, so changing them
later breaks deployments silently. A comma-separated lane list is rejected with
the exact commands to run instead; accepting it and using the first name would
leave the remaining lanes unattended.

## Domain records linked to schedules

An explicit nullable schedule reference belongs to the consuming domain model,
not to cms-job and not to a name-matching convention. Validate the association
against the domain record's site. Projects may backfill verified associations
from their own import configuration; shared packages must not infer them from
project class names or external supplier codes. If cms-agent is optional, avoid
a foreign key to a table that might not exist; a deleted schedule is an absent
automation, and an inactive linked schedule must not be reported as automatic.

Keep scheduling configuration separate from execution evidence. A domain column
showing the last completed outcome can deliberately retain a previous failure
while a retry is queued/running. Resolve the schedule's effective job type and
dedup key, scope history by site and type, and read the newest terminal run per
key/type in a batched query. Do not copy a status onto the domain record or infer
success from schedule timestamps. Missing history or unavailable configuration
is unknown, never success. Apply the job type's permission before exposing its
result, and use the same snapshot for the column and its filter.
For a resumable pass over records that can remain pending, progress counts attempted records in that pass. Count unvisited work after the cursor, not all pending records: otherwise a deferred record is counted once as processed and again in the denominator. Keep the backlog separate from pass completion; report deferred work with warnings and bounded diagnostic details instead of implying successful application.

## One-time replacement of legacy schedules

CmsAgentComponent::getScheduleChanges/loadAgents creates and updates configured schedules; it never deletes records missing from configuration (cms-agent 3.2.5+). Keep the legacy delete result key empty for compatibility. Removal requires a separate explicit administrator action or targeted migration. Migration-owned schedules absent from configuration should use is_system=0, including for compatibility with older loaders. Reconciliation of
an existing configured command preserves its is_active state, so a migration can
retain the old command definition while disabling its existing schedule. Preserve
existing native job payloads and activation when migrating an already configured
site. Queue registration and provisioning the worker process are separate concerns;
keep worker provisioning with the deployment/hosting owner.

A legacy scheduler's is_running flag can outlive its process after an abnormal
exit. Do not treat that boolean alone as process liveness during a cutover.
After stopping producers, use verifiable execution evidence before clearing a
stale flag; unavailable evidence must remain an explicit failure. Clear it in
the same transaction as schedule replacement. A local process inspection is
not a distributed lock and does not replace stopping producers on all hosts.

### Package-owned history and diagnostic cleanup

cms-job declares native `cms-job.cleanup` and `cms-job.cleanup-logs` types on
maintenance, with daily/hourly cmsAgent.jobs defaults when cms-agent is installed
(supported minimum 3.2.5). Apply with cmsAgent/init; repeated reconciliation keeps
existing activation and execution dates. Configuration does not provision the
scheduler tick or worker. Both types share one installation-wide resource key,
with distinct installation-wide dedup keys to cover multi-site installations.
They reuse the CLI cleanup services, heartbeat/check cancellation, and continue
bounded batches in the same run until the expired backlog drains. Legacy CLI
commands remain single-pass and do not acquire the native resource lock; avoid
parallel legacy schedules. Cleanup covers terminal history and private log/CSV
artifacts only, never arbitrary working directories or CMS storage files.

### Managed temporary workspaces

New handlers obtain temporary input/intermediate files with
`$context->getWorkspace()->path('offers.jsonl')`; no per-handler cleanup command
is needed. Read the active cms-job/WORKSPACES.md for the API and rollout contract.
The common root is `@root/console/runtime/cms-jobs/workspaces`, with per-run
`runs/<id>/data` directories and private ownership manifests. The context holds
an OS flock through the handler lifetime; runner finally releases it on every
outcome. A dead DB lease does not release a live old process's filesystem lock.
Same-run continuations reuse data; a manual new run gets a new directory.

The system `cms-job.cleanup-workspaces` schedule runs hourly, retaining success
for 7 days and warnings/failures/cancellation/timeouts for 14 days from finished_at.
Unfinished, held, unknown and missing-owner workspaces are retained. Cleanup uses
the same locks, a same-filesystem quarantine and a durable removal receipt for
process-crash recovery. History cleanup/model deletion must preserve owners while
resources remain; transient jobs using workspaces retain terminal history too.

The protocol assumes trusted cooperating code on a local filesystem with flock
and atomic rename. Do not share workspaces with child jobs or detached processes.
Logs/error CSV remain reporter artifacts; persistent outputs and shared caches
need separate ownership. Legacy run-ID folders may be listed explicitly in
historyProtectionRoots to protect history only; this never authorizes adoption
or deletion. Deploy the package and consumer adapter together and drain old
workers before a separately approved legacy cleanup.

### Automatic expired-run recovery

The standard cms-job queue consumer invokes JobRecovery at startup and between
jobs, throttled to once per minute per consumer. It reuses the same fenced
reapExpired operation as worker/reap. Only declared idempotent jobs with attempts
remaining may retry; cancellation requests finalize as cancelled, other exhausted
or unsafe jobs as timed_out. Terminal recovery clears overlap deduplication.
Live leases remain untouched. This is polling, not a timer interrupting handlers:
when all workers are busy or down, an independently scheduled worker/reap is
needed for bounded recovery latency. Restart workers after package deployment.

### Serial parent workflows

Use CmsJobComponent::pushChild for child operations: it records parent_id,
root_id and trigger_type=child while retaining an explicit trigger_ref for
domain history. Keep domain screens selecting the same child job types and
domain references for both manual and scheduled starts; parent linkage must
not replace the domain reference.

For a serial workflow, persist the active child ID and cursor in the same DB
transaction as child publication (the DB queue uses the same connection).
An unfinished child means wait, not publish again. A completed child is not
necessarily successful: inspect its terminal status and domain result.
A workflow that must stop across future scheduled runs after uncertainty needs
a durable domain-owned stop latch. Queue overlap/dedup alone only protects
active executions and is not that latch. Domain-specific eligibility,
acknowledgement and failure policies belong in the consuming package.

### Multi-step external creation with «Повторить» and «Убрать созданное»

When a user operation creates several external resources in order (files,
a database, configuration on a server) and must neither leave garbage nor
repeat blindly, keep its durable state in a domain row, not only in the job
cursor: the current stage, the created resource ids, warnings and the error.
A job type with `maxAttempts = 1` executes stages and saves the stage after
each one; «Повторить» pushes a new run of the same type that continues from
the stored stage. The cursor holds only data of one run.

- Every remote action takes a stable operation id and is repeatable: a lost
  answer is followed by the same request, which recognises work already done
  (an inode recorded before a rename, a resource name recorded before
  creation). A secret generated on the remote side is regenerated on repeat,
  never read back.
- Record the intended name before creating, but mark an object as owned only
  after proof: a marker inside it (an operation id in the created database,
  a root-owned file the site user can delete but never create) plus the
  identity recorded before a move (an inode alone can be reused); for an
  account without a place for a marker, the hash of a credential this
  operation set. Keep every proof until cleanup can no longer be offered
  (drop markers in a final step), and create a marker as a fresh exclusive
  file after any ownership change of its tree. «Убрать
  созданное» removes only proven-owned objects, keeps anything ambiguous and
  reports it; a failed cleanup stays a cleanup state and never offers a new
  creation over a partly removed one.
- Record the attempt before a create whose proof is written in a later
  statement (`CREATE DATABASE`, then the marker). An object found under that
  name without proof after such an attempt may be ours: keep the name and stop
  for a manual check — neither move to a new name (the first object would be
  lost) nor remove it. Only an explicit «already exists» refusal of the create
  itself means someone else took the name. The final step drops only its own
  marker, with one statement (a two-statement removal can leave an emptied
  marker that a repeat takes for a foreign one): a foreign marker is a
  refusal, a missing one is accepted only on a repeat after the final step had
  been recorded as started.
- A remote cleanup writes its result (what was removed, what was kept) before
  it deletes its state, and a repeat with the same operation id returns that
  result: a lost answer must never turn «kept for a manual check» into
  «nothing left». A cleaned operation id is never prepared again.
- A schema repair migration that may already be recorded as applied in an
  earlier variant gets a successor calling the same idempotent routine; never
  rely on editing an applied migration.
- Reserve names durably (the operation's own state record) so no other
  operation takes a name between the reservation and its creation; generate
  names from characters that are not patterns in the target (`_` in MySQL
  database grants).
- Reserve the target with unique «active» keys on the domain row (null when
  done or cleaned) — one per thing that must be unique (the name, the
  location) — instead of a read-then-insert check; take capacity decisions
  under a named lock and count unfinished operations.
- Cleanup reconciles the actual objects by their proofs, never only the saved
  «created» flags: a stop right after the create statement leaves the object
  without a flag. Re-check an object's proof right before giving it rights or
  secrets on a repeat. Removing the proofs is a saved stage of its own: once
  entered, cleanup is refused and only that stage is repeated; its success is
  written only after the removal is confirmed.
- Publish a retry or cleanup in one transaction with the row locked: state
  check, push and the run reference commit together.
- Output of code you do not own (a project's migration) stays on the remote
  side, scrubbed of the values the operation itself wrote; return exit codes
  and fixed messages, never its text.
- A check that cannot be evaluated (a failed query, a missing table) is a
  failure, never a pass; a deadline covers the process until it exits, not
  only while its output is open.
- A run that dies outside the handler (lease, cancel) leaves the domain row in
  a running state: reconcile it from the finished run when the page or report
  is read.
- A dependent long operation runs as a child (`pushChild`) and is awaited by
  requeue, as in serial workflows above; a retry after a failed child publishes
  a new child.

Verified consumer: `cms-hosting` site creation,
[SITE-PROVISIONING.md](../../cms-hosting/SITE-PROVISIONING.md).

### Domain run reports

Every run gets the standard operation card. A job type that needs a domain
report (stage table, per-site results) declares it in its definition:
`'report' => SomeReport::class` (cms-job >= 1.4.0), implementing
`JobRunReportInterface` (`canView`, `render`, `details`), usually by extending
`skeeks\cms\job\reports\JobRunReport` (`$view`, optional `$permission`). The
standard `AdminCmsJobRunController` renders the report above the card, so the
report view draws only its own section and never re-renders the card; it
receives `model`, `details` and `detailsUrl`, and polls `progress` with
`details=1`, reading `data[<id>].report`. Details are added only on that opt-in,
only for runs of the current site and only when `canView` allows.

Never replace `cmsJob.controllerMap.admin-cms-job-run` from a package, and never
make projects compose report controllers: the map holds one class per
application and `yiisoft/config` throws a duplicate-key error when two vendor
packages set it. The registry key is the job type, so reports of several
packages coexist without project configuration. References:
`cms-shop` `GpdReconcileReport`, `cms-hosting` `AutoSiteUpdateReport`.

Keep detailed child projections opt-in on progress requests so list polling
stays lightweight. Use the parent's
site snapshot plus child results: after a stopped serial batch, untouched items
are not started, not failed. Continue observing an active child even after its
parent finishes or is cancelled. Read only bounded result fields rather than
loading every child's full console log on each poll.

### Commit work before reporting progress

A long maintenance transaction must not include job reporter writes on the
same DB connection. Such heartbeats remain uncommitted, hold run/lease locks
and can block recovery and unrelated workers. Commit bounded, idempotent
domain batches before reporting progress; cancellation preserves committed
batches and a retry recomputes the remainder. Atomic domain receipt application
is a separate case: keep each individual receipt and its revision in one short
transaction, never wrap the whole job in it.

For a serial, resumable job whose steps do not need independent execution,
keep one native run/resource lock and project persisted per-step counters as
rows rather than creating child jobs just for presentation. Persist step start,
completion and initial total in bounded result metadata; a current delivery's
`started_at` does not describe elapsed time across same-run continuations.
Historical results without timing or reason fields must show unknown values,
not inferred durations or fabricated explanations. Detailed projections stay
opt-in and scoped to the current site through the domain run report contract
above.

### Expensive progress calculations

Reporter buffering does not defer queries evaluated by the caller. Keep costly
backlog aggregates outside per-item loops: take snapshots at chunk boundaries
and recompute the final result. Do not infer remaining work by subtracting
visited items when failures, pending records or concurrent receipt can change
the backlog. Preserve per-item outcome counters and document snapshot freshness
on cancellation. In the current JobReporter, setResult and setStage force a
flush; calling them per item is not covered by advance/heartbeat throttling.

## Auxiliary infrastructure failures

In automatic model/lifecycle hooks, a failure of auxiliary infrastructure must
not prevent the primary domain state from being applied externally. Complete
critical access/nginx/site changes first, then run auxiliary synchronization
through a separately caught path. Log a sanitized category and identifiers;
never log raw commands, credentials or exception text that may contain them.
Where a job reporter exists, preserve the failure as a warning requiring
remediation. Explicit user actions targeting that infrastructure must still
surface their errors. Verify this separation with failing provider doubles;
remote acceptance remains the owning package's responsibility.

When a parent operation deletes a batch of children, let the parent own one
auxiliary synchronization after the batch/parent reaches its intended state;
avoid a remote rebuild from each child's delete hook. Explicit single-child
actions must retain their error contract. Invalidate loaded relations before
rebuilding from persisted state, so removed children/parents cannot reappear
through an already populated relation. Verify both batch and single-item paths.

For optional, independently scoped infrastructure policies, a malformed opt-in
list must not disable unrelated scopes. Fail closed for that list, cache its
validation and log a sanitized warning once per unchanged configuration on the
component instance; preserve independent valid policies. Explicit operator
arguments still require strict rejection rather than a wider fallback scope.
