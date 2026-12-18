# Handover: PDF extractor round 5, Phase 8b (the admin's compare card, v4 and the paid exit)

Paste the prompt below into a fresh session started at the workspace root.

---

Start Phase 8b of the PDF extractor's round 5: the admin's compare mode and the exit on two old papers. Read these first; the repo file is the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md:
  - the status header;
  - R5-1 and R5-9;
  - Phase 8's picks P8-1 to P8-4, the "8a built" note, the 8b boxes and the exit.
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md (D6, and the amendment of 2026-12-19).
- The "PDF import contract" in the root's INTEGRATION.md, its Phase 8a block above all.
- The approved compare boards in the PDF extractor artboard's Round 5 row (S): https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f

Where things stand.
- Phase 8a is built, and committed if the owner said so; the status header names the hashes. Its API:
  - `mode: compare` on upload (a published original paper holding numbered questions), each item matched by number (`existingQuestionId`), the cap at 10 MB;
  - on a compare import's item list, each read item's `comparison`: fields of `same`, `minor` or `differs`, `duplicateOptions`, `answerUnmarked`, `keyCheckWaiting`, `answerDisagrees`, `explained`, `highlightAgainstBank`;
  - `POST …/items/:number/correct` (the fields taken from the print) and `/keep`, and Undo, through `QuestionsService.correctFromPrint`, the question keeping its id and status;
  - accept refused on a matched item;
  - `pnpm run seed:export-questions -- --version <N>`;
  - the enums `PDF_IMPORT_MODE`, `PDF_IMPORT_COMPARE_DECISION` and `PDF_IMPORT_COMPARE_STATE`, already mirrored in the admin's `src/lib/enums.js`.
- The stack runs this branch. Rebuild it after every phase, the owner's standing word: qbank-deploy/scripts/local.sh up -d --build with the services that changed.

Branch. pdf-import-round-5-2026-12, in each repo's own folder (qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, the root).
- No git worktrees, and no copies under scratchpads/.
- Check git status everywhere first, and leave other sessions' work alone. The untracked root handover question-paper-pdfs-migration-start.md is not this phase's.
- Stage only this phase's files, by name, and read every commit's --stat.
- No sed -i over a glob. In a node patch script, never s.replace(a, b) with a string b; use split(a).join(b). Several files are CRLF, so make a patch script line-ending aware.

What 8b does (the 8b boxes are the list):
- The admin's upload, src/modals/pdf-import-upload/**:
  - "Check against the bank" on a published paper (`mode: compare`);
  - `codeFromFileName` reading `NNN_YY` and `NN_YY` as `NNN/20YY`;
  - a 10 MB cap in the dialog, with `client_max_body_size` 10m in nginx.conf.
- The compare card, src/pages/review/pdf/import-review/**, on the approved boards:
  - the bank's version beside the print's, with the differing fields marked and the minor ones folded (P8-3);
  - a "Take the print's" on each field;
  - the answer kept from the bank unless the print carries a mark (R5-9);
  - the flags (a waiting key check, a disagreeing independent answer, an explanation that stays, P8-4, the model's highlight against the key);
  - Correct, Keep the bank's and Undo.
- The exit: 010/2023 ATTENDER KSIDC (unannotated) and 029/2021 10TH PRELIMS 2021 STAGE I (annotated), both in C:\00 FILES\PSC_ARCHIVE\ALL_PAPERS.
  - Each is compared on the stack and its differing questions corrected.
  - The corrected questions keep their ids, the paper stays published and draws again in every edition.
  - Then v4 is written with `seed:export-questions`, `SEED_QUESTIONS_FILE` points at it with the manifest rehashed, qbank-deploy's bootstrap line follows, and a fresh database seeded from v4 holds the corrections.

Spend: the two papers read on Terra, about $0.18 each, plus a short `probe:pdf-import`: about $0.40. Price it first and put the number to the owner before spending.

How to run it:
- Open with a brief (what, why, how, where it sits, its spend) and put every decision to the owner in the picker, recommended first. The design rule holds: the card follows the approved boards, or a page round goes to the canvas first.
- Checks:
  - the admin's lint, build, `check:copy`, `check:drift` and `check:bundle`;
  - `probe:pdf-compare` and `probe:pdf-import` on a short sample;
  - a Playwright walk of the upload and the compare card at 1280 and 1440, in Light and Black;
  - the exit papers checked in every PDF edition, and in the learner app;
  - a seed from v4 on a fresh database (the seed needs about 1 GB of heap).
- The branch API runs on port 5055 over a copy of the stack's database. Make the copy with mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container.
  - Never load qbank-api/.env.local. Pass the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`.
  - Pass the key only for the agreed paid read, in the environment from `docker exec qbank-local-api-1 printenv OPENAI_API_KEY`, never in a file.
  - Port 5199 is held by another session; 5197 worked.
  - Stop only what you start (vite children outlive their tasks: check the ports), and drop the copy.
- Docs in the same change:
  - Admin: docs/features/pdf-extractor.md and the shared-atoms manifest.
  - API: doc/02-modules.md (SeederModule and the import).
  - Deploy: qbank-deploy/README.md (the bootstrap line).
  - Root: INTEGRATION.md.
- Close:
  - Tick the boxes and the status header.
  - Rebuild the stack.
  - Report.
  - Write docs/roadmaps/handover/pdf-import-round-5-phase-9.md.
  - Stop.

Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
