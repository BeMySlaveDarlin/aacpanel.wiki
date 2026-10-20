# The desktop

There are two shells and the screens are shared. The wide one takes over at
**1100px** of window width — by width alone, with no setting — and it switches
on the fly when the window is resized.

## The shape of it

A header, a narrow left column, the centre, and a right panel when one is
asked for. The home section, the terminals, the devices and the alerts drop the
columns and take the full width. A fresh browser opens on home; after that the
section and the conversation you were on come back with a reload.

**The header**, left to right: the host name (it opens the settings), the logo
that goes back to the home screen, the sections — sessions, terminals (where
the listener carries the terminal), containers, machine, devices — the buttons
of the right panels of the current section, three gauges of the host, and on
the right: a chip that names what has gone silent (the collector, docker, the
map, a snapshot older than two minutes), the route chip, the zoom, the bell
with the count of open alerts — it opens **Alerts** — the theme and the way out.

**The keyboard.** `Escape` closes the right panel or a layer; in the sessions
section the arrows walk the list of sessions, row by row as they stand.
All of it goes quiet while you are typing, while the settings are open, and
while a terminal is on the screen.

**A right click opens the panel's menu** of what is under the pointer: a live
session — on its row or on the graph — a closed conversation, the heading of a
project, a container or a stack, a message, a path or a file in the feed, a
picture, a terminal. A menu offers what the buttons of the same thing do
elsewhere, through the same code and the same confirmations, and an item that
cannot be pressed now says why. The menu of a live claude session holds opening
it, the terminal of its project, rename, its role and its own messages,
stopping the turn, the move between tmux and the stream, a window on the host,
Remote Control, taking it from under its parent, pinning its group first in
its contour, the ids to find it again, **Restart the session** and closing it; a
codex thread has what codex takes. The menu key and Shift+F10 open the same
menu from the keyboard. The browser keeps its own menu with Shift held, in a
field, in a terminal, and over text selected inside the thing clicked.

## The home screen

**Now** is the live part. **The graph of the sessions** is a galaxy: every
contour a star of its own hue, larger and brighter the more of its sessions
work or wait; every project with a live session an orbit round it in the order
of the map, the sessions of no project on an orbit outside them; every session
a planet on the orbit of its project, lit as the moon in its phase by how full
its context is, and the sessions it opened its moons. The contour in front
fills most of the box, the others stand smaller in a row behind it; a click on
a star, or the wheel with Shift, brings another forward. A drag moves the
picture, the wheel scales it, a drag with Shift or the middle button turns it,
and **Reset view** brings back where it opened, the liveliest contour in front.
A click on a planet opens the session, a right click its menu.

**Motion** turns the planets round their stars, the inner orbits faster, at
most thirty frames a second and not at all while the page is hidden or the
graph is off the screen. It is on unless the system asks for less motion, and
the choice is kept in the browser; switched off, the graph is drawn only when
what it shows changes.

Beside the graph stand two ways on — **Containers**, running of total, and
**Machine**, cpu, memory and uptime — and **Today**: what went out today with a
sparkline by hour and the button that collects, and the share of the inbound
the cache carried, read and written apart.

**Period** is the rest, four tiles under one switch of the period — today, 7,
14 or 30 days, or all time, 14 days at the start — so the four always speak of
the same days:

| Tile | What it shows |
|---|---|
| **Hours** | inbound and output over time; a click on a column opens that hour |
| **Projects** | the top projects of the period, with "outside the map" always present |
| **Models** | the split between the main sessions and the subagents, and the models behind it |
| **Tools** | the busiest tools and the share of errors among their calls |

## The columns and the panels

**Sessions.** The left column picks the contours it shows and gives each a
section: a heading with the contour's name, how many of its sessions wait for
you, and two rings of its subscription limits — the share of each window as the
arc, in a colour that steps at 70 and 90, and under each ring how long until the
window starts over (`48m`, `3h`, `5d`). Under the heading stand the contour's
live sessions only, in blocks of their projects as on the phone: every project
has a heading of its own — its name, the group of the map and a plus that starts
a new session in it — even with one session under it, and a session no project
holds gets a block of its own, marked "outside the map". The blocks keep the order of
the project map rather than of their sessions' state, so a place does not move
when a session starts or stops working: each row says what the session
does or waits on in the words of the phone, a quiet line of what it runs on with
how full its context is, its role where it has one, a pin where its group is
pinned first in its contour, the counter of what the session waits on from you
— a click opens it with the queue over the composer — and the one action done to
it besides opening — close, or restart for the home session — in its corner,
visible without the pointer; the rest, a restart of any claude session among
it, is in the menu of a right click. Sessions still coming up are counted in
seconds, the runs a session started inside its work fold under it, and the
sessions it opened stand a step in under it. Closed conversations stand apart,
on a shelf at the foot of the column. The right panel offers the **archive**
(asked for one contour at a time, with resume) and the **journal**;
**Projects** opens the settings of the map.

