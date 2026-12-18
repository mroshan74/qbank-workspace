# Handover: PDF extractor round 5, Phase 6 (tables and match the following)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 6 of the PDF extractor's round 5**: tables and match the following. Read these first; the repo file is the authority:
- The roadmap, `qbank-api/doc/roadmaps/pdf-import-round-5.md`: the status header, "Where a question's content is read" (R5-11 to R5-18), and the Phase 6 section with its "Where it shows" list.
- The decision, `qbank-api/doc/decisions/0096-pdf-import-round-5.md`.
- The "PDF import contract" and the "Paper PDF contract (0095)" in the root's `INTEGRATION.md`.

**Where things stand.**
- **Phases 0 to 5b are complete and committed.** Phase 5b is api `3514f99`, admin `696e6e36` (and the doc fix `5e72b6fb`), root `07432d0`.
- **Phase 4b, the booklet box as page furniture,** is built, and committed if the owner said so. See the roadmap's status header for the hashes.
  - **What changed.** A small mark at the same place on most pages is now furniture, with the letter inside it (`pageFurnitureMarks` in `qbank-api/src/pdf-import/helpers/pdf-layout.ts`).
  - **The figures.** Strips went from 135 to 3, and 5,400 of 5,400 questions are unchanged.
  - **Three leftovers** are in `qbank-api/doc/07-future-work.md`: the raised line above 125's Q71, the "QUESTION DELETED (Final Key)" stamp on 176, and formulas drawn as paths on 092. The last of these goes with Phase 7.
- **The stack** runs this branch on the owner's dev bucket. Rebuild it after every phase, the owner's standing word: `qbank-deploy/scripts/local.sh up -d --build` with the services that changed (`api`, `web`, `learner`).

**Branch.** `pdf-import-round-5-2026-12`, in each repo's own folder (`qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer`, the root).
- No git worktrees, and no copies under `scratchpads/`.
- Check `git status` everywhere first, and leave other sessions' work alone. The root may hold another session's untracked handover.
- Stage only this phase's files, by name, and read every commit's `--stat`.
- No `sed -i` over a glob. In a node patch script, never `s.replace(a, b)` with a string `b`, since `` $` `` in it copies the file; use `split(a).join(b)` or the Edit tool.

**What Phase 6 does** (the roadmap's boxes are the list):
- **The rich-text table node** in `qbank-api/src/common/rich-text.ts`, in the question and in `afterStatements`.
  - Its cells come out as plain text, and the printable-formula check covers them.
  - **The PDF.** `paper-model.ts` and `paper.typ` draw a ruled table in every edition. On the phone edition it shrinks to a floor and then wraps, never clipped. `CODE_VERSION` is bumped.
  - **The screens.** The paper editor's canvas draws it, and so does the learner, scrolling sideways on a phone.
- **The admin's question field** gets the table extension (already installed for learning content). It is limited to insert and add or remove a row or column, and `RichTextRenderer` draws the table.
- **Extraction.** Prompt `pdf-import-v6` (v5 stays frozen) reads match the following as `kind: match_the_following` with `table: {header, rows}`.
  - `hasTable` reads into a stem table.
  - `match_the_following` and `has_table` are no longer skip reasons for new items.
  - Phase 5b's parser already tells a match-the-following's two columns from statements (`MATCH_ROW_RE`, `MID_LABEL_RE`).
- **Where it shows** (R5-11 to R5-18):
  - **The content flag.** `content { formula, table, figure }` on the Question, derived on all three write paths; `figure` stays false until Phase 7.
  - **Telegram.** A new `has_table` skip reason on `/api/config`, with the admin's mirror and the drift manifests.
  - **Option entities.** No entities for a question with a formula or a table (R5-13).
  - **The paid stages.** They read a table through the plain mirror (R5-14).
  - **Plain-text screens.** A "Table" tag (R5-15).
  - **Learning content.** Table questions are left out (R5-16).
  - **The editor's page breaks.** They count a table's rows (R5-17).
  - **The writer.** Its form keeps a table on save.

**Spend.** Phase 6 calls a model for its v6 sample reads (Terra, about $0.002 a question). Price the sample first and put the number to the owner before spending; the exit names 011's pair-list questions and three real match-the-following questions.

**How to run it:**
- **Open with a brief** (what, why, how, where it sits, its spend) and put every decision to the owner in the picker, recommended first. One likely question: how wide a table may be on the phone edition before it wraps.
- **Checks:**
  - `pnpm run build` and `lint` in the API; `pdf:probe` over the 54 papers (no model), with 5,400 of 5,400 questions found.
  - `probe:paper-downloads` over a copied database: a table question drawn in every edition, its text read back in reading order.
  - `probe:pdf-import` on a short sample.
  - `check:drift` and `check:copy` in the admin, the learner and the writer; the three apps build.
- **The branch API** runs on port 5055 over a copy of the stack's database (`mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*"` inside the mongo container), with no OpenAI key unless a paid read is agreed, and every queue off. Stop only what you start, and drop the copy.
- **Docs in the same change:**
  - API: `doc/02-modules.md` and `doc/03-data-model.md` (the content flag).
  - Admin: the feature docs and the shared-atoms manifest.
  - Learner: the renderer's docs.
  - Root: `INTEGRATION.md` (the item and the question's content).
- **Close:** tick the boxes and the status header, rebuild the stack, report, write `docs/roadmaps/handover/pdf-import-round-5-phase-7.md`, and **stop**. Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
