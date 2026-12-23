# Handover: Paper Builder and Add questions rework, round 3, Phase 15

Written 2026-12-23, at the end of Phase 14. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D60).

## What Phase 14 did (`qbank-admin` `0190454d`)

- **One Preview for both sources (D51).** A bank source's steps are Find | Preview (Review is gone), and Build from rules keeps Rules | Preview. Both are drawn by `add-questions-modal/preview/`:
  - `Preview.jsx`, with a group each through `components/PreviewGroup.jsx`: the heading's count line (`data-preview-count`), and the card with a tick and the number it will take (`data-preview-line`).
  - The picks are one group, Picked, with every card shown in the order picked. A rule keeps three cards until "n more".
  - `components/PreviewPanel.jsx` is the one panel, Where they go:
    - for both: Insert, Adding, the paper after this;
    - on a draw only: Rules and Instead (Replace all);
    - on the picks only: Picked, with Clear all.
  - `helpers/previewNumbers.js` (`landingBase`, `numberPicks(items, paperIds, base, room, leftOut)`, `paperAfter`).
  - Retired: `review-step/` (ReviewStep, ReviewCard, WherePanel, reviewNumbers), `rules-step/components/RulesPreview.jsx` and `DrawPanel.jsx`.
- **No drag (D51).** The grip, the drag to reorder and As picked are gone. `useBankSelection` lost `move`, `resetOrder`, `isReordered` and `seq`, and holds the picks in the order ticked. `QCard` lost the `grip` gutter, `dragHandle` and `onRemove`.
- **The state stays apart (D49).** The picks stay in `useBankSelection` and the draw in `useAutoBuilder`, untouched. Only the drawing is shared. The draw's Preview is drawn by `RulesStep` in the rules sheet's place, as before: when the sheet was only hidden, a select left open on it stayed open, and Chrome moved focus out of the window too late for the window to take it back, so Ctrl+Enter was lost. The walks caught both.
- **Fold all on both, the line gone (D55).** The ribbon's `FoldCommand` appears on both Previews, with one fold remembered for both (`qpe-add-questions-preview-expanded`). Edit rules stays on a draw. The line "Drawn from the rules you set; nothing is in the paper yet" is gone.
- **A tick off greys a pick (D59, picker).** It stays on Preview with no number, and a tick back puts it back in its place. It leaves the picks when Preview is left (Find, F, /, another source, the window closed) or when the rest are added. `preview/hooks/usePickPreview.js` holds only the ticked-off ids.
- **P opens Preview (D60, picker).** R is retired. The keys list says "Preview the picks", and the Sources rail's tooltip says "Preview the picks (P)".
- **Docs:**
  - `docs/features/question-paper-editor.md`
  - `docs/arch/11-shared-atoms-manifest.md` (a `preview/` row, the QCard row)
  - `docs/arch/12-user-facing-copy.md`
  - `docs/arch/07-modals-drawers.md`
  - the roadmap's D59, D60, Phase 14's boxes and status

## Checked

The Phase 14 walk (`scratchpads/paper-builder-add-questions/tools/phase14-walk.mjs`) ran on the stack's `web` rebuilt from the branch: 130 of 130, as a vendor admin and a customer owner it made and removed, in Light, at 1280, 1440 and 1920. The earlier walks were run again with their Review checks moved to Preview (3b, 4, 9 and 13 edited; copies of the walks as they were are in `out/*.before-phase14.mjs`): 3a 106 of 106, 3b 60 of 60, Phase 4 86 of 86, Phase 5 84 of 84, Phase 9 160 of 160, Phase 13 59 of 59. The admin's lint (no errors, the 9 warnings `master` has), build, `check:copy`, `check:bundle` (270.6 KB of 350) and `check:drift` (95 groups) all pass.

## Phase 15: the walk and the merge

Read the roadmap's Phase 15. Every phase walk again on the stack rebuilt from the branch (`qbank-deploy`: `./scripts/local.sh up -d --build api web`, waiting for `/api/config` to answer 200 before walking, since a walk started at once meets a 502). Then the probes (`probe:paper-limits`, `probe:paper-builder-medium`, `check:isolation` in `qbank-api`) and the admin's checks. Merge into the trunks only on the owner's word (fast-forwards in `qbank-api`, `qbank-admin` and the root; delete the branch). Then the root `CLAUDE.md` pointer and a closing handover. Deploy the API before the admin. Nothing is pushed.

Never stage another session's files: the QFoundry credit work in `qbank-api` and the root, and the other handovers in the root's `docs/roadmaps/handover/`.

## Prompt for the next session

```
Paper Builder and Add questions rework, round 3, Phase 15 (all three repos): the walk and the merge.

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (round 3, D47 to D60, Phase 15)
- docs/roadmaps/handover/paper-builder-add-questions-phase-15.md
- qbank-admin/CLAUDE.md and the root CLAUDE.md pointer for this roadmap

Where things stand:
- Branch paper-builder-round3-2026-12 in qbank-api, qbank-admin and the root, each in its own folder (no worktrees).
- Phases 11 to 14 are committed. Nothing is pushed.
- Another session's uncommitted QFoundry credit files sit in qbank-api's folder and the root, with other handovers. Never stage them.

What to do, Phase 15 only:
- Rebuild the stack's api and web from the branch (qbank-deploy: ./scripts/local.sh up -d --build api web). Wait for /api/config to answer 200 before walking.
- Run every phase walk again (scratchpads/paper-builder-add-questions/tools/): 3a, 3b, 4, 5, 8, 9, 10, 12, 13, 14. Fix nothing silently: a fault found is reported, and fixed in its own surface on the owner's word.
- qbank-api: probe:paper-limits, probe:paper-builder-medium, check:isolation. qbank-admin: lint, build, check:copy, check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config), check:bundle. Never run prettier on an admin file.
- Tick Phase 15's first box with the figures, and update the roadmap's status and the root CLAUDE.md pointer.
- Merge into the trunks only on the owner's word: fast-forwards in qbank-api (master), qbank-admin (master) and the root (main), the branch deleted in each, the stack rebuilt from the trunks. Nothing is pushed; deploy the API before the admin.
- End with a summary and a closing handover in docs/roadmaps/handover/, with its prompt in the reply.
```
