# Handover: PDF extractor round 5, the Phase 9 findings

Paste the prompt below into a fresh session started at the workspace root.

---

Brief me on the findings of the PDF extractor's round 5 Phase 9 pilot, check each one against the code and the stack, discuss each with me in the picker, and fix the ones I say to fix. Read these first; the repo files are the authority:
- The findings note, qbank-api/doc/to-dos/pdf-import-round-5-phase-9-findings.md (findings 1 to 8; 7 is already fixed).
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md: the status header, Phase 9's picks P9-1 to P9-4, its boxes, and "The pilot as run".
- The decision, qbank-api/doc/decisions/0096-pdf-import-round-5.md, and 0088 (the import's rules: geometry sets the answer, the model only transcribes; a sent prompt is frozen, changed by adding a version).
- The "PDF import contract" in the root's INTEGRATION.md, its Phase 9 block.

Where things stand.
- Phases 0 to 9 are committed on the branch `pdf-import-round-5-2026-12` (Phase 9: api c9373c6 and fcbd8b7, admin 801f91e6, root 7209a5d and the commit that filed this handover). Nothing is pushed; the merge into the trunks waits for my word.
- The stack runs the branch's `api` and `web`. Its bank holds the pilot: four new papers published (109, 122, 064 and 174/2025, 382 questions), two old papers corrected in place (041/2024, 118/2022, 37 questions), 083/2025's import closed by Delete unmarked. The new papers are out of any seed export until I review them.
- Still open from Phase 9 and not this session's unless I say so: the Telegram quiz report and PDF post on the development bot, one file in Acrobat (mine), the Table tag on Review › Explanations on screen, learning content's panels, and the writer app's save of one of its own questions.

The findings, in short (the note has the evidence):
1. The model writes a spelling question's deliberate misspellings correctly, so a drafted question can have two right options (122/2025 Q89, Q88; 109/2025 Q91, Q93; 174/2025 Q100). Proposed: a prompt version that copies a spelling or form question's options letter for letter, and a check in code that flags such a stem.
2. Other misreads: about 8% of the new drafts were corrected against their crops, mostly proper nouns, five whole-word substitutions. Above 0088's 3% prompt-revision bar.
3. Bold is never read; once the model wrote `**never**`, stored as literal asterisks. Proposed: bold and underline marks in a prompt version and in `toContentField`.
4. Upper-case roman labels (I, II, III) draw as (i), (ii), (iii) while the options quote them in upper case. Proposed: a fourth `statementLabelStyle`, which crosses every renderer (the API, the PDF in every edition, the admin, the learner, Telegram) and both drift manifests.
5. The parser undercounts a statement list with bare labels (`i.`, `I`, `1.`) by one: 11 checks over three papers, the model right each time.
6. Compare mode cannot check the 2,308 English-medium questions on bilingual prints: the print side is the Malayalam, so every field differs. Proposed: compare against the print's English (the text layer, `textLayerDraft`) when the bank question is English-medium, or refuse it with a reason.
7. Fixed: the editor's pages now come to the PDF's or one to four more.
8. Smaller things: 083/2025 is unannotated; the rule for a print's own typos (copy it or write the right word) is mine to set; Review › Explanations has no filter by question; a crop sometimes carries a few pixels of the next question; the old papers' print questions not in the bank were held back.

How to run it:
- Open with a brief: for each finding, what it is, why it matters, what checking it takes, the fix you propose, where it sits (which repos, which renderers), and what it would cost (paid reads named before any are made).
- Check each finding against the code and the stack yourself before proposing (measure, do not estimate). Put every decision to me in the picker, recommended first, a few findings a round.
- Fix only what I say to fix, on the same branch in each repo's own folder (no worktrees, no copies under scratchpads/). Check git status everywhere first and leave other sessions' work alone; the untracked root handover question-paper-pdfs-migration-start.md is not this one's.
- A prompt change is a new version; a new enum crosses `/api/config`, the admin's mirror and the learner's and writer's drift manifests in the same change; anything that changes what a question prints changes the page model, the template and `CODE_VERSION` (R5-5).
- Anything that writes runs on the branch API on port 5055 over a copy of the stack's database (mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*" inside the mongo container), never loading qbank-api/.env.local (pass OPENAI_API_KEY= and OTP_PROVIDER=console, TELEGRAM_BOT_TOKEN= and every queue off on the command line), the stack's JWT_SECRET from `docker exec qbank-local-api-1 printenv JWT_SECRET`. Pass a key only for an agreed paid read, in the environment. Stop only what you start; drop the copy.
- The walks and scripts of Phase 9 are in qbank-api/work/r5p9/ (ignored; run Playwright ones from qbank-admin); the review sheets and crops are under work/r5p9/review/.
- Docs in the same change: the findings note (mark each finding decided or fixed), the roadmap, INTEGRATION.md and the root CLAUDE.md where a seam moves, and each touched repo's own docs. Stage only your files, by name, and read every commit's --stat. No sed -i over a glob; in a node patch, split/join rather than replace with a string; several files are CRLF.
- Rebuild the stack's changed services after each fix (qbank-deploy/scripts/local.sh up -d --build <service>).

Commit only on my word; nothing is pushed. No em dashes in any string a reader sees.
