# Question intelligence, rebuilt

**Status:** Phases 0 and 1 done (2026-11-26). The roadmap, the POC tags, `question-intelligence-rebuild` in the root, api, admin, writer, learner and deploy repos, and the POC commits reverted on writer, learner and deploy `main`. Next: Phase 2, the surface review and placement.

**Owner repos:**
- This root repo: this file, `CLAUDE.md`, `INTEGRATION.md`.
- `qbank-api`: the API phases.
- `qbank-admin`: the admin phases.
- `qbank-writer`: Phases 1 and 19.
- `qbank-deploy`: Phase 1 (the POC keys reverted on `main`), Phases 5, 6, 11 and 13 for env keys, and Phase 20 for the runbook.
- `qbank-learner`: Phase 1 (the POC note reverted on `main`) and Phase 9 (the handoff note written again).
- `qbank-homepage`: a copy check only, in Phase 20.

> **One phase at a time. Each phase is one Claude session.** Every session follows the session protocol below. It starts with a brief and a discussion, and builds only after the owner has agreed. Do that **one** phase, tick its boxes, update this status header, report, and **stop**. Do not start the next phase unless explicitly told to. Tick a box only when the work is done **and** its docs are updated in the same change. Commit only on the owner's yes. Nothing is pushed, because a push deploys.
>
> **Every change is made on the branch `question-intelligence-rebuild`, in every repo, never on `master` or `main`** (R2). Before the first change in a repo, cut that branch from the repo's trunk (`repos.json` names it). The trunks stay as they are until Phase 20 merges every repo's branch together.

## Context

