# Handover: PDF extractor round 5, Phase 5 (statements as printed, and the question after them)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 5 of the PDF extractor's round 5**. Read these first; the repo file is the authority:
- The roadmap, `qbank-api/doc/roadmaps/pdf-import-round-5.md`, with Phase 5's own "Where it shows" list and the picks R5-11 to R5-18 under "Where a question's content is read".
- The decision, `qbank-api/doc/decisions/0096-pdf-import-round-5.md`, D1, D2 and D7.
- Board Q (the sheet and the review card), board R (the PDF editions) and board T (the learner's phones, under the learner app's canvas rule) on https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f.

**Where things stand.**
- **Phases 0 to 3** are complete and committed (api `99292e5`, admin `3074bc31`, deploy `3664e58`, root `f82e5b6`).
- **The amendment R5-11 to R5-18** is committed (api `dc60595`, root `428fc28`). Every reader of a question asks one derived flag, `content { formula, table, figure }`:
  - Telegram skips `has_table` and `has_figure`.
  - A formula, table or figure question gives no option entities (the owner's strict pick).
  - Figure questions are left out of fact cards, verdicts, key checks and explanations, and kept for the classifier.
  - Plain-text screens show a tag.
  - Learning notes leave them out.
  - The editor's page breaks count them.
- **Phase 4** (crop a question again by hand) is built: `geometry.parts`, `GET /pdf-imports/:id/pages/:n`, `POST …/items/:number/recrop`, and the admin's crop dialog on a shared `CropFrame`. Check `git log` in `qbank-api`, `qbank-admin` and the root: if the owner has not yet given the word to commit it, ask first and stage only Phase 4's files.
- **A finding left for the owner** (roadmap, Phase 4, "Found"): on seven papers the booklet box at each page's head is hung under the previous page's last question as a second part (135 strips on 115 questions), and it made 051's Q70 a `has_diagram` skip. Ask whether to fix it before Phase 5, in it, or later.
- **The stack** runs this branch on the owner's real dev bucket. Rebuild it after every phase (`qbank-deploy/scripts/local.sh up -d --build api web`), the owner's standing word.

**Branch.** `pdf-import-round-5-2026-12`, in each repo's **own folder**. Phase 5 is the first to touch `qbank-learner` and `qbank-writer`: cut the branch there from `main` in their own folders, after checking `git status` is clean of other sessions' work.
- No git worktrees, and no copies under `scratchpads/`.
- Stage only this phase's files, by name, and check the stat of every commit.
- Do not run `sed -i` across a glob of files.

**What Phase 5 does** (the roadmap's boxes are the list):
- **The enum:** `statementLabelStyle` (`roman`, `arabic`, `alpha`) on `/api/config`.
- **The schema:** `statementLabelStyle`, `afterStatements` (rich) and `afterStatementsPlain` on the Question, with statements capped at 6.
- **The derived style:** `deriveQuestionContent` infers a missing style from the options. `afterStatementsPlain` joins the fingerprints with no `NORM_VERSION` bump.
- **The labels:** one pure helper on each side (`src/common/statement-labels.ts`, and the admin's and learner's `questionLabels.js`) replaces the six hard-coded i to iv lists.
- **The PDF:** in every edition. That means `paper-model.ts`, `paper.typ` (the after line between the statements and the options, the phone edition too), `CODE_VERSION`, and the editor's `QuestionBlock`.
- **Extraction:** `STATEMENT_RE` for 1 to 6 and a to f with the style recorded, the lines after the last statement, prompt `pdf-import-v5`, `checkDraft`, and accept writing both.
- **The apps:** the admin's sheet (style control, six statements, After the statements), the review card, the paper editor and the drawer; the learner draws them; the writer gets its drift manifest rows, a `docs/todos` note, and keeps the fields on save.
- **Where it shows:** Phase 5's list in the roadmap.
  - Telegram's poll text and length.
  - The paid stages' input: the after line only when present, and a legacy question's input byte for byte, so "already done" holds and nothing is paid again.
  - A learning note's "PSC asked" in the PDF and the text edition.
  - The editor's page breaks.
- **The check:** `probe:paper-downloads` over a copied database, with a 6-statement arabic question with an after line in every edition. `probe:paper-attempts` must still agree.

**How to run it:**
- **Open with a brief:** what, why, how, where it sits, and its spend. Put the decisions to the owner in the picker, recommended first, then build. Board T follows the learner's hard rule 16.
- **Check over HTTP** with the branch API on port 5055 over a **copy** of the stack's database. Phase 4's session used a script that reads the stack's secrets from `docker inspect` and never prints them, with the stack's own API kept off the copy. Name any spend before paying; a few Terra reads on `pdf-import-v5` are cents.
- **Stop only what you start**, and drop the copy. A stopped background task can leave its child process running (Vite did), so check the port.
- **Docs, all in the same change:**
  - API: `doc/02-modules.md`, `doc/03-data-model.md`, and the enum lists in `CLAUDE.md` and `AGENTS.md`.
  - Admin: the feature docs, `docs/arch/05-enums-constants.md`, and the manifest if an atom is shared.
  - Learner: its arch and feature docs.
  - Root: `INTEGRATION.md` (the enum, the fields, the copy).
- **Close the phase:** tick the boxes and update the status header, rebuild the stack, report, write `docs/roadmaps/handover/pdf-import-round-5-phase-6.md`, and **stop**. Commit only on the owner's word; nothing is pushed.
