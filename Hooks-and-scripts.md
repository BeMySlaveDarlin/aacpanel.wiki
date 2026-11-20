# What a session gains: the hooks

The [installer](Install) puts the hooks into the `settings.json` of every claude
account it serves, as the kit says. Every hook is the executor itself,
`aacpanel-exec hook <name>`: it needs neither python nor the tree of the panel
on the machine, only the binary every install has. Three additions go into
**every account** and do not come off:

| Addition | Why it goes everywhere |
|---|---|
| **the question hook** (`aacpanel-exec hook ask-hook`, on `PreToolUse` with the matcher `AskUserQuestion`) — Question relay in the kit | a session in the console reports a question only through it: the record of the call reaches the transcript after the answer, so without the hook the card never arrives. A session on the stream hands its question to its holder as a request, hook or not |
| **the turn-end check** (`aacpanel-exec hook turn`, on `Stop`) — Question relay in the kit | a question to the person left in prose reaches nobody: the panel shows only the card of the question tool. A model reads the end of a candidate turn once, and a session that asks in words, or leaves a task for the person's hands in words, is held with one line: ask through `AskUserQuestion`, hand the task over with [`request`](Panel-tools). The second end of the same turn passes. Off with **Check turn endings with haiku** in [Notifications](Alerts-and-pushes); a session of codex is not checked |
| **the status line** (`aacpanel-exec statusline`) — Limits snapshot in the kit | claude says the 5h and 7d percentages to the status line of a terminal; the executor writes them for its account, with the model and the effort the console runs, and passes the payload on to whatever status line was there. Without it the limits come only from the executor's probe — a `claude -p` on haiku per account once its snapshot is a minute old (`AACP_LIMITS_EVERY` makes that longer), a share of the very limit it reads |

The rest is convenience for sessions, not the panel's eyes. Four are checked in
the kit for you, one waits to be asked for:

| Hook | Event | In the kit | What it gives |
|---|---|---|---|
| `artifact-copy` | `PostToolUse` on `Artifact` | Page copies, checked | the panel keeps a copy of every page a session publishes — see [Artifacts](Artifacts) |
| `context-guard` | `Stop` | Context cap, checked | past its context cap a session with Auto restart wraps up and restarts itself — see [When a session restarts itself](Restarting-a-session) |
| `checklist-reminder` | `Stop` | Checklist nudge, checked | a session that has the panel's checklist tool and did work past an unfinished checklist it did not touch is asked once whether the checklist changed — see [Panel tools](Panel-tools) |
| `prompt-stamp` | `UserPromptSubmit`, `PostToolBatch` | Prompt stamp, checked | every prompt arrives with today's date, how full the context is and where the project's context cap falls in the window (`finalize from 160k`, and `CONTEXT past the cap` once it is over; with Auto restart, `auto restart at 160k` and no alarm), the limits of the account and the load of the machine. It is also how a session learns its role after a resume, or when the role is set or changed while it runs: the stamp says the role once a conversation and again when it changes or the conversation is compacted. It costs tokens in every message |
| `background-reminder` | `Stop` | Background work, on request | a command or a watch left running in the background for over an hour is named to the session, once every two hours at most, with a word more for a wait loop that has no time limit; subagents and workflows end on their own and are not named |

The kit holds two more parts that are not hooks: Panel tools, always, and
Self-restart, checked — see [The panel's tools](Panel-tools). And one on request
that is not claude's at all: **Docker cleanup**, the user timer
`aacpanel-docker-gc.timer`, which once a week removes docker's build cache older
than two weeks and the untagged images — of the whole machine, not only the
panel's. The installer puts the timer and its service among your user units
and enables the timer; `./install.sh check` warns when it is off. A later run
whose kit leaves it out takes both away, as uninstall does.

**Codex runs two of them as well.** Every codex home the installer wires gets
the question hook and the prompt stamp in its `hooks.json`, in the same form,
and the trust of each in its `config.toml` — codex passes over a hook it does
not trust without a word. The person's own hooks there stay as they are.

One tool of the tree is not a hook, and nothing installs it: `make
stream-contract` runs `cmd/stream-contract`, every request of the stream
protocol the feed leans on against the installed claude, a dozen short turns on
haiku, and names the one that changed — the first thing to run when the feed
breaks after claude updated itself.

**An addition that a script of your own already does is left out of the kit:**
two hooks on one event give two stamps in every message.

## How they are wired

Each is an entry in the account's `settings.json`, in a group of its own under
its event, calling the executor with the name of the hook:

```json
{"hooks": {"PostToolUse": [
  {"matcher": "Artifact",
   "hooks": [{"type": "command", "command": "<home>/bin/aacpanel-exec hook artifact-copy", "timeout": 10}]}
]}}
```

A hook of the executor exits 0 whatever it meets — an unknown name, a payload
that does not read, a failure of its own — since an exit of 2 is claude's word
to hold: "do not stop" for a `Stop` hook, "throw the prompt away" for
`UserPromptSubmit` and "refuse the call" for `PreToolUse`. What a hook has to
say goes in the JSON of its answer instead. An executor that is not there makes
the shell exit 127, an error claude reports under every turn and passes over,
until the installer runs again.

The installer edits the file as JSON, keeping the order of its keys and every
hook of your own; a hook of the panel's already there is changed where it
stands, never added twice — an entry that ran a python script of the tree is
rewritten in the executor's form — and a file that does not parse is left
untouched with the run stopped on it. The entries of retired parts are taken
out on every run. Where the state directory is not `/var/lib/aacpanel`, the
context guard, the prompt stamp and the background reminder are told it:
`AACP_STATE_DIR='<state>' <home>/bin/aacpanel-exec hook …`.

A part taken out of the kit on a later run takes its hook out, and uninstall
takes out all of them: a `settings.json` nobody touched since the installer
wrote it goes back byte for byte, one changed since loses the panel's lines and
keeps the rest. The file of every step by hand is in
[`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md),
S12.

## The context guard waits for Auto restart

The installer puts the hook in by default, and it restarts nothing on its own.
A session restarts itself only where both hold: the hook in its account, and
Auto restart switched on in the launch parameters of the contour or the
project. The context cap is there either way — the prompt stamp names it
whether or not the hook is installed.
