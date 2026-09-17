# The session terminal

The terminal attaches to the tmux window a session lives in and gives raw input
into it. That is a **bypass of the confirmation gate**: everything else in the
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

## What it is good for

Reading what the console is showing right now, answering something the panel
does not model as an action, running one command in the session's own
environment. For everything the panel does model — a message, an answer to a
question, a slash command, a file — the ordinary buttons are better: they are
journalled, they are confirmed, and they say when the executor on this host
cannot do them.

## The emulator loads separately

xterm weighs three hundred kilobytes and is not always needed, so it is a file
of its own rather than part of the common bundle — otherwise every phone would
download it, and the service worker would precache it on top of that.
