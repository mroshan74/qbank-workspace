# Handover: Paper Builder and Add questions, after Phase 3a

Phase 3a (`qbank-admin`) was built on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`. Add questions is now a full window over the editor (D21). It is Word blue and Light, like the editor (D23), and has:

- **Title bar:** Back to the paper, "Add questions · {paper}", the `?` keys list, Close.
- **Ribbon:** search, Filters with its count, Select this page, Fold all, Our questions' switch, and Insert at the end.
- **Source rail:** Question bank, Our questions for a customer, Build from rules, then this paper's facts.
- **Find:** the table filters' bar under the ribbon, with chips and switches.
- **Status bar:** the paper's size, where the picks go, how many were added, that picks stay, and Keys.

**Where the code is:**
- Each source's state lives in `browse-bank-tab/hooks/useBankSource.js`, one per source, held by the window. `BrowseBankTab` draws the Find body.
- The chips map to the filter state in `browse-bank-tab/helpers/bankChips.js`.
- The window's chrome is in `window/`. `FocusKeys` (PDF review's keys popover) gained `keys` and `note` props so it serves both windows.

**For now:** the Picked pane stands at every width until Review exists, and Build from rules is today's Build paper tab, hosted on the rail.

**The walk:** 106 of 106 on the stack rebuilt from the branch, as the superadmin, a vendor admin and a customer owner, at 1280, 1440 and 1920, each on its own draft paper (`scratchpads/paper-builder-add-questions/tools/phase3a-walk.mjs`). It signs in once per person, because the stack limits sign-ins. It removes its papers, accounts and organization.

The prompt to paste into the next session:

```
Paper Builder and Add questions rework: Phase 3b (qbank-admin), Review in the Add questions window.

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D1 to D23, Phase 3b and the parity list), qbank-admin/CLAUDE.md, and the Add questions section of qbank-admin/docs/features/question-paper-editor.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 to 3a are done; nothing pushed. The stack's api and web are built from the branch.
- Board D (Review) is approved on the canvas https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP:
  - the picks in paper order, numbered as they will land (Q13 to Q24 after Q12);
  - drag a row to reorder, and As picked to restore the order (D9);
  - Remove, and Clear all;
  - Where they go (After Q12, or At the end), with what the paper becomes;
  - Find more and Add n to paper.
- Board C: the steps Find | Review in the ribbon; the Picked pane only at 1920; "12 picked: Review" at the foot below that.
- Keys (D10): F and R for the steps, added to window/helpers/addQuestionsKeys.js.
- The picks are useBankSelection's Map, held by AddQuestionsModal. Review needs an order it can change: keep the Map (picks survive paging) and add an order, rather than rewriting the hook. Use @dnd-kit, as the editor's LayersPanel does.
- The paper's numbers: the window knows the anchor's number (`anchorNo`) and the paper's size (`knownQs.length`).
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root; never stage them.

What to do.
- Phase 3b only. Open with a brief and put any open decision to the owner in the picker, recommended first, before code.
- Build Review.
- Update the docs as in 3a.
- Walk the Review rows on the stack rebuilt from the branch (./scripts/local.sh up -d --build --no-deps web), at 1280, 1440 and 1920, as a vendor admin and a customer owner. Extend tools/phase3a-walk.mjs, or copy it, and keep its cleanup.
- Tick the boxes.
- Commit only on the owner's word, staging files by name.
- End with a summary and the next handover (Phase 4, Build from rules in the window) filed in docs/roadmaps/handover/.
```
