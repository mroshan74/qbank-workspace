Continue the question intelligence rebuild: start Phase 11, the admin's Intelligence › Overview and Runs.

The plan is the workspace root's docs/roadmaps/question-intelligence-rebuild.md. Read its status header, the decisions taken up front (R1 to R22), the session protocol, the surface map, the "Phase 11: Admin, Intelligence › Overview and Runs" section, and the "Decisions at the brief" and "Verified" notes of Phases 7 to 10 (Phase 7 made the Intelligence menu and Patterns; Phases 8 to 10 built what this phase puts on screen). Phases 0 to 10 are done and committed on the branch question-intelligence-rebuild in every repo; nothing is pushed.

Also read:
- qbank-admin/CLAUDE.md (all hard rules), qbank-admin/DESIGN.md (§6.13, the page rules), qbank-admin/docs/features/intelligence.md (the menu and Patterns as built in Phase 7), qbank-admin/docs/arch/12-user-facing-copy.md, and the shared-atoms manifest docs/arch/11-shared-atoms-manifest.md.
- qbank-api/doc/02-modules.md, the QuestionIntelligenceModule's "Runs" and "Concepts" sections (every route and response shape), and its SeederModule section (the seed files). qbank-api/CLAUDE.md, the Question intelligence rules (1) to (12).
- INTEGRATION.md's "Question intelligence contract (0079)" with its "Rebuild progress" note.
- The AI classifier on qbank-admin master, the model for runs: src/pages/ai-classifier/ (PrepareRunModal with its papers step, RunDetailDrawer, RunHistoryTableRow, ApproxCost) and its hooks and service calls.

