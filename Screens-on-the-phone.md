# Screens on the phone

The phone layout has its own navigation; the screens themselves are the same
ones the wide layout shows — there is no second copy of the front end. The
layout switches at 1100px of window width, on the fly, with no setting to pick
one.

## The bottom menu

Left to right:

| | |
|---|---|
| **Sessions** | one page per contour, paged by swipe |
| **Profiles** | the [map](The-map): contour → group → project, and the settings page of each |
| **the home button** | the middle of the menu: the host's own session — it opens the conversation if the session is live, and starts it if it is not |
| **Host** | the containers, the machine and the journal of the host, three pages paged by swipe |
| **Terminals** | the shells of the panel on the host, a page per contour — only where the listener carries the terminal |

The home button carries the state of the session in its look — live, busy,
waiting — so the machine's own conversation is one press away from anywhere. It
starts the session from the project whose path is the home directory; with no
such project on the map it says so instead of guessing.

Of Sessions, Host and Terminals, the one you were last on is remembered, and
**Host is where a fresh browser opens**.

The menu disappears entirely while a layer is open — a conversation, a project,
the archive, a terminal — and on every page it does not hold itself, such as
Settings or Alerts.

## The header

The header is one line at any phone width. The host name opens the menu; beside
it **one chip says how the link stands** — the address the data comes over and
how old the snapshot is when it is not fresh, or in words what is wrong: `No
connection`, `Snapshot · 14:02`, `No agent snapshot` in red, `Signed out` —
rather than yesterday's numbers passed off as now. A long host name gives way
before the words of the chip do. Then the bell with the number of open alerts,
and the magnifier.

The search filters **containers by name and nothing else**.

The menu behind the host name opens on what the machine is doing, three tiles
that are doors to their pages: **Machine** with the processor and the memory,
**Usage** with the 5-hour and weekly limits of the contour, **Briefs** with how
many wait for an answer. Then the update or the install of the app while one
waits — the caret lights up then, or it would never be found — the pages with
no tab of their own, **Journal**, **Devices** and **Settings**, the theme, dark
or light, and signing out. The bell leads to **Alerts**.

## The screens

