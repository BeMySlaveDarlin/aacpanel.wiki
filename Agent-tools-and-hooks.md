# Agent tools and hooks

The installer connects a panel MCP server and selected hooks to the agent accounts. Tools let an agent put work, files and decisions on your screen. Hooks relay events and provide context. Their availability depends on the account, kit and project writer.

## What to ask the agent

| Ask for | Tool / guide |
|---|---|
| “Keep the steps visible while you work.” | **checklist**: the panel's progress list, updated as a whole. |
| “Your responsibility here is the installer.” | **role**: the session's lasting responsibility. |
| “Call me when you need my hands.” | **notify**: push opening this conversation. |
| “Send me the report file.” | **file_send**: card opening files by their retained paths; [Files and pages](Files-and-pages). |
| “Send choices I can answer tonight.” | **brief_publish**: task and decisions for later; **brief_delete** removes one when requested. [Briefs](Briefs). |
| “I'll give you the token.” | **secret_ask**: credential form and owner-only file; [Secrets](Secrets). |
| “Give me the commands I must run, then check the result.” | **request**: a chain of human and agent steps; [Requests and chains](Requests-and-chains). |
| “Watch this command and return on failure.” | **observer_start**, **observer_list**, **observer_tail**, **observer_stop**. |
| “Return to this in ten minutes.” | **alarm_set**, **alarm_list**, **alarm_cancel**. An alarm wakes the session, not the phone. |
| “Restart this conversation.” | **session_restart**; save first, choose history deliberately. [Session lifecycle](Session-lifecycle). |
| Panel asks the agent to save for restart / close / Wrap up | **session_ready**, then end the turn; it does not restart anything by itself. |
| “Close this session / the helper you opened.” | **session_close**: caller or its own opened child, after reporting and saving. |
| “Read the next unblocked task and save the next step.” | **task_list**, **task_show**, **task_create**, **task_update**, **handoff_read**, **handoff_write**, only for panel-written projects. [Tasks and handoffs](Tasks-and-handoffs). |

A question to the person uses **AskUserQuestion** in Claude, or Codex's client question tool. There is no panel **ask** tool. A tool call that asks for an answer differs from a notification or a file card.

Claude checklists belong to the account, repository and session name, so neighbouring sessions in the same project keep separate lists; Codex checklists are keyed by thread. Role is also supported in Codex. A restart is not a reason to claim saved notes were a model's personal memory.

## Helpers and letters

**session_open** opens another mapped session when requested; it spends its account's usage. It can also resume a supported closed conversation. It does not send the task: the opener then uses **send_to_session**. A child can work in another mapped project and still stand under its opener with its own project mark.

A Codex helper starts as a daemon thread with on-request approvals, auto_review, workspace-write and network unless read-only. Additional explicit roots, Git metadata and existing Go caches can be writable. See [Codex sessions](Codex-sessions#helpers-and-letters).

**crew_status** reads only this conversation's opened descendants and their current work/waits. It is a snapshot, not a poll or a wait for all sessions. **session_answer** answers a supported question of a child this conversation opened; it cannot approve a permission or answer an unrelated session. Display grouping with **Stand under…** does not grant that ownership.

**send_to_session** lists or writes to live and sleeping sessions on this host, across accounts:

| Letter kind | Completion |
|---|---|
| Plain message | Delivery only; no tracked result expected. |
| **expects: reply** | Recipient replies to the claim. |
| **expects: done** | A progress reply leaves the claim open; done or cant settles it. |

A claim carries its reply id, optional due time and subject. There is no deadline unless the sender supplies one or the recipient's project supplies a default. **waits for / owes** on the session cards shows the relationship. Only the recipient answers; the sender can withdraw. Delivery does not mean the job finished.

A letter wakes a sleeping session and lifts its pause. Busy Claude receives it after its turn; busy Codex at a step boundary. Claude can need permission for cross-session input. Internal agents created inside a turn use the client's agent tools, not `session_open` or letters to unrelated panel sessions.

Codex helpers return their last message to their opener after each turn and stay open for follow-ups until asked to close. Reports reach supported Stream/daemon parents; a live tmux parent does not get that automatic report. The opener checks its own crew before reporting or closing children.

## Hooks installed by the kit

| Integration | Event / purpose | Codex |
|---|---|---|
| **ask-hook**, Question relay | PreToolUse on the client's question: relay to the panel. | Yes. |
| **turn**, Question relay | Claude Stop: eligible final questions must use AskUserQuestion; manual work uses request. Controlled in Notifications. | No. |
| Limits snapshot | Status line, preserving the user's existing status line; supplies Claude account limits. | Daemon supplies Codex limits separately. |
| **artifact-copy**, Page copies | PostToolUse for Artifact: retain the published page's HTML. | No. |
| **checklist-reminder**, Checklist nudge | Stop: remind about an unfinished checklist. | Yes. |
| **prompt-stamp**, Prompt stamp | UserPromptSubmit: current context, time, limits, load and role. | Yes. |
| **background-reminder**, Background work | Stop: remind about long-running work. | Yes, optional. |
| **heavy-gate**, Heavy-run queue | PreToolUse: direct supported heavy commands through the host queue. | Yes, optional. |
| **task-context**, Panel tools | SessionStart: supply project registry, handoff and tool guidance. | Yes. |

Only selected kit parts are installed. Context restart belongs to the **service**; `context-guard` is a no-op compatibility entry, and the installer removes its Stop wiring. Prompt stamp is wired to UserPromptSubmit, not PostToolBatch.

## Check the connection

Run `./install.sh check` from the permanent clone. It checks selected account wiring and Codex hook trust as well as the service, database, collector and executor links. Repair wiring through the installer instead of replacing an account's whole settings file.

A session needs a fresh process or supported MCP reconnect to take updated tools. Task tools additionally require a panel-written project. Disabling the local listener removes tools and hooks that need the service; read [Access](Access#terminal-access).

The installer and launcher apply the current tool-description limit and permissions. By default, tools for the caller's own state and existing work are allowed; opening a session, writing to another session and starting an observer retain the agent's permission gate. Local policy can add stricter rules. Do not copy a fixed count of allow entries from an article.

Canonical references: [toolset](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/internal/toolset/toolset.go), [installer wiring](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/internal/install/settings.go), [architecture](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/ARCHITECTURE.md), [contributing](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/CONTRIBUTING.md).
