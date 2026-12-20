# Terminal and repository

Use a shell for host commands, the session terminal for an agent's own terminal UI, and Repository to read changes and send review notes.

## Open a shell

Open **Terminals**, then **New** and choose home or a mapped project. Open a card to type in its shell; tabs let you keep several terminals in one place. Existing tmux sessions can appear as cards marked **tmux** with their server. Attach or close them through their supported controls.

A conversation also links to the terminal of its project. These shells run on the host under its user, not on your phone. The Terminals navigation is absent when the current listener has no terminal route. [Access](Access#terminal-access) explains enabling it for remote devices.

## Open Claude's session terminal

The session terminal attaches to the tmux pane where Claude runs. It gives raw keyboard input, beyond per-action confirmations. The panel logs a terminal connection, not the bytes typed there.

A Claude Stream or Gemini ACP session has no terminal screen. Switching its view to terminal moves it to tmux, resuming the conversation; opening a host window does the same where a graphical desktop is configured. Moving back to Stream/ACP is refused while an external terminal still shows it. The panel's own terminal does not hold it in tmux.

A managed Codex daemon thread does not have this view-switch control. Use Codex's own terminal or its mapped tmux launch. Outside sessions remain read-only from the conversation.

tmux copy operations can reach the focused browser's clipboard through OSC 52. Clipboard permissions and focus still belong to that device.

## Review a repository

Open **Files** from the conversation header; the button counts the changed files. On the desktop it opens a column in place of the work column beside the feed — the checklist and timeline are covered while it is open; on the phone it is a full-screen list. Under a search (Ctrl K at a keyboard) the list has two tabs: **All files** — the working tree, untracked files included, where a folder counts the changes inside it — and **Changed**, each file with its mark and +/−. A file opens in place of the feed, one at a time, with the composer still under it: **Changes** for a changed file, **File** otherwise, **Who wrote** for blame. **‹ Feed** brings the feed back; on the phone, back returns to the list.

Check the base the changes are compared against — **vs …** beside the branch in the list — before reviewing. It can be changed for this reading or set as the project's default in [Map and launch](Map-and-launch). A hunk says whether it is committed or still in the working tree. If the tree changes during reading, refresh the stale reading before relying on a diff.

Write notes on lines, then send the review to the session from **Notes** in the file's row. Draft notes are kept by the panel; sending writes a review file on the host and gives its path to the agent. Notes carry line text so changed or outdated lines can be identified. The repository screen reads files; it does not stage, commit or edit the project.

A blame entry with a conversation trailer can open the conversation behind that commit. Without one, the panel does not guess an authoring session.

Without Git, Files and file-name search remain available, while branch changes, blame and line review are absent. Long files and searches report their limits and offer more where supported.
