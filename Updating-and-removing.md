# Updating and removing

## Update the panel

From the permanent clone:

```bash
./install.sh update
```

The installer updates the whole installation: service image, executor and collector, then checks their connection. Updating just one can leave a new button talking to an old action or a screen waiting for a missing snapshot field.

A clone on a branch pulls forward only; tracked local changes stop the update. A clone on a release moves to the newest release of its paradigm. Releases use `vP.M.m`; a later paradigm needs an explicit choice:

```bash
./install.sh update --to <paradigm>
```

`--to` is for a release checkout; it is refused on a branch. Read the release notes and preserve [data and backups](Data-and-backups) before changes that migrate the database.

During update, keep settings, review them, or change only access. Read the resulting plan, including optional kit and managed TLS changes. Keep any custom Compose overlays in every invocation; a missing overlay can remove its mounts. The installer reports newly available settings and runs its checks.

## Check versions after updating

| What still looks old | What to do |
|---|---|
| Screen / installed PWA | In **Settings → This device**, compare **running** and **served**. If behind, use **Reinstall the panel** to drop this device's worker/cache and reload. |
| Claude Stream operation | A holder keeps the binary it started with. Use an appropriate [session restart](Session-lifecycle) to take the new holder while deciding whether to keep the conversation. |
| Agent executable | Panel update does not itself update the agent. Use **Machine → Agents → Update now**. |
| Codex tools in a thread | Reconnect the panel MCP server when idle, or reopen as appropriate; inspect protocol/hook checks if it fails. |

Codex's supported standalone install is also checked by `aacpanel-codex-update.timer`. Protocol rejection leaves daemons on the previous version; busy daemons wait. Claude's own updater runs a Stream contract check after updating, using a short Haiku session and account usage. See [Codex](Codex-sessions) and [Troubleshooting](Troubleshooting#codex).

Managed LAN renewal continues through `aacpanel-lego.timer`; **Machine** and `./install.sh check` report certificate state. Changing to external renewal removes the installer's renewal units.

## Remove the panel

Back up what you want to keep, then inspect the removal plan:

```bash
./install.sh uninstall --dry-run
./install.sh uninstall
```

Uninstall uses `~/.local/state/aacpanel-install/manifest.tsv` to take back recorded integrations, units, binary and stack. It unwires account settings while the executor still exists. Files unchanged since installation can be restored byte for byte; otherwise the panel's entries are removed while unrelated edits remain. A stopped run can be resumed with the same command.

Data is kept unless selected for removal. Interactive purging requires typing the host name.

| Choice | Flag | Data removed |
|---|---|---|
| Database | `--purge-db` | Panel database volume, including map, devices, journals, panel tasks and handoffs; tailnet state volume with it. |
| Collector state | `--purge-state` | Selected state directory, including generated state and retained documents there. |
| Panel secrets/config | `--purge-env` | Clone's `.env`; losing it can make retained data unusable. |
| Uploaded files | `--purge-files` | Files sent from devices. |
| Executor / Stream state | `--purge-exec` | Executor and holder state, including session metadata and checklists. |
| All selected data classes | `--purge-data` | All the above (**excludes** `--purge-contours`). |
| Contour homes | `--purge-contours` | Working-contour homes under `~/.aacpanel/contours/`; intentionally excluded from `--purge-data`. |

Read the final list of retained paths. Purging these classes is not a command to remove agent homes, projects or every credential file on the host. The clone, agent installations, installed system packages and Docker build cache can remain. Managed TLS certificate and ACME account data remain; the renewal units are removed. Do not clear shared Docker caches or tailnet devices without checking their scope.

Without a manifest, uninstall refuses to guess. Use installer adoption or the [manual removal reference](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md#removing-the-panel). [Data and backups](Data-and-backups) explains what a retained database alone does not preserve.
