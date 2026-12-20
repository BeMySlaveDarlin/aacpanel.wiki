# Tasks and handoffs

Open **Tasks** from the contour heading in **Sessions**. Tasks are scoped to a mapped project; their numbers are meaningful within that project, so read the title and project with the number.

## Find work and inspect its history

| Section | Contents |
|---|---|
| **In work** | Open tasks with recent activity or a live session holding them. |
| **No task**, when present | Work linked to an external issue without a matching registry task. |
| **Quiet** | Other open tasks, grouped by project. |
| **Deferred** | Deferred work, grouped by project. |
| **Closed** | Done and cancelled tasks, with periods, months and **Report**. |

Search matches titles, numbers, projects, actors, tags and external references. Open a card to read its description, blockers, authors, events and related handoffs. **Report** shows events over the selected period; **Summarize** builds a stand-up summary with per-item voiced marks and selectable agent/model/effort (spending account usage).

## Ask the agent to keep tasks and a handoff

For a project written by the panel, the session receives:

- `task_list` and `task_show` to find and read work. `next=true` selects open tasks whose blockers are finished.
- `task_create` and `task_update` to record work, priority, blockers, notes and status.
- `handoff_write` to save completed work, what remains and the next step, with task references.
- `handoff_read` to read the latest or a named saved state at the next start.

For example: “Read the current handoff, take the next unblocked task, and save a handoff before stopping.” A handoff saves project context; it does not itself close or restart the session. [Wrap up](Session-lifecycle) can ask an agent to do the saving.

## File writer or panel writer

A project has one active writer. File-backed task registries can be imported for the board while their existing file workflow remains the writer. Panel-written tasks and handoffs live in Postgres, with event history. The panel's task tools are exposed **only for a project whose writer is panel**.

### Switch a project's writer

This is an administrator CLI operation, not a board button or an agent decision. First back up the project's file registry and the panel database. Use the project's numeric map id, not its task number. With the local listener enabled, this read-only command lists project ids and paths on the host:

```bash
curl --fail --silent http://127.0.0.1:8777/api/profiles | python3 -c '
import json, sys
for contour in json.load(sys.stdin)["profiles"]:
    for group in contour["groups"]:
        for project in group["projects"]:
            print(project["id"], contour["name"], project["name"], project["path"])
'
```

Then switch the selected project:

```bash
~/bin/aacpanel-exec task switch -project <project-id>
```

The service imports the available file registry and changes the writer after validation. Read its response; do not keep editing both stores. Reopen the session or reconnect its panel tools so it discovers the project-scoped tool list. External CLI adapters for file-backed task registries, when present, should guard panel-written projects and pass file-written ones to their own tool.

A missing task tool does not mean every project must be migrated. Check the writer and [tool connection](Agent-tools-and-hooks#check-the-connection). Preserve the database once it is the sole copy; [Data and backups](Data-and-backups) lists the other required data.