| Screen | What is on it |
|---|---|
| **Sessions** | the subscription limits of the contour (5 hours, 7 days, when each window resets, and the age of the snapshot), then the contour laid out by project in three parts: **pinned**, the pinned groups in the order they were pinned; **needs you**, the projects whose session waits for you; and **sessions**, the rest in the order of the map, which a session starting or stopping work does not change — then a few projects with nothing live, the rest a tap away in the archive. Rows of one project stand by name. A block holds the project's live sessions as rows — what each does or waits on, **background** where its turn is over and its work goes on, how full its context is, the model, whether it lives in the console, the feed or a codex daemon, the step of its checklist, its role and Remote Control, and a counter of what the session waits on from you outside its turn — open requests, an unopened call, briefs to answer, secrets to fill in; a tap on it opens the conversation with that queue over the composer — with **Restart** and **Close** at the right edge of the row: the home session is never closed, a codex thread is not restarted. The pin on a row puts its session, with every session it opened, first in its contour on every device; pinned groups stand in the order they were pinned, and a pin stays with the session's name across a restart, a close and a reopen. A press moves the group at once and marks it as under way until the host confirms it, within seconds; a refusal puts it back and says why. The sessions still coming up are counted in seconds, and a block has a new session; a block with nothing live shows its last conversation. A session the panel did not start stands apart and is only read; a claude started inside another session's work folds under it; a session another one opened stands a step in under it, behind a fold, and under a stub of it once it has closed — **Detach from parent** among the tools of its conversation stands it on its own. A tap anywhere on a row opens the conversation |
| **A project** | opened from the contour's list in Sessions: the command its next launch runs, a warning where a running session differs from it, opening a session in the console or the feed, the project's live sessions, and the way into its [settings](Settings-of-the-map) |
| **A conversation** | the feed — messages, thinking, tool calls, letters from other sessions and subagents, attachments — with a strip of what each piece of work did beside the replies; the line over the composer with what the session does right now and the step of its checklist; the composer, with files, a queue and a command after `!`; the question sheet and the permission dock; background tasks, subagents and workflows with a stop on each and a feed of their own, and the observers and alarms the session asked the panel for; slash commands; files and pages sent to you; the tools of the session — rename, role, its own messages, detach from its parent, the ids to find it again; the session terminal; a window on the host desktop; a search through the whole conversation — see [Answering an agent](Answering-an-agent) |
| **Terminals** | the shells of the panel: a page per contour, paged by swipe, the terminals of each under the place they stand in — home first, then the projects of the map that have one. A card says what runs in the terminal, when it was typed into last and the last line on its screen; **New** starts a shell at home or in a project of the map. Opened, a terminal takes the screen with the tabs of its place over it, a tab more to start another there. The other live tmux sessions of your user, on any of its tmux servers, stand among them as cards marked **tmux** and their server: they are attached to and closed, with a question first, and nothing more; a card marked **Claude** holds a claude session, opens its conversation and closes as the session does. What tmux copies in a terminal lands in the clipboard of the device in focus. The button of a conversation opens the terminal of its project — see [The session terminal](Terminal) |
| **Containers** | the first page of Host: the stack → container tree with processor, memory and health; the filters `All / Running / Down / Unhealthy`; a stack up or down from its header; a tap opens the container — image, service, state, ports, its load chart, and restart, stop or start. With a filter or a search on, every stack is held open, because a folded stack would hide a match |
| **Logs** | not a screen but a dock over the bottom menu: the live log of one container, stderr apart, sticking to the bottom until you scroll up. It survives switching tabs |
| **Machine** | a page of Host, and a tile of the host menu: everything about the host in one place — **resources**, processor, memory, disks, network, top processes, with history rolled up by minute and by hour; **Agents**, the versions of claude and codex with **Update now** — see [Containers and the machine](Containers-and-the-machine); the certificate of the home-network listener where it holds one; and **probes**, the tunnels, ports and external APIs, with what answers, how fast, and since when it does not |
| **Profiles** | the map, the settings page of every contour, group and project, the journal of the map, and the triage of directories found on disk that are on no shelf yet — see [The map](The-map) and [Settings of the map](Settings-of-the-map) |
| **Briefs** | the shelf, from the host menu: what is waiting, who asked, how far each one is answered |
| **A brief** | the document itself, read at whatever length it takes, with the answers typed into it |
| **A page** | an artifact a session published, shown from the panel's own copy — see [Artifacts](Artifacts) |
| **Usage** | from the host menu, or from the tokens under the composer of a conversation: contour, period and project as filters, the totals, one chart and two lists — projects and the busiest conversations — plus the button that asks for another round of collection. The drill-downs, the tools and the models live on the wide layout: see [Usage](Usage) |
| **Alerts** | what broke and what degraded, with the acknowledgement and the action an alert suggests, and the door to **Notifications**; the bell opens it on the desktop too |
| **Notifications** | whether this device gets pushes, a test, and which news reaches the phone at all, by kind and by source — see [Alerts and pushes](Alerts-and-pushes) |
| **Journal** | a page of Host, and a line of the host menu with the failures of the day: who did what on the host, when and how it ended, with more loaded as you go — see [The journal](Journal) |
| **Devices** | what has access to the panel, and how to take it away |
| **Settings** | **This device** — the switch of [dictation](Dictation) and the version of the panel the device runs; **Briefs** — the machine's guide for writing a brief, edited here — see [Briefs](Briefs); the shelf of [secrets](Secrets) the host keeps for sessions; and **The host**, what the panel is running with — read-only, and it says what changing each thing would cost |
| **Sign-in** | a passkey for a known device, an enrolment code for a new one, and a token where a passkey cannot work at all |

## Finding a place in a conversation

**Find in the conversation**, in the conversation's menu (⋯), opens a bar over
the feed; at a desk Ctrl+F (Cmd+F) does the same instead of the browser's own
find, which sees only the part of the feed that is loaded. The search runs on
the host through the whole transcript: your messages, the model's answers,
letters from other sessions and subagents, and the titles of cards — not tool
calls, their output or thinking. The newest match comes first; Enter (or the
up arrow) goes to an older one, Shift+Enter back. A match far up loads the
part of the conversation around it, and **Back to the end** returns to the live
tail. Matches are marked in place, the current one brighter. Esc, the close
button or the back gesture puts the bar away.

## Three things that are not obvious

**The settings of the host are not edited from the screen.** They are the
panel's own setup, and the list is read-only: the cost of changing these
differs from "right away" to "recreate the container", and one identical button
would deceive the human. The guide for briefs and the map, by contrast, are
data and are edited from their pages.

**A button that cannot work says why.** An action the executor on this host has
never heard of greys out and explains itself; an action that works says nothing
beyond its icon.

**A session question takes the bottom of the screen** while the session is
asking, because that is the one thing on the phone somebody is waiting on.
