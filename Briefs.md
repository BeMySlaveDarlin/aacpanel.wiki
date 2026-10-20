# Briefs

A brief is a long piece a session publishes and a person walks through in the
panel: several questions with what each rests on, the options and what they
cost, and a place to answer. It is for what does not fit a question in the
console — more than four questions, an option that needs a paragraph, facts the
choice depends on — and for a finished piece of reading with no question in it
at all.

The session publishes one with the panel's [`brief_publish`](Panel-tools) tool.
The answers come back to it **later, as an ordinary message** — minutes or hours
later, whenever they are sent. Nothing waits for them in the session.

## What it is on the screen

The shelf lists what is waiting, who asked and how far each one is answered;
on a phone it is in the menu behind the host name. A brief also stands as a card
in the feed of the session that published it, and a chip counts the ones
waiting for an answer — at a desk that is the way in. A new brief raises a push.
A document opens one at a time: a reading column, the sources in their own
margin, a serif for the headings; at a desk the window runs the width of the
screen with the reading column inside. Every question carries its own place to answer — a
pick, several picks, or free text — and the draft saves itself as it is typed.

"What goes" shows the exact text that will be sent, before it is sent.

## The guide for writing one

`brief_publish` called without a document returns the rules of writing a brief:
the panel's own, then the machine's guide — your rules and examples, which hold
where the two differ. The guide is edited in **Settings → Briefs** and kept in
the panel's database; every call reads it afresh, so a change reaches the next
call of any session, claude or codex. Saved empty, it leaves the panel's rules
alone. With the panel out of reach a session gets the panel's rules and a word
that the machine's were not read. On its first start the panel takes the guide
once from `${XDG_CONFIG_HOME:-~/.config}/aacpanel/brief-guide.md`, where that
file exists.

## The rules the panel keeps

- **A brief outlives the conversation that wrote it.** It is kept for a month
  and swept by age and by count, never by whether its session is still alive: a
  sweep on a dead session would take the document out from under the person
  reading it.
- **It belongs to the directory of the session, not of the shell.** The shelf
  asks the registry of live sessions where the session itself works, so a
  document published after a `cd` still lands in the conversation of the
  project the session is working on.
- **The id names the document, not the conversation.** Publishing the same id
  from the same project updates it and keeps the answers already given; from
  another project it is refused rather than overwritten.
- **Ceilings**: 100 questions, 8 options and 16 facts each, 4 MB for the whole
  document. Long text is cut rather than refused; a broken structure is refused
  with the reason.
- **Nothing the session writes is markup.** Inline markdown is turned into nodes
  by the panel; html in a field arrives as the characters that were typed.

## Where a brief lives

On the host, beside the transcripts — one file per brief, never in the database.
The document carries whatever the session was talking about, and that belongs
with the transcripts rather than in the store of a service that faces the
internet. What the database keeps is the part a person typed into it: the picks,
the notes, the mark that it was sent.

## Taking one off the shelf

Three ways: the session removes its own with the `brief_delete` tool, the cross
on the shelf removes one, and so does the button in the open document. A session
removes only the briefs of the directory it works in; a person reading the panel
removes what they are looking at — every brief on the machine is theirs.
