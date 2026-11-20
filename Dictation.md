# Dictation into the composer

Turn it on under **Settings → This device**. It is off by default, belongs to that browser and asks for microphone access when enabled.

| Composer | Send-button gesture |
|---|---|
| Empty | Tap to start listening; tap again to stop and review the text. |
| Already has text | Tap sends. Hold to dictate until released. |

Recognized words append to the current text. Read them before sending.

Recognition is provided by the browser; in Chrome the recording goes to Google. The host does not run speech recognition for this feature. A separately configured host speech service can send text through the optional [voice socket](Access#connections-and-voice-input).

The browser's recognition traffic is separate from the panel's server-side push, model/probe and update checks. Enabling dictation does not enable those checks or send every conversation to a speech provider.

[Conversation](Conversation) · [Phone and desktop](Phone-and-desktop)
