# Sessions

Open **Sessions** to find the account, project and conversation you need. A card opens the conversation; **long-press on the phone** or **right-click at a desk** opens its action circle. Restart, Close, Pause and Pin live there, with availability and reasons shown for this session.

The list groups sessions by contour and project. Pinned session families stand first; projects needing you are called out. A pin follows the session name across restarts and reopening. At a desk, clicking the **project name** folds or unfolds its block; the folded heading keeps the session and waiting counts.

## Read the card

| State or detail | Meaning |
|---|---|
| Working | The agent is in a turn. |
| A question or permission | An answer is needed; open the conversation. |
| Background | The turn ended while agents, commands, observers or workflows still run. |
| Idle | No turn is running. A future alarm alone does not count as background work. |
| Pausing / sleeping | The session is finishing its step or waiting for its pause to end. |
| Saving / restarting | A [preparation or restart cycle](Session-lifecycle) is under way. |
| **waits for / owes** | Another session owes this one a reply or completed work, or this one owes another. Delivery alone does not finish the obligation. |
| **outside** | The panel can read but cannot control this session. |

The card also shows the model, context fill, role, checklist progress and pending moves when available. Open the contour's **Tasks** to inspect [tasks and handoffs](Tasks-and-handoffs). Account subscription limits include the age of their reading; [Usage](Usage-and-journals) is a separate transcript-based total.

## Sessions opened by another session

A session opened through `session_open` stands under its opener, including when its project differs. It moves to the parent's project block and shows its **own project name** before the session name. A child of that same project needs no extra project mark.

The tree has **three visible levels**:

1. The root session, or the stub of a parent that has closed.
2. Its children. Those **without children come first**, then those with a subtree. **Each group is ordered from earlier opening to later opening.**
3. All further descendants, under their second-level ancestor, in opening order. Deeper descendants stay at this third indentation.

```text
parent                         level 1
  helper opened later          level 2: no children, first group
  helper opened earlier        level 2: has children, second group
    worker                     level 3
    worker's helper            level 3, same indentation
```

The first two levels have their own folds for opened sessions and runs. A second-level fold hides its whole third-level subtree. Folds start open; their waiting indicators include hidden descendants, so folding does not hide the need for an answer. Runs an agent starts inside its work have a separate fold.

**Detach from parent** makes a session stand on its own. **Stand under…** chooses a mapped live session from **any project in the same contour**, excluding relationships that would make a cycle. The conversation continues; changing display ancestry grants no agent ownership of a session.

## How a session lives

| Agent / transport | What to expect |
|---|---|
| Claude, **tmux** | A terminal on the host. Questions and permissions can be relayed from its screen. |
| Claude, **stream** | A structured feed under a persistent holder. Questions and permissions are answered by request id. A host window requires moving to tmux. |
| Codex, **daemon** | A thread in its Codex home's daemon; conversation and controls use that protocol. |
| Codex, **tmux** | Codex's terminal attached to its daemon thread. Restart it from that terminal. |
| **outside** | A process or terminal the panel does not control. |

Moving Claude between tmux and stream resumes its conversation. An external terminal still attached to tmux can prevent moving it to stream. See [Terminal and repository](Terminal-and-repository) and [Codex sessions](Codex-sessions) for limits.

## Leave, pause or finish

**Stop the turn** interrupts current work. **Pause** asks a mapped session to finish its step and sleep; choose an end time or no end, and whether to include its opened children. A project or group can be paused together. **Continue** lifts the pause. A letter sent by another session also wakes a sleeping recipient and lifts its pause.

Use [Session lifecycle](Session-lifecycle) for Wrap up, Close and the different restart modes. Cancelling an alarm is separate from lifting a pause or stopping a turn.

## Archive and Resume

The archive is per contour, ordered by the last message. Open a closed conversation to read it; **Resume** brings it back with its history. A person resuming from the archive creates a root session with no parent. Claude uses its previous name or a free name if that one is taken; it can find its saved role under that name. Codex resumes its thread in the contour's daemon. A live conversation cannot be resumed a second time.
