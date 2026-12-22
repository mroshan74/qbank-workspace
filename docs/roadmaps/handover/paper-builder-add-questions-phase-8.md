# Handover: Paper Builder and Add questions rework, Phase 8 (New paper in three steps, board H)

Written 2026-12-22, when Phase 7 was built. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (D31 to D43, and Phase 8).

## What Phase 7 did (qbank-api, decision 0100)

- **The limits are a custom paper's only** (D41, the owner's narrowing at the brief). The rule lives once in `src/common/paper-lifecycle.ts`: `PAPER_MIN_QUESTIONS` 10, `PAPER_MAX_QUESTIONS` 100, `isHeldToQuestionLimits`, and three refusals.
  - `generate`: the total asked must be 10 to 100 before the draw, and a draw that comes back under 10 makes no paper.
  - The editor's save: at most 100.
  - `duplicate`: a source over 100 is refused.
  - Publishing: at least 10.
  - An original exam paper's paths are untouched: the question writer, the PDF extractor, the writer portal and restore. It still publishes with 1 question.
- **`GET /exam-papers/blueprint?examLevel=`:**
  - It reads the stored pattern snapshot's subject block, scaled to 100 by largest remainder (`helpers/paper-blueprint.ts`).
  - It is gated on `custom-paper:create`, with no flag, and answers an empty list when there is no snapshot for the level.
  - At 10th Level it reads 63 papers and 12 subjects, adding up to 100.
- **The checks:**
  - `probe:paper-limits` 34 of 34, `probe:paper-builder-medium` 53 of 53, `check:isolation` 396 of 396.
  - The isolation check's tenant fixture changed: an empty `generate` is now a copy of a published original, and its promotion probe publishes ten questions.
- **The commits.** Phase 7 is committed only on the owner's word. Nothing is pushed.

## The prompt for the next session

```
Paper Builder and Add questions rework, Phase 8 (qbank-admin): New paper in three steps (board H).

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D31 to D43, Phase 8, and board H at https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP#page-round-2)
- qbank-admin/CLAUDE.md
- qbank-api/doc/decisions/0100-custom-paper-question-limits.md
- qbank-admin/docs/features/paper-builder.md

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
- Phases 0 to 7 are done; Phase 7 is the API's 10 to 100 rule for custom papers and GET /exam-papers/blueprint. Nothing is pushed.
- Rebuild the stack's api and web from the branch first (cd qbank-deploy && ./scripts/local.sh up -d --build --no-deps api web).
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with two other handovers there. Never stage them.
- The walk tools are in scratchpads/paper-builder-add-questions/tools/. phase2-walk.mjs walks today's New paper; the new walk replaces it.

What to do.
- Phase 8 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first, before code.
- Build board H as approved:
  - New paper in three steps, Details then Subjects then Review, with a stepper; Back keeps what was typed (D34).
  - Details holds what More options held: the series with its paper code, the date (today or later), the year and checked only. More options goes. Copy an exam paper instead stays at Details' foot.
  - Subjects:
    - Questions in, Malayalam | Any.
    - The rows without "of N". A row past the bank gets the red line and the round-down to a ten (D33).
    - The total out of 100 as a bar. Over 100 or under 10 the bar is red with its line and Next is shut (D31, D32, D41).
    - Fill from the {level} blueprint (D35, D43): GET /exam-papers/blueprint, each row then capped at the bank by POST /exam-papers/pool-counts. The button is hidden when the list is empty.
  - Review: everything once, the subjects in order with the total, and Create, which opens the paper in the editor (D6).
  - Mirror the API's limits in src/lib/paperLifecycle.js: a custom paper publishes at 10, an original at 1. Gate the publish actions through it.
  - Add the blueprint route to API_PATHS with a service function.
- Keep the shared counts hook and row cap (D27); Build from rules keeps its "of N".
- Docs, in the same change:
  - docs/features/paper-builder.md
  - docs/arch/12-user-facing-copy.md
  - docs/arch/01-service-layer.md
  - docs/arch/11-shared-atoms-manifest.md, if an atom changes
  - the roadmap's boxes and status
  - the root CLAUDE.md pointer and qbank-admin/docs/features/README.md
- Walk it on the stack's rebuilt web, as the superadmin, a vendor admin and a customer owner the walk makes and removes, in Light and Black, at 1280, 1440 and 1920:
  - each step;
  - Back keeping the fields;
  - the blueprint filling 100 (with its rows capped);
  - over 100 and under 10 refused;
  - a row past the bank (route the counts to a small number to see it);
  - Create opening the editor with the right medium;
  - a custom paper of 9 not offered Publish, and one of 10 offered it.
  Then re-run phase3a-walk.mjs, phase3b-walk.mjs and phase4-walk.mjs for regressions.
- Run check:copy, check:drift, check:bundle, lint and the build.
- Commit only on the owner's word, staging files by name, one commit per repo. Then rebuild the stack's web.
- End with a summary and the Phase 9 handover (the window in the Word style, boards I to K), filed in docs/roadmaps/handover/, with its prompt in the reply.
```
