# The journal

Everything the panel did on the host: who, when, from which device, how it
ended. Every action goes into the journal **before** it reaches the executor and
is closed with its outcome afterwards, so an action that never came back is
visible as one that never came back.

## What a row holds

| Field | What it is |
|---|---|
| `ts`, `finished_at`, `duration_ms` | when it was asked for, when it ended, how long it took |
| `device_id`, `device_name` | which device asked; the name survives the device being revoked |
| `kind`, `target` | the action and what it was aimed at — `session.send`, `container.stop` |
| `params` | the structure that was sent, as it was sent |
| `result` | `ok`, `failed`, `timeout` or `rejected` |
| `error`, `detail` | what the host answered |

`rejected` is its own outcome and not a failure: it is the executor refusing an
action it does not know, which is what an install whose executor has not been
rebuilt looks like.

## Why it cannot be rewritten

The application role has `INSERT`, `SELECT` and `UPDATE` of the outcome columns
on this table and nothing else — no `DELETE`, no `TRUNCATE`, no DDL. Triggers
keep the rest of a row immutable. Triggers do not hold against the table owner,
which is why DDL goes through a second connection and user input never gets in
there. See [Database](Database).

## What is not in it

The bytes typed into a [session terminal](Terminal). The panel journals that a
terminal was connected to and nothing of what went through it: passwords get
typed in a terminal.
