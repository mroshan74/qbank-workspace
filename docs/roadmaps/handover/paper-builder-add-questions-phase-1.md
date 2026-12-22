# Handover: Paper Builder's New paper and Add questions, after Phase 0

Phase 0 was done on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`, cut from the trunks in `qbank-admin`, `qbank-api` and the root, each in its own folder, after table-filters merged. The steps:

- **Research.** Comparable products were researched on the web (`scratchpads/paper-builder-add-questions/research.md`).
- **Measuring.** The built screens were measured on the stack (`tools/measure.mjs`).
- **Boards.** Boards A to G went on the design canvas at https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP, and the owner approved them as drawn.
- **Picks.** P1 to P8 were answered in the picker, all as recommended, and recorded as D6 to D13.
- **Roadmap.** The roadmap is `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md`. The feature docs, the two backend-gap notes and the root `CLAUDE.md` point to it.

No app code changed.

The prompt to paste into the next session:

```
Phase 1 of the Paper Builder and Add questions rework: the API side (qbank-api).

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status header, the decisions D1 to D13, Phase 1), then qbank-api/CLAUDE.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phase 0 is done and committed, nothing pushed.
- Design canvas (approved): https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP. Boards A (New paper) and E (Build from rules) show what the API must answer: "of N" per row, a short row in red.
- The facts: questions carry `medium` (en|ml, Malayalam by default, indexed with status). buildQuestionPoolFilter in qbank-api/src/exam-papers/exam-papers.service.ts already applies `medium`. POST /exam-papers/sample-questions takes it (an inline enum). POST /exam-papers/generate does not. questionSourceFilter decides the pool by organization (the vendor kept on its own bank, decision 0044 D5).
- Published split on the stack (2026-12-22): General English 6 ML / 1,244 EN, Malayalam Language 1,063 / 3, IT 284 / 257, most other subjects about 95% Malayalam.

What to do (Phase 1 only, then stop).
- Open with a brief and put any open decision to the owner in the picker (recommended first) before code. The likely one: how D8's 95% split is worked out per request (from the same pool as the draw, or cached) and what happens at the line.
- Build:
  - `medium` on generate.
  - questionMediumSchema in sample-questions.
  - D8's language rule per bucket, with the generation reply saying which buckets kept their own medium, and a decision record.
  - organizationScope on both routes, capped by questionSourceFilter.
  - D7's read-only counts route: per subject, and per topic when asked, in a medium, after D8, over the same pool and scope as the draw; custom-paper:create; not metered.
- Prove it:
  - pnpm probe:paper-builder-medium, covering every case in the roadmap, and nothing changed for a request sending none of the new fields.
  - check:isolation, on a branch API over a copy of the stack's database.
- Docs, in the same change:
  - doc/02-modules.md, fixing its drift on sample-questions' gate and medium.
  - The decision record.
  - Close the two notes in qbank-admin/docs/todos (paper-builder-backend-gaps.md, add-questions-backend-gaps.md).
  - Tick Phase 1's boxes in the roadmap and its status header.
- Commit only on the owner's word, staging files by name, one commit a repo. Rebuild the stack's api from the branch after the commit (qbank-deploy/scripts/local.sh up -d --build api).
- End with a summary and the next handover (Phase 2, the admin's New paper) filed here in docs/roadmaps/handover/.
```
