# Database

Postgres in a container of its own, not lodged inside somebody else's: the panel
must not fall together with a neighbouring project's database, and the other way
round. The port is not published outwards — only the service reaches it, and
only over the compose network.

Only the service writes to the database. The executor does not reach it at all.

## What is in it

| Group | Tables |
|---|---|
| **the map** | `profiles`, `profile_groups`, `profile_projects`, `profile_journal` (every change of the map, field by field, with who made it) |
| **history of the machine** | `metrics_host_*`, `metrics_container_*`, `metrics_disk_*`, `metrics_net_*`, `sessions_*` — raw, by minute, by hour |
| **watching** | `rules`, `alerts`, `probes`, `probe_results` |
| **usage** | `usage_sessions`, `usage_1h`, `usage_events_1h`, `usage_tools_1h`, `usage_scan` |
| **people and devices** | `owner`, `devices`, `enroll_codes`, `push_keys`, `push_subscriptions`, `push_state`, `push_prefs` (the choice of pushes, one row for every device) |
| **the panel's own** | `actions` (the journal), `session_views`, `brief_draft` (the answers to a brief while they are typed), `review_draft` (the notes on a branch while they are written), `hosts`, `disk_hidden`, `partition_config`, `rollup_state`, `schema_version` |

## Metrics are partitioned

Raw measurements are written in batches, rollups count the minute and the hour,
retention **detaches a whole partition and drops it** — deleting a file instead
of churning through a table. Retention periods live as a row in the database
(`partition_config`) and are changed with an `UPDATE`, without rebuilding the
image.

A consequence worth knowing when writing tests: a fresh database has the
partitions of today and the days around it, and a test that writes into the past
has to ask for the partitions it needs.

## The schema travels with the service

Migrations live in `deploy/migrations/` and are embedded into the binary with
`go:embed`; they are applied when the image starts, in the order of their
numbers, each in a transaction of its own.

**An applied file is never run again.** `schema_version` keeps the number, the
name and the time of every file a database has run — nothing of its text — and
a start applies the files whose number is not there and compares nothing else.
So a change of schema ships as a new file under a new number: an edit to an
applied file reaches only the databases set up after it, and the two part
without a word.

**A number belongs to one file for good.** A database that has logged a number
never runs another file under it: a start that finds a number logged under
another name than its file's says in the log that the number was reused and the
file will not run. The numbers of removed files are therefore retired and kept
in a list the tests hold (`TestRetiredMigrationNumbersStayRetired`). A logged
number with no file beside it — a file removed from the tree, or a database
newer than the binary — is named in the log and stops nothing.

A number is taken by the creation of a file, not by an intention: two identical
numbers bring down the loading of migrations entirely.

## Two roles

The service works under the **application role**: it has neither DDL nor
`TRUNCATE`, and on the journal table only `INSERT`, `SELECT` and `UPDATE` of the
outcome columns. The journal is kept immutable by triggers, but triggers do not
hold the table owner — it would take them off with a single command. That is why
DDL goes through a second connection under the **schema owner**, and user input
never gets in there.

**Grants are issued by the service at startup, not by a migration.** A migration
is applied once in the life of a database: a role created after the roll-out
would never have got anything. The grant step comes after the migrations, every
time, and brings the role's rights to the set declared in the code.

## Rules and probes are a config, not a seed

The alert rules and the probes the container runs live in
`internal/watchcfg/config.yaml`, built into the binary beside the migrations. At
startup the service brings the database to that file: a record is created or
updated, and one that has lost its entry there is disabled.

Records are matched by a **key**, not by a name. The name is a label on the
screen and is free to change; the key is the identity and outlives every rename,
which is what keeps a rule's alerts attached to it. Nothing outside the file is
deleted either: alerts reference their rule with `ON DELETE CASCADE`, so a rule
that leaves the config is switched off and its history stays.
