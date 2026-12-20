# Codex sessions

The panel can run Codex beside Claude Code. A conversation is a **thread** in the app-server daemon of its Codex home. The panel and Codex's own terminal can use that same thread.

## Make Codex available

Install Codex and sign in on the host. Rerun the installer if Codex was added after the panel. Its **Codex** questions select the executable and homes, then wire each existing home with the panel's server, supported hooks and hook trust.

`AACP_CODEX_HOMES` lists the directories used as `CODEX_HOME`, separated by `:`; unset watches `~/.codex`. A home pairs with the Claude account of its name, otherwise the contour name assigned during installation. The account-name match wins. A missing or unpaired home means New cannot offer Codex for that contour.

`AACP_CODEX` must name the real executable when a wrapper would override `CODEX_HOME`. The panel chooses the home itself. Use the installer for changes; both collector and executor read host configuration at startup.

## New and Resume

Set **Agent → Codex** and the **Codex** tab in [Map and launch](Map-and-launch), or pick Codex for one launch in **New**. A disabled choice states why it cannot open. The panel starts the home's daemon when needed for New.

| Where it lives | Behaviour |
|---|---|
| **Daemon** | The panel holds the thread, sends its first message and controls it through the daemon. |
| **tmux** | Codex's terminal resumes the thread in tmux under the project's session name. Restart is done from that terminal. |

The archive contains supported Codex conversations beside Claude's. **Resume** rejoins a thread in its contour's daemon; it does not start a missing daemon for that archive operation. A person resuming from the archive brings it back without a parent.

## Work in the conversation

Messages, reasoning summaries, tool results, changes, questions and files appear in the shared feed. A message sent during an ordinary turn reaches Codex at its next step; turns that cannot accept input leave it in the panel's persistent queue. Take queued messages back where offered.

At a desk the controls share the model row inside the composer frame. **How codex thinks** selects model and effort. **What codex may do** uses the unified four-stop scale: **Plan**, **Ask**, **Accept edits** and **Auto**. Off-scale host values are held with a warning to return to the scale; `approvalPolicy: untrusted` is not sent to `thread/start`.

**Thread** includes **Compact**, **Review**, **Rename** and **Goal**. Review can target uncommitted changes, a branch, a commit or your instructions; it needs a free turn. MCP servers and Skills reflect Codex configuration. The panel server's reconnect reloads MCP tools and is refused while a turn, process, agent or goal is active.

Questions use the client's question mechanism. Blocking questions wait; nonblocking questions remain answerable while the turn goes on. Approvals may cover commands, edits, extra sandbox access or an MCP request. The first answer from any client wins.

## What differs from Claude

| Feature | Codex |
|---|---|
| **Role…**, checklist, briefs, files, secrets, observers and alarms | Supported through the panel's tools. |
| **Restart** | Managed daemon thread: supports **fresh thread**, **prepared** and **resume** (reloading the same thread) in the same tree position, with children transferred. Also supports **Reset context** (`session.reset`) and **Convert agent** (`session.convert`). tmux and outside sessions are excluded. |
| Context restart | Managed daemon threads can use the project's Auto restart and Context cap policy. See [Session lifecycle](Session-lifecycle#automatic-context-restart). |
| **Run** on a code block | Supported when the thread can run shell commands. Confirmation shows the command and **full host access**, outside the agent sandbox. |
| Typed `!`, Claude slash commands and `/btw` | Do not use Claude's shortcuts as Codex controls. Use Thread controls or code-block Run. |
| Move between Claude stream and tmux, Remote Control, host session window | Not offered for a managed Codex daemon thread. |
| Background processes / internal agents | Listed under the composer; stop a supported process or agent there. An internal agent is not a separately opened panel session. |

A closed thread can be resumed later; closing unloads it once no client holds it. Closing a Codex tmux session also closes its tmux terminal. An **outside** Codex process without a daemon the panel uses is read-only.

## Helpers and letters

A helper opened with `session_open` starts in the daemon with no first message. Its task goes in a separate letter. Its last message after each turn is returned to its opener; it stays available for follow-ups until closed.

The helper uses **on-request approvals with auto_review**, and **workspace-write with network** unless opened read-only. Explicit writable roots, Git metadata and existing Go caches can also be writable. This is not an approvals-never sandbox. [Agent tools and hooks](Agent-tools-and-hooks#helpers-and-letters) explains ownership and reports.

## Limits and updates

The card's context fill comes from Codex. Subscription limits come from the daemon. [Usage](Usage-and-journals) token totals cover both **Claude and Codex** transcripts (not Gemini).

**Machine → Agents → Update now** and the installer's `aacpanel-codex-update.timer` update the supported standalone Codex installation. A protocol check runs before daemons change; a rejected release leaves them on the previous version. A daemon waits for its active turns to end before restarting. The Machine page names waiting homes and check results.

A daemon running a release different from the checked protocol reference raises a notification. [Troubleshooting](Troubleshooting#codex) covers protocol and hook trust checks and terminal access when the panel is unavailable.
