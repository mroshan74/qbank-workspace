# Handover: PDF extractor round 5, Phase 7 (figures in the stem)

Paste the prompt below into a fresh session started at the workspace root.

---

Start Phase 7 of the PDF extractor's round 5: figures in the stem. Read these first; the repo file is the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md:
  - the status header;
  - "Where a question's content is read" (R5-11 to R5-18);
  - the Phase 7 section with its "Where it shows" list;
  - Phase 6's "6a" and "6b" notes, the pattern this phase repeats for figures.
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md (D1 to D3, D7).
- In the root's INTEGRATION.md: the "PDF import contract" (its Phase 6a and 6b blocks), the "Paper PDF contract (0095)" and the "Learning content contract (0093)" (the file store, signed addresses, the seed bundle's `backup/v<N>/`).

Where things stand.
- Phase 6 is complete. Phase 6a is committed (api d672fe6 and 22092df, admin bd5598ca, learner 54a2b56, writer acd436c, root 022f838); 6b is committed if the owner said so, and the status header names its hashes. Phase 6 left in place:
  - Tables in the question and the line after its statements, drawn in every PDF edition (`CODE_VERSION` 3), the paper editor, the admin and the learner.
  - `content { formula, table, figure }` on every question (`src/common/question-content-flags.ts`). `figure` is always false so far; `contentFlagsFrom` is where it gets set.
  - `WORDS_ONLY_CONTENT_FILTER` already leaves figure questions out of learning content.
  - The admin's `QuestionContentTag` ("Figure" goes beside "Table") and Telegram's `has_table`.
  - Prompt `pdf-import-v6` (tables read). `skipReasonOf` still skips `has_figure` and `has_diagram`.
- Phase 6 findings to carry over:
  - Store rich nodes in the shape TipTap writes them (cells with their default attrs). A stored node that never equals the editor's copy re-ran an editor effect on a torn-down editor until 6a guarded it.
  - In Typst, `block(above, below)` around `layout()` loses its spacing; use `v()`.
- Known leftovers that belong to this phase (qbank-api/doc/07-future-work.md): on 092/2025, formulas drawn as paths skip as `has_diagram` (Q43, Q54, Q56), and Q53 with them. The other two leftovers there (125's raised line, 176's stamp) are not this phase's.
- The stack runs this branch. Rebuild it after every phase, the owner's standing word: qbank-deploy/scripts/local.sh up -d --build with the services that changed.

Branch. pdf-import-round-5-2026-12, in each repo's own folder (qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, the root).
- No git worktrees, and no copies under scratchpads/.
- Check git status everywhere first, and leave other sessions' work alone. Another session commits to qbank-api and the root on this branch too, and an untracked root handover (question-paper-pdfs-migration-start.md) is not this phase's.
- Stage only this phase's files, by name, and read every commit's --stat.
- No sed -i over a glob. In a node patch script, never s.replace(a, b) with a string b; use split(a).join(b). Several files are CRLF, so make a patch script line-ending aware.

What Phase 7 does (the roadmap's boxes are the list):
- A `figure` node, `{ assetKey, width }`, with its picture in the store under `questions/figures/<hash>.png`. Its plain mirror is "[figure]", and it adds nothing to the fingerprints.
  - The parser proposes the box (`geometry.figure`).
  - `POST /pdf-imports/:id/items/:number/figure { page, rect }` cuts it, on Phase 4's crop dialog.
  - Prompt `pdf-import-v7` places a `[figure]` marker; accept puts the figure there, else after the stem.
  - Picture options are skipped as `has_figure_options`.
- The PDF:
  - The drawing process reads each figure from the store into its cache.
  - `paper.typ` draws it at its width, capped to the column, in every edition.
  - A missing figure fails the draw with a named error that Preview shows, never a blank.
  - The figure's bytes go into the kept file's hash, and `CODE_VERSION` goes to 4.
  - Memory is measured with the heap capped at 400 MB.
- The admin's renderer, the paper editor and the learner draw it from a signed address. The learner's read is public and cacheable, for published questions only.
- The questions seed export carries `questions/figures/*` with a backup copy.
- Where it shows (R5-11 to R5-18):
  - `content.figure`;
  - Telegram's `has_figure` (on /api/config, with the admin's mirror and copy, and the manifests);
  - no option entities;
  - figure questions out of fact cards, verdicts, key checks and explanations (kept for the classifier), with each stage's selection and price asking the flag;
  - the "Figure" tag;
  - learning content (already filtered);
  - the editor's page breaks counting the stored height;
  - the writer keeping the node on save.

Spend: Phase 7 calls a model for its v7 sample reads (Terra, about $0.002 a question). Price the sample first and put the number to the owner before spending. The exit names a has-figure question from 066 and one from 011.

How to run it:
- Open with a brief (what, why, how, where it sits, its spend) and put every decision to the owner in the picker, recommended first. Likely questions:
  - whether to split it like Phase 6, into 7a (the bank's figure everywhere) and 7b (extraction);
  - the figure's width default and its cap;
  - whether the learner's public figure read is cached by the browser for a day or an hour.
- Checks:
  - `pnpm run build` and lint in the API.
  - `pdf:probe` over the 54 papers (no model), with 5,400 of 5,400 found.
  - `probe:paper-downloads` over a copied database: a figure question in every edition, and a missing figure named.
  - `probe:pdf-import` on a short sample.
  - `probe:learning-content` (the file store is shared).
  - `check:drift` and `check:copy` in the admin, the learner and the writer; the three apps build; the admin's `check:bundle`.
- The branch API runs on port 5055 over a copy of the stack's database. Make the copy with mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container.
  - Never load qbank-api/.env.local, which holds the OpenAI key and the real SMS sender. Pass the settings explicitly, with the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`, every queue off, and the key only for an agreed paid read (and delete any file holding it after).
  - A walk script that requires the API's packages needs NODE_PATH or createRequire on qbank-api.
  - Port 5199 is held by another session's dev server; 5197 worked.
  - Stop only what you start (vite children outlive their tasks: check the ports), and drop the copy.
- Docs in the same change:
  - API: doc/02-modules.md and doc/03-data-model.md.
  - Admin: the feature docs and the shared-atoms manifest.
  - Learner: the renderer's docs.
  - Root: INTEGRATION.md.
- Close:
  - Tick the boxes and the status header.
  - Rebuild the stack.
  - Report.
  - Write docs/roadmaps/handover/pdf-import-round-5-phase-8.md.
  - Stop.

Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
