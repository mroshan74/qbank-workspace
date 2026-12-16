We are continuing **learning content, the fresh build**. **E10 and E11 (the drafting changes before the pilot) are complete; Phase 7 (the PDF and text edition) continues in its own session.** This prompt is for that session, or for whichever session opens the pilot's round (Phase 9): what E10 and E11 changed that the PDF, the pilot and the reviewer must handle. Read it beside `learning-content-phase-7.md`.

**What E10 and E11 changed** (the API roadmap's Phase 4, "E10 and E11's round"; `qbank-api` 97cb8f1, root's commit after it; decisions E10a to E10e, E11a to E11f, all taken in the picker):
- **Drafts now use `lc-note-v3`.** A step longer than about 80 Malayalam words or 4 points is split in two. A note runs 3 to 7 sections (was 3 to 5), with up to 2 tables (was 1). Events go in date order and processes as numbered points. The answer shape is v2's, so the converter and `note-document.ts` did not change. `lc-note-v2` is kept and no longer sent.
- **Pictures come from `lc-pictures-v2`:**
  - at least one picture after every section, with the rule against everyday items still first
  - the note's cap is the number of sections plus 2 (was 5)
  - for every photo, `illustration_en`: what to draw if no photo is found
- **A failed photo falls back**, in `photoOrFallback` in `services/draft-stages.service.ts`:
  1. a Commons search by the subject's words, up to 3 candidates looked at
  2. an AI illustration in the editor's illustration style (`ai_illustration` in the library)
  3. an empty figure place kept with what it asked for, for Look for a photo

  A real person or event (a story's subject, or a photo with no `illustration_en`) is never searched for or drawn. Wikimedia being down is not retried (E11d). The real-person check reads Wikidata, so with Wikimedia down an illustration is refused and the place stays empty.
- **A new check:** a section over 80 Malayalam words with no picture after it is named among the note's checks (`helpers/picture-floor.ts`). There is no page change: it shows in the existing Checks panel and summary drawer.
- **Pipelines** reads what a run sends from `CURRENT_DRAFT_PROMPTS`. Before, Prompts marked every prompt ever sent as current, and the stage list named `lc-note-v2` by hand.

**What this means for Phase 7 (the PDF):**
- **More figures, and new kinds.** Expect up to one picture per section, plus `ai_illustration` pictures beside photos and diagrams. Expect more **empty figure places** (`assetId: null`, with `commonsTitle`), which until now appeared only when Wikimedia could not be reached. The renderer and the layout check must handle an empty place. Recommend that it prints nothing and that Publish refuses or warns while one is left; put that to the owner as a decision.
- **Longer notes:** the sample's v3 notes ran 621 and 439 Malayalam words against 465 and 347, in 7 and 6 sections. Page counts and the R1 check (a heading in a page's last 15%, a box over 90% of a page) should be measured on v3 notes, not only the four v2 exit notes.
- **No v3 note is stored on the stack.** The sample was drafted on a copy, `qbank_e11`, dropped at the close; its page with pictures is https://claude.ai/artifact/NqyMyv4JJPEhTS6aAVAj5f. For a bake-off on a v3 note, draft one on a copy of the database (about $0.20, priced first, on the owner's yes) or use a test copy built by hand. The owner chose not to redraft the four exit notes (E10e). Their edited copies stay, and the owner edits them in the editor, so read their revision before writing anything.

**What this means for the pilot (Phase 9):**
- Price from the sample's figures. The two notes cost $0.3958 against $0.4688 priced: Water $0.2251, Kerala National Parks $0.1707. The ledger's pilot estimate is now 20 notes at $0.17 to $0.23. `DRAFT_ESTIMATE` (`draftOutputTokens` 5,500, `picturesUsd` 0.025, `illustrationsPerNote` 1) is still the first track's figures raised by hand; the pilot measures them.
- The cap's ledger stands at about $1.97 of $20.

**Where things stand:**
- Branch `learning-notes-2026-12` in six repos, nothing pushed. The stack was rebuilt from `qbank-api` 97cb8f1.
- Phase 7's own uncommitted lines are untouched: its round in the API roadmap, `qbank-admin/docs/roadmaps/learning-content-ui.md` and the root `CLAUDE.md` status.
- Probes at the close: `probe:learning-drafts` 61 of 61, `probe:learning-content` 127 of 127, `probe:learning-plans` 79 of 79, `probe:pipelines` 90 of 90 with the flag off.
- `probe:learning-extras` passed 40 of 40, after one first-run failure on "the photo is another Commons photo" (Look for a photo again, which E11 did not touch) that did not repeat. Note it if it comes back.

**Cautions (unchanged):**
- **Two APIs on one database both work a started drafting run.** Keep a branch API's `LEARNING_CONTENT_QUEUE_ENABLED=false` on the stack's database, and draft only on a copy (`mongodump --archive | mongorestore --nsFrom "qbank.*" --nsTo "<copy>.*"` inside the mongo container).
- **Pictures a copy makes land in `qbank-api/data/learning-content/store`.** Remove the copy-only ones before dropping it.
- **Flags and probes:** `probe:pipelines` needs the learning content flag off; in a copy that is `appsettings` key `feature-flags`, `value.overrides.learning-content`, read again after 30 seconds. `probe:learning-plans` and `probe:learning-drafts` need S1 and S4 free, which hold the owner's draft plans, so delete them in the copy only.
- **House rules:** never print `.env` values. No `/auth/mobile/*` from scripts. Keep S6 and Geography out of probes. No `$` in `String.replace` replacements. Keep line endings. pnpm only. No em dashes in any string a reader sees.

Start by reading the API roadmap's "E10 and E11's round" in Phase 4, then carry on with Phase 7 where its session left it, raising the empty figure place as a decision in the picker.
