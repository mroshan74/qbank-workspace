Start Phase 1 of Pipelines and Review in qbank-api: the read-only `/pipelines` module, decision 0090. API only; the admin's pages come in Phases 3 to 7.

**First, check Phase 0 is committed.** Run `git status` in qbank-admin, qbank-api and the root, all on the branch `pipelines-2026-12`. Phase 0 is in these files:
- qbank-admin: `docs/roadmaps/pipelines-2026-12.md` and `DESIGN.md`
- qbank-api: `doc/decisions/0090-pipelines-read-model.md` and `doc/README.md`
- the root: `CLAUDE.md` and `INTEGRATION.md`

If they are still uncommitted, ask the owner whether to commit them before starting. Leave these alone and never commit them, because they are not ours:
- qbank-api `doc/api-spec/environments/local.yml`
- the root's untracked `docs/roadmaps/handover/pdf-question-import-product-phase-4.md`

**Read these first.** The plan is qbank-admin/docs/roadmaps/pipelines-2026-12.md:
- the status header;
- the context;
- the research;
- D1 to D8, then the owner's rounds D9 to D20, and D21 (every pick as recommended: P1 to P9);
- the Phase 1 box (eleven tasks) and its exit line.

Also read:
- The decision: qbank-api/doc/decisions/0090-pipelines-read-model.md, proposed. Mark it accepted when this phase builds it, and record the PDF spend field you settle on in its item 6.
- The contract: "Pipelines contract (0090)" in the root INTEGRATION.md.
- The artboard: https://claude.ai/artifact/UEkjQaMqBViGJs13D1nAP7, approved 2026-12-10, ten boards with figures from the stack.
  - Board O (Overview), P (Pipelines), PL (a pipeline's page), R (Runs), PR (Prompts) and RV (Review) say what each route must answer.
  - If the canvas is not open to you, read the boards through the roadmap's words.

**What exists to build on, not copy:**
- Question intelligence: `src/question-intelligence/runs/`.
  - `intelligence-runs.service.ts` holds the runs list and `toResponse`, the row shape every pipeline's runs take.
  - `intelligence-overview.service.ts` holds the overview: `monthSpend`, the bank counts held for a minute, coverage.
  - `run-figures.ts`.
  - The prompts are in `src/question-intelligence/prompts/prompt-registry.ts`, already served by `GET /intelligence/prompts`.
  - There are five paid stages: concepts, embed, verdict, explain, answer_check. The stand-ins are superadmin checks, not stages to show.
- The classifier: `src/ai-tagging/ai-tagging.service.ts`.
  - `listRuns` and the run's detail are in the Intelligence shape (decision 0089).
  - `getOverview` and `monthSpend` are around line 1860.
  - `QuestionsService.aiBankFigures` gives The bank figures.
  - `src/ai-tagging/utils/month.util.ts` holds one copy of `monthStartIst`.
  - The prompts are in `src/ai-tagging/prompts/prompt-registry.ts`, with no route today.
- The PDF import: `src/pdf-import/pdf-import.service.ts`.
  - `list` (each row already carries what a `RunsTable` row needs) and `overview` with `monthSpend` (around line 1100).
  - `PdfImport.spend` is added to with `$inc` on every call. An item's `costUsd` is overwritten by a retry: that is the gap P6 settles.
  - The prompt is in `src/pdf-import/prompts/pdf-import-prompt.ts` (v1, v2, v3 frozen), with no route today.
- What waits for review, and the gates of each kind's page:
  - concepts: `/intelligence/concepts`, `question:moderate` plus the `question-intelligence` flag;
  - explanations: `/intelligence/explanations`, `question:publish` plus the flag; count only rows without `supersededAt`;
  - classifications: `classification.status: needs_review` on the System organization's previous-year bank, behind `ai-tagging:read`;
  - PDF drafts: `counts.waiting` on imports in `review`, behind `question:import` plus the `pdf-question-import` flag.
- `monthStartIst` has three copies today: the ai-tagging util, the PDF import service and the intelligence overview service.

**Build** (the roadmap's Phase 1 box):
- `src/pipelines/` (`PipelinesModule`, `PipelinesController` at `/pipelines`, `PipelinesService`).
  - One `PipelineSource` a pipeline in `src/pipelines/sources/{intelligence,classifier,pdf-import}.source.ts`.
  - Each source goes through its module's exported services, never another module's collection.
- `GET /pipelines` and `GET /pipelines/:pipeline`.
- `GET /pipelines/runs` (one row shape plus `pipeline`; PDF imports mapped onto `stages[].counts`).
- `GET /pipelines/overview` (held 60 s, measured with the heap capped at 400 MB).
- `GET /pipelines/prompts`.
- `GET /pipelines/review`.
- Every route with request and response DTOs (`createZodDto`).
- `monthStartIst` moved into `src/common/` and the three copies pointed at it.
- The enum `pipelineId` (`intelligence`, `classifier`, `pdf_import`) as a four-export block on `/api/config`.
  - List it as back office only in the drift manifests of qbank-learner and qbank-writer. Each gets the branch `pipelines-2026-12` cut from its `main`.
  - The admin mirrors it in its Phase 3, and its `check:drift` flags it until then.
- `pnpm run probe:pipelines`, which calls no model:
  - the union's rows equal each module's own list;
  - the overview's totals equal the three modules' overviews;
  - a vendor admin without `ai-tagging:read` sees no classifier rows;
  - a flag that is off hides its pipeline;
  - a customer is refused.

**Open points for the brief.** Settle each with the owner before code; each has a recommendation:
1. **The PDF spend field (P6).**
   - Recommended: give each item a running total that a retry adds to rather than overwrites (`spendUsd` beside `costUsd`). This is a schema field, and the database is rebuilt, so no migration.
   - The other option: date each `$inc` on the import, so the month splits by call.
   - Measure the gap on the stack first: the month's figure from items was $3.47 against $3.52 from the imports' `spend`.
2. **The runs merge.**
   - Recommended: ask each source for `page × limit` rows and merge them by `createdAt` in memory. Today that is tens of runs a month.
   - A `status` or `model` filter reads each source's newest 500, as the classifier's status filter does.
3. **Which figures the overview holds 60 s.**
   - Recommended: hold the bank and coverage counts, as the intelligence overview does.
   - Read the queue states and the month's spend on every request, as the three overviews already do.
4. **The prompts' shape.**
   - Recommended: one list of `{ pipeline, stage, version, current, text, answerShape, example, runs, usd }`.
   - The text is read from the registries.
   - The runs and spend come from each module's results by prompt version.

**Pitfalls:**
- The stack is on http://127.0.0.1:8080, with the compose superadmin (superadmin / ChangeMe123!).
- The stack's API holds the real OpenAI key, with the classifier queue on, so it can spend money.
  - Never run `probe:ai-tagging-runs` or `probe:pdf-import` against it.
  - Never start, retry or second-try a run from a probe.
  - `probe:pipelines` must only read.
- For the probe and checks, run the branch's API on another port (for example 5055) against the stack's database, as the Intelligence Overview rework did: `MONGODB_URI` to the stack's Mongo, with no `OPENAI_API_KEY` and every queue off (`AI_TAGGING_QUEUE_ENABLED=false`, `PDF_IMPORT_QUEUE_ENABLED=false`, `QUESTION_INTELLIGENCE_QUEUE_ENABLED=false`).
- Do not read qbank-deploy/.env.
- Real figures come from `docker exec -i qbank-local-mongo-1 mongosh --quiet < script.js` (database `qbank`). The figures on 2026-12-10:
  - spend $23.61: Intelligence $20.12, PDF $3.47, classifier $0.02;
  - waiting 28,238: concepts 23,490, explanations 2,160, classifications 1,511, PDF drafts 1,077;
  - runs: Intelligence 22, PDF 24, classifier 1.
- The Bash tool truncates long heredocs and refuses `${...}` in them. Write scripts to the scratchpad with Write and run them by path.

**Checks:**
- `pnpm run build` and `pnpm run lint`;
- `probe:pipelines` on the branch API;
- `check:isolation` (`dist/scripts/check-organization-isolation.js`);
- `probe:question-intelligence` on a keyless API.

Exit: the probe passes, and the overview's spend agrees with each module's own.

**Docs in the same change:**
- `doc/02-modules.md` (a Pipelines section and its endpoint table);
- `doc/03-data-model.md`, only if the PDF item gains a field;
- decision 0090, accepted with item 6 settled;
- the API's `CLAUDE.md` (the module list, the run commands, the enum list) and `ARCHITECTURE.md` (the module row, the probe);
- `AGENTS.md`'s enum list;
- the root INTEGRATION.md "Pipelines contract", with its status and endpoint seam marked built;
- the roadmap: the Phase 1 boxes and the status header;
- the root CLAUDE.md pointer;
- the qbank-admin features README needs nothing yet;
- leave `qbank-api/doc/handover/pipelines-frontend-prompt.md` for the admin's Phase 3, if anything the admin must know is not in the contract.

**Rules that hold:**
- `/pipelines` writes nothing (D4), adds no permission (D5) and spends nothing (D6).
- The three modules keep their routes, workers and queues unchanged.
- The server load budget: a 2-core, 2 GB box on Atlas M0.
- No migrations: the database is rebuilt.
- No em dashes in an exception message.
- One phase a session. Open with a short brief (what, why, how, where it sits) and the open points, take the owner's discussion, then do Phase 1 alone, tick its boxes, report and stop.
- Commit only on the owner's yes. Nothing is pushed, because a push deploys.
