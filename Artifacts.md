# Artifacts

A session publishes an artifact — a page — into the account it works under. The
person reading the panel is signed into one account at a time, and a machine
that serves several contours publishes under several: the address on the card
then opens for whoever happens to match and refuses everyone else.

So the panel **keeps a copy of the page as it goes out**, and shows the copy.
The card in the feed carries both: the copy, which opens for anyone reading the
panel, and the original link.

## What the copy is

The copy is the page and nothing else. Its supporting files and its uploaded
assets stay where they were published: a page built from several files shows
here without them. Copies are swept by age, by count and by the room they take
together, and they never enter the database — the page is somebody's document,
and it belongs on the host with the transcripts.

## Why it opens in a sandbox

A kept page is foreign code, and it runs. A page that draws nothing is not the
page anybody published, so the frame it opens in may run scripts. What it may
not have is the **origin of the panel**: without that the cookie is not the
page's to read, and the route serving the copy repeats the sandbox in a header
of its own, so the rule holds even when the address is opened outside any frame.

This is the one place in the panel where foreign markup runs at all. A file of
the project, inlined into a frame with the document itself, inherits the origin
of the page it sits in and therefore stays without scripts.

## How the copy gets there

A `PostToolUse` hook on the `Artifact` tool — `aacpanel-exec hook
artifact-copy`, Page copies in the kit — hands the page to the collector over a
socket of its own. Without the hook the card has only its link.
