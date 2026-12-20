# Handover: PDF extractor round 5, Phase 9 (the walk and a pilot)

Paste the prompt below into a fresh session started at the workspace root.

---

Start Phase 9 of the PDF extractor's round 5: the walk of every board on the stack rebuilt from the branch, the "where it shows" surfaces, four new papers and two old papers end to end, the probes, the figures, and the merge on the owner's word. Read these first; the repo file is the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md: the status header, R5-1 to R5-18, Phase 9's boxes, and Phase 8's "The exit as run" and "Found on the way".
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md, and decision 0051's amendment of 2026-12-20 (the seed manifest takes unclassified and topic-only rows).
- The "PDF import contract" in the root's INTEGRATION.md, its Phase 8a and 8b blocks.
- The admin's docs/features/pdf-extractor.md, its round 5 sections.

Where things stand.
- Phases 0 to 8b are built. 8b is committed if the owner said so; the status header names the hashes. Its parts: the admin's compare mode (Check against the bank on the upload dialog and on a published original's row, the compare card from board S, the segments Differs | Same | Corrected | Kept | Skipped | Failed, the Differ tile, 10 MB), the exit on the stack (010/2023 and 029/2021, 65 questions corrected in place), `questions.bulk.v4.json` with the manifest re-hashed, and the seed manifest relaxed (P8b-5).
- The stack runs the branch's `api` and `web` as 8b left them (both rebuilt on 2026-12-20). Rebuild whatever a fix changes: `qbank-deploy/scripts/local.sh up -d --build api web`.
- The stack's bank holds the exit's corrections and two closed compare imports (010/2023, 029/2021) on Review › PDF drafts › Reviewed.

Branch. pdf-import-round-5-2026-12, in each repo's own folder (qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, the root).
- No git worktrees, and no copies under scratchpads/.
- Check git status everywhere first, and leave other sessions' work alone. The untracked root handover question-paper-pdfs-migration-start.md is not this phase's.
- Stage only this phase's files, by name, and read every commit's --stat.
- No sed -i over a glob. In a node patch script, never s.replace(a, b) with a string b; use split(a).join(b). Several files are CRLF, so make a patch script line-ending aware.

What Phase 9 does (its boxes are the list):
- Every board walked on the stack as the superadmin and a vendor admin, in Light and Black, at 1280 and 1440: M (crops), N (unmarked), P (crop again), Q (the sheet), R (the print), S (compare), T (the learner).
- The "where it shows" surfaces with a statement question (`number` style, with an after line) and a table question (R5-11 to R5-18; no figure question): a Telegram quiz post's report on the development bot naming `has_table`; the knowledge graph with none of the three as an entity; Review › Concepts and Explanations, `FactsList` and Patterns' forecast with the tags; learning content's In the bank and plan editing with the tags, a note's PDF and text edition without the table questions; the paper editor's pages against the PDF's; the writer app saving one of its own questions unchanged.
- Four new papers from NEW_PAPERS and two old papers run end to end, each published and downloaded in every edition as a staff member and a learner, a batch, one Telegram PDF post on the development bot, each file opened in a PDF viewer with its labels, after lines and tables checked and its text copied out.
- The probes: `probe:pdf-import --full`, `probe:pdf-compare`, `probe:paper-downloads`, `probe:paper-attempts`, `probe:pipelines`, `probe:learning-content`, `check:isolation`, and `check:drift` in the admin, the learner and the writer.
- The figures written down: furniture in the crops before and after; the share of questions that were skipped and are now imported; the spend against the preview.
- Merged into the trunks on the owner's word.

Two things 8b left for this phase:
- `probe:pdf-import` on 066_2026's first three pages passes 58 of 60: the third accept (`acc3` in `src/scripts/probe-pdf-import.ts`, after the editor document is saved) answers 400, which the probe does not print, so the two checks of the editor document fail. Print the body on a failure, find the cause (the candidate filter takes an item with a mark and four options; a 400 is the accept route's validation), and fix the probe or the route.
- `pdftotext` from MSYS2 reads no Malayalam out of a Mandaram paper on this machine (numbers and labels only), and there is no `pdftoppm`. 8b checked the corrections in the learner's render documents and looked at pages through pdf.js in `qbank-api/work/r5p8b/render-pdf.local.mjs` (ignored; run it from `qbank-admin`, whose node_modules hold pdfjs-dist). The two Playwright walks of 8b are beside it, `walk-8b.local.mjs` and `walk-8b-stack.local.mjs`, run from `qbank-admin` too. For Phase 9's "text copied out", use a real PDF viewer, or install poppler with pdftoppm.

Also found in 8b, not this phase's to fix but worth the owner's eye: the bank holds 5 questions of 029/2021 the commission deleted (the print marks 7 deletions and the bank has 98 questions); and the pilot's 75 accepted questions sit on papers that are not in `exam-papers.bulk.v3.json`, so a fresh seed from v4 creates 14,858 questions, not 14,933, until the paper seed is exported too (the pilot's export, the owner's).

Spend: `probe:pdf-import --full` about $0.20, the four new papers about $0.20 each, the two old papers about $0.20 each, one Telegram quiz run nothing: about $1.40. Price it first and put the number to the owner before spending.

How to run it:
- Open with a brief (what, why, how, where it sits, its spend) and put every decision to the owner in the picker, recommended first.
- The branch API runs on port 5055 over a copy of the stack's database for anything that writes. Make the copy with mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container.
  - Never load qbank-api/.env.local: start the API from another folder, or pass OPENAI_API_KEY= (empty) and OTP_PROVIDER=console on the command line, which dotenv does not override. Pass the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`.
  - Pass the key only for an agreed paid read, in the environment, never in a file.
  - Port 5199 is held by another session; 5197 worked. Stop only what you start (vite children outlive their tasks: check the ports), and drop the copy.
- Docs in the same change: the roadmap's Phase 9 boxes and status header, INTEGRATION.md's status line for the round, the root CLAUDE.md pointer, and whatever a fix touches.
- Close: tick the boxes and the status header, rebuild the stack, report, write nothing further (Phase 9 is the last), and stop. The merge is the owner's word.

Commit only on the owner's word; nothing is pushed. No em dashes in any string a reader sees.
