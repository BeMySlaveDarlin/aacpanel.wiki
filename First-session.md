# First session

Start after [Install](Install), with the [access route](Access) you chose. You need the account used by the agent to be signed in on the host.

## Sign in

1. Open the address shown at the end of installation. For a new passkey device, enter the enrollment code and create its passkey. The code works once and expires after five minutes.
2. If the code has expired, run `./install.sh enroll` in the clone. If your phone uses the LAN token route, use the token configured during installation instead of enrolling at an unrelated origin.
3. On later visits, use the passkey or token. A repeated login screen is covered in [Troubleshooting](Troubleshooting).

## Open a conversation

1. Open **Sessions** and choose a contour. A working contour can hold several accounts per agent (see [Accounts and contours](Accounts-and-contours)); a project is a directory to work in.
2. Pick a project installed on the map. To add or configure one, open **Settings → Profiles** on the phone, or **Projects** in the desktop Sessions section. Follow [Map and launch](Map-and-launch).
3. Press **New** or the project's plus. Read the proposed agent and launch settings. The sheet offers the configured agents — Claude Code, Codex and Gemini (`agy`); a choice here affects this launch only.
4. Press **Open** and wait for the session to appear. Open its card.
5. Send a small first message, for example: “List the top-level files in this directory without changing anything.” The project's configured first message may already have started a turn.
6. Read the reply in the feed. Open any [question or permission](Questions-and-permissions) it needs. The session card should then reflect its current work or idle state.

If a card says **outside**, the panel can read that conversation but cannot write into it. Use a session opened through the panel for this first check.

## Add the phone and test its notifications

On a signed-in device, open **Devices**, issue an enrollment code, and enroll the other device at the passkey home. `./install.sh enroll` is also available from the host. Rename devices so you can recognize and revoke them later.

On each device that should receive pushes, open **Alerts → Notifications**, turn on this device, allow the browser's notification prompt, and press **Send a test**. Use HTTPS or localhost; plain LAN HTTP cannot subscribe. To test a session push, leave that conversation on the receiving device: the panel skips devices already showing it.

You can install the panel as a PWA from the browser. It uses the same device access and notification choices.

For daily work, continue with [Sessions](Sessions) and [Conversation](Conversation). Learn the [phone and desktop controls](Phone-and-desktop) before looking for actions on a session card.
