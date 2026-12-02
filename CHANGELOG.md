# Changelog

## Unreleased
- Repository hygiene, no behaviour change: Dependabot for GitHub Actions; actions/checkout and actions/setup-python at v7, as in the platform repositories; SECURITY.md and CITATION.cff; AGENTS.md for coding agents.

## v0.1.0 - 2026-11-18
- First public version: `dgkit` (CDE register, stewardship model, data-quality rules as code across five DAMA dimensions, weekly scorecards per CDE and per data owner, issue log with acknowledgement SLA, adoption stages, Markdown and JSON reports, config validation, synthetic generator).
- `owner-nudge` Claude skill v0.1.0: drafts a steward-to-owner note from facts.json, IDs never values, DRAFT only.
- 20 unit tests, 10 note eval cases (9 must-pass, all passing, model-run), CI workflow.
