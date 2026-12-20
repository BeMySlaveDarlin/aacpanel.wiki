# Gemini sessions

The panel runs Gemini (`agy`) beside Claude Code and Codex. A session runs either under a per-session ACP holder (`aacpanel-exec -hold-agy`) or in tmux, and answers from the same conversation feed.

## Make Gemini available

Choose `agy` during install or rerun the installer with `--agents` including `agy`. If `agy` is missing, the installer offers Google's install script. It configures the panel's MCP server in `config/mcp_config.json`, allow rules `mcp(aacpanel/<tool>)` in `antigravity-cli/settings.json`, and five hooks in `config/hooks.json` (`task-context`, `prompt-stamp`, `checklist-reminder`, `background-reminder` and `heavy-gate`).

Gemini sign-in is shared on the host through Secret Service rather than stored per account directory. Each account home under `~/.aacpanel/contours/<contour>/agy/accounts/<name>` keeps its own state without shared symlinks. See [Accounts and contours](Accounts-and-contours).

Verify wiring in `agy` with `/mcp`, `/permissions` and `/hooks`, or run `./install.sh check`.

## Transports

Set **Agent → Gemini** and the **Gemini** tab in [Map and launch](Map-and-launch), or pick Gemini for one launch in **New**.

| Where it lives | Behaviour |
|---|---|
| **In panel (ACP)** | Runs under `aacpanel-exec -hold-agy` using ACP protocol. Supports live model/effort/permission mode changes, `session.freeze` / `session.thaw`, `session.reset`, `session.move` (`session/fork`), and automatic context restart. |
| **In terminal (tmux)** | Runs `agy` in tmux with bidirectional switching between ACP and tmux, host desktop windows, and launch-time `agyRemoteControl` (`--remote-control`). Refuses `session.reset` and automatic context restart until moved to ACP or restarted. |
| **outside** | Read-only process started outside the panel; closing sends `SIGTERM` only. |

Managed ACP and tmux sessions both support `session.kill` (`SIGKILL`).

## Controls, questions and permissions

- **Model, effort and permissions:** `agyModel`, `agyEffort` and `agyPermissionMode` (`Plan`, `Ask`, `Accept edits`, `Auto`) apply live on ACP.
- **Questions:** ACP uses `ask_question`; tmux relays the terminal's question dialog.
- **Permissions:** ACP answers each permission call per request (`allow_once` or `reject_once`); there is no **Allow always** button in the ACP dock. Broader autonomy uses the session's permission mode (`Accept edits` or `Auto`).
- **Slash commands:** `/compact` and ACP-advertised commands are offered in the picker.
- **Missing extras:** `!shell` bar, `/btw` side chat and an `agy.update` action on **Machine** are absent. Updating the `agy` binary stays outside the panel.

## Lifecycle and moving directories

- **Reset context (`session.reset`):** on ACP, opens a fresh ACP session inside the same holder process without restarting it.
- **Move directory (`session.move` / `session_move`):** relocates a live ACP session to another directory or worktree of the same mapped project using ACP `session/fork`, preserving name, parent, opener, role, checklist and children before closing the old holder.
- **Convert (`session.convert` / `session_convert`):** switches a live session between Claude Code, Codex and Gemini while transferring role, checklist, parent/children and open claims.
- **Archive and Resume:** the archive keeps root Gemini sessions; resuming brings a root conversation back with `agent: agy`.

## Helpers, tools and quotas

Gemini receives the same 25 core panel MCP tools (plus the 6 task-registry tools on panel-written projects and approved plugin tools) as Claude Code and Codex. Turn reports from Gemini ACP helpers spool through `agy-reports/` and route back to supported stream, daemon or ACP parents.

Quota windows (`gemini-5h` and `gemini-weekly`) appear in **Sessions** and the desktop status bar. Token totals on **Usage** cover Claude and Codex transcripts, not Gemini. When `agy` updates past the release its protocol contract was checked against, the panel sends a notification of kind `agy`.

See [Troubleshooting](Troubleshooting#gemini) for contract checks (`make agy-contract`) and diagnostics.
