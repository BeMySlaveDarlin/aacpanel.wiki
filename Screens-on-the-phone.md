# Screens on the phone

The phone layout has its own navigation; the screens themselves are the same
ones the desktop shows — there is no second copy of the front end.

## The bottom menu

| | |
|---|---|
| **Sessions** | one page per contour, paged by swipe |
| **Containers** | stacks as cards, with their containers inside |
| **the home button** | the middle of the menu: the host's own session — open it, or jump into it if it is live |
| **Briefs** | the shelf of published [briefs](Briefs) |
| **Profiles** | the [map](The-map): contour → group → project |

The home button carries the state of the home session in its look, so the
machine's own conversation is one press away from anywhere.

## The header

Which machine is being watched and **how fresh the data is** — the age of the
snapshot rather than yesterday's numbers passed off as now. Beside it: cpu,
memory and network at a glance, the alerts bell with a count, search, the theme
switch and the menu that leads to the screens that are not tabs.

An address without a certificate is marked as insecure, because that is where
pushes and passkeys do not work.

The menu behind the header leads to **Settings**, **Devices**, **The journal**
and **Usage**; the bell leads to **Alerts**. They are pages rather than tabs:
each one is opened, read and closed back to where it was opened from.

## The screens

| Screen | What is on it |
|---|---|
| **Sessions** | live sessions with how full the context is; opening, closing, restarting; the archive of closed conversations, one contour at a time, with resume |
| **A conversation** | the feed — messages, thinking, tool calls, subagent messages, attachments; the composer; question and permission cards; background work with a stop on each; slash commands; files; the session terminal; a window on the host desktop — see [Answering an agent](Answering-an-agent) |
| **Containers** | the stack → container tree with processor, memory and size on disk; logs; start, stop, restart; a whole stack up or down |
| **Machine** | everything about the host in one place, and the two blocks inside it: **resources** — processor, memory, disks, network, top processes, with history rolled up by minute and by hour — and **probes**, the tunnels, ports and external APIs, with what answers, how fast, and since when it does not |
| **Profiles** | the map, and the launch parameters of every level — see [Launch parameters](Launch-parameters) |
| **Briefs** | the shelf: what is waiting, who asked, how far each one is answered |
| **A brief** | the document itself, read at whatever length it takes, with the answers typed into it |
| **A page** | an artifact a session published, shown from the panel's own copy — see [Artifacts](Artifacts) |
| **Usage** | a summary, one chart and two lists: projects and the busiest conversations — see [Usage](Usage) |
| **Alerts** | what broke, what degraded, and the switch that turns notifications on for this device |
| **Journal** | who did what on the host, when, and how it ended — see [The journal](Journal) |
| **Devices** | what has access to the panel, and how to take it away |
| **Settings** | what the panel is running with — read-only, and it says what changing each thing would cost |
| **Sign-in** | a passkey for a known device, an enrolment code for a new one, and a token where a passkey cannot work at all |

## Two things that are not obvious

**The settings screen does not edit anything.** The list is shown read-only:
the cost of changing these differs from "right away" to "recreate the
container", and one identical button would deceive the human.

**A session question takes the bottom of the screen** while the session is
asking, because that is the one thing on the phone that somebody is waiting on.
