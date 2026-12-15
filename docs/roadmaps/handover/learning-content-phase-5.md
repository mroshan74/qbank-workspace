We are continuing **learning content, the fresh build**: model-written, person-reviewed Malayalam revision notes drafted from the bank in waves from a subject's note plan, as topic notes and concept notes together, reviewed in a TipTap editor, published as a PDF and a text edition, and linked from questions, concepts and the knowledge graph. **Phases 0 to 4 are complete. Next: take the owner's prompt changes from the four exit notes (E2, `lc-note-v3`), then open Phase 5: the admin's lists and runs, with its design rounds.**

## Read first, in this order

1. `qbank-api/doc/roadmaps/learning-content.md`: the authority. Read:
   - the status header
   - decisions A1 to A13 (A3: every round's decisions go to the owner **in the interactive picker**; A5 spend; A13 design in two levels, every page its own confirmed design round before code)
   - Phase 1's picks B1 to B12 (the menus, Review › Notes, the plan with both kinds of note, Draft notes priced, the run drawer and the budget)
   - Phase 4's picks E1 to E9 and its "Met, with one miss" section (the four notes, the decode fault and the lost drawings, E3 settled, the spend against the price)
   - Phase 5's round, tasks and exit
2. `qbank-admin/docs/roadmaps/learning-content-ui.md`: the admin's side of Phases 5, 6 and 8, the boards' link, and what Phase 5 still owes for the fourth pipeline (its gate in `src/lib/pipelinesAccess.js`, its run drawer in `PipelineRunDrawer.jsx`, `promptGroups.js`, `PipelinesTable.jsx`).
3. The "Learning content contract (0093)" in the root `INTEGRATION.md`, and `qbank-api/doc/02-modules.md` § LearningContentModule, for every route the screens read: the plans, `/drafts/preview` and `/drafts`, `/runs/:id/items`, stop and retry, `/settings`, and Pipelines' fourth source with the `notes` review kind.
4. The four exit notes as stored: https://claude.ai/artifact/A8YgFJxbm5PzjHCwt32myM
5. The project rules: the root `CLAUDE.md`, `qbank-admin/CLAUDE.md` and `qbank-admin/DESIGN.md` §6.13, and the memories on design boards matching the built admin and decisions through the picker.

## Where things stand

- **Branch:** `learning-notes-2026-12` in `qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer` and the root, in the main folders. Nothing is pushed.
- **Phase 4** (2026-12-15):
  - **The pipeline:** five stages (`draft` on `lc-note-v2` with the bank's facts cited by id per block, `closing` with one web search, `pictures` from Commons with the `lc-look-v2` look, `diagrams` on gpt-image-2.6-flare, `labels`), Batch or Queue with a 30-minute watchdog, stop and retry, a $50 monthly budget that warns, learning content as Pipelines' fourth source with a `notes` review kind, and stand-in presets. `probe:learning-drafts` 52 of 52.
  - **The four exit notes:** Acids and Bases with Water (S6), Kerala National Parks with Idukki District (Geography), stored as drafts on the stack (`learning_notes`, two drafting runs in `learning_runs`). Their 14 pictures are in the stack's `qbank-learning-content` volume and in `qbank-api/data/learning-content/store` (ignored).
  - **Fixed on the way:** an image model's PNGs carry Content Credentials (a `caBX` chunk) that the picture decoder cannot read, so a PNG keeps only its picture chunks before the redraw; and every paid call is now recorded the moment it answers. About $0.35 of drawings went unrecorded before the fix and are in the ledger as an estimate.
  - **E3 settled:** a one-line Batch on `/v1/images/generations` completed in 32 seconds, so diagrams may move to Batch at the pilot's round.
  - **The miss:** recorded spend $0.572 against $0.723 priced, 21% under, just outside the 20% band; diagrams ran at 1.25 a note against the 1.8 the price assumes. `DRAFT_ESTIMATE` is left as it is until the pilot measures more notes.
- **Spend so far:** about $1.21 of the $20 cap.
- **Where the plans and notes live:** the stack's database. A database rebuild loses them until Phase 9 exports the bundle (re-making both plans costs about $0.27, the four notes about $0.60).
- **The owner's R2 bucket exists; its keys are not on this machine.** Never test against it until the owner has put them into `qbank-deploy/.env.local` and says it is ready.

## First: the owner's prompt changes (E2)

The owner said their content prompt changes come from reading generated notes. Before Phase 5's design rounds:
1. Ask the owner, in the picker, whether they have read the four notes and want to give their changes now, later, or none.
2. If now: take each change in their words. Say for each whether it changes what the model returns; if so, it needs a block type in `note-document.ts`, `learningBlockType`, the converter and, later, the editor (C11).
3. Write `lc-note-v3` as `lc-note-v2` plus the changes, in `qbank-api/src/learning-content/prompts/note-prompts.ts` (`lc-note-v2` stays frozen, it has been sent), with the probe's prompt checks updated.
4. Redrafting the four notes on v3 is a paid run (about $0.60 in Queue, $0.53 in Batch now that diagrams may go in Batch): price it and ask first.

## Phase 5 in short (the roadmap has the full list)

- **Design rounds first (A13), one a page, each confirmed by the owner on the canvas before it is coded:** Plans and a plan with the Draft notes dialog; Notes and Review › Notes with the Inbox row; the run drawer and the budget section. Each board is drawn on the admin as built, measured on the running app, with every state, empty state, error and role.
- **Then the screens:** the enums mirrored, the menu group, Plans and a plan with Draft notes, Notes, Review › Notes and its Inbox row, the run drawer in Pipelines and the fourth pipeline on Runs, the budget in Settings › Platform.
- **Exit:** walked on the stack as the superadmin, a vendor admin, a reviewer and a customer, with the flag on and off, in Light and Black, at 1280 wide.

## How to work

1. **Open with the discussion round, before any code (A3).** Write the brief, and put each decision to the owner in the interactive picker: one question a choice, the recommended option first and marked "(Recommended)", up to four a step. Record the answers as F1, F2 and so on in the API roadmap and the admin's UI roadmap.
2. **Then build, one phase only.** Tick boxes only when the work is done and its docs are updated in the same change.
3. **Spend:** any paid run is priced first and run only on the owner's yes in the picker; record each in the ledger.
4. **Closing the phase (A4):** commit each touched repo with a meaningful message, staging only the phase's files by name; check the stack's queues, then rebuild with `qbank-deploy/scripts/local.sh up -d --build`; report, give the change summary and the next phase's handover prompt (filed in `docs/roadmaps/handover/`). Never push.
5. **Cautions:**
   - **The stack's api now runs the drafting worker** (`LEARNING_CONTENT_QUEUE_ENABLED` defaults on) beside the classifier queue and holds the OpenAI key. It works only runs a superadmin starts, but a branch API on :5055 over the same database runs one too: two workers would race on a started run. Start drafting runs on one API only, and keep the branch API's worker off (`LEARNING_CONTENT_QUEUE_ENABLED=false`) unless it is the one drafting.
   - **Queues and secrets:** never print `.env` values, and never copy over `qbank-deploy/.env` or `.env.local`. The stack's JWT secret and seed superadmin are in `compose.local.yml`; read them into the environment without printing.
   - **The local stack sends real SMS:** call no `/auth/mobile/*` route from scripts.
   - **The probes** (`probe:learning-drafts`, `probe:learning-plans`, `probe:learning-content`) refuse or clean up after themselves and plan S1 and S4 by default; keep the pilot's S6 and Geography out of every probe.
   - **Edit scripts:** never pass text with `$` to `String.replace` as the replacement; insert by slicing. Keep each file's line endings.
6. **Copy rules:** pnpm only. No em dashes in any string a reader sees, API exception messages included.

Start by reading the files above, then ask the owner about E2's prompt changes in the picker, then give me Phase 5's brief and put its decisions to me in the picker.
