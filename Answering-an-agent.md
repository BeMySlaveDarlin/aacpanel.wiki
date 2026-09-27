# Answering an agent

The conversation is a feed: messages, thinking, tool calls, subagent messages,
attachments. Below it is the composer. Everything that goes into a session from
here is one of the actions the [executor](The-executor) knows — nothing is typed
into a session on your behalf.

## What you can do from the feed

| What | The action behind it |
|---|---|
| write a message | `session.send` |
| take back a message still waiting in the queue, or take it back into the composer to edit — in the feed | `session.unqueue` |
| answer an `AskUserQuestion` card — with an option or in your own words | `session.answer` |
| dismiss a question | `session.dismiss` |
| answer a permission prompt | `session.permit` |
| close a screen the session put up by itself, so that what is typed next reaches the conversation | `session.escape` |
| stop the turn | `session.stop` |
| stop a piece of background work or a subagent | `task.stop`, `agent.stop` |
| send a file | `session.file` |
| send a slash command from a closed list | `session.command` |
| pick the model, the effort or the permission mode from the session's list | `session.set` |
| reconnect, enable or disable an MCP server — in the feed | `session.mcp` |
| rename the session — in the feed | `session.rename` |
| switch Remote Control on or off | `session.remote` |
| move the session between the console and the feed | `session.switch` |
| open a window on the host desktop | `window.open` |
| close or kill the session | `session.close`, `session.kill` |
| restart the machine's home session | `session.restart` |

Answering a question and dismissing it are **different actions**, because their
consequences differ. A file is a kind of its own rather than a field inside a
message, so that an executor too old to send files says so instead of silently
throwing the file away.

A project session is not restarted from here: it asks for its own restart, and
comes back as its project — see [When a session restarts itself](Restarting-a-session).

A question aside — `/btw` — is not an action. On the stream claude answers it
from what the conversation holds and writes neither the question nor the answer
into it; the answer comes back to the one who asked and is kept nowhere.

## The question card

A session reports a question through the question hook, and the card carries the
options. How it is answered depends on where the session lives.

**In the console** the options are the ones the terminal numbers, and answering
on the phone is pressing keys in the console. A note beside a pick is refused:
the terminal dialog has no field for one.

**In the feed** a question is a request with an id, and the answer is a reply to
it — structure, not keys. A free answer and "discuss" are open whatever the
layout, a note can go beside a pick, and a permission shows the tool's whole
input rather than what fits a screen. An answered permission stays in the feed
as a card, drawn like an answered question.

Permission prompts arrive the same way, with the command in full and the reach
of the middle answer spelled out — see [Permission modes](Permission-modes).

## Waiting, and what the panel says about it

The header of a conversation says what the session is doing and how full its
context is; the badge is what the session itself last said, with how long ago it
said it. Background work a session started — shells, subagents — is listed and
can be stopped from the same screen, including the work a subagent sent to the
background.

A session that waits longer than it should, finishes a long turn, asks, calls or
ends raises a push — see [Alerts and pushes](Alerts-and-pushes).

## The archive

Closed conversations stay. The archive is ordered by when a conversation last
spoke, not by when its file was last written to, and it is asked for **one
contour at a time**: a single page over every contour would be filled by
whichever contour is being worked in, and the quieter ones would start several
pages down.

A conversation opens from the archive with resume, which brings it back with its
own history.

## Files and pages

A file sent from the phone lands in the session's directory of the conversation.
A page a session publishes comes back as a card with a copy kept on the host —
see [Artifacts](Artifacts).
