# Handover: Paper Builder and Add questions, after Phase 4

Phase 4 (`qbank-admin`) was built on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`. Build from rules, the Add questions window's third source, now has its own two steps (board E, round 2):

- **Rules:**
  - Questions in: Malayalam | English | Any. This is the one place a build asks for English.
  - From: Everything | Our questions | Shared library, for a customer only.
  - The five ticks.
  - Each rule shows "of N" from `POST /exam-papers/pool-counts` and is capped at the smaller of N and 200.
- **Preview:**
  - A card a rule, numbered as the questions will land.
  - Draw again on one rule (D29: new questions first).
  - A tick to leave a question out (D28).
  - Replace all with today's confirm, and Add.

**Decisions taken at the brief (the owner, all as recommended):**
- **D27:** the counts hook and row cap are shared by New paper and Build from rules, in `src/hooks/usePaperPoolCounts.js` and `src/lib/paperRowCap.js`.
- **D28:** the ticks leave a question out.
- **D29:** Draw again gives new questions first.

**Code:**
- `add-questions-modal/build-paper-tab/` became `rules-step/`, and `TabShell` is gone.
- The window holds `useAutoBuilder`. The ribbon's `Steps` takes its items.
- The draw is split into its rules by `generation.buckets[i].sampled`.

**Found by the walk and fixed:** focus fell to the page after Cancel on Replace all's confirm, and whenever the focused control went away, so the window's keys stopped.
- The shared `ConfirmDeleteModal` now gives focus back to what had it when it opened.
- The window brings focus back to its body after a render that lost it.

**Walks** (`scratchpads/paper-builder-add-questions/tools/`), each making its own accounts and papers and removing them:
- `phase4-walk.mjs`: 86 of 86.
- `phase3a-walk.mjs`: 106 of 106 again. Two of its Build from rules checks were moved onto the new screen, and one locator was narrowed.
- `phase3b-walk.mjs`: 62 of 62.
- `phase2-walk.mjs`: 62 of 63, the one failure its own known fault (`phase2-limit.mjs` covers that case).

**Checks:** `check:drift` (95 groups, against the stack with `CONFIG_URL=http://127.0.0.1:8080/api/config`), `check:copy`, `check:bundle` (270.3 KB of 350), lint and the build all pass.

**Docs:**
- The 2026-11 editor roadmap's last box is ticked, so that roadmap is complete.
- `docs/todos/add-questions-backend-gaps.md` is closed.

The prompt to paste into the next session:

```
Paper Builder and Add questions rework: Phase 5, the walk and the merge (qbank-admin, qbank-api, the root).

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D1 to D29, Phase 5 and the parity list), qbank-admin/CLAUDE.md, and qbank-api/doc/decisions/0099-paper-builder-medium-and-source.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 to 4 are built.
  - Phase 4 is admin `706bcb04` and the root commit that carries this handover. The admin roadmap's status line still says Phase 4 is "awaiting the commit word": correct it to committed (admin `706bcb04`, and the root hash from git log).
  - Nothing is pushed.
  - The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, along with a modified pdf-review-round-6 handover. Never stage them.
- The walk tools are in scratchpads/paper-builder-add-questions/tools/:
  - phase2-walk.mjs and phase2-limit.mjs (New paper);
  - phase3a-walk.mjs (the window and Find);
  - phase3b-walk.mjs (Review);
  - phase4-walk.mjs (Build from rules).
  Each makes its own accounts and papers through the API and removes them, one sign-in per person (the stack limits sign-ins). Sweep only the walk's own items.

What to do.
- Phase 5 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first, before acting.
- Walk the roadmap's whole parity list on the stack rebuilt from the branch (cd qbank-deploy && ./scripts/local.sh up -d --build api web):
  - as the superadmin, a vendor admin and a customer owner;
  - Light and Black for New paper, Light only for the Add questions window (D23);
  - at 1280, 1440 and 1920.
  Reuse the phase walks, and add what they do not cover: the command palette's two entries, the greyed button on originals with Go to Question Bank, the toast with Undo, the already-in-paper toast, and Create exam copy from Exam Papers unchanged.
- Run every check:
  - in qbank-api: pnpm probe:paper-builder-medium and check:isolation, on the branch API over a copy of the stack's database (tools/run-branch-api.sh, port 5055);
  - in qbank-admin: check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config), check:copy, check:bundle, lint and the build.
- Fix only what the walk finds, each fix named in the roadmap.
- Tick Phase 5's boxes, set the roadmap's status to complete, and update the root CLAUDE.md pointer and qbank-admin/docs/features/README.md.
- Commit only on the owner's word, staging files by name, one commit per repo.
- Merge into the trunks (master in qbank-admin and qbank-api, main in the root) as fast-forwards, and delete the branch, only on the owner's word. Nothing is pushed.
- Deploy order for the owner: the API before the admin.
- End with a summary and a closing handover filed in docs/roadmaps/handover/.
```
