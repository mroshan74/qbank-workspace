# Handover: Answer keys for unmarked papers, Phase 5 (the walk and the pilot)

Written 2026-12-25, at the end of Phase 4c. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`; decision `qbank-api/doc/decisions/0101-answer-keys.md` (accepted, D1 to D10).

## Where things stand

- **Committed on the branch `answer-key-import-2026-12`** (in `qbank-api`, `qbank-admin` and the root; the learner's and writer's drift manifests since Phase 2):
  - Phases 0 to 4b as their handovers say
  - Phase 4b2: `qbank-api` `6f1f52a`, `qbank-admin` `04d5b75d`, root `4ef2b68`
- **Phase 4c (a later key's check) is committed** (`qbank-api` `034fb26`, `qbank-admin` `b7e68a85`). What it built:
  - **In `qbank-admin`:**
    - an import in mode `answer_key` read as compare mode is (`useReviewPage`'s `keyCheck`)
    - its own card in `src/pages/review/pdf/import-review/components/key-check/` (`KeyCheckCard`, `KeyAnswerBlock`, `KeyCheckActions`, `KeyCheckQuestion`, `useKeyCheck`, `useKeyCheckHistory`, the bulk moves in `KeyCheckBulk`) and Focus's `FocusKeyCheck`
    - the words in `helpers/keyCheck.js`
    - four segments, Same the key's count alone (P4c-1)
    - Bring back and Bring all back (P4c-2)
  - **In `qbank-api`, one change (P4c-3):** `needsALook`, so the report's and the recount's "something to look at" count as Accept all and Show › Needs a look do.
- **Checks:**
  - `probe:answer-keys` 74 of 74 and `check:isolation` 396 of 396
  - the 4c walk 46 of 46 (`scratchpads/answer-key-import-2026-12/walk/setup-4c.mjs`, then `walk-4c.mjs`)
  - compare mode unchanged (`walk-4c-compare.mjs`, 7 of 7)
  - 4b's and 4b2's walks again, 56 and 19
- Nothing is pushed.

## Phase 5's boxes

1. On the stack, rebuilt from the branch: 110/2026 keyed from `pak 110-26` (booklet A confirmed by hand), accepted; publishing refused, then allowed once a final key is applied (or through the superadmin's override).
2. An old paper keyed with its final key only (one of the `fak` papers, chosen as Final), accepted and published with no override.
3. One provisional-then-final pair end to end (075/2026 or 092/2026), the changes listed and applied. **Their question papers are the owner's to supply**: the folder `C:\00 FILES\PSC_ARCHIVE\KEYS` holds only `qp 109-26.pdf` and `qp 110-26.pdf`.
4. The seed export carries the paper's key status and its `answer_keys` (imports reach production through the seed). Nothing exports `answer_keys` yet; read `qbank-api/scripts/` and the bootstrap's seed steps before deciding where.

## What to know before starting

- **Since 4b2 a key goes on a draft only.** A published paper is reopened first (decision 0041), so the pilot's "provisional, then final" on a published paper means reopen, apply the final key, review its check, publish.
- **The stack is the owner's data.** Phase 5 is the first phase that runs on the stack's own database, not a copy. Ask before keying a real paper. The owner's priced 109/2026 import is on the stack, and its files are the stack's.
- **The walks so far ran on a copy** (`qbank_ak`), through a container of the branch's api image on :5056 and the admin's dev server on **:5173** (the bucket's CORS refuses 5199). Each handover since 4b has the commands. A walk's files land in the dev bucket: remove only those written after the walk began, by their date.
- **Rebuild the stack after a phase is committed:** `./scripts/local.sh up -d --build api web` in `qbank-deploy`.

## The prompt for the next session

> Open Phase 5 of `qbank-api/doc/roadmaps/answer-key-import.md`, the walk and the pilot, on the branch `answer-key-import-2026-12` in `qbank-api`, `qbank-admin` and the workspace root, each in its own folder.
>
> **Read first:**
> - the roadmap's Phase 5 boxes and the Done notes of 4a to 4c
> - decision 0101 (D6, the gate; D9 and D10, one key at a time and drafts only)
> - this handover, `docs/roadmaps/handover/answer-key-import-phase-5.md`
>
> **Start with a brief**, its decisions in the picker, recommended first. They include:
> - which `fak` paper is the final-key-only pilot
> - whether the provisional-then-final pair waits for the owner's question paper PDFs of 075/2026 or 092/2026
> - where the seed export of `answer_keys` and the paper's key status goes
> - whether the walk runs on the stack's own database or a copy
>
> Then do the boxes.
>
> **Exit:** the walk passes, and the owner gives the word to merge.
>
> **Rules:**
> - Never compare a status inline; ask the helpers.
> - No em dashes in what a reader sees.
> - Report what was done, then stop.
> - Commit only on the owner's word, staging only this phase's files (`qbank-api/doc/README.md` holds another session's uncommitted QFoundry credit row).
> - Push nothing.
