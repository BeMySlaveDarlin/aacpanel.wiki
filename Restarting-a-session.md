# When a session restarts itself

The panel never types into a session by itself, not even to save it from a full
context. A watchdog outside would have to guess whether the session can take a
keystroke right now, and a guess that lands in an open dialog is an answer given
blind.

So the guard lives **inside** the session as a `Stop` hook and speaks at the end
of a turn, when nothing can be open: past its cap the session puts its work on
disk and restarts itself with the panel's [`session_restart`](Panel-tools) tool.
The turn after the block is the finalization and is never blocked again; a
session that ignored it is told again at the end of its next turn.

## Three settings of the map

They sit in the launch parameters of a contour or a project, like any other,
and a project's value lies over its contour's. None of them is passed to claude:
the host reads them.

| Setting | Default | What it does |
|---|---|---|
| **Context cap** | 80% | the share of the model's window a session works up to, from 50 to 95 |
| **Auto restart** | off | past the cap the session wraps up and starts afresh in the same place, with the project's parameters |
| **Message after a restart** | none — the session comes back without a message and waits | the first message of the session a restart brings up, in place of the project's opening message |

**A session can carry its own messages.** **Session messages…** among the tools
of a conversation on the phone, and in the right-click menu of a session on the
desk, give that session alone a first message and a message after a restart.
They stay with its name in its repository and account across a restart, a close
and a reopen; an empty field inherits the project's, then the contour's. A
`continue` that carries `intent` still opens with the words the session wrote,
and a file of its messages the panel cannot read leaves the inherited message
and says so in the launch report.

**The cap alone restarts nothing.** It is the point to wrap up: the prompt stamp
names it in every prompt as `finalize from 160k`, a number of tokens beside the
share of the window, and raises `CONTEXT past the cap` once the session is over
it. The session, or the person, decides what to do. Only with Auto restart on
does the hook stop the session at the end of a turn.

**With Auto restart on, the context is not a topic.** The stamp names the cap as
`auto restart at 160k` and says to leave it out of replies, raises no alarm past
it, and does not speak up between prompts as the context grows. The hook tells
the session to wrap up and restart silently — not a word to the person about the
context, the cap or the restart, nor that the next session will continue.

## How the host knows

The service hands the executor the cap and the switch of every project and
contour the map knows — at its start, after every change of the map and every
few minutes — and the executor keeps them in
`~/.local/state/aacpanel/guards.tsv`, a line a place. The hook and the stamp
read that file; neither talks to the panel.

A session's place is the project directory claude names for its hooks, not the
working directory, which follows every `cd` of the agent. The closest place
above it wins, so a project inside its contour's tree has its own cap. A session
started by hand in a project directory is guarded like one the panel brought up,
and a change in the panel holds from the next turn.

The fill comes from the collector's snapshot, the same one the stamp reads. A
model whose window is not known does not trigger the hook.

Where the account has no hook, Auto restart does nothing at all. The hook is
`aacpanel-exec hook context-guard` — see [Hooks and scripts](Hooks-and-scripts).
The installer puts it into every account it serves unless Context cap is taken
out of the kit.

## What a restart does

The `session_restart` tool asks the panel over its local listener to restart the
session by its conversation. The session is closed the gentle way — the
transcript is complete — and a new one comes up with an empty context, the old
conversation staying in the archive and opening from there. A restart the
person asks for is a fresh one: the tool's word keeps `continue` for their ask
to keep the conversation, since a model left to choose takes it to spare itself
the notes a fresh start wants first.

**With `continue` the session goes on with the same conversation, and says where
it was.** The call carries `intent`, the message the session writes itself —
what it was doing and the step it takes next — and the panel sends it first in
the resumed conversation, in tmux and on the stream alike, in place of the
map's message after a restart. A `continue` without `intent` restarts nothing:
the session would come back and wait. A conversation on the stream in which
nothing was said yet has no transcript to go on with, and starts anew.

**The person restarts a session too**: from its row on the phone, and from the
menu of a right click on its row at a desk, where the home session has the
button in the corner of its row as well. A restart from a screen is a fresh one
and comes back the same way a session's own does. A codex thread has none.

**A project session comes back as its project.** The service finds the project
by the session's directory and starts it with the project's launch, under the
project's contour, with the message after a restart as its first. A restart
without them would bring the session up in another setup, possibly under
another account. It comes back in the directory it ran in: a session of a
worktree goes on in the worktree, with the launch of its repository's project —
a worktree kept beside its repository included.

**A session no project holds** is restarted only if it is the machine's home
session — the one the panel lives beside, whose launch is fixed by its
directory and its name.

**A session restarted afresh keeps the sessions it opened.** The records of its
children move to the new conversation, so it can still close them and their
reports still reach it. A session in tmux names no conversation at its start,
and its children stay with the conversation it had.

**Without the local listener** a session cannot restart itself: a session in the
feed has pipes that belong to its holder, and a restart without the map would
bring a console up without its project's parameters.

**A session started by hand** restarts itself the same way once its account has
the panel's server — see [the panel's tools](Panel-tools).

**The restart asks nobody.** The panel allows `session_restart` to the sessions
it starts, so a restart past the cap never waits on a permission prompt; a
session started by hand needs `mcp__aacpanel__session_restart` in the
`permissions.allow` of its account for the same. The price is that the model
restarts its own session without asking whenever it decides to — its agents,
workflows, background commands and the panel's observers still hold the restart
off. An alarm does not: it runs nothing.
