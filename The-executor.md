# The executor

`aacpanel-exec` is the only process that changes anything on the host. It is a
**user** unit, not a system one: a system unit gets neither the address of the
session bus, nor `XDG_RUNTIME_DIR`, nor any link to the graphical shell — and
without those it cannot open a terminal window.

Transcripts are closed to it explicitly (`InaccessiblePaths` on the claude
projects directory). The reader of conversations is the other process; what the
executor needs to know from a transcript — whether a message landed, whether a
turn is over, the mode a console was last in — it asks the collector over
`seen.sock` and gets a fact back, never a line.

## Thirty-eight actions, and the list is closed

| Family | Actions |
|---|---|
| containers | `container.start`, `container.stop`, `container.restart` |
| stacks | `stack.up`, `stack.down` |
| sessions | `session.open`, `session.resume`, `session.close`, `session.restart`, `session.kill`, `session.send`, `session.letter`, `session.answer`, `session.dismiss`, `session.stop`, `session.background`, `session.escape`, `session.file`, `session.command`, `session.shell`, `session.set`, `session.mcp`, `session.permit`, `session.switch`, `session.unqueue`, `session.rename`, `session.remote` |
| windows | `window.open`, `window.close` |
| background work | `task.stop`, `agent.stop` |
| disk | `project.create` |
| terminals of the panel | `term.start`, `term.close`, `term.rename`, `term.console` |
| secrets | `secret.put`, `secret.drop` |

What is deliberately not on the list: removing containers, images and volumes,
`docker exec`, editing compose, package operations, restarting itself.

Two come from a session rather than from a screen. `session.letter` is a
letter from one session to another, sent by the panel's `send_to_session` tool: it goes only to the recipient's message socket, in the envelope claude
uses between sessions, so the recipient reads it as a letter and never as its
person's words — and it is a kind of its own, so an executor that does not know
it refuses it instead of typing it in. `session.restart` of a project session is
asked by the session itself, through `session_restart`. And `session.shell`,
from the composer, is a command typed after `!`: claude runs it in the
session's directory and the model reads what it printed.

The service passes the executor a **structure, not a string for a shell**. An
unknown action is rejected, a container name is checked against the list docker
gives. Even full capture of the container yields exactly the lists of actions
and questions written down in `internal/action`.

## Questions, beside the actions

The service also asks the executor things, over the same socket: what it can do
here, which permission a session is standing on, whether it has a window open,
its models, its MCP servers, what it says about itself, its commands, one of its
read-only screens of settings, and a question aside. A question changes nothing
and goes to no journal; its list is closed like the list of actions.

One question writes a file: **the context guards**. The service hands the
executor the cap and the Auto restart of every place the map knows, and the
executor keeps them in `~/.local/state/aacpanel/guards.tsv` for the context
guard hook and the prompt stamp. They go out at the start of the service, after
every change of the map, every five minutes, and every fifteen seconds while
they fail — see [When a session restarts itself](Restarting-a-session).

## Kinds are split by intent, not by convenience

Answering a question and dismissing a question are different actions, because
their consequences differ. A file is not a field inside a message but a kind of
its own: the panel asks the executor what it can do and greys out buttons from
the answer, and a field would not change that answer — an old executor would
accept the request and silently throw the file away.

## The list of one machine is shorter than the general one

The executor says what it can do **here**: with no tmux there are no actions
over sessions, and the window ones go away with them; with no terminal
invocation template only opening a window is gone. The button for an action the
host does not know greys out and explains why.

## One binary, several modes

The unit runs the executor itself. The same file is called in other roles:

| Flag | What it does |
|---|---|
| `-list` | prints the actions this executor takes, and on stderr why the list is short when it is |
| `-sessions` | prints the live claude sessions and how each is kept, tmux or the stream |
| `-console <name>` | asks the running executor to move a session from the stream to tmux, under its own contour; `tmux attach -t <name>` then reaches it. The way into a feed session when the panel is down |
| `-launch` | starts a session from a task on stdin. Not called by hand: the executor calls itself through `systemd-run`, because from its own namespace a session writes no transcript |
| `-window` | opens a terminal window to a tmux session, the same way and for the same reason |
| `-hold` | holds a session on the stream until it ends — see [Sessions on the stream](Sessions-on-the-stream). The launcher starts it in place of a tmux server |
| `-mcp` | serves [the panel's tools](Panel-tools) over MCP on stdin and stdout to the claude that started it. The launcher names it in the MCP configuration of every session it starts; an account adds it by hand for sessions started outside the panel |
| `-plan` | the same server as `-mcp`, for a session whose MCP configuration was written with that flag: a live session keeps the configuration it started with |

## A new action does not arrive with a rollout

The service travels as an image, the executor as a separate binary built on the
machine. Until it is rebuilt, the button is there on the phone and the journal
says "unknown action". The rule works both ways: the mismatch is the same
whether an action was added or removed. `./install.sh update` rebuilds it
together with the rest of the stack, with the Go the installer keeps in its
cache.

**It is built beside itself and renamed into place** — by the installer, or by
hand:

```bash
go build -o ~/bin/aacpanel-exec.new ./cmd/aacpanel-exec
mv ~/bin/aacpanel-exec.new ~/bin/aacpanel-exec
systemctl --user restart aacpanel-exec
```

The holders of stream sessions run from the same file, and building over a file
a process runs from answers "text file busy". A rename leaves the running
holders on the old copy until their sessions end; the executor restarted after
it is the new one, and the holders outlive the restart. An operation a holder's
copy does not know is refused with what to do: restart the session, which keeps
the conversation. See [Updating](Updating) for the whole order.

## The socket

`0600`, owned by the session owner — behind it is the whole list of actions on
the host, and its permissions must not be loosened. That is why the service in
the container runs under the same uid. What is mounted is the **directory**, not
the socket itself: a bind-mount of a file is tied to the inode, and a restart of
the executor would silently break the link until the container was recreated.
