# Handover: Paper Builder and Add questions rework, Phase 6 (round 2's boards)

Written 2026-12-22, when round 2 was planned. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (D31 to D36, Phases 6 to 10).

## Where things stand

Phases 0 to 5 are committed on the branch `paper-builder-add-questions-2026-12`:
- Phase 4 is admin `706bcb04` and root `ae6847a`.
- Phase 5 is admin `86f9fcab` and root `28b7a91`.

After Phase 5's walk the owner listed issues, and round 2 was planned from them. The four picks were all as recommended:

- **D31:** a paper holds at most 100 questions, everywhere, and the API enforces it.
- **D32:** New paper needs at least 10 questions to create a paper, and every paper needs 10 to publish. An original's draft still starts empty.
- **D33:** New paper's rows lose "of N". A row asking more than the bank holds gets a red line, and its number is rounded down to a ten.
- **D34:** New paper becomes three steps: Details, Subjects, Review.
- **D35:** Fill from the blueprint, for anyone who makes papers, through a new read-only route.
- **D36:** the Add questions window is redrawn in the editor's Word style, with a fixed filter rail, one question card, and Malayalam drawn larger.

The merge moves to Phase 10. Nothing is pushed.

## The prompt for the next session

```
Paper Builder and Add questions rework, Phase 6: round 2's boards (no repo code).

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D1 to D36, and Phase 6), qbank-admin/CLAUDE.md, and qbank-admin/DESIGN.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
  - Phases 0 to 5 are committed. Round 2 (D31 to D36) is planned in the roadmap.
  - Nothing is pushed. The stack's api and web are built from the branch.
- The canvas is https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP (boards A to G). The tooling is in scratchpads/paper-builder-add-questions/:
  - build.mjs and preview.mjs;
  - tools/measure.mjs for live measurements;
  - research.md.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with two other handovers there. Never stage them.

What to do.
- Phase 6 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first.
- Measure the built paper editor beside the built Add questions window: the ribbon, the inspector rail, the panes, the type, and the Malayalam size. The boards must match the editor as built.
- Add new pages to the canvas:
  - H: New paper's three steps (Details; Subjects with the red line, the total out of 100 and Fill from the blueprint; Review);
  - I: the window in the Word style, with Find's filters as a fixed property rail;
  - J: one question card, folded and whole, with Malayalam larger, in Find, Review and Preview;
  - K: the 100 limit (the room left, a pick or a rule past it, the editor's own refusal).
- Take rounds with the owner until the boards are approved. Record the picks in the roadmap's Decisions and tick Phase 6.
- Commit only on the owner's word, staging files by name, one commit per repo.
- End with a summary and the Phase 7 handover (the API: 10 to 100 questions as decision 0100, and the blueprint read), filed in docs/roadmaps/handover/, with its prompt in the reply.
```
