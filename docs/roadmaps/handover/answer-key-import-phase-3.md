# Handover: Answer keys for unmarked papers, Phase 3 (the publish gate)

Written 2026-12-24, at the end of Phase 2. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`; decision `qbank-api/doc/decisions/0101-answer-keys.md`, accepted with Phase 2.

## Where things stand

- **Committed on the branch `answer-key-import-2026-12`:**
  - Phase 0: `qbank-api` `845d671`, root `ff568ad`
  - Phase 1: `qbank-api` `a5f2175`, root `83bd274`
- **Phase 2 (keys on a paper, the API) is built.** Its commits are on the owner's word.
- **What Phase 2 built:**
  - the `answer_keys` collection and the routes `/exam-papers/:id/answer-keys` (list, upload with its preview, preview, apply, file)
  - the key sent with the PDF upload
  - Accept all, with `except`
  - a later key's check, an import in mode `answer_key`, decided with `apply-key`, `apply-key-all`, `keep` and `undo`
  - one check at a time per paper (K17), with a held key applied by hand later
  - `QuestionsService.removeForCommission` and `restoreForCommission`
  - the paper's `answerKey` and `bookletCode`, written by `ExamPapersService.setAnswerKey`
- **Checks:** `probe:answer-keys` 40 of 40 and `check:isolation` 396 of 396, run on the branch API over a copy of the stack's database.
- **The branch in the other repos:**
  - `qbank-learner` and `qbank-writer` have it, with their drift manifests listing the three new enums.
  - `qbank-admin` has it with nothing on it. Its `check:drift` flags the five enums until Phase 4.
- Nothing is pushed.

## How Phase 2 was checked

The branch API ran from an empty folder, so it read no `.env`. `qbank-api/.env.local` holds an OpenAI key, the R2 keys and a real SMS provider, so never run the API from the repo folder for a probe. The run was `node <repo>/dist/main.js` with:

- **Server and database:** `PORT=5055`; `MONGODB_URI=mongodb://127.0.0.1:27018/qbank_ak`, a copy made with `mongodump --db qbank --archive | mongorestore --nsFrom "qbank.*" --nsTo "qbank_ak.*"` inside `qbank-local-mongo-1`. Drop the copy first, since a restore keeps collections the stack lacks.
- **Secrets and sign-in:** the stack's `JWT_SECRET` (`docker exec qbank-local-api-1 printenv JWT_SECRET`), `NODE_ENV=development`, `OTP_PROVIDER=console`.
- **Files on disk:** `FILE_STORAGE=local`, `LEARNING_STORAGE=local`, and `PDF_IMPORT_DIR` and `PAPER_FILES_DIR` in a scratch folder.
- **Everything off:** every `*_QUEUE_ENABLED=false`, `TELEGRAM_UPDATES_ENABLED=false`, `OPS_WATCHDOG_ENABLED=false`.

## The prompt for the next session

> Open Phase 3 of `qbank-api/doc/roadmaps/answer-key-import.md`, the publish gate, on the branch `answer-key-import-2026-12` in `qbank-api` and `qbank-admin` (each in its own folder).
>
> **Read first:**
> - the roadmap's K2, K12, K13 and K20 and its Phase 3
> - decision 0101 D6
> - the paper lifecycle contract in the root `INTEGRATION.md`
> - `src/common/paper-lifecycle.ts` and its callers: `changeStatus`, PYQs › Review's `POST /questions/publish-pending`, and each question's Approve & publish, `POST /questions/:id/publish`
> - the admin's `src/lib/paperLifecycle.js` and `publishBlockedReason`
>
> **Start with a brief**, its decisions in the picker, the recommended option first. Among them:
> 1. Where does `publishWithProvisional` live (on the paper, recorded with who and when) and its route? The superadmin only, K12.
> 2. Does the mark clear when a later provisional key is applied?
> 3. What does the refusal say, the same words on every control (staff copy, no em dashes)?
> 4. Is a published paper on a provisional key held from republishing out of archived?
>
> **Then build Phase 3's boxes:**
> - The refusal is one rule in `paper-lifecycle.ts`, read from the paper's `answerKey` (written by `ExamPapersService.setAnswerKey`). It holds all of these alike:
>   - `changeStatus` to published
>   - Publish all on the paper
>   - Approve & publish on its questions (K20)
> - A final key clears it, and a paper with no key record is untouched.
> - The admin's mirror in `paperLifecycle.js`.
> - The probe covers four cases:
>   - refused
>   - overridden
>   - cleared by a later final key
>   - a paper whose first key is final publishing with no gate
> - The docs:
>   - decision 0101
>   - `INTEGRATION.md`'s lifecycle bullet, no longer marked planned
>   - the lifecycle notes in `doc/`
>   - the root `CLAUDE.md` lifecycle line
>
> **Rules:** never compare a status inline; ask the lifecycle helper. Check against the branch API over a copied database, run as above.
>
> Report what was done, then stop. Commit only on the owner's word, staging only this phase's files: `doc/README.md` holds another session's uncommitted QFoundry credit row. Push nothing.
