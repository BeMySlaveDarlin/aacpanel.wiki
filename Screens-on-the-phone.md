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
| **Briefs** | the shelf of published [briefs](Briefs) |
| **Profiles** | the [map](The-map): contour → group → project, and the settings page of each |

The home button carries the state of the session in its look — live, busy,
waiting — so the machine's own conversation is one press away from anywhere. It
starts the session from the project whose path is the home directory; with no
such project on the map it says so instead of guessing.

The tab you were last on is remembered, and **Containers is where a fresh
browser opens**.

The menu disappears entirely while a layer is open — a conversation, a project,
the archive — and on every page that is not a tab.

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
journal**, **Usage** and signing out. The bell leads to **Alerts**.

## The screens

| Screen | What is on it |
|---|---|
| **Sessions** | the subscription limits of the contour (5 hours, 7 days, and when each window resets), live sessions with how full the context is, what the session is doing and what it is waiting on, and whether it lives in the console or the feed; sessions still coming up, counted in seconds; then the archive, dimmed, so the list is never nearly empty. A live card closes the session, the home one restarts it, an archived one resumes |
| **A project** | opened from the contour's list in Sessions: the command its next launch runs, a warning where a running session differs from it, opening a session in the console or the feed, the project's live sessions, and the way into its [settings](Settings-of-the-map) |
| **A conversation** | the feed — messages, thinking, tool calls, subagent messages, attachments; the composer; question and permission cards; background work with a stop on each; slash commands; files; the session terminal; a window on the host desktop — see [Answering an agent](Answering-an-agent) |
| **Containers** | the stack → container tree with processor, memory and health; the filters `All / Running / Down / Unhealthy`; a stack up or down from its header; a tap opens the container — image, service, state, ports, its load chart, and restart, stop or start. With a filter or a search on, every stack is held open, because a folded stack would hide a match |
| **Logs** | not a screen but a dock over the bottom menu: the live log of one container, stderr apart, sticking to the bottom until you scroll up. It survives switching tabs |
| **Machine** | everything about the host in one place, and the two blocks inside it: **resources** — processor, memory, disks, network, top processes, with history rolled up by minute and by hour — and **probes**, the tunnels, ports and external APIs, with what answers, how fast, and since when it does not |
| **Profiles** | the map, the settings page of every contour, group and project, the journal of the map, and the triage of directories found on disk that are on no shelf yet — see [The map](The-map) and [Settings of the map](Settings-of-the-map) |
| **Briefs** | the shelf: what is waiting, who asked, how far each one is answered |
| **A brief** | the document itself, read at whatever length it takes, with the answers typed into it |
| **A page** | an artifact a session published, shown from the panel's own copy — see [Artifacts](Artifacts) |
| **Usage** | contour, period and project as filters, the totals, one chart and two lists — projects and the busiest conversations — plus the button that asks for another round of collection. The drill-downs, the tools and the models live on the wide layout: see [Usage](Usage) |
| **Alerts** | what broke and what degraded, with the acknowledgement, the action an alert suggests, and the switches for pushes on this device; the bell opens it on the desktop too |
| **Journal** | who did what on the host, when and how it ended, with more loaded as you go — see [The journal](Journal) |
| **Devices** | what has access to the panel, and how to take it away |
| **Settings** | what the panel is running with — read-only, and it says what changing each thing would cost |
| **Sign-in** | a passkey for a known device, an enrolment code for a new one, and a token where a passkey cannot work at all |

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
