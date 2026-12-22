# System card: data-governance-stewardship-kit

| | |
|---|---|
| Type | Critical data elements with owners, quality rules as code and adoption stages |
| Model | The code is deterministic, has no dependencies, makes no model or network call and runs offline. The optional Claude skill `agent/owner-nudge` drafts a steward's follow-up note to a data owner. |
| Stage | Prototype on synthetic data; [OPERATIONS.md](OPERATIONS.md) is a sample operating model |

## Intended use

Show data owners the quality of the data elements they are accountable for, and help stewards follow
up.

## Out of scope

- Fixing data in source systems
- Master data management, lineage and retention
- Escalating or contacting anyone

## Data

Synthetic snapshots with reserved example values. Rules return the ids of failing records, never
their values.

## How it can fail

- **A rule measures the wrong thing.** A green score proves the rule passed, not that the data is
  right. Owners approve definitions.
- **A personal detail reaches a note.** Emails and values are checked; a person's name is not
  something the checker can detect.
- **A score is used to judge people.** Notes are written to be blame-free, and owners are roles.

## Evaluation

21 unit tests, a configuration check and a reproducible example, in CI. Note: 9 of 9 must-pass
cases, model-run with Claude.

## Human oversight

The steward reviews, edits and sends each note. The owner decides on the fix.

## Running without a commercial API

The code never needs one. The skill's instructions are plain text and can be given to a local
open-weight model, but they have been evaluated with Claude only: run the ten cases in
`evals/EVALS.md` on the model you choose, and screen its output with `evals/check_note.py`, before
relying on it.
