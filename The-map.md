# The map: contour, group, project

A session is opened from a map of three levels.

| Level | What it is |
|---|---|
| **contour** | one claude account with a config directory of its own |
| **group** | a shelf inside a contour |
| **project** | a directory on disk, a session name and the parameters to start with |

With a single account there is one contour, called `personal`, and nothing else
has to be arranged.

## Contours

A contour carries the **path prefix** its projects live under. Directories the
panel finds by walking the disk are offered to the contour whose prefix matches
longest; which shelf they go on is yours to say. What is not wanted is hidden
from the findings rather than argued with every time.

The card of a contour says how it is **authorized** — built-in, a token of its
own, or a token that was not found — and warns when its settings have drifted
from the personal ones: questions from its sessions may not be reaching the
panel at all.

A contour also holds the launch parameters its projects inherit
([Launch parameters](Launch-parameters)) and, where the account is routed
through a wrapper, the claude binary to start.

## Two rules worth knowing before you name things

**Two projects of the same name in different contours want different session
names.** A session name is the machine's, not the contour's: tmux keeps one
namespace for all of them. A session started while a namesake is alive comes up
as `name-2`, and the conversation you were looking for is the other one.

**Renaming a contour is safe.** The panel asks for a contour by the identity of
its map entry and never by the label on the screen, so the conversations stay
where they were. The collector, on the other side, knows contours by the
directory they live in — the service turns one into the other.

## Projects

A project is the row a session is opened from. It holds:

- the **directory** the session works in;
- the **session name** — what tmux and the panel call it;
- the **launch parameters** laid over the contour's;
- the **base branch** a review of this project is measured against
  ([The repository](The-repository)). Left empty it is not a choice: the screen
  offers `main` as its own default rather than writing an answer nobody gave.

Projects can be created from the panel (`project.create`) inside the roots the
executor is allowed to touch; a path outside them, or a symlink leading outside,
is refused.

## What the map is not

The map is not a list of everything on disk. It is the list of places a session
**may** be opened from, which is why a directory that is on no map still shows
up in [Usage](Usage) — counted apart, as outside the map, rather than hidden.
