# What a session gains: the skills

Four skills ship with the panel and are copied into the skills directory of
every claude account that should have them (`<account>/skills/`). A contour
without them is not broken — the session simply does not have the command.

| Skill | What it does |
|---|---|
| **`/restart-session`** | restarts the session as its project from the map: the project's launch, its contour, and the message after a restart as the first. A session in the feed restarts only this way; a console falls back to its own tmux pane when the panel does not answer |
| **`/notify`** | the session calls the person to it: one line arrives on the phone as a push that opens that very session. It is not a question — nothing waits for an answer and the turn goes on |
| **`/brief`** | the session publishes a long piece with questions in it, read in the panel at whatever length it takes; the answers come back as an ordinary message — see [Briefs](Briefs) |
| **`/cross-profile-message`** | a message to a session living in another contour. Needed only where there are several accounts |

## The scripts behind them

Each skill is a `SKILL.md` that tells the agent to run a script of the delivery
by its path:

| Skill | Script | How it reaches its target |
|---|---|---|
| `/restart-session` | `deploy/claude/restart-session.sh` | asks the panel over its local listener (`restart-via-panel.py`, `AACP_PANEL_URL`, `http://127.0.0.1:8777` by default) to restart the session by its conversation |
| `/notify` | `deploy/claude/notify.py` | the collector's `notify.sock` |
| `/brief` | `deploy/claude/brief.py` | the collector's `brief.sock` |
| `/cross-profile-message` | `deploy/claude/cross-profile-msg.py` | a headless `claude -p` under the other account, allowed `SendMessage` alone, which delivers the message there |

A script called by path has to be executable and carry a shebang; a test of the
delivery reads the skills the way the agent reads them and fails if one is
missing.

**The restart goes through the panel on purpose.** A project session has to
come back with the project's parameters, and those live in the map; a session
in the feed has no tmux pane to respawn, only the pipes its holder keeps. With
the local listener switched off, the skill restarts a console in its own pane
without the map's parameters and cannot restart a feed session at all.

**A message to another account costs a model call.** The registry of live
sessions is kept per account, so a session sees only its own neighbours; the
script starts a short headless session under the recipient's account in the
recipient's directory, and that one sends. Where the recipient is in the same
account, the script refuses and says to use `SendMessage` directly.

## The sockets of the collector

Data from a session is taken by the host, not by the process that faces the
internet. These sockets live in the collector's runtime directory, and the
hooks and scripts of the sessions dial them:

| Socket | Carries | Who dials it |
|---|---|---|
| `ask.sock` | a session's question | the question hook |
| `brief.sock` | a published brief and its removal | `/brief` |
| `notify.sock` | a call to the person | `/notify` |
| `page.sock` | a copy of a published artifact | the artifact hook |

## Keeping a local copy on purpose

A skill of the delivery may be deliberately different on a given machine — a
local variant that calls scripts directly instead of asking the panel. Mark it
with `make skills-local SKILL=<name> WHY='...'` and `make skills-diff` will stop
calling it a drift; when the shipped file moves on, the mark goes stale and the
check says so.
