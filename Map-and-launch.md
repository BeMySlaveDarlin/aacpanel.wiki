# Map and launch

The map tells the panel where to open sessions and which account and settings to use. Open **Settings → Profiles** on the phone, or **Projects** in the desktop Sessions section. A project's launch screen also links to its settings.

| Level | Meaning |
|---|---|
| **Contour** | A group of projects and agent accounts (`layout=1` supports multiple accounts per agent in working contours; see [Accounts and contours](Accounts-and-contours)). |
| **Group** | A shelf of projects in a contour with its own inheritance layer between contour and project. |
| **Project** | Working directory, session name, launch overrides and repository base branch. |

## Add a project and open it

1. Choose a contour for an account already configured on the host. Add a group if needed.
2. Add the project directory, or choose a directory found on disk. Project roots restrict where directories can be created; a path or symlink outside them is refused.
3. Give it a distinct session name. Names share the machine's namespace, even across contours; directory names used as defaults can collide.
4. Select **Agent**, set a first message if wanted, then inspect the **Claude**, **Codex** or **Gemini** tab.
5. Read the next-launch preview, save the draft, then use **New** in Sessions.

A contour's account paths come from the host configuration. Where a router chooses the account by directory, that routing must agree with the map. Adding a contour does not create or log in to an agent account.

## Inheritance and saving

Settings inherit across six layers: **`claude` → `panel` → `account` → `contour` → `group` → `project`**. Nearest explicit value wins; environment variables merge by key, and an extra-arguments list replaces the inherited list. An explicit empty first message cancels the inherited message.

Edits stay in a draft until **Save**. The preview reflects that draft, including invalid settings and the reason they cannot launch. At a desk, each settings page keeps its own draft; replacing an unsaved page asks first.

After saving, the panel offers supported changes to live sessions and lists what waits for their next start. Saving defaults alone does not change an existing session. Supported `codex*` and `agy*` settings (model, effort and permission mode) apply live on Codex daemon and Gemini ACP sessions; transport and launch-only flags wait for the next start or move.

## Launch parameters

| Parameter | Effect |
|---|---|
| **Agent** | What New starts: Claude Code, Codex or Gemini (`agy`). A running session keeps its agent. New can override this for one launch. |
| **First message** | Sent after starting, including a resumed conversation where the launch uses it. |
| **Revive after reboot** | Resume root sessions after host reboot without sending a message; paused sessions keep their pause. |
| **Revive at once** | Off by default. Lets root sessions of this place resume immediately after reboot instead of waiting for `AACP_REVIVE_DELAY` (default `10m`); children still wait. |
| **Questions to parent / Wait for parent** | Route a child's questions and overdue claims to its opener first; permissions and requests still go to the person. |
| **Claim due** | Default deadline for incoming claims with no deadline supplied by the sender; unset means no deadline or reminders. |
| **Quick phrases** | Up to 5 composer phrases (≤200 chars each) inherited from group, contour or panel defaults. |
| **Panel tools** | MCP tools for this session; taken at next start or a move. On by default. |

**Session life (common)**

| Parameter | Effect |
|---|---|
| **Context cap** | 50–95% of the model window, 80% by default; live policy. |
| **Auto restart** | Off by default; panel asks the session to save and starts fresh near the cap. Eligible: Claude (stream/tmux), Codex (daemon) and Gemini (ACP). |
| **Message after a restart** | Opening message for the fresh restart; none by default. |

Context restart is a panel policy, not a Claude command-line flag or a Stop guard. If the control is disabled with a retired-hook reason despite current wiring, see [Troubleshooting](Troubleshooting#sessions-and-controls). See [Session lifecycle](Session-lifecycle#automatic-context-restart). Codex in tmux, Gemini in tmux and outside sessions are excluded.

**Claude tab**

| Parameter | Effect / when a live session takes it |
|---|---|
| **Where it lives** | **In panel** (Stream) or **In terminal** (tmux); moving resumes the conversation. |
| **Model / Effort** | Pick from supported values; can change live. |
| **Permissions** | **Plan**, **Ask**, **Accept edits** or **Auto**; Stream can change live, tmux takes the map's change at next start. |
| **Remote Control** | Claude's bridge to the Claude app and claude.ai; can change live where the account supports it (not on token-authenticated accounts). |
| **Environment / Extra arguments** | Taken at next start or move. Account-routing variables and flags already owned by the panel are refused. |

**Codex tab**

| Parameter | Effect |
|---|---|
| **Where it lives** | **In panel** (daemon) or **In terminal** (tmux); daemon by default. |
| **Model / Effort** | From the home's daemon catalogue; live on daemon threads. |
| **Permissions** | Unified scale: **Plan**, **Ask**, **Accept edits** or **Auto**; live on daemon threads. Off-scale values are held with a warning; `approvalPolicy: untrusted` is never sent to `thread/start`. |

Unset Codex values come from that home's `config.toml`. See [Codex sessions](Codex-sessions).

**Gemini tab**

| Parameter | Effect |
|---|---|
| **Where it lives** | **In panel** (ACP) or **In terminal** (tmux). |
| **Model / Effort** | Live on ACP sessions. |
| **Permissions** | Unified scale: **Plan**, **Ask**, **Accept edits** or **Auto**; live on ACP sessions. |
| **Remote Control** | Launch-time `--remote-control` flag for tmux sessions (`agyRemoteControl`). Not exposed on ACP. |

See [Gemini sessions](Gemini-sessions).

## Contour rules

Each contour can keep standing rules delivered at the start of new Claude Code, Codex and Gemini sessions:

- Up to **50** rules per contour.
- Up to **500** runes per rule.
- Up to **8000** active runes combined across the contour.

Edit them in the contour's settings page, or let a session inspect and update them with the `contour_rules` MCP tool. Changes are recorded in the map journal.

## Move, tidy or remove

Reorder groups and projects to arrange the list. Found directories can be assigned to a shelf or hidden from the findings. A contour can promote repeated project settings to defaults or remove redundant project copies.

Moving a project to another contour can move its Claude history, memory and conversation files. It requires no live session of that project, no unsaved draft and no conflicting destination files; router configuration must already route its directory to the new account. Codex threads stay in their original account.

Removing a map entry leaves the directory and live sessions in place. The **map journal** records edits separately from host actions; a removed project can be restored with **Undo**. Removing a group requires moving its projects first. See [Usage and journals](Usage-and-journals#journals).
