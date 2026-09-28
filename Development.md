# Development

The rules for a change are
[`CONTRIBUTING.md`](https://github.com/BeMySlaveDarlin/aacpanel/blob/main/CONTRIBUTING.md).
This page is what you run and what it costs.

## Build

```bash
make front     # the bundle: esbuild through go.mod, no npm
make build     # the binary
make image     # the container image
```

There is no `package.json` and there will not be. preact, htm, uPlot and xterm
lie as files in `web/vendor` and are assembled by `cmd/webbuild` with the same
toolchain as the service.

## Before a commit

```bash
make check
```

| Target | What it checks |
|---|---|
| `fmt` | `gofmt -l` — the format is shown, not fixed |
| `vet` | `go vet ./...` |
| `front` | the bundle build: an error in a screen's markup is caught by no test |
| `shellcheck` | the deployment and stand scripts |
| `agent-import` | that every module of the collector imports at all |
| `test` | the Go tests with a substituted home directory |
| `agent-test` | the collector's tests with a substituted state directory |
| `agent-confined` | the same tests inside the restrictions of the collector's production unit |
| `delivery-test` | the python deployment scripts |
| `vuln` | `govulncheck ./...` |

A red `make check` is a reason not to send the change, not a "we will fix it
later".

**The tests with a database are skipped without one** — every test of the map,
the journal, the rollups, retention and the pushes. Give them one:

```bash
AACP_TEST_DSN="postgres://user:pass@127.0.0.1:5432/db?sslmode=disable" make check
```

Without the variable they are skipped *silently*, which reads as a green run.

**`check` does not stop at the target that failed.** `front` goes first, since
the front-end tests read the bundle; the rest run side by side (`make -j`) with
their output kept apart per target (`--output-sync=target`), so the run lasts as
long as its longest part and a red target does not keep the others from saying
what they found.

## Fixtures: the front end is tested in a real engine

`web/check` serves the front-end tree with a fixture page on top of it, opens it
in a headless Chrome over the debugging pipe and reads what the page resolved
to. The fixtures run the **real components**, not a rewritten DOM — an import
map points at the same modules the panel ships.

Two screens' worth of gotchas live there: a fixture is run on a phone screen and
on a desktop one because half the rules sit behind a media query, and the
pointer type is handed to Blink at startup because `Emulation.setEmulatedMedia`
does not answer for `hover`.

## What is expected of a change

- a test that fails without the change and passes with it;
- no new dependency without a reason that outweighs it;
- migrations: a new file under a new number, never an edit of an applied one,
  and the number of a removed file never taken again — see [Database](Database);
- a rule or a probe is a line in `internal/watchcfg/config.yaml` and a rebuild,
  not a migration.

## CI

The same checks run on a push and on a pull request, minus the ones that need a
live host: the tests of `internal/executor` and `internal/launcher` skip
themselves without tmux, konsole and a graphical session, and `agent-confined`
has no user systemd manager to run inside. The workflow counts what it skipped
and prints the reasons, so a green tick is not read as "everything was checked".
