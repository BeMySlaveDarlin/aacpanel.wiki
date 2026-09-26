# Launch parameters

A contour and a project each hold the parameters the panel passes claude. The
project's are laid over the contour's **field by field**, and every row on the
card says which of the two it came from.

| Parameter | What it does |
|---|---|
| **model, effort** | what the session thinks with; left empty, claude decides. The list is the panel's own, and beside each alias stands the model behind it with the size of its window. Ultracode is not among the efforts: claude does not take it at launch and starts at its default effort, so a live session takes it from the composer |
| **permission mode** | what the session asks about — see [Permission modes](Permission-modes) |
| **remote control** | claude's own remote control, on only where the map says so: a switch shown as off must not turn itself on at the launch |
| **finalize at** | a percentage of the context window; on its own it does nothing, it needs the guard hook in the account — see [When a session restarts itself](Restarting-a-session) |
| **environment, arguments** | variables for the session's own environment and extra arguments for claude |
| **opening message** | goes out as the first message right after the launch, to a new session and to a resumed one alike |

## The opening message

An opening message set on a contour reaches every project under it. A project
that should open into an empty conversation cancels it with an empty one of its
own, and the card says the profile intent is **cancelled** rather than showing
nothing.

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

They are arguments to claude and variables in the session's environment —
nothing is written into the account's settings. That is the reason a model set
in the panel's card wins over the same field in `settings.json`: it is on the
command line.
