# Launch environment for engine commands (skeeks-ai-runner)

Verified 2026-12-20 against `skeeks-ai-runner`, branch `engines-folder`
(`src/executor/sandbox`, `tests/sandbox-scenarios.mjs`: 71 checks in WSL Ubuntu,
kernel 6.18, systemd 259, bubblewrap 0.11.1; 15 checks on Windows). Engines in
the folder mode start through it
([ai-folder-engines.md](ai-folder-engines.md)). Not yet verified on the
execution machine (Ubuntu 24.04 with AppArmor).

## One entry, replaceable implementations

- A command that a model controls is started only through
  `sandbox.run({command, args, env, draftDir, projectDir, engineDir, projectId,
  runId, limits, network, signal})`. It returns the process (`stdin`, `stdout`,
  `stderr`, `kill()`) and `done` — `{ok, code, reason, error, …}`, where
  `reason` is one of `exit`, `timeout`, `aborted`, `memory`, `tasks`, `disk`,
  `failed` and `error` is a text for a person.
- The caller never uses its own paths inside the command: `command`, `args` and
  `env` may be functions of `launch.ctx` (`workDir`, `projectDir`, `engineDir`,
  `tmpDir`, `node`, `proxyUrl`, `gateway`). In the closed environment the run's
  folder is `/work`, without isolation it is the real path. Code written
  against `ctx` works in both.
- Optional parts of a launch: `gitDir` — the draft's git kept outside the
  draft, shown read-only as `/work/.git` in the closed environment (`ctx.git`;
  without isolation it is not given at all); `services` — executor servers the
  command may reach, each on its own socket (`ctx.services.<name>.url`);
  `setup(ctx)` — called before the command starts, when the launch's addresses
  are known. `bwrap` creates the mount point of `/work/.git` in the draft: the
  empty folder is removed after the launch.
- Run folders of a dead executor (sockets, option files) are removed together
  with its units when the service starts.
- The command's environment is exactly `env`. Nothing of the executor's
  environment is inherited, in every implementation.
- An implementation is one file exposing `check()`, `cleanup()`, `run()`; the
  watch over time, interruption, folder size and the result lives in
  `launch.mjs` and is shared. Another system is another file, not branches
  inside the Linux one.
- `sandbox.mode: none` is legal only for a stand. It warns in the journal at
  start (`sandbox.none`), and `sandbox.requireIsolation: true` turns it into a
  settings error (exit code 78). A closed environment that fails its own trial
  launch is a startup failure, never a silent fallback to no isolation.

## What the Linux implementation relies on

- **An unprivileged service cannot use `systemd-run --scope` of its user
  manager**: the manager may not move a process out of the system service's
  cgroup. Launches are transient *service* units of the executor user's own
  systemd manager (`systemd-run --user --pipe --wait`, linger enabled,
  `XDG_RUNTIME_DIR` in the unit). They therefore live outside the executor
  unit: its `MemoryMax` does not cover them, its mount namespace and
  `PrivateTmp` do not apply to them. Limits for all launches together are set
  on the user's slice; sockets and option files live in the unit's
  `RuntimeDirectory`, not in `/tmp`.
- The user manager needs `dbus-user-session` and must be reached with the process's own runtime folder and bus,
  never ones inherited from another session — [ai-installation.md](ai-installation.md).
- `ProtectHome=true` hides `/run/user`: the unit needs `ProtectHome=tmpfs`
  plus `BindReadOnlyPaths=/run/user/<uid>` to reach its user manager.
- **Why a launch ended is not what `systemd-run --wait` returns.** A unit
  stopped from outside exits with code 0. The shell around `bwrap` records the
  exit code in a file outside the environment; no record means the launch did
  not end by itself.
- **«Not started» is a mark, not a guess from the output** (verified 2026-12-20, branch `runner-polish`, WSL).
  The first command inside `bwrap` writes `/run/skai/started` (a file of the launch's runtime folder bound
  writable, the only one); `failed` means the mark is absent — the manager or `bwrap` refused. A command that
  started and failed ends `exit` with its code (127 for a missing program inside), whatever it printed: an engine
  prints `bwrap: …` itself when it tries its own sandbox inside ours. The result carries `started`.
