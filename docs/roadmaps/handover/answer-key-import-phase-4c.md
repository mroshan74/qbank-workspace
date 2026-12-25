# Handover: Answer keys for unmarked papers, Phase 4c (a later key's check)

Written 2026-12-24, at the end of Phase 4b. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md` (Phase 4 is split into 4a, 4b and 4c, the owner's P4-1); decision `qbank-api/doc/decisions/0101-answer-keys.md` (accepted).

## Where things stand

- **Committed on the branch `answer-key-import-2026-12`:**
  - Phases 0 to 3 as their handovers say
  - Phase 4a: `qbank-api` `466b02b`, `qbank-admin` `961c6474`, root `4f2bd9c`
- **Phase 4b (the import's review) is committed:** `qbank-api` `2c1766b`, `qbank-admin` `b604ff02`, root `74d0428`.
- **Phase 4b2 (one key at a time, Remove keys, drafts only; decision 0101 D10) is committed** (api `6f1f52a`, admin `04d5b75d`). For 4c it means: a key's check exists only on a draft paper (a published one is reopened first), Remove keys cancels an open key's check, and a key's `status` may be `removed`.
- **What Phase 4b built:**
  - In `qbank-admin`, under `src/pages/review/pdf/import-review/`:
    - the head's key pill (`helpers/reviewKey.js`) and Add official answer key
    - Answers in the figures (`answersFact`)
    - the key mark on the option (`OptionMark`, `QuestionContent`'s and `RowByRow`'s `optionAside`)
    - The mark says B, the key says A (`itemFlags`)
    - The key says C with Take the key's (`KeyDiffersLine`; `useItemEdits` keeps the reviewer's `pick` apart from the opening answer)
    - Accept all (`AcceptAllButton`, `acceptAllClear`, `useEditedCards` for `except`) in List and Focus
    - the deleting key on a skipped card
  - Also in `qbank-admin`:
    - the key in PDF drafts' row and the Inbox's line
    - the upload dialog's key (`src/modals/pdf-import-upload/components/AnswerKeyBox.jsx`)
  - **In `qbank-api`:**
    - Accept all lets a grey note through (P4b-1)
    - a key sent with an upload is kept on the import until Start applies it, before anything is read (`hold`, `pendingKey`, `PdfImportService.onStart`, `AnswerKeysService.applyPending` and `dropPending`; P4b-2, the owner's change)
    - **the file store's `answer-keys/` prefix added to `assertKey`**: until then no key could be stored where files go to the bucket
- **Checks:**
  - `probe:answer-keys` 63 of 63 (Part 4 new; Start needs `OPENAI_API_KEY` set on the branch API, a placeholder with every queue off) and `check:isolation` 396 of 396
  - the 4b walk 56 of 56 (`scratchpads/answer-key-import-2026-12/walk/setup-4b.mjs`, then `walk-4b.mjs`)
- Nothing is pushed.

## How 4b was walked (P4b-3), and how 4c can be

The walk ran on the admin's dev server on **port 5173** against a second container from the branch's api image over a fresh copy of the stack's database. The bucket lets the browser read its pictures from 5173 (and 8080) but not from 5199, so the dev server must be on 5173.

```bash
# the copy, fresh each run
docker exec qbank-local-mongo-1 mongosh --quiet --eval 'db.getSiblingDB("qbank_ak").dropDatabase()'
docker exec qbank-local-mongo-1 sh -c 'mongodump --quiet --db qbank --archive | mongorestore --quiet --archive --nsFrom "qbank.*" --nsTo "qbank_ak.*"'
# the branch's image under its own tag, so the stack's running api is untouched
cd qbank-deploy && API_TAG=ak4c ./scripts/local.sh build api
API_TAG=ak4c ./scripts/local.sh run -d --no-deps --name ak-walk-api -p 127.0.0.1:5056:5000 \
  -e MONGODB_URI=mongodb://mongo:27017/qbank_ak -e CLIENT_URL=http://localhost:5173 -e OTP_PROVIDER=console \
  -e PDF_IMPORT_QUEUE_ENABLED=false -e AI_TAGGING_QUEUE_ENABLED=false -e QUESTION_INTELLIGENCE_QUEUE_ENABLED=false \
  -e LEARNING_CONTENT_QUEUE_ENABLED=false -e TELEGRAM_QUEUE_ENABLED=false -e TELEGRAM_UPDATES_ENABLED=false -e OPS_WATCHDOG_ENABLED=false \
  -e PDF_IMPORT_DIR=/tmp/pdf-import -e PAPER_FILES_DIR=/tmp/paper-files api
