# Handover: PDF extractor review, round 6, after Phase 0

Phase 0 (the research, the two measures, the parity list, six boards and the roadmap) was built and committed on 2026-12-21 on the branch `pdf-review-round-6-2026-12` (`qbank-admin` `5fccf2e1`, root `ea26f8c`; `qbank-api` has the branch and no commit yet). No app code changed. The owner approved the boards as drawn, answered the picks R6-P1 to R6-P16 as recommended, then took board ZB (the Focus window in the paper editor's Word style, R6-P17 to R6-P21) as drawn.

**How the round runs (the owner, 2026-12-21):** each phase is its own session. A phase ends with the stack rebuilt from the branch, so the owner can look at the change there, and the next phase starts only after the owner has confirmed it.

The prompt to paste into the next session:

```
Do Phase 1 of the PDF extractor review's round 6 (a faster review page), and only Phase 1.

Read these first; the repo files are the authority:
- The roadmap, qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md: the status header, the decisions R6-1 to R6-4, "What was measured" (the field boxes and the two rules the measure found), the picks R6-P1 to R6-P21 with the owner's answers, and Phase 1 with its exit.
- qbank-api/src/pdf-import/helpers/pdf-layout.ts (OptionCell, RegionPart, buildCells, regionText, analyseLayout) and helpers/pdf-render.ts (how a crop is cut from its boxes and stacked), then where an upload writes an item's geometry and where recrop replaces it in pdf-import.service.ts, toItemResponse, dto/pdf-import.dto.ts and schemas/pdf-import-item/pdf-import-item.schema.ts.
- qbank-api/CLAUDE.md (the PDF import rules) and the "PDF import contract" in the root's INTEGRATION.md.

Where things stand.
- Branch pdf-review-round-6-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phase 0 is committed (qbank-admin 5fccf2e1, root ea26f8c). qbank-api has no commit on the branch yet. Nothing is pushed, and nothing is to be pushed.
- The boards are the Round 6 row of https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f (U, V, W, Y, ZA, ZB). Phase 1 draws nothing; they show what the boxes are for.
- The free measure passed: 5,326 of 5,400 questions (98.6%) get a clean box for the stem, every statement and all four options. Its tools are in the root's ignored scratchpads/pdf-review-round-6/tools/ (measure.cjs over a folder of PDFs, fields.cjs for one paper's crops, slices and boxes; both need the API's dist built). The 54 papers are in C:\00 FILES\PSC_ARCHIVE\NEW_PAPERS\VOCABSPEDIA.
- The stack is at http://127.0.0.1:8080 (use 127.0.0.1, not localhost; superadmin / ChangeMe123!).

What Phase 1 builds (qbank-api only).
- Keep each field's box on a new import's questions as geometry.fields: the stem, each statement, each option, in PDF points in the same space as geometry.parts. The option's box starts at its label (the parser's cell starts 24 pt to its left, to catch a mark), and two rows of cells must not share a point of height. Where the line after the statements can be located, give it a box of its own; where not, it stays in the last statement's box.
- Store the boxes only where every one is clean (the measure's rules), so a question with a doubtful box has none and the admin will show the whole picture. Clear them when a hand crop replaces the parts. Return them on the item.
- No change to what is parsed, cropped or priced. No model call, no prompt change, no enum, no permission, no migration script (the database is rebuilt at major updates; imports made before simply have no boxes).

Checks, all free.
- pnpm run build and lint in qbank-api.
- pdf:probe over the 54 papers: still 5,400 of 5,400 questions, answers and deletions unchanged from before the change.
- The measure against the stored shape: the same 5,326 clean questions, or say exactly what differs and why.
- probe:pdf-import is a paid read (about $0.08): do not run it unless the owner says yes.

Docs in the same change: doc/02-modules.md, doc/03-data-model.md, a one-screen decision record with the next number (index it), the "PDF import contract" in the root's INTEGRATION.md, the API's CLAUDE.md line, and the roadmap's Phase 1 boxes and status header.

Then rebuild the stack and show me the result, before anything is committed.
- cd qbank-deploy && ./scripts/local.sh up -d --build api  (through local.sh, never plain docker compose, so the api keeps its settings).
- On the rebuilt stack, upload one of the 54 papers as a new import and stop at the price step: do not press Start, so nothing is read and nothing is spent. Read its items over HTTP and report how many carry geometry.fields.
- Draw the boxes over five of that import's crops (an ordinary question, a statements question, two-column options, inline options, a question over two pages if the paper has one) and show me the pictures, so I can confirm the boxes sit on their text.
- Read one item of an import made before (062/2026, 6b25859fc1215d60cc9e1392) and confirm it answers as it did, with no boxes.
- Delete the test import afterwards.

Finish by reporting what was built and what the checks said, and write the handover prompt for Phase 2 into the root's docs/roadmaps/handover/ and into your reply. Then stop: do not start Phase 2. Commit only when I say so, staging the phase's files by name (never git add -A), one commit a repo. I will look at the stack and confirm before the next phase, which runs in a new session.
```
