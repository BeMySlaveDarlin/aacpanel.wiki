# Install

One command, on a machine of the Debian and Ubuntu family with systemd:

```bash
git clone https://github.com/BeMySlaveDarlin/aacpanel ~/aacpanel && ~/aacpanel/install.sh
```

`install.sh` downloads the Go that `go.mod` names into
`~/.cache/aacpanel-install`, checked against the checksum go.dev publishes,
builds the installer with it and hands over. The installer looks the machine
over, asks its questions, shows a plan — and changes nothing before you approve
it. Then it goes step by step, each step checked on the machine before the next
begins, and writes every change into a manifest before making it, so that
[removing the panel](Removing-the-panel) takes back exactly that.

The whole of it — every flag, every diagnosis, and every step written out to be
done by hand or by an agent where the installer cannot run — is
[`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md)
in the repository.

## Before you run it

- **The clone stays where it is.** The collector and the hooks of claude run
  straight from the tree: moving it is a reinstall. It belongs to you, lies on a
  disk rather than tmpfs, and its path has no spaces or quotes.
- **Run it as the user whose sessions the panel manages**, not as root.
- **One step runs as root**, in one sudo, and it is one file to read before you
  say yes: `deploy/install/root.sh`. Without sudo of your own, answer No there —
  the run stops with the command for an administrator and goes on once it ran.
- **claude** is found with `command -v claude`, or in `~/.local/bin/claude`
  when that is not on `PATH` yet. Where there is none, the installer offers
  Anthropic's native installer — the script `https://claude.ai/install.sh`,
  which it downloads itself and runs as you, never as root — and claude lands
  in `~/.local/bin/claude`. The script downloads claude with curl or wget: on a
  machine with neither, the root step installs curl with apt along with the
  rest. Signing in can wait: the installer offers the terminal for it.
- **Decide where the panel is opened from** — this machine, Tailscale, the home
  network with a certificate, your own domain. See
  [Network and access](Network-and-access): the choice decides where the
  passkeys live, and moving them later voids every key enrolled.

docker, compose, tmux and jq it offers to install with apt when they are
missing, and claude with its native installer.

## What it asks

Blocks of questions, a tab a question, the way Claude Code asks. The first
option is what the machine gives, with where it came from; Enter all the way
takes the suggested answers.

| Block | What it decides |
|---|---|
| Prerequisites | only for what is missing: whether the root step installs it with apt, or, for claude, the native installer as you |
| This machine | the name of the host, the home session, where projects live, the state directory |
| Session windows | the terminal a window to a session opens in, whether it opens on start, the display, the locale — the first three only where there is a display |
| Claude | what starts claude, which accounts the panel serves, whether sessions live on the stream or in tmux |
| Sign in | an account not signed in: now, with the terminal handed to claude, or later |
| Kit | what goes in besides the panel — see below |
| Access | the questions of each way in the kit holds, and whether the live terminal is shown to other devices |
| More settings | only when asked for: probes of local services, the contact for pushes, how long a sign-in lasts |
| Map | the name of each account's contour, a first group, its projects |

**The kit** is one list. Three parts are the panel itself and do not come off:
the question relay, the limits snapshot, the panel's tools. Five are checked for
you: copies of published pages, the brief reminder, the context cap, the
checklist nudge and the self-restart. The rest waits to be asked for: the prompt
stamp, the cost snapshot, the weekly docker cleanup, the three ways in besides
this machine, and the test database for `make check`. What each part is:
[Hooks and scripts](Hooks-and-scripts), [The panel's tools](Panel-tools).

## How it looks

What is done goes into the terminal's scrollback and stays there; only the
bottom part lives. The check of the machine:

```
⏺ Check the machine
  ⎿  ✓ Ubuntu 24.04.3 LTS · x86_64 · systemd 255
     ✓ docker 27.5.1 · compose 2.33.1 · system daemon
     ✓ claude 2.1.283 · ~/.local/bin/claude
     ⚠ tmux is missing: sessions live in it, and without it the executor turns
       off every action on sessions. The installer offers to install it.
     ✓ ports 8776, 8777, 8443 are free
     … +7 checks (ctrl+o to expand)
```

The plan, with where every value came from:

```
╭─ Install plan ───────────────────────────────────────────────────────────────╮
│ As root — one sudo                                                           │
│   · apt install tmux                                                     new │
│   · /var/lib/aacpanel, owner dev                                         new │
│   · aacpanel-agent@.service, enabled for dev                             new │
│   · linger for dev                                                       new │
│ As you                                                                       │
│   · ~/bin/aacpanel-exec, built with the installer's Go                   new │
│   · aacpanel-exec.service, user unit                                     new │
│   · compose: aacpanel, aacpanel-db, socket-proxy                         new │
│   · map: contour personal (~/.claude)                                    new │
│ In claude settings — ~/.claude/settings.json                                 │
│   · question hook · status line before yours · MCP server                    │
│ Values                                                                       │
│   host lab (hostname) · home session lab (host name)                         │
│   …                                                                          │
╰──────────────────────────────────────────────────────────────────────────────╯
```

The part as root is framed on its own, with the command whole, what it does, and
"Show the script first". A long step shows its last lines and the list of steps;
Ctrl+O opens everything it printed. A step that fails stops the run with a
diagnosis in a line and what to do about it, and the run goes on from that step
once it is fixed — every step looks at the machine first and passes by what is
in place. Ctrl+C while it asks leaves the machine as it was; while a step works,
it stops after that step.

**Without a terminal** — a script, CI, an agent — every question has a flag, and
`--yes` takes the suggested answer of the rest:

```bash
./install.sh --yes --plain --transport tmux --no-windows --kit +stamp,-cap
```

`--plain` asks nothing of its own. With a terminal at the input it still hands
the part as root to sudo, which asks for its password there; without one, sudo
has to go through without a password, or the run stops with the command for an
administrator.

`./install.sh plan` asks the same and shows the plan without changing anything;
`./install.sh demo` walks the whole install on a made-up machine.

## What appears on the machine

| What | Where | Without it |
|---|---|---|
| `aacpanel` | container | there is no panel |
| `aacpanel-db` | container, Postgres | the service will not come up |
| `aacpanel-socket-proxy` | container | the container tree is empty |
| `aacpanel-agent` | systemd **system** unit, python from the working tree | every screen is empty |
| `aacpanel-exec` | systemd **user** unit, the Go binary `~/bin/aacpanel-exec` | the panel only shows, not a single button |

Smaller traces: the machine description `/var/lib/aacpanel/host.env`, the
secrets in the clone's `.env`, the kit in the `settings.json` of every claude
account and the panel's server in each, linger for your user, the executor's
state under `~/.local/state`; with the kit's docker cleanup, the user timer
`aacpanel-docker-gc.timer` and its service; and claude in `~/.local/bin` where
the installer put it there. The installer's own account — the manifest, the
journals of its runs, the copies of the files it changed — lies in
`~/.local/state/aacpanel-install`.

## What comes next

- The code of the first device ends the install — see
  [First sign-in](First-sign-in).
- `./install.sh check` walks the chain the panel works through, a line a link;
  `--session` opens a test session through the executor and closes it.
- `./install.sh enroll` gives a code for another device.
- Codex threads beside claude take two keys of `host.env` and the panel's
  server in each codex home, by hand — see [Codex sessions](Codex-sessions).
- [Updating](Updating) is `./install.sh update`.
- [Removing the panel](Removing-the-panel) is `./install.sh uninstall`.
