# Handover: PDF extractor round 5, Phase 4 (crop a question again by hand)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 4 of the PDF extractor's round 5**. Read these first; the repo file is the authority:
- The roadmap, `qbank-api/doc/roadmaps/pdf-import-round-5.md`.
- The decision, `qbank-api/doc/decisions/0096-pdf-import-round-5.md`.
- Board P on https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f, which is this phase.

**Where things stand.** Phases 0 to 3 are done:
- **Crops:** they end below their options with the page's furniture left out, and the commission's deleted questions are cropped. Prompt `pdf-import-v4` is current.
- **Unmarked questions:** Leave out on Start, and Delete unmarked on the review page.
- **Files:** the store is shared in `qbank-api/src/file-store/` (`FileStoreModule`, switched by `FILE_STORAGE`, else `LEARNING_STORAGE`). A new import's `source.pdf` and pictures go to R2 under `pdf-import/<id>/`, kept for good (`storage: 'r2'` on the import). Each listed item answers a presigned `cropUrl`, and the admin shows it in a plain `<img>`. An import on disk keeps `PDF_IMPORT_DIR` and its authenticated crop route.
- **The stack** runs on the owner's real dev bucket. Rebuild it from the branch after each phase (`qbank-deploy/scripts/local.sh up -d --build api web`), the owner's standing word.

**Branch.** `pdf-import-round-5-2026-12`, checked out in `qbank-api`, `qbank-admin`, `qbank-deploy` and the root, each in its **own folder**.
- No git worktrees, and no copies under `scratchpads/`.
- Check `git status` everywhere first, and leave other sessions' work alone.
- Stage only this phase's files, by name.
- Do not run `sed -i` across many files: on this machine it leaves git's index thinking files changed.

**What Phase 4 does:**
- **The parts:** the item keeps its region parts as `geometry.parts: [{page, rect}]` in PDF points, set at parse. The layout already has `region.parts`, which the crop is cut from.
- **The page:** `GET /pdf-imports/:id/pages/:n` returns the page drawn at 144 dpi from the stored `source.pdf`. It reads from the bucket or the disk through the service's file helpers, keeps the picture in the same place (`pdf-import/<id>/pages/p<n>.png`, a new `storeKeys` entry), and is signed like a crop on the bucket. On disk it is streamed.
- **The new crop:** `POST /pdf-imports/:id/items/:number/recrop {parts: [{page, rect}] (1 to 3), retry?: {note?}}`.
  - It cuts with `PdfRenderer.crop`.
  - It writes a new crop path (`crops/q<NNN>-<n>.png`) and keeps the previous ones on `cropHistory`.
  - With `retry`, it does what retry does: back to `pending`, one priced call.
  - It is allowed on waiting, skipped (never `deleted_by_commission`), failed and rejected items while the import is open.
- **Admin:** a crop dialog built on learning content's `CropArea` (react-image-crop):
  - The question's page with its current box.
  - Previous and next page, to add a second part.
  - "Use this crop", and "Use and read again" with a note.
  - It opens from the card's footer and from Skipped and Failed, and is emitter-driven.
- **Memory:** check it with the heap capped at 400 MB, since drawing a page holds a bitmap.

**How to run it:**
- **Open with a brief:** what, why, how, where it sits, and its spend. Put any decision to the owner in the picker, recommended first, then build.
- **Check over HTTP** with the branch API on port 5055 over a **copy** of the stack's database, as Phases 2 and 3 did, or against the rebuilt stack. A recrop and its read again is about one cent on Terra; name it before paying.
- **Stop only what you started**, and drop any copy.
- **Docs, all in the same change:**
  - API: `doc/02-modules.md`, `doc/03-data-model.md`, and the API's `CLAUDE.md` if a rule changes.
  - Admin: the feature doc, `docs/arch/01-service-layer.md`, `04-event-bus.md` for a new event, and the shared-atoms manifest if `CropArea` is shared.
  - Root: the contract in `INTEGRATION.md`.
- **Close the phase:** tick the boxes and update the status header, rebuild the stack, report, write `docs/roadmaps/handover/pdf-import-round-5-phase-5.md`, and **stop**. Commit only on the owner's word; nothing is pushed.
