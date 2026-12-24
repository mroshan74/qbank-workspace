# Handover: Answer keys for unmarked papers, Phase 4b (the import's review)

Written 2026-12-24, at the end of Phase 4a. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md` (Phase 4 is split into 4a, 4b and 4c, the owner's P4-1); decision `qbank-api/doc/decisions/0101-answer-keys.md` (accepted).

## Where things stand

- **Committed on the branch `answer-key-import-2026-12`:**
  - Phases 0 to 2 as their handovers say
  - Phase 3: `qbank-api` `d980e8c`, `qbank-admin` `e11b9f7a`, root `df9ec25`
- **Phase 4a (the exam paper side) is built.** Its commits are on the owner's word.
- **What Phase 4a built in `qbank-admin`:**
  - `src/modals/answer-key/`: `AnswerKeyHost` (mounted in `App.jsx`, behind `usePdfImportAccess`), `AddAnswerKeyModal` (two steps, `OPEN_ADD_ANSWER_KEY { paperId, paperCode?, examName?, keyId? }`), `AnswerKeyHistoryModal` (`OPEN_ANSWER_KEY_HISTORY`), `components/AnswerKeyDrawerRow`, `helpers/answerKeyLabels.js`
  - `src/services/apis/answerKeysApi.js` and four `EXAM_PAPER_ANSWER_KEY*` paths
  - `changeExamPaperStatus(id, status, { withProvisionalKey })` and `usePaperStatusChange`'s `requestStatusChange(paper, PUBLISHED, { withProvisionalKey: true })` with its own confirm
  - `ActionMenu`'s `tooltip`; the Exam Papers row menu's Publish and Republish use it (K19, P4-3)
  - PYQs › Review: Publish all and each Approve & publish held from `provisionalKeyQuestionRefusal(question.source.exam.answerKey)`
  - the five enum mirrors; `check:drift` green
- **Two read-only API fields** in `qbank-api`: `openCheck { importId, mode, createdAt, waiting }` on `GET /exam-papers/:id/answer-keys`, and `answerKey { kind, version, release? }` on a question's `source.exam` (`includeExam`).
- **Checks:** the 4a walk 45 of 45 (`scratchpads/answer-key-import-2026-12/walk/setup-4a.mjs`, then `walk-4a.mjs`), `probe:answer-keys` 57 of 57, `check:isolation` 396 of 396.
- Nothing is pushed.

## How 4a was checked

On a fresh copy of the stack's database (`qbank_ak`), the branch API on port 5055 run from the empty scratch folder (`start.sh`, never the repo folder), and the admin's dev server on 5199 against it:

```bash
cd qbank-admin && VITE_BACKEND_URL=http://127.0.0.1:5055 pnpm exec vite --port 5199 --strictPort
```

Then `probe:answer-keys` on the copy, `setup-4a.mjs` (075/2026 on a provisional key over its open final key check and archived, a held key; 110/2026 keyed with `pak 110-26`; a vendor admin), and `walk-4a.mjs`. The walk changes the copy (it publishes 075/2026), so make a fresh copy before running it again.

**The review page of 110/2026 cannot load its pictures on the copy:** its files are in the cloud store, which the branch API runs without (`FILE_STORAGE=local`). For 4b, either read a new import on the copy (an unmarked PDF: `C:\00 FILES\PSC_ARCHIVE\KEYS\qp 110-26.pdf` with `pak 110-26.pdf`, which costs a model read), or walk the review page on the stack rebuilt from the branch, where the bucket is reachable, on an import made for the walk and deleted after.

## The prompt for the next session

> Open Phase 4b of `qbank-api/doc/roadmaps/answer-key-import.md`, the import's review, on the branch `answer-key-import-2026-12` in `qbank-admin` (and `qbank-api` only if a read-only field is missing), each in its own folder.
>
> **Read first:**
> - the roadmap's K6, K8 to K10, K16, K18, the Phase 4 brief (P4-1 to P4-3) and Phase 4a's Done note
> - the approved boards AKW-01 to AKW-07 and AK-B on the PDF extractor canvas (https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f)
> - `qbank-api/doc/02-modules.md`'s "Official answer keys" section: the key with the upload (`key`, `keyKind`, `keyBooklet` on `POST /pdf-imports`), an item's `key { keyId, kind, version, cell, index?, markDisagrees }`, Accept all (`POST /pdf-imports/:id/items/accept-all`, `{ except? }`), the import's `answerKey`
> - the built review page (List and Focus, `src/pages/review/pdf/import-review/`), its flags (`helpers/itemFlags.js`), the upload dialog (`src/modals/pdf-import-upload/`), Review › Inbox and PDF drafts, and 4a's `src/modals/answer-key/` (the dialog the review page head opens)
>
> **Start with a brief**, its decisions in the picker, recommended first, only where the boards leave something open. Then build 4b's boxes:
> - the key dialog from the review page head, and the key in the upload dialog behind "Add the official answer key", off by default, with step 2's line when nothing is marked (K6, K16, AKW-03)
> - the review page: no flag on a key-answered card, the key's option marked with a key mark, the head naming the key and booklet, the mark against the key and the reviewer's own choice asked with "Take the key's" (K9, K18), and Accept all with its confirm, in List and Focus (AKW-04, 05, 07)
> - Review › Inbox and PDF drafts (AKW-01, 02)
> - the docs in `docs/arch` and `docs/features`
>
> **Exit:** a walk as the superadmin and a vendor admin.
>
> **Rules:** never compare a status inline; ask the helpers. No em dashes in what a reader sees. Report what was done, then stop. Commit only on the owner's word, staging only this phase's files (`qbank-api/doc/README.md` holds another session's uncommitted QFoundry credit row). Push nothing.
