# Usage and journals

Usage explains what Claude and Codex conversations spent. Journals explain changes to the host or map. Neither is a substitute for reading a session's result.

## Collect usage

Open **Usage** from the phone's Settings menu or the conversation's token controls. At a desk, Home has Today and period tiles with deeper breakdowns.

Token totals come from **Claude and Codex transcripts on the host**, including subagents. **Gemini (`agy`) tokens are not included.** Gemini quotas (`gemini-5h` / `gemini-weekly`) appear in **Sessions** and the desktop status bar. The **Accounts** screen also includes a **Who ate it** breakdown for the current Claude and Codex limit windows.

Collection is on demand, one round at a time. The page says when it last ran; ask for another round when totals are old. The estimate and collection view show work remaining, progress, skipped files and errors. Closing the progress view does not cancel collection.

Filter by contour, period and project, then inspect input/output, cache use, conversations, models and tools. At a desk, click an hour or day to pin the breakdown to that window, then drill from projects to conversations. Models separates main conversations and subagents; Tools counts calls and errors.

Directories outside the map remain in **outside the map**. Attribution uses project paths, including known Git worktrees, rather than just the account's name. Changing a contour's display name does not move all its history to another account.

A displayed total is only as current and complete as its last successful collection. Inspect collection errors and age before comparing it with a subscription window.

## Journals

| Journal | Look here for |
|---|---|
| **Journal** under Host / desktop side panel | Host actions: device or caller, target, requested action, elapsed time and outcome. |
| **Map journal** in Profiles / Projects | Changes to contours, groups, projects, accounts, bindings and contour rules, with changed fields and author; **Undo** for a removed project. |

A host-action row distinguishes success, failure, timeout and rejection. **Rejected / unknown action** often means the executor lacks the capability the screen requested; [update all parts](Updating-and-removing), then inspect the current reason rather than retrying blindly.

Actions are recorded before execution, then completed with their outcome. A request with no completed outcome can show an interrupted or unreturned operation. Local-listener actions identify the caller as **this machine** rather than an enrolled device.

The panel records a terminal connection but **not its keystrokes**. Secret writes record receipt metadata, not values. A map edit is data, so it belongs to the map journal rather than the host journal. [Tasks](Tasks-and-handoffs) have their own author and event history.
