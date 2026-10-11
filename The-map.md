# The map: contour, group, project

A session is opened from a map of three levels.

| Level | What it is |
|---|---|
| **contour** | one claude account of the machine, with a config directory of its own |
| **group** | a shelf inside a contour |
| **project** | a directory on disk, a session name and the parameters to start with |

With a single account there is one contour, called `personal`, and nothing else
has to be arranged. Each level has a page of settings — see
[Settings of the map](Settings-of-the-map).

## Contours

**A contour stands for an account the machine already has.** The account itself
— its config directory, its token, the line of a contour router — is set up on
the host, and the map only stands for it. A new contour is picked from the
accounts of the host the map has no contour for yet. Where a contour router
routes sessions into accounts by directory, the collector reads the router's
registry (`AACP_CLAUDE_REGISTRY`) and marks each account with the directory
prefix that routes into it; such a contour shows its config directory, its
prefix and its claude binary as the host's, and they are not edited in the
panel — a session started under that prefix goes into that account whatever the
map says. Only a machine with no router takes a contour typed by hand, with its
paths.

A contour carries the **path prefix** its projects live under. Directories the
panel finds by walking the disk are offered to the contour whose prefix matches
longest; which shelf they go on is yours to say. What is not wanted is hidden
from the findings rather than argued with every time.

The page of a contour says how the account is **authorized** — built-in, a
token of its own, or a token that was not found — what its `settings.json` sets
as the model, the effort and the default mode, **whether the context guard hook
is installed** in it (without it Auto restart does nothing there), and how many
models its catalogue names. It warns when the contour's settings have drifted
from the personal ones: questions from its sessions may not be reaching the
panel at all. An account on a token has no bridge to claude.ai, so Remote
Control is struck out there.

A contour also holds the launch parameters its projects inherit — see
[Launch parameters](Launch-parameters). Where a codex home pairs with its account
or its contour's name, the contour runs codex threads too — see
[Codex sessions](Codex-sessions).

## Groups

**A group is a shelf, not a level of the launch.** It has a name, a contour and
its projects in their order; it adds no parameters of its own. What is said for
all its projects on the group's page is written into each of them. The page
shows what its projects set otherwise than the contour, and offers the
directories lying next to them on disk to put on the shelf.

Only an empty group is deleted. A full one first moves its projects onto another
group of the same contour, in one step.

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

A deleted project can be taken back from the journal of the map — see
[Settings of the map](Settings-of-the-map).

## Two rules worth knowing before you name things

**Two projects never answer to one session name.** A session name is the
machine's, not the contour's: tmux keeps one namespace for all of them, and a
project with no session name of its own answers to the name of its directory — so
`Work/api` and `Clients/api` collide even under different labels. A
save that would make two projects answer to one name — a new project, a changed
name or directory, a deleted project taken back — is refused with the project
that holds it; give one of them a session name of its own. A pair already in the
map stays editable until one of them is renamed.

**Renaming a contour is safe.** The panel asks for a contour by the identity of
its map entry and never by the label on the screen, so the conversations stay
where they were. The collector, on the other side, knows contours by the
directory they live in — the service turns one into the other.

## What the map is not

The map is not a list of everything on disk. It is the list of places a session
**may** be opened from, which is why a directory that is on no map still shows
up in [Usage](Usage) — counted apart, as outside the map, rather than hidden.

It is not the panel's own setup either. The map is data and is edited from the
screen; the settings of the panel itself — `host.env` and `.env` — are shown
read-only.
