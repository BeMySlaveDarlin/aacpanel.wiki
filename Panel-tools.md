# What a session gains: the panel's tools

The panel gives a session its tools over MCP: one server, `aacpanel`, which is
the executor started as `aacpanel-exec -mcp`. The model calls a tool of it as
`mcp__aacpanel__<tool>`.

| Tool | What it does |
|---|---|
| **`checklist`** | the session's list of steps, shown to the person over the composer, on the desk and on the card of the sessions list. It belongs to the place the session works in — the account and the directory — so a session started again there finds it |
| **`role`** | the session's role in its project: a short text, at most 500 characters, that tells it from the other sessions working in the same repository. It is kept by the account, the repository and the session's name — a worktree shares the repository of its checkout — so it outlives a restart, a close and an open under the same name. The session sets it itself, the session that opens it gives it through `session_open`, and the person sets it from the tools of the conversation; it stands on the session's row. Called without a text it reads the role, and an empty text clears it |
| **`brief_publish`** | publishes a long piece with questions in it, read in the panel at whatever length it takes; the answers come back as an ordinary message — see [Briefs](Briefs). Called without a document it returns the rules of writing one |
| **`brief_delete`** | takes a brief of the session's directory off the shelf |
| **`notify`** | the session calls the person to it: one line arrives on the phone as a push that opens that very session, stands in the conversation as a card, and marks the session in the lists with a bell until the person opens it on any device. It is not a question — nothing waits for an answer and the turn goes on |
| **`secret_ask`** | asks the person for a credential without the value entering the conversation: a card in the feed opens a notepad the session prepared, the host saves what is typed to a file only its owner reads, and the session gets the path — see [Secrets](Secrets) |
| **`request`** | leaves the person a task for their own hands — run a command on another machine, sign in, flip a device, approve something elsewhere: a title, steps in Markdown with commands in code blocks, and whether the session waits on it. It pushes to the phone always, stands in the conversation as a card the person answers **Done** or **Can't** with an optional note, and the answer comes back to the session as a message; the session withdraws its own open request with its id. Not for a question that blocks (the client's question tool), a mere call (`notify`) or a credential (`secret_ask`) |
| **`session_restart`** | restarts the session as its project from the map: the project's launch, its contour, and the message after a restart as the first. With `continue` it goes on with the same conversation and takes `intent`, the message the session writes itself — what it was doing and its next step — which comes first in the resumed conversation; without it nothing is restarted. See [When a session restarts itself](Restarting-a-session) |
| **`session_open`** | opens a session of the machine on the person's word: `dir` is a project of the map, a directory inside one or a worktree of one — one made a moment ago, or kept beside its repository, included — and the account and the launch are the map's. `agent` starts claude or codex for this once over the project's own, and a codex helper takes `model`, `effort`, `sandbox` and `writableRoots` for this start alone. `resume`, the id of a closed claude conversation, brings it back where it ran, under the name it had unless `name` is given. `role` gives a claude session its role. A session opened from a session of the same project stands under it. It carries no words for the new session — work goes to it as a letter |
| **`session_close`** | closes the session that calls it, on the person's word or when the session was opened for one job and the job is done; with `name`, a session this conversation opened through `session_open` |
| **`observer_start`**, `observer_list`, `observer_stop`, `observer_tail` | the session hands the panel a command to watch; the host keeps it in a unit of its own and wakes the session with a letter on every line, on a line that matches, or when the command ends. An observer belongs to the session that started it and ends with it; while its command runs it holds off a restart and a close of the session, the one past the context cap included, unless the person says to go on anyway |
| **`alarm_set`**, `alarm_list`, `alarm_cancel` | the session asks the host to wake it with a letter at a moment — a span from now, a time of day on the host's clock, a moment in RFC 3339 — and, with `every`, again every so long; the note it left itself comes first in every letter. An alarm runs nothing and holds off neither a restart nor a close. It outlives a restart of the panel — a ring due while the panel was down comes once it is back and says it is late — and ends with its session. A repeat is a minute apart at least, the first ring a week ahead at most, and a session keeps ten |
| **`send_to_session`** | lists the live sessions of every account on the machine, codex threads among them, and sends a letter to one of them, which reads it as a letter from another session and never as its person's words |

**A letter of an observer or an alarm wakes a session wherever it lives.** A
session on the stream takes it through its holder, a codex thread through its
daemon, and a session in tmux has it typed into its composer, with its origin,
after the panel has read the pane. An open dialog or a screen the panel cannot
read gets no keys: the wake is refused and tried again a bounded number of
times. The feed heads such a letter as the alarm's or the observer's, by its
name, not as an agent's.

**A codex helper reports after every turn.** A session opens one with
`session_open` and `agent` codex, then sends it the task with
`send_to_session`. The helper lives in the daemon of its contour, with no
first message, approvals off (`never`), and `workspace-write` with the network
on unless `read-only` is chosen; extra writable directories are named in
`writableRoots`, nothing is added on its own. Its last message of every turn —
finished, failed or interrupted — comes back to the session that opened it as
a letter, and a long one as the path of a file. A letter back gives it the next
turn, and `session_close` with its name closes it. The reports reach a parent
that lives on the stream or a codex thread in the daemon; a parent in tmux, or
one that is gone, gets none.

