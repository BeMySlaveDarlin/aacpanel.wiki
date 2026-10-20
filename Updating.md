# Updating

```bash
~/aacpanel/install.sh update
```

The panel is three parts that travel three ways, and an update is **all of them,
in order, every time** — also when the change seems to live in one part.
`./install.sh update` does exactly that.

| Part | How it travels | What runs from it |
|---|---|---|
| the service | an image, built from the tree | the screens, the API, the rules, the migrations |
| the executor | a binary built on the machine into `~/bin/aacpanel-exec` | every action on the host: sending text into a session, answers, windows, the holders of feed sessions |
| the collector | python run straight from the working tree by a system unit | the snapshot, the feed, the questions, the briefs, usage, the repository |

## What `update` does

1. **It moves the clone.** A clone on a branch pulls it, forward only
   (`git pull --ff-only`). A clone on a release goes to the newest release of its
   paradigm. Changes of your own to the tracked files stop it before anything
   moves: `git status` names them.
2. **It hands over to the installer of the new tree**, which `install.sh` builds
   with the Go the new `go.mod` names.
3. **It pulls the images that are not built here** — the socket proxy, the
   database, and the tailnet node when it runs.
4. **It asks one question**, "Keep the current settings?" — Yes keeps every
   answer as it was written, or review them, or change only how the panel is
   reached. Then the plan, and the run goes on as an install: the image is built
   and brought up, the executor is rebuilt and put in place, a unit that changed
   is installed again, the collector is restarted on the new tree, and the check
   runs. Whatever is in place already is passed by.
5. **The report names the new settings**: keys `.env.example` gained since the
   tree the clone was on, which are optional and described in the file.

Migrations are applied when the new image starts. An applied file is never run
again, so a change of schema is always a new file — see [Database](Database).

## Releases

Releases are tagged `vP.M.m` — Paradigm, Major, Minor. A minor brings fixes, a
major brings features and migrations, and a paradigm is a change of approach:
an update never crosses one on its own. When a release of a later paradigm is
out, the update says so, and `./install.sh update --to P` takes it — knowingly.
`--to` moves a clone that is on a release; a clone on a branch just pulls.

## Why the executor is renamed, not overwritten

The holders of feed sessions run from the same file (`aacpanel-exec -hold`).
Building over a file a process runs from answers "text file busy". So the new
binary is built beside the old one and renamed into place: the running holders
stay on the old copy until their sessions end, the executor restarted after it
is the new one, and the holders outlive the restart. Stopping the executor
first would not help: the holders are not the unit, and they keep the file busy.

So a session on the stream takes what the new build brings to it only after its
own restart, which keeps the conversation. Until then an operation its holder
does not know is refused with those words, not with an error nobody can act on.

## Codex and claude

The two agents are not parts of the panel and are not updated with it. Their
versions stand on the Machine page, each with **Update now**.

**Codex is the panel's to update** — the standalone install under
`~/.codex/packages/standalone`. The user timer `aacpanel-codex-update.timer`,
which the installer puts in place, has the executor update it every six hours
(`aacpanel-exec -update-codex`), and the button does the same at once. A new
release is checked against the protocol the panel speaks before any daemon is
touched, and goes back to the one before when it fails; a daemon restarts on it
only while no turn runs in it — see [Codex sessions](Codex-sessions#updates).

**Claude updates itself.** Its button runs `~/.local/bin/claude update` — the
program itself, never a wrapper found on `PATH` — and then checks the feed
against the release it got, as the stream contract below does, in a short
session on haiku that spends tokens of the default account. A session keeps the
release it started with until it restarts.

## After claude updates itself

Part of the stream protocol the feed leans on is not public, and any claude
release may change it. When the feed of a session on the stream breaks after
claude updated itself, the stream contract says which request changed: it runs
every request the feed needs against the installed claude, in a directory of
its own — a few minutes and a dozen short turns on haiku.

```bash
make stream-contract     # go run ./cmd/stream-contract; exit 0: every required check holds, 1: the contract broke, 2: no session started
```

## Why a part alone breaks

The three parts speak to each other in structures that change together — a new
action, a new question, a new field in the snapshot. One part rolled out alone
leaves the stack on two versions, and the mismatch shows up where nobody looks
for it:

- **The image without the executor**: the button is there on the phone, and the
  journal says "unknown action" — or, subtler, an action the old executor knows
  under the old shape silently drops a new field.
- **The executor without the image**: an action the service does not send yet,
  a question it does not ask.
- **Either without the collector**: the screens wait for a field the snapshot
  does not carry, or the collector writes one nothing reads.

The sign of a skipped part: the change is merged, the tests are green, and the
behaviour on the phone is the old one.

## By hand

For an install made without the installer, the same order by hand is in
[`INSTALL.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/INSTALL.md),
"Updating by hand".
