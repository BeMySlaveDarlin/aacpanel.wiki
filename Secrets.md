# Secrets

A session that needs a credential — a token, a password, the env file of a
database — asks the person for it through the panel instead of the
conversation. Typed into the conversation, the value would settle in the
transcript, in the feed and in whatever the phone keeps of the feed. Through
the panel it goes into a file on the host, and the session gets only the path.

The session asks with the panel's [`secret_ask`](Panel-tools) tool. It gives a
name for the file, a title, and the notepad to start from: `KEY=` lines with
the values left empty and a comment on where each one is found. The answer
comes **later, as an ordinary message** — whenever the person saves the
notepad. Nothing waits for it in the session.

## What it is on the screen

The ask stands as a card in the feed of the session, and the phone gets a push
unless that session is already open on it. **Fill in** opens a sheet:

- the path the file will be saved to, and a warning when a secret of that name
  is already there — saving replaces it, which is how a token is rotated;
- the notepad, prefilled with what the session prepared, with spelling,
  autocorrection and autofill off;
- **Hide** draws the text as dots, for a screen someone else can see;
- **Save** sends it, and a toast names the file.

The text lives on the sheet until it closes. It is never kept as a draft or in
the storage of the browser, and closing the sheet drops it: the next opening
starts from the session's notepad again.

Settings lists the saved secrets — name, size, when it was saved — and removes
one after a confirmation. The text itself is never shown there.

## Where it lands

`~/.local/state/aacpanel/secrets/<name>` (`$XDG_STATE_HOME` moves it), readable
by the owner alone (0600, in a directory of 0700). A name is 1 to 64 characters
of `a-z`, `0-9`, `.`, `_` and `-`, starting with a letter or a digit. A file
stays until it is removed in Settings.

The session is told the path, the number of lines, the names of the keys and
which of them were left empty — never a value — and how to use the file:
`--env-file`, `< file`, `cp`, `source`, `--password-stdin`.

## What keeps the value out

- The text travels once, in the body of the `secret.put` action. The
  [journal](Journal) keeps the name and the length; no log, audit line, push,
  database table or answer of the panel carries a byte of it.
- The panel's reader of files refuses the directory of secrets, even for a
  session running in the home directory: the message names the path, the feed
  makes a path a link, and the phone would keep what the link opened.

**What it does not stop.** The session runs as the owner and can read the file.
The tool tells the model to use it by its path and never to read or print it,
since whatever it reads goes into the transcript — and that rule is all there
is. Output of commands can leak a value too: a database URL in an error, a
shell with tracing on, `env`.

**The way in matters.** On the main address TLS ends at the reverse proxy in
front of the panel, and the text passes through it in the clear. Fill the most
valuable secrets in over the local network or tailscale, where TLS ends at the
panel itself — see [Network and access](Network-and-access).

**The phone's keyboard** may learn what is typed into a text area. Pasting from
a password manager avoids that.
