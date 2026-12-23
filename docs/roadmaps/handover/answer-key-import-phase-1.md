# Handover: Answer keys for unmarked papers, Phase 1 (the key parser)

Written 2026-12-24, at the end of Phase 0. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`, decision `qbank-api/doc/decisions/0101-answer-keys.md` (proposed).

## Where things stand

- **Phase 0 is complete and committed** on the branch `answer-key-import-2026-12`:
  - in `qbank-api` `845d671`: the roadmap, decision 0101, and the doc index lines
  - in the workspace root: the paper lifecycle bullet in `INTEGRATION.md`, the pointer in `CLAUDE.md`, and this file
- `qbank-admin` has the branch too, with nothing on it yet.
- The owner approved the boards on 2026-12-24 (https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f):
  - AK-A to AK-D on the page "PDF extractor"
  - every screen, AKW-01 to AKW-16, on the page "Official answer keys: every screen"
- The owner's picks are K1 to K20, all in the roadmap. They decide later phases, not this one.
- Nothing is built and nothing is pushed.

## The prompt for the next session

> Build Phase 1 of `qbank-api/doc/roadmaps/answer-key-import.md`, the key parser, on the branch `answer-key-import-2026-12` in `qbank-api` (its own folder, no worktree). Read the roadmap's Context, "What was measured" and Phase 1 first, and decision 0101's D1.
>
> 1. **The parser.** Write `src/pdf-import/helpers/answer-key.ts` with `readAnswerKey(scan)`, built on `scanPdf` from `helpers/pdf-document.ts`. It reads words by position: each header letter `A` `B` `C` `D` is a column, each question number is a row, and each letter goes to the nearest column and row. Do not read lines: `pdftotext -layout` separates numbers from their letters on keys 75, 92 to 94, 96, 103, 107 and 108.
> 2. **What it returns.**
>    - The header: the paper code normalised as `paper-header.ts` does it (`109/26-M` becomes `109/2026`), the printed code, the medium, the category codes, the date of the test, and the printed kind (PROVISIONAL or FINAL).
>    - The answers: `answers[number][booklet]`, each `A` to `D` or `X`.
> 3. **When it refuses.** Otherwise it refuses, naming what is wrong:
>    - no text layer
>    - no code found
>    - fewer than four columns
>    - a missing or odd cell, naming its row
>    - on a final key, `X` counts that differ between booklets
> 4. **The probe.** Write `src/scripts/answer-key-probe.ts` and `pnpm run key:probe -- <folder>`. It prints one line per key, then each provisional key against its final key where both exist. It needs no database and calls no model.
> 5. **The docs.** Add the helper to `doc/02-modules.md` (the pdf-import helpers), add the command to this repo's `CLAUDE.md` "Build, run, test" list, and tick Phase 1's boxes in the roadmap.
>
> **Exit:**
> - `pnpm run key:probe -- "C:/00 FILES/PSC_ARCHIVE/KEYS"` reads 30 of 30 keys (20 `pak`, 10 `fak`), each 100 rows by 4 booklets.
> - Every final key's `X` counts are equal across the booklets.
> - Booklet A's diffs come out as measured: 075 deletes 6 and changes Q14 from C to D; 092 changes 3 and deletes 2; 093 changes 1 and deletes 3; 094 deletes 4; 097 deletes 1.
> - Key 110's column A matches booklet A on Q1 (A), Q6 (C), Q12 (B), Q13 (C), Q16 (C) and Q18 (B).
>
> Report what was done and stop. Commit only on the owner's word, staging only this phase's files: `doc/README.md` holds another session's uncommitted QFoundry credit row, so leave it out. Push nothing. Nothing in this phase calls a model or spends money.
