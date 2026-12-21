# Handover: PDF extractor review, round 6, after Phases 6 and 7

Phase 6 (the walk and the measure) was done on 2026-12-21 on the branch `pdf-review-round-6-2026-12`, with no change to the page. The parity list was walked in the List and in Focus as the superadmin and a vendor admin, on an ordinary and a compare import, with the `pdf-question-import` flag off and on: 171 of 171 (`scratchpads/pdf-review-round-6/tools/phase6-walk.mjs`). Phase 0's figures were taken again (`phase6-measure.mjs`; the table is in the roadmap's Phase 6), and every check passed: `check:copy`, `check:drift`, lint, the admin's build, the API's build, and `pdf:probe` 5,400 of 5,400. One box is still open: the owner's timed pass. Phase 7 (the owner's notes after Phase 6, R6-P22 to R6-P29) followed on 2026-12-21: a stem with a table split with its table a row at a time, B switching Bank and Print, the keys on the buttons switched off and on, Lines | Diff at 32 px, a lens over the print, and Read by, the page and the count each said once; `phase7-walk.mjs` 70 of 70 and the parity walk again 171 of 171. Phase 7b followed the same day (a table's words picked one by one in Diff, the prompt on the status bar and in the header, Details only where it holds something; `qbank-admin` 51837f88). The timed pass now measures Focus with both in it. Q60 on 233/2023 is the owner's Keep: a walk that uses it must leave it kept.

The prompt to paste into the next session:

```
Close round 6 of the PDF extractor review (a faster review page): read back the owner's timed pass. The round is merged into the trunks (2026-12-21).

Read first: qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md, its status header and Phase 6 (the figures table and the open box).

Where things stand.
- Phases 0 to 7b are committed and merged into `master` (qbank-admin, qbank-api) and `main` (the root) on 2026-12-21, fast-forwards; the branch pdf-review-round-6-2026-12 is deleted. Phase 7c followed on its own branch, also merged (the review's figures in Pipelines' figure strip; `qbank-admin` 66cd873f). Nothing is pushed.
- The timed pass: the List as it was (master) is served from an export in scratchpads/pdf-review-round-6/before-app/ at http://127.0.0.1:5197 (`node_modules/.bin/vite preview --config vite.before.config.js` there; /api proxied to the stack), Focus on the stack at http://127.0.0.1:8080. The paper is 085/2026 (6b283ae1307edd18e4cf28dd). Each accept's time is on the item (`reviewedAt`), so the pass can be read from GET /api/pdf-imports/<id>/items: the seconds between consecutive decisions, the List's set against Focus's.
- Someone may be reviewing on the stack: a walk's clean-up touches only the questions the walk itself decided (phase6-walk.mjs does; phase3-walk.mjs and phase5-walk.mjs still sweep every changed question, so do not run them while anyone is reviewing).

What to do.
- Read back the owner's timed pass: the median and total seconds a question in each view, and how many were edited, rejected or deleted in each. Put them under the roadmap's Phase 6 figures, tick its box, and say whether the exit is met.
- Stop the preview server on 5197 when the owner is done with it.
- Commit only on the owner's word, staging the files by name, one commit a repo. Any fix after the timed pass goes on a new branch cut from the trunks.
```
