# Containers and the machine

## Containers

The screen is a tree: **stack → containers**, with processor, memory and size on
disk. From it: logs, start, stop and restart of a container, a whole stack up or
down.

What is deliberately not there: removing containers, images and volumes,
`docker exec`, editing compose, package operations. The full list of what the
host will do is in [The executor](The-executor).

**The panel's own container has no stop button.** Neither has the host's main
session a close button — the two are what everything else is being run from.

Docker is read through a **socket-proxy that answers `GET` only**. `POST` on it
will never be turned on: that is where the point of the split disappears.
Everything that changes a container goes the long way, through the executor on
the host.

## The machine

Processor, memory, disks, network, top processes, and checks on ports and
external services. History is rolled up by minute and by hour, and the charts
run from half an hour to a month.

The collector writes all of it as a **snapshot file** into the state directory,
which is mounted into the service read-only. The snapshot is parsed block by
block: one field handed over as a fraction where an integer is expected does not
bring down the writing of all the metrics — a half-parsed block is zeroed out
whole, and the failure is named on a screen rather than swallowed.

**The subscription percentages are a special case.** The 5h and 7d numbers do
not lie on disk and are not handed out by any API — the only place claude says
them is the status line, in the payload on stdin. So they are written by a
script the install puts first in the status line chain, and they live only while
at least one session is running. The header shows the age of what it has instead
of yesterday's figures.

## What the panel does not watch

**Power and the graphics card.** These sources will not be there where the panel
travels: a UPS watchdog is the machine's own housekeeping, and polling the
graphics card twice a minute wakes a laptop's discrete card for a chart nobody
looks at.

## Probes

Checks on ports and external services are configured in
`internal/watchcfg/config.yaml`, built into the binary. The collector on the
host can send probes of its own; those arrive by name, carry no key, and are
neither updated nor disabled when the service brings the config to the database.