The question intelligence POC (decision 0079, plus the knowledge graph follow-ons 0083 and 0084, and the admin's knowledge graph workspace) is complete on the `question-intelligence` branch:
- **qbank-api:** 23 commits ahead of `master`, 88 files, +13.7k lines.
- **qbank-admin:** 19 commits ahead, 106 files, +7.5k lines.

It was an experiment. Several approaches were tried and thrown away:
- the 0083 hand-drawn canvas tab;
- the classic map;
- the growth replay;
- concept prompt v1 and its number merges;
- three normaliser versions.

The process was not followed exactly. Several surfaces were placed wherever was quickest:
- The customer overlay cards cannot be reached, because Analytics › Question bank is vendor-only.
- Asked before and Questions that come back skip the feature flag.
- The Patterns tab is a stack of cards.

So the branch is **not merged**. It becomes a frozen reference, and the feature is rebuilt from `master`:
- **API:** ported almost as is (it was the sound part), reviewed piece by piece.
- **UI:** built fresh. Each surface's place in the navigation, page, tab, drawer or chip is discussed with the owner before it is built.

**Intended outcome:**
- The winning path of the POC lands on `master` in vertical slices, one capability at a time: the API first, then its admin surface.
- Every surface sits where the owner chose it.
- Nothing dead or experimental is carried over.

## Decisions taken up front

Owner, 2026-11-26. Do not reopen these without the owner.

| # | Decision |
|---|---|
| R1 | **The POC is a frozen reference, never merged.** In Phase 1, tag it `poc/question-intelligence-2026-11` in `qbank-api` (tip `cd501a6`) and `qbank-admin` (tip `fbd9d5c`). Read it with `git show poc/question-intelligence-2026-11:<path>`. Nobody commits to that branch again. |
| R2 | **One branch name in every repo; the trunks stay untouched** (owner, 2026-11-26). Every repo the rebuild touches works on a branch named `question-intelligence-rebuild`, cut from its own trunk before its first change: `master` for `qbank-api` and `qbank-admin`, `main` for `qbank-writer`, `qbank-learner`, `qbank-deploy`, `qbank-homepage` and this root repo. The root's branch was cut in Phase 0 and holds this file. Phase 1 cuts it in the other repos already named; any other repo gets it before its first change. No commit lands on a `master` or `main` until Phase 20, when every branch is merged into its trunk together, on the owner's yes. The one exception is R10. |
| R3 | **Vertical slices** (owner's choice). Each capability gets an API session, then its admin session. A UI discussion may still change the API contract before the next capability starts. |
| R4 | **API ported, UI rebuilt.** The API phases port the POC files with a review pass: names, dead fields, duplicated constants, docs. The admin phases use the POC only to show what a feature does. Their layout, placement and components come from that phase's brief and `qbank-admin/DESIGN.md`. |
| R5 | **0079 stands.** QI1 to QI10, the Phase 1 findings ($0.56 measured, the thresholds of 0.75 and 0.80 with the same answer and the same numbers, `text-embedding-3-large` cut to 256 dims, int8 storage, no cross-language matching) and the backtest table are cited, not re-run. The PC experiment scripts (`scripts/qi-seed-*.cjs`, `qi-lib.cjs`) stay on the tag and are not ported. |
| R6 | **Only the final forms of the fixes are carried:** normaliser rules as of `NORM_VERSION` 3 (the generic-option word list, decimals and times kept whole), concept prompt `qi-concept-v2` with the bare-figure guard (`carriesQualifier`), and the 0084 graphology map. Not rebuilt: the 0083 hand-drawn renderer, the classic map, the growth replay and scrubber, and the one-off data repairs. The database is rebuilt, so there are no migrations. |
| R7 | **One flag gates every surface from the first phase.** `question-intelligence` gates every route and every panel, including Asked before, Questions that come back and `GET /analytics/questions/repeated`, which the POC left ungated. It never gates the queue. The flag's `apps` list names each app as that app starts reading it. |
| R8 | **Dead POC parts are not carried:** `Entity.aliasOf`, `relation_type.shares_concept`, `relation_tier.human`, the duplicate `MATCH_TYPES`, the unused admin exports (`getGenerationKindLabel`, `getPatternSignalLabel`), and the `flagOn` and `enabled` options of `useQuestionRelations`. `OverlayCards` is carried only if Phase 2 gives a customer a place to see it. |
| R9 | **Paid runs need a priced sample and the owner's yes.** This covers the embedding backlog, verdicts, the concept build and explanations. The POC's per-tick caps are kept. |
| R10 | **POC commits are reverted on writer, learner and deploy `main` in Phase 1** (owner, 2026-11-26; learner and deploy added at the Phase 1 brief), as `git revert` commits so the history stays. These are the only commits on a trunk before Phase 20. They remove POC work and add no rebuild work, so each `main` matches `origin/main` in content again and stays pushable. Each repo's rebuild branch is cut after its revert. The work comes back on the branches: the writer's lines in Phase 19, the learner's note in Phase 9, the deploy keys in Phases 5, 6, 11 and 13. |
| R11 | **Learner screens are out of scope.** They sit behind the learner's design gates (hard rule 16) and get their own roadmap later. The public `GET /papers/patterns/:level` is still built, behind the flag, and the learner's handoff note is kept current. |
| R12 | **Decision numbers.** 0083 and 0084 are ported with their numbers in Phase 15, 0083 marked superseded, so links keep resolving. Phase 2 writes a new decision, **0085**, for the rebuild's placement and scope. |

## Session protocol (every phase)

1. **Read.** This file's status header and the phase's section. The POC files listed under "POC reference", through the tag. The owning repo's `CLAUDE.md`, and `INTEGRATION.md` "Question intelligence contract (0079)".
2. **Brief.** Post the brief to the owner before writing any code, and wait for the discussion. It covers:
   - **What:** what this phase builds and what the user sees.
   - **Why:** the problem it solves, and the 0079 or R decision behind it.
   - **How:** modules, collections, routes, enums, permissions, flag and env keys. Say what is kept from the POC, what was rough there, and the proposed improvements.
   - **Where (UI phases):** the surface's home (navigation group, page, tab, drawer tab, chip or dialog), who sees it (role, permission, vendor or customer), and the flag. Add an ASCII or HTML mockup when the layout is new.
   - **Open questions** for the owner.
3. **Record.** Write what was agreed under the phase's "Decisions at the brief", dated. When a placement changes, update the surface map (Phase 2) as well.
4. **Build** on `question-intelligence-rebuild` in every repo the phase touches. First check that each repo is on that branch, and cut it from the trunk if this is the repo's first change (R2).
5. **Verify** against the exit criteria:
   - HTTP checks on the prod-parity stack (`qbank-deploy/compose.local.yml`, on `127.0.0.1:8080`).
   - The API: `pnpm run lint`, `pnpm run build` and the probes.
   - The admin: `pnpm lint`, `check:copy`, `check:drift` and `check:bundle`.
6. **Docs** in the same change: the owning repo's docs-sync table, plus `INTEGRATION.md` for any seam. Tick the boxes and update the status header.
7. **Report and stop.** Commit only on the owner's yes, one commit per phase per repo. Nothing is pushed.

## Surface map (POC home → decided home)

Filled in Phase 2. Each UI phase re-confirms its row at the brief.

| Surface | Audience | POC home | To discuss | Decided |
|---|---|---|---|---|
| Asked before (N) chip | staff | Questions rows and cards, the editor's bank card (raw palette pill) | same places; drawer header | |
| Questions that come back | vendor, `analytics:view` | Analytics › Question bank › Topics, a card | Topics card; its own tab; part of Patterns | |
| Related questions | staff, `question:read` | drawer, third tab | drawer tab; a section under the content; the paper editor | |
| Confirm or reject a relation | `question:moderate` | inline in that tab | inline; a queue for the verdict band (none in the POC) | |
| Generate variants and new distractors | vendor, `question:generate` | drawer footer | footer; overflow menu; Related tab | |
| Patterns (vendor) | vendor, `analytics:view` | Analytics › Question bank › Patterns tab (stacked cards) | tab; its own Analytics child; a view on the Knowledge graph page | |
| Our bank against the patterns (customer overlay) | customer staff | unreachable (vendor-only route) | Dashboard card; an Analytics child for customers; a My Workspace page | |
| Later asked in a paper | vendor | a Patterns card | | |
| Explanations queue | vendor, `question:publish` | Manage › AI › Explanations | AI group; beside Review | |
| Concepts queue | vendor, `question:moderate` | Manage › AI › Concepts | AI group; inside the Knowledge graph page | |
| Knowledge graph page (Map and Explorer) | vendor, `analytics:view` | Main, after Dashboard | Main; under Analytics | |
| Queue health and spend | superadmin | none (ops probe only) | a card on Manage › AI; Feature flags page | |
| Writer: Asked before and Previous years lines | writer | AdditionalInfo lines | | |
| Learner pattern screens | learner | not built | own roadmap (R11) | |

---

## Phase 0: Roadmap

- [x] This file in `docs/roadmaps/question-intelligence-rebuild.md`.
- [x] Indexed in the root `CLAUDE.md` ("Planning and roadmaps"), with the long question intelligence paragraph left for Phase 1.
- [x] The root's `question-intelligence-rebuild` branch cut from `main`, holding this file and the index line (R2).

**Exit:** the file is in the root repo, indexed, and every link resolves.

## Phase 1: Housekeeping (git and docs only, no product code)

**Brief to give:** the tags and branches about to be made, the five writer commits to revert, and the doc status lines to rewrite.

**Decisions at the brief (2026-11-26):**
- The brief found that learner `main` (3 commits: `d767e52`, `764a063`, `655579e`, the patterns handoff note) and deploy `main` (3 commits: `2933498`, `5091831`, `dfdb60a`, the `QUESTION_INTELLIGENCE_*` keys) also carried unpushed POC work. The owner chose to revert both like the writer's (R10 amended).
- Each trunk gets one revert commit, not one per POC commit. The proof that a revert is clean is `git diff origin/main main` coming out empty, so the trunk is back to what is already pushed and passed CI. This replaces a drift check against the API's `master`, which no stack runs today.
- The api's `.gitignore` gains `/work`, since `master` never had the POC's line and the Phase 1 measurements in `work/` showed up as untracked.
- The api's `CLAUDE.md` needs no correction: on `master` it says nothing about question intelligence.

- [x] Tag `poc/question-intelligence-2026-11` in `qbank-api` (`cd501a6`) and `qbank-admin` (`fbd9d5c`). Tags are not pushed.
- [x] Cut `question-intelligence-rebuild` from the trunk in `qbank-api` and `qbank-admin` (`master`), and in `qbank-learner` and `qbank-deploy` (`main`, after their reverts).
- [x] `qbank-writer` `main`: the 5 POC commits reverted in one commit (`deb2cd7`; newest first, `1f7739c, 4008954, cf22ed9, 0efff16, b9b3368`). `main`'s content equals `origin/main`. Then `question-intelligence-rebuild` was cut from writer `main` (R10).
- [x] `qbank-learner` `main`: the 3 POC commits reverted (`f58dfab`); `qbank-deploy` `main`: the 3 POC commits reverted (`aade7e6`). Both equal `origin/main` in content.
- [x] `qbank-api` `.gitignore` gains `/work` on the rebuild branch.
- [x] Root `CLAUDE.md`: the long question intelligence and knowledge graph paragraph replaced by a short one: the POC on its tag, the branch rule, the rebuild per this file, and the current phase.
- [x] Root `INTEGRATION.md` "Question intelligence contract (0079)":
  - The status line becomes: target contract, POC on its tag, nothing on a trunk, and a table mapping each POC phase to the rebuild phase that builds it.
  - The 0084 seam is marked rebuild Phases 15 to 18, and the 0083 one superseded.
  - The POC's wrong writer claims are fixed: the writer neither mirrors the relation enums nor has a panel. The status line that said so was replaced.
- [x] `qbank-api` (rebuild branch) `doc/roadmaps/question-intelligence.md`:
  - a status line pointing here;
  - the Phase 1 findings and the three calls carried over from the tag;
  - each of Phases 2 to 6 headed with the rebuild phases that build it;
  - the branch rule updated.
- [x] Learner handoff note: no change. The revert removed it from learner `main` and the branch, and Phase 9 writes it again.
- [x] The homepage stale-doc note is recorded under Phase 20's homepage check, not fixed here, because no homepage branch is cut for it.

**Exit:**
- Both tags exist.
- `question-intelligence-rebuild` exists in the root, `qbank-api`, `qbank-admin`, `qbank-writer`, `qbank-learner` and `qbank-deploy`, and each equals its trunk, apart from the root's Phase 0 and Phase 1 docs.
- Every Phase 1 doc change is on the branches; no trunk changed apart from the writer reverts.
- Writer `main` passes its gates against the API's `master`.
- No doc claims the POC is built on `master`.

## Phase 2: Surface review and placement (discussion; docs only)

**Brief to give:**
- Walk the POC on the prod-parity stack (check out the tag in api and admin, `compose.local.yml up --build`, seed, then `qi:relations --apply`).
- Go surface by surface through the map above, with an ASCII or HTML mockup for each new layout.
- **Owner's calls:**
  - keep, change or drop each surface;
  - where it lives;
  - the customer overlay's home;
  - whether there is a relations review queue;
  - which knowledge graph workspace extras stay (present, focus, what stands out, stops).

- [ ] The surface map's "Decided" column filled in.
- [ ] `qbank-api` decision **0085** "Question intelligence rebuild: scope and placement" (Context → Decision → Why → Trade-offs), indexed in `doc/README.md` and `ARCHITECTURE.md`.
- [ ] Each later phase's "Where" amended to match.
- [ ] If the restyle needs new admin conventions, add a `qbank-admin/DESIGN.md` note (for example, reuse the §6.13 showpiece exception for the Knowledge graph page only).

**Exit:** every row of the map has a decided home, and 0085 is written. Back the build tags out of the stack.

## Phase 3: API, the foundation (fingerprints and word-for-word repeats)

**POC reference:** `323a232`, from these files: `src/common/text-normalise.ts`, `src/questions/schemas/question/{fingerprints,intelligence}.schema.ts`, `helpers/question-content.ts` (`deriveFingerprints`), `src/question-intelligence/schemas/question-relation/`, `src/scripts/build-question-relations.ts`, and the analytics `questions/repeated` route.

**Brief to give:**
- The normaliser at the v3 rules (R6). Discuss whether to restart `NORM_VERSION` at 1 on the fresh database or keep 3 to match the POC artefacts (recommended: keep 3).
- The `intelligence` fields this phase writes.
- Gating the repeated route with the flag (R7).

- [ ] `text-normalise.ts` with `NORM_VERSION` and the generic-option rules.
- [ ] `Question.fingerprints` and `Question.intelligence { repeatCount, firstAskedAt, lastAskedAt, computedAt }`, derived on all three write paths.
- [ ] The fingerprint indexes, and the `$text` index removed.
- [ ] The `QuestionIntelligenceModule` skeleton with `question_relations` (`a < b`, unique `{a, b, type}`).
- [ ] The `relationType`, `relationTier` and `relationReviewStatus` enums: four-export blocks on `/api/config`, without the dead values (R8).
- [ ] `FEATURE_FLAGS.QUESTION_INTELLIGENCE` (`apps: ['api', 'admin']`, default `false`).
- [ ] `pnpm run qi:relations` (report-only without `--apply`, throttled to 60 writes a second).
- [ ] `GET /analytics/questions/repeated` (`analytics:view` plus `@RequireFeature`).
- [ ] `intelligence` on the question routes.
- [ ] Docs: `doc/02`, `03`, `09`, `10`, `ARCHITECTURE.md`, the API `CLAUDE.md` question intelligence rules, and `INTEGRATION.md` (data, endpoint, enum and flag seams).

**Exit:** on the stack, `qi:relations --apply` reproduces the POC's counts (21 `exact_duplicate`, 42 `same_question_other_options`, 621 `same_option_set`, 3,053 `same_answer_same_subtopic`); the route answers 404 with the flag off and groups with it on; no custom paper is in any group.

## Phase 4: Admin, Asked before and Questions that come back

**POC reference:** `ad8bcc8`, from these files: `AskedBeforeBadge.jsx`, `lib/questionIntelligence.js`, `RepeatedQuestionsTable.jsx` and `useTopics.js`.

**Brief to give:** both surfaces at their Phase 2 homes, both behind the flag, and the editor pill on tokens rather than `bg-emerald-*`.

- [ ] `FLAGS.QUESTION_INTELLIGENCE`, the mirrored enums and their labels, and drift manifest entries.
- [ ] `API_PATHS` and the service functions.
- [ ] The Asked before chip (rows, cards, the editor's bank card), and `toEditorQuestion` passing `intelligence` through.
- [ ] Questions that come back, with its three-way match switch, at its decided home.
- [ ] Docs: `docs/features/question-management.md`, `analytics-dashboard.md`, `question-paper-editor.md`, the shared-atoms manifest and `docs/arch/01-service-layer.md`.

**Exit:**
- With the flag off, nothing shows. With it on, both surfaces show on the stack's :8080 build.
- `lint`, `check:copy` and `check:drift` are clean.

## Phase 5: API, the lease queue and the relations routes (hash tiers incremental)

**POC reference:** `de208d5` (queue and jobs half), from these files: `question-intelligence-queue.service.ts`, `question-intelligence-jobs.service.ts`, `schemas/question-intelligence-job/`, `question-intelligence.constants.ts`, the `hashEdges`, `listRelations` and `review` parts of `question-intelligence.service.ts`, `question-intelligence.controller.ts` and `probe-question-intelligence.ts`.

**Brief to give:**
- The queue's tick order and caps.
- One instance only (an in-process guard).
- Enqueue on publish and promote, never awaited.
- The backlog scan.
- Splitting the POC's 1,108-line service into index, relations and review services.

- [ ] The jobs collection with leases.
- [ ] The queue on `SchedulerRegistry` and the `questionIntelligence` ops probe.
- [ ] Enqueue in `QuestionsService.publish()` and `promote()`.
- [ ] Incremental T0 and T1 edges and `recomputeRepeats`.
- [ ] `GET /questions/:id/relations` (`question:read`) and `PATCH /question-relations/:id/review` (`question:moderate`), both behind the flag.
- [ ] Rejected edges kept as tombstones, and the cap of 10 a type.
- [ ] Env keys `QUESTION_INTELLIGENCE_QUEUE_ENABLED` and `_INTERVAL_MS`, commented out in `qbank-deploy/.env.example` and passed through in `compose.local.yml`, on the deploy branch (POC `2933498`).
- [ ] `probe:question-intelligence` v1 (two tenants, review, flag-off 404s), and the `check-organization-isolation` walk.
- [ ] Docs: `doc/02`, `03`, `09`, `11`, the API `CLAUDE.md` environment section, and the `qbank-deploy` README.

**Exit:**
- Publishing a question on the stack indexes it within a tick.
- The probe passes.
- Switching the queue off leaves every route working.

## Phase 6: API, embeddings, vectors and verdicts

**POC reference:** `de208d5` (vector half), from these files: `question-embedding.service.ts`, `question-vector-index.service.ts`, `schemas/question-vector/`, `prompts/verdict-prompt.ts` and the `vectorEdges`, `runVerdictJob`, `markLaterAsked` and `refreshStandalone` parts of the service.

**Brief to give:**
- The models and dims (R5).
- Canonical option order before embedding.
- The auto-accept rule (cosine at or above 0.80, the same answer, the same numbers).
- The verdict band from 0.75.
- `later_asked_in_paper`, `standalone` and `matchedPreviousYear`.
- The priced backlog sample (about $0.45 for the seed) before the full embed (R9).

- [ ] `question_vectors` (int8 `BinData`, with `model` and `dims` on every row), and the in-memory matrix with its idle eviction.
- [ ] Embedding in batches of 96; verdicts at 20 a tick.
- [ ] Tier scoping (QI2): no edge between two organizations.
- [ ] The env keys `_EMBED_MODEL`, `_EMBED_DIMS` and `_VERDICT_MODEL`.
- [ ] The probe gains `EXPECT_EMBEDDING=1`.
- [ ] Docs, including the env keys documented in all six places.

**Exit:**
- On the owner's yes, the seed is embedded on the stack.
- Near duplicates appear, and verdicts are written.
- The RSS stays within the POC's figures.
- The probe passes with `EXPECT_EMBEDDING=1`.

## Phase 7: Admin, Related questions

**POC reference:** `015f23e`, from these files: `RelatedQuestionsTab.jsx`, `useQuestionRelations.js` and `DetailTabs.jsx`.

**Brief to give:**
- Its decided home and the row design (type, partner, source, review state).
- Where Confirm and Reject sit.
- Opening the partner question.
- The empty state when nothing is stored (rule QI10: no live search).

- [ ] The relations view and the review mutation, with query key `["questions", "relations", id]`.
- [ ] Opening the partner, for example through the `?question=` deep link.
- [ ] Docs: `question-management.md` and the shared-atoms manifest.

**Exit:** confirm, reject and undo work on the stack; a rejected edge disappears; the flag off hides it; the gates are clean.

## Phase 8: API, the option-entity graph, the pattern model and the backtest

**POC reference:** `bd26248`, from these files: `schemas/entity/`, `schemas/entity-edge/`, `question-entity.service.ts`, `patterns/pattern-model.ts` and `src/scripts/qi-backtest-patterns.ts`.

**Brief to give:** the pure pattern model, which is one implementation for both the rebuild and the backtest; the nine signals; and moving `ENTITY_EDGE_TYPES` into `enums.ts` as an internal block.

- [ ] `entities` (without `aliasOf`) and `entity_edges`.
- [ ] Attaching entities in the index job; Tier A statistics only.
- [ ] `pattern-model.ts`, pure.
- [ ] `pnpm run qi:backtest`, with `--unit`, `--track` and `--k`.
- [ ] The backtest table cited in the API roadmap.

**Exit:** `qi:backtest` over the seed reproduces the POC's table (recency edges out frequency; the newcomer and distractor lists sit five to ten times above their base rates).

## Phase 9: API, snapshots, the forecast, overlays and the learner route

**POC reference:** `bd26248` and `d37e35b`, from these files: `pattern-snapshot.service.ts` (`maintain`, `rebuild`, `rebuildOverlay`, `read`, `readOverlay`, `learnerBody`) and the patterns DTOs.

**Brief to give:**
- The snapshot per level and track, rebuilt after a quiet tick at most every ten minutes.
- `forecast` as the owner's pick.
- An overlay is the caller's own organization's, taken from the token.
- The public learner route: cached, with an ETag.
- `learner` added to the flag's `apps`.

- [ ] `pattern_snapshots`, `maintain` in the queue, and entity statistics.
- [ ] `GET /analytics/patterns`, `GET /analytics/patterns/overlay` (404 for the vendor) and the public `GET /papers/patterns/:level` in `src/papers/`.
- [ ] The `patternSignal` enum on config.
- [ ] Write the learner handoff note `qbank-learner/docs/todos/question-intelligence-patterns-handoff.md` again on the learner's branch (reverted in Phase 1; the POC version is `655579e`).
- [ ] Docs, including the "before building a feature that reads patterns" checklist in `INTEGRATION.md`.

**Exit:** 14 snapshots built on the stack; the overlay is built for a customer test organization; the learner route sends `Cache-Control` and an `ETag`; the probe covers the overlay's scoping.

## Phase 10: Admin, Patterns and our bank against them

**POC reference:** `35e6f11` and `8979ff4`, from these files: `components/patterns/*`, `usePatterns.js`, `lib/analyticsScope.js` and `lib/patternFormat.js`.

**Brief to give:**
- The redesign of the POC's stacked cards: what leads, how evidence is worded (papers and years, never a prediction), and the level and track scope control.
- The **customer overlay's home**, decided in Phase 2, which fixes the unreachable POC cards.

- [ ] The vendor's patterns surface: forecast lists, topics, asked together, later asked.
- [ ] The customer's overlay surface at its own home.
- [ ] The shared scope helpers.
- [ ] Docs.

**Exit:** a vendor and a customer staff member each see their surface on the stack; the flag off hides both; the gates are clean.

## Phase 11: API, concepts

**POC reference:** `62b651e`, `e2f5313` and `b6f8fe9`, from these files: `question-concept.service.ts`, `schemas/concept/`, `prompts/concept-prompt.ts` (v2) and `src/scripts/qi-export-concepts.ts`.

**Brief to give:**
- Merging on the normalised English name only.
- Rejected concepts kept as tombstones.
- The bare-figure guard.
- Subtopic and concept forecasts in every snapshot.
- The priced sample (100 calls, about $0.06) before the full run (about $2.2), each on the owner's yes.

- [ ] `concepts` and `intelligence.conceptIds`.
- [ ] `POST /concepts/build` (`question:generate`), `GET /concepts` and `PATCH /concepts/:id/review` (`question:moderate`), vendor only and behind the flag.
- [ ] The `conceptKind` and `conceptReviewStatus` enums.
- [ ] `qi:export-concepts`, and the backtest's `--unit=concept`.
- [ ] The env key `_CONCEPT_MODEL`, commented out in `qbank-deploy/.env.example` on the deploy branch (POC `dfdb60a`).
- [ ] Docs.

**Exit:** the sample shows no number merges; the snapshots carry `conceptForecast`; the probe covers vendor-only.

## Phase 12: Admin, the Concepts review queue

**POC reference:** `ccd874b`, `src/pages/concept-review/*`.

**Brief to give:** its decided home; the merge card (the spellings, papers and as-answer counts); the Waiting, Confirmed and Rejected views; the build dialog as a paid action.

- [ ] The page or panel, its route and navigation entry or tab, with the permission, the flag and vendor-only.
- [ ] Docs: `docs/features/concept-review.md` and `docs/arch/08-layout-navigation.md`.

**Exit:** reviewing a merge on the stack changes the next snapshot; the gates are clean.

## Phase 13: API, generation as reviewed drafts

**POC reference:** `dec6c8a`, from these files: `question-generation.service.ts`, `prompts/generation-prompt.ts`, `explanation-provenance.schema.ts`, `generated.schema.ts` and `render-question.ts`.

**Brief to give:**
- QI8:
  - A generated question is `bank: external`, `source.type: generated` and `draft`, and the schema refuses `pyq` on it.
  - An `ai_draft` explanation is hidden from learners.
- `question:generate` in the `admin` defaults only, and the System organization required.
- The caps.

- [ ] Explanations, variants and distractors as queue jobs.
- [ ] The four routes.
- [ ] `sourceType` gains `generated`.
- [ ] The `explanationProvenanceStatus` and `generationKind` enums.
- [ ] The permission.
- [ ] The `qi:check-generated-guard` script.
- [ ] The env keys `_EXPLAIN_MODEL` and `_GENERATE_MODEL`, commented out in `qbank-deploy/.env.example` on the deploy branch (POC `5091831`).
- [ ] Docs, including `doc/04` if the permission defaults change.

**Exit:** on the owner's yes, a small priced run of explanations and one variant; a learner's render document leaves out the unreviewed explanation; the guard script passes.

## Phase 14: Admin, the Explanations queue and the Generate actions

**POC reference:** `572a275`, from these files: `src/pages/explanation-review/*` and `GenerateActions.jsx`.

**Brief to give:** the queue's decided home and card (question, explanation, provenance); where Generate variants and New distractors sit; and how a staff member finds the drafts they produced.

- [ ] The queue, the request dialog and the generate actions, each with its permission, the flag and vendor-only.
- [ ] Docs: `explanation-review.md` and `question-management.md`.

**Exit:** accepting an explanation shows it to a learner; a generated draft appears in the bank as a draft; the gates are clean.

## Phase 15: API, the knowledge map and the node route

**POC reference:** `a1d0252`, `7e8a321` and `b6f8fe9` (skip `33e362b`), from these files: `patterns/graph-layout.ts`, `knowledge-node.service.ts`, `schemas/graph-snapshot/`, `dto/knowledge.dto.ts` and `KNOWLEDGE_NODE_THROTTLE`.

**Brief to give:**
- Determinism (Louvain seeded, ForceAtlas2 starting from fixed positions).
- The caps: 6,000 nodes, at most 12 edges a node.
- Stable node ids.
- graphology pinned exactly.
- Port 0083 (superseded) and 0084 (R12).

- [ ] `graph_snapshots` built by `rebuild`.
- [ ] `GET /analytics/knowledge/map` and `GET /analytics/knowledge/nodes/:id` (throttled to 120 a minute).
- [ ] The `intelligence.entityIds` index.
- [ ] Decisions 0083 and 0084 ported.
- [ ] Docs.

**Exit:** after concepts, the map on the stack rebuilds with about 2,100 concept nodes and no number hub; the same input gives the same positions twice.

## Phase 16: Admin, Knowledge graph page I (the page, the window and the Map)

**POC reference:**
- Commits: `65fe491`, `ea2dd5a`, `fbd9d5c`.
- Folders: `src/pages/knowledge-graph/{components/graph-window, map, helpers/mapRenderer.js, mapTheme.js, hooks}`.
- Roadmap: the POC's `docs/roadmaps/knowledge-graph-workspace.md` (W1 to W9).

**Brief to give:**
- The page's home.
- The graph window (scope, view switch, about, search inside it).
- The overlay card and full screen.
- Sigma kept lazy and page-local (`check:bundle`).
- Tokens read through `getComputedStyle` (§6.11 rule 7).
- The one animated view (§6.13).

- [ ] The route and navigation entry.
- [ ] `sigma`, `graphology` and `graphology-types` pinned.
- [ ] The window shell, the Map, the node card, search and the Table view.
- [ ] The never-eager patterns in `check:bundle`.
- [ ] Docs: `docs/features/knowledge-graph.md`, `DESIGN.md` §6.13, and the performance doc.

**Exit:**
- The Map draws on the stack in light, dark and Black.
- Malayalam labels shape correctly.
- The eager bundle is unchanged.
- The gates are clean.

## Phase 17: Admin, Knowledge graph page II (the concept explorer)

**POC reference:** `50ac29a` and `2c3a447`, `src/pages/knowledge-graph/explorer/*`.

**Brief to give:** what the explorer is for, next to the Map; the cards (thing, question); expanding a node; `@xyflow/react` with `@dagrejs/dagre`, restyled to the tokens.

- [ ] The explorer view, lazy, with its cards and layout.
- [ ] Docs.

**Exit:** expanding nodes on the stack reads the node route only; there is no layout request to the API; the gates are clean.

## Phase 18: Admin, Knowledge graph page III (presenting, focus, what stands out, stops)

**POC reference:** `c683e0f`, `57a3bfd`, `8ee7a0c` and `a5f83af`.

**Brief to give:** only the extras kept in Phase 2. If all four stay and the session runs long, split the phase in two at the brief.

- [ ] Each kept extra, with its URL state (`?focus=`, `?stops=`) and keys.
- [ ] Docs.

**Exit:** each kept extra works on a 1080p screen and a 1280×720 one; presenting darkens the window only and never touches the stored theme.

## Phase 19: Writer, the Asked before and Previous years lines

**POC reference:** the five reverted writer commits (R10).

**Brief to give:**
- Both lines, gated by the flag, with `writer` added to the flag's `apps`.
- Whether a writer gets a relations panel. 0079 says a writer must never see another writer's question.
- Mirroring `SOURCE_TYPE.GENERATED`, and the not-mirrored list.

- [ ] Both lines and the flag key.
- [ ] Mirror `SOURCE_TYPE.GENERATED` and update the drift manifest.
- [ ] Docs: `docs/features/my-questions.md`.

**Exit:** `check:drift` passes against the rebuild API; both lines show with the flag on.

## Phase 20: End to end, the data run and the merge

**Brief to give:** the run order on a fresh stack, the spend so far, the deploy order (API, then admin, then writer), and the merge.

- [ ] On a fresh stack, run in order: seed, `qi:relations --apply`, the queue backlog, concepts, explanations (each paid step on the owner's yes).
- [ ] The probe, the isolation walk and `qi:backtest` all pass.
- [ ] Every surface in the map is checked at its decided home, flag on and off.
- [ ] Runbook in `qbank-deploy`: the env keys and the first-run order.
- [ ] Check the homepage `/engine` and its foundry stage map against what is now built (claims only what is in production). The fix goes in the homepage's own roadmap. Also hand over the stale note found in Phase 1: the homepage-polish roadmap's status, its README index and the root `CLAUDE.md` still call its Phase 6 uncommitted, but it is on homepage `main` (`fc28eaa`).
- [ ] On the owner's yes, merge `question-intelligence-rebuild` into its trunk in every repo that has it, together (`master` for api and admin, `main` for the rest). Delete the POC branches only on the owner's yes; the tag stays.
- [ ] Root `CLAUDE.md` and `INTEGRATION.md` set to built; this roadmap marked complete.

**Exit:** every trunk holds the feature. Every rebuild branch is merged and nothing is pushed. The owner has the deploy order.

---

## Risks and non-goals

**Risks:**
- **A port carries POC shortcuts.** The review pass in each API brief names what changes; anything left as it was is recorded as such.
- **Placement churn.** Phase 2 settles the map. A later brief may amend one row only, and records it.
- **Paid runs** (R9). Every run is priced first and capped.
- **Memory on the 2 GB box.** Snapshot rebuilds peaked at 725 MB RSS in the POC. Phase 9 re-measures, and a regression stops the phase.
- **Writer `main` diverges from the POC.** Phase 1 handles it with reverts.

**Non-goals:**
- The learner's pattern screens (R11).
- Cross-language matching (R5).
- Atlas Vector Search (QI1, an upgrade trigger only).
- Any "find similar" search (QI10).
- Porting the PC experiment scripts.
- Migrations, since the database is rebuilt.
- Changing the homepage's copy here.
