# Launch parameters

A contour and a project each hold the parameters a session of the project
starts with. The project's are laid over the contour's **field by field**; the
group is a shelf and adds no level of its own. What the rows are, what their
options mean and when a running session takes a change is one schema in the
code, and the settings pages are drawn from it — see
[Settings of the map](Settings-of-the-map).

## Where a value comes from

Every row says which layer gave its value, from the strongest:

| Layer | What it is |
|---|---|
| **project** | the project's own value |
| **contour** | the contour's default for its projects |
| **account** | the `settings.json` of the contour's account — the model, the effort and the default mode; the panel reads it and never writes it |
| **panel** | the panel's own default, where it has one — the panel tools on, the context cap at 80%, Auto restart off |
| **claude** | nothing sets it, and the row says what that leaves to |

The account layer is shown, not passed: claude reads its own settings, and
putting them on the command line would pin a project to what the account said
on the day of the launch.

## The parameters

These are the rows of the **Claude** tab, with the first message, which both
agents read. Which agent a project starts, and codex's own rows, are
[below](#the-agent-and-the-codex-tab).

| Parameter | What it does | A running session takes a change |
|---|---|---|
| **Where it lives** | **Console** — a terminal in tmux, the panel types keys and reads the screen; **Feed** — `claude -p` under a holder, answered with structure, no window on the host. The console where nothing is said. See [Sessions on the stream](Sessions-on-the-stream) | on a move between the two |
| **Model, Effort** | what the session thinks with. The list is the panel's own, and beside each alias stands the model behind it with the size of its window. Ultracode is not among the efforts: claude does not take it at launch, so a live session takes it from the composer | now |
| **Permissions** | what the session asks about — see [Permission modes](Permission-modes). The two modes that stop a session asking at all are kept if set on the host, never offered | in the feed now, in the console at the next start |
| **Remote Control** | claude's bridge to claude.ai, on only where the map says so. A console gets it as a flag of the start, a feed session from its holder right after the handshake | now |
| **First message** | goes out right after the start, to a new session and to a resumed one alike | at the next start |
| **Panel tools** | the session gets [the panel's tools](Panel-tools) — the checklist, the brief, the call, its own restart, letters to other sessions — from the panel's MCP server. On where nothing is said | on a move between the two, or at the next start |
| **Context cap** | the share of the model's window a session works up to, 50–95%, 80 where nothing is said | now |
| **Auto restart** | past the cap the session wraps up and starts afresh with the project's parameters | now |
| **Message after a restart** | the first message of the session a restart brings up, automatic or asked for; where nothing is said the session comes back without a message and waits | now |
| **Environment** | variables for the session's environment, merged key by key; the ones that would move the session into another account are refused | at the next start or on a move |
| **Extra arguments** | added to the end of the claude command, a word each; the project's list replaces the contour's. Flags the panel sets from its own parameters are refused | at the next start or on a move |

The context cap, Auto restart and the message after a restart are **not passed
to claude**: the host reads them from what the executor keeps of the map — see
[When a session restarts itself](Restarting-a-session).

## The agent, and the Codex tab

**Agent** — Claude Code or Codex, Claude Code where nothing is said — is what
New of the project starts; a session that runs keeps its agent. It and the
first message are common to both agents, every other key is one agent's, and
the settings page lays them out under two tabs: **Claude**, the table above,
and **Codex**:

| Parameter | What it does |
|---|---|
| **Where it lives** | **Daemon** — the thread lives in the daemon of the contour and the panel is its client; **tmux** — codex in a terminal in tmux, on the same daemon. Daemon where nothing is said |
| **Model** | picked from the models the codex daemon lists, never typed; without a daemon that answers, the row says why the list is empty |
| **Effort** | the efforts the daemon lists for the chosen model; one the model does not take is struck out |
| **Approvals** | **Untrusted** — asks about everything not known to be safe; **On request** — asks when the model asks |
| **Sandbox** | **Read only** — reads the machine, writes nothing; **Workspace** — writes in the project's directory, reads the rest |

A codex key left unset leaves it to `config.toml` of the contour's codex home.
Never asking and the sandbox off are kept where the map has them and never
offered, as the modes that stop claude asking are. A change of a codex key
reaches no running thread, only the next start, and a save offers it to none:
the model, the effort and the permissions of a running thread change from its
conversation. Claude's keys — the panel tools, the context cap, Auto restart,
the environment, extra arguments — do not reach a codex thread. See
[Codex sessions](Codex-sessions).

## The command, before anything starts

The settings page of a project shows, at its top, the command its next launch
runs — built word by word by the launcher's own code, with every word tied to
the parameter that put it there and the launcher's warnings beside it. For a
session in the feed it also says what the holder does past the handshake:
Remote Control on, the first message. A draft is answered the same way before
it is saved, so the line changes as the rows do.

**A save refuses what the launcher would refuse.** A value outside the schema,
an argument the panel sets itself, a variable that routes into another account —
the bar at the foot holds the save with the reason.

**After a save, the running sessions are offered the change.** For each session
of the project the page lists what it can take right away and by which action —
the model, the effort, the mode in the feed, Remote Control, a move between the
console and the feed — and what waits for its next start. Nothing is applied
unasked.

## The first message

A first message set on a contour reaches every project under it. A project that
should open into an empty conversation cancels it with an empty one of its own,
and its row says **none** from the project rather than showing the contour's.

One case drops it: a session started outside the route its contour holds. The
first message would then start work in another account, so it is not sent and
the launch report says why.

## What the panel checks before it starts anything

- **The permission mode.** claude is asked whether it takes that mode at all,
  and one it refuses stops the launch with the answer quoted. A mode that only
  fails at the first turn would be a session that dies out of sight.
- **The claude binary.** A contour routed through a wrapper starts through that
  wrapper; a wrapper named in the map and missing on disk refuses the launch
  instead of quietly falling back to the machine's own claude.
- **The environment.** The session gets the environment of the graphical
  session where there is one, so a browser started from inside it does not hang
  on a dead bus; variables of the panel's own that would leak into the session
  are dropped, and what the launch report calls a leak is exactly that.

## Where the parameters end up

They are arguments to claude and variables in the session's environment — the
map writes nothing into the account's settings. That is why a model set in the
map wins over the same field in `settings.json`: it is on the command line.
