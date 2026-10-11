# Screens on the phone

The phone layout has its own navigation; the screens themselves are the same
ones the wide layout shows — there is no second copy of the front end. The
layout switches at 1100px of window width, on the fly, with no setting to pick
one.

## The bottom menu

| | |
|---|---|
| **Sessions** | one page per contour, paged by swipe |
| **Containers** | stacks as cards, with their containers inside |
| **the home button** | the middle of the menu: the host's own session — it opens the conversation if the session is live, and starts it if it is not |
| **Usage** | where the tokens went — see [Usage](Usage) |
| **Profiles** | the [map](The-map): contour → group → project, and the settings page of each |

The home button carries the state of the session in its look — live, busy,
waiting — so the machine's own conversation is one press away from anywhere. It
starts the session from the project whose path is the home directory; with no
such project on the map it says so instead of guessing.

Of Sessions and Containers, the one you were last on is remembered, and
**Containers is where a fresh browser opens**.

The menu disappears entirely while a layer is open — a conversation, a project,
the archive — and on every page it does not hold itself, such as Settings or
Alerts.

## The header

The header is one line at any phone width. The host name opens the menu; beside
it **one chip says how the link stands** — the address the data comes over and
how old the snapshot is when it is not fresh, or in words what is wrong: `No
connection`, `Snapshot · 14:02`, `No agent snapshot` in red, `Signed out` —
rather than yesterday's numbers passed off as now. A long host name gives way
before the words of the chip do. Then the bell with the number of open alerts,
and the magnifier.

The search filters **containers by name and nothing else**; on other tabs it is
not offered.

On the containers tab the header grows a strip of cpu / memory / network and a
`details` button — that button is the only way into the Machine page.

The menu behind the host name holds the theme (space / sky), installing the app
while it is not installed — the caret lights up then, or it would never be
found — and the pages with no tab of their own: **Settings**, **Devices**, **The
journal**, **Briefs** and signing out. The bell leads to **Alerts**.

## The screens

| Screen | What is on it |
|---|---|
| **Sessions** | the subscription limits of the contour (5 hours, 7 days, when each window resets, and the age of the snapshot), then the contour laid out by project: first the projects whose session waits for you, then the ones at work, then the quiet ones — a few, the rest a tap away in the archive. A block holds the project's live sessions as rows — what each does or waits on, how full its context is, the model, whether it lives in the console or the feed, the step of its checklist and Remote Control — the sessions still coming up, counted in seconds, and a new session; a block with nothing live shows its last conversation. A session the panel did not start stands apart and is only read; a claude started inside another session's work folds under it; a session another one opened stands a step in under it, behind a fold, and under a stub of it once it has closed. A tap anywhere on a row opens the conversation |
| **A project** | opened from the contour's list in Sessions: the command its next launch runs, a warning where a running session differs from it, opening a session in the console or the feed, the project's live sessions, and the way into its [settings](Settings-of-the-map) |
| **A conversation** | the feed — messages, thinking, tool calls, letters from other sessions and subagents, attachments — with a strip of what each piece of work did beside the replies; the line over the composer with what the session does right now and the step of its checklist; the composer, with files, a queue and a command after `!`; the question sheet and the permission dock; background tasks, subagents and workflows with a stop on each and a feed of their own; slash commands; files and pages sent to you; the session terminal; a window on the host desktop; a search through the whole conversation — see [Answering an agent](Answering-an-agent) |
| **Containers** | the stack → container tree with processor, memory and health; the filters `All / Running / Down / Unhealthy`; a stack up or down from its header; a tap opens the container — image, service, state, ports, its load chart, and restart, stop or start. With a filter or a search on, every stack is held open, because a folded stack would hide a match |
| **Logs** | not a screen but a dock over the bottom menu: the live log of one container, stderr apart, sticking to the bottom until you scroll up. It survives switching tabs |
| **Machine** | everything about the host in one place, and the two blocks inside it: **resources** — processor, memory, disks, network, top processes, with history rolled up by minute and by hour — and **probes**, the tunnels, ports and external APIs, with what answers, how fast, and since when it does not |
| **Profiles** | the map, the settings page of every contour, group and project, the journal of the map, and the triage of directories found on disk that are on no shelf yet — see [The map](The-map) and [Settings of the map](Settings-of-the-map) |
| **Briefs** | the shelf, from the host menu: what is waiting, who asked, how far each one is answered |
| **A brief** | the document itself, read at whatever length it takes, with the answers typed into it |
| **A page** | an artifact a session published, shown from the panel's own copy — see [Artifacts](Artifacts) |
| **Usage** | contour, period and project as filters, the totals, one chart and two lists — projects and the busiest conversations — plus the button that asks for another round of collection. The drill-downs, the tools and the models live on the wide layout: see [Usage](Usage) |
| **Alerts** | what broke and what degraded, with the acknowledgement and the action an alert suggests, and the door to **Notifications**; the bell opens it on the desktop too |
| **Notifications** | whether this device gets pushes, a test, and which news reaches the phone at all, by kind and by source — see [Alerts and pushes](Alerts-and-pushes) |
| **Journal** | who did what on the host, when and how it ended, with more loaded as you go — see [The journal](Journal) |
| **Devices** | what has access to the panel, and how to take it away |
| **Settings** | what the panel is running with — read-only, and it says what changing each thing would cost |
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

**The settings screen does not edit anything.** It is the panel's own setup, and
the list is read-only: the cost of changing these differs from "right away" to
"recreate the container", and one identical button would deceive the human. The
map, by contrast, is data and is edited from its own pages.

**A button that cannot work says why.** An action the executor on this host has
never heard of greys out and explains itself; an action that works says nothing
beyond its icon.

**A session question takes the bottom of the screen** while the session is
asking, because that is the one thing on the phone somebody is waiting on.
