# Alerts and pushes

## What raises a push

A session asking a question, calling you to it, publishing a brief, waiting
longer than it should, finishing a turn that ran long, or ending outside the
panel — a session in the feed that ends so means its holder or its claude died,
and the push names the conversation to resume from the archive; a container
that fell or went unhealthy, a whole stack gone dark, a check that stopped
answering, a rule tripping its threshold, a subscription burning past its own.

## What the panel deliberately does not offer

**One push when a reason appears and one when it is gone, with no reminders in
between.** There are no quiet hours and no importance threshold: the only
setting is whether the device is subscribed, and repeats are collapsed by the
server rather than by the phone.

**A push about a session does not go to the device where that session is open
right now.** The screen marks that it is being watched and the mark goes stale
in under a minute, so a phone put down still gets the next one.

## Subscriptions

A push is a subscription of **one browser**, made on the device and revoked with
it (Web Push, VAPID). It needs a secure context, so an address without a
certificate has no pushes at all — see [Network and access](Network-and-access).

## The rules

The rules travel with the panel in `internal/watchcfg/config.yaml` and are
brought to the database at every start, **matched by key rather than by name**:
a rule renamed keeps the alerts already attached to it, and one that leaves the
config is switched off with its history intact.

The screen shows them and takes the acknowledgement. Changing a threshold is a
change to the panel — a line in the config and a rebuild — not a field to edit
while the alarm is going.
