# AGENTS.md

Instructions for coding agents working in this repository.

## Commands

```bash
PYTHONPATH=src python -m dgkit check-config        # every CDE has an owner, a steward, a definition and a rule
python -m unittest discover -s tests -v
PYTHONPATH=src python -m dgkit generate --out data
PYTHONPATH=src python -m dgkit score --data data --out reports/latest
python evals/check_note.py reports/example/facts.json reports/example/note_bookings.md
python tools/check_limits.py --platform claude-skill agent/owner-nudge
python tools/scrub_check.py .
```

## Invariants nobody may weaken

1. The register comes before the rules: `check-config` fails on any CDE without an owner, a definition or a rule.
2. IDs, never values: rules return failing record IDs only, and no report or note may contain a personal value (CI greps for them).
3. A CDE is as good as its weakest rule; never average rules into a CDE score.
4. A domain reaches Managed only with at least 80% of issues acknowledged within the SLA.
5. The owner-nudge agent drafts; the steward sends. Every number and ID in a note comes from facts.json.
6. No runtime dependencies; synthetic, seeded data only.
