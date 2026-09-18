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
                  │       ▲          ▲          ▲
                  ▼       │          │          │
            docker.sock   └── aacpanel-agent    └── aacpanel-exec
                                 (host)                (host)
                                    │                     │
                            /proc, claude           docker, tmux, claude,
                            transcripts, ask.sock   the terminal window
```

**The snapshot.** The collector writes the state of the machine as a file into
the state directory; that directory is mounted into the service read-only.
Everything else that only the host knows travels the same way.

**The question, brief, call and page sockets** live in the collector's own
runtime directory, not in the state directory: the latter is mounted into the
service, and a session's question would become data the panel accepts from
whatever sticks out into the internet.

## The path of an action

A button on the phone becomes a **structure**, not a string for a shell: the
service validates it, writes it to the journal, hands it to the executor over
the unix socket, and the executor matches it against a closed list. See
[The executor](The-executor).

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
- **Editing settings from the screen.** The list is shown read-only: the cost of
  changing them differs from "right away" to "recreate the container", and one
  identical button would deceive the human.
- **Power and the graphics card.**
- **A task registry.** It lives as a claude plugin; on somebody else's install
  the buttons would honestly answer "not found".
- **Actions of its own on a session.** The panel never types into a session by
  itself — see [When a session restarts itself](Restarting-a-session).
- **Settings for notification delivery** — see [Alerts and pushes](Alerts-and-pushes).
- **Safari.** The panel lives in one browser.
