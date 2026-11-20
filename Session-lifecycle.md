# Session lifecycle

Use the action circle on a session card: long-press on the phone, right-click at a desk. Conversation controls expose supported actions too; **Wrap up** is in the command picker. A disabled action explains its limitation; **outside** sessions are read-only.

## Pick the action by what should remain

| Action | Result |
|---|---|
| **Stop the turn** | Interrupt current model work; keep the conversation open. Separate background work may need its own Stop. |
| **Pause / Continue** | Ask a mapped session to finish its step and sleep until a chosen time or until lifted. Continue lifts that pause. |
| **Wrap up** | Ask the session to save tasks and handoff, commit completed work and stop background work. Readiness marks it finalized and leaves it open. This takes a turn and spends usage. |
| **Save and close**, where offered | Save through the readiness cycle, then close. A session already finalized closes at once. |
| **Close immediately** | Skip preparation and close; unfinished work and background processes can end. The transcript stays. |
| **Restart** | Replace the running session; choose the mode below where available. |

A pause can include the session's opened children; a project or group can be paused together. An incoming letter wakes a sleeping recipient and lifts its pause. Stop, Close and cancelling an alarm are separate operations.

## Claude restart modes

| Mode | Conversation / first message | Preparation |
|---|---|---|
| **Clean restart** | New conversation, empty context, **no first message**. Old transcript in archive. | Immediate restart, without asking the agent to save. |
| **Restart and continue** | Restart the process and resume this same conversation. | No fresh-context preparation. |
| **Restart as auto-restart** | Fresh conversation, using the restart message. | Ask to save and stop work; wait for readiness and turn end. |

An immediate restart can stop agents, workflows, commands and observers. Read the dialog's list before confirming. Continuing preserves conversation history, not running background processes.

Save-and-close preparation and **Wrap up** are offered for eligible mapped Claude sessions with panel tools. A managed **Codex daemon thread** can restart into a **fresh thread**, retaining its place and children. It has no “continue the same thread” restart mode. Codex in tmux must restart from its terminal. Codex does not offer Claude's manual save-and-close or Wrap up preparation dialog.

## Automatic context restart

**Context cap** is a share of the model's window, default 80%, configurable from 50 to 95. The cap alone restarts nothing. With **Auto restart** off, the prompt stamp names the point from which to finalize.

With Auto restart on, the **panel service** owns the cycle:

1. It waits for a fresh snapshot and a free turn with no question or permission. The session must be a restartable mapped conversation with a known context window and no pause.
2. Near the cap it sends a preparation message. It can also prepare after ten idle minutes at 95% of the configured cap. The request leaves room for saving before the whole window fills.
3. The agent saves the registry and handoff, commits completed work as the project requires, and stops its background commands, agents, workflows and observers.
4. The agent calls **session_ready**, optionally giving the fresh session's opening intent, then ends its turn.
5. A later snapshot must show that turn over and background work stopped. The panel then starts the fresh conversation with the project's launch settings, account and working directory, including a worktree.

The card shows preparation and restart state. If a preparation turn ends without readiness, or readiness arrives while background work remains, the panel can remind it. **Five minutes after that reminder, a restart or save-and-close may be forced even with preparation unfinished.** Wrap up has no forced close or restart deadline.

Managed Codex daemon threads are eligible for this service cycle. Codex in tmux, outside sessions, unmapped sessions and paused conversations are excluded. The policy rows currently sit in the Claude tab of the map even for a project's eligible Codex thread. A stale snapshot or unknown context window cannot trigger it.

The `context-guard` compatibility hook does nothing; reinstalling it does not enable automatic restart. Use the panel policy, the current tools and the supported installer wiring.

## Messages and continuation

A fresh prepared restart uses, in order, readiness intent if supplied or the effective **Message after a restart**; with no message it waits. **Session messages…** can override the session's opening and restart messages; empty fields inherit the project, then contour. These messages follow its name, repository and account across reopening. Clean restart explicitly sends none.

When asked to restart itself, Claude's `session_restart` normally starts fresh with the restart message. `continue` is only for an explicit request to keep the conversation and requires the agent's own next-step intent. Codex's tool always makes a fresh thread. Active background work holds a self-restart unless the person explicitly authorizes ending it.

**session_ready is an acknowledgment, not a restart tool.** The agent calls it only after the panel asks it to prepare. Asking an agent to restart itself without such a cycle uses `session_restart` instead.

A fresh restart retains the opener relation and transfers opened children. The old transcript remains available in the archive; external tools and processes do not become part of the saved context. [Tasks and handoffs](Tasks-and-handoffs) explain what must be saved outside that context.
