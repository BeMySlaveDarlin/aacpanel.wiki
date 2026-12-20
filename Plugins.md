# Plugins

Plugins add contour-scoped integrations built from a manifest (`aacpanel-plugin.json`), JSON Schemas and an MCP-style stdio server. A plugin supplies status chips in **Sessions**, view screens inside the panel, gated actions with confirmation, event notifications and `<instance>__<tool>` tools for all three agents.

## Built-in plugins

| Plugin | Version | Chip | Views & pages | Actions | Events |
|---|---|---|---|---|---|
| **GitHub** (`github`) | `0.3.2` | `pr`, `ci` | `prs` list, `runs` list, `pr` card, `run` pipeline, sandboxed `ui://github/insights` page | `review_pr`, `comment_pr`, `reply_thread`, `rerun_ci`, plus danger actions `merge_pr`, `close_pr` | `ci_failed`, `review_requested`, `pr_merged` |
| **GitLab** (`gitlab`) | `0.1.1` | `mr`, `ci` | `mrs` list, `pipelines` list, `mr` card, `pipeline` pipeline | `approve_mr`, `unapprove_mr`, `comment_mr`, `reply_thread`, `retry_pipeline`, plus danger actions `merge_mr`, `close_mr` | `pipeline_failed`, `review_requested`, `mr_merged` |
| **YouGile** (`yougile`) | `0.2.0` | `task` | `board` view with saved filters (up to 20), `task` card with chat comments | `move_task`, `complete_task`, `comment_task`, `save_filter`, plus danger action `delete_filter` | `task_assigned`, `task_moved` |

Self-hosted GitLab configures `baseUrl` with `x-network: true` and discovers hosts with `list_hosts` (`secrets: false`) and projects with `list_projects`. GitHub discovers repositories with `list_repos`. YouGile's API enforces a shared limit of 50 requests per minute per company; the plugin caches responses to stay within that budget, honors `429 Retry-After` cooldowns and returns the previous snapshot marked stale when available, and discovers boards/columns with `list_boards` and `list_columns`.

The repository also ships `plugins/sdk`, a standard-library-only Go SDK for writing plugin servers.

## Add, configure and approve

Open **Plugins** (right rail at a desk, or from the contour header in **Sessions** on the phone; installed plugins also appear as chips above the bottom navigation) and pick a contour. Each installed instance holds its own settings, secrets and enabled state.

- **Approval by content hash:** before a plugin runs, the panel verifies its SHA-256 hash and copies the approved package read-only into `<root>/plugins/<id>/<hash>` (with `~/.aacpanel` as the default root). Changing a plugin's files requires approving the new hash.
- **Secrets:** credentials live only on the host in mode `0600` files. They are never sent to the browser or stored in Postgres.
- **Notifications:** each plugin event has its own toggle in the plugin's settings, gated overall by the **Plugin events** switch in [Notifications](Notifications).

## Isolation and runtime

The executor launches each approved plugin server on demand as a transient systemd unit (`aacp-plugin-*`):

- `MemoryMax=256M`, `TasksMax=64`, `CPUQuota=50%`
- `ProtectSystem=strict`, `ProtectHome=tmpfs`, empty environment via `/usr/bin/env -i`
- Stops automatically after 5 minutes idle

Custom plugin pages served over `ui://` render inside a sandboxed iframe with `CSP: sandbox allow-scripts allow-forms` (without `allow-same-origin`).

## Board and chips

On the phone, contour plugin chips appear in a strip above the bottom navigation; tapping a chip opens the plugin's view. In **YouGile**'s `board` view, phones use stories with a snap pager between columns, while desks show full-height columns with wheel/drag scrolling and saved filter pills.

## Agent tools and policy

Enabled plugin instances expose their tools to Claude Code, Codex and Gemini sessions over `aacpanel-exec -mcp` using the name `<instance>__<tool>`.

Each plugin instance sets a per-tool agent policy:

| Policy | Behaviour | Default |
|---|---|---|
| **allow** | Tool runs without asking. | Views, chip, poll and other non-mutating tools. |
| **ask** | Agent asks the person before running. | Mutating actions (`changes`, without `danger`). |
| **off** | Tool is hidden from sessions. | Danger actions (`danger`, such as `merge_pr`, `close_pr`, `merge_mr`, `close_mr` and `delete_filter`). |

You can override any tool's agent policy in the instance settings. In the panel UI itself, danger actions require explicit confirmation on the page before running.

## Developer CLI

From the host, `aacpanel-exec plugin` provides local scaffolding and verification:

```bash
aacpanel-exec plugin new <name>                           # scaffold a plugin manifest and Go server
aacpanel-exec plugin check [-timeout 15s] <path>          # validate manifest and Draft 2020-12 JSON Schemas
aacpanel-exec plugin dev <path> --contour <contour>       # run a plugin locally during development
```

See [Troubleshooting](Troubleshooting#plugins) when a chip stays empty, an action fails or a plugin refuses to start.
