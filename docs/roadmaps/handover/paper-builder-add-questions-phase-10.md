# Handover: Paper Builder and Add questions rework, Phase 10 (the walk and the merge)

Written 2026-12-23, when Phase 9 was built. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (D1 to D46, the parity list, Phase 10).

## What Phase 9 did (qbank-admin only, no API change)

- **The window in the editor's Word style** (boards I to K, D36 to D40). It is now built from the editor's own parts:
  - Sources on the left like Layers (`SourcesPanel`).
  - A fixed panel on the right with its dock (`WindowSide`, on `PanelHeader` and `EditorSidebarRail`, which gained `fixed` and an item `count`). Find shows Filters (`FiltersPanel`, on `InspGroup` (which gained `aside`), `Row`, `Segment`, `CheckPill` and `PanelSelect`) or Picked (`PickedPanel`). Review shows Where they go (`WherePanel`), Rules shows Rule settings, and Preview shows This draw (`DrawPanel`).
  - The grey dotted canvas (`WindowCanvas`; the frame carries `qpe-root`).
  - The status bar with the room and the pager (`StatusPager`).
  - Add n to paper as the ribbon's last button.
  - Retired: `BankFilters`, `BankFooter`, `BankSelectionPane`, `bankChips.js`, `SourceRail`, `ReviewRow` and `WhereTheyGo`.
- **One card** (`QCard` redrawn, board J). Malayalam at 16 and 15 px, the whole question when unfolded, and a gutter of a tick, a grip and number, or a tick and number. Its subject and topic show in muted text only where the filters do not already name them (**D46**, the owner at the brief).
- **The 100 limit, for a custom paper** (D31, D41, board K), from `questionRoom` and `PAPER_FULL_REASON` in `paperLifecycle.js`:
  - The status bar counts the room.
  - A tick past the room is refused, with its reason shown where it was pressed.
  - Select this page greys when the page would overfill.
  - Rules past the room turn the total red, with Preview shut.
  - A pick that no longer fits reads "No room", and Add takes only what fits.
  - The editor at 100 keeps Add questions greyed with its reason; the palette's entries say the same in a toast, and the status bar reads "100 questions · full".
  - The store refuses past 100, in `addQuestions` and in the delete toast's Undo (`insertQAt`).
- **The checks.**
  - The Phase 9 walk passes 154 of 154 (`tools/phase9-walk.mjs`).
  - The earlier walks pass again, their locators moved to the new layout: 3a 106, 3b 62, Phase 4 86, Phase 5 84, Phase 8 153.
  - lint, the build, check:copy, check:bundle (270.6 KB) and check:drift (95) pass.
- **The commits.** Phase 9 is committed only on the owner's word, one commit per repo. Nothing is pushed.

## The prompt for the next session

```
Paper Builder and Add questions rework, Phase 10: the walk and the merge.

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D1 to D46, the parity list, Phase 10)
- qbank-admin/CLAUDE.md, qbank-api/CLAUDE.md and the root CLAUDE.md's pointer for this roadmap
- the Paper lifecycle contract in INTEGRATION.md (decision 0100's limits)

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
- Phases 0 to 9 are done and committed. Nothing is pushed. The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with other handovers there. Never stage them.
- The walk tools are in scratchpads/paper-builder-add-questions/tools/: phase3a, 3b, 4, 5, 8 and 9 walks, and run-branch-api.sh for the probes on a branch API (port 5055) over a copy of the stack's database (qbank_pbm).

What to do.
- Phase 10 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first.
- Rebuild the stack's api and web from the branch (qbank-deploy: ./scripts/local.sh up -d --build api web).
- Walk the whole parity list and round 2 on the stack, as the superadmin, a vendor admin and a customer owner the walk makes and removes:
  - New paper in Light and Black;
  - the editor and the Add questions window in Light (D23);
  - at 1280, 1440 and 1920.
  Run every phase walk (3a, 3b, 4, 5, 8, 9) and add a Phase 10 walk for whatever the parity list holds that none of them covers:
  - the exam copy paths;
  - an original's greyed Add questions;
  - Publish at 10.
- Probes, on a branch API over a fresh copy of the stack's database:
  - probe:paper-builder-medium;
  - probe:paper-limits;
  - check:isolation.
  Then the admin's lint, build, check:copy, check:drift and check:bundle.
- Fix only what the walk finds, in the phase's own surface (keep documented app rules), each fix put to the owner first.
- Docs: tick Phase 10's boxes and the roadmap's status, and update the root CLAUDE.md pointer, qbank-admin/docs/features/README.md and qbank-api's roadmap index if it names this roadmap.
- On the owner's word:
  - commit, staging files by name, one commit per repo;
  - merge into the trunks with fast-forwards (qbank-admin master, qbank-api master, the root main);
  - delete the branch in each;
  - rebuild the stack from the trunks.
  Nothing is pushed. Deploy order for the owner: the API before the admin.
- End with a summary and a closing handover filed in docs/roadmaps/handover/, with its prompt (or "none, the roadmap is complete") in the reply.
```
