# Updating

The panel is three parts that travel three ways, and an update is **all of them,
in order, every time** — also when the change seems to live in one part.

| Part | How it travels | What runs from it |
|---|---|---|
| the service | an image, built from the tree | the screens, the API, the rules, the migrations |
| the executor | a binary built by hand into `~/bin/aacpanel-exec` | every action on the host: sending text into a session, answers, windows, the holders of feed sessions |
| the collector | python run straight from the working tree by a system unit | the snapshot, the feed, the questions, the briefs, usage, the repository |

## The order

```bash
git pull
docker compose build
docker compose up -d                                             # the service as an image
go build -o ~/bin/aacpanel-exec.new ./cmd/aacpanel-exec           # the executor, built beside itself
mv ~/bin/aacpanel-exec.new ~/bin/aacpanel-exec                    #   and renamed into place
systemctl --user restart aacpanel-exec
sudo systemctl restart "aacpanel-agent@$USER.service"             # the collector, from the tree
```

Migrations are applied when the new image starts. Compare `.env` with
`.env.example` afterwards — the template's new keys are worth carrying over —
and install the units again if the shipped ones changed their directives. Then
the check from `INSTALL.md`.

## Why the executor is renamed, not overwritten

The holders of feed sessions run from the same file (`aacpanel-exec -hold`).
Building over a file a process runs from answers "text file busy". A rename
leaves the running holders on the old copy until their sessions end; the
executor restarted after it is the new one, and the holders outlive the restart.
Stopping the executor first does not help: the holders are not the unit, and
they keep the file busy.

So a session on the stream takes what the new build brings to it only after its
own restart, which keeps the conversation. Until then an operation its holder
does not know is refused with those words, not with an error nobody can act on.

## After claude updates itself

Part of the stream protocol the feed leans on is not public, and any claude
release may change it. A session on the stream running a claude the stream
contract has not passed on is marked on its row as not checked for the feed.
`make stream-contract` checks the installed claude — a few minutes and a dozen
short turns on haiku — and on a pass clears the mark for that version.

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
