# Handover: PDF extractor review, round 6, after Phase 1

Phase 1 (each field's box on a new import's questions, `qbank-api`, decision 0097) was built on 2026-12-21 on the branch `pdf-review-round-6-2026-12`, its free checks passed, the stack's api was rebuilt from the branch, and it was committed on the owner's word (`qbank-api` e3b23e8, with the roadmap in `qbank-admin` and the pointer here).

The prompt to paste into the next session:

```
Do Phase 2 of the PDF extractor review's round 6 (a faster review page), and only Phase 2.

Read these first; the repo files are the authority:
- The roadmap, qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md: the status header, the decisions R6-1 to R6-4, the picks R6-P1 to R6-P21 with the owner's answers, the parity list (its "In List" column is this phase's), Phase 1's note on what the check found, and Phase 2 with its exit.
- Board U on the canvas, the Round 6 row of https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f (U is this phase's; V, W and Y show where the shared pieces go next). The board sources are in the root's ignored scratchpads/pdf-review-round-6/ (node build.mjs U, node preview.mjs U [state=value]).
- qbank-admin/CLAUDE.md, DESIGN.md §6.13, docs/arch/11-shared-atoms-manifest.md (before making any component), docs/arch/12-user-facing-copy.md, and docs/features/pdf-extractor.md.
- The review page today: qbank-admin/src/pages/review/ (the PDF drafts paper page), ImportReviewCard, CompareCard, CardFooter, CompareFooter, CardHeader, CompareTable, and the hooks useItemEdits, useCropBlob, useCompareChoices, useReviewAddress, useRemovedItems. Pipelines' shared filter bar for Show and Sort.
- The API side Phase 1 added: decision qbank-api/doc/decisions/0097-field-boxes-on-the-picture.md and Round 6 in the "PDF import contract" of the root's INTEGRATION.md.

Where things stand.
- Branch pdf-review-round-6-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 and 1 are done. Nothing is pushed, and nothing is to be pushed.
- An item now carries geometry.fields: [{ kind, index?, page, rect: { x1, y1, x2, y2 } }] in PDF points, y up, in the same space as geometry.parts. kind is stem, statement, after (the line after the statements) or option; index is a statement's place (0 first) or an option's (0 is A). A field over two pages has a box on each. All or none: absent on a question with a doubtful box (1.4% of the 54 papers), after a hand crop, and on every import made before Phase 1, and absent means the whole picture, never an error.
- Placing a field on the crop needs nothing more: a crop is its parts stacked top to bottom at 2 px a point, so x = (rect.x1 - part.rect.x1) * 2 and y = (the heights of the earlier parts + part.rect.y2 - rect.y2) * 2, each part's height (y2 - y1) * 2 rounded up. scratchpads/pdf-review-round-6/tools/phase1-stack-check.mjs draws them this way.
- A two-part picture's second part can hold a strip that belongs to no field (page furniture, a deletion stamp, the next question's top). Row by row leaves it out; Whole picture shows it.
- pdfImportFieldKind is not on /api/config and the admin keeps no mirror of it: compare kind against plain strings inside the one helper that places fields.
- The stack is at http://127.0.0.1:8080 (use 127.0.0.1, not localhost; superadmin / ChangeMe123!). Its imports (062/2026 6b25859fc1215d60cc9e1392, ordinary, 100 waiting; 233/2023 6b2780fe8c10a352b75e05cb, compare, 37 differ) were all made before Phase 1, so none has boxes. Before building, ask the owner in the picker how to get an import with boxes to walk: (a) upload a paper as a new import and read it with the model (about $0.20 on Terra, the owner's yes needed), or (b) a scratch script that runs the API's fieldBoxes over 062/2026's stored PDF and writes geometry.fields onto that import's items in the stack's own database (local data only, never a product migration; free). Recommend (b).

What Phase 2 builds (qbank-admin only; no API change).
- The page's head as one line of figures; Show and Sort behind the filter button (the shared filter bar Pipelines uses); the control row otherwise unchanged in function.
- The shared pieces, built once here for both views: the picture slice and the whole picture with a field marked (from geometry.parts and geometry.fields), the row-by-row question, the compare block, Details, the action group.
- ImportReviewCard, CompareCard, CardFooter, CompareFooter, CardHeader and CompareTable reworked to board U; the print beside the draft at 1440 and wider, above it at three quarters of today's size below that (R6-P11).
- Nothing removed: every List row of the parity list still works.

Checks: pnpm check:copy, lint and build in qbank-admin; check:drift against http://127.0.0.1:8080/api/config; a Playwright walk at 1280, 1440 and 1920, Light and Black, on an ordinary and a compare import, as the superadmin and a vendor admin with question:import, ticking each List row of the parity list.

Docs in the same change: docs/features/pdf-extractor.md, docs/arch/11-shared-atoms-manifest.md for anything shared beyond the page, and the roadmap's Phase 2 boxes and status header (and the root CLAUDE.md's round 6 line).

Then rebuild the stack's web and show me the result, before anything is committed.
- cd qbank-deploy && ./scripts/local.sh up -d --build --no-deps web  (through local.sh, and --no-deps so the api keeps its settings).
- Show me screenshots of the list at 1280, 1440 and 1920 in Light and Black, an ordinary card with boxes, one without boxes (whole picture), and a compare card.

Finish by reporting what was built and what the checks said, and write the handover prompt for Phase 3 into the root's docs/roadmaps/handover/ and into your reply. Then stop: do not start Phase 3. Commit only when I say so, staging the phase's files by name (never git add -A), one commit a repo. I will look at the stack and confirm before the next phase, which runs in a new session.
```
