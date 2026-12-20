# Accounts and contours

A **contour** groups projects and agent accounts that belong together (for example, personal work versus a client organization). A fresh install uses the `~/.aacpanel` root layout (`layout=1`), configured via `AACP_ROOT`.

## Host layout

Under `~/.aacpanel`:

| Path | Contents |
|---|---|
| `config/host/host.env` | Host description read by collector and executor. |
| `config/tls/lan-tls.json` | LAN TLS certificate settings. |
| `config/lego/` | ACME account and certificate state when managed by `lego`. |
| `contours/<contour>/<agent>/shared/` | Files shared across accounts of that agent inside a working contour. |
| `contours/<contour>/<agent>/accounts/<name>/` | Per-account home directory (shadow symlinks over `shared/` for Claude and Codex). |
| `contours/<contour>/<agent>/detached/<name>/` | Backups saved when a drifted file is restored into `shared/`. |
| `plugins/<id>/<hash>/` | Read-only approved plugin packages. |

To move an older install into `~/.aacpanel` or convert an existing home into a contour layout, use the installer's migration commands:

```bash
./install.sh migrate plan|apply|verify|rollback|finish
./install.sh contour plan|apply|verify|rollback <home> [--account NAME] [--token-key PATH]
```

## Multi-account working contours

Working contours hold multiple accounts per agent when `layout=1` is active (the `personal` contour uses no multi-account pool). Before launching a session, the panel runs a drift guard (`account.guard`) that returns files written over shadow symlinks back to `shared/` and keeps a backup copy under `detached/<name>/`. If drift occurred, the panel sends a notification of kind `account`.

Gemini (`agy`) accounts share nothing inside the contour directory (`own = {"*"}`): each account home stays separate, while sign-in is shared on the host through Secret Service.

## The Accounts screen

Open **Accounts** from the desktop left rail (or **Settings → Accounts** on the phone):

- Accounts are grouped by agent with forecast summaries (`out`, `tight`, `fine`).
- 5-hour and 7-day limit bars show projected burn before reset.
- **Add / drop:** creates (`account.make`) or removes (`account.drop`) account homes; dropping is refused (`409`) while active sessions or daemon threads hold the account.
- **Login:** opens a panel terminal (`account.login`) to sign in to Claude or Codex accounts (not offered for `agy` or token accounts).
- **Pool and order:** controls which accounts are bound and preferred for projects, groups or the contour.
- **Who ate it:** shows which projects and sessions consumed the current limit window for Claude and Codex.

## Claude long-lived tokens

For Claude accounts signed in with `claude setup-token`, the panel stores the token (`CLAUDE_CODE_OAUTH_TOKEN`) through `account.token` and removes it with `account.untoken`.

- The secret stays only on the host in a mode `0600` file.
- Postgres stores only an 8-hex fingerprint and expiry date.
- An alert source (`token.days_left`) warns before expiry.
- Token-authenticated Claude accounts do not support Remote Control or claude.ai connectors.

## Contour rules

Each contour can keep standing instructions that are delivered at the start of new Claude, Codex and Gemini sessions. Edit them on the contour's settings page or let a session manage them via `contour_rules`. See [Map and launch](Map-and-launch#contour-rules) for limits and inheritance.