**Terminals.** The places — home first, then the projects of the map that have
a terminal — stand side by side as columns of cards, and a terminal opens over
them with the tabs of its place in place of a head; a terminal of the panel
also opens in a window on the host. The other live tmux sessions of the user
stand among the cards, to attach to or close, as on the
[phone](Screens-on-the-phone#the-screens).

**The settings of the map** open from Projects as three columns over the panel,
where they were left: the tree of contours and their groups, the page of the
contour or the group picked in it, and the page of a project picked on the group
— or the journal of the map. Each page keeps its own draft and bar, and a pick
that would replace a page with unsaved changes asks first. A project dragged
from the group's page onto a group of the tree moves there. See
[Settings of the map](Settings-of-the-map).

**Containers.** The left column lists the stacks with a segmented bar of running
of total and the docker footprint underneath; the centre is the chosen stack —
its containers with state, uptime, cpu, memory and disk, restart, stop and
start, and the log of one of them in the right panel.

**Machine.** Five categories — cpu, memory, disks, network, probes — and the
chosen one in the centre with its history, its tables and the top of
consumers. The top table mixes two natures on purpose and says so: containers
are an average and a peak over the hour, host processes are what is happening
right now. Under it stand the versions of claude and codex with their updates
and the certificate of the home-network listener, as on the phone. The right
panel lists the host processes.

**Devices** and **alerts**, with the notifications behind them, are the same
screens the phone shows, drawn full width. A **brief** opens from the
conversation that published it, in a window the width of the screen with the
reading column inside; a page or a file sent to you opens the same way.

## The usage breakdown

A click on a usage tile opens a layer with a trail at the top, for the period
the switch stands on. It opens on **projects** — or on **sessions**, when the
way in was a column of the chart or the cache part of Today — and drills down:

**projects → conversations**, and, where a row belongs to no project on the map,
**→ the directories underneath**

A row for what is outside the map stands last and stands always, even at zero,
so the parts add up to the whole. Rows are ordered by inbound, and the server
hands out at most two hundred of them.

Two layers stand apart from the drill: **tools**, which counts calls and the
errors among them and colours an error rate only where it is worse than the
period's own, and **models**, which separates what the main conversations spent
from what they handed out to subagents.

A layer opened from a column of the chart is **pinned to that hour or day**: the
period chips are replaced by the label of the window, because the window is the
thing being looked at. The one opened from the cache part of Today is the
same list of today's conversations sorted by the worst cache hit first.

**Collection** has a layer of its own: the estimate before a round, the files
and bytes done during it, the contours as bars, the failures and what was
skipped. Closing it does not stop the round.

**Ctrl+F over a conversation** searches the whole of it on the host rather
than the loaded part of the page — see [Finding a place in a conversation](Screens-on-the-phone#finding-a-place-in-a-conversation).

## The size is yours to set

One number moves the whole interface: the root font size, `1.0` to `1.6` in
steps of `0.1`, **`1.2` by default**. Every size in the styles is written in
`rem`, so columns, rows, icons and type follow together, and nothing has to be
kept in step by hand.

The starting point is larger than the drawing calls for: a panel at a desk is
read from further away than one in the hand, and every row of it puts a small
mark next to a destructive one. The scale sits on the root element while the
desktop shell is mounted and is taken off with it — left there, it would follow
the same browser to the phone, where no control can undo it.

## What is here and not on the phone

The home screen with its graph and the whole usage breakdown; a right panel
that works **beside** the centre rather than instead of it; the host processes;
the interface scale; the keyboard; the menus of a right click; hover tooltips;
and the live session terminal, which opens **by default** here rather than on
request.

## What is on the phone and not here

The journal as a page that loads more, rather than a panel of the last sixty
rows. The shelf of briefs — here a brief is opened from its conversation. The
full triage of loose directories on the profiles screen — here the page of a
group offers the directories lying next to its projects. And the panel's own
settings, which here are a modal over the interface rather than a page of their
own.