- **The kernel does not end a process that reached `TasksMax`**, and a command
  may hit a limit and exit within milliseconds. The unit's `pids.events` and
  `memory.events` are watched by file events and the whole launch is stopped
  with the reason; `Result=oom-kill` of the failed unit is read afterwards. A
  failed unit stays loaded until `reset-failed`.
- The tree is killed through the unit's `cgroup.kill`, never by signalling the
  started process: `systemd-run` is only a client of the unit.
- **The command never gets the executor's socket as stdout or stderr** (verified 2026-12-22, branch
  `codex-stdout`, WSL). `O_NONBLOCK` belongs to the open description, and a program may set it on its own output:
  Codex does (openai/codex issue 55242), Node does to the streams it opens, also when they are inherited. A program that
  prints with plain writes then dies with `EAGAIN` once the reader is slow (Codex: exit 101, «failed printing to
  stdout»). Clearing the flag before the start or a pipe in between does not help: the flag comes back on the new
  stream. The command writes regular files of a private tmpfs (`/run/skai/out`), and `netbridge.mjs` — in every
  launch, with or without network — passes them on.
  - A file has no backpressure and `LimitFSIZE` counts its size: at 8 MB the bridge stops the writers (`SIGSTOP`, found
    by their descriptors; a process that hides them counts as a writer), waits until every thread is stopped, passes the
    rest, truncates and lets them go. The file is opened with `O_APPEND`, so writing goes on from the new end.
  - When the executor dies the bridge drops the output and sends the command no signal: one came in the middle of a
    session-file write and left it empty. The next start of the executor stops such launches.
  - A new way to start an engine keeps this: do not hand an engine a pipe or a socket for its output on Linux.
- `bwrap` options go through `--args <fd>` from a file: the process list
  inside the environment shows the command line of PID 1, and with options on
  the command line it shows the machine's paths.
- Network: the environment has its own empty network namespace. A small
  program inside (`netbridge.mjs`, only this file is mounted) passes loopback
  ports to Unix sockets of the executor: the mediator and the key gateway. No
  firewall rules and no root are needed, and there is no other way out. The
  mediator resolves names itself and refuses private addresses after
  resolution, so a name cannot lead inside.
- "Read-only internet" over HTTPS is a limit on bytes sent, not a proof: the
  mediator does not open TLS. Record such residual risks next to the threat
  model instead of naming the rule stronger than it is.
- On Ubuntu 24.04 unprivileged user namespaces need an AppArmor profile for
  `/usr/bin/bwrap`; a second profile attached to the same program conflicts.

## Ordinary tools of the engines

Verified 2026-12-20 (branch `runner-polish`; WSL Ubuntu 26.04 without the packages, so only «what the machine has
is what the environment shows»). The engines' tools are system packages of the machine, visible read-only through
`/usr`: Python with Pillow and numpy, `python3-venv` (Debian strips `ensurepip` without it), ImageMagick — installed by
the installation script, reported by `check` from a launch of the environment itself (what an engine sees). Their
settings in `/etc` (fonts, ImageMagick, the system Python) are bound read-only like the certificates.

- Packages an engine adds go only into the draft's `.venv` (`PIP_REQUIRE_VIRTUALENV=1` in the engine's environment;
  pip's cache and byte code in the launch's `/tmp`). `.venv` is excluded by the draft's own git like the attachments:
  no commit, no listing, no transfer, no backup; it counts in the draft's place.
- No `apt` or `sudo` inside. Package registries get full access by name (`sandbox.network.packageIndexes`): PyPI
  by default (owner's decision 20.12.2026 — no list of allowed services for the trials), `[]` switches it off; the
  default lives in the code and in the settings sample, so an installation without the key gets it too.

## Checks

Every row of the threat model in the package README names a check of
`tests/sandbox-scenarios.mjs`. The scenario plays the target site, the CRM and
a model provider by local servers and needs no network. Run it from a Linux
file system (not `/mnt/c`), not in a Docker container with the default seccomp
profile: `unshare` is refused there. A scenario that asks the user manager itself (`systemctl --user list-units`)
passes it the executor's own `managerEnvironment`, not its inherited environment, and treats a failed call as a
failure, never as «no units»: run through `runuser` without `env -i` it must still pass.
