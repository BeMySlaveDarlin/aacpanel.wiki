# Notifications

Open the bell or **Alerts**, then **Notifications**. Device subscription and event choices are separate: a subscribed browser can still have a source muted.

## Enable this device

1. Use HTTPS or localhost. Plain LAN HTTP cannot subscribe to Web Push.
2. Turn on the device switch and allow notifications in the browser.
3. Press **Send a test**. If the browser says **Blocked in this browser**, change its site permission there; the panel cannot ask again.
4. Repeat on each browser or installed PWA that should receive pushes.

A session push is skipped on a device currently showing that conversation. Leave it before testing that event. A tap on a session notification opens the session; an agent's `notify` call is a direct request for your attention.

## Choose events and sources

The screen saves changes as you make them. Choose questions, permissions, briefs, overdue claims, long-turn completion, unexpected session closure, container/stack events, recovery after a fall, rules, probes, subscription limits, Codex updates, Gemini (`agy`) updates, panel releases, host reboot recovery reports, account home drift and plugin events (each plugin event is also toggled inside the plugin's settings). Where offered, narrow events by contour, project, stack, account or rule.

Calls and a blind panel are always heard: one was explicitly requested, the other means monitoring itself has failed. A request chain also pushes its human step; the agent need not send an extra call.

**Quiet** on a source notification mutes that source and confirms the change with a quiet notification. Turn it back on here. A persistent reason normally pushes when it appears and, where applicable, when it recovers; it does not repeat as a reminder. Quiet hours are not a setting.

## Turn-ending check

**Check turn endings with Sonnet** controls the Claude **turn** Stop-hook check. When it identifies a final prose question, it blocks the turn ending and requires **AskUserQuestion**. Manual actions use **request**; credentials use **secret_ask**. It does not publish an extra prose-question card, and the separate panel `ask` tool is absent.

The check calls `--model sonnet` and spends usage. It applies to eligible Claude turn endings, not Codex, Gemini or internal subagents, and can be disabled with this switch. See [Questions and permissions](Questions-and-permissions#end-of-turn-check).

## Alerts

The list puts **unacknowledged open alerts first**, **acknowledged open alerts next**, and **closed alerts last**. Within each group, recent events come first. The bell counts open alerts not yet acknowledged.

Read the tripped value, peak, time and suggested action. Acknowledge one when you have seen it; acknowledgment does not repair the cause or close the alert. A degradation means a container is high against its own recent norm, rather than only a fixed threshold.

Rule thresholds and probes are configured in the shipped watch configuration, not editable alert fields. For certificate, container or host symptoms, use [Machine and containers](Machine-and-containers); for delivery failures, use [Troubleshooting](Troubleshooting#notifications).
