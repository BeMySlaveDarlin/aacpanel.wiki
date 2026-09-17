# The executor

`aacpanel-exec` is the only process that changes anything on the host. It is a
**user** unit, not a system one: a system unit gets neither the address of the
session bus, nor `XDG_RUNTIME_DIR`, nor any link to the graphical shell — and
without those it cannot open a terminal window.

Transcripts are closed to it explicitly (`InaccessiblePaths` on the claude
projects directory). The reader of conversations is the other process.

## Twenty-two actions, and the list is closed

| Family | Actions |
|---|---|
| containers | `container.start`, `container.stop`, `container.restart` |
| stacks | `stack.up`, `stack.down` |
| sessions | `session.open`, `session.resume`, `session.close`, `session.restart`, `session.kill`, `session.send`, `session.answer`, `session.dismiss`, `session.stop`, `session.file`, `session.command`, `session.permit` |
| windows | `window.open`, `window.close` |
| background work | `task.stop`, `agent.stop` |
| disk | `project.create` |

What is deliberately not on the list: removing containers, images and volumes,
`docker exec`, editing compose, package operations, restarting itself.

The service passes the executor a **structure, not a string for a shell**. An
unknown action is rejected, a container name is checked against the list docker
gives. Even full capture of the container yields exactly the list written down
in `internal/action/action.go`.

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

## A new action does not arrive with a rollout

The service travels as an image, the executor as a separate binary that is built
by hand. Until it is rebuilt, the button is there on the phone and the journal
says "unknown action". The rule works both ways: the mismatch is the same
whether an action was added or removed.

## The socket

`0600`, owned by the session owner — behind it is the whole list of actions on
the host, and its permissions must not be loosened. That is why the service in
the container runs under the same uid. What is mounted is the **directory**, not
the socket itself: a bind-mount of a file is tied to the inode, and a restart of
the executor would silently break the link until the container was recreated.
