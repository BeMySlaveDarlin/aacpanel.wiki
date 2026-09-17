# Permission modes, and the prompt on the phone

The mode a session starts in is a launch parameter, and the panel checks it
before the launch: claude is asked whether it takes that mode at all, and one it
refuses stops the launch with the answer quoted.

| Mode | What the session asks about |
|---|---|
| **manual** | permission for every action |
| **edits** | edits to files go without a question, everything else is asked |
| **auto** | the classifier decides: part of the actions go without a question |
| **plan** | the session looks and reasons, but does not act |
| **bypass, no asking** | nothing is asked. Neither is offered in the map, and a session running in one wears the badge in alarm colours |

The badge in the conversation header is what the session itself last said, with
how long ago it said it. A mode the panel does not know is shown as unknown
rather than guessed at.

## The prompt on the phone

When the console asks whether it may run something, the same prompt arrives in
the feed as a card: the command in full, the three answers numbered as they are
numbered on the machine, and the reach of the second one spelled out.

Answering here is answering in the console. Nothing else is typed into the
session on your behalf.

A keypress carries a fingerprint of the dialog it was aimed at, so an answer
meant for a question that has since changed is refused rather than applied to
the new one. Spaces are not part of that fingerprint: the terminal of the panel
sizes the window to the phone, and a line that wrapped differently is not a
different question.

## Why the panel never answers by itself

The panel does not type into a session on its own, not even to save it from a
full context. A watchdog outside would have to guess whether the session can
take a keystroke right now, and a guess that lands in an open dialog is an
answer given blind. What a session does about its own context is decided inside
it — see [When a session restarts itself](Restarting-a-session).
