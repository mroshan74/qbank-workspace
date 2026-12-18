# Handover: PDF extractor round 5, Phase 1 (clean crops, and the commission's deleted questions cropped)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 1 of the PDF extractor's round 5**. The roadmap is `qbank-api/doc/roadmaps/pdf-import-round-5.md` and the decision is `qbank-api/doc/decisions/0096-pdf-import-round-5.md`. Read both first; the repo file is the authority. Phase 0 is done: the roadmap and 0096 are written, and the boards are the Round 5 row, M to T, on https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f (board M is this phase). The owner's picks R5-1 to R5-10 are recorded in the roadmap.

**Branch:** `pdf-import-round-5-2026-12`, already checked out in `qbank-api`, `qbank-admin` and the root, each in its **own folder**. Use no git worktrees and no copies under `scratchpads/` (the owner). Check `git status` first and leave other sessions' work alone. Stage only this phase's files, by name.

**What Phase 1 does:**
- **`qbank-api/src/pdf-import/helpers/pdf-layout.ts`:**
  - The last region on a page ends at the lowest non-furniture span at or below its lowest option row, plus padding, instead of `band.bottom`.
  - `FURNITURE_RE` gains the end-of-paper lines, anywhere in the page's lower 15%.
  - A frequency pass treats a line repeated (digits normalised) on at least 3 pages, or 25% of them, as furniture. It is guarded so that it strips nothing when nothing repeats.
- **`regionText`** strips furniture from `hints.latinText` too.
- **`helpers/transcribe.ts` `checkDraft`** cuts trailing furniture from the question, the last statement and the last option, and sets the check `furniture_removed`.
- **Prompt `pdf-import-v4`** says never to transcribe page furniture. v3 stays frozen. Update the estimate's `promptVersion`.
- **`pdf-import.service.ts` `buildItem`:** a red-marked question gets its crop before the early return. It stays `skipped` / `deleted_by_commission`, and retry is still refused.
- **The admin:** `SkippedCard` shows the deleted question's picture, and `itemFlags` names `furniture_removed` as the grey pill "Page footer taken out", with the cut words in its hover (board M).
- **Measuring:**
  - `pdf:probe --crops` over the 54 papers in `C:\00 FILES\PSC_ARCHIVE\NEW_PAPERS\VOCABSPEDIA` gets a new `--furniture` report: the regions whose crop box still holds a furniture span, before and after.
  - 5,400 of 5,400 questions must still be found.
  - Then about 20 end-of-page questions are read again on Terra, about $0.05. Name the spend in the brief before paying.

**How to run it:**
- Open with a short brief: what, why, how, where it sits, and the spend. Put any decision to the owner in the picker, recommended first, then build.
- Update the docs in the same change: `doc/02-modules.md`, `doc/03-data-model.md` (the check), the API's `CLAUDE.md` (the prompt line), the admin's feature doc, and the root `INTEGRATION.md`'s PDF import contract.
- Run `pnpm run build` and `lint` in the API; `check:copy`, `lint` and `build` in the admin.
- Tick the boxes and update the roadmap's status header, then report.
- Write the next phase's handover prompt in `docs/roadmaps/handover/`, and **stop**. Commit only on the owner's word; nothing is pushed.
