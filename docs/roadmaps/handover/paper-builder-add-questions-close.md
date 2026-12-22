# Handover: Paper Builder and Add questions rework, the close (commit Phase 5 and merge)

Written 2026-12-22, at the end of Phase 5's walk. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md`.

## What Phase 5 did

- **The walk**, on the stack's `api` and `web` rebuilt from the branch:
  - The four phase walks passed again on the final build: Phase 2 63 of 63 (its own known fault fixed in the walk), 3a 106 of 106, 3b 62 of 62, Phase 4 86 of 86.
  - A new walk, `scratchpads/paper-builder-add-questions/tools/phase5-walk.mjs`, passed 147 of 147. It ran as the superadmin, a vendor admin and a customer owner, and covered:
    - New paper in Light and Black at 1280, 1440 and 1920, with More options and the shortfall toast's words;
    - the command palette's two entries;
    - Find's tags, Fold all and Select this page;
    - Undo, the hidden count and In paper;
    - the anchor moving;
    - the already-in-paper toast;
    - the greyed Add questions on an original's draft, with Go to Question Bank;
    - exam copy unchanged on its doors.
- **The checks:**
  - `probe:paper-builder-medium` 53 of 53 and `check:isolation` 396 of 396, on the branch API over `qbank_pbm`, a fresh copy of the stack's database.
  - The admin's lint (no errors; its 9 warnings are already on `master`), build, `check:copy`, `check:bundle` (270.3 KB of 350) and `check:drift` (95 groups).
- **One fault, fixed (D30, the owner's pick):**
  - The fault: the add toast's Undo could not be pressed while the Add questions window was open.
  - The fix: the toasts rule (`docs/arch/10-toasts.md`) is kept. The window adds with `undoToast: false`, and its status bar's "n added" carries Undo, which takes the last batch back out.
  - The window now reads the paper live from the editor's store, and "after Qn" follows the last anchor still in the paper.
  - Changed:
    - `AddQuestionsModal.jsx`, `WindowStatusBar.jsx`, `paperSlice.js`, `useEditorActions.js` and `QuestionPaperEditor.jsx`;
    - the docs: the roadmap, `docs/features/question-paper-editor.md`, `docs/features/README.md`, and `docs/arch/02`, `10` and `12`.
  - Rejected and reverted: making toasts pressable over every dialog and drawer.

## The prompt for the next session

```
Paper Builder and Add questions rework: the close (commit Phase 5, then merge), qbank-admin, qbank-api and the root.

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D30, Phase 5 and its exit note) and qbank-admin/CLAUDE.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
  - Phases 0 to 4 are committed (Phase 4: admin 706bcb04, root ae6847a).
  - Phase 5 is committed: admin 86f9fcab, and the root commit that carries this handover (see git log). Its files were:
    - in qbank-admin: src/pages/question-paper-editor/QuestionPaperEditor.jsx, hooks/store/paperSlice.js, hooks/store/useEditorActions.js, components/modals/add-questions-modal/AddQuestionsModal.jsx and window/components/WindowStatusBar.jsx; docs/roadmaps/paper-builder-and-add-questions-2026-12.md, docs/features/question-paper-editor.md, docs/features/README.md, docs/arch/02-state-management.md, docs/arch/10-toasts.md and docs/arch/12-user-facing-copy.md;
    - in the root: CLAUDE.md and docs/roadmaps/handover/paper-builder-add-questions-close.md.
  - qbank-api has nothing from Phase 5.
  - Nothing is pushed.
  - Each trunk (master in qbank-admin and qbank-api, main in the root) is an ancestor of the branch, so each merge is a fast-forward; check again before merging.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with a modified pdf-review-round-6 handover and a question-paper-pdfs-migration-start handover. Never stage them.

What to do.
- Correct the roadmap's status line, which still says Phase 5 is "awaiting the commit word": committed (admin 86f9fcab and the root hash).
- Only on the owner's word, merge each repo's branch into its trunk as a fast-forward (git merge --ff-only), and delete the branch.
- Then:
  - tick Phase 5's merge box;
  - set the roadmap's status to complete, with the hashes;
  - update the root CLAUDE.md pointer and qbank-admin/docs/features/README.md;
  - commit those on the trunks, on the owner's word;
  - rebuild the stack's api and web from the trunks (cd qbank-deploy && ./scripts/local.sh up -d --build --no-deps api web).
- Nothing is pushed. Deploy order for the owner: the API before the admin.
- End with a short summary.
```
