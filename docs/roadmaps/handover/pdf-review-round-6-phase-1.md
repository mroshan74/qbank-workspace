# Handover: PDF extractor review, round 6, after Phase 0

Phase 0 (the research, the two measures, the parity list, five boards and the roadmap) was built on 2026-12-21 on the branch `pdf-review-round-6-2026-12` in `qbank-admin`, `qbank-api` and the root. No repo code changed. The owner approved the boards as drawn and answered the picks R6-P1 to R6-P16, all as recommended, the same day. The owner then asked for the Focus window in the paper editor's Word style and took board ZB as drawn (picks R6-P17 to R6-P21). Phase 0 is committed in `qbank-admin` and the root.

The prompt to paste into the next session:

```
Continue the PDF extractor review's round 6 (a faster review page). Read these first; the repo files are the authority:
- The roadmap, qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md: the status header, the decisions R6-1 to R6-4, "What was measured", the picks table (R6-P1 to R6-P16) with the owner's answers, the Word-style window (board ZB, R6-P17 to R6-P21), the parity list, and Phase 1.
- The boards, the Round 6 row of https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f (U, V, W, Y, ZA, ZB). Their sources, the measures and the pictures are in the root's ignored scratchpads/pdf-review-round-6/ (node build.mjs <Board>, node preview.mjs <Board> [state=value]).
- qbank-api/src/pdf-import/helpers/pdf-layout.ts (OptionCell, RegionPart, buildCells, regionText, analyseLayout) and helpers/pdf-render.ts (how a crop is cut and stacked).

Where things stand.
- Branch pdf-review-round-6-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phase 0 is committed in qbank-admin and the root. Nothing is pushed.
- The field-box measure passed: 5,326 of 5,400 questions (98.6%) get a clean box for the stem, every statement and all four options (scratchpads/pdf-review-round-6/tools/measure.cjs; run it with the API's dist built). Two rules it found: the option's box starts at its label (the parser's cell starts 24 pt to the left), and two rows of cells share one point of height.
- The stack (127.0.0.1:8080, superadmin / ChangeMe123!) holds open imports to walk on: 062/2026 (6b25859fc1215d60cc9e1392, ordinary, 100 pending) and 233/2023 (6b2780fe8c10a352b75e05cb, compare, 37 differ).

Do Phase 1 only (the owner answered yes to R6-P16): keep each field's box on a new import's questions as geometry.fields, in PDF points in the same space as geometry.parts; store them only where every box is clean; clear them on a hand crop; return them on the item. No change to what is parsed, cropped or priced, no model call, no enum. Check with pdf:probe over the 54 papers in C:\00 FILES\PSC_ARCHIVE\NEW_PAPERS\VOCABSPEDIA (5,400 of 5,400, answers and deletions unchanged) and the measure against the stored shape. probe:pdf-import is a paid read: only on the owner's yes. Update doc/02-modules.md, doc/03-data-model.md, a one-screen decision record, the "PDF import contract" in the root's INTEGRATION.md and the API's CLAUDE.md. Tick Phase 1's boxes, report, write the next handover, and stop. Commit only on the owner's word, staging the phase's files by name, then rebuild the stack's api from the branch.
```
