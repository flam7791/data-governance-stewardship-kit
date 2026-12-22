# Changelog

## v0.1.1 - 2026-12-22

- **Fixed:** the share of issues acknowledged on time is compared with the 80% target before rounding. 35 of 44 (79.5%) made a domain "Managed".
- A printed figure never rounds onto a limit it did not reach. The example outputs are unchanged.
- System card: intended use, what is out of scope, how it can fail, evaluation and human oversight.
- `aief check --strict` in CI, so the repository is held to the portfolio's engineering standards.
- Repository hygiene, no behaviour change: Dependabot for GitHub Actions; actions/checkout and actions/setup-python at v7, as in the platform repositories; SECURITY.md and CITATION.cff; AGENTS.md for coding agents.

## v0.1.0 - 2026-11-18
- First public version: `dgkit` (CDE register, stewardship model, data-quality rules as code across five DAMA dimensions, weekly scorecards per CDE and per data owner, issue log with acknowledgement SLA, adoption stages, Markdown and JSON reports, config validation, synthetic generator).
- `owner-nudge` Claude skill v0.1.0: drafts a steward-to-owner note from facts.json, IDs never values, DRAFT only.
- 20 unit tests, 10 note eval cases (9 must-pass, all passing, model-run), CI workflow.
