# Handover: Paper Builder and Add questions rework, round 3, Phase 12

Written 2026-12-23, at the end of Phase 11. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D55).

## What Phase 11 did (`qbank-api`)

Decision 0100 was amended with D6 and D7.

- **D6:** `POST /exam-papers/generate` takes no `selections`, which makes an empty draft with no sampling, or any total up to 100.
  - A draw the bank cannot fill still makes its draft, and `generation.shortfall` says how many were missing.
  - `paperSizeRefusal` now refuses only a total over 100.
  - The schema's "Add at least one subject" refine is gone.
  - Publishing at 10 is unchanged (`paperPublishRefusal`).
- **D7:** `GET /exam-papers/blueprint` scales only the subjects the active taxonomy offers at the level, so every level adds up to 100.
  - The work is `offeredFigures` in `helpers/paper-blueprint.ts`, `appliesToLevel`, and `TaxonomyService` through `TaxonomyModule` (a leaf).
  - 7th Level now reads 7 subjects. Economics, Social Welfare, IT and Technical are left out.
- **The probe:** `probe:paper-limits` 43 of 43, `probe:paper-builder-medium` 53 of 53 and `check:isolation` 396 of 396, on the branch API over a fresh `qbank_pbm`.
- **Docs:**
  - decision 0100 (D6, D7), 0040's note, `doc/02-modules.md`, `doc/README.md`'s 0100 line and the API's `CLAUDE.md`;
  - the root `INTEGRATION.md`, `CLAUDE.md` (the lifecycle bullet and the pointer) and the roadmap.
- **Line endings:** `qbank-api` files are mixed LF and CRLF, so edit them with a CRLF-aware helper.
- **Staging:** `doc/README.md` also holds the other session's QFoundry credit row. Stage only the 0100 line, by building the blob from HEAD with `git hash-object -w` and `git update-index --cacheinfo`.

## The prompt for the next session

```
Paper Builder and Add questions rework, round 3, Phase 12 (qbank-admin): New paper makes an empty draft (D47).

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D47 to D55, Phase 12)
- qbank-admin/CLAUDE.md, and the Paper lifecycle contract in INTEGRATION.md (decision 0100's D6)

Where things stand:
- Branch paper-builder-round3-2026-12 in qbank-api, qbank-admin and the root, each in its own folder (no worktrees).
- Phase 11 (the API) is committed: generate takes no selections (an empty draft) or any total up to 100, a short draw still makes its draft, publishing still needs 10, and every level's blueprint adds up to 100 over its offered subjects. Nothing is pushed.
- Another session's uncommitted QFoundry credit files sit in qbank-api's folder and the root, with other handovers. Never stage them.

What to do, Phase 12 only:
- Open with a short brief, with any new decision in the picker, recommended first.
- New paper's Subjects step may have no rows. Review says it is an empty draft that needs 10 questions to be published, and Create makes it (generate with no selections).
- A total of 1 to 9 is allowed, with that plain note in place of the red refusal. Over 100 stays refused.
- Where: useGeneratePaperForm (totalRefusal, validateSubjects), SubjectsStep, ReviewStep, the total bar.
- Fill from the blueprint reaches 100 at every level (7th Level included) as the API answers.
- Keep the shortfall toast for a short draw.
- Docs: docs/features/paper-builder.md, docs/arch/12-user-facing-copy.md, the roadmap's boxes and status, and the root CLAUDE.md pointer.
- Walk on the stack rebuilt from the branch (qbank-deploy: ./scripts/local.sh up -d --build api web), as the superadmin, a vendor admin and a customer owner the walk makes and removes, Light and Black. Check:
  - an empty draft and a paper of 5 made and opened in the editor, with Publish greyed and its reason;
  - 7th Level filled to 100;
  - 101 refused.
  Base it on scratchpads/paper-builder-add-questions/tools/phase8-walk.mjs, then run the phase 8 walk again.
- The admin's lint, build, check:copy, check:drift and check:bundle.
- Commit on the owner's word only, staging by name; rebuild the stack's web from the branch. Nothing is pushed.
- End with a summary and the Phase 13 handover in docs/roadmaps/handover/, with its prompt in the reply.
```