What exists in the API for this phase (built, committed):
- Routes under /intelligence/*, behind the question-intelligence flag and the System organization only: GET capabilities (stages, presets with standard and Batch prices, each stage's prompt version, second-try preset and gate), GET prompts (every stage's prompts by version, system text, schema, an example user message), POST runs/preview (counts, what is skipped as done or in another run, both prices, the second try's price per unit), POST runs, GET runs, GET runs/:runId (with the first 20 failures), GET runs/:runId/items (each item's exact input, output and prompt used), POST runs/:runId/cancel, retry-failed (optionally in the other mode) and second-try.
- Permissions: intelligence:read (the superadmin and the vendor admin) and intelligence:run (the superadmin only by default; it can spend).
- A run's body: exactly one of examIds, questionIds, questionFilter or all: true; stages: [{ stage, presetId?, secondTry?: false | { presetId?, auto }, limit? }], or no stages for every built stage (the one click that rebuilds paid results after a database rebuild); mode batch or queue.
- Stages: concepts (the only real one: GPT-6 Luna by default, GPT-6.1 Terra for a second try under four checks in code, prompt qi-concept-v4) and two stand-ins (stand_in, stand_in_followup; standIn: true in capabilities; call no model; superadmin only). The concepts stage also has a stand-in preset (concept-stand-in) for checks with no spend.
- Concepts: GET /intelligence/concepts and PATCH /intelligence/concepts/:id/review (question:moderate, vendor only). Their screen is Phase 12, not this one.
- The run enums (intelligenceStage, intelligenceRunMode, intelligenceRunSelectionMode, intelligenceRunStatus, intelligenceRunItemStatus, intelligenceStageState) are internal on purpose until this phase renders them: putting the ones the admin reads on /api/config, and mirroring them in the admin, is part of this phase.

Follow the session protocol exactly. Post a brief before writing any code: what, why, how, where, open questions, with ASCII or HTML mockups for every new layout (the Overview page, the Runs page, Prepare run, the run detail, the prompt view). It must cover:
- Where each surface sits (Main › Intelligence › Overview and Runs; Run intelligence as a row action on Exam Papers and in the question drawer) and who sees what: Overview and Runs on intelligence:read; Prepare run, the row actions, cancel, retry and second try on intelligence:run; the flag on every one.
- How much of the classifier's prepare-run flow is reused, and what is new: the selection (papers, chosen questions, the list's filter, everything), the stages and a model per stage, Batch or Queue, the second try, a stage's limit for a priced sample, and the one-click "Run everything".
- How the cost preview reads: both modes' prices, what is skipped as already done or waiting in another run, the second try's price per unit, the estimate's basis (measured or bytes), and that a later stage's count is settled when it starts.
- The run detail: progress per stage, parts, spend so far, failures with their reasons, cancel, retry (in either mode), second try by hand, and each item's prompt used (version and exact input).
- Where each stage's prompt is shown, read only (R19).
- The Overview: what is indexed, the last runs, the queue's health and the month's spend. Say which figures the API already serves and which need a new API route (GET /api/health/load is superadmin only and is not the place); a new route is built in qbank-api in this phase on the same branch, with its docs.
- Whether the stand-in stages and presets appear in the admin at all (the superadmin only, or hidden).
- The enum seam (which run enums go on /api/config, mirrored in the admin with labels; the writer's and learner's drift manifests already miss patternSignal, conceptKind and conceptReviewStatus, leave those to Phases 21 and 22) and the copy for every label, status and empty state.

Wait for my answers. Record them under the phase's "Decisions at the brief". Then build, verify on the prod-parity stack, update the docs in the same change, tick the boxes, update the status header, report, and stop. Commit only when I say yes, one commit per repo. Never push.

Verification: a browser walk on the stack (Playwright from qbank-admin), as the superadmin and as a vendor admin without intelligence:run, making its own accounts and deleting them after. Start a concepts run from Exam Papers with the concept-stand-in preset (no spend) and show its preview in both modes, its progress and its cost; check the flag off hides everything; run pnpm lint, check:copy, check:drift and check:bundle in the admin, and lint, build and probe:question-intelligence in the API if the API changes. A run on a real model only with a priced preview shown to me first and my yes.

Rules that still hold:
- Every change goes on the branch question-intelligence-rebuild in each repo; no master or main.
- Never commit my uncommitted edits to the root .gitignore or qbank-api/doc/api-spec/environments/local.yml.
- qbank-api/.env names Atlas production. Run scripts against the stack only, with MONGODB_URI=mongodb://127.0.0.1:27018/qbank node dist/scripts/..., never with --env-file.
- The OpenAI key is only in qbank-api/.env and .env.local, not my shell. For a paid run I have said yes to, read only the OPENAI_API_KEY line from .env.local into the stack's api container, never print it, and take it off the stack after.
- The local stack sends real SMS: never call /auth/mobile/*.
- Use 127.0.0.1, not localhost, for the stack's ports. Rebuild web with --no-deps (otherwise it recreates the api). For a walk or probe that needs the queue, give the api QUESTION_INTELLIGENCE_QUEUE_INTERVAL_MS=10000 and put it back after.
- The stack's database was reseeded on 2026-11-30: the superadmin is superadmin / ChangeMe123!, and there are no QA accounts; a walk creates its own and deletes them. It holds the 101 real concepts and 96 answered entities restored from data/dumb/*.bulk.v1.json (Saturn confirmed, Wood rejected): nothing may overwrite them, and the probe now leaves them alone.
- probe:question-intelligence needs a fully indexed bank and WAIT_SECONDS=300.
- Nothing paid runs without a priced sample and my yes (R9). Nothing that calls a model is queued from a publish (0086 D2).
- No em dashes in user-facing copy, including API exception messages.
- Port POC files with git show <tag>:<path> > file, never through the Write tool (it mangles \u escapes). Repo files are CRLF; run pnpm exec eslint --fix on the files you change.
- The Bash tool cuts off heredocs over about 8 KB: write long scripts to the scratchpad with the Write tool and run them. In Git Bash, set MSYS_NO_PATHCONV=1 before docker exec or docker cp with container paths.
