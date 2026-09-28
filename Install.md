# Install

The step-by-step is [`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md)
in the repository — eighteen steps, written to be followed on a fresh machine.
This page is the map of it: what appears, in what order, and which steps have a
cost worth knowing before you start.

## What appears on the machine

| What | Where | Without it |
|---|---|---|
| `aacpanel` | container | there is no panel |
| `aacpanel-db` | container, Postgres | the service will not come up |
| `aacpanel-socket-proxy` | container | the container tree is empty |
| `aacpanel-agent` | systemd **system** unit, python from the working tree | every screen is empty |
| `aacpanel-exec` | systemd **user** unit, the Go binary `<home>/bin/aacpanel-exec` | the panel only shows, not a single button |

Smaller traces: the machine description `<state>/host.env`, the secrets in the
repository's `.env`, the question hook and the status line in the
`settings.json` of every claude account (and the [hooks](Hooks-and-scripts) you
choose), the panel's MCP server in the accounts whose sessions are started by
hand, the executor's state under `~/.local/state`, `loginctl enable-linger` for
your user.

## The order

1. **Dependencies** — docker with compose v2, Go, tmux, python3, jq, curl, git,
   openssl, claude, and a terminal emulator if the machine has a desktop.
2. **The clone goes somewhere permanent.** The agent and the executor are run
   from the working tree, so the path is part of the install.
3. **Decide where the panel is opened from** — this fixes the passkey domain,
   and changing it later voids every key already enrolled.
4. **The state directory and `host.env`** — what only the host knows: the
   display, the claude wrapper, the registry of contours, the roots to walk.
5. **Secrets in `.env`** — the signing key, the database password, and the
   variables of the way in chosen above. The VAPID keys of pushes are made
   by the service on its first start and kept in the database.
6. **Linger and the socket directory**, so the user units live without a login.
7. **Bring the panel up**, then create the application role in the database.
8. **Wire up claude** — the question hook and the status line at least; the rest
   of the [hooks](Hooks-and-scripts) as wanted, and [the panel's tools](Panel-tools)
   for sessions started by hand.
9. **The units**, then build and start the executor.
10. **The check**, then [the first sign-in](First-sign-in).

## The steps with a price

- **The passkey domain** (§4 of `INSTALL.md`) is baked into every key. Pick the address you
  will actually use.
- **The application role** (§9) is created by hand once; its rights are
  brought to the declared set by the service at every start.
- **The executor is built by hand** and does not travel with the image: after an
  update that adds an action, rebuild it or the button will answer "unknown
  action" — see [The executor](The-executor).
- **`AACP_TEST_DSN`** is only for running the tests; without it every test with
  a database is skipped silently — see [Development](Development).

## Updating

The whole stack, every time — see [Updating](Updating): `git pull`, rebuild the
image and bring it up, build the executor beside itself and rename it into
place, restart it, restart the collector. Migrations are applied when the image
starts; an applied file is never run again, so a change of schema is a new file
— see [Database](Database).

## Removing it

§17 of `INSTALL.md`: the containers, the units and the executor first; then,
one at a time because they are data, the volumes of the database and of the
tailnet node, the state directory, the lines in the accounts' `settings.json`,
the panel's MCP server in the accounts, the executor's state, and the linger.
