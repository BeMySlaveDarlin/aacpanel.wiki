# What a session gains: the skills

Four skills ship with the panel and are copied into the skills directory of
every claude account that should have them (`<account>/skills/`). A contour
without them is not broken — the session simply does not have the command.

| Skill | What it does |
|---|---|
| **`/restart-session`** | restarts the session in place, in the same directory and under the same name |
| **`/notify`** | the session calls the person to it: one line arrives on the phone as a push that opens that very session. It is not a question — nothing waits for an answer and the turn goes on |
| **`/brief`** | the session publishes a long piece with questions in it, read in the panel at whatever length it takes; the answers come back as an ordinary message — see [Briefs](Briefs) |
| **`/cross-profile-message`** | a message to a session living in another contour. Needed only where there are several accounts |

## The scripts behind them

Each skill is a `SKILL.md` that tells the agent to run a script of the delivery
by its path:

| Skill | Script |
|---|---|
| `/restart-session` | `deploy/claude/restart-session.sh` |
| `/notify` | `deploy/claude/notify.py` |
| `/brief` | `deploy/claude/brief.py` |
| `/cross-profile-message` | `deploy/claude/cross-profile-msg.py` |

A script called by path has to be executable and carry a shebang; a test of the
delivery reads the skills the way the agent reads them and fails if one of the
three is missing.

## How they reach the host

Every one of them talks to the collector over a **unix socket in its own runtime
directory**, never to the service. Data from a session is taken by the host, not
by the process that faces the internet:

| Socket | Carries |
|---|---|
| `ask.sock` | a session's question |
| `brief.sock` | a published brief and its removal |
| `notify.sock` | a call to the person |
| the page socket | a copy of a published artifact |

## Keeping a local copy on purpose

A skill of the delivery may be deliberately different on a given machine — a
local variant that calls scripts directly instead of asking the panel. Mark it
with `make skills-local SKILL=<name> WHY='...'` and `make skills-diff` will stop
calling it a drift; when the shipped file moves on, the mark goes stale and the
check says so.
