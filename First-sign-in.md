# First sign-in

**There are no passwords.** A passkey (WebAuthn) is the main door; a long-lived
token is the second one, for exactly the case where a passkey cannot work at
all: a browser hands out a key only over https or on localhost.

## The first device

The enrolment code for the first device is printed by the binary on the machine
itself — there is no other way in:

```bash
docker compose exec aacpanel /aacpanel -enroll
```

The code lives five minutes and works once. Then open the panel at your address,
enrol a passkey (or sign in with the token) — and the second device is already
enrolled with a code from the panel itself.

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
already enrolled, and a value like that is not hidden in the code.

## What to do next

The "contour → group → project" map is set up after signing in, on the
Profiles tab of the phone or from Projects in the sessions section at a desk:
until there is a first contour the projects screen is empty. The contour is taken from an account the machine already has — the
screen lists the accounts the map has no contour for; only a machine with no
contour router takes one typed by hand, with its paths. Then a group and a
project, which lives in the console unless its launch parameters put it in the
feed. See [The map](The-map).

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
