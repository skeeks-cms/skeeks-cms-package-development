# Installing the SkeekS AI executor on a machine

Verified 2026-12-20 against `skeeks-ai-runner`, branch `install-fixes` (`ops/install.sh`, `ops/sandbox/install.sh`,
`ops/systemd/`, `src/executor/config.mjs`, `src/executor/sandbox/linux.mjs`): a full install, a second run, a missing
and a restored `dbus-user-session`, the scenarios as the service user — in a disposable Ubuntu 24.04 container with
systemd 255 and bwrap 0.9.0. The first real machine was set up by hand before the script existed (step З1б).
Not verified by the script: the AppArmor branch (the container's kernel does not restrict user namespaces).

## The installation script

- One repeatable script from the checkout of the program; every step looks first and changes only what is missing
  or different. `--check` changes nothing and runs as any user (what only root may read is reported missing).
- The script never invents or overwrites settings and secrets: no settings file — a draft from the example; an
  existing one is never touched; key files are only checked (presence, permissions) and named as «put by hand».
  Values left from the example are named too, so a half-filled draft does not start the service.
- Machine-specific values are found, not hard-coded: the path of `node` (`command -v node`) goes into the unit, the
  memory limits come from environment variables. The unit is rendered from the repository's sample, a differing old
  one is kept as `.bak-<time>`.
- Optional parts are switched on explicitly (`--browser`) or follow the settings: the backup units are installed only when the settings have a `backup`
  section, and their timer is enabled only when the password file is there.
- Dependencies by the lock file (`npm ci --omit=dev`); a lock that only appears on the machine is a missing file in
  the repository.
- A new manual step of an installation goes into the script first, the README explains it.

## Updating: the service runs the code it started with

Verified 2026-12-21 against `skeeks-ai-runner`, branch `restart-on-code-change` (`src/executor/revision.mjs`,
`ops/service-code.sh`, `tests/install-scenarios.mjs` with a fake `systemctl` and `/health/ready`). On 21.12.2026 a new
version lay in the program folder for half a day while the old one ran: `git checkout` does not touch the service.

- The process reads its version and commit once at start, from the files of `.git` (no git process: the folder is
  root's) and shows them in `/health/ready` (`code: {version, commit, short, startedAt}`) — never re-read per request.
- The installation script compares `git rev-parse HEAD` with the code of the running service: its own answer first
  (covers a restart by hand), else the commit the script remembered at its last (re)start, a file next to the
  service's data. A difference restarts the service; a service that reports nothing and has nothing remembered
  (an older version) is restarted once. `--check` names it a missing step («на прежней версии кода, нужен перезапуск»).
- Outside a git checkout the code cannot be followed: said, the running service left alone.

## The service user's systemd manager

- The launch environment's units belong to the service user's own manager, reached by its bus
  `/run/user/<uid>/bus`. On a minimal image the manager starts without `dbus-user-session` and has no bus; a manager
  started before the package is installed never gets one — it is restarted once (only the service user's units).
- A socket file can outlive its bus: test the bus itself (`busctl --user status`), not `-S` of the socket and not
  `systemctl --user` — systemctl reaches the manager through its private socket even without a bus, while
  `systemd-run --user --pipe --wait` needs the bus.
- The environment for the manager is the process's own only (`managerEnvironment`): a process started through
  `runuser`/`sudo -u` from another session inherits that user's `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`
  («Failed to connect to bus: Permission denied»). A foreign runtime folder is replaced by `/run/user/<uid>`, a bus
  address is kept only inside the runtime folder in use; the replacement is a warning in the journal and in `check`.
- Hints tell the cases apart: no bus or a dead one (package, restart), a foreign bus (environment), closed user
  namespaces (AppArmor). «Permission denied» alone does not mean AppArmor.
- Commands and scenarios on the machine run as the service user in a clean environment:
  `runuser -u <user> -- env -i PATH=… HOME=<data folder> XDG_RUNTIME_DIR=/run/user/<uid> …`. Scenarios create what
  they need under that home (`~/tmp`, 0700) and remove their folders on any end, a failure included.

## The browser of the executor

Verified 2026-12-20: Playwright 1.66.1 and Chromium 161 installed by `ops/install.sh --browser` in the same container
(the service reported the browser ready after a trial launch with the sandbox); on the execution machine by hand,
with the AppArmor profile, a real `browser_check` from a chat. With a test double of playwright: every refusal.

- Chromium always starts with its own sandbox. On Ubuntu 24.04 the sandbox needs an AppArmor profile that lets the
  browser programs of the browser folder create user namespaces (the same unconfined `userns` form as for bwrap,
  attached to the program paths of Playwright's builds). Never offer a launch without the sandbox as a fix.
- The browser folder is root's and read-only for the service; its path reaches the service through the unit's
  drop-in (`PLAYWRIGHT_BROWSERS_PATH`), so a check run as the service must get the same variable.
- «Ready» means a trial launch passed, not that the module resolves. A browser that does not start does not stop
  the service: `/health/ready` and the journal name the reason, the tool refuses the engine with it, the trial is
  repeated at most once a minute. Reasons are told apart: no module, no browser program (the browser folder),
  sandbox refused (the profile), missing system libraries.
- A path that goes into an AppArmor profile pattern is restricted to plain characters.

## Units and limits

- Every unit the script writes gets its own limits: the service's `MemoryHigh`/`MemoryMax`, the backup's own
  `MemoryMax` (`SKAI_BACKUP_MEMORY_MAX`, 512M). One substitution for every rendered unit gave the backup the
  service's limit (found on the machine 20.12.2026).
- A timing check in a scenario measures the event it is about from the journal (e.g. the engine's end after a stop),
  and bounds what follows it (commit, finish) generously: under load the whole path took 4.1 s once.

## Secret files

A key file is accepted with `600` of the service user or `640` with a group the service process is in (primary or
supplementary): `root:<service group> 0640` keeps the file out of the service's write reach. Writing by the group,
any access of others, reading by a group the service is not in — a settings error naming exactly that.

## Journal lines

`time`, `level` and `event` belong to the line; a field of an event never replaces them (a report's own time is
`snapshotTime`, not `time`).
