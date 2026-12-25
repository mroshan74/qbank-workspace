# Handover: PDF extractor, round 7, Phase 1 (the build)

Written 2026-12-25, at the end of round 7's Phase 0. Roadmap: `qbank-admin/docs/roadmaps/pdf-extractor-review-round-7.md`. Boards: the PDF extractor canvas's Round 7 page, https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f#page-round-7 (R7-A to R7-E).

## Where things stand

- **Branch:** `pdf-review-round-7-2026-12`, cut from the trunks in `qbank-admin` and the workspace root (each in its own folder, no worktrees). Phase 0's files are on it, uncommitted until the owner's word: the roadmap in `qbank-admin` and this handover in the root.
- **The boards:** drawn, and redrawn after four comments. **Check that the owner approved them before building:** the roadmap's Phase 0 box "The owner approves the redrawn boards" is ticked. If it isn't, ask first.
- **The owner's picks R7-P1 to R7-P7** are in the roadmap's Phase 0:
  - the rail starts closed, then remembered
  - Accept all says what it takes in its tooltip
  - one build phase
  - the bulk moves at the ribbon's right end
  - Show as a dropdown
  - the Answer keys panel holds full-width buttons that open the existing dialogs, with no history inline
  - the status bar's Keys and ? stay as they are
- No API change is needed.

## What to read in the code

- **The pattern to follow:** `src/pages/question-paper-editor/components/EditorSidebarRail.jsx` (the rail) and `components/PanelHeader.jsx` (the panel's 44 px head), with `useSidePanels` and the editor's docks in `QuestionPaperEditor.jsx`.
- **Focus:**
  - `src/pages/review/pdf/import-review/focus/PdfImportFocusPage.jsx`
  - `focus/components/`: `FocusTitleBar` (the ? to replace with Open the paper), `FocusRibbon` (segments, Show and Sort to move out; the bulk moves to the right end), `FocusRail` (the left question list; its head to name the segment and count), `FocusStatusBar`, `FocusKeyCheck` (a key check's bulk moves beside its pager)
- **The answer keys parts to reuse** (answer keys roadmap, Phase 6):
  - `components/ReviewMoreMenu.jsx`, for its conditions (`canAddKey`, `hasKey`, `keyCheck`) and events
  - `components/RemoveKeysDialog.jsx`
  - `helpers/bulkWords.js` (`waitingWords`, `keyCheckBulkWords`), for Accept all's tooltip
  - `helpers/reviewKey.js` and `helpers/keyCheck.js`, for the key's words
  - `useKeyCheckHistory`, for a check's history
- **PDF drafts:** `src/pages/review/pdf/PdfExtractorReview.jsx` and `hooks/usePdfDraftsPage.js`.

## The stack and the walk

- Rebuild the stack's `web` from the branch to walk on it (`./scripts/local.sh up -d --build web` in `qbank-deploy`).
- **The walk reads only on the owner's papers.** The stack holds the owner's own 092/2026 upload: read, keyed (Provisional key v1) and in review, with 100 questions waiting. Open menus and confirms and close them; confirm nothing.
- For a key's check, use a copy of the database. The answer keys Phase 6 walk shows how: `scratchpads/answer-key-import-2026-12/walk5/phase6-walk.mjs` and `copy-check.mjs`, through the disk-backed branch API on 5055 and the dev server on 5199.
- Round 6's Focus walks are in `scratchpads/pdf-review-round-6/tools/`. Run them again where they touch the ribbon or the title bar, adapting their selectors where the segments, Show and Sort moved.

## The prompt for the next session

> Build Phase 1 of `qbank-admin/docs/roadmaps/pdf-extractor-review-round-7.md` (PDF extractor, round 7: two-line PDF drafts rows and Focus's right rail with Filters and Answer keys) on the branch `pdf-review-round-7-2026-12` in `qbank-admin` and the workspace root, each in its own folder.
>
> **Read first:**
> - the roadmap's Context, Phase 0 (the picks R7-P1 to R7-P7) and Phase 1
> - this handover, `docs/roadmaps/handover/pdf-review-round-7-build.md`
> - the boards R7-B to R7-E on the PDF extractor canvas's Round 7 page (https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f#page-round-7)
> - `qbank-admin/CLAUDE.md`, `DESIGN.md` §6.13 and `docs/arch/11-shared-atoms-manifest.md`
>
> **Before any code:** check that Phase 0's box "The owner approves the redrawn boards" is ticked. If not, ask the owner.
>
> Then build every Phase 1 box as the boards draw them, reusing the paper editor's rail (`EditorSidebarRail`, `PanelHeader`) and the answer keys parts named in the handover, with no API change. Rebuild the stack's `web` and walk it as the roadmap says.
>
> **Exit:** the walk passes at 1280, 1440 and 1920 in Light and Black as the superadmin and a vendor admin; the ribbon does not scroll at 1280; nothing the List does is missing from Focus.
>
> **Rules:**
> - Never compare a status inline; ask the helpers.
> - No em dashes in what a reader sees.
> - Confirm nothing on the owner's papers during the walk.
> - Report what was done, then stop.
> - Commit only on the owner's word, staging only this phase's files.
> - Push nothing.
