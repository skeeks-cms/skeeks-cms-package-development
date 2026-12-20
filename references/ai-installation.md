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
- Optional parts follow the settings: the backup units are installed only when the settings have a `backup`
  section, and their timer is enabled only when the password file is there.
- Dependencies by the lock file (`npm ci --omit=dev`); a lock that only appears on the machine is a missing file in
  the repository.
- A new manual step of an installation goes into the script first, the README explains it.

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

## Secret files

A key file is accepted with `600` of the service user or `640` with a group the service process is in (primary or
supplementary): `root:<service group> 0640` keeps the file out of the service's write reach. Writing by the group,
any access of others, reading by a group the service is not in — a settings error naming exactly that.

## Journal lines

`time`, `level` and `event` belong to the line; a field of an event never replaces them (a report's own time is
`snapshotTime`, not `time`).
