# Conversation

Open a session card to read its messages, reasoning, tool calls and results, letters, work and attachments. Tap a tool call to read its input and output. A live session the panel controls has a composer; archived and **outside** conversations are read-only.

At a desk, conversation tools share the row with the model **inside the composer frame**. On the phone they use the compact conversation controls. The header shows the project branch or worktree; the composer supports `@` / `#` autocomplete, Mermaid diagrams render lazily inside the feed, reasoning and plans fold by section, `file://` references render as chips, attachments open in a gallery view, and a control jumps to the previous human message. [Phone and desktop](Phone-and-desktop) maps the navigation.

## Write, queue and refer to something

Send text from the composer or attach a file. A busy session may receive it during work or leave it in a queue, depending on the agent and transport. A queued message can be taken back or returned to the composer to edit where supported. Editing a previous message puts its text in the composer; it does not rewrite the transcript already sent.

Select text to quote it. **Ask about this** on a call or file attaches its address to the next message so the agent knows which result or path you mean. Picking another replaces the reference. Files sent in either direction are covered in [Files and pages](Files-and-pages).

The model and effort controls use what the session supports. Its role says which part of the project belongs to this session; set it with **Role…**. **Session messages…** sets its own opening and restart messages. See [Session lifecycle](Session-lifecycle#messages-and-continuation).

## Find something earlier

Use **Find in the conversation** from the conversation menu, or **Ctrl+F / Cmd+F** at a desk. Search runs through the whole transcript on the host, including messages and letter text, rather than just the loaded feed. It does not search reasoning or tool output.

The newest match appears first. Enter goes to an older match; Shift+Enter goes back. **Back to the end** returns to the live tail. Escape or the close control leaves search.

## Running a code block

Supported blocks in a writable conversation have a play button labeled **Run in the session**. It is available for shell languages, Python and blocks without a language when the session supports shell execution, including managed Codex threads.

1. Press **Run** on the block.
2. Read the confirmation: it shows the actual command and the session it will run in. Python blocks are wrapped for `python3`.
3. Confirm **Run**. The command runs on the **host, in the session's directory**, and its output is kept in the conversation. Open its output card to read more.

For Codex, the confirmation explicitly says **full host access**: this command is not confined by the agent's sandbox. Review the command before confirming.

Claude also supports typing a shell command after `!` where its composer offers that mode. Sending typed `!` runs it immediately, without the extra code-block confirmation. Do not assume this typed shortcut exists for Codex. A code-block Run is separate from [Run in a request chain](Requests-and-chains).

## Commands and work

Use the command picker for supported slash commands. Claude's `/btw` is a question aside: it does not become part of the conversation. Codex has its own thread controls for Compact, Review and Goal; see [Codex sessions](Codex-sessions). Gemini offers `/compact` and ACP-advertised commands; see [Gemini sessions](Gemini-sessions).

The work area lists the checklist, background commands, subagents, workflows, observers and alarms. Open an entry for detail; use its Stop or Cancel only when offered. An observer watches a host command; an alarm schedules a return to work. Stopping an observer removes its log, so read needed output first.

## When your move is needed

The control beside the composer counts pending moves and opens the relevant form or card. It includes native questions and permissions as well as requests, briefs and secrets. Chains currently on an agent step are marked as the agent's move.

- Answer a [question or permission](Questions-and-permissions) when work is blocked on your decision.
- Complete a [request chain](Requests-and-chains) when the next action is yours.
- Read and send a [brief](Briefs) when decisions can wait.
- Fill a [secret](Secrets) when a credential is needed.

For Stop, Pause, Wrap up, Close and Restart, use [Session lifecycle](Session-lifecycle).
