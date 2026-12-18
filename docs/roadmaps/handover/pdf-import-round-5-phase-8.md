# Handover: PDF extractor round 5, Phase 8 (re-extract an old paper, compare and correct in place)

Paste the prompt below into a fresh session started at the workspace root.

---

Start Phase 8 of the PDF extractor's round 5: re-extract an old paper, compare it with the bank, and correct its questions in place. Read these first; the repo file is the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md:
  - the status header;
  - R5-1 (correct in place) and R5-9 (a compare card starts on the print's version, except the answer);
  - the Phase 8 section and its exit.
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md: D6, and the amendment of 2026-12-19 (no figures in the bank).
- The "PDF import contract", "Question bank contract" and "Paper PDF contract (0095)" in the root's INTEGRATION.md.

Where things stand.
- Phases 0 to 6 are complete and committed. Phase 6b is api b4c8ccf (and f7c7c6e for its status header), admin 644d085e and root cfb889b.
- Phase 7 was replanned at its brief: a question that needs a figure is not taken into the bank. It is built, and committed if the owner said so; the status header names the hashes. It made two changes:
  - The parser no longer skips on drawn paths. The model, reading the crop, skips a real figure or diagram, and an embedded picture is still skipped by the parser.
  - `content` is `{ formula, table }`; `figure` came out.
- A question can hold:
  - statements labelled as printed, (i), (1) or (a), up to six, with a line after them;
  - a ruled table in the stem, with the sentence after it;
  - formulas as LaTeX.
  Prompt `pdf-import-v6` reads all three.
- The stack runs this branch. Rebuild it after every phase, the owner's standing word: qbank-deploy/scripts/local.sh up -d --build with the services that changed.

Branch. pdf-import-round-5-2026-12, in each repo's own folder (qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, the root).
- No git worktrees, and no copies under scratchpads/.
- Check git status everywhere first, and leave other sessions' work alone. Another session commits to qbank-api and the root on this branch too, and the untracked root handover question-paper-pdfs-migration-start.md is not this phase's.
- Stage only this phase's files, by name, and read every commit's --stat.
- No sed -i over a glob. In a node patch script, never s.replace(a, b) with a string b; use split(a).join(b). Several files are CRLF, so make a patch script line-ending aware.

What Phase 8 does (the roadmap's boxes are the list):
- `POST /pdf-imports` takes `mode: 'compare'` for a published original paper holding questions. Each item is matched to the bank's question by `source.questionNumber`.
- A `comparison` in code (`normaliseForCompare`) covers question, statements, options, answer, style, after line and table, plus duplicate options and a different answer.
- The intelligence flags are read through exported services only: a waiting key check, and an independent answer that disagrees.
- `POST …/items/:number/correct` goes through a new `QuestionsService.correctFromPrint`:
  - the status stays published and the derived fields are rebuilt;
  - the paper's cache is dropped and the intelligence work enqueued;
  - `before` is kept for Undo;
  - "Keep the bank's" writes nothing;
  - the kept clean PDF is drawn afresh.
- An unannotated print takes the bank's answer.
- The admin:
  - the upload's "Check against the bank";
  - `codeFromFileName` reading `NNN_YY`;
  - a 10 MB cap on both sides;
  - the compare card.
- `pnpm run seed:export-questions` writes `data/dumb/questions.bulk.v4.json` (ids kept), the manifest points at v4, and the bootstrap's line in qbank-deploy follows.
- `check:isolation` refuses compare mode and correct for a customer.

Things to settle at the brief:
- The old archive is at C:\00 FILES\PSC_ARCHIVE\ALL_PAPERS (163 prints: 68 annotated, 95 plain, 27 with no text layer, 19 over 5 MB, 154 named NNN_YY).
- Which two papers the exit uses (one unannotated, one annotated).
- The spend for their reads (about $0.20 a paper on Terra).
- How a correction is shown when the bank's question and the print's differ only by spacing or punctuation.

How to run it:
- Open with a brief (what, why, how, where it sits, its spend) and put every decision to the owner in the picker, recommended first. Price any paid read first and put the number to the owner.
- Checks:
  - `pnpm run build` and lint in the API.
  - `pdf:probe` over the 54 papers (no model), with 5,400 of 5,400 found.
  - `probe:pdf-import` on a short sample.
  - `probe:paper-downloads` over a copied database: a corrected question drawn afresh in every edition.
  - `check:isolation`.
  - `check:drift` and `check:copy` in the admin, the learner and the writer; the three apps build.
  - A seed from v4 on a fresh database.
- The branch API runs on port 5055 over a copy of the stack's database. Make the copy with mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container.
  - Never load qbank-api/.env.local, which holds the OpenAI key and the real SMS sender. Pass the settings explicitly, with the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`, every queue off, and the key only for an agreed paid read.
  - Never write a file holding the key; pass it in the environment from `docker exec qbank-local-api-1 printenv OPENAI_API_KEY`.
  - Port 5199 is held by another session's dev server; 5197 worked.
  - Stop only what you start (vite children outlive their tasks: check the ports), and drop the copy.
- Docs in the same change:
  - API: doc/02-modules.md, doc/03-data-model.md and the seeder docs.
  - Admin: docs/features/pdf-extractor.md.
  - Deploy: qbank-deploy/README.md for the bootstrap line.
  - Root: INTEGRATION.md.
- Close:
  - Tick the boxes and the status header.
  - Rebuild the stack.
  - Report.
  - Write docs/roadmaps/handover/pdf-import-round-5-phase-9.md.
  - Stop.

Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
