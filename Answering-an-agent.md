# Answering an agent

The conversation is a feed: messages, thinking, tool calls, letters from other
sessions and from subagents, attachments, and the notes claude gives on its own
— a warning, a summary after a while away, background tasks that finished.
Beside the replies stands what each piece of work did — its calls by kind, the
files it touched — and a call opens whole with a tap. Below it is the
composer. Everything that goes into a session from
here is one of the actions the [executor](The-executor) knows — nothing is typed
into a session on your behalf. A [codex thread](Codex-sessions) is answered from
the same feed, with the actions codex takes.

## What you can do from the feed

| What | The action behind it |
|---|---|
| write a message | `session.send` |
| run a command typed after `!` — its output goes to the model, as at a terminal | `session.shell` |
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
A letter from one session to another (`session.letter`) is not sent from here
either: a session writes it with the panel's `send_to_session` tool, and the
feed of the recipient shows it as a letter, not as its person's words.

A question aside — `/btw` — is not an action. On the stream claude answers it
from what the conversation holds and writes neither the question nor the answer
into it; the answer comes back to the one who asked and is kept nowhere.

## The question card

A question opens a sheet from the bottom of the phone, and a window at a desk:
several questions at once, one pick or several, the previews and drawn layouts
an option carries, an answer in your own words, and a way to dismiss it —
alone, or to discuss it. How it is answered depends on where the session
lives.

**In the console** the options are the ones the terminal numbers, and answering
on the phone is pressing keys in the console. A note beside a pick is refused:
the terminal dialog has no field for one.

**In the feed** a question is a request with an id, and the answer is a reply to
it — structure, not keys. A free answer and "discuss" are open whatever the
layout, a note can go beside a pick, and a permission shows the tool's whole
input rather than what fits a screen. An answered permission stays in the feed
as a card, drawn like an answered question.

A permission prompt comes up as a dock of the same make, edge to edge on a
phone and under the conversation at a desk: the request folded to its first
lines with the rest a tap away, the reason it asks, and the answers, the one
that holds from now on marked so — see [Permission modes](Permission-modes).

## Waiting, and what the panel says about it

The header of a conversation says what the session is doing and how full its
context is; the badge is what the session itself last said, with how long ago it
said it. The line over the composer says what it does right now — the call out,
its kind, how long it has been out, or what it waits on after its turn — and,
where the session keeps one, the step of its checklist, which opens whole.

Background work a session started is counted in chips and listed: background
tasks with their output, subagents with their phase and how full their context
is, workflows with their phases, agents and result. A task and a subagent can
be stopped, and a subagent opens as a feed of its own. A session whose own turn
is over while its agents work says so rather than thinking.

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
A file a session sends to you opens from its card — a picture full screen with
zoom, a player, a table, code, a document; only files under the directory of the
conversation are served. A page among them is read whole before it is drawn and
opens as a document over the screen, up to 8 MB; past that it is saved rather
than drawn in part. Code, logs and other text are read in windows, the next one
a press away. A page a session publishes as an artifact comes back as a card
with a copy kept on the host — see [Artifacts](Artifacts).