The server's word to a session, in its system prompt, carries a line from every
tool saying when to reach for it, since the tools of a server are often deferred
and their descriptions unread. Claude keeps 2048 UTF-16 units of that word by
default and cuts the rest mid-sentence. The launcher lifts the ceiling to 6656
with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` in the environment of every
session it hands the tools — claude holds the description of every tool of
every server to the same ceiling, so those are lifted too — and the lead and
every line fit the lifted ceiling, even with the longest role, the longest
checklist the tool takes and three of the longest brief titles; a test holds
that.

**A session learns its role from that word at its start.** Claude keeps the
word a conversation started with — a resume or a reconnect of the server does
not read it again — so a role set on a live session, or one set before a
resume, reaches the model through the [prompt stamp](Hooks-and-scripts): the
stamp says the role once a conversation, again when it changes or the
conversation is compacted, and once that it is gone when it is cleared.

The rules of writing a brief that `brief_publish` returns are the shipped ones,
followed by the machine's own guide, which the panel keeps in its database and
the person edits in **Settings → Briefs**. Every call reads the guide afresh
from the panel's local listener; with the panel out of reach the shipped rules
come alone, with a word that the machine's were not read. At its first start
the panel imports `${XDG_CONFIG_HOME:-~/.config}/aacpanel/brief-guide.md` once,
where it exists. A checklist nobody has sent for thirty days is swept when a
server starts.

## A session the panel starts

Every session the launcher starts, in the console or on the stream, gets the
server on its command line (`--mcp-config`), unless the **Panel tools** launch
parameter of its contour or project is off. Fifteen tools are allowed by name,
so a call of one never waits on a person: the checklist, `role`,
`brief_publish`, `brief_delete`, `notify`, `secret_ask`, `request`, `session_close`,
`observer_list`, `observer_stop`, `observer_tail`, the three alarm tools, and
`session_restart` — the restart past the context cap is done with nobody at the
screen. Each touches only the session itself or what it started. Three ask, as
any tool nobody allowed does: `session_open`, which spends an account's limits,
`observer_start`, which runs a command on the host, and `send_to_session`,
which puts words before another agent.

## A session started by hand

A session started in a terminal, not by the panel, gets the same tools from its
account. The [installer](Install) gives every account it serves the server —
Panel tools is a part of the kit that does not come off — and allows the
fourteen tools of that part in the account's `permissions.allow`, plus
`session_restart` while Self-restart stays checked, as it is unless you take it
out. It also writes `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH=6656` into the `env`
of the account's `settings.json`, so a claude started by hand keeps the panel's
word whole. It adds the server with claude's own command and only reads
claude's `.claude.json`, which claude rewrites all the time.

By hand, one command an account adds the server at the user level, for every
project of that account:

```bash
claude mcp add --scope user aacpanel -- <home>/bin/aacpanel-exec -mcp
CLAUDE_CONFIG_DIR=<account> claude mcp add --scope user aacpanel -- <home>/bin/aacpanel-exec -mcp   # every other account
claude mcp get aacpanel          # Scope: User config, Status: Connected
```

- **The name is `aacpanel` and no other**: the tool names and the permission
  rules below depend on it.
- **A state directory other than `/var/lib/aacpanel`** is told to the server
  after the name: `-e AACP_STATE_DIR=<state>`.
- **A second `add` of the same name is refused**: a new path goes in after
  `claude mcp remove aacpanel -s user`.
- **A session started by hand keeps 2048 units of the server's word**, claude's
  default, and past them loses the lines of the last tools: it gets the panel's
  ceiling with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH=6656` in the environment
  claude starts in, or in the `env` of the account's `settings.json`.
- **A session the panel starts in such an account still has one server.**
  claude keeps one server of a name, and the launcher's, given on the command
  line, takes the place of the account's: the tools are there once.

Such a session is allowed nothing of the server until the account says so, in
`permissions.allow` of `<account>/settings.json` — the lines the installer
writes:

```json
{"permissions": {"allow": [
  "mcp__aacpanel__checklist", "mcp__aacpanel__role",
  "mcp__aacpanel__brief_publish", "mcp__aacpanel__brief_delete",
  "mcp__aacpanel__notify", "mcp__aacpanel__secret_ask", "mcp__aacpanel__request",
  "mcp__aacpanel__session_close", "mcp__aacpanel__observer_list",
  "mcp__aacpanel__observer_stop", "mcp__aacpanel__observer_tail",
  "mcp__aacpanel__alarm_set", "mcp__aacpanel__alarm_list",
  "mcp__aacpanel__alarm_cancel", "mcp__aacpanel__session_restart"]}}
```

