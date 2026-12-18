# Handover: PDF extractor round 5, Phase 2 (unmarked questions out in one action)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 2 of the PDF extractor's round 5**.

**Read first.** The roadmap is `qbank-api/doc/roadmaps/pdf-import-round-5.md` and the decision is `qbank-api/doc/decisions/0096-pdf-import-round-5.md`. Read both; the repo file is the authority. Board N on https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f is this phase.

**Where things stand.** Phases 0 and 1 are done:
- Crops end below their options, and page furniture is left out of the crop and the text.
- The commission's deleted questions are cropped.
- Prompt `pdf-import-v4` is current.
- The item carries `furnitureRemoved`.

**The owner's picks for this phase:**
- **R5-4:** Leave out at the price step, offered only on a paper with real annotations; and Delete unmarked on the review page.
- **R5-7:** the Leave out switch starts **off**.
- **R5-8:** Delete unmarked's reason starts on **Not a general question**.
- **D16 stands:** no bulk accept.

**Branch.** `pdf-import-round-5-2026-12`, checked out in `qbank-api`, `qbank-admin` and the root, each in its **own folder**.
- No git worktrees and no copies under `scratchpads/`.
- This phase also touches `qbank-learner` and `qbank-writer` (their drift manifests): cut the same branch there from `main`, in their own folders, first.
- Check `git status` everywhere before you start, and leave other sessions' work alone.
- Stage only this phase's files, by name.

**What Phase 2 does:**
- **The import:** `paperFlags.hasAnnotations` says whether the PDF carries real highlight annotations. 056/2026 and 083/2025 carry none, because their highlights were flattened into the page.
- **Leave out at the price step:** `POST /pdf-imports` takes `leaveOutUnmarked`.
  - Refuse it on a paper without annotations.
  - Those items become `skipped` with a new skip reason, `left_out_unmarked`.
  - They are left out of the estimate, keep their crop, and can be retried.
- **Delete unmarked:** `POST /pdf-imports/:id/items/delete-unmarked {reason, note?}` soft-deletes every waiting item with no geometry answer **and** the model's `highlightedOption` none.
  - It answers with the numbers it deleted.
  - Each can be put back with Restore, as today.
- **Enums:** `pdfImportSkipReason` gains `left_out_unmarked`, plus `has_figure_options` (used from Phase 7).
  - Put them on `/api/config`.
  - Mirror them in the admin's `src/lib/enums.js` and `options.js`, and in the learner's and writer's drift manifests (back office only).
  - `check:drift` must be green in all three apps.
- **Admin:**
  - `PriceStep`: the Leave out switch, with its count and the lower price, shown only when the paper has annotations.
  - `ReviewToolbar`: "Delete unmarked (n)", through the shared confirm modal, taking the reason from `ImportItemReasonModal`.
  - Show gets "No answer marked".
  - Copy is staff voice: no em dashes, no schema words.
- **Docs, all in the same change:**
  - API: `doc/02-modules.md` and `doc/03-data-model.md`, and the API's `CLAUDE.md` if a rule changes.
  - Admin: the feature doc, `docs/arch/01-service-layer.md`, `05-enums-constants.md` and `04-event-bus.md` if an event is added.
  - Root: `INTEGRATION.md`'s PDF import contract.

**Checking:**
- `probe:pdf-import` gets checks for both routes. It makes a real Terra read of about $0.08; name it before paying.
- Over HTTP, use this branch's API on port 5055 over the stack's database, as Phase 1 did:
  - Upload 120 (70 unmarked) with Leave out and see them skipped and the price fall.
  - Upload 056 (flattened marks): the switch is refused, and Delete unmarked takes only the questions the model saw no highlight on (this needs a read; name the spend).
  - Restore one.
  - Delete the imports afterwards.
- Stop only the processes you started.
- Run `pnpm run build` and `lint` in the API, and `check:copy`, `lint`, `build` and `check:drift` in the admin.

**Closing the phase:**
- Tick the boxes and update the roadmap's status header, then report.
- Write `docs/roadmaps/handover/pdf-import-round-5-phase-3.md`.
- **Stop.** Commit only on the owner's word; nothing is pushed.
