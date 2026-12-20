# Data and backups

The database is only one part of the installation. Preserve the configuration and host files needed to use it, especially before an update with migrations or before uninstalling.

## What to preserve

Use the paths chosen by your installer and any XDG overrides; the defaults below are a checklist, not a command to overwrite another machine's layout.

| Data | Location / reason |
|---|---|
| Panel database | Compose volume **aacpanel_aacpanel-db**: map, devices, action/map journals, alerts, metrics/usage, notification keys/subscriptions, answer drafts, requests, panel tasks and handoffs, peer contact windows and inboxes. |
| Panel configuration and secrets | Clone's **.env**, plus Compose overlays (including optional `deploy/voice.yml` and `deploy/peers.yml`). Keep database credentials and signing secret with the data they protect; notification keys are in the database. |
| Root layout (`layout=1`) | **`~/.aacpanel`** (`AACP_ROOT`): `config/host/host.env`, `config/tls/lan-tls.json`, `config/lego/`, multi-account `contours/<contour>/<agent>/{shared,accounts,detached}/`, and approved read-only `plugins/<id>/<hash>/`. |
| Host description / collector state | Selected state directory, default **/var/lib/aacpanel** (or `~/.aacpanel/config/host/host.env` on `layout=1`). Retained briefs and published-page copies are host files, not the whole document in Postgres. |
| Claude accounts | Every configured Claude home (or working-contour directory): login/configuration, transcripts, memories and project history, plus mode `0600` long-lived token files where used. |
| Codex accounts | Every configured **CODEX_HOME**: configuration, login and persistent threads/rollouts. |
| Gemini (`agy`) homes | Every configured `agy` account directory under `~/.aacpanel/contours/<contour>/agy/accounts/<name>` (sign-in itself lives in host Secret Service). |
| Executor state & plugin secrets | **~/.local/state/aacpanel** and **~/.local/state/aacpanel-stream**, moved by XDG settings: roles, checklists, secrets, plugin secrets (`0600`), session/opening metadata and persistent queues. |
| Uploaded and delivered files | Upload directory, default **~/.local/share/aacpanel-exec/files**, plus permanent paths used by **file_send**. File cards do not copy their targets. |
| Installer record | **~/.local/state/aacpanel-install**: manifest, journals and original-file backups. Needed for accurate removal/adoption history. |
| LAN TLS | Certificate/key, lego state and ACME account directory (`~/.aacpanel/config/tls/lan-tls.json` and `~/.aacpanel/config/lego/` on `layout=1`), plus separate DNS token/hook files if managed. |
| Tailscale state | Compose volume **aacpanel_aacpanel-ts-state**, when used. It contains that node's identity. |
| Projects | Their repositories, uncommitted files and any file-backed task registries. The panel database does not back up project code. |

The default Compose stack uses Postgres 18. Preserve its version with the backup: a live filesystem copy of its data volume is not an interchangeable SQL backup. Keep the exact panel release/configuration with it too; old application code cannot be assumed to read a database after newer migrations.

## Take a database export

Use your backup system's PostgreSQL-aware method. For a logical export from the standard Compose database, run from the clone, keeping its configured overlays:

```bash
backup_dir="$HOME/aacpanel-backup"
mkdir -p "$backup_dir"
chmod 700 "$backup_dir"
(umask 077; docker compose exec -T aacpanel-db sh -c   'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc'   > "$backup_dir/panel.dump")
```

Check the command's exit status and preserve the file only if the export succeeded. It contains private panel data. Keep it outside the clone and copy it to your protected backup storage. This exports the selected database; it does not export account homes, `.env`, projects, TLS keys or tailnet state from the table above.

Copy those other persistent files using your backup system with ownership, modes and symlinks preserved. For a consistent set across sessions, stop agent work and arrange a maintenance window for writers. Do not copy runtime sockets as a way to restore live processes. Never put credentials or backup contents into the conversation.

## Check recoverability

A file existing is not proof it can recover the installation. Rehearse recovery on an **isolated machine**, with the matching Postgres and panel version, before relying on the backup. Keep it away from the original host's networks, proxy routes and tailnet identity while testing.

Acceptance checks are: the database can be read; retained configuration matches its credentials and passkey home; devices/map/tasks/handoffs are present; host account files and saved conversations open; delivered files resolve; a test session can receive and answer a message; certificate and notification setup are accounted for. Use `./install.sh check` for the rebuilt installation's component chain.

There is no supported one-command restore in the installer. This page specifies the backup set and recovery checks; a complete restore runbook needs a verified rehearsal for the chosen installation layout. Do not treat a fresh install, or replacing a live database volume, as that rehearsal.

[Updating and removing](Updating-and-removing#remove-the-panel) lists purge flags and retained data. For storage boundaries use the repository's [architecture](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/ARCHITECTURE.md#data).
