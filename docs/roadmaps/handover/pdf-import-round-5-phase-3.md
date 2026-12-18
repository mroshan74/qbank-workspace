# Handover: PDF extractor round 5, Phase 3 (the import's files on R2)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 3 of the PDF extractor's round 5**. The roadmap is `qbank-api/doc/roadmaps/pdf-import-round-5.md` and the decision is `qbank-api/doc/decisions/0096-pdf-import-round-5.md`. Read both first; the repo file is the authority.

**Where things stand.**
- **Done:** Phases 0 to 2.
  - Crops end below their options, with the page's furniture left out.
  - The commission's deleted questions are cropped.
  - Prompt `pdf-import-v4` is current.
  - Leave out runs on Start (`marks` on the import) and Delete unmarked on the review page.
- **The owner's pick (R5-2):** the source PDF, every crop and the page pictures go to R2 under `pdf-import/<importId>/…` and are **kept for good**. The 30-day removal stays only for the disk fallback. A question's figure (Phase 7) goes under `questions/figures/…`.
- **The browser cache:** signed addresses on the hour, with `private, max-age=3600`, learning content's N23 pattern.

**Branch.** `pdf-import-round-5-2026-12`, checked out in `qbank-api`, `qbank-admin` and the root, each in its **own folder**.
- This phase also touches `qbank-deploy`: cut the same branch there from `main`, in its own folder.
- No git worktrees and no copies under `scratchpads/`.
- Check `git status` everywhere first and leave other sessions' work alone.
- Stage only this phase's files, by name.

**What Phase 3 does:**
- **A shared file store.** Lift the store out of learning content into a shared `src/file-store/` module (`FileStoreModule`, `FileStoreService`). `file-store.ts`, `object-store.ts`, `disk-store.ts` and `file-token.ts` move as they are.
  - Learning content imports the module, its keys unchanged.
  - `KEY_PATTERN` gains `pdf-import/` and `questions/`, with `storeKeys` entries.
  - One switch, `FILE_STORAGE`, falls back to `LEARNING_STORAGE` so the stack keeps working.
  - The disk token route becomes `GET /files/<token>`, with the learning route kept as an alias.
- **The upload.** It writes `source.pdf` and the crops to the store, and items keep a `cropKey`.
  - A read falls back to `cropPath` on disk for the imports made before, so no migration is needed.
- **Addresses.** The item response carries `cropUrl`, signed on the hour. The authenticated stream route stays for the disk fallback.
- **Removal.** `removeOldFiles` touches disk-stored imports only. An import's delete removes its keys one by one, since the store has no prefix delete.
- **Admin.** `CropImage` uses `cropUrl` in an `<img>`; `useCropBlob` stays only for a disk item.
- **Deploy.**
  - The README's R2 section names the two prefixes in the same bucket.
  - `.env.example` and `.env.local.example` get `FILE_STORAGE`.
  - `scripts/check-env-examples.sh` must pass.

**Brief the owner first.** Before building, put the open questions to the owner in the picker:
- The disk token route's new address.
- Whether existing pilot imports stay on disk.

The owner's R2 keys are on the stack's api container (`LEARNING_STORAGE=r2`, `R2_*`). Read them from there, and never print them.

**Checking:**
- Run `probe:learning-content` on disk and on the s3 stand-in (`--profile s3`). It must pass unchanged.
- Run `probe:pdf-import` with the branch API over a **copy** of the stack's database, as Phase 2 did: the stack's own API has the import queue on.
  - Once on disk and once on R2 (or the stand-in).
  - It is about $0.08 a run on Terra; name the spend before paying.
- Load a crop by its signed address twice within the hour and see the second come from the browser's cache.
- Stop only what you started, and drop the copy.
- Run `pnpm run build` and `lint` in the API, and `check:copy`, `lint` and `build` in the admin.

**Docs:**
- API: `doc/02-modules.md`, `doc/03-data-model.md`, the API's `CLAUDE.md` Environment section and `ARCHITECTURE.md`.
- Admin: the feature doc and `docs/arch/01-service-layer.md`.
- Deploy: `qbank-deploy/README.md`.
- Root: `INTEGRATION.md`'s PDF import and Learning content contracts.

**Closing the phase:**
- Tick the boxes and update the roadmap's status header, then report.
- Write `docs/roadmaps/handover/pdf-import-round-5-phase-4.md`.
- **Stop.** Commit only on the owner's word; nothing is pushed.
