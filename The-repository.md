# The repository of a project

The code a session is writing, read from the conversation that writes it. The
button sits in the head of a run, to the left of the pair that says what a
session is watched with: the code of a project belongs next to its terminal and
its feed, not on a screen that has to be found.

It opens as a page and is walked as a stack — the run, its changes, one file —
and left one step at a time.

## What is on it

**Changes** is the run of what this branch did: every file it touched, in one
list. A file unfolds into its diff where it stands, and opens whole with a tap.

**Files** is the working tree, one directory at a time. What git does not know
about yet is there too — a new file is the most interesting thing in a review,
and a tree that hides it lies.

**A file** is read in windows of two hundred lines, with the next one a tap away
rather than a scroll that never ends. It is shown as a file, as its diff, or
with the commit that last wrote each line beside it.

On a phone it is a page at a time — the run, then one file. At a desk the same
pieces stand side by side: the code in the middle, the directory in a panel
beside it, and the open files as tabs above.

## A line leads to its conversation

A session leaves its own name in a trailer of the commits it writes
(`Claude-Session:`), and that name is the address of the conversation. So the
commit beside a line opens the conversation it was written in. A commit without
the trailer was written by hand, and no conversation is guessed for it; a line
nobody has committed yet is marked as the working tree's.

## Notes on lines

A branch is reviewed by writing notes on its lines, and the session is handed
them. The notes are kept by the panel while they are being written, the way the
answers of a brief are — a reload, a locked phone, a move from the sofa to the
desk, and what was written is still there. When the reading is sent, it goes out
as a file on a shelf of the host, and the session is told its path through its
composer: a session finds a path, not a wall of quotes.

Every note carries the text of its line. A branch moves while it is being read,
so a number alone stops meaning anything the moment somebody commits above it:
the text identifies the line, the number says where to look first, and three
lines is as far as it looks. Further than that is different code wearing the
same words, and such a note is set apart as outdated rather than dropped onto a
stranger.

## What the screen tells you

**Which base the branch is measured against**, and it is written in the head
rather than assumed. Git keeps no record of what a branch was created from, so
the panel names what it took: the project's own setting, then the upstream of
the branch, then the reflog, then the trunk. It can be changed for one reading
from the screen, or for good in the card of the project, where it is a setting
like any other.

**What is already in a commit and what is not.** Every hunk carries the mark,
because a review answers for the two differently, and a file that is both in a
commit and changed again since is marked as not yet committed — that is the half
still unanswered for.

**Where it stopped.** A window past a ceiling says so, with the numbers: "16 of
47 lines", "the next 200". Nothing is cut quietly.

**That the repository moved.** A session keeps writing while a person reads, and
a window read from the new state under a list from the old one would be a diff
nobody can trust. The screen says the reading is stale and asks for the list
again.

## What it does not do

It does not write to the project. Nothing on this screen changes a file, stages
anything or touches a branch: the panel reads a repository, and the session that
owns it is the one that writes. The one thing it writes at all is the file of a
reading, on the host's shelf, never in the project.

## Without git

A directory that is not a repository is a state of the screen, not a failure — a
project can be a shelf of notes or a stand. Its tree, its files and a search by
name are read off the disk. What belongs to a branch — the changes, a diff, the
base, a commit, the notes — is left out rather than drawn empty. A search walks
the disk breadth first under a ceiling of names and of seconds, skips the
directories tools fill, and says when it stopped short.

## Where the work happens

Git runs in the collector on the host, because reading a repository is reading
and the service has no rights there at all. What comes back is raw; the service
cuts a diff into hunks and colours it, and colour crosses the wire as a run
length and a class number rather than as html — the same file as html is six to
ten times its own size.

See [Architecture](Architecture) for the split the panel keeps between the two.
