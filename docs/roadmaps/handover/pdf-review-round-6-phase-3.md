# Handover: PDF extractor review, round 6, after Phase 2

Phase 2 (the List view after board U, `qbank-admin`) was built on 2026-12-21 on the branch `pdf-review-round-6-2026-12` and walked 67 of 67 on the stack's rebuilt `web`. It was committed on the owner's word (`qbank-admin` 35ab1262, with the pointer and this handover in the root).

The prompt to paste into the next session:

```
Do Phase 3 of the PDF extractor review's round 6 (a faster review page), and only Phase 3.

Read these first; the repo files are the authority:
- The roadmap, qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md: the status header, the decisions R6-1 to R6-4, the picks R6-P1 to R6-P21 with the owner's answers (P1, P2, P3, P4, P6, P12, P13, P15 and the Word-style window P17 to P21 matter most here), the parity list (its "In Focus" column), Phase 2's notes, and Phase 3 with its exit.
- Boards V, ZA and ZB on the canvas, the Round 6 row of https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f (ZB is the window as built: the blue title bar, the ribbon, the status bar; V is everything under the bars; ZA the widths). Board sources in the root's ignored scratchpads/pdf-review-round-6/ (node build.mjs <Board>, node preview.mjs <Board> [state=value]).
- qbank-admin/CLAUDE.md, DESIGN.md §6.13, docs/arch/11-shared-atoms-manifest.md, docs/arch/12-user-facing-copy.md, docs/arch/03-routing-auth.md, docs/arch/08-layout-navigation.md, docs/features/pdf-extractor.md (its round 6 paragraph).
- What Phase 2 built for both views, in qbank-admin/src/pages/review/pdf/import-review/components/: print/helpers/printFields.js (cropFrame, fieldBoxes, bandsOf, printRows, compareRowBands), print/PrintSlice.jsx, print/RowByRow.jsx, print/PrintBeside.jsx, print/hooks/usePrintBeside.js; import-review-card/components/CropImage.jsx (takes marks for the whole picture with a field marked), CardDetails.jsx with hooks/useCardDetails.js, CardActions.jsx and CompareActions.jsx (the decisions, kept out of the footers for Focus's bar), CompareBlocks.jsx; and the page's hooks useImportReview, useReviewAddress, useRemovedItems, useItemEdits, useCropBlob.
- The paper editor's window pieces to reuse before writing new ones: qbank-admin/src/pages/question-paper-editor/ sections/top-bar/components/TitleBar.jsx, Ribbon.jsx, RibbonGroup.jsx, sections/StatusBar.jsx, word-theme.css; and how its route sits outside the app's layout.

Where things stand.
- Branch pdf-review-round-6-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 to 2 are done. Nothing is pushed, and nothing is to be pushed.
- The stack is at http://127.0.0.1:8080 (use 127.0.0.1, not localhost; superadmin / ChangeMe123!). Imports to walk on: 085/2026 "VFA (round 6 walk)", 6b283ae1307edd18e4cf28dd, read for Phase 2 with field boxes on 96 of 100 (97 pending; Q19, Q27, Q85, Q99 without boxes); 120/2025, 6b18048ae56743d73d35de4c, 21 pending with no answer marked; 233/2023, 6b2780fe8c10a352b75e05cb, compare, made before Phase 1 so without boxes (Phase 4's).
- The vendor fixtures' passwords on the stack no longer sign in; scratchpads/pdf-review-round-6/tools/phase2-walk.mjs makes a vendor admin over the API for the walk and removes it at the end. Reuse that, and its screenshot twin phase2-shots.mjs (BASE=http://127.0.0.1:8080 ROUTE=0 for the stack's own web; default BASE is a dev server on 5199 with its localhost:5000 calls routed to the stack). The admin's Black is psc-admin-preferences with version 7.
- In Phase 2 a row-by-row card's option rows follow the print, and the layout toggle sets what Accept saves (the owner's pick, 2026-12-21); keep that in Focus.

What Phase 3 builds (qbank-admin only; no API change), as the roadmap lists it.
- The List | Focus switch (the view kept in the browser, R6-P12: the one used last, List the first time; the view and the open question in the address through useReviewAddress); the window outside the app's layout, as the paper editor's and the note editor's routes are.
- The window in the paper editor's Word style (board ZB): the blue title bar (Back to PDF drafts, the paper, its status, Go to, the keys), the ribbon (the segments, Show, Sort, List | Focus, how the print is drawn, Open the paper; it scrolls sideways at 1280) and the status bar with the figures. Word blue kept to this window; in Black the title bar stays blue and the rest follows the app's Black.
- The rail from the items already loaded, following the segment, Show and Sort; the dots where a flag waits.
- Row by row and Whole picture (with Fit, 100% and zoom) on Phase 2's pieces; Details; the flag line.
- The bar on the page's existing handlers (CardActions); a decision opens the next question (R6-P3); useRemovedItems keeps its rule.
- Keys through useHotkeys, off while typing and in dialogs; the ? list (R6-P13).
- Ordinary questions only: compare questions are Phase 4, Skipped, Failed and the decided segments in Focus are Phase 5.

Checks: pnpm check:copy, lint, build and check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config) in qbank-admin; a walk at 1280, 1440 and 1920, Light and Black, that decides twenty pending questions in Focus from the keyboard alone (the exit) and shows the List view unchanged from Phase 2 (rerun phase2-walk.mjs). Decide only on the walk's own import and put every decision back (Undo, Back to pending), as Phase 2's walk does.

Docs in the same change: docs/features/pdf-extractor.md, docs/arch/03-routing-auth.md, docs/arch/08-layout-navigation.md, docs/arch/11-shared-atoms-manifest.md for anything shared beyond the page, and the roadmap's Phase 3 boxes and status header (and the root CLAUDE.md's round 6 line).

Then rebuild the stack's web and show me the result, before anything is committed.
- cd qbank-deploy && ./scripts/local.sh up -d --build --no-deps web  (through local.sh, and --no-deps so the api keeps its settings).
- Show me screenshots of the Focus window at 1280, 1440 and 1920 in Light and Black: an ordinary question row by row, one without boxes on the whole picture, the ? list of keys, and the List view still as Phase 2 left it.

Finish by reporting what was built and what the checks said, and write the handover prompt for Phase 4 into the root's docs/roadmaps/handover/ and into your reply. Then stop: do not start Phase 4. Commit only when I say so, staging the phase's files by name (never git add -A), one commit a repo. I will look at the stack and confirm before the next phase, which runs in a new session.
```
