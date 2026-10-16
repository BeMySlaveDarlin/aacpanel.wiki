# What a session gains: the panel's tools

The panel gives a session its tools over MCP: one server, `aacpanel`, which is
the executor started as `aacpanel-exec -mcp`. The model calls a tool of it as
`mcp__aacpanel__<tool>`.

| Tool | What it does |
|---|---|
| **`checklist`** | the session's list of steps, shown to the person over the composer, on the desk and on the card of the sessions list. It belongs to the place the session works in — the account and the directory — so a session started again there finds it |
| **`brief_publish`** | publishes a long piece with questions in it, read in the panel at whatever length it takes; the answers come back as an ordinary message — see [Briefs](Briefs). Called without a document it returns the rules of writing one |
| **`brief_delete`** | takes a brief of the session's directory off the shelf |
| **`notify`** | the session calls the person to it: one line arrives on the phone as a push that opens that very session, stands in the conversation as a card, and marks the session in the lists with a bell until the person opens it on any device. It is not a question — nothing waits for an answer and the turn goes on |
| **`secret_ask`** | asks the person for a credential without the value entering the conversation: a card in the feed opens a notepad the session prepared, the host saves what is typed to a file only its owner reads, and the session gets the path — see [Secrets](Secrets) |
| **`session_restart`** | restarts the session as its project from the map: the project's launch, its contour, and the message after a restart as the first; with `continue` it goes on with the same conversation — see [When a session restarts itself](Restarting-a-session) |
| **`session_open`** | opens a new session of the machine as a project of the map, on the person's word: the directory names the project, the account and the launch are the map's, and `agent` starts claude or codex for this once over the project's own. It carries no words for the new session — work goes to it as a letter |
| **`session_close`** | closes the session that calls it: on the person's word, or when the session was opened for one job and the job is done |
| **`observer_start`**, `observer_list`, `observer_stop`, `observer_tail` | the session hands the panel a command to watch; the host keeps it in a unit of its own and wakes the session with a letter on every line, on a line that matches, or when the command ends. An observer belongs to the session that started it and ends with it; while its command runs it holds off a restart and a close of the session, the one past the context cap included, unless the person says to go on anyway. Only sessions on the stream and codex threads can be woken |
| **`send_to_session`** | lists the live sessions of every account on the machine, codex threads among them, and sends a letter to one of them, which reads it as a letter from another session and never as its person's words |

The server's word to a session, in its system prompt, carries a line from every
tool saying when to reach for it, since the tools of a server are often deferred
and their descriptions unread. Claude keeps 2048 UTF-16 units of that word by
default and cuts the rest mid-sentence. The launcher lifts the ceiling to 4096
with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` in the environment of every
session it hands the tools — claude holds the description of every tool of
every server to the same ceiling, so those are lifted too — and the lead and
every line fit the lifted ceiling, even when the place holds the longest
checklist the tool takes; a test holds that.

The rules of writing a brief that `brief_publish` returns are the shipped ones,
followed by the machine's own where
`${XDG_CONFIG_HOME:-~/.config}/aacpanel/brief-guide.md` exists. A checklist
nobody has sent for thirty days is swept when a server starts.

## A session the panel starts

Every session the launcher starts, in the console or on the stream, gets the
server on its command line (`--mcp-config`), unless the **Panel tools** launch
parameter of its contour or project is off. The checklist, `brief_publish`,
`brief_delete`, `notify`, `secret_ask` and `session_restart` are allowed by name, so a call
of one never waits on a person: the restart past the context cap is done with
nobody at the screen. `send_to_session` asks, as any tool nobody allowed does —
it puts words before another agent.

## A session started by hand

A session started in a terminal, not by the panel, gets the same tools from its
account. The [installer](Install) gives every account it serves the server —
Panel tools is a part of the kit that does not come off — and allows the
checklist, `brief_publish`, `brief_delete`, `notify` and `secret_ask` in the account's
`permissions.allow`, plus `session_restart` while Self-restart stays checked,
as it is unless you take it out. It adds the server with claude's own command
and only reads claude's `.claude.json`, which claude rewrites all the time.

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
  ceiling with `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH=4096` in the environment
  claude starts in.
- **A session the panel starts in such an account still has one server.**
  claude keeps one server of a name, and the launcher's, given on the command
  line, takes the place of the account's: the tools are there once.

Such a session is allowed nothing of the server until the account says so, in
`permissions.allow` of `<account>/settings.json` — the lines the installer
writes:

```json
{"permissions": {"allow": [
  "mcp__aacpanel__checklist", "mcp__aacpanel__brief_publish",
  "mcp__aacpanel__brief_delete", "mcp__aacpanel__notify",
  "mcp__aacpanel__secret_ask", "mcp__aacpanel__session_restart"]}}
