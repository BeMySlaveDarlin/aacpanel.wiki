# Sessions on the stream

A session is kept one of two ways, and which one is a launch parameter of its
project — **Where it lives** in its [settings](Settings-of-the-map); a project
that says nothing lives in the console.

| | The console | The feed |
|---|---|---|
| what runs | claude in a terminal, in tmux | `claude -p` with stream-json on both pipes, under a holder |
| a message | typed in as keystrokes | a line of JSON |
| a question, a permission | read off the screen, answered with keys | a request with an id, answered with a reply to that id |
| a window on the host | yes | none — the window button moves the session to the console first |
| reached when the panel is down | `tmux attach` | through the executor, see below |

A [codex thread](Codex-sessions) is kept neither way: the daemon of its codex
home holds it, as a holder holds a session in the feed.

## The holder

The pipes of a stream session need a process that outlives the executor and the
panel, the way the tmux server does for a terminal. That is the **holder**: the
executor's own binary in its holding mode (`aacpanel-exec -hold`), started by
the launcher in place of `tmux new-session`. It runs as the owner, like the tmux
server, and holds the conversation in passing, because it is claude's parent.

What it lets out is narrow: a socket that answers the executor with the state of
the session and the requests waiting for a person, passing on only a closed list
of control requests; and a state file the collector reads — busy or free, the
mode, the model, the names of the tools that wait, counts, no text of the
conversation. The feed itself is read off the transcript, as for any session.

A `claude -p` is a session of the panel only when a holder keeps it. An SDK
reviewer or a script runs `-p` on the stream too; those are seen in the archive,
not on the list of live sessions.

**A holder runs the program it was started with until its session ends.** A new
build of the executor reaches a session on the stream only through its restart,
which keeps the conversation; until then an operation its holder does not know
is refused with exactly that advice.

**Part of the stream protocol is not public**, and claude updates itself. When
the feed breaks after an update of claude, `make stream-contract` checks the
installed claude against what the panel expects — a dozen short turns on haiku —
and names the checks that fail. It is run by hand, and **Update now** of claude
on the Machine page runs the same checks after the update and keeps the
verdict there; nothing on a row depends on it. See
[Updating](Updating#codex-and-claude).

## What the feed does that a console does not

- **A question is answered with structure.** A free answer and "discuss" are
  open whatever the layout, a note can go beside a pick, and a permission shows
  the tool's whole input.
- **An answered permission stays in the feed as a card** — allowed once, allowed
  for good or refused.
- **A message waiting in the queue can be taken back**, or taken back into the
  composer to edit, until the session reads it.
- **The mode changes at once**, from the list in the header. In a console it is
  switched on its own screen, and a mode set in the map reaches it at its next
  start.
- **`/mcp`, `/hooks`, `/memory`, `/skills`, `/agents` and `/config`** are
  screens of the panel, asked of the session; a console has its own screens,
  driven by keys, and the composer does not send them there.
- **A question aside** (`/btw`) and **a rename** go to the session as requests.
- **A command after `!`** runs as it does at a terminal: claude runs it in the
  session's directory with its environment, beside an answer in progress and
  with no turn of the model, and once it ends the holder hands its output to the
  model cut the way a terminal cuts it, so the model reads it and answers. Each
  command runs in a fresh shell, so a `cd` does not outlast its line. The feed
  shows it as a card — going out, running with a clock, then the exit code, the
  last lines and the whole output a tap away. A running command holds off a
  switch: closing claude would stop it. In a console the line goes in as typed,
  and the console's own composer runs it.

A clear starts a conversation under a new id, and the session would drop off the
panel: the holder refuses it, and the composer does not offer it.

## Moving between the two

`session.switch` closes the process on one side and resumes the same
conversation on the other, under the same name and with the project's launch
parameters plus what the session changed since its start — the model, the
effort, the mode. The id and the history stay; what lives only inside the
process does not: a turn in progress, an open question or permission, messages
in the queue, background tasks, Monitor, wakeups, agents.

So a switch happens only between turns and never under an open request. Where
background work would be lost, the sheet names it before the press, and in the
feed the executor refuses a switch nobody agreed to.

A feed session can always go to the console. A console goes to the feed only
when its project lives there — which projects live in the feed is decided in
the map, not by a button in one conversation — and not while a terminal outside
the panel shows it: a window on the host, an ssh attached to its tmux, or a
terminal of its own. See [The session terminal](Terminal).

## Remote Control

Where the launch parameters ask for it, the holder switches claude's bridge to
claude.ai on right after the handshake, before the project's first message:
the session is then reached from the Claude app and the web under its account —
a second way in when the panel is down. From the panel it is switched with
`session.remote`, and on the stream the answer to the request is the proof. An
account signed in with a token has no bridge, and Remote Control is struck out
for its contour.

## When the panel is down

The executor outlives the service's container, and a restart of the executor
leaves the holders alive.

```bash
~/bin/aacpanel-exec -sessions              # the live sessions and how each is kept
~/bin/aacpanel-exec -console <name>        # move one to the console, under its own contour
tmux attach -t <name>                      # and reach it
```

The console is started from what the holder keeps the session was started with
— the project, its launch parameters and its contour, so it runs under the same
account.

## When a holder ends

A holder that ends ends its session. The conversation stays on the disk and
resumes from the archive. An end the panel did not
ask for raises a push that names the conversation — see
[Alerts and pushes](Alerts-and-pushes).

A session in the feed cannot restart itself without the panel: its pipes belong
to its holder — see [When a session restarts itself](Restarting-a-session).
