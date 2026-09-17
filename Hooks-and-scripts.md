# What a session gains: the hooks

Two additions to claude are **not optional**. Without the first the panel is
blind to questions, without the second to the subscription.

| Hook | Why it is not optional |
|---|---|
| **the question hook** (`agent/ask-hook.py`, on `Notification`) | a session reports a question only through it: the record of the call reaches the transcript after the answer, so without the hook the card never arrives |
| **the status line** (`deploy/claude/prompt-stamp.py` and the status line script) | the only place the 5h and 7d percentages are ever said; the script goes first in the chain and passes the payload on to whatever status line was there |

The rest is convenience for sessions, not the panel's eyes, and each is
installed on its own.

| Hook | Event | What it gives |
|---|---|---|
| `deploy/claude/prompt-stamp.py` | `UserPromptSubmit`, `PostToolBatch` | every prompt arrives with today's date, how much context is left, the limits of the account and the load of the machine |
| `deploy/claude/cost-snapshot.py` | `Stop`, `SubagentStop` | a line per turn into the account's own `logs/cost.jsonl`: where the tokens went |
| `deploy/claude/artifact-copy.py` | `PostToolUse` on `Artifact` | the panel keeps a copy of every page a session publishes — see [Artifacts](Artifacts) |
| `deploy/claude/brief-waiting.py` | `SessionStart` | a session starting in a project where a brief is answered and unsent hears about it, since the session that asked is usually gone by then |
| `deploy/claude/context-guard.py` | `Stop` | past the threshold the session finalizes and restarts itself — see [Restarting a session](Restarting-a-session) |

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
executable bit — unlike the scripts a [skill](Skills) runs by path.

## The context guard is off unless asked for

It ships in the delivery, and it is not in anybody's `settings.json` by default.
Two things have to happen for a session to restart itself: the hook line in the
account, and a threshold in the launch parameters of the contour or the project
(`AACP_FINALIZE_AT`).
