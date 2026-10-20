# Usage: where the tokens went

The numbers are not asked of an API. The panel reads the transcripts on the host
and sums them, which is why collection happens **on demand and one round at a
time**: the parsing runs into the processor of the machine being watched. The
screen says when it last ran and lets you ask for another round.

## How a round works

The service asks the collector what lies on disk, compares that with its own
scan points and orders the parsing of only what is new. A file that grew is read
on from where the last round stopped; a file that was rewritten is read whole
again. The estimate on the screen is the files and the bytes still ahead, per
contour.

## In a hand

The page opens from the Usage tile of the host menu, or from the tokens under
the composer of a conversation. It reads top down: a contour, a period and a
project narrow everything under them; then the three totals — in, out and what
the answers came to, with the share the subagents took of each; then one chart
by hour or by day; then projects and the busiest conversations. A conversation
opens into its own feed from that list.

## At a desk

The same numbers stand on the home screen: today, with its cache efficiency,
beside the graph of the sessions, and under one switch of the period four tiles
— by hour, top projects, models and subagents, tools. A click opens the
breakdown behind one. It opens on projects, or on conversations where the way in was a column of
the chart, and drills down to the conversations and, for what belongs to no
project, to the directories underneath.

A directory that is on no map is not hidden; it is counted apart, as **outside
the map**, and that row stands even at zero so the parts add up to the whole.

Two of the cuts answer questions the rest cannot. **Models and subagents**
separates what the main conversation spent from what it handed out, so an
expensive model reached for by a subagent shows up as that and not as the
session. **Tools** counts calls and the errors among them, which is where a loop
shows itself long before the bill does.

## How a session finds its place on the map

A session is placed by the **directory it works in**, matched against the paths
of the map: the longest project path wins, then the more specific contour
prefix. It is not placed by the name of its account. A session in a git
worktree kept beside its repository counts toward the project of the main
checkout: the collector notes which repository a worktree belongs to while the
disk can still tell, since a worktree is on no map and may be gone by the time
anyone asks.

That distinction matters on a machine with several accounts. The contour a
record carries is the name the machine gives the account — the directory of its
configuration, as the wrapper registry spells it — while a contour of the map
carries the name a person typed into the panel. The two are the same word only
by chance.

A group is keyed by its id rather than by its name, because two contours may
each have a group called `Common`, and they are two groups.

## Where the numbers are kept

`usage_sessions` holds one row per conversation — contour, directory, branch,
version, when it started and ended. `usage_1h`, `usage_events_1h` and
`usage_tools_1h` hold the hours: tokens by model and agent, the events of a
session, the calls of every tool. `usage_scan` remembers how far each transcript
has been read. See [Database](Database).
