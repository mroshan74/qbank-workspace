Continue the question intelligence rebuild: start Phase 21, the writer's Asked before and Previous years lines.

The plan is the workspace root's docs/roadmaps/question-intelligence-rebuild.md. Read:
- its status header;
- the decisions taken up front (R1 to R22; R2, R10 and R11 above all);
- the session protocol and the surface map (the writer's row);
- the "Phase 21" section, and Phase 22 so this phase leaves it nothing to undo;
- the "Decisions at the brief" and "Verified" notes of Phases 17 and 18.

Phases 0 to 20 are done and committed on the branch question-intelligence-rebuild in every repo, and nothing is pushed. The last commits:
- Phase 20: api 08bb21d, admin e4fd7ed, root 7da2035 and e774f79.
- Phase 19: api fee30b4, deploy fbd2389, root 1e2f41a.
- Phase 18: api 5b98193, admin 9e24da5, root 5ceef08.

qbank-writer is already on question-intelligence-rebuild, cut in Phase 1. It equals main at deb2cd7, the revert of the POC's lines, and has no change of its own yet.

Also read:
- qbank-writer/CLAUDE.md, all of its hard rules: Mantine, mobile-first, the writer sees only their own work. Also qbank-writer/docs/arch/12-user-facing-copy.md (the writer voice), qbank-writer/docs/features/my-questions.md, and the drift checker scripts/check-backend-drift.mjs with scripts/drift-manifest.mjs.
- qbank-writer's feature-flag plumbing, from roadmap Phase 4 of qbank-api/doc/roadmaps/feature-flags.md: how a component reads a flag, and how an `apps` list reaches the writer over OFREP.
- In qbank-api:
  - src/common/feature-flags.ts: the flag `question-intelligence`, today `apps: ['api', 'admin']`, whose comment already names Phase 21.
  - src/questions/schemas/question/intelligence.schema.ts: what each field means.
  - src/questions/dto/question.dto.ts and mappers/question.mapper.ts: the `intelligence` block on the staff question routes.
  - CLAUDE.md, the Question intelligence rules.
  - doc/02-modules.md, the questions module and the QuestionIntelligenceModule.
- INTEGRATION.md's "Question intelligence contract (0079)" with its "Rebuild progress" note, and its Feature flags contract.
- The POC's writer lines, for what they did and not for how they looked. They are on writer main's history:
  - git -C qbank-writer show b9b3368: the Asked before line in src/components/questions-view/shared/AdditionalInfo.jsx, the relation enums in the drift manifest, my-questions.md.
  - git -C qbank-writer show cf22ed9: the Previous years line.
  - 0efff16 and 1f7739c: patternSignal and the concept enums listed as not mirrored.
  - Not 4008954 (SOURCE_TYPE.GENERATED): it is deferred with R13 and stays out.

What the API holds for this phase (built in Phases 3, 4 and 17):
- The fields the lines need:
  - `intelligence.repeatCount`, `firstAskedAt`, `lastAskedAt` on a previous-year question. Asked before counts direct edges that are not rejected: word for word, with other distractors, and since Phase 17 the same question in other words. Not `variant_of`, per the owner on 2026-12-01.
  - `intelligence.matchedPreviousYear` and `standalone` on any other question.
- The block is exposed only when `computedAt` is set. The queue indexes **published** questions only, so check what a writer's own question (a draft, or submitted) actually carries on the stack. That answer decides whether the Previous years line can show before publish. Put it in the brief as a finding and an open question, not an assumption.
- A writer never sees another writer's question: the lines give counts and years only, with no relations panel and no link (decided in Phase 2).
- The enums the writer does not mirror and must list in its drift manifest's not-mirrored set with a reason. Check `pnpm check:drift` against the rebuild API for the full list. Expect at least `patternSignal`, `conceptKind`, `conceptReviewStatus`, the run enums from Phase 11, the relation enums from Phase 18 and `explanationStatus` from Phase 20.

Follow the session protocol exactly. Post a brief before writing any code: what, why, how, where, and open questions. Include an ASCII mockup of the writer's question card at phone width, with both lines, one line, and neither. The brief must cover:
- Where the lines sit:
  - which writer screens show AdditionalInfo (My questions list, a paper's questions, the question view);
  - who sees them (the writer, on their own questions only);
  - the flag, with `writer` added to its `apps`, an API change, and what the writer sees with the flag off: nothing.
- The words, in the writer voice and question-paper words, with no em dashes. For example "Asked before: in 3 other papers, 2021 to 2024" and "Previous years: matches 2 questions from real exam papers". Say whether the POC's wording stays.
- Whether a draft's question gets the Previous years line at all (the finding above). If not, whether that is acceptable for now or the API should compute it for drafts. If the latter, it is an API change with a cost on the 2 GB box, so measure before proposing, and remember R9 and 0086 D2: nothing paid, nothing that calls a model from a save.
- The drift manifest entries and their reasons.
- The docs: my-questions.md, the writer's roadmap if it tracks this, the API's flag docs, and INTEGRATION.md's seams.

Wait for my answers. Record them under the phase's "Decisions at the brief". Then build, verify on the prod-parity stack, update the docs in the same change, tick the boxes, update the status header, report, and stop. Commit only when I say yes, one commit per repo. Never push.

Verification:
- On the stack (the writer at http://127.0.0.1:8082), as a writer account made for the walk. Make the writer and a paper assigned to it, and delete them after.
- Show a question with Asked before, one with Previous years if the decision allows, one with neither, and that the flag off hides both lines.
- Find real questions through the database: a published previous-year question with repeatCount > 0. For Previous years, use a non-original question with matchedPreviousYear > 0; none exists on the stack yet (see below). Say how you made one, and undo it.
- In the writer: pnpm lint, pnpm build, check:copy, check:drift (against the stack, http://127.0.0.1:8080/api/config).
- In the API, if it changes (the flag's apps): lint, build, and probe:question-intelligence with EXPECT_NO_KEY=1 only when no key is on the stack (see below).
- No paid run is needed for this phase. If one seems useful, show me its priced preview first and wait for my yes.

The state of the stack you inherit:
- **No OpenAI key is on the stack.** Phase 17's step 3, the full verdicts Batch run qir_78b9043e, finished on 2026-12-02: 3,146 pairs, 842 second tries, no failure, $0.40. The key was taken off after it. The stack now has 1,263 `near_duplicate` and 355 `variant_of` links, and 1,602 previous-year questions with Asked before (2,637 in all). `build-question-relations --apply` found nothing left to write. Step 4, the bundle export, is mine to do by hand.
- **No question on the stack has `matchedPreviousYear` yet**, because the seed holds previous-year papers only. The Previous years line needs a non-original question that the queue indexed: say in the brief how you will get one for the walk, and how you will undo it.
- probe:question-intelligence may run with EXPECT_NO_KEY=1, now that no key is on the stack. Check that before every run: `docker exec <api> sh -c 'test -z "$OPENAI_API_KEY" && echo keyless'`.
- The stack holds 254 explanation drafts, none on a question, and the real concepts (the 101-concept sample plus 33 from the accidental run, which I kept). Nothing may overwrite them. The question-intelligence flag is on by override; leave it as found.
- Waiting on my yes, and not part of this phase: the full explanations run, switching QUESTION_INTELLIGENCE_EXPLAIN_AUTO_ACCEPT on, and the full concepts run (about $1.65).

Rules that still hold:
- Every change goes on the branch question-intelligence-rebuild in each repo; no master or main.
- Never commit my uncommitted edits to the root .gitignore or qbank-api/doc/api-spec/environments/local.yml, nor the root's docs/roadmaps/handover/ folder.
- qbank-api/.env names Atlas production. Run scripts against the stack only, with MONGODB_URI=mongodb://127.0.0.1:27018/qbank node dist/scripts/..., never with --env-file.
- The OpenAI key is only in qbank-api/.env and .env.local, not my shell, and not in qbank-deploy/.env, so any recreate of the api without it takes it off. For a paid run I have said yes to, read only the OPENAI_API_KEY line from .env.local into the stack's api container at compose up, never print it, and take it off the stack after:
  `export OPENAI_API_KEY="$(grep -m1 '^OPENAI_API_KEY=' ../qbank-api/.env.local | cut -d= -f2- | tr -d '\r"')" && docker compose -f compose.local.yml up -d --no-deps api; unset OPENAI_API_KEY`
- The local stack sends real SMS: never call /auth/mobile/*.
- Use 127.0.0.1, not localhost, for the stack's ports. Rebuild a web image with --no-deps, or it recreates the api. The writer is the `writer` service on :8082.
- For a walk or probe that needs the queue, give the api QUESTION_INTELLIGENCE_QUEUE_INTERVAL_MS=10000 and put it back after.
- The superadmin is superadmin / ChangeMe123!. There are no QA accounts: a walk makes its own (users named qiwalk*) and deletes them, with every paper and papergenerations row it made.
- Nothing paid runs without a priced sample and my yes (R9). Nothing that calls a model is queued from a publish or a save (0086 D2).
- No em dashes in user-facing copy, including API exception messages. Question-paper words, not graph jargon.
- Repo files are CRLF, some LF. Run pnpm exec eslint --fix on the files you change.
- The Bash tool cuts off heredocs over about 8 KB: write long scripts to the scratchpad with the Write tool and run them. In Git Bash, set MSYS_NO_PATHCONV=1 before docker exec or docker cp with container paths.
