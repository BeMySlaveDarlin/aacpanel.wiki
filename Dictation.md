# Dictation into the composer

Turn it on under **Settings → This device**. It is off by default, belongs to that browser and asks for microphone access when enabled.

| Composer | Send-button gesture |
|---|---|
| Empty | Tap to start listening; tap again to stop and review the text. |
| Already has text | Tap sends. Hold to dictate until released. |

Recognized words append to the current text. Read them before sending.

Recognition is provided by the browser; in Chrome the recording goes to Google. The host does not run speech recognition for this feature. A separately configured host speech service can send text through the optional [voice socket](Access#connections-voice-and-peers).

The browser's recognition traffic is separate from the panel's own outbound calls: Web Push notifications, Anthropic model catalogue fetches, external service liveness probes, daily GitHub release checks (`AACP_UPDATE_CHECK=0` disables them), periodic Claude/Codex/Gemini quota probes, Codex update checks and `claude.update` / `codex.update`, optional Sonnet turn-end checks and `task.summary` calls, approved plugins declaring network access, optional `lego` ACME/DNS-01 renewal, and the optional Tailscale container. Enabling dictation does not enable those checks or send every conversation to a speech provider.

[Conversation](Conversation) · [Phone and desktop](Phone-and-desktop)
