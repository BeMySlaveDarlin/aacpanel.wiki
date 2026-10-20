# The session terminal

The terminal attaches to the tmux window a console session lives in and gives
raw input into it. That is a **bypass of the confirmation gate**: everything else in the
panel goes through a checked list of actions, and this does not.

Hence the rules around it.

- **It is not a route on the main listener by default.** Not "behind a
  password" — simply absent, so that somebody else's install does not get it
  silently along with an update. `AACP_TERM_PUBLIC=1` turns it on.
- **On the local panel it is always there**, because that listener is published
  on the machine's loopback and nowhere else.
- **On the local network and tailscale listeners it follows the same setting.**
- **The panel journals that a terminal was connected to, never the bytes typed
  in it.** Passwords get typed in a terminal.

## A session in the feed has no terminal

A session on the stream is `claude -p` under a holder: there is no screen to
attach to and no window the host could show. Where a project lives in the feed,
the terminal and the feed in the conversation header are a pair of views — the
feed is the session on the stream, the terminal is the console, and pressing the
terminal moves the session to the console. The window button does the same and
opens a window on the host in one action. See
[Sessions on the stream](Sessions-on-the-stream).

The move back is refused while a terminal outside the panel shows the console —
a window on the host, an ssh attached to its tmux, or a terminal of its own when
it runs outside tmux: the conversation would end under the eyes of whoever reads
it there. The pair then only picks what to watch the console with. The panel's
own terminal does not hold a session in the console.

## What it is good for

Reading what the console is showing right now, answering something the panel
does not model as an action, running one command in the session's own
environment. For everything the panel does model — a message, an answer to a
question, a slash command, a file — the ordinary buttons are better: they are
journalled, they are confirmed, and they say when the executor on this host
cannot do them.

## Copying out of a terminal

tmux keeps what is selected with the mouse, or copied from its own menu, in a
buffer on the host and hands it to the terminal as OSC 52. The panel's terminal
puts it into the clipboard of the browser — of the device in focus only, since
tmux hands it to every device that shows the pane — and answers no question
about the clipboard. The same holds for the shells of the **Terminals** screen,
which are drawn by the same terminal.

## The emulator loads separately

xterm weighs three hundred kilobytes and is not always needed, so it is a file
of its own rather than part of the common bundle — otherwise every phone would
download it, and the service worker would precache it on top of that.
