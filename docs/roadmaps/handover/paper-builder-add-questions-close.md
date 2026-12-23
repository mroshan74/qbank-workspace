# Handover: Paper Builder and Add questions rework, the close (Phase 10)

Written 2026-12-23, at the end of Phase 10's walk. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md`. It replaces the close written at Phase 5, before round 2.

## What Phase 10 did

- **The stack:** `api` and `web` rebuilt from the branch `paper-builder-add-questions-2026-12`.
- **The phase walks again, unchanged, all passing:**

  | Walk | Checks |
  |---|---|
  | 3a | 106 of 106 |
  | 3b | 62 of 62 |
  | Phase 4 | 86 of 86 |
  | Phase 5 | 84 of 84 |
  | Phase 8 (New paper in Light and Black at three widths) | 153 of 153 |
  | Phase 9 (the window at three widths) | 154 of 154 |

  The logs are in `scratchpads/paper-builder-add-questions/out/phase10-logs/`.
- **A Phase 10 walk**, `scratchpads/paper-builder-add-questions/tools/phase10-walk.mjs`, passed 73 of 73. It ran as the superadmin, a vendor admin and a customer owner, which it made and removed. It covered what no phase walk did:
  - **Publish at 10:** from Paper Builder's row menu and its drawer, the paper greyed at 9 with its reason, then published at 10 after "Publish this paper?". From the editor at 10, published the same way.
  - **An original's draft**, the walk's own, with draft copies of bank questions and never published. With 5 questions, Publish is offered on its Exam Papers row and in the editor. With 100, the status bar has no "· full", and Add questions is greyed with an original's reason (Go to Question Bank), not the full paper's.
  - **Exam copy after decision 0100:** a copy of a published original of 100 opens full in the editor (Add questions greyed with the full paper's reason). Paper Builder's Duplicate of a custom paper of 101 is refused in the API's words, and no copy is made.
- **The checks:**
  - On a branch API over `qbank_pbm`, a fresh copy of the stack's database: `probe:paper-builder-medium` 53 of 53, `probe:paper-limits` 34 of 34, `check:isolation` 396 of 396.
  - The admin's `lint` (no errors; its 9 warnings are on `master` already), build, `check:copy`, `check:bundle` (270.6 KB of 350) and `check:drift` (95 groups, 6 flags).
- **Found:** nothing to fix.
- **Docs:** the roadmap's status and Phase 10 walk box, `qbank-admin/docs/features/README.md` and the root `CLAUDE.md` pointer. `qbank-api`'s roadmap index does not name this roadmap, so it is untouched.

## Where it ended

- **Merged on the owner's word, 2026-12-23:** fast-forwards in `qbank-admin` `master`, `qbank-api` `master` and the root `main`; the branch deleted in each; the stack's `api` and `web` rebuilt from the trunks.
- **Nothing is pushed.** Deploy the API before the admin.

## The prompt for the next session

None, the roadmap is complete.
