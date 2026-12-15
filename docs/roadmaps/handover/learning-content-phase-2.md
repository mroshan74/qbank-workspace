We are continuing **learning content, the fresh build**: model-written, person-reviewed Malayalam revision notes drafted from the bank in waves from a subject's note plan, as topic notes and concept notes together, reviewed in a TipTap editor, published as a PDF and a text edition, and linked from questions, concepts and the knowledge graph. **Phases 0 and 1 are complete. Open Phase 2: foundations, the data model, the store and upload.**

## Read first, in this order

1. `qbank-api/doc/roadmaps/learning-content.md`: the authority. Read the status header, decisions A1 to A13, research R1 to R7 (R3, R5 and R7 shape this phase), Phase 1's picks B1 to B12, and Phase 2's round, tasks and exit.
2. `qbank-api/doc/decisions/0093-learning-content.md`, especially its section "The fresh build (2026-12-15)".
3. `qbank-admin/docs/roadmaps/learning-content-ui.md`: the admin's picks and the shared look. Phase 2 builds no screens, but the data model must serve them: B3 and B4 (one plan with topic and concept notes, From other plans), B8 (a shared picture library), B9 (review marks per block) and B11 (links from questions and concepts).
4. The project rules: the root `CLAUDE.md`, `qbank-api/CLAUDE.md` (config exposure, permissions sync, the feature flags, the doc-sync table) and `INTEGRATION.md`.

## Where things stand

- **Branch:** `learning-notes-2026-12` in `qbank-api`, `qbank-admin` and the root, in the main folders. `qbank-deploy`, `qbank-learner` and `qbank-writer` cut theirs from `main` when this phase first touches them.
- **Phase 0** (the roadmap, 0093 ported) was committed in api 3f7e1e1 and root ffe315d.
- **Phase 1** (the overall look on the canvas https://claude.ai/artifact/4qNqXEV3NLNzHG1ZwhFnsk, every pick as recommended) was committed in api c58b12e, admin 295b67b5 and root 3c4d7b1.
- Nothing is pushed.
- **Spend so far:** $0.00 of the $20 cap.
- **References, read only:** `learning-content-2026-12` (the first product track, six repos), `poc/learning-content` and `poc/learning-content-waves`. Read them with `git show <branch>:<path>`. Never check one out, merge it or commit to it. Port decisions and only the code that serves the outcome (A2).

## Phase 2 in short (the roadmap has the full list)

- **The module:** `src/learning-content/`, with the `learning-content` resource and its four permissions (`read`, `run`, `review`, `publish`), the flag (off), and the enums on `/api/config`.
- **The lifecycle:** `src/common/learning-note-lifecycle.ts`.
- **The collections:** `learning_note_plans`, `learning_notes` and `learning_assets`.
  - A note keeps three copies (draft, current, published), its review, a revision and each block's cited facts.
  - Its content is held as a TipTap document tree of our own node types, with a stable `blockId` and with `pyq` and `seeAlso` locked.
  - Zod validates the tree, and a converter turns the model's `notes-v5` answer into it.
- **The store:** `storage/object-store.ts`, local or R2 (`aws4fetch`, pinned in the lockfile too).
- **The upload route:** the file type read from the bytes, 5 MB at most, the picture redrawn without its metadata, the K2 licences, and a rate limit.
- **`qbank-deploy`:** the volume, the env keys (commented out) in both examples, an S3 stand-in profile (SeaweedFS), and the README section.
- **The drift manifests** in the learner and writer apps.
- **Clean-up:** drop the stack's old `learning_*` collections and the `qbank_lc_walk` database. Put `data/learning-content/` in `.gitignore` and `.dockerignore`; it is untracked in `qbank-api` today.
- **Docs and probe:** the docs, and `probe:learning-content`.

## How to work

1. **Open with the discussion round, before any code (A3).** Write a brief: what the phase builds, why and how, what each reference did here and learned, and the choices with options, a recommendation and the cost. The round's questions are in the roadmap:
   - the stored document (TipTap JSON itself, recommended, or our block JSON with a converter)
   - facts cited by id
   - the picture library's shape
   - staff reads streamed or presigned
   - the S3 stand-in
   - whether the owner's R2 bucket exists yet

   Record the answers as C1, C2 and so on in the roadmap.
2. **Then build, one phase only.** Tick boxes only when the work is done and its docs are updated in the same change.
3. **Closing the phase (A4):**
   - commit each touched repo with a meaningful message (the owner's standing word), staging only the phase's files by name
   - rebuild the local stack with `qbank-deploy/scripts/local.sh up -d --build`, plus `--profile seed run --rm seed` if data changed
   - report, then give the change summary and the next phase's handover prompt
   - never push
4. **Spend:** none is expected this phase. Any paid call is priced first and runs only on the owner's yes.
5. **Cautions:**
   - The stack's api container holds the OpenAI key with the classifier queue on, so check the queues before `up`.
   - Never print `.env` values, and never copy over `qbank-deploy/.env` or `.env.local`.
   - The local stack sends real SMS, so call no `/auth/mobile/*` route from scripts.
   - Verify over HTTP against the prod-parity stack (127.0.0.1:8080), or against a branch API on :5055 over the stack's database with no key and every queue off.
   - Never test against the owner's real bucket until they say it exists and is ready.
6. **Copy rules:** pnpm only. No em dashes in any string a reader sees, API exception messages included.

Start by reading the files above, then give me Phase 2's brief and its questions.
