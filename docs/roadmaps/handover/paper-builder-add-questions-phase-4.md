# Handover: Paper Builder and Add questions, after Phase 3b

Phase 3b (`qbank-admin`) was built on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`. The Add questions window now has its second step, Review (board D):

- the picks in paper order, numbered as they will land;
- dragged to reorder, with "As picked" to restore the ticked order;
- where they go, and what the paper becomes;
- a pick already in the paper marked and left out (D25);
- after Add, the window back on Find (D24).

The ribbon carries the steps Find | Review (F and R). The Picked pane stands only at 1900 px wide and up, and only lists (D26).

**Code:** the selection hook (`useBankSelection`) gained `move`, `resetOrder` and `isReordered`; Review lives in `add-questions-modal/review-step/`.

**Walks:** 3b passed 62 of 62, and the 3a walk 106 of 106 again after 3b's changes to Find (`scratchpads/paper-builder-add-questions/tools/phase3b-walk.mjs`, `phase3a-walk.mjs`). Both make their own accounts and papers and remove them.

The prompt to paste into the next session:

```
Paper Builder and Add questions rework: Phase 4 (qbank-admin), Build from rules in the Add questions window.

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D1 to D26, Phase 4 and the parity list), qbank-admin/CLAUDE.md, the Add questions section of qbank-admin/docs/features/question-paper-editor.md, and qbank-api/doc/decisions/0099-paper-builder-medium-and-source.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 to 3b are done; nothing pushed. The stack's api and web are built from the branch.
- Board E is approved in round 2 on the canvas https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP:
  - Rules, then Preview;
  - Questions in: Malayalam | English | Any, the one place a build may ask for English (D17);
  - From, for a customer: Everything | Our questions | Shared library;
  - the ticks, and the rule rows with "of N" from POST /exam-papers/pool-counts, each capped at the smaller of N and 200 (D18, D20);
  - the exclusions;
  - Preview numbered as the questions will land, with Draw again per rule (D11), Replace all with today's confirm, and Add.
- Today Build from rules is the old build-paper-tab (BuildPaperTab, BlueprintEditor, AutoPreview, useAutoBuilder, autoQuery.js), hosted unchanged on the window's rail.
- The API already takes medium, organizationScope and excludeQuestionIds on sample-questions, and the counts on pool-counts (decision 0099).
- Reusable pieces:
  - Phase 2's admin side: getPaperPoolCounts in examPapersApi.js, the debounced counts hook and the row cap in paper-builder/components/modals/generate-paper-modal/hooks.
  - Phase 3b's numbering: review-step/helpers/reviewNumbers.js.
- Close the 2026-11 editor roadmap's last open box (Build paper's source filter) in qbank-admin/docs/roadmaps/question-paper-editor-fixes-2026-11.md, and the admin side of docs/todos/add-questions-backend-gaps.md.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root; never stage them.

What to do.
- Phase 4 only. Open with a brief and put any open decision to the owner in the picker, recommended first, before code. A likely one: whether the counts hook moves to a shared place for both New paper and Build from rules.
- Build it.
- Update the docs in the same change.
- Walk on the stack rebuilt from the branch (./scripts/local.sh up -d --build --no-deps web) as a vendor admin and a customer owner made and removed by the walk, each on its own draft paper. Cover:
  - an English build;
  - a customer's Ours-only build;
  - the vendor kept on its own bank;
  - Draw again leaving the other rules as they were;
  - Replace all;
  - a rule capped at its count.
- Re-run the 3a and 3b walks.
- Tick the boxes.
- Commit only on the owner's word, staging files by name.
- End with a summary and the next handover (Phase 5, the walk and the merge) filed in docs/roadmaps/handover/.
```
