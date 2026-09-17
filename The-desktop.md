# The desktop

There are two shells and the screens are shared. The wide screen gets its own
shell — a desk of widgets rather than a stack of tabs — and the same screens
open inside it. There is no full copy of the front end and there will not be:
the screens are more than half the code, and a second copy of the conversation
would part from the first silently.

## The desk

Widgets stand side by side: the machine, the containers, the live sessions, the
map, and the usage figures — by hour, today, cache efficiency, top projects,
models and subagents, tools. A click on a widget opens the layer behind it.

Sessions on the desk stand beside the conversation rather than under it, which
is the one thing a phone cannot do: watching a session and reading another at
the same time.

## The size is yours to set

Every size in the styles is written in `rem`, so the root font size is the
single number the whole interface hangs off: the two buttons in the header move
it, and the columns, the rows, the icons and the type follow at once.

The starting point is larger than the drawing calls for: a panel at a desk is
read from further away than one in the hand, and every row of it puts a small
mark next to a destructive one.

The scale sits on the root element while the desktop shell is mounted and is
taken off with it — left there, it would follow the same browser to the phone,
where no control can undo it.

## The usage breakdown

A click on a usage widget opens a layer that drills:

**contours → groups → projects → conversations → the directories underneath**

Every step carries the filter of the one above it, and the trail at the top goes
back to any of them. Two layers stand apart from the drill: **models and
subagents**, which separates what the main conversation spent from what it
handed out, and **tools**, which counts calls and the errors among them.

A row that belongs to no project on the map is not hidden: it is counted apart,
as outside the map, and drilling into it lists the directories.

## A button explains itself only when it cannot work

The tooltip of a button that does its job repeats what the icon already says,
and it covers the row the pointer is aiming at — on a row where the neighbouring
mark closes a session. What an icon cannot say is **why it does nothing**: an
executor that has never heard of the action, a session already closing. That
text stays; the rest is the icon and the name a screen reader is given.
