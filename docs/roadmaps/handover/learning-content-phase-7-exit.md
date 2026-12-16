We are continuing **learning content, the fresh build** (decision 0093), on the branch `learning-notes-2026-12` in six repos, nothing pushed. **Phase 7 (the PDF and the text edition) is built and committed; three items close it.** This prompt is for the session that closes Phase 7, then opens Phase 8's round.

**Read first, in this order:**
1. `qbank-api/doc/roadmaps/learning-content.md`, Phase 7 (the picks H1 to H16, the bake-off, the design round, "The build") and Phase 8.
2. `qbank-admin/docs/roadmaps/learning-content-ui.md`, Phase 7 and the F8 row of Phase 5's picks.
3. The "Learning content contract (0093)" in the root `INTEGRATION.md`, its Phase 7 bullet.
4. `qbank-admin/docs/features/learning-content.md`, "Preview and Publish" and Gaps.

**What Phase 7 built** (`qbank-api` f797a11 and 331eb8e, `qbank-admin` a991cc91, root d7d1f73):
- **The admin draws the note's PDF in the browser with Typst** (typst.ts 0.7.0 pinned, H9), in `src/pages/learning-content/note-editor/pdf/`: `pageModel.js` (the tree to a page model), `note.typ` (the template: Manjari 11 pt, the foot the title and "n / N", no header, a picture that does not fit floated, Left and Right pictures beside the opening lines), `tex2typ.js`, `drawNotePdf.js` (one compiler a session, the fonts from `public/fonts/note-pdf/`), `layoutCheck.js` (pdf.js: a stranded heading, a box filling a page, a gap over a third of a page; warnings only, H10). `hooks/useNotePreview.js` runs it.
- **Preview** (Edit | Preview, then PDF | Text, Malayalam | English, Download), the warnings in Checks and the status bar, "This PDF" and "On Publish" in the Note panel; **Publish** opens `PublishNoteDialog`, which draws each edition, lists the files, uploads and shows what was stored.
- **The API:** `GET /notes/:id/text` (`helpers/note-text.ts`), `GET /assets/:id/print` (`helpers/print-picture.ts`, kept as `print` / `printEn`), `POST /notes/:id/publish` (multipart `revision`, `ml`, `en` once made; a real PDF of at most 20 MB, nothing else checked), the plain move from approved to published refused.
- **nginx (admin):** the `.wasm` served as `application/wasm`, immutable; the publish route alone takes 41m, every other 6m.
- **An empty figure place** prints nothing; approval is already refused while one is left, so a published PDF never has one.

**Measured:** the four notes on the rebuilt stack (Preview only, nothing written to them), no layout warning on any: Acids and Bases 6 pages, 740 KB; Water 4, 325 KB (English 4, 301 KB); Idukki District 4, 817 KB; Kerala National Parks 3, 496 KB. About 3 s a drawing in a fresh browser once the small copies exist (the first ask makes each copy from R2, 5 to 18 s a note). `probe:learning-content` 135 of 135, `probe:learning-extras` 40 of 40, isolation 392 of 392; the walk 17 of 17 on a copy (Water approved and published end to end, its Malayalam PDF read in order by `pdftotext`).

**Found at the close:** `pdf-lib` was a dev dependency, so the stack's API stopped at boot; moved to dependencies (331eb8e). The local probes could not show it: check the image's dependencies when a service imports a package for the first time.

**What closes Phase 7, in order:**
1. **The owner's look at every page of three notes** on the stack (open a note, Preview). Their findings are fixed in the template, each on their word.
2. **The Files column on Notes (F8).** Not drawn in the design round, so not built (A13). Draw a board on the canvas (https://claude.ai/artifact/4qNqXEV3NLNzHG1ZwhFnsk, a new board on the page `p7-pdf`, measured on the stack's Notes), confirm it in the picker, then build it.
3. **The GPT upload test (H8):** upload three notes' Typst PDFs to a GPT model and check it reads their text in order and answers from them; about $0.06 (the cap's ledger about $1.97 of $20). Price it first and run it only on the owner's yes, on PDFs drawn from the stack.
Then tick Phase 7's last boxes, the exit (published files served, extraction recorded, the layout check on every pilot note, the owner's look, the GPT result), and open Phase 8's round (links into the bank and the graph; its design round first, the 3D trial's worktree checked for the same files).

**How to work:** decisions in the picker, the recommended first; a page change only after its board is confirmed (A13); a paid call priced first and run only on the owner's yes; one phase at a time; commit on the owner's word, naming the files staged; rebuild with `qbank-deploy/scripts/local.sh up -d --build`; never push. Check the live version of a note's revision before writing to it: the owner edits the four exit notes in the editor. A branch API on the stack's database keeps `LEARNING_CONTENT_QUEUE_ENABLED=false`; publish only on a copy (`mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_p7.*"` inside the mongo container), and remove what a walk writes to `qbank-api/data/learning-content/store` afterwards. Never print `.env` values; no `/auth/mobile/*` from scripts; probes keep S6 and Geography out; no `$` in `String.replace` replacements; keep line endings. pnpm only; no em dashes in any string a reader sees.
