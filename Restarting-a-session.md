# When a session restarts itself

The panel never types into a session by itself, not even to save it from a full
context. A watchdog outside would have to guess whether the session can take a
keystroke right now, and a guess that lands in an open dialog is an answer given
blind.

So the guard lives **inside** the session as a `Stop` hook and speaks at the end
of a turn, when nothing can be open: past the threshold the session finalizes
what it was doing and restarts itself through the restart skill. The turn after
the block is the finalization and is never blocked again; a session that ignored
it is told again at the end of its next turn.

## Where the threshold is set

- in the **launch parameters** of the contour or the project, which put
  `AACP_FINALIZE_AT` into the session's environment;
- or in the project's own claude settings, for a session started by hand.

Where the hook is not installed the field does nothing at all. The hook is
`deploy/claude/context-guard.py` — see [Hooks and scripts](Hooks-and-scripts).

## What a restart keeps

A restart keeps the name and the directory and comes back with an empty
context; the old conversation stays in the archive and opens from there.

**The machine's home session is restarted and never closed.** It is the one the
panel lives beside, and its launch is fixed by its directory and its name. A
project session is closed here and opened again from the map instead, because
its launch parameters live there: a restart without them would quietly bring it
up in another setup, possibly under another account.
