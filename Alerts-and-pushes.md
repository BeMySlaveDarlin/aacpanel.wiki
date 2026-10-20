# Alerts and pushes

## Alerts

The bell carries the number of open alerts, and the screen behind it lists what
broke and what degraded, open and closed, each with the value that tripped it
and its peak, the action it suggests, and the acknowledgement. A
**degradation** is a container running well above its own norm of the past
week, not above a fixed number.

The rules travel with the panel in `internal/watchcfg/config.yaml` — containers
(CPU, memory, unhealthy), the host (CPU, memory, swap, the run queue, heat),
disks, the claude limits, a whole stack down, a probe that keeps failing — and
are brought to the database at every start, **matched by key rather than by
name**: a rule renamed keeps the alerts already attached to it, and one that
leaves the config is switched off with its history intact. Changing a threshold
is a change to the panel — a line in the config and a rebuild — not a field to
edit while the alarm is going.

## What raises a push

| News | When |
|---|---|
| **A session calls you** | it called with the panel's [`notify`](Panel-tools) tool; the push is in the queue within a second of the call. The push goes stale in minutes; the counter on the session in the lists keeps it until you open the session |
| **A session asks you to act** | it left a task for your hands with the panel's [`request`](Panel-tools) tool; always pushed, like a call, and not to a device already showing that session. It stays in the session's counter until you answer it Done or Can't, or the session withdraws it |
| **A question** | a session asks one |
| **Waits for a permission** | a session stands blocked on a prompt |
| **A brief is ready** | a [brief](Briefs) arrived on the shelf |
| **A long turn finished** | a turn of ten minutes or longer ended |
| **A session closed by itself** | it ended without the panel closing it; a session in the feed that ends so means its holder or its claude died, and the push names the conversation to resume from the archive |
| **A stack went down** | the whole stack, one push rather than one per container |
| **A container fell or is unhealthy** | while the rest of its stack runs; and, apart, when it is back |
| **A rule tripped** | a rule of the host crossed its threshold |
| **Probes stop answering** | a port, a tunnel or an external API went quiet |
| **A claude limit past 80%** | the 5-hour or the weekly window of an account |
| **Codex moved on** | the daemon of a codex home runs a release other than the one the panel's protocol was checked against — the push names both and `make codex-contract` — or the panel's update checked a new release, with the verdict; once a release |
| **The panel went blind** | the collector stopped writing, or the database is out of reach |

A reason is pushed when it appears and, where it has one, once more when it is
gone; nothing reminds in between, and repeats are collapsed by the push service
under the reason's own topic. The rule that a whole stack is down pushes
nothing: the stack pushes the same fall itself, sooner.

## What reaches the phone is yours to choose

**Alerts → Notifications** holds the choice, kept once for every device: the
switch of this device and a test on top, then the news by what happened, each
switch saved the moment it is pressed.

- Every kind of news can be turned off, except two: **a call** — the session was
  asked to fetch you — and **a blind panel**, a failure that would otherwise
  pass in silence.
- The long turns and the closings of sessions are heard from the contours and
  projects you pick, and not from the rest.
- The falls of a stack are quiet for the stacks you name; the recovery of a
  container is a switch of its own.
- Rules are picked one by one, and the limits by account.
- The news of codex releases is one switch, and the Quiet button of its push
  turns it off whole.

The choice is read before every push. A choice that cannot be read holds nothing
back.

**A push that names its source carries a Quiet button.** Pressed in the
notification shade, it turns that source off — the project, the stack, the rule,
the probes or the limits of that account — and a quiet push of its own says
whether the panel took it. It is turned back on on the Notifications screen. A
tap on the push itself opens the panel, and a push about a session opens that
session.

## A push about a session does not go where the session is open

The device showing that conversation is skipped. The screen marks that it is
being watched and the mark goes stale in under a minute, so a phone put down
gets the next one.

## Subscriptions

A push is a subscription of **one browser**, made on the device and revoked with
it (Web Push, VAPID). It needs a secure context, so an address without a
certificate has no pushes at all — see [Network and access](Network-and-access).
A subscription the push service reports dead is removed; the page checks its
own against the server every time the panel opens, and the worker subscribes
again when the browser changes the subscription.

## What the panel deliberately does not offer

Quiet hours and reminders. What is heard is chosen by kind and by source; when
is not a setting, and a reason that stands is not pushed again until it is gone
and comes back.