cd ../qbank-admin && VITE_BACKEND_URL=http://127.0.0.1:5056 pnpm exec vite --port 5173 --strictPort
```

- **Writes reach the dev bucket.** The container stores files in the bucket (`LEARNING_STORAGE` is `r2` there).
  - A walk's key files land under `answer-keys/`. List and remove them after with a small script run inside the container from `/app`, which lists that prefix through `aws4fetch` with the container's own settings and prints no secret (Git Bash needs `MSYS_NO_PATHCONV=1` for `docker exec -w /app`).
  - Remove only the walk's own imports, by `createdAt` after the walk began. **The copy carries the owner's priced 109/2026 import, whose files are the stack's.**
- `probe:answer-keys` still runs against a branch API from the empty scratch folder (`C:/Users/mrosh/AppData/Local/Temp/claude/s/387741598890/scratchpad/ak-api/start.sh`, files on the disk), never from the repo folder.

## The prompt for the next session

> Open Phase 4c of `qbank-api/doc/roadmaps/answer-key-import.md`, a later key's check, on the branch `answer-key-import-2026-12` in `qbank-admin` (and `qbank-api` only if a read-only field is missing), each in its own folder.
>
> **Read first:**
> - the roadmap's K11, K14, K17, the Phase 4 brief (P4-1 to P4-3) and the Done notes of 4a and 4b
> - the approved boards AK-D, AKW-08 and AKW-09 on the PDF extractor canvas (https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f)
> - `qbank-api/doc/02-modules.md`'s "Official answer keys" section: a key's check, an import in mode `answer_key` with a row a changed, deleted or brought-back bank question (`item.key.change`, `bankAnswerIndex`), and its routes (`apply-key`, `apply-key-all { change? }`, `keep`, `undo`)
> - the built compare mode (List's `CompareCard`, Focus's `FocusCompare`, `useCompareChoices`, `reviewSegments`' `COMPARE_SEGMENT`), which the check takes the shape of, and 4b's `helpers/reviewKey.js`
>
> **Start with a brief**, its decisions in the picker, recommended first, only where the boards leave something open. Then build 4c's boxes:
> - the check under Review › PDF drafts, opened from its row and from the exam paper drawer's "7 differ from the bank · Open the check"
> - compare mode's List and Focus, with the segments Differs, Same, Corrected and Kept (Same folded), and the keys K, C, B, Delete and U
> - Correct all from the key and Remove all deleted, each after a confirm with the count, with Undo on each
> - a question with no picture showing the bank's own
> - the import drawer's "100 with something to look at" counted again once Start applies the key (the upload's report counts the unmarked questions before the key answers them; found in 4b's walk)
> - the docs in `docs/arch` and `docs/features`
>
> **Exit:** a walk as the superadmin and a vendor admin. 075/2026 on the copy has a final key's check (the probe makes it: Q14 C to D and six deletions), or make one with `setup-4b.mjs`'s approach.
>
> **Rules:** never compare a status inline; ask the helpers. No em dashes in what a reader sees. Report what was done, then stop. Commit only on the owner's word, staging only this phase's files (`qbank-api/doc/README.md` holds another session's uncommitted QFoundry credit row). Push nothing.
