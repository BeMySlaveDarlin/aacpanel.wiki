# Requests and chains

A request is a card of work the agent needs **you to do**, sometimes alternating with steps for the agent. It is published through `request`, appears in the conversation's pending moves, and sends a push. You do not need to copy a final paragraph into a terminal to find the task.

## Complete the current step

Read the whole chain, especially the active step and its command. Later steps are visible but cannot be run out of order. A chain card also renders inline inside the feed, and you can press **Cancel** to stop waiting on it.

Human command steps can define optional RFC 3339 **`from`** and **`until`** windows: the step becomes runnable inside that window, sends a reminder push five minutes before opening and when it opens, and reports expiry if missed.

| Current step | Your action |
|---|---|
| **you**, with a command | Press **Run**. It runs on the panel's host in the session's directory, not on your phone or computer. Output, duration and exit status stay on the card. |
| **you**, manual work | Do the described action, optionally add a note, then press **Done**. |
| You cannot do it | Press **Can't**, add a reason if useful, and submit it. |
| A command is running | Follow its output; **Stop** stops it and returns that step to you without waking the agent. |
| **agent** | The session performs its checks and reports the step. No button of yours advances it. |

The command is already shown on the step; **Run starts it directly**. It does not open the code-block Run confirmation. Read it before pressing. The command runs with the executor user's host rights; an agent's sandbox does not constrain your action here.

For example: you run a diagnostic command → the agent checks its output → you reconnect a device and press Done. The panel wakes the agent for its step, a failed human step and chain completion, with a summary of the results.

## Failure and retry

A failed human command pauses the chain for the agent to review. It can reopen the failed step or withdraw the chain. Do not repeat the command elsewhere just to make the card look done: let the next active step describe the retry.

Completed steps retain their output and notes. **Can't** records that the work cannot proceed as requested. A chain waiting on an agent step is shown as the agent's move rather than a pending action for you.

A decision that blocks current work belongs in [Questions and permissions](Questions-and-permissions). A token belongs in [Secrets](Secrets). A command from an ordinary conversation block uses [Run in the session](Conversation#running-a-code-block).
