# What a session gains: the hooks

Two additions go into **every account**.

| Addition | Why it goes everywhere |
|---|---|
| **the question hook** (`agent/ask-hook.py`, on `PreToolUse` with the matcher `AskUserQuestion`) | a session in the console reports a question only through it: the record of the call reaches the transcript after the answer, so without the hook the card never arrives. A session on the stream hands its question to its holder as a request, hook or not |
| **the status line** (`agent/rate-snapshot.sh`) | claude says the 5h and 7d percentages to the status line of a terminal; the script writes them for its account, with the model and the effort the console runs, and passes the payload on to whatever status line was there. Without it the limits come only from the executor's probe — a `claude -p` on haiku per account once its snapshot is ten minutes old, a share of the very limit it reads |

The rest is convenience for sessions, not the panel's eyes, and each is
installed on its own.

| Hook | Event | What it gives |
|---|---|---|
| `deploy/claude/prompt-stamp.py` | `UserPromptSubmit`, `PostToolBatch` | every prompt arrives with today's date, how full the context is and where the project's context cap falls in the window (`finalize from 160k`, and `CONTEXT past the cap` once it is over; with Auto restart, `auto restart at 160k` and no alarm), the limits of the account and the load of the machine |
| `deploy/claude/cost-snapshot.py` | `Stop`, `SubagentStop` | a line per turn into the account's own `logs/cost.jsonl`: where the tokens went |
| `deploy/claude/artifact-copy.py` | `PostToolUse` on `Artifact` | the panel keeps a copy of every page a session publishes — see [Artifacts](Artifacts) |
| `deploy/claude/brief-waiting.py` | `SessionStart` | a session starting in a project where a brief is answered and unsent hears about it, since the session that asked is usually gone by then |
| `deploy/claude/context-guard.py` | `Stop` | past its context cap a session with Auto restart wraps up and restarts itself — see [When a session restarts itself](Restarting-a-session) |
| `deploy/claude/checklist-reminder.py` | `Stop` | a session that has the panel's checklist tool and did work past an unfinished checklist it did not touch is asked once whether the checklist changed — see [Panel tools](Panel-tools) |

Two scripts in the same directory are not hooks:

| Script | What it does |
|---|---|
| `deploy/claude/restart-via-panel.py` | the restart of the `session_restart` tool, for a script or a skill run inside a session: names the session by `CLAUDE_CODE_SESSION_ID`, asks the panel's local listener to bring it back as its project, and asks nothing while its agents, workflows or background commands are at work (`--anyway` asks all the same). Exit 0: taken; 1: refused or no answer; 2: held off by the work |
| `deploy/claude/stream-contract.py` | runs every request of the stream protocol the feed leans on against the installed claude, a dozen short turns on haiku, and on a pass leaves the version for the panel; a session on the stream running another version is marked as not checked for the feed. `make stream-contract` runs it |

**An addition that a script of your own already does is not installed on top:**
two hooks on one event give two stamps in every message.

## How they are wired

Each is a line in the account's `settings.json`, calling the script with
`python3` and a path:

```json
{"hooks": {"PostToolUse": [
  {"matcher": "Artifact",
   "hooks": [{"type": "command", "command": "python3 <repo>/deploy/claude/artifact-copy.py", "timeout": 10}]}
]}}
```

Because they are called with the interpreter named, these files do not need an
executable bit.

## The context guard is off unless asked for

It ships in the delivery, and it is not in anybody's `settings.json` by default.
Two things have to happen for a session to restart itself: the hook line in the
account, and Auto restart switched on in the launch parameters of the contour or
the project. The context cap is there either way — the prompt stamp names it
whether or not the hook is installed.
