# First sign-in

**There are no passwords.** A passkey (WebAuthn) is the main door; a long-lived
token is the second one, for exactly the case where a passkey cannot work at
all: a browser hands out a key only over https or on localhost.

## The first device

The enrolment code for the first device comes from the machine itself — there
is no other way in. The install ends with it when no device is enrolled yet: a
frame with the code, the address to open and a countdown, `r` for a new code.

```
╭─ First device ───────────────────────────────────────────────────────────────╮
│ Open  http://localhost:8776  and enter the code                              │
│                                                                              │
│                                 7KQ2M-X9D4P                                  │
│                                                                              │
│ valid 4:37 · once · r — a new code · q — finish                              │
╰──────────────────────────────────────────────────────────────────────────────╯
```

Another code, later, from the clone:

```bash
./install.sh enroll                              # the same frame
docker compose exec aacpanel /aacpanel -enroll   # the code alone, from the panel's binary in its container
```

The code lives five minutes and works once. Open the panel where the passkeys
live — the domain, else the tailnet name, else `http://localhost:8776` on the
machine itself — and enrol a passkey. On a machine without a browser, forward
the port from your computer, `ssh -L 8776:127.0.0.1:8776 <user>@<host>`, and
open `http://localhost:8776` there. Where the home network is the only way in
besides the machine, a phone signs in with the token instead: `AACP_TOKEN` in
the clone's `.env`. The second device is enrolled with a code from the panel
itself.

## The session

The session lies entirely in a **signed cookie** — there is no session database.
There are two deadlines, idle and absolute, and neither can be turned off,
including by setting it to zero: a session with no absolute deadline is an
eternal session with extra code.

A token gives a session through a derived device number, so changing or removing
the token immediately closes the sessions it issued and does not touch the
passkeys of phones. Devices are revoked one at a time; changing the signing key
signs everyone out at once.

## The passkey domain

The domain is baked into the key itself, which is why the default is `localhost`
and not somebody's production address: changing the domain voids every key
already enrolled, and a value like that is not hidden in the code. The installer
takes it from the kit — the domain, else the tailnet node, else localhost — and
asks you to type the new address before a run moves it; see
[Network and access](Network-and-access).

## What to do next

The installer puts on the "contour → group → project" map what it was told: a
contour for every account it serves, a first group and its projects. The rest
is done after signing in, on the Profiles tab of the phone or from Projects in
the sessions section at a desk; with no contour at all the projects screen is
empty. A contour is taken from an account the machine already has — the screen
lists the accounts the map has no contour for; only a machine with no contour
router takes one typed by hand, with its paths. A project's sessions live on the
stream or in the console, as its launch parameters say — the installer writes
the answer to "How are sessions kept?" into the contours it makes. See
[The map](The-map).

`./install.sh check` walks the chain the panel works through, a line a link, and
`./install.sh check --session` opens a test session through the executor and
closes it.

## What cannot be checked with a command

1. the containers screen: the row of figures and the list;
2. the sessions screen: the live sessions of this machine;
3. opening a session from the panel and seeing it in the list, and the window on
   the desktop;
4. sending a message and seeing it in the feed;
5. asking a session in the console a question through `AskUserQuestion` and
   seeing the card on the phone — the only check of the question hook;
6. the 5-hour and weekly limits of the account on the sessions screen: the
   executor's probe writes them shortly after its start, and the status line
   keeps them fresh while a terminal of the account is open.
