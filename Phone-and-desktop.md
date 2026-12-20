# Phone and desktop

The same conversations and data have two layouts. The wide layout starts at 1100 px of window width and changes when the window is resized.

| Find or do | Phone | Desktop |
|---|---|---|
| Main navigation | Bottom bar (**Sessions**, **Terminals** when available, home session, **Host**, **Settings**), with a contour plugin chip strip above it. Inside an open chat, the host bar hides and non-profile layers close with a right-side `×`. | Left vertical rail (**Home**, **Sessions**, **Terminals**, **Containers**, **Machine**, **Accounts**, **Alerts**, **You**); right vertical rail (**Session archive**, **Projects**, **Plugins**, **Container logs**, **Processes**, **Zoom**, **Action journal**); bottom status bar with limit gauge chips. |
| Configure the map | **Settings → Profiles**, or a project's settings link. | **Projects** in the right rail opens the map's columns. |
| Accounts and plugins | **Accounts** from the Settings menu on `layout=1` (or **Open in Accounts** in a limit popover); **Plugins** from the contour header in **Sessions** and plugin chips above the bottom bar. | **Accounts** in the left rail; **Plugins** in the right rail. |
| Open a session | Tap its card. | Click a row or a session on the Home graph. |
| Session actions | Long-press its card for the action circle. | Right-click a row for its modal session menu. |
| Fold a project | Tap the **project name**; the clock button of its heading opens the project's conversations. | Click the **project name** in the Sessions list; waiting counts remain on its folded heading. |
| Model and conversation tools | Compact controls around the composer. | Tools share the model row **inside the composer frame**. |
| Archive and action journal | Archive from Sessions; Journal under Host or the Settings menu. | **Session archive** and **Action journal** from the right rail. |
| Brief | Card in the conversation (decisions answer inline) or **Briefs** from Settings. | Card in its conversation (inline or full reading). |
| Files | **Files** in the conversation header opens a full-screen list with **All files** and **Changed** tabs; a file opens as a page. | **Files** opens a column over the work column beside the feed, with the same tabs; a file takes the feed's place. |
| Containers and logs | Under **Host**; logs stay in a bottom dock across tabs. | **Containers** in the left rail; **Container logs** in the right rail. |
| Machine | Under **Host**, with resource/history, shutdown, heavy runs and probe views. | **Machine** in the left rail; **Processes** in the right rail. |

The home-session button opens that host conversation. It is distinct from the desktop **Home** overview. A fresh phone browser starts on Host; a fresh wide browser starts on Home.

## Cards and trees

Session cards show current work and pending moves. The four-level visual tree, folds, cross-project children and their ordering are explained once in [Sessions](Sessions#sessions-opened-by-another-session). Long-press (phone) or right-click (desk) for Restart, Reset, Convert, Close, Pause and Pin; do not look for permanent Restart/Close buttons on each card.

## Desktop controls

Arrow keys walk the visible Sessions rows when you are not typing, using a terminal or inside settings. **Ctrl+F / Cmd+F** searches the open conversation. Escape closes search, a layer or the current side panel as appropriate. **Shift+F10** or the menu key opens supported context menus; holding Shift keeps the browser's own context menu.

**Zoom** in the right rail resizes the desktop interface. Scale is saved for this browser and does not apply to the phone layout. Theme and current section are also browser choices. The bottom status bar shows account limit gauge chips with burn forecasts instead of circular rings.

## Dictation

Enable **Dictation** under **Settings → This device** only on devices that should use their microphone. The browser performs recognition; in Chrome, audio goes to Google. It is off until you enable it.

With an empty composer, one tap of Send starts listening and another stops, leaving recognized text for review. With text present, a tap sends; hold to dictate until released. Recognized words append to the text. See [Dictation](Dictation) and [Conversation](Conversation).
