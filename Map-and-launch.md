# Map and launch

The map tells the panel where to open sessions and which account and settings to use. Open **Settings → Profiles** on the phone, or **Projects** in the desktop Sessions section. A project's launch screen also links to its settings.

| Level | Meaning |
|---|---|
| **Contour** | An account configuration directory and defaults for its projects. A paired Codex home adds Codex to that contour. |
| **Group** | A shelf of projects in a contour. It adds no inheritance layer. Settings applied to a group are written to its projects. |
| **Project** | Working directory, session name, launch overrides and repository base branch. |

## Add a project and open it

1. Choose a contour for an account already configured on the host. Add a group if needed.
2. Add the project directory, or choose a directory found on disk. Project roots restrict where directories can be created; a path or symlink outside them is refused.
3. Give it a distinct session name. Names share the machine's namespace, even across contours; directory names used as defaults can collide.
4. Select **Agent**, set a first message if wanted, then inspect the **Claude** or **Codex** tab.
5. Read the next-launch preview, save the draft, then use **New** in Sessions.

A contour's account paths come from the host configuration. Where a router chooses the account by directory, that routing must agree with the map. Adding a contour does not create or log in to an agent account.

## Inheritance and saving

A project's value overrides its contour **field by field**. The rows show where the effective value came from: project, contour, account, panel default or the agent itself. Environment variables merge by key; an extra-arguments list replaces the inherited list. An explicit empty first message cancels the contour's message.

Edits stay in a draft until **Save**. The preview reflects that draft, including invalid settings and the reason they cannot launch. At a desk, each settings page keeps its own draft; replacing an unsaved page asks first.

After saving, the panel offers supported changes to live sessions and lists what waits for their next start. Saving defaults alone does not change an existing session. Codex launch settings take effect at the next start; change a running thread's supported settings from its conversation instead.

## Launch parameters

| Parameter | Effect |
|---|---|
| **Agent** | What New starts: Claude Code or Codex. A running session keeps its agent. New can override this for one launch. |
| **First message** | Sent after starting, including a resumed conversation where the launch uses it. |
| **Revive after reboot** | Resume root sessions after host reboot without sending a message; paused sessions keep their pause. |
| **Questions to parent / Wait for parent** | Route a child's questions and overdue claims to its opener first; permissions and requests still go to the person. |
| **Claim due** | Default deadline for incoming claims with no deadline supplied by the sender; unset means no deadline or reminders. |
| **Quick phrases** | Composer phrases inherited from contour or panel defaults. |

**Claude tab**

| Parameter | Effect / when a live session takes it |
|---|---|
| **Where it lives** | **tmux** or **Stream**; moving resumes the conversation. Unset uses tmux. |
| **Model / Effort** | Pick from supported values; can change live. |
| **Permissions** | Manual, Accept edits, Plan or Auto; Stream can change live, tmux takes the map's change at next start. |
| **Remote Control** | Claude's bridge to the Claude app and claude.ai; can change live where the account supports it. |
| **Panel tools** | MCP tools for this session; taken at next start or a move. On by default. |
| **Context cap** | 50–95% of the model window, 80% by default; live policy. |
| **Auto restart** | Off by default; panel asks the session to save and starts fresh near the cap. |
| **Message after a restart** | Opening message for the fresh restart; none by default. |
| **Environment / Extra arguments** | Taken at next start or move. Account-routing variables and flags already owned by the panel are refused. |

Context restart is a panel policy, not a Claude command-line flag or a Stop guard. If the control is disabled with a retired-hook reason despite current wiring, see [Troubleshooting](Troubleshooting#sessions-and-controls). See [Session lifecycle](Session-lifecycle#automatic-context-restart). Managed Codex daemon threads can also use the project's context policy; its rows are exposed in the Claude tab. Codex in tmux and outside sessions are excluded.

**Codex tab**

| Parameter | Effect |
|---|---|
| **Where it lives** | **Daemon** or **tmux**; Daemon by default. |
| **Model / Effort** | From the home's daemon catalogue; unavailable choices explain why. |
| **Approvals** | **Untrusted** or **On request**. |
| **Sandbox** | **Read only** or **Workspace**. |

Unset Codex values come from that home's `config.toml`. Never asking and full access can be preserved from host configuration but are not offered as casual picker choices. See [Codex sessions](Codex-sessions).

## Move, tidy or remove

Reorder groups and projects to arrange the list. Found directories can be assigned to a shelf or hidden from the findings. A contour can promote repeated project settings to defaults or remove redundant project copies.

Moving a project to another contour can move its Claude history, memory and conversation files. It requires no live session of that project, no unsaved draft and no conflicting destination files; router configuration must already route its directory to the new account. Codex threads stay in their original account.

Removing a map entry leaves the directory and live sessions in place. The **map journal** records edits separately from host actions; a removed project can be restored with **Undo**. Removing a group requires moving its projects first. See [Usage and journals](Usage-and-journals#journals).
