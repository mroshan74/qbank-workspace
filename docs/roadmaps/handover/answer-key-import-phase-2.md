# Handover: Answer keys for unmarked papers, Phase 2 (keys on a paper)

Written 2026-12-24, at the end of Phase 1. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`, decision `qbank-api/doc/decisions/0101-answer-keys.md` (proposed).

## Where things stand

- **Phase 0** is committed on the branch `answer-key-import-2026-12`: `qbank-api` `845d671` and root `ff568ad`.
- **Phase 1, the key parser, is built:**
  - `src/pdf-import/helpers/answer-key.ts`: `readAnswerKey(scan)`, `compareAnswerKeys`, `keyPaperCode`, `keyDateToIso`
  - `src/scripts/answer-key-probe.ts`: `pnpm run key:probe`
  - `bankPaperCode` in `paper-header.ts`, which `readPaperHeader` now calls
- **What the probe found:**
  - It reads 30 of 30 keys in `C:/00 FILES/PSC_ARCHIVE/KEYS`.
  - Booklet A's provisional against final keys come out exactly as measured.
  - Every refusal was checked on an altered scan.
- Nothing calls a model or touches the database. Nothing is pushed.

## The prompt for the next session

> Open Phase 2 of `qbank-api/doc/roadmaps/answer-key-import.md`, keys on a paper, on the branch `answer-key-import-2026-12` in `qbank-api`, plus the drift manifests in `qbank-learner` and `qbank-writer`. Each repo works in its own folder; cut the branch in the learner and the writer first. Read these before anything else:
> - the roadmap's decisions K1 to K20 and Phase 2
> - decision 0101, D2 to D8
> - the "PDF import contract" in the root `INTEGRATION.md`
> - `src/pdf-import/pdf-import.service.ts`, mainly `accept` and compare mode's `correct`, `keep` and `undo`
>
> **Start with a brief, before any code.** Put its decisions to the owner in the picker, the recommended option first:
> 1. Is the check a `pdf_imports` row with a mode of its own, or a collection of its own? The roadmap recommends a mode, so that the review page, Focus and Pipelines read it unchanged.
> 2. What exactly does `answer_keys` hold, and what does the paper's `answerKey` summary hold?
> 3. Which routes are added, and with which permissions? `question:import` is the PDF extractor's; the paper's routes are `exam-paper:*`.
> 4. How does the upload's optional key ride on `POST /pdf-imports`?
> 5. What does Accept all refuse?
> 6. How does K17's one-correction-at-a-time refusal word its message?
>
> **Then build Phase 2's boxes:**
> - the `answer_keys` collection and the paper's summary
> - the upload and apply routes, with the preview: the code match, the printed kind, the booklet
> - the order `accept` takes an answer in: body, print mark, key, model, with K9 and K18 flagged
> - the key on the upload
> - Accept all
> - the check: Correct, Remove, Keep the bank's, Undo, Correct all and Remove all deleted
> - K17's refusal
> - the enums on `/api/config`, with the drift manifests updated
> - `probe:answer-keys`, run on a copy of the stack's database: 110/2026 provisional, then a revised key, then final, plus one pair shaped like 075
> - the docs: `doc/03-data-model.md`, `doc/02-modules.md`, and decision 0101 accepted
>
> **Exit:** `probe:answer-keys` green and `check:isolation` green.
>
> **Rules:**
> - A published question changes only through `QuestionsService.correctFromPrint`, and a removal only through a soft delete with the reason.
> - Exception messages are staff copy: no em dashes and no field names.
> - Run probes only against the branch's API over a copied database, with every queue off.
>
> Report what was done, then stop. Commit only on the owner's word, staging only this phase's files: `doc/README.md` holds another session's uncommitted QFoundry credit row. Push nothing.
