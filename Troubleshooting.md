# Troubleshooting

Start with what the screen says and a read-only installation check. Run host commands as the installing user, from the permanent clone:

```bash
./install.sh check
systemctl --user status aacpanel-exec.service
sudo systemctl status "aacpanel-agent@$USER.service"
docker compose ps
```

Read the failed link and its proposed fix. Do not print `.env`, whole agent config or `docker compose config` into a report: these can contain secrets.

## Sign-in and access

| Symptom | Check / action |
|---|---|
| Cannot open the panel | Use the installer-reported local address on the host; check service/container state, then proxy, LAN or tailnet route. |
| Passkey unavailable | Use HTTPS or localhost at the configured passkey home. An HTTP LAN address cannot create a passkey. |
| Enrollment code refused | Codes expire after five minutes and work once. Run `./install.sh enroll` for a new code. |
| Passkeys fail after changing domain | Keys are bound to their original home. Enroll again at the configured home. |
| Token accepted but login returns | Check the HTTP/TLS and secure-cookie configuration through the installer; plain HTTP cannot keep a Secure cookie. |
| Local panel unavailable | Check whether `AACP_LOCAL_ADDR` was explicitly disabled. Its tools/hooks also need this local route. Never expose port 8777 as a workaround. |

See [Access](Access) before changing a passkey home or terminal exposure.

## Sessions and controls

| Symptom | Check / action |
|---|---|
| I can read but cannot write | Look for **outside**, archive state, or a session still starting. Open through the panel or Resume an archived conversation rather than trying to control an unrelated terminal. |
| Button disabled / unknown action | Read its reason and Journal outcome. Check executor availability, tmux and session transport. Run the installer update for all parts when versions differ. |
| Terminal missing | The listener may not expose terminals. A Claude Stream conversation also needs a supported move to tmux; a Codex thread uses its own terminal path. |
| Stream move refused | Detach external clients still watching its tmux pane. The panel's own terminal is not such a blocker. |
| Cannot find a child | Expand its opener's folds, including second-level folds and the opener's project block. A cross-project child stands under its opener with its own project mark. |
| Session says saving too long | Read [readiness and deadlines](Session-lifecycle#automatic-context-restart). Check work, observers and the session's last turn before forcing anything. |
| Automatic restart does not run | Check Auto restart (under the shared **Session life** section), known context window, fresh snapshot, mapped project, pause and transport. Codex and Gemini in tmux are excluded. Do not install a context-guard hook: the panel owns the cycle. |
| A letter was delivered but work is still pending | Delivery is not completion. Inspect **waits for / owes** and the claim's expected result. |

## Questions and hooks

If an agent asks only in prose, have it use **AskUserQuestion** (Claude), **ask_question** (Gemini ACP) or Codex's client question tool. The **turn** Stop check requires **AskUserQuestion** for a detected final Claude question. Toggle **Check turn endings with Sonnet** in Notifications if its check is unwanted; it does not replace the question relay.

If questions or tools never reach the panel, run `./install.sh check` for account wiring. Check the selected kit and correct account/home. Rerun the installer to repair supported wiring, then start a fresh process or reconnect tools as needed. For [task tools](Tasks-and-handoffs), also check that the project writer is panel.

## Codex

A disabled Codex launch names the missing home or map condition. Check `AACP_CODEX`, `AACP_CODEX_HOMES` and whether a wrapper overrides the home. The installer configures them; do not start daemons in arbitrary homes to hide a mismatch.

A daemon running a release different from the panel's checked protocol reference needs a contract check. From the clone, with the intended home selected:

```bash
CODEX_HOME=<codex-home> make codex-contract
```

This checks the installed protocol and panel hooks' presence, trust and enabled state. It can use the running daemon or a private app-server process. It opens no thread and spends no model tokens. Inspect Codex's `/hooks` for refused trust. Do not accept a new protocol reference blindly.

If the panel is unavailable, use the copied resume command from **Session** when available, or:

```bash
CODEX_HOME=<codex-home> codex resume <thread-id>
```

Avoid configuration overrides when joining a thread another client holds; Codex can refuse them. Codex in tmux is reached with `tmux attach -t <session-name>`.

## Gemini

Run `./install.sh check` to verify `config/mcp_config.json`, `antigravity-cli/settings.json` allow rules and `config/hooks.json`. Inside `agy`, check `/mcp`, `/permissions` and `/hooks`.

When `agy` updates past the release its protocol contract was checked against (triggering an `agy` notification), verify it from the clone:

```bash
make agy-contract
```

The archive lists root Gemini sessions only; child helper sessions are not shown for root resume. On Gemini ACP, `session.reset` and automatic context restart work in place; on Gemini tmux, switch to ACP or restart instead. See [Gemini sessions](Gemini-sessions).

## Plugins

Validate a plugin manifest and Draft 2020-12 JSON Schemas from the host:

```bash
aacpanel-exec plugin check <dir>
```

If a plugin refuses to start, confirm its current SHA-256 hash is approved under `<root>/plugins/<id>/<hash>`, required `0600` secrets are filled, and its transient systemd unit (`aacp-plugin-*`) exited cleanly in `journalctl --user`. See [Plugins](Plugins).

## Heavy runs

Open **Machine** and find **Heavy runs**. Check the first waiter's reason, queue positions, slots, host reserve and memory/disk pressure. A run can wait despite a free slot. Fix the resource shortage or excessive requested size; starting the same build outside the queue only competes with the work it is waiting for.

## Notifications

Check **Alerts → Notifications**, the device switch, browser permission, source choices and **Send a test**. The panel cannot re-prompt a browser that denied notifications: change its site setting. Use HTTPS or localhost. Leave the session on the receiving device before testing its push.

## Screen, metrics and certificate

| Symptom | Check / action |
|---|---|
| PWA shows an old screen | Compare running/served in **Settings → This device**. Use **Reinstall the panel** there if behind. |
| Metrics are stale or partly missing | Read collector/snapshot warnings and the check output. Use the collector journal for the named parse or collection error. |
| Token totals or limits look old | Check usage collection age separately from account-limit age. Usage totals cover Claude and Codex, not Gemini (`agy`); Gemini quotas appear in Sessions and the desktop status bar. |
| LAN certificate expiring | Check the served certificate in Machine, `./install.sh check`, and `systemctl --user status aacpanel-lego.timer` when managed. Check DNS hook/token file and timer errors without printing credentials. |
| Published page misses assets | The local copy includes only its HTML; try the original link or have the agent send a self-contained file. |
| File card no longer opens | `file_send` kept a path, not a copy. Check whether it was moved/deleted or an upload was swept. |

For logs, collect only the relevant interval and redact credentials:

```bash
journalctl --user -u aacpanel-exec.service -n 80 --no-pager
sudo journalctl -u "aacpanel-agent@$USER.service" -n 80 --no-pager
docker compose logs --tail 80 aacpanel
```

A useful [issue report](https://github.com/BeMySlaveDarlin/aacpanel/issues) names the visible symptom, action and transport, relevant component versions, check failure and redacted error. For implementation details use [ARCHITECTURE.md](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/ARCHITECTURE.md) and [CONTRIBUTING.md](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/CONTRIBUTING.md).
