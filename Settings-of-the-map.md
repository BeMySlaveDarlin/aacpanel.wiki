# Settings of the map

A contour, a group and a project each have a page of settings. What the pages
show is not a set of form fields written by hand but one schema in the code
(`internal/schema/schema.go`): each launch parameter says where it may be kept,
what its options mean, what an absent value leaves to, how a project's value
lies over the contour's, and when a running session takes a change. The pages
are drawn from it, the launcher reads exactly its keys, and a test holds the
two lists equal. The rows themselves are in [Launch parameters](Launch-parameters).

## Where the pages open

- **Profiles** on the phone: the map, and a tap on a contour, a group or a
  project opens its page.
- **The project screen in Sessions**: it shows the command the project's next
  launch runs and leads into the same settings page.
- **The desktop**: Projects in the sessions section opens three columns over
  the panel, where they were left — the tree of contours and their groups, the
  page of the contour or the group picked in it, and the page of a project
  picked on the group, or the journal of the map. A project
  dragged from the group's page onto a group of the tree moves there. See
  [The desktop](The-desktop).

## The page of a project

From the top: the agent and the first message, which both agents read; a tab
for each agent, the project's open first — **Claude**, with the command its
next launch runs, where the session lives as two cards (the console and the
feed) and its launch parameters as rows, and **Codex**, with codex's rows (see
[Launch parameters](Launch-parameters#the-agent-and-the-codex-tab)); then the
project itself (directory, session name, base branch), the map's hints, the
move to another contour and the deletion. A contour's page has the same two
tabs.

Every row says what the value comes to and from which layer — the project, the
contour, the account's `settings.json`, the panel's own default, or claude —
never just "not set".

**Move to another contour** takes the project to a group of another contour
and its claude history with it — the conversations, their subagents, the
project's memory, the file history and the session files of its conversations
— into the account of that contour, in one action of the host
(`project.move`) with one confirmation, journalled. New sessions of the project
start in the new account. It is refused while a session of the project lives
in any contour, while the settings page holds an unsaved draft, and where a
file at the destination differs from the one that would move; an identical one
is merged. The source stays recoverable until the map has taken the change, and
a map that fails to take it puts both accounts back. Where a wrapper registry
(`AACP_CLAUDE_REGISTRY`) picks the account by directory, it has to send the
project's directory to the new account first, or the move is refused. Codex
threads stay in their account, and so do what claude keeps for every project
at once — the prompt history, the paste cache, plans no conversation names.

## The page of a contour

Its groups in the order they stand, the defaults its projects start with — the
same rows a project has, over what the account says — the account and its files
as the host has them, and the deletion of an empty contour.

**The hints of the map.** Where every project of a contour repeats the same
value, the page offers to make it the contour's default. Where projects store a
copy of what the contour already says, it offers to remove the copies, in one
transaction (`POST /api/profiles/{id}/unpin`).

## The page of a group

A group is a shelf: its name, its contour, its projects in their order and what
they set otherwise than the contour. What is set on the group's page is written
into each of its projects (`POST /api/groups/{id}/set`). A full group moves its
projects onto another group before it is deleted (`/move`). The directories next
to its projects on disk are offered to put on it.

## Drafts, the bar and the save

**Every change goes into a draft.** One bar at the foot of a page says how many
changes wait and saves them together. A change goes out as `launchSet` and
`launchUnset` — the keys touched and nothing else — so two pages saving
different keys keep each other's work.

**A draft is answered before it is written.** The command of the next launch is
asked for the draft as it stands (`POST /api/projects/{id}/preview`; for a
contour, what its projects would start with — `POST /api/profiles/{id}/preview`),
built word by word by the launcher's own code. A save refuses what the launcher
would refuse, and a draft it would refuse holds the bar with the reason and one
press out of it.

**After a save, running sessions are offered the change.** For each live session
of the project the page lists what it can take right away — the model, the
effort, the mode in the feed, Remote Control, a move between the console and the
feed — each by its action, and says in words what waits for the next start.
Nothing is applied unasked.

On the desktop, a pick in the tree that would replace a page with unsaved
changes asks first.

## The journal of the map

Every create, save and delete of a contour, a group or a project is written into
a journal of its own, in the same transaction, field by field, with who made it.
A save that changed nothing writes nothing. The journal is read newest first,
and a deleted project is taken back from its entry with **Undo**
(`GET /api/profiles/journal`, `POST /api/profiles/journal/{id}/undo`). It is
separate from the [journal of actions on the host](Journal): editing the map
changes data, not the machine.

## Retired keys

A key the schema keeps as retired — `room`, `finalizeAt` — is named with the
reason it reaches nothing, rather than silently dropped.
