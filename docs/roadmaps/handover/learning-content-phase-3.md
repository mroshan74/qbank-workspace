We are continuing **learning content, the fresh build**: model-written, person-reviewed Malayalam revision notes drafted from the bank in waves from a subject's note plan, as topic notes and concept notes together, reviewed in a TipTap editor, published as a PDF and a text edition, and linked from questions, concepts and the knowledge graph. **Phases 0, 1 and 2 are complete. Open Phase 3: the note plan, topic and concept notes together.**

## Read first, in this order

1. `qbank-api/doc/roadmaps/learning-content.md`: the authority. Read the status header, decisions A1 to A13 (A3: every round's decisions go to the owner **in the interactive picker**), R7, Phase 2's picks C1 to C11 (C3 facts by the bank's rows, C11 the owner's prompt changes), and Phase 3's round, tasks and exit.
2. `qbank-api/doc/decisions/0093-learning-content.md`, "Generated in waves, not all at once" and "The fresh build (2026-12-15)".
3. The "Learning content contract (0093)" in the root `INTEGRATION.md`, and `qbank-api/doc/02-modules.md` § LearningContentModule: what Phase 2 built (the plan's shape in `src/learning-content/schemas/learning-note-plan/`).
4. The project rules: the root `CLAUDE.md`, `qbank-api/CLAUDE.md` (question intelligence rules 3 and 8: one pattern model, one corpus query, only previous-year original papers; the config exposure and permissions sync rules).

## Where things stand

- **Branch:** `learning-notes-2026-12` in `qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer` and the root, in the main folders. Nothing is pushed.
- **Phase 2** (2026-12-15): the note as the TipTap tree in three copies, facts cited by `question_cards` and `question_explanations` ids, a shared picture library, the file store on disk or R2 (SeaweedFS stand-in, `--profile s3`), the upload, the flag and four permissions, eighteen enums. `probe:learning-content` 116 of 116 on the disk, the stand-in and the rebuilt stack; isolation 392 of 392.
- **Spend so far:** $0.00 of the $20 cap.
- **The owner's R2 bucket exists; its keys are not on this machine.** Never test against it until the owner has put them into `qbank-deploy/.env.local` and says it is ready.
- **References, read only:** `learning-content-2026-12`, `poc/learning-content`, `poc/learning-content-waves`. Read them with `git show <branch>:<path>` (the planner: `src/learning-content/services/note-planner.service.ts`, `plan-input.service.ts`, `helpers/plan-*.ts`, `prompts/plan-prompts.ts`). Never check one out, merge it or commit to it. Port only what serves the outcome (A2), and check the planner's input against the trunk's pattern snapshot (`PATTERN_SNAPSHOT_SHAPE` 6 on the trunk) and `pattern-corpus.ts` (`classification.topicId`) before porting it.

## Phase 3 in short (the roadmap has the full list)

- The planner and the split (`lc-plan`, `lc-split`, prompts frozen once sent, GPT-6.1 Terra, priced first), its input read through `PATTERN_CORPUS_FILTER` and the current snapshot.
- The checks in code: every question in exactly one topic note; links both ways (a topic note links a concept note when two or more of its questions carry it); the order; the first wave.
- The lookup by question and by concept (for Phase 8), indexed.
- Exit: S6 and Geography planned on the real model (about $0.40), S6's compared with the reference's approved plan; both approved by the owner, their first waves listed, the spend read back against the price.

## How to work

1. **Open with the discussion round, before any code (A3).** Write the brief: what the phase builds, why and how, what each reference did here and learned, and the choices with options, a recommendation and the cost. **Put the decisions to the owner in the interactive picker** (one question a choice, the recommended option first and marked "(Recommended)", up to four a step). The round's questions are in the roadmap:
   - the concept-note rule (asked 5 or more times, in 2 or more subjects; home is the subject with most questions)
   - one home across every subject's plan, so a concept note is planned once
   - how a wave mixes topic notes with the concept notes they link to
   - the plan's routes and edits
   - **the owner's own changes to the planner's prompts (C11)**: ask what they are before porting `lc-plan` and `lc-split`, and whether any changes what the model returns

   Record the answers as D1, D2 and so on in the roadmap.
2. **Then build, one phase only.** Tick boxes only when the work is done and its docs are updated in the same change.
3. **Spend:** the two real plans (about $0.40) are priced first and run only on the owner's yes in the picker; record each in the ledger.
4. **Closing the phase (A4):** commit each touched repo with a meaningful message, staging only the phase's files by name; check the stack's queues, then rebuild with `qbank-deploy/scripts/local.sh up -d --build` (plus the seed step if data changed); report, give the change summary and the next phase's handover prompt (filed in `docs/roadmaps/handover/`); never push.
5. **Cautions:**
   - The stack's api holds the OpenAI key with the classifier queue on: check the queues before `up`.
   - Never print `.env` values; never copy over `qbank-deploy/.env` or `.env.local`. The stack's JWT secret and seed superadmin are in `compose.local.yml`; read them into the environment without printing.
   - The local stack sends real SMS: call no `/auth/mobile/*` route from scripts.
   - Verify over HTTP on the stack (127.0.0.1:8080) or a branch API on :5055 over the stack's database (`mongodb://127.0.0.1:27018/qbank`), run from a folder with no `.env`, no key unless a priced run is approved, every queue off.
   - In a Node edit script, never pass text with `$` to `String.replace` as the replacement (`` $` `` inserts the text before the match): insert by slicing. Keep each file's line endings.
6. **Copy rules:** pnpm only. No em dashes in any string a reader sees, API exception messages included.

Start by reading the files above, then give me Phase 3's brief, and put its decisions to me in the picker.
