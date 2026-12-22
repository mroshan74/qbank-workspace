# Handover: Paper Builder and Add questions, after Phase 2

Phase 2 (`qbank-admin`) was built on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`. New paper is now one flat dialog, as board A round 2 draws it:

- no tabs and no description;
- Purpose replaces "What is this paper for?";
- Questions in: Malayalam | Any, with nothing beside it (D19);
- each subject row shows "of N" from `POST /exam-papers/pool-counts`, its number capped at the smaller of that and 200 (D18, D20);
- More options reads its settings back while folded (a new `summary` prop on `MoreOptions`);
- "Copy an exam paper instead" opens Exam Papers;
- the new paper opens in the editor.

**The walk:** 63 of 63 on the stack rebuilt from the branch, as the superadmin, a vendor admin and a customer owner (`scratchpads/paper-builder-add-questions/tools/phase2-walk.mjs` and `phase2-limit.mjs`). Both scripts make their own accounts and papers and remove them.

**One cleanup leftover:** the walk's customer organization is soft-deleted, and its five default series stay behind, as with every probe organization.

**Before this:** boards A and E round 2 were confirmed, recording D19 (nothing beside Questions in) and D20 (a row stops at the smaller of the bank and 200).

The prompt to paste into the next session:

```
Paper Builder and Add questions rework: Phase 3 (qbank-admin), the Add questions window, Find and Review.

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D1 to D20, Phase 3 and the parity list), qbank-admin/CLAUDE.md, qbank-admin/docs/features/question-paper-editor.md (Add questions).

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0, 1 and 2 are done; nothing pushed. The stack's api and web are built from the branch.
- Boards C (Find), D (Review) and F (States) are approved on the canvas: https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP. The tooling is in scratchpads/paper-builder-add-questions/.
- Decisions for this phase:
  - D4: a full window in the editor's Word style, with a source rail, Find then Review.
  - D9: drag to reorder on Review (@dnd-kit, as the editor's Layers panel does).
  - D10: today's keys plus F and R, the hints in a ? list.
  - D12: Word blue.
  - D13: picks kept when the window closes.
  - D17: Find keeps its Medium filter, the way to pick English questions one by one.
- Today's dialog is qbank-admin/src/pages/question-paper-editor/components/modals/add-questions-modal/ (browse-bank-tab, build-paper-tab, the shared QCard). Reuse its hooks (useBankSelection, useCardFolding, useQuestionBankSearch, bankQuery.js, InsertPositionControl, the store's addQuestions) and the table-filters ListFilters chips; do not rewrite them. Build from rules stays as today's tab inside the new window until Phase 4.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root; never stage them.

What to do.
- Phase 3 only. Open with a brief (what, where it sits, how; what moves and what is reused) and put any open decision to the owner in the picker, recommended first, before code.
- Build the window and its Find and Review steps.
- Update the docs in the same change: docs/features/question-paper-editor.md, docs/arch/07-modals-drawers.md, the shared-atoms manifest, and 12-user-facing-copy.md § Add questions.
- Walk the parity list's Find and Review rows on the stack rebuilt from the branch (./scripts/local.sh up -d --build --no-deps web). Cover Light and Black, 1280, 1440 and 1920, a vendor admin and a customer owner (make them through the API and remove them, as phase2-walk.mjs does).
- Tick the boxes.
- Commit only on the owner's word, staging files by name, one commit a repo.
- End with a summary and the next handover (Phase 4, Build from rules in the window) filed in docs/roadmaps/handover/.
```
