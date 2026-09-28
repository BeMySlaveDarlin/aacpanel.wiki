# Permission modes, and the prompt on the phone

The mode a session starts in is a launch parameter, and the panel checks it
before the launch: claude is asked whether it takes that mode at all, and one it
refuses stops the launch with the answer quoted.

| Mode | What the session asks about |
|---|---|
| **Manual** | permission for every change |
| **Accept edits** | edits to files go without a question, everything else is asked |
| **Auto** | claude decides what to ask: part of the actions go without a question |
| **Plan** | the session looks and reasons, but changes nothing |
| **bypass, no asking** | nothing is asked. Neither is offered in the map or in the picker, and a session running in one wears the badge in alarm colours |

The badge in the conversation header is what the session itself last said, with
how long ago it said it. A mode the panel does not know is shown as unknown
rather than guessed at.

## Changing the mode of a live session

**In the feed** the mode is picked from the session's list in the header, and
the change is claude's own request: it holds from that moment. A mode changed
in the map reaches a running feed session the same way — the page offers it
after the save.

**In the console** the mode is switched on the session's own screen, with the
key that cycles the modes; the panel does not press it. A mode changed in the
map reaches a console at its next start.

The two modes that stop a session asking are not in the list: a tap on a phone
is not how that is decided.

## The prompt on the phone

When a session asks whether it may run something, the prompt comes up as a
dock — edge to edge on a phone, under the conversation at a desk: the request
folded to its first lines with the whole a tap away, the reason it asks, and the
answers with the reach of each spelled out, the one that holds from now on
marked so. On a phone that is put down, the push "Waiting for permission" calls
you to it.
Answering here is answering the session; nothing else is typed into it on your
behalf.

**In the console** the dock is read off the screen, with the answers numbered
as they are numbered on the machine. A keypress carries a fingerprint
of the dialog it was aimed at, so an answer meant for a question that has since
changed is refused rather than applied to the new one. Spaces are not part of
that fingerprint: the terminal of the panel sizes the window to the phone, and a
line that wrapped differently is not a different question.

**In the feed** the prompt is a request with an id and the answer is a reply to
that id: nothing is guessed from what a terminal drew, and the card shows the
tool's whole input rather than what fits a screen. Once answered, it stays in
the feed as a card — allowed once, allowed for good or refused — at the result
of the call. A permission answered in the console leaves no such card: the
console keeps nothing of it.

## Why the panel never answers by itself

The panel does not type into a session on its own, not even to save it from a
full context. A watchdog outside would have to guess whether the session can
take a keystroke right now, and a guess that lands in an open dialog is an
answer given blind. What a session does about its own context is decided inside
it — see [When a session restarts itself](Restarting-a-session).
