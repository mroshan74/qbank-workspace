# Handover: PDF extractor review, round 6, Phase 7 (the owner's notes after Phase 6)

Phase 6 (the walk and the measure) was committed on 2026-12-21 (`qbank-admin` 29af332c, root 4f9dd90). The same day the owner looked at the built pages and sent seven notes. Their findings and the owner's picks, R6-P22 to R6-P29 (all as recommended), are written into the roadmap as Phase 7. The owner's timed pass, Phase 6's open box, is still to come; the close-out prompt for it is `pdf-review-round-6-close.md`.

The prompt to paste into the next session:

```
Do Phase 7 of the PDF extractor review's round 6 (a faster review page), and only Phase 7: the owner's notes after Phase 6.

Read these first; the repo files are the authority:
- The roadmap, qbank-admin/docs/roadmaps/pdf-extractor-review-round-6.md: the status header, Phase 7 (the seven findings, the picks R6-P22 to R6-P29, its boxes and exit), and the parity list.
- qbank-admin/CLAUDE.md, DESIGN.md §6.13, docs/arch/11-shared-atoms-manifest.md, docs/features/pdf-extractor.md (its round 6 paragraphs).
- The code each box names, in qbank-admin/src/pages/review/pdf/import-review/: components/import-review-card/hooks/useCompareChoices.js (`stemHasTable`, `body()`), helpers/compareFields.js (`compareRows`, the stem as one row), components/CompareBlocks.jsx, components/SmallSegmented.jsx and components/CardActions.jsx (`ActionKey`), components/CardDetails.jsx and helpers/itemFlags.js (`readByWord`), components/ReviewFigures.jsx and helpers/reviewFacts.js; focus/helpers/focusKeys.js (FOCUS_KEYS, guardedHotkeys), focus/components/FocusCompare.jsx, FocusBar.jsx, FocusStatusBar.jsx, FocusKeys.jsx, WholePicture.jsx, PrintAside.jsx; components/print/PrintSlice.jsx, PrintBeside.jsx, RowByRow.jsx; hooks/useCardKeys.js.

Where things stand.
- Branch pdf-review-round-6-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 to 6 are committed. Nothing is pushed, and nothing is to be pushed.
- The stack is at http://127.0.0.1:8080 (use 127.0.0.1; superadmin / ChangeMe123!), its web built from the branch with Phase 5 (Phase 6 changed no code). The owner tests on the same imports: before a walk, look at recent reviewedAt on the import, and let a walk's clean-up touch only the questions the walk decided itself (phase6-walk.mjs does; phase3-walk.mjs and phase5-walk.mjs still sweep every changed question).
- Imports: 085/2026 6b283ae1307edd18e4cf28dd (ordinary, boxes; Q1 to Q31 accepted by the owner, Q20 and Q28 skipped); 120/2025 6b18048ae56743d73d35de4c (unmarked, Skipped Q31); 233/2023 6b2780fe8c10a352b75e05cb (compare, no boxes; Q60 kept by the owner, with a stem and table both differing); the second 233/2023 6b27ab690717e18cae637993 (Corrected and Kept). On 233/2023, Correct writes into the bank until Undo: read each corrected question back from the bank.
- The List as it was (master) may still be served at http://127.0.0.1:5197 for the owner's timed pass; leave it alone.
- Tools in scratchpads/pdf-review-round-6/tools/: phase6-walk.mjs (the parity list, both views, two roles, flag off and on), phase6-measure.mjs, feedback-probe.mjs and feedback-probe2.mjs (the findings), phase5-walk.mjs and older. BASE=http://127.0.0.1:8080 ROUTE=0 for the stack's own web.
- Lint has 9 old warnings, none from round 6.

What Phase 7 does: the roadmap's Phase 7 boxes, each as the owner picked it. A fault found outside them is reported, not fixed.

Finish with the stack's web rebuilt from the branch, the roadmap's boxes ticked, a report of what was done and what the checks said, and a handover prompt for what follows. Then stop. Commit only when I say so, staging the phase's files by name (never git add -A), one commit a repo. The merge into the trunks is my word.
```
