# Architecture

The whole of it is
[`ARCHITECTURE.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/ARCHITECTURE.md)
in the repository. This page is the shape.

## The main constraint

The panel faces the internet and runs a machine. Those two facts pull in
opposite directions, and every decision here comes from holding them apart.

## Three processes

| Process | Where | Rights | Job |
|---|---|---|---|
| `aacpanel` | container, distroless, under the owner's uid | nothing on the host; docker read-only | HTTP, API, streams, rules, pushes, database |
| `aacpanel-agent` | host, system unit | reading only, no graphics and no docker | metrics and claude sessions → snapshot |
| `aacpanel-exec` | host, user unit | `docker.sock`, the graphical session; transcripts closed off | carrying out actions |

The sets of rights of the collector and the executor are **opposite**, and that
is the reason there are two of them and not one. The collector needs claude
transcripts — the whole conversation with the model is in there, keys, code,
everything at once; so its unit is cut down (`ProtectSystem=strict`,
`ProtectHome=read-only`, no graphics, no docker). The executor needs exactly the
opposite, and transcripts are closed to it explicitly.

Folding this into one process would mean giving the reader of the conversation
the right to run programs.

## Who talks to whom

```
              ┌──────────────────────────────────────────────┐
  browser ───►│ aacpanel (container)                         │
   https      │  · pages and bundle (embed)                  │
              │  · /api/*, SSE                               │
              │  · alert rules, pushes, history              │
              └───┬───────┬──────────┬──────────┬────────────┘
                  │       │          │          │
        compose   │       │ volume   │ socket   │ socket
        network   │       │ :ro      │          │
                  ▼       ▼          ▼          ▼
          socket-proxy  snapshot  chat.sock  sock / term.sock
           (GET-only)  state.json usage.sock
                                  review.sock
                  │       ▲          ▲          ▲
                  ▼       │          │          │
            docker.sock   └── aacpanel-agent    └── aacpanel-exec
                                 (host)                (host)
                                    │  ◄── seen.sock ───  │
                                    │                     │
                            /proc, claude           docker, tmux, claude,
                            transcripts;            the terminal window,
                            ask, brief, page,       the holders of the
                            notify.sock for the     stream sessions
                            hooks and tools of
                            sessions
```

**The snapshot.** The collector writes the state of the machine as a file into
the state directory; that directory is mounted into the service read-only.
Everything else that only the host knows travels the same way.

**The question, brief, call and page sockets** live in the collector's own
runtime directory, not in the state directory: the latter is mounted into the
service, and a session's question would become data the panel accepts from
whatever sticks out into the internet.

**The delivery socket.** The executor has no access to transcripts, yet typing
into a console is blind without them. It asks the collector over `seen.sock`
whether the message landed, whether the turn is over, which mode the session
was last in — and gets a fact back, never a line of the conversation.

**Questions beside the actions.** The service also asks the executor things over
the action socket — what it can do here, a session's permission, window, models,
MCP servers, status, commands, screens of settings, a question aside. A question
changes nothing and goes to no journal, and its list is closed like the list of
actions. The one that writes is the context guards: the executor keeps the cap
and the Auto restart of every place of the map in
`~/.local/state/aacpanel/guards.tsv` for the hook and the prompt stamp.

## The path of an action

A button on the phone becomes a **structure**, not a string for a shell: the
service validates it, writes it to the journal, hands it to the executor over
the unix socket, and the executor matches it against a closed list. See
[The executor](The-executor).

## Sessions on the stream

A session is kept one of two ways, chosen in the map. **In tmux** it is a
terminal: text goes in as keystrokes, a question is read off the screen and
answered with keys. **On the stream** it is `claude -p` with stream-json on both
pipes: a message is a line of JSON, a question and a permission are requests
with an id, and an answer is a reply to that id.

The pipes need a process that outlives the executor and the panel, the way the
tmux server does for a terminal: **the holder**, the executor's own binary in
its holding mode, started by the launcher in place of `tmux new-session`. It
lets out a narrow slice: a socket that answers the executor with the state of
the session and the requests waiting for a person, passing only a closed list of
control requests, and a state file the collector reads. The feed is still read
off the transcript. A session moves between the two with `session.switch`,
between turns and never under an open request. See
[Sessions on the stream](Sessions-on-the-stream).

## The panel's tools in a session

Every session the launcher starts, in the console or on the stream, gets the
executor as the MCP server `aacpanel` (`aacpanel-exec -mcp`): the checklist, its
role in the project, the brief, the call to the person, the notepad of secrets,
its own restart and close, new sessions and letters to other sessions, and the
observers and alarms that wake it later. The list lives in one place,
`internal/toolset`: the server serves it and the launcher allows the tools
marked allowed by name, so a session is never allowed a tool the server does
not have. The server finds the claude it serves through its parent process and
names the session by that claude's conversation and directory, never by what
the model says. The checklist and the role are files of the owner's state; the
brief, the call and the secrets go to the collector's sockets; the restart, the
close, the opening and the letter go to the panel's local listener as actions
of this machine; the observers and alarms go to the executor's own socket,
since the service must have no way to start a command on the host. See
[The panel's tools](Panel-tools).

## Codex sessions

A codex conversation is a thread of the app-server daemon of its codex home,
which serves every client of that home at once and plays the holder's part:
it outlives its clients and keeps the turn and the requests that wait for a
person. The executor keeps one connection per home over the daemon's control
socket and lists the loaded threads every two seconds; it holds a thread the
panel started until it closes it, and joins any other only while the panel
has something to do in it. The notifications that carry the
conversation are turned off at the handshake, so the executor stays as blind to
it as it is to claude's transcripts; the feed is the thread's rollout, read by
the collector as a transcript is. A codex no daemon serves is found by the
collector by its process, and a run of `codex exec` stands among the agents of
the claude session that started it. What the panel does to a thread is what the
protocol does, and every other action is refused by name. The panel also owns
the updates of the standalone codex: a user timer has the executor install a
release, check its protocol before any daemon moves, and restart each daemon on
it once no turn runs there. See [Codex sessions](Codex-sessions).

## Pushes

The service looks at the host every twenty seconds and pushes what changed, once
when a reason appears and once when it is gone; a call of a session travels
apart, the moment the collector takes it. What is heard is the person's choice,
kept once for every device, and a push that names its source carries a button
that quiets it. See [Alerts and pushes](Alerts-and-pushes).

## The map

What a session of a project starts with is a **schema** in the code: each launch
parameter says where it may be kept, what its options mean, what an absent value
leaves to and when a running session takes a change. The screens are drawn from
it and the launcher reads exactly its keys. An effective value carries its layer
— the project, the contour, the account's `settings.json`, the panel's default
or claude. A save refuses what the launcher would refuse, a draft is answered
with the command it would run before it is written, a group is a shelf rather
than a level, and the map keeps a journal of its own from which a deleted
project is taken back. A contour stands for an account the host already has.
See [Settings of the map](Settings-of-the-map).

## Collection

- **A session is recognised by its process, not by the freshness of a file**:
  session names are reused between runs, and yesterday's conversation under the
  same name is a different conversation.
- **The archive is ordered by when a conversation last spoke**, not by when its
  file was last written to: claude appends a title or a mode to a transcript
  long after the talk ended.
- **How full the context is gets counted on the spot**, by the same parsing that
  counts it for closed conversations — one session must show one number before
  and after it is closed.
- **Token usage** is a separate round, on demand, one at a time: the parsing
  runs into the processor of the machine being watched.

## Reading a repository

- **Git runs in the collector**, because reading a repository is reading and the
  service has no rights on the host. What comes back is raw: a list of changed
  files, one directory, one blob, the diff of one file. The cutting into hunks
  and the colouring happen in the service, where a mistake costs a redraw rather
  than a shell command.
- **One list of changes** holds the commits of the branch, the working tree and
  what git does not know about yet. The tree on a screen and the run of diffs
  under it are the same set of files; counted twice they come apart.
- **Every window carries the revision it was read at** — the head, the merge
  base and the ids of the tracked files. A window asked for under a revision the
  repository has moved past comes back stale rather than stitched onto an older
  list.
- **Colour travels as spans**: a run length and a class number, not html. The
  same file as html is six to ten times its own size on the wire.
- **Git is asked in one language** whatever the host speaks: its output is read,
  not shown, and a reply parsed by its words comes apart under a translation.

## The front end

**There is no npm in the project.** preact, htm, uPlot and xterm lie as files in
`web/vendor`, built by esbuild, which is pulled in through `go.mod` as an
ordinary Go library. The bundle goes into the binary through `embed`.

**There are two shells, the screens are shared.** The phone has its own
navigation, the wide screen has its own; the screens are the same ones. What
depends on width is the layout around the screens, not the screens themselves.

**The page has no external domains at all.** The fonts are vendored and sit in
the service worker precache with the shell. The panel installs as a PWA and
works offline as far as that makes sense.

## What the panel does not have, and why

- **Control of other machines.** Only its own host.
- **`POST` on the socket-proxy.** Never: that is where the point of the split
  disappears.
- **Editing the panel's own settings from the screen.** The list of `host.env`
  and `.env` settings is shown read-only: the cost of changing them differs from
  "right away" to "recreate the container", and one identical button would
  deceive the human. The map of contours, groups and projects is edited from the
  screen; that is data, not the panel's setup.
- **Power and the graphics card.**
- **A task registry.** It lives as a claude plugin; on somebody else's install
  the buttons would honestly answer "not found".
- **Actions of its own on a session.** The panel never types into a session by
  itself — see [When a session restarts itself](Restarting-a-session).
- **Quiet hours and reminders for pushes.** What reaches the phone is chosen by
  kind and by source — see [Alerts and pushes](Alerts-and-pushes).
- **Safari.** The panel lives in one browser.
