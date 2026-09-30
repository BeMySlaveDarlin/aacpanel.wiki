# What a session gains: the hooks

The [installer](Install) puts the hooks into the `settings.json` of every claude
account it serves, as the kit says. Two go into **every account** and do not
come off:

| Addition | Why it goes everywhere |
|---|---|
| **the question hook** (`agent/ask-hook.py`, on `PreToolUse` with the matcher `AskUserQuestion`) — Question relay in the kit | a session in the console reports a question only through it: the record of the call reaches the transcript after the answer, so without the hook the card never arrives. A session on the stream hands its question to its holder as a request, hook or not |
| **the status line** (`agent/rate-snapshot.sh`) — Limits snapshot in the kit | claude says the 5h and 7d percentages to the status line of a terminal; the script writes them for its account, with the model and the effort the console runs, and passes the payload on to whatever status line was there. Without it the limits come only from the executor's probe — a `claude -p` on haiku per account once its snapshot is ten minutes old, a share of the very limit it reads |

The rest is convenience for sessions, not the panel's eyes. Four are checked in
the kit for you, two wait to be asked for:

| Hook | Event | In the kit | What it gives |
|---|---|---|---|
| `deploy/claude/artifact-copy.py` | `PostToolUse` on `Artifact` | Page copies, checked | the panel keeps a copy of every page a session publishes — see [Artifacts](Artifacts) |
| `deploy/claude/brief-waiting.py` | `SessionStart` | Brief reminder, checked | a session starting in a project where a brief is answered and unsent hears about it, since the session that asked is usually gone by then |
| `deploy/claude/context-guard.py` | `Stop` | Context cap, checked | past its context cap a session with Auto restart wraps up and restarts itself — see [When a session restarts itself](Restarting-a-session) |
| `deploy/claude/checklist-reminder.py` | `Stop` | Checklist nudge, checked | a session that has the panel's checklist tool and did work past an unfinished checklist it did not touch is asked once whether the checklist changed — see [Panel tools](Panel-tools) |
| `deploy/claude/prompt-stamp.py` | `UserPromptSubmit`, `PostToolBatch` | Prompt stamp, on request | every prompt arrives with today's date, how full the context is and where the project's context cap falls in the window (`finalize from 160k`, and `CONTEXT past the cap` once it is over; with Auto restart, `auto restart at 160k` and no alarm), the limits of the account and the load of the machine. It costs tokens in every message |
| `deploy/claude/cost-snapshot.py` | `Stop`, `SubagentStop` | Cost snapshot, on request | a line per turn into the account's own `logs/cost.jsonl`: where the tokens went, the session apart from its subagents |
| `deploy/claude/background-reminder.py` | `Stop` | Background work, on request | a command or a watch left running in the background for over an hour is named to the session, once every two hours at most, with a word more for a wait loop that has no time limit; subagents and workflows end on their own and are not named |

The kit holds two more parts that are not hooks: Panel tools, always, and
Self-restart, checked — see [The panel's tools](Panel-tools). And one on request
that is not claude's at all: **Docker cleanup**, the user timer
`aacpanel-docker-gc.timer`, which once a week removes docker's build cache older
than two weeks and the untagged images — of the whole machine, not only the
panel's. The installer puts the timer and its service among your user units
and enables the timer; `./install.sh check` warns when it is off. A later run
whose kit leaves it out takes both away, as uninstall does.

Two scripts in the same directory are not hooks, and nothing installs them:

| Script | What it does |
|---|---|
| `deploy/claude/restart-via-panel.py` | the restart of the `session_restart` tool, for a script or a skill run inside a session: names the session by `CLAUDE_CODE_SESSION_ID`, asks the panel's local listener to bring it back as its project, and asks nothing while its agents, workflows or background commands are at work (`--anyway` asks all the same). Exit 0: taken; 1: refused or no answer; 2: held off by the work |
| `deploy/claude/stream-contract.py` | runs every request of the stream protocol the feed leans on against the installed claude, a dozen short turns on haiku, and names the one that changed — the first thing to run when the feed breaks after claude updated itself. `make stream-contract` runs it |

**An addition that a script of your own already does is left out of the kit:**
two hooks on one event give two stamps in every message.

## How they are wired

Each is an entry in the account's `settings.json`, in a group of its own under
its event, calling the script with `python3` and the path in the clone, behind
a check that the script is there:

```json
{"hooks": {"PostToolUse": [
  {"matcher": "Artifact",
   "hooks": [{"type": "command", "command": "test -f <clone>/deploy/claude/artifact-copy.py && python3 <clone>/deploy/claude/artifact-copy.py", "timeout": 10}]}
]}}
```

The check is there because python on a missing file exits 2, which claude reads
as "do not stop" for a `Stop` hook, "throw the prompt away" for
`UserPromptSubmit` and "refuse the call" for `PreToolUse`: a clone moved or a
script renamed would hold every session of the account. Behind the check such
a hook exits 1, an error claude reports under every turn and passes over, until
the clone is back or the installer runs again.

Because they are called with the interpreter named, these files do not need an
executable bit. The installer edits the file as JSON, keeping the order of its
keys and every hook of your own; a hook of the panel's already there is changed
where it stands, never added twice, and a file that does not parse is left
untouched with the run stopped on it. Where the state directory is not
`/var/lib/aacpanel`, the context guard, the prompt stamp and the background
reminder are told it: `… && AACP_STATE_DIR='<state>' python3 …`.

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
