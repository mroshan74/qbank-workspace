We are continuing **learning content, the fresh build**: model-written, person-reviewed Malayalam revision notes drafted from the bank in waves from a subject's note plan, as topic notes and concept notes together, reviewed in a TipTap editor, published as a PDF and a text edition, and linked from questions, concepts and the knowledge graph. **Phases 0 to 3 are complete. Open Phase 4: the drafting pipeline and its cost.**

## Read first, in this order

1. `qbank-api/doc/roadmaps/learning-content.md`: the authority. Read:
   - the status header
   - decisions A1 to A13 (A3: every round's decisions go to the owner **in the interactive picker**; A5 spend; A6 what is kept; A10 one OpenAI client and one price table)
   - R2 (Batch) and R4 (Commons)
   - Phase 2's picks C1 to C11 (C1 the TipTap tree, C3 facts by the bank's rows, C11 the owner's prompt changes)
   - Phase 3's picks D1 to D9 and its "Met" section (the two approved plans and their first waves)
   - Phase 4's round, tasks and exit
2. `qbank-api/doc/decisions/0093-learning-content.md`: "Generation cost: Batch and Queue, and a full run", "Generated in waves, not all at once" and "The fresh build (2026-12-15)".
3. The "Learning content contract (0093)" in the root `INTEGRATION.md`, and `qbank-api/doc/02-modules.md` § LearningContentModule. Together they say what Phases 2 and 3 built:
   - the note's document and the converter from `notes-v5` (`helpers/note-document.ts`, `helpers/note-from-v5.ts`)
   - the plans, their waves and `learning_runs`
4. The project rules:
   - the root `CLAUDE.md`
   - `qbank-api/CLAUDE.md`: question intelligence rules 8 and 11 (a paid stage's prompts frozen once sent, "already done" by prompt version and input hash); the learning content rules under "Learning content's files"; the config exposure and permissions sync rules

## Where things stand

- **Branch:** `learning-notes-2026-12` in `qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer` and the root, in the main folders. Nothing is pushed.
- **Phase 3** (2026-12-15):
  - **The plans:** S6 Science & Technology (67 notes, 59 topic and 8 concept) and S2 Geography (52 notes after one merge, 44 topic and 8 concept) were planned on GPT-6.1 Terra and approved by the owner. Each has a first wave of 25: 18 topic notes and 7 concept notes, none borrowed.
  - **Where they live:** the stack's database (`learning_note_plans`, `learning_runs`). A database rebuild loses them until Phase 9 exports the bundle.
  - **Plan runs** are a small in-process run of `kind: plan`. Phase 4 grows `learning_runs` into the drafting runs (Batch or Queue, the watchdog) and the Pipelines source (decision 0090, rule 4).
- **Spend so far:** $0.2656 of the $20 cap.
- **The owner's R2 bucket exists; its keys are not on this machine.** Never test against it until the owner has put them into `qbank-deploy/.env.local` and says it is ready.
- **References, read only:** `learning-content-2026-12`, `poc/learning-content`, `poc/learning-content-waves`.
  - Read them with `git show <branch>:<path>`. Never check one out, merge it or commit to it.
  - The drafting code on `learning-content-2026-12`:
    - `src/learning-content/services/drafting.service.ts`, `draft-stages.service.ts`, `draft-worker.service.ts`, `draft-input.service.ts`, `picture-sources.service.ts`, `note-extras.service.ts`, `learning-pipeline.service.ts`
    - `helpers/draft-input.ts`, `helpers/note-content.ts`
    - `prompts/note-prompts.ts`, `prompts/note-prompt-texts.ts`, `prompts/extra-prompts.ts`
    - `schemas/learning-run-item/`, `schemas/learning-settings/`
  - Port only what serves the outcome (A2). The note is now the TipTap tree (C1), so the reference's own note format goes.

## Phase 4 in short (the roadmap has the full list)

- **The stages:** `draft` (topic and concept, one source of facts, R7 and C3), `closing` (Queue only, at most one search), `pictures` (Commons, then `lc-look-v2`), `diagrams` and `labels`.
  - Each stage is priced first, with its prompts frozen once sent.
  - Each reads "already done" by prompt version and input hash.
  - Each writes the note through the converter into the TipTap tree.
- **Image generation** in the one OpenAI client, and the gpt-image price in `src/common/openai-prices.ts` with the date it was read. Nothing names gpt-image-1.
- **Runs:**
  - Batch or Queue, with a watchdog that finishes a stalled batch in Queue (R2)
  - stop and retry
  - the month's spend against the budget, which warns and never blocks (A5)
- **The Pipelines source** (`learning_content`, its `pipelineId` value with the mirrors) and a `notes` review kind.
- **Stand-in presets** for every check that should spend nothing.
- **Exit:**
  - 4 notes (2 topic, 2 concept, linked) drafted for real from the approved plans, every check in code passing
  - the spend within 20% of the price

## How to work

1. **Open with the discussion round, before any code (A3).**
   - Write the brief: what the phase builds, why and how, what each reference did here and learned, and the choices with options, a recommendation and the cost.
   - **Put the decisions to the owner in the interactive picker:** one question a choice, the recommended option first and marked "(Recommended)", up to four a step.
   - The round's questions are in the roadmap:
     - the topic and concept prompts (`notes-v5` with W-D7, the one-source-of-facts rule)
     - **the owner's own changes to the content prompts (C11):** ask what they are before porting, and whether any changes what the model returns (then the node types and the converter change too, as a schema entry and a converter case)
     - diagrams in Batch
     - the watchdog's time
     - the closing block's search (one, Queue only, or none)
     - the budget's warning
     - which 4 notes from the two first waves make the exit
   - Record the answers as E1, E2 and so on in the roadmap.
2. **Then build, one phase only.** Tick boxes only when the work is done and its docs are updated in the same change.
3. **Spend:** the 4 real notes (about $0.70) are priced first and run only on the owner's yes in the picker. Record each run in the ledger.
4. **Closing the phase (A4):**
   - Commit each touched repo with a meaningful message, staging only the phase's files by name.
   - Check the stack's queues, then rebuild with `qbank-deploy/scripts/local.sh up -d --build` (plus the seed step if seed data changed).
   - Report, give the change summary and the next phase's handover prompt (filed in `docs/roadmaps/handover/`).
   - Never push.
5. **Cautions:**
   - **Queues and secrets:**
     - The stack's api holds the OpenAI key with the classifier queue on: check the queues before `up`.
     - Never print `.env` values, and never copy over `qbank-deploy/.env` or `.env.local`.
     - The stack's JWT secret and seed superadmin are in `compose.local.yml`; read them into the environment without printing.
   - **The local stack sends real SMS:** call no `/auth/mobile/*` route from scripts.
   - **Where to verify:**
     - Over HTTP on the stack (127.0.0.1:8080), or on a branch API on :5055 over the stack's database (`mongodb://127.0.0.1:27018/qbank`).
     - Run it from a folder with no `.env`, with every queue off, and no key unless a priced run is approved. Stop it as soon as the paid run ends.
     - Phase 3 did this with a small launcher that reads the compose values and, only when asked, the key from `.env.local`, into the child's environment.
   - **The probes** (`probe:learning-plans`, `probe:learning-content`) refuse or clean up after themselves. `probe:learning-plans` plans S1 and S4 by default; keep the pilot's S6 and Geography plans out of every probe.
   - **Edit scripts:**
     - In a Node edit script, never pass text with `$` to `String.replace` as the replacement (`` $` `` inserts the text before the match): insert by slicing.
     - Keep each file's line endings; most API docs and `enums.ts` are CRLF.
     - `sed -i` in Git Bash keeps them, but check.
6. **Copy rules:** pnpm only. No em dashes in any string a reader sees, API exception messages included.

Start by reading the files above, then give me Phase 4's brief, and put its decisions to me in the picker.
