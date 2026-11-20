# Install

Run the installer as the regular user whose sessions the panel will manage, on a Linux machine with systemd. Debian and Ubuntu have a supported prerequisite-install path. A server without a graphical desktop works too.

## Before starting

1. Choose a permanent directory for the clone: it must belong to you, be on disk rather than tmpfs, and have no spaces or quotes. The collector runs from it; moving it needs a reinstall.
2. Choose [Access](Access) before enrolling a device. Passkeys are tied to their home domain; changing it invalidates the enrolled keys.
3. Have your Claude Code account ready. Where Claude is missing, the installer offers its native installer as your user. Sign-in can be done during the run or left for later. Install Codex separately if you want [Codex sessions](Codex-sessions).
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
| Prerequisites | Whether to install missing Docker, Compose and tmux, and Claude Code. |
| This machine / Session windows | Host name, home session, project roots, state directory; terminal and display where graphics exist. |
| Claude / Sign in | Executable, account directories, tmux or Stream, and account login. |
| Codex | Executable and Codex homes, when Codex is found. |
| Kit | Optional integrations below. |
| Access | Localhost, Tailscale, LAN TLS or your domain; whether remote devices get terminal access. |
| More settings / Map | Optional host tuning, then contours, groups and projects. |

The kit always includes **Question relay**, **Limits snapshot** and **Panel tools**. **Page copies**, **Checklist nudge**, **Self-restart** and **Prompt stamp** are checked by default. **Background work**, **Heavy-run queue**, **Docker cleanup**, additional access paths and the development test database are optional. Docker cleanup prunes unused images across the machine.

The installer wires supported hooks and the panel's MCP server into the selected Claude accounts and existing Codex homes. It keeps the tool description intact and installs the applicable permission rules; there is no manual tool list to copy. Context restart is controlled by the panel's [session lifecycle](Session-lifecycle#automatic-context-restart).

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
./install.sh check      # diagnose the installed chain
./install.sh enroll     # issue a device-enrollment code
```

A noninteractive run uses explicit flags and `--yes`; `--plain` changes the presentation, not sudo requirements. Use the [installer reference](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md) for flags and manual installation. [Updating and removing](Updating-and-removing) covers maintenance.
