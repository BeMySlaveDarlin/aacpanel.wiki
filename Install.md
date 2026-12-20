# Install

Run the installer as the regular user whose sessions the panel will manage, on a Linux machine with systemd. Debian and Ubuntu have a supported prerequisite-install path. A server without a graphical desktop works too.

## Before starting

1. Choose a permanent directory for the clone: it must belong to you, be on disk rather than tmpfs, and have no spaces or quotes. The collector runs from it; moving it needs a reinstall.
2. Choose [Access](Access) before enrolling a device. Passkeys are tied to their home domain; changing it invalidates the enrolled keys.
3. Have an account ready for at least one agent — Claude Code, Codex or Gemini (`agy`). Where a chosen agent is missing, the installer offers its official install script as your user without root or npm. Sign-in can be done during the run or left for later. See [Codex sessions](Codex-sessions) and [Gemini sessions](Gemini-sessions).
4. Have sudo access or an administrator available for the root step. The installer shows the complete command and lets you read the script first.

```bash
git clone https://github.com/BeMySlaveDarlin/aacpanel ~/aacpanel
~/aacpanel/install.sh
```

The script downloads the Go version named by the project, verifies its published checksum, and builds the installer. Go and Postgres need no separate installation: the installer supplies Go in its cache and Postgres in the Compose stack.

## Read the questions and the plan

The installer surveys the machine, asks questions, and shows a plan before applying it. Enter accepts the displayed suggestion; read each screen before sending the next key.

| Block | Choose |
|---|---|
| Prerequisites | Which agents to use (`--agents`, at least one of `claude`, `codex`, `agy`), and whether to install missing Docker, Compose, tmux, curl, lego and chosen agents. |
| This machine / Session windows | Host name, home session, project roots, state directory; terminal and display where graphics exist. |
| Claude / Sign in | Executable, account directories, tmux or Stream, and account login (when `claude` is chosen). |
| Codex | Executable and Codex homes (when `codex` is chosen). |
| Gemini (`agy`) | Executable (when `agy` is chosen). |
| Kit | Optional integrations below. |
| Access | Localhost, Tailscale, LAN TLS or your domain; whether remote devices get terminal access. |
| More settings / Map | Optional host tuning, then contours, groups and projects. |

The kit always includes **Question relay**, **Limits snapshot** and **Panel tools**. **Page copies**, **Checklist nudge**, **Self-restart** and **Prompt stamp** are checked by default. **Background work**, **Heavy-run queue**, **Docker cleanup**, additional access paths and the development test database are optional. Docker cleanup prunes unused images across the machine.

The installer wires supported hooks and the panel's MCP server into the selected Claude accounts, Codex homes and `agy` homes (`config/mcp_config.json`, `antigravity-cli/settings.json`, `config/hooks.json`). It keeps the tool description intact and installs the applicable permission rules; there is no manual tool list to copy. Fresh installs use the `~/.aacpanel` root layout (`layout=1`); see [Accounts and contours](Accounts-and-contours). Context restart is controlled by the panel's [session lifecycle](Session-lifecycle#automatic-context-restart).

For LAN TLS, choose an existing certificate or **Issue and renew with lego (DNS-01)**. The managed option needs DNS control, an ACME email and a DNS hook or Hetzner Cloud DNS token file. See [Access](Access#lan-tls).

## Apply and check

Approve the plan, then the separate root step. Each step is checked before the next starts; a failure stops with a diagnosis. Fix the named cause and rerun the installer: completed steps are detected rather than repeated blindly.

| Installed part | Purpose |
|---|---|
| Compose stack | Web panel, Postgres, read-only Docker proxy; optional Tailscale node. |
| System collector unit | Reads the host, sessions and conversation files from the clone. |
| User executor unit | Performs the panel's supported host actions. |
| Account integrations | Questions, tools and the selected hooks. |
| Installer manifest | Records changes for [removal](Updating-and-removing#remove-the-panel). |

At the end, the installer checks the chain and shows the address and first-device code when needed. Continue with **[First session](First-session)**: enroll, open a project, send a message and test notifications.

From the clone, these commands help inspect the install:

```bash
./install.sh plan       # questions and plan, without applying changes
./install.sh update     # move the clone on and update all parts
./install.sh check      # diagnose the installed chain
./install.sh enroll     # issue a device-enrollment code
./install.sh migrate    # plan|apply|verify|rollback|finish (~/.aacpanel move)
./install.sh contour    # plan|apply|verify|rollback <home>
./install.sh demo       # walk through the installer on a synthetic machine
./install.sh uninstall  # remove recorded integrations (with optional --purge-*)
```

A noninteractive run uses explicit flags and `--yes`; `--plain` changes the presentation, not sudo requirements. Use the [installer reference](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md) for flags and manual installation. [Updating and removing](Updating-and-removing) covers maintenance.