These are the fifteen the panel allows in its own sessions. The restart among
them keeps a restart past the context cap from waiting on a permission prompt;
the price is that the model restarts its own session without asking whenever it
decides to.

## Under codex

A [codex thread](Codex-sessions) gets the same server with all its tools but
two, `role` and `session_restart`. The restart is claude's — the daemon keeps
the thread, and the panel refuses it — and a role is a claude session's word
about itself. A thread opens sessions as a claude session does, codex helpers
among them, and closes the ones it opened. One codex serves many threads, and
the server takes the thread that calls from the call itself: the checklist is
kept by the thread, its briefs, calls, secrets, observers and alarms go under
it, and a call that names no thread the codex holds is refused. A letter from a
thread is signed `codex-<tail> — <contour> — <directory>`; a codex has no socket
to be answered at, so an answer is a letter of its own.

**A thread the panel starts** gets the server in its configuration at its
start, with codex's approval mode `approve` on every tool a claude session is
allowed that codex has: codex asks the person before any other call of a tool
of a server, so the checklist would ask before every update. The letter, the
open and the start of an observer still ask.

**The threads of codex in a terminal and the runs of `codex exec`** read the
server from the home's `config.toml`. The installer writes it into every codex
home it wires — the homes `AACP_CODEX_HOMES` names — as `[mcp_servers.aacpanel]`
with the executor as its command, and lets the same tools through a tool at a
time, since the mode of the whole server would let the letter through too:

```toml
[mcp_servers.aacpanel]
command = "<home>/bin/aacpanel-exec"
args = ["-mcp"]

[mcp_servers.aacpanel.tools.checklist]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.brief_publish]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.brief_delete]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.notify]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.secret_ask]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.session_close]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.observer_list]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.observer_stop]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.observer_tail]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.alarm_set]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.alarm_list]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.alarm_cancel]
approval_mode = "approve"
[mcp_servers.aacpanel.tools.request]
approval_mode = "approve"
```

Such a thread asks the person before every other call of a tool of the server,
and a run that may not ask (`approval_policy = "never"`) has the call refused. A
home whose runs may not ask and still write letters lets the letter through the
same way, `[mcp_servers.aacpanel.tools.send_to_session]`. A run started with
`--ignore-user-config` reads no `config.toml` and gets the server only from its
own command line:
`-c 'mcp_servers.aacpanel.command="<home>/bin/aacpanel-exec"' -c 'mcp_servers.aacpanel.args=["-mcp"]'`.

## Where the tools reach

The server finds the claude it serves through its parent process, and names the
session by that claude's conversation and directory — never by anything the
model says. A brief therefore lands on the shelf of the session that published
it, and a restart or a letter comes from the session that asked.

| Tool | Reaches |
|---|---|
| `checklist` | a file of the place in the owner's state, `~/.local/state/aacpanel/checklists/` |
| `role` | a file of the session in the owner's state, `~/.local/state/aacpanel/roles/` |
| `brief_publish`, `brief_delete` | the collector's `brief.sock`; the machine's guide for briefs is read from the panel's local listener |
| `notify` | the collector's `notify.sock`; the card is drawn from the call in the transcript, and the service keeps the last call of each conversation and whether the person has opened its session since |
| `secret_ask` | the collector's `notify.sock`, to call the phone; the card is drawn from the call in the transcript, and the panel keeps nothing of the request |
| `session_restart`, `session_open`, `session_close`, `send_to_session` | the panel's local listener (`AACP_PANEL_URL`, `http://127.0.0.1:8777` by default), as the actions `session.restart`, `session.open` or `session.resume`, `session.close` and `session.letter` |
| `observer_*`, `alarm_*` | the executor's own socket `$XDG_RUNTIME_DIR/aacpanel-observers/sock`, never the panel's listener: an observer runs a command, and the service must not be able to start one. The panel's journal only records what was started |

**The restart goes through the panel on purpose.** A project session has to come
back with the project's parameters, and those live in the map; a session in the
feed has no tmux pane to respawn, only the pipes its holder keeps. With the local
listener switched off, a session cannot restart itself, nor write to another.

**Nothing is restarted while the session's work goes on.** Its agents, workflows,
background commands and observers end with it, so while the collector sees any of
them at work the tool says what is at work and restarts nothing; `anyway`
restarts all the same, and only on the person's word. An alarm and a wake-up
the session set run nothing and do not count.

**A letter goes only to a message socket.** Typed into a terminal or sent on the
stream, the same words would reach the recipient's model as its person's. A
recipient without a socket is refused.

## The sockets of the collector

Data from a session is taken by the host, not by the process that faces the
internet. These sockets live in the collector's runtime directory, and the hooks
and tools of the sessions dial them:

| Socket | Carries | Who dials it |
|---|---|---|
| `ask.sock` | a session's question | the question hook |
| `brief.sock` | a published brief and its removal | `brief_publish`, `brief_delete` |
| `notify.sock` | a call to the person | `notify`, `secret_ask` |
| `page.sock` | a copy of a published artifact | the artifact hook |
