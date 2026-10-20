# Removing the panel

```bash
~/aacpanel/install.sh uninstall
```

The installer keeps a manifest of what it changed on the machine, a line a
change, written before the change: `~/.local/state/aacpanel-install/manifest.tsv`.
Uninstall takes back what the manifest lists, and nothing else. A thing the
installer found in place and took over is marked so, and is taken away only
where it is the panel's beyond doubt — a unit by its name, the compose project,
a hook by the tail of its path, the server by its name; linger that was on
before the installer stays on, whatever happens.

## The order

It shows the plan first and asks "Remove the panel?", No suggested. Then it
goes in the order that keeps the machine working to the end:

1. **Claude's settings and codex's**, while the executor the hooks run is still
   there. A `settings.json` nobody touched since the installer wrote it goes
   back byte for byte; one changed since loses the panel's hooks, status line,
   rules and environment and keeps the rest. The panel's server comes out of
   every account through `claude mcp remove`. Every codex home the installer
   wired loses the panel's hooks in `hooks.json`, their trust, and the server
   with the tables under it in `config.toml`; the rest of both files stays.
2. **Your units** — the executor's, the codex update timer and its service,
   and the docker cleanup's timer and service when the kit held it — disabled,
   their files and links removed.
   Sessions on the stream end with the executor, and it names them first.
3. **The executor's binary**, and the directories the installer made for it if
   nothing else lives there now.
4. **The stack**: `docker compose down --rmi local`, the test database the
   installer made, and the images it pulled that the machine did not have.
5. **The part as root**, in one sudo: the collector's unit, and linger last of
   what goes through systemd — only when the installer turned it on.
6. **The data you chose**, the installer's cache and the executor's.
7. **The installer's own directory**, last of everything.

## The data

Data stays unless you choose it, and goes only after you type the host name:

| Choice | Flag | What it is |
|---|---|---|
| the database volume | `--purge-db` | the map, the journal, the enrolled devices; the tailnet node's keys with it |
| the state directory | `--purge-state` | the collector's snapshot, the questions of sessions, the index of conversations |
| the clone's `.env` | `--purge-env` | the secrets: without it a volume kept does not open |
| files from the phone | `--purge-files` | what a phone sent to sessions |
| the executor's and the stream's state | `--purge-exec` | the guards of the map, the checklists, the answers to permissions |
| all of them | `--purge-data` | |

Without a terminal, `--yes` removes without the question, and the `--purge`
flags name the data, with no host name typed:

```bash
./install.sh uninstall --yes --purge-data
./install.sh uninstall --dry-run          # the plan and what root.sh would run; nothing changes
```

## What stays

The end of the run names what stays, each with the command that removes it:
the data you kept, the apt packages the installer put in, claude where its
native installer put it (`rm -f ~/.local/bin/claude && rm -rf
~/.local/share/claude`), your user in the
docker group, linger that was on before, the tailnet node — removed in the
tailnet's admin console, under Machines — and docker's build cache, which the
build of the image filled and which docker keeps without a mark of whose it is
(`docker builder prune` clears the cache of every build of the machine). The
clone itself is never touched: delete it once the run is over.

A codex home given the panel's server by hand rather than by the installer
keeps it until the `[mcp_servers.aacpanel]` tables are taken out of its
`config.toml` — see [The panel's tools](Panel-tools#under-codex). Codex itself
stays, at the release the panel last put in.

A run that stopped — a part as root that needed an administrator, say — is
taken up again with `./install.sh uninstall`: what went is not taken twice, and
the manifest still holds the rest.

## An install by hand

Without a manifest uninstall refuses, and lists what the machine holds of the
panel. Such an install is taken over by the installer first — `./install.sh`
at a terminal, or `--adopt` with `--yes` — or removed by hand, as
[`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md)
says under "Removing the panel".
