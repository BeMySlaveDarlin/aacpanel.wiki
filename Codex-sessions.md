# Codex sessions

Beside claude the panel runs codex, OpenAI's agent for the terminal. A codex
conversation is a **thread** of the app-server daemon of its codex home, which
serves every client of that home at once — codex's own terminal, an editor, the
panel. The daemon plays the part a [holder](Sessions-on-the-stream#the-holder)
plays for claude: it outlives its clients and keeps the turn and the requests
that wait for a person. The panel is one more client of it, not its owner; the
executor keeps one connection to each home's daemon, over its control socket.

A codex thread stands on the same lists as a claude session, its feed is read
the same way, and it is answered from the same screen. The panel does to it
what codex's protocol does, and refuses every other action by name.

## What the machine needs

| What | Without it |
|---|---|
| codex | no codex sessions; claude's do not need it |
| `AACP_CODEX_HOMES` in `host.env` | the panel watches `~/.codex` alone |
| `AACP_CODEX` in `host.env` | the panel runs the standalone codex, `~/.codex/packages/standalone/current/bin/codex`, where it is, and `codex` from the executor's `PATH` otherwise |
| the panel's hooks and server in each codex home | codex in a terminal and the runs of `codex exec` have none of the panel's tools, and their questions do not reach the phone — see [The panel's tools](Panel-tools#under-codex) |

Where codex is found, the [installer](Install) asks both keys — what starts
codex and which homes the panel watches — writes them into `host.env`, and
wires every home it names: the question hook and the prompt stamp in its
`hooks.json`, the panel's server and its tools in its `config.toml`. A home
codex has not made yet is watched all the same and wired by a run after codex
made it; a codex that came after the install is taken in by running the
installer again. By
hand, the keys go into `host.env` — `/var/lib/aacpanel/host.env`, or the one in
your state directory — and the executor and the collector read them at their
start:

```
AACP_CODEX_HOMES=<home>/.codex:<home>/.codex-profiles/work
AACP_CODEX=<path to the codex program>
```

```bash
systemctl --user restart aacpanel-exec
sudo systemctl restart "aacpanel-agent@$USER.service"
```

**`AACP_CODEX_HOMES`** names the codex homes — the directories `CODEX_HOME`
points at — joined by `:` like the claude accounts. A home is named the way a
claude account is: `~/.codex` is the personal one, any other directory its last
part without the leading dot. A home pairs with the claude account of its name
— the registry's name where the registry holds the account, the directory's
otherwise (see [Usage](Usage#how-a-session-finds-its-place-on-the-map)), so
`~/.claude-work` is `claude-work` — and, failing that, with the contour the
installer put on the [map](The-map) under that name: `work` for the same
account. So `~/.codex-profiles/claude-work` and `~/.codex-profiles/work` both
serve `~/.claude-work`. Where both are listed, the one named after the account
wins and the other stands as a contour of its own; of two homes of one name,
the first listed. A contour renamed on the map after the install pairs only by
its account's name, since the host does not read the map. A contour gets codex
only while its home is there.

**`AACP_CODEX`** names the codex program the panel starts a home's daemon and
codex in tmux with. The panel sets `CODEX_HOME` itself, so a wrapper that picks
the home by the directory overrules it: on a machine with such a wrapper,
`AACP_CODEX` names the codex program itself, or New waits for a daemon in a
home that never gets one and says so.

## Starting one

**Agent** — Claude Code or Codex, Claude Code where nothing is said — is a
launch parameter of a contour and a project: what New of the project starts.
The codex keys — where it lives, the model, the effort, the approvals, the
sandbox — sit under the **Codex** tab of the settings page; see
[Launch parameters](Launch-parameters#the-agent-and-the-codex-tab).

**The sheet that confirms New offers both agents**, the project's marked
**project** and taken already, so **Open** alone starts what the map says. The
other one picked there is for that start alone: the map stays as it was, and
the next New offers the project's agent again. Codex is switched off on the
sheet, with the reason under it, where the contour has no codex home or the
project is not on the map.

New of codex starts a thread in the daemon of the project's contour, in the
project's directory, with what the map chose and the panel's server beside the
servers of the home; the home's `config.toml` decides the rest. The session is
named `codex-<8 hex>`, after the tail of the thread's id, and the screen opens
it as it opens a claude session. Where it lives is the map's **Where it lives**:

- **Daemon** — the panel is the thread's client, holds it until it closes it,
  and sends the project's first message as its first turn.
- **tmux** — codex resumes the thread in a tmux session under the project's
  session name, started through the launcher as claude is: `codex resume <id>
  -C <directory>`, the home in `CODEX_HOME`, the first message as its prompt.
  The thread is named after the project's session, and the choices of the map
  are not passed again as flags: the thread has them from its start.

A thread another session had the panel open stands under that session on the
lists, a step in, as a claude session opened that way does, and is taken from
under it from its menu. A **codex helper** a session opened with `session_open`
lives in the daemon with no first message, takes its task as a letter and
hands its last message of every turn back to that session — see
[The panel's tools](Panel-tools).

**The panel starts the daemon where none runs** — `codex app-server daemon
start` with the home in `CODEX_HOME`, in a transient unit of its own, so it goes
down with neither the executor nor the session that asked. A daemon that puts
up no socket in that home is named in the answer: most often a program that
chose the home by itself.

## Updates

**The panel updates the standalone codex** — the one under
`~/.codex/packages/standalone`, which `AACP_CODEX` has to name where it is set.
The installer puts the user timer `aacpanel-codex-update.timer` in place, which
asks the executor every six hours, and **Update now** on the Machine page does
the same at once. The executor pins the release of codex's channel, installs it
beside the one in use and the same release into the daemon package of every
home, and runs the protocol check of `make codex-contract` on it: a release
that fails goes back to the one before and leaves the daemons alone. A daemon
is restarted on the new release only while nothing in it works — a running
turn, or activity the panel cannot tell, keeps it waiting for the next run of
the timer or the button, and the Machine page names the contour that waits. A
home with no daemon running takes the new release at its next start. The
release in use and the one before are kept for a way back; older ones go once
their daemon has restarted.

A daemon that runs a release the protocol was not checked against, and the
verdict of a check, are a push of the kind **codex**, once a release — see
[Alerts and pushes](Alerts-and-pushes).

## In the conversation

Its row says **daemon** where a claude session says tmux or stream, and the
word **Codex** opens the line of its model.

| What | The action behind it |
|---|---|
| write a message — a turn on a free thread, into the turn that runs on a busy one, the panel's queue where that turn takes none; take it back while it waits there | `session.send`, `session.unqueue` |
| send a file — a picture into the turn, any other file as its path | `session.file` |
| answer an approval, a grant of permissions, a question, a form; put a question away; decline all that waits | `session.permit`, `session.answer`, `session.dismiss`, `session.escape` |
| stop the turn | `session.stop` |
| pick the model and the effort, what codex may do, Plan first | `session.set` |
| compact, review, a goal; stop the background processes, all or one | `session.command`, `task.stop` |
| stop an agent the thread started | `agent.stop` |
| stop an observer, cancel an alarm the thread asked the panel for | `observer.stop`, `alarm.cancel` |
| reconnect the thread's MCP servers, from the row of the panel's own: the thread leaves the daemon and comes back in with every server started anew, so it takes the tools of an updated executor — refused while a turn, a background process, an agent or a goal is at work | `session.mcp` |
| save a secret the thread asked for | `secret.put` |
| take the thread from under the session that opened it | `session.detach` |
| rename the thread, close the session | `session.rename`, `session.close` |

**What codex asks to be allowed is the permission dock.** A command, a change
to files and a call of a tool of a server are titled as claude's are — `Bash`,
`Edit`, the tool's name; what claude never asks is titled in words: **More
access than the sandbox gives**, granted for the turn, for the session or not
at all, and **An MCP server asks** — a yes or a no, or a page to open, its
address a link under the request. The options are codex's own decisions, in
its order, and the first answer of any client wins: an answer in codex's
terminal closes the request on the phone. A form an MCP server asks through
codex is the question sheet. A check only codex can make of the person, a form
larger than the sheet shows and a mode the panel does not know are refused.

**Codex asks questions two ways.** In plan mode it waits: the question is the
sheet of a claude question, a note beside a pick as codex's own clients mark
one, and putting it away tells codex the person will answer in the
conversation. Outside plan mode it asks and goes on: the question is a card of
the feed with its options. A tap answers it into the turn that runs, or starts
a turn on a free thread; words typed in the composer while it hangs are its
answer the same way, and the card closes as they leave. Until an answer comes
the row says the thread asks and a push goes out, as for a claude question.

**A message to a busy thread goes into the turn that runs**, as claude takes
one written during a turn: codex reads it at the next step of that turn. A turn
that takes no message — a review, a compaction, or one the daemon has not
listed yet — leaves it in the panel's queue, and so does a message that has one
waiting before it, so that none overtakes another; the queue hands it to the
first turn that takes it, or starts a turn with it once the thread is free. The
queue is kept on the disk: it outlives a dropped connection and a restart of
the executor, and goes with its thread when the thread is closed or unloaded.

**The band under the composer** holds what a running thread takes from the next
message on: **How codex thinks** — the model and the effort, from the catalogue
of the home's daemon — and **What codex may do** — **Read only**, **Ask**, or
**Approve for me**, where a second pass of codex checks each request instead of
you — with **Plan first** beside them. Full access is not offered: it is chosen
at the start or in codex itself, and a thread whose settings match none reads
**Custom**. **Thread** holds **Compact**, **Review** — of the uncommitted
changes, against a branch, of a commit, or by your own words, a turn of its own
and so refused while one runs — **Rename**, and **Goal**, which codex works
towards turn after turn until it is met, paused or its token budget is spent.
**MCP servers** and **Skills** are shown read-only, set in codex's own config;
the panel's server offers the reconnect.

**Under the composer** two chips count what the thread has in flight: the
background processes it left running, each with a stop and **Stop all**, and
the agents it started; a third, while there is any, counts the observers and
alarms it asked the panel for, each with its stop or cancel. An agent is listed as a claude subagent is — its name,
role and model, how it stands and since when, how full its context is — opens
its own thread, and is stopped while it runs a turn: the turn in its thread is
interrupted, and the agent waits for a task more. While the agents work on
after the thread's own turn is over, the bar says so and a message starts a
turn at once.

**The feed is the thread's rollout**, the file codex writes for every thread
under the home's `sessions`, read by the collector as a claude transcript is:
messages, summaries of reasoning, commands with their output, changes of
files, the plan, a review and its findings, the goals, the questions with their
answers; a picture codex looked at, a web search with what it looked for, a
wait it set itself, what a hook put into the turn; a card of each agent it
started, the calls to its agents, and the last answer of an agent as a letter
from it. The words codex sends its agents are not shown, only to whom they
went. A review runs in a thread of its own; the feed shows its work and none of
its words, which codex says to itself.

**The executor stays blind to the conversation.** The daemon's notifications
that carry it are turned off at the handshake, and the executor keeps only the
words a person decides on or gives — an approval's command, a question, a name,
a goal, the queue.

**The name.** A thread reads by the name the panel gave it — a rename, or the
project's session at a start in tmux — while codex calls it so; by the session
of its project otherwise; and as `codex-<8 hex>` where no project holds it. Its
pushes are titled the same way. The title codex's terminal gives a thread is
not shown, since the protocol does not tell it from a person's name. Actions
find the thread by `codex-<8 hex>` whatever it reads as.

**The panel's tools.** A thread the panel starts keeps a checklist, publishes
briefs, calls the person, asks for secrets, keeps observers and alarms and
closes the sessions it opened as a claude session does, without asking before
each call; its checklist stands on its row and in its conversation, and a saved
secret reaches it as a message. A letter to a thread is a message of the panel,
drawn in the feed as a letter; a letter from one, the opening of a session and
the start of an observer ask the person first, and a letter is answered with a
letter of its own. See [The panel's tools](Panel-tools#under-codex).

**A close lets the thread go.** The turn that runs breaks off, the panel leaves
the thread, and codex in tmux closes with its tmux session. The daemon unloads
the thread once no client is left, and `codex resume` brings it back.

## What the panel sees without starting it

- **Every thread a daemon has loaded**, whoever started it — codex's terminal on
  the daemon, an editor — listed every two seconds. The panel joins one only
  while an approval or a question waits, a turn it started runs, or its queue
  holds a message, and leaves once nothing waits: a client that stayed would
  keep every thread it ever saw loaded. A thread the panel only reads shows its
  model and effort and no mode until the panel joins it. An agent's thread and
  the thread a review runs in get no row of their own.
- **A codex no daemon serves**, found by its process — codex in a terminal with
  its server of threads built in, or a run no live session started. It stands
  on its own as **outside** and is only read, as a claude typed into a terminal
  is.
- **A run of `codex exec`** a claude session started stands among that
  session's agents with the word **Codex**, named by `CODEX_AGENT_ROLE`, at work
  while its process lives, with no stop, the rollout as its feed. Once over it
  stays there as done, found by the shell call that started it and named by the
  call's description. The price: runs started in the same second may swap their
  names, and a call that stays out for hours can take a thread no other call
  claims.
- **The archive** holds codex's conversations beside claude's, a contour at a
  time: the threads of codex's terminal and of the daemon's clients, read from
  each home's state database — not the runs of `codex exec` and not the threads
  of agents. A row keeps no words: it says the model and the tokens spent.
  **Resume** joins the thread in the daemon of its contour and holds it, a live
  session again; no daemon is started for it.

## Context and limits

The daemon tells how full a thread's context is after every request, and the
row and the header show it. The limits of the account are read when the
executor connects and every five minutes, and stand on the contour's row of
limits beside claude's as **Codex · 7 days** — codex's week — with a word when
codex says the limit is reached; an account on a key rather than a plan has
none to tell. The token counts of [Usage](Usage) come from claude's
transcripts: a codex thread's tokens are not among them.

## What it does not do

- **A restart.** The daemon keeps the thread and no process of the panel's is
  there to start again: close it and start another with New. The context cap
  and Auto restart are claude's keys, and a restart of a claude session of a
  project whose agent is codex is refused as well.
- **A kill, a move** between tmux and the stream, a window on the host desktop,
  the session terminal, Remote Control.
- **A question aside, a command after `!`**, claude's slash commands.
- **Switching an MCP server or a skill**: both are codex's config.
- **Restarting itself or keeping a role** from the thread: the panel's server
  under codex has neither tool.

## When the panel is down

The way back is codex itself: `codex resume <id>` in a terminal joins the same
thread on the same daemon, loaded or not, whoever else follows it. Without
`-c`: given a configuration override — the effort among them — codex refuses a
thread the daemon holds loaded, says the conversation is open in another app,
and succeeds only once the daemon has unloaded it, a minute after its last
client left. The id is under **Session** among the tools of the conversation;
codex in tmux is reached with `tmux attach -t <session name>`.
