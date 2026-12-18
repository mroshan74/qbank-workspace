# Handover: PDF extractor round 5, Phase 6b (extraction of tables and match the following)

Paste the prompt below into a fresh session started at the workspace root.

---

Start Phase 6b of the PDF extractor's round 5: extraction of tables and match the following. Read these first; the repo file is the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md: the status header, the Phase 6 section with the owner's picks P6-1 to P6-8, the 6b box ("Extraction") and the Exit, and "6a built" for what is already in place.
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md.
- The "PDF import contract" in the root's INTEGRATION.md, its Phase 6a block above all.

Where things stand.
- Phase 6a (the bank's table everywhere) is built and, if the owner said so, committed; the status header names the hashes. It holds:
  - The table: TipTap's `table` > `tableRow` > `tableHeader` | `tableCell` > paragraphs, in the question and `afterStatements` only. 6 columns, 20 rows, no merged cell, no table in a cell (`richTextWithTableInputSchema` in qbank-api/src/common/rich-text.ts).
  - `content { formula, table, figure }` on every question (`src/common/question-content-flags.ts`).
  - Every PDF edition draws a table (`CODE_VERSION` 3), and so do the paper editor, the admin and the learner.
  - Telegram's `has_table`, no option entities for a table question, no table question in a note, and the admin's Table button and Table tag.
- Store a table with each cell's `attrs: { colspan: 1, rowspan: 1, colwidth: null }`: TipTap fills those in, and a stored table without them never equals the editor's copy (6a found the admin editor's effect this tripped; it is guarded now, but matching keeps saves quiet).
- The stack runs this branch. Rebuild it after every phase, the owner's standing word: qbank-deploy/scripts/local.sh up -d --build with the services that changed.

Branch. pdf-import-round-5-2026-12, in each repo's own folder (qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, the root).
- No git worktrees, and no copies under scratchpads/.
- Check git status everywhere first, and leave other sessions' work alone. Another session commits to qbank-api and the root on this branch too.
- Stage only this phase's files, by name, and read every commit's --stat.
- No sed -i over a glob. In a node patch script, never s.replace(a, b) with a string b; use split(a).join(b) or the Edit tool. Several files are CRLF: make a patch script line-ending aware.

What 6b does (the 6b box is the list):
- Prompt `pdf-import-v6` (v5 stays frozen) reads:
  - a match the following as `kind: match_the_following` with `table: { header, rows }`, the "List I / List II" heading kept as printed and each label in its cell (P6-3);
  - a pair list whose options cite its labels (011's Q2 and Q5: i to iv, options "i, iv") as a statement question, each pair one statement "left – right" (P6-2);
  - a code-grid option (122's Q1) as pairs against the grid's heading, "(a)-(vi), (b)-(i), …" (P6-4), with a check in code that the pairs use the table's labels.
- Any other table becomes `hasTable` read into a stem table.
- `match_the_following` and `has_table` stop being skip reasons for new items (the values stay for old rows). This covers:
  - `geometrySkip` in pdf-import.service.ts;
  - `skipReasonOf` in helpers/transcribe.ts;
  - `assertCanReadAgain`;
  - the admin's `itemFlags.js` (`retryable`, `canReadAgain`).
  - A skipped match or table item may be read again with v6.
- Accept builds the stem's table document from `draft.table` (helpers/math-fields.ts's `toContentField` per cell), and the text after the table goes in the stem after it.
- Phase 5b's parser already tells a match's two columns from statements (MATCH_ROW_RE, MID_LABEL_RE).
- Admin review card (src/pages/review/pdf/import-review/**):
  - `useItemEdits.js` carries `draft.table` through `fieldsOf`, `shown` and `body()`;
  - the quick edit keeps the table, because `applyPatch` flattens through `toDollarText` today;
  - the card draws it through `QuestionContent`.

Spend: approved up to $0.15 on GPT-6.1 Terra (P6-8), about $0.10 planned. Cut only the exit questions' pages to upload to the branch API with the key:
- 011 page 1 (Q2, Q5)
- 049 page 6 (Q21, Q25)
- 122 page 1 (Q1, Q5)
- 141 page 1 (Q1, Q8)
- 072 page 1 (Q3)

Add one `probe:pdf-import` run on top. Price the sample first and stop if it would pass $0.15.

Exit: 011's pair-list questions and three real match-the-following questions are extracted and accepted, then drawn:
- in every PDF edition, the phone edition included, with the text copied out in reading order;
- in the paper editor;
- in the learner app.

How to run it:
- Open with a brief (what, why, how, where it sits, its spend), and put any new decision to the owner in the picker, recommended first.
- Checks:
  - `pnpm run build` and lint in the API.
  - `pdf:probe` over the 54 papers (no model), with 5,400 of 5,400 found and the match items no longer skipped.
  - `probe:pdf-import` on a short sample.
  - `probe:paper-downloads` over a copied database.
  - `check:drift` and `check:copy` in the admin, the learner and the writer, and the three apps build.
- The branch API runs on port 5055 over a copy of the stack's database. Make the copy with mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container.
  - Never load qbank-api/.env.local: it holds the OpenAI key and the real SMS sender. Pass the settings explicitly, with the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`, every queue off, and the key only for the agreed paid reads.
  - Stop only what you start, and drop the copy.
  - Port 5199 is held by another session's dev server, so use another port.
- Docs in the same change:
  - API: doc/02-modules.md, the import section.
  - Admin: docs/features/pdf-extractor.md.
  - Root: INTEGRATION.md, the PDF import contract.
- Close:
  - Tick the 6b box and the status header.
  - Rebuild the stack.
  - Report.
  - Write docs/roadmaps/handover/pdf-import-round-5-phase-7.md.
  - Stop.

Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
