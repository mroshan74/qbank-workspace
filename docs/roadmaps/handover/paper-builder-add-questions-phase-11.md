# Handover: Paper Builder and Add questions rework, round 3, Phase 11

Written 2026-12-23, when round 3 was planned. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D55, Phases 11 to 15).

## Where things stand

- Rounds 1 and 2 (Phases 0 to 10) are complete and merged into the trunks. Nothing is pushed.
- The owner's issues after the merge were investigated, and the owner answered the picks in the picker, all as recommended:
  - **D47:** an empty draft, or any total up to 100.
  - **D48:** the blueprint scales over the offered subjects. 7th Level came to 96 because its papers ask Economics and Social Welfare, which the taxonomy does not offer at 7th Level.
  - **D49:** the bank's picks and a draw keep their own state, shown by one Preview.
  - **D50:** a draw is topped up after Skip nearly the same, which explains the "4 of 5".
- D51 to D55 are the owner's other notes: one Preview with no drag, no "4 options", the subject or topic by the filters, the status bar's keyboard toggling the hints, and the preview line gone with Fold all added.
- No boards for round 3.
- The round 3 plan is written in the roadmap, the admin's `docs/features/README.md` and the root `CLAUDE.md`. These edits are uncommitted until the owner's word.

## The prompt for the next session

```
Paper Builder and Add questions rework, round 3, Phase 11 (qbank-api): an empty draft, and every blueprint at 100.

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D47 to D55, Phase 11)
- qbank-api/CLAUDE.md, decision 0100 (qbank-api/doc/decisions/0100-custom-paper-question-limits.md), and the Paper lifecycle contract in INTEGRATION.md

Where things stand:
- Rounds 1 and 2 are merged into the trunks, and round 3 is planned (D47 to D55). Nothing is pushed.
- Cut the branch paper-builder-round3-2026-12 from the trunks in qbank-api, qbank-admin and the root, each in its own folder (no worktrees).
- Another session's uncommitted QFoundry credit files sit in qbank-api's folder (doc/README.md, doc/roadmaps/qfoundry-credit.md) and in the root, with other handovers. Never stage them.

What to do, Phase 11 only:
- Open with a short brief, with any new decision in the picker, recommended first.
- D47: decision 0100 amended. `generate` takes no selections (an empty custom draft) or any total up to 100, and a short draw still makes the paper. Publishing at 10 and the 100 limit at every status are unchanged (src/common/paper-lifecycle.ts). The contract in INTEGRATION.md and decision 0040's amendment say so.
- D48: GET /exam-papers/blueprint scales only the subjects the level's active taxonomy offers (applicableLevels), so every level adds up to 100. 7th Level drops Economics (S3) and Social Welfare (S12).
- Update probe:paper-limits to cover an empty draft, 5 made, 101 refused, 9 not published, and every level's blueprint at 100 with only offered subjects.
- Run probe:paper-limits, probe:paper-builder-medium and check:isolation on a branch API over a fresh copy of the stack's database: bash scratchpads/paper-builder-add-questions/tools/run-branch-api.sh on port 5055, over qbank_pbm. Copy the database with mongodump | mongorestore inside qbank-local-mongo-1. The medium probe needs JWT_SECRET from the stack's api container.
- Docs: doc/02-modules.md, decision 0100, the API's CLAUDE.md, the roadmap's boxes and status, and the root CLAUDE.md pointer.
- Commit on the owner's word only, staging by name. Then rebuild the stack's api from the branch. Nothing is pushed.
- End with a summary and the Phase 12 handover in docs/roadmaps/handover/, with its prompt in the reply.
```
