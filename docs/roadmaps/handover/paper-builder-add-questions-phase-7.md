# Handover: Paper Builder and Add questions rework, Phase 7 (the API: 10 to 100 questions, and the blueprint read)

Written 2026-12-22, when Phase 6 closed. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (D31 to D40, and Phase 7).

## What Phase 6 did

- **The measurements.** The built paper editor and the built Add questions window were measured side by side on the stack, with `scratchpads/paper-builder-add-questions/tools/measure-r2.mjs` (output in `out/r2/`).
- **The boards.** Boards H to K are on the canvas's new Round 2 page (https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP#page-round-2), built with the board kit's new `src/r2.css` and `src/r2.mjs`:
  - **H:** New paper in three steps, with Fill from the 10th Level blueprint (the stack's snapshot: 63 papers scaled to 100 over 12 subjects).
  - **I:** the window in the editor's Word style, with Sources on the left, a fixed Filters panel or a Picked tab on the right, Rule settings, This draw, and the pager in the status bar.
  - **J:** one question card, with Malayalam at the paper's 16 and 15 px.
  - **K:** the 100 limit, in Find, in the rules and in the editor.
- **The owner's answers.** The boards are approved as drawn (D37), with:
  - **D38:** Malayalam on the cards at the paper's 16 and 15 px.
  - **D39:** Find's picks shown in a Picked tab beside Filters.
  - **D40:** the pager in the status bar.
- **The commits.** The admin roadmap and the root pointer are committed only on the owner's word. Nothing is pushed.

## The prompt for the next session

```
Paper Builder and Add questions rework, Phase 7 (qbank-api): a paper holds 10 to 100 questions (decision 0100), and the blueprint read.

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D31 to D40, and Phase 7)
- qbank-api/CLAUDE.md
- qbank-api/doc/decisions/0040-paper-lifecycle-rules.md
- qbank-api/doc/decisions/0099-paper-builder-medium-and-source.md
- the "Paper lifecycle contract" in the root INTEGRATION.md

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
- Phases 0 to 6 are done. Nothing is pushed. The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with two other handovers there. Never stage them. Decision 0098 is theirs; this one is 0100.

What to do.
- Phase 7 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first, before code.
- Write decision 0100: a paper holds at most 100 questions everywhere (D31); at least 10 to be created by New paper and to be published (D32). An original's draft still starts empty.
- Amend decision 0040's publish rule (1 question becomes 10) and the Paper lifecycle contract in the root INTEGRATION.md.
- Enforce it:
  - generate: the total 10 to 100;
  - the editor document's save: at most 100;
  - exam copy and duplicate: a source over 100 is refused;
  - publish: at least 10;
  - the PDF extractor's Accept and Enter by hand: at most 100 on the paper;
  - a writer's question on an assigned paper: at most 100.
  Find each write path first, and list them in the decision.
- The API's messages are plain copy, with no em dashes. qbank-writer reads the API's refusal; leave a tagged handoff note if its screens need more.
- Add GET /exam-papers/blueprint?examLevel= (D35):
  - each subject's questions a paper at that level, from the stored pattern snapshot's subject block;
  - gated on custom-paper:create, with no feature flag;
  - an empty list when there is no snapshot.
- Add a probe, pnpm probe:paper-limits. Run it and check:isolation on the branch API over a fresh copy of the stack's database (bash scratchpads/paper-builder-add-questions/tools/run-branch-api.sh, port 5055; copy qbank to qbank_pbm with mongodump | mongorestore in the mongo container first). Run probe:paper-builder-medium again.
- Docs: doc/02-modules.md, decision 0100 indexed in doc/README.md, the probe in the API's CLAUDE.md.
- Tick Phase 7's boxes, then update the admin roadmap's status and the root CLAUDE.md pointer.
- Commit only on the owner's word, staging files by name, one commit per repo.
- Then rebuild the stack's api (cd qbank-deploy && ./scripts/local.sh up -d --build --no-deps api).
- End with a summary and the Phase 8 handover (New paper in three steps, board H), filed in docs/roadmaps/handover/, with its prompt in the reply.
```
