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
| stop an observer, cancel an alarm the session asked the panel for | `observer.stop`, `alarm.cancel` |
| send a file | `session.file` |
| send a slash command from a closed list | `session.command` |
| pick the model, the effort or the permission mode from the session's list | `session.set` |
| reconnect, enable or disable an MCP server — in the feed | `session.mcp` |
| rename the session — in the feed | `session.rename` |
| give the session its role in the project, or clear it | `session.role` |
| take the session from under the session that opened it | `session.detach` |
| switch Remote Control on or off | `session.remote` |
| move the session between the console and the feed | `session.switch` |
| open a window on the host desktop | `window.open` |
| close or kill the session | `session.close`, `session.kill` |
| restart the session, from its row in the list or its menu at a desk | `session.restart` |

Answering a question and dismissing it are **different actions**, because their
consequences differ. A file is a kind of its own rather than a field inside a
message, so that an executor too old to send files says so instead of silently
throwing the file away.

A restart from a screen is a fresh one, and a project session comes back as its
project — see [When a session restarts itself](Restarting-a-session).
A letter from one session to another (`session.letter`) is not sent from here:
a session writes it with the panel's `send_to_session` tool, and the feed of
the recipient shows it as a letter, not as its person's words. A letter an
observer or an alarm of the panel sends the session is headed as theirs, by
name — an eye for an observer, a clock for an alarm — and not as an agent's.

**The role** is a sentence or two that tells the session from the other
sessions working in the same repository — which work there is its own. It is
kept by the account, the repository and the session's name, so it outlives a
restart, a close and a reopen under that name, and it stands on the session's
row. The session sets it itself or is given it by the session that opened it;
**Role…** among the tools of the conversation sets it by hand. The session
hears of it with its next prompt where the [prompt stamp](Hooks-and-scripts)
is installed, and at its next start otherwise.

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

**What the session waits on from you outside its turn** stands as a queue over the
composer, **Waiting for you** with its count, folded or open: the requests the
session left with the panel's `request` tool, an unopened call, its briefs to
answer and its secrets to fill in. A question and a permission prompt are not in
it — they stop the turn and take the screen themselves. An item scrolls the feed
to its card. A request is answered on its card, **Done** or **Can't** with an
optional note, and the answer goes to the session as a message, which the feed
shows as the panel's card — the answer and the note, with the words the session
got behind a fold; it leaves the queue when the session has it. The line under
the feed, **last reply**, is when the model last answered. A call leaves once the session is opened on any
device. The same count stands on the session's row in the lists, in place of
the mark of a call.

The header of a conversation says what the session is doing and how full its
context is; the badge is what the session itself last said, with how long ago it
said it. The line over the composer says what it does right now — the call out,
its kind, how long it has been out, or what it waits on after its turn — and,
where the session keeps one, the step of its checklist, which opens whole.

Background work a session started is counted in chips and listed: background
tasks with their output, subagents with their phase and how full their context
is, workflows with their phases, agents and result. A task and a subagent can
be stopped, and a subagent opens as a feed of its own. The observers and alarms
the session asked the panel for stand in the same list: an observer with its
command, what of it wakes the session, when it last did and how its command
ended, the end of its log a tap away and a stop while it runs; an alarm with
its note, when it rings next and how often, and a cancel.

**A session whose own turn is over while its work goes on reads "background"**
— its agents, commands, observers or workflows still run — rather than idle,
in the list and in the header of its conversation, and its project stands among
the working ones; on the graph at a desk its planet stays quiet, with its work
drawn as marks around it. An alarm or a wake-up ahead runs nothing, and a
session with only those stays idle.

A session that waits longer than it should, finishes a long turn, asks, calls or
ends raises a push — see [Alerts and pushes](Alerts-and-pushes).

## The archive

Closed conversations stay. The archive is ordered by when a conversation last
spoke, not by when its file was last written to, and it is asked for **one
contour at a time**: a single page over every contour would be filled by
whichever contour is being worked in, and the quieter ones would start several
pages down.

A conversation opens from the archive with resume, which brings it back with its
own history, under the name it ran under — so it finds its role again.

## Files and pages

A file sent from the phone lands in the executor's directory of files,
`~/.local/share/aacpanel-exec/files` (`$XDG_DATA_HOME` moves it, `AACP_FILES`
names another), readable by the owner alone and swept after a week; the message
the session gets carries its path.

A file a session sends to you, or names by its path, opens from the feed — a
picture full screen with zoom, a player, a table, code, a document. An absolute
path opens wherever it lies, the session's scratchpad and the files of other
projects among them; a relative one is read from the directory of the
conversation. The directory of the executor's secrets never opens, by any path
to it. A sound and a clip of any size play in the panel's player, and a PDF or
a picture opens in its own view, from the file's address: the download answers
by range, so the player seeks and a save cut off halfway goes on. A file is
handed over whole up to 128 MB; a sound or a clip that plays is not held to
that. A picture in SVG is saved, not shown, since it is a page with scripts of
its own. A page is read whole before it is drawn and opens as a document over
the screen, up to 8 MB; past that it is saved rather than drawn in part. Code,
logs and other text are read in windows, the next one a press away. A page a
session publishes as an artifact comes back as a card with a copy kept on the
host — see [Artifacts](Artifacts).