```

These are the six the panel allows in its own sessions. The restart among them
keeps a restart past the context cap from waiting on a permission prompt; the
price is that the model restarts its own session without asking whenever it
decides to.

## Under codex

A [codex thread](Codex-sessions) gets the same server with all its tools but
two: the checklist, `brief_publish`, `brief_delete`, `notify`, `secret_ask` and
`send_to_session`. The restart is claude's — the daemon keeps the thread, and
the panel refuses it — and a thread opens no new sessions, which would spend an
account's limits besides what codex starts on its own. One codex serves many
threads, and the server takes the thread that calls from the call itself: the
checklist is kept by the thread, its briefs, calls and secrets go under it, and
a call that names no thread the codex holds is refused. A letter from a thread
is signed `codex-<tail> — <contour> — <directory>`; a codex has no socket to be
answered at, so an answer is a letter of its own.

**A thread the panel starts** gets the server in its configuration at its
start, with codex's approval mode `approve` on every tool a claude session is
allowed: codex asks the person before any other call of a tool of a server, so
the checklist would ask before every update. The letter still asks.

**The threads of codex in a terminal and the runs of `codex exec`** read the
server from the home's `config.toml`. The installer gives the server to claude
accounts alone, so every codex home the panel watches gets it by hand, with
codex's own command, which writes `[mcp_servers.aacpanel]` there:

```bash
CODEX_HOME=<codex home> <codex> mcp add aacpanel -- <home>/bin/aacpanel-exec -mcp   # every codex home
CODEX_HOME=<codex home> <codex> mcp get aacpanel                                    # the command above
```

`<codex>` is the program `AACP_CODEX` names, or `codex` without it: a wrapper
that picks the home by the directory writes into another home. A second `add`
of the name replaces the first. Such a thread asks the person before every call
of a tool of a server, and a run that may not ask (`approval_policy = "never"`)
has the call refused. The home lets the tools through a tool at a time, since
the mode of the whole server would let the letter through too:

```toml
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
```

The letter is left to ask; a home whose runs may not ask and still write
letters lets it through the same way,
`[mcp_servers.aacpanel.tools.send_to_session]`. A run started with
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
| `brief_publish`, `brief_delete` | the collector's `brief.sock` |
| `notify` | the collector's `notify.sock`; the card is drawn from the call in the transcript, and the service keeps the last call of each conversation and whether the person has opened its session since |
| `secret_ask` | the collector's `notify.sock`, to call the phone; the card is drawn from the call in the transcript, and the panel keeps nothing of the request |
| `session_restart`, `session_open`, `session_close`, `send_to_session` | the panel's local listener (`AACP_PANEL_URL`, `http://127.0.0.1:8777` by default), as the actions `session.restart`, `session.open`, `session.close` and `session.letter` |
| `observer_*` | the executor's own socket `$XDG_RUNTIME_DIR/aacpanel-observers/sock`, never the panel's listener: an observer runs a command, and the service must not be able to start one |

**The restart goes through the panel on purpose.** A project session has to come
back with the project's parameters, and those live in the map; a session in the
feed has no tmux pane to respawn, only the pipes its holder keeps. With the local
listener switched off, a session cannot restart itself, nor write to another.

**Nothing is restarted while the session's work goes on.** Its agents, workflows
and background commands end with it, so while the collector sees any of them at
work the tool says what is at work and restarts nothing; `anyway` restarts all
the same, and only on the person's word.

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
