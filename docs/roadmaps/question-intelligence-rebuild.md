# Question intelligence, rebuilt

**Status: complete (2026-12-06).** Every phase is done and every rebuild branch is merged into its trunk (api `ca4cb10`, admin `60f5126`, deploy `33e7c71`, this root fast-forwarded); nothing pushed. To ship: the homepage first (its `/engine` copy, `46e158c` and `d96494f`), then the API, then the admin; on the server, seed with at least about 1 GB of heap and switch the flag on last. *History:* Phases 0 to 16b done; Phase 17 committed, its paid step 3 done (2026-12-02, $0.40) and step 4, the bundle, the owner's by hand; Phase 18 committed (2026-12-01); Phase 19 committed (2026-12-02): its samples run ($1.17; every draft marked right; `qi-explain-v3` current), the full explanations run waiting for the owner's yes. Phase 20 committed (2026-12-02). Phase 21 committed (2026-12-02; writer 87a966e, api a2ce956, root 7e65add): **the writer shows no question intelligence** (the owner, at the brief); its drift manifest lists the 13 intelligence enums as back office only, and the flag stays `api` and `admin`. **Complete (2026-12-06): Phase 22b merged every rebuild branch into its trunk** (merge commits api `ca4cb10`, admin `60f5126`, deploy `33e7c71`, the root fast-forwarded; the POC and rebuild branches deleted, the tag kept; nothing pushed; deploy the API, then the admin, after the homepage's `/engine` line changes). **Phase 22 split at its brief (2026-12-02, every recommendation taken): 22a complete (2026-12-06)**: the bundle v2 exported and committed, the stack rebuilt from it (a seed race fixed, every figure as before, the run history restored), the probe (made safe for a bank with its paid results) 94 of 94, isolation 461 of 461, the backtest as Phase 5, every surface walked flag on and off as three roles; uncommitted until the owner's yes; the full concepts run done (2026-12-03, `qir_b82fda47`, $2.61, Batch then Queue) and the snapshots rebuilt from it; the explanation prompt settled on `qi-explain-v7` (options lettered A to D, also on the admin's Explanations page) after samples of v4 to v7, with an answer that cannot be saved now failing its own item only; the full explanations run done (2026-12-04, about $12.55 in all with answer check v2, explanation v8 on Terra for the disagreements and flags, and v9 for reviewer notes in the question's language: 12,698 of 14,858 accepted, 2,160 drafts for a person, the key off after); the fresh stack to keep the run history for the Intelligence UI rework (dumped before `down -v`, restored after the checks); relation reviews added to the bundle; 22b: the runbook and the homepage check done during 22a's runs, the writer merged into `main` and the learner's branch deleted early on the owner's word; the merge of api, admin, deploy and root after 22a. Phases 0 and 1 (2026-11-26): the roadmap, the POC tags, `question-intelligence-rebuild` in the root, api, admin, writer, learner and deploy repos, and the POC commits reverted on writer, learner and deploy `main`. Phase 2 (2026-11-27, decision 0086): every surface placed under one Intelligence menu, paid work only in runs (Batch or Queue, a model per stage), prompts viewable, a results bundle, nothing for the learner app, creating new questions deferred, and the phases reordered by measured value and renumbered 0 to 22. Phase 3 (2026-11-27): the normaliser, fingerprints, the relations collection, `qi:relations` and the flag, verified on a freshly seeded stack. Phase 4 (2026-11-29): the lease queue's free work on every publish (hash edges, repeat figures, option entities), batched and paced, `NORM_VERSION` 2 with the Malayalam statement and "none" phrasings generic, the two-tenant probe 9 of 9. Phase 5 (2026-11-29): the pure pattern model with six signals, the one corpus query, and `qi:backtest` over the database, which gives the POC's verdicts on the v3 bank. Phase 6 (2026-11-29): the pattern snapshots with the forecast and each list's track record, each customer organization's overlay, and the first two routes (customers read the forecast too); a full rebuild peaks at 351 MiB under a 400 MB heap cap; the probe 16 of 16. Phase 7 (2026-11-30): the admin's Intelligence menu in Main and its first page, Patterns, the forecast for the vendor and customers alike with each list's track record beside it and a list with no lift folded; a customer's comparison against its own bank deferred (the owner); walked on the stack, 24 of 24. Phase 8 (2026-11-30): runs in the API, over exam papers, chosen questions, a filter or everything, one or more stages with a model preset each, a preview priced in both modes from one OpenAI price table, Batch or Queue on the queue's tick, cancel, retry of what failed, a second try with another model under a stage's gate, "already done" read from the results by prompt version and input hash, prompts versioned in code with each result's prompt used, and `intelligence:read` and `intelligence:run`; checked with two stand-in stages that call no model, the probe 42 of 42. Phase 9 (2026-11-30): concepts as a run stage (GPT-6 Luna, GPT-6.1 Terra for a second try under four checks in code), one concept a meaning by subject (R21), `conceptForecast` in every snapshot, the review routes; v3's priced sample merged distractors wrongly, so `qi-concept-v4` replaced it, and its sample on the same 96 entities had no false merge on Luna or Terra; the probe 51 of 51. Phase 10 (2026-11-30): the paid and reviewed results seeded back: the owner exports `concepts` and the named `entities` by hand into `data/dumb/` with a version in the name, and the seed step restores them before the questions, keeping their ids and overwriting nothing; v1 holds the sample's 101 concepts; checked on a freshly reseeded stack with no key. Phase 11 (2026-11-30): the admin's Intelligence › Overview (the bank's counts, the queue, the month's spend, the last runs; a new `GET /intelligence/overview`) and Runs (the history, a run's drawer with progress, parts, failures, Stop, Retry in either mode, second tries and every answer's prompt used, the Prompts tab, and Prepare run in three steps with both modes priced side by side), Run intelligence on Exam Papers, the Questions list and the question drawer, the run enums on `/api/config`, the AI classifier's paper picker shared; walked on the stack, 41 of 41, with a no-charge concepts run from Exam Papers; the probe 51 of 51. Phase 12 (2026-11-30): the admin's Intelligence › Concepts, the review queue (`question:moderate`, vendor only): Waiting for review, Confirmed and Rejected with their counts, most asked first, a card a concept with each spelling's questions (question and answer only) and its prompt used folded until clicked, Confirm, Reject and Undo; the API gained `counts.byStatus`, `review.byName` and `GET /intelligence/concepts/:id/questions`; taking one spelling out of a joined concept and the concept forecast on Patterns deferred (the owner); walked on the stack, a reject and its undo each reaching the next snapshot, every review put back; the probe 51 of 51. Phase 13 (2026-11-30): the knowledge map in the API, `graph_snapshots` built by the snapshot rebuild with graphology (seeded Louvain groups, ForceAtlas2 positions, the same twice), nodes by meaning (R21), the map and node routes **read only for every organization** (the owner amended R14), question-paper words in the fields (asked together, its distractors, the right answer instead, same question again, groups, not on the map), the node route's lists counted from its own questions, decisions 0083 and 0084 ported; the all-levels map 2,365 nodes, 131 KB gzipped, 14 maps in 2.4 s of layout under the 400 MB heap cap; the full concepts run left as a separate step on the owner's yes; the probe 56 of 56. Phase 14 (2026-12-01): the admin's Intelligence › Knowledge graph, read only for the vendor's and organizations' staff, with no API change: one graph window edge to edge with its controls floating inside it (the admin's one showpiece exception, `DESIGN.md` §6.13), the Map drawn with sigma and graphology in its own lazy chunk (110.6 KB gzipped; the first load 260.1 KB), names drawn by the page so Malayalam shapes, colours from the map's own subjects read through the tokens in Light and Black, the option's card from the node route, search over every option, the Table as the Map's twin, full screen; walked on the stack, 58 of 58. Phase 15 (2026-12-01): the concept explorer, a third view (Map | Explorer | Table): from one option, its questions, what it was asked together with, its distractors and the right answers instead open as cards, six a press up to 60, a question's same question again from it; React Flow and dagre in the explorer's own lazy chunk (97.4 KB gzipped), the cards laid out in the browser, every card read through the node route and nothing else; walked on the stack, 28 of 28. Phase 16 (2026-12-01): the knowledge graph's Focus (the pinned option and what it was asked together with, one step out or two, the rest hidden by the renderer, `?focus=1|2`) and What stands out (four lists of five worked out in the browser from the stored map, open on a first visit, the forecast's lists left to Patterns); the phase split at the brief, Present and Stops moved to 16b; walked on the stack, 54 of 54, Phases 14 and 15 re-run. Phase 16b (2026-12-01): Present (`P`: full screen, the window alone Black, every floating piece grown by clamp(viewport height / 540, 1.25, 2), Page Down and Page Up through an option and what it was asked together with, the stops, or the explorer's cards) and Stops (`?stops=`, up to twelve from the option's card, Copy link, the walk while presenting); walked on the stack, 63 of 63, Phases 14 to 16 re-run. Phase 17 (2026-12-01) built and verified on its stand-in presets and committed; paid steps 1 (embeddings, $0.213) and 2 (a 102-pair verdict sample, $0.033) done, step 3 (the full verdicts in Batch) running, step 4 (the bundle's export and round trip) after it: the `embed` and `verdict` run stages, free matching in memory (an edge by the rule from 0.80 with the same answer and numbers, candidates from 0.75 for a verdict), every verdict kept in `question_verdicts`, Asked before counted from direct edges word for word and same-fact, the relations route and its review, the bundle's two new files; the probe 77 of 77.

**Owner repos:**
- This root repo: this file, `CLAUDE.md`, `INTEGRATION.md`.
- `qbank-api`: the API phases.
- `qbank-admin`: the admin phases.
- `qbank-writer`: Phase 1, and Phase 21 for its drift manifest only (the writer shows no question intelligence, the owner, 2026-12-02).
- `qbank-deploy`: Phase 1 (the POC keys reverted on `main`), Phases 4, 9, 17 and 19 for env keys, Phase 10 for the bundle in the bootstrap, and Phase 22 for the runbook.
- `qbank-learner`: Phase 1 only (the POC note reverted on `main`). Nothing ships to the learner app (R11); its rebuild branch is deleted in Phase 22.
- `qbank-homepage`: a copy check only, in Phase 22.

> **One phase at a time. Each phase is one Claude session.** Every session follows the session protocol below. It starts with a brief and a discussion, and builds only after the owner has agreed. Do that **one** phase, tick its boxes, update this status header, report, and **stop**. Do not start the next phase unless explicitly told to. Tick a box only when the work is done **and** its docs are updated in the same change. Commit only on the owner's yes. Nothing is pushed, because a push deploys.
>
> **Every change is made on the branch `question-intelligence-rebuild`, in every repo, never on `master` or `main`** (R2). Before the first change in a repo, cut that branch from the repo's trunk (`repos.json` names it). The trunks stay as they are until Phase 22 merges every repo's branch together.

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
| R2 | **One branch name in every repo; the trunks stay untouched** (owner, 2026-11-26). Every repo the rebuild touches works on a branch named `question-intelligence-rebuild`, cut from its own trunk before its first change: `master` for `qbank-api` and `qbank-admin`, `main` for `qbank-writer`, `qbank-learner`, `qbank-deploy`, `qbank-homepage` and this root repo. The root's branch was cut in Phase 0 and holds this file. Phase 1 cuts it in the other repos already named; any other repo gets it before its first change. No commit lands on a `master` or `main` until Phase 22, when every branch is merged into its trunk together, on the owner's yes. The one exception is R10. *Amended during Phase 22a (the owner, 2026-12-02): the writer's branch was merged into `main` early and the learner's (no commit) deleted, as the owner has other work on those repos; the merge together holds for api, admin, deploy and this root.* |
| R3 | **Vertical slices** (owner's choice). Each capability gets an API session, then its admin session. A UI discussion may still change the API contract before the next capability starts. |
| R4 | **API ported, UI rebuilt.** The API phases port the POC files with a review pass: names, dead fields, duplicated constants, docs. The admin phases use the POC only to show what a feature does. Their layout, placement and components come from that phase's brief and `qbank-admin/DESIGN.md`. |
| R5 | **0079 stands.** QI1 to QI10, the Phase 1 findings ($0.56 measured, the thresholds of 0.75 and 0.80 with the same answer and the same numbers, `text-embedding-3-large` cut to 256 dims, int8 storage, no cross-language matching) and the backtest table are cited, not re-run. The PC experiment scripts (`scripts/qi-seed-*.cjs`, `qi-lib.cjs`) stay on the tag and are not ported. |
| R6 | **Only the final forms of the fixes are carried:** normaliser rules as of `NORM_VERSION` 3 (the generic-option word list, decimals and times kept whole), concept prompt `qi-concept-v2` with the bare-figure guard (`carriesQualifier`), and the 0084 graphology map. Not rebuilt: the 0083 hand-drawn renderer, the classic map, the growth replay and scrubber, and the one-off data repairs. The database is rebuilt, so there are no migrations. |
| R7 | **One flag gates every surface from the first phase.** `question-intelligence` gates every route and every panel, including Asked before, Questions that come back and `GET /analytics/questions/repeated`, which the POC left ungated. It never gates the queue. The flag's `apps` list names each app as that app starts reading it. |
| R8 | **Dead POC parts are not carried:** `Entity.aliasOf`, `relation_type.shares_concept`, `relation_tier.human`, the relation types `same_answer_same_subtopic` and `same_option_set` (dropped by R18), the duplicate `MATCH_TYPES`, the unused admin exports (`getGenerationKindLabel`, `getPatternSignalLabel`), and the `flagOn` and `enabled` options of `useQuestionRelations`. `OverlayCards` is carried: Phase 2 gave a customer a place to see it (R14). |
| R9 | **Paid runs need a priced sample and the owner's yes.** This covers embeddings, verdicts, concepts and explanations. The POC's per-tick caps are kept. Since Phase 2 the product enforces it: paid work happens only in a run a person starts (R15). |
| R10 | **POC commits are reverted on writer, learner and deploy `main` in Phase 1** (owner, 2026-11-26; learner and deploy added at the Phase 1 brief), as `git revert` commits so the history stays. These are the only commits on a trunk before Phase 22. They remove POC work and add no rebuild work, so each `main` matches `origin/main` in content again and stays pushable. Each repo's rebuild branch is cut after its revert. The work comes back on the branches: the deploy keys in Phases 4, 9, 17 and 19. The learner's note does not come back (R11), and neither do the writer's lines: *amended at Phase 21's brief (the owner, 2026-12-02): the writer shows no question intelligence; its branch carries only its drift manifest.* |
| R11 | **Nothing ships to the learner app** (owner, 2026-11-27, amending the first form of this decision). The rebuild serves the admin, organizations and clients only. The public `GET /papers/patterns/:level` and the learner's handoff note are not built; learner surfaces are a separate feature later, behind the learner's design gates (hard rule 16). The one rule that still reaches a learner is the API's: an unreviewed explanation is never rendered to anyone outside the review queue (Phase 19). |
| R12 | **Decision numbers.** 0083 and 0084 are ported with their numbers in Phase 13, 0083 marked superseded, so links keep resolving. Phase 2 writes a new decision, **0086**, for the rebuild's placement and scope (0085 went to the learner downloads by district on the trunk, 2026-11-27, which kept 0083 and 0084 free for this rebuild). |
| R13 | **Creating new questions from an existing one is deferred** (owner, 2026-11-27): Generate variants and New distractors. It waits in `qbank-api/doc/to-dos/question-intelligence-opportunities.md`. Explanations stay. With it go the `generated` source type, the `generationKind` enum, the generated-question guard and the writer's `SOURCE_TYPE.GENERATED`. |
| R14 | **One Intelligence menu** (owner, 2026-11-27; name chosen from Intelligence, Exam intelligence, Insights and Question intelligence). A top-level item in the admin's Main menu, beside Analytics, holding Overview, Runs, Patterns, Knowledge graph, Concepts and Explanations, so the engine is checked and verified in one place. A customer sees Patterns only, showing their own bank. *Amended at Phase 13's brief (owner, 2026-11-30): an organization also sees the Knowledge graph, read only.* A surface may move to a better place later. The Asked before chip and Related questions stay on the question. |
| R15 | **Free work automatic, paid work by run, in Batch or Queue, with a model per stage** (owner, 2026-11-27). On publish and promote the queue does only what costs nothing: fingerprints, the hash relations and the option entities. Embeddings, verdicts, concepts and explanations run only in a run someone starts, like an AI classifier run: over exam papers, chosen questions or a filter, with a cost preview, history, progress, cancel and retry. A run is sent either as a **Batch** (OpenAI's Batch API: about half the price, back within 24 hours) or through the **Queue** (direct calls, minutes), and each stage's model is picked from presets. Exam Papers and the question drawer get a Run intelligence action. |
| R16 | **Results kept as a seed bundle in `data/`** (owner, 2026-11-27). `pnpm run qi:export` writes a versioned bundle beside the question seed files, committed, and the seed step (and so the server's bootstrap) reads it back. It holds only what costs money or a person's time: embeddings, model verdicts, every reviewer's confirm or reject, concepts and explanations. The rest is rebuilt from the questions. Each row carries its question's text hash, and a changed question is queued again rather than trusted. |
| R17 | **Every other surface takes the place proposed at the walk** (2026-11-27), except where R18 changed it. Each may still be changed at its own phase's brief. |
| R18 | **Ordered by measured value** (owner, 2026-11-27). On the seed the POC's word-for-word repeats touched 104 questions, while same-fact matching touched 1,067, and the patterns and concepts carried the backtested signal. So: patterns first, then runs and concepts, then the knowledge graph, then same-fact repeats and Related questions, explanations last. The word-for-word Repeats view ("Questions that come back") is dropped; `same_answer_same_subtopic` and `same_option_set` are no longer relation types; Asked before counts same-fact matches, not wording only. Phase 2's table holds the figures. |
| R19 | **Prompts are viewable, versioned in code** (owner, 2026-11-27). Each stage's prompt lives in code with a version; the admin shows each stage's current prompt and, on every concept, verdict and explanation, the prompt used (version and the exact inputs sent). Prompts are not edited in the admin: a change is a code change with a new version and a priced sample. The explanation prompt is rewritten before any run, because the POC's explanations restated the question with its answer. |
| R20 | **Cross-language matching and Atlas Vector Search wait** (owner, 2026-11-27) in the opportunities to-do, with the translate-first plan for Malayalam and English twins. Concepts already join the two languages at the option level for the patterns. |
| R21 | **A word with two meanings is split at the concepts stage, not in the entities** (owner, 2026-11-29). In Malayalam a weekday and a planet share a word (ശനി Saturday and Saturn, ബുധൻ Wednesday and Mercury, വ്യാഴം, ചൊവ്വ), and വെള്ളി is Friday, Venus and silver; as one option entity they would link planets with calendar puzzles. Keying entities by subject was measured and turned down: 738 of the 2,337 entities seen twice or more span two or more subjects, almost all the same fact (Nehru in History and Polity), so it would split the patterns. Instead, an entity seen in two or more subjects goes to the concept model with a sample question per subject; the model may return one concept per meaning, and each question's option attaches to the meaning of its subject. Same-meaning spellings still merge, across Malayalam and English. The knowledge map is drawn on concepts, so meanings never link. Entities stay literal option counts. Phase 9. |
| R22 | **Explanations are structured, and their facts attach to concepts** (owner, 2026-11-29). The rewritten prompt (R19) returns why the answer is right, **a note for each option** ("Venus is the hottest planet, not the smallest") and one fact to remember. Each option's note attaches to that option's concept, so a concept's card (knowledge graph, Concepts queue) can show a **Facts** section gathered from every question that offered it, as answer or distractor. An explanation that names a concept outside its options is linked to it too, by the concept's names and spellings in both languages ("mentions"). No embedding of explanations: that fuzzy link stays in the opportunities to-do. Phases 19 and 20. |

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

Decided in Phase 2 (2026-11-27), decision 0086. Each UI phase re-confirms its row at the brief.

| Surface | Audience | POC home | Decided home | Phase |
|---|---|---|---|---|
| The Intelligence menu | vendor staff; customers see Patterns only | none: surfaces spread over Analytics, Manage › AI and Main | **A top-level item in Main, beside Analytics** (R14) | 7 |
| Patterns (vendor) | vendor, `analytics:view` | Analytics › Question bank › Patterns tab (stacked cards) | **Intelligence › Patterns**, redesigned so the forecast leads | 7 |
| Our bank against the patterns (customer overlay) | customer staff | unreachable (vendor-only route) | **Deferred** (the owner, 2026-11-30): placed at the Phase 7 brief as an Our bank tab of Intelligence › Patterns; the API's overlay is built and unread; see `qbank-api/doc/to-dos/question-intelligence-opportunities.md` | none |
| Intelligence overview (queue health and spend) | vendor staff | none (ops probe only) | **Intelligence › Overview** | 11 |
| Runs (prepare, Batch or Queue, model per stage, history, cost) and each stage's prompt | vendor staff | none: the queue ran by itself | **Intelligence › Runs** (a Prompts tab), plus Run intelligence on Exam Papers, in the drawer and on the Questions list's header (R15, R19; the list added at the Phase 11 brief) | 11 |
| Concepts queue, with prompt used | vendor, `question:moderate` | Manage › AI › Concepts | **Intelligence › Concepts** | 12 |
| Knowledge graph page (Map) | vendor and organizations, read only, `analytics:view` (the owner, Phase 13 brief) | Main, after Dashboard | **Intelligence › Knowledge graph** | 14 |
| Concept explorer | vendor | the graph page's second view | Kept, the graph page's second view | 15 |
| Present, Focus, What stands out, Stops | vendor and organizations, read only (the page's readers) | built, never reviewed | All four kept, inside the graph page; What stands out trimmed to four lists, the forecast's left to Patterns (Phase 16 brief) | 16 (Focus, What stands out), 16b (Present, Stops) |
| Related questions | staff, `question:read` | drawer, third tab | Drawer, third tab | 18 |
| Confirm or reject a relation | `question:moderate` | inline in that tab | Inline in that tab; **no separate queue** | 18 |
| Asked before (N) chip | staff | Questions rows and cards, the editor's bank card (raw palette pill); counted word-for-word repeats | Rows, cards, the editor's bank card (on tokens) **and the drawer header**; **counts same-fact matches** (R18) | 18 |
| Explanations queue, with prompt used | vendor, `question:publish` | Manage › AI › Explanations | **Intelligence › Explanations** | 20 |
| Writer: Asked before and Previous years lines | writer | AdditionalInfo lines | **None** (the owner, 2026-12-02, at Phase 21's brief): the writer app is for entering questions and shows no question intelligence; decision 0086 D9 | 21 (drift manifest only) |
| Questions that come back (word for word) | vendor, `analytics:view` | Analytics › Question bank › Topics, a card | **Dropped** (R18) | none |
| Later asked in a paper | vendor | a Patterns card | **Not a surface yet**: 6 matches on the seed (R18); the relation still shows on the question's Related tab | none |
| Generate variants and new distractors | vendor, `question:generate` | drawer footer | **Deferred** (R13) | none |
| Learner pattern screens | learner | not built | **Not in this rebuild** (R11) | none |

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
  - The 0084 seam is marked with its rebuild phases (13 to 16 since Phase 2's reordering), and the 0083 one superseded.
  - The POC's wrong writer claims are fixed: the writer neither mirrors the relation enums nor has a panel. The status line that said so was replaced.
- [x] `qbank-api` (rebuild branch) `doc/roadmaps/question-intelligence.md`:
  - a status line pointing here;
  - the Phase 1 findings and the three calls carried over from the tag;
  - each of Phases 2 to 6 headed with the rebuild phases that build it;
  - the branch rule updated.
- [x] Learner handoff note: no change. The revert removed it from learner `main` and the branch, and since Phase 2 it does not come back (R11).
- [x] The homepage stale-doc note is recorded under Phase 22's homepage check, not fixed here, because no homepage branch is cut for it.

**Exit:**
- Both tags exist.
- `question-intelligence-rebuild` exists in the root, `qbank-api`, `qbank-admin`, `qbank-writer`, `qbank-learner` and `qbank-deploy`, and each equals its trunk, apart from the root's Phase 0 and Phase 1 docs.
- Every Phase 1 doc change is on the branches; no trunk changed apart from the writer reverts.
- Writer `main` passes its gates against the API's `master`.
- No doc claims the POC is built on `master`.

## Phase 2: Surface review and placement (discussion; docs only)

**Brief to give:** walk the POC on the prod-parity stack, surface by surface, and settle each one's fate and home.

**Decisions at the brief (2026-11-27):**
- The walk ran as a private review page (screenshots of 18 surfaces taken with Playwright from the POC built off its tag, on the stack's existing POC data, no spend) plus the live stack on `:8080`. The page saved no picks; the owner answered in chat, in two rounds (R11 and R13 to R20).
- **What the POC produced on the seed** (measured on the stack's database, 14,870 published previous-year questions), which set the order of the phases (R18):

  | Output | Measured | Value |
  |---|---|---|
  | Word for word (same text and options; same text, other distractors) | 21 + 42 pairs; 104 questions (0.7%) with a repeat count | Thin |
  | Same answer in the same subtopic | 3,033 pairs | Mostly noise: the same answer is not the same question |
  | Same four options | 620 pairs | An input to the option-family signal only |
  | Same fact in other words (embeddings, then model verdicts) | 1,342 near duplicates and 194 variants, touching 1,067 questions (7%) | The real repeat detection |
  | Patterns per level | 4,166 options in two or more papers, 1,088 the answer in two or more; the backtest beat a plain frequency ranking | The strongest output |
  | Concepts | 3,538, of which 477 merge spellings (Malayalam and English names joined); 170 reviewed | High: one fact counted once |
  | Added here, then asked in a paper | 6 | Too little data yet |
  | Explanations | 2 written; they restate the question with the answer | Unproven until the prompt is rewritten |

- The admin's `DESIGN.md` needs nothing now: the Intelligence menu follows the existing navigation rules, and the Knowledge graph's showpiece exception (on the tag, `DESIGN.md` §6.13) is carried by Phase 14.

- [x] The surface map's "Decided" column filled in.
- [x] `qbank-api` decision **0086** "Question intelligence is rebuilt under one Intelligence menu, paid work runs only when someone starts it, and its results are kept as a seed bundle", indexed in `doc/README.md` and `ARCHITECTURE.md`.
- [x] `qbank-api` `doc/to-dos/question-intelligence-opportunities.md`: creating new questions from an existing one (R13), cross-language matching and vector search set out in full (R20), the learner surfaces (R11), and the homepage check; indexed in `doc/README.md`.
- [x] The phases reordered by value and renumbered 0 to 22 (R18), each later phase's "Where" amended to match.
- [x] The stack moved back off the POC tag: api and admin on `question-intelligence-rebuild`, both images rebuilt from it.

**Exit:** every row of the map has a decided home, 0086 is written, and the stack runs the rebuild branches again.

## Phase 3: API, the foundation (normaliser, fingerprints, the module)

**POC reference:** `323a232`, from these files: `src/common/text-normalise.ts`, `src/questions/schemas/question/{fingerprints,intelligence}.schema.ts`, `helpers/question-content.ts` (`deriveFingerprints`), `src/question-intelligence/schemas/question-relation/` and `src/scripts/build-question-relations.ts`.

**Brief to give:**
- The normaliser at the v3 rules (R6). Discuss whether to restart `NORM_VERSION` at 1 on the fresh database or keep 3 to match the POC artefacts (recommended: keep 3).
- The relation types kept (R18): `exact_duplicate`, `same_question_other_options` and `conflicting_answer` from the hash checks now; `near_duplicate`, `variant_of` and `later_asked_in_paper` from Phase 17. `same_answer_same_subtopic` and `same_option_set` are not relation types (R8).
- No user-facing route in this phase: the word-for-word Repeats view was dropped (R18).

**Decisions at the brief (2026-11-27):**
- **`NORM_VERSION` restarts at 1** on the rebuilt bank, carrying the POC's final (version 3) rules; the POC's three versions are kept as history in the file's comment.
- **The relation enums stay internal** (in `enums.ts`, not on `/api/config`) until Phase 18's Related tab renders them, as the POC did. This replaces the box's "on `/api/config`".
- **The tier enum is `T0`, `T2`, `T3`:** `T1` and `human` go with the dropped relation types (R8).
- **`conflicting_answer` is written by the hash pass** (same text and options, a different answer): 0 on the seed, kept as a data-quality guard for new papers.
- **Verification on a fresh bank:** the stack's database, which still held the POC's results, is dumped whole to `qbank-api/work/` (git-ignored) and then dropped and reseeded.
- **For Phase 4's brief:** the normaliser treats an option of digits only as generic, so a year ("1947") never becomes an entity.

- [x] `text-normalise.ts` with `NORM_VERSION` 1 and the generic-option rules (identical to the POC's final rules, checked line by line).
- [x] `Question.fingerprints` and `Question.intelligence { repeatCount, firstAskedAt, lastAskedAt, computedAt }`, derived on all three write paths, and `intelligence` on the question routes.
- [x] The fingerprint indexes, and the `$text` index removed.
- [x] The `QuestionIntelligenceModule` skeleton with `question_relations` (`a < b`, unique `{a, b, type}`).
- [x] The `relationType`, `relationTier` and `relationReviewStatus` enums: four-export blocks, internal-only until Phase 18 (decided at the brief), without the dropped and dead values (R8).
- [x] `FEATURE_FLAGS.QUESTION_INTELLIGENCE` (`apps: ['api', 'admin']`, default `false`).
- [x] `pnpm run qi:relations` (report-only without `--apply`, throttled to 60 writes a second), writing `conflicting_answer` beside the two kept types.
- [x] Docs: `doc/02`, `03`, `09`, `10`, `ARCHITECTURE.md`, the API `CLAUDE.md` (module, command, the question intelligence rules), and `INTEGRATION.md` (a rebuild-progress note for the data, enum and flag seams).

**Exit:** on the stack, `qi:relations --apply` writes the fingerprints and reproduces the POC's hash counts (21 `exact_duplicate`, 42 `same_question_other_options`); no custom paper is in any edge.

**Verified (2026-11-27):**
- The POC's database was dumped whole (36 collections, 18 MB, a dry-run restore read every one) to `qbank-api/work/poc-db-dump/qbank-poc-2026-11-27.archive.gz`, then dropped; the api image was rebuilt from the rebuild branch and the bank reseeded from the v3 files (163 papers, 14,858 questions).
- Every question carries fingerprints at `NORM_VERSION` 1 straight from the seeder's upsert; the fingerprint indexes exist and there is no text index; 3,892 option sets are generic.
- `qi:relations --apply`: 13 `exact_duplicate`, 42 `same_question_other_options` (the POC's figure), no `conflicting_answer`, 104 questions asked in more than one paper (the POC's figure), 14,858 intelligence rows in 263 s at 60 writes a second. A second run writes nothing. All 104 edge questions are on original exam papers; no edge is scoped to an organization.
- **Why 13 and not 21:** the trunk's v3 seed holds fewer word-for-word duplicates. Run over the POC's own questions (restored into a scratch database, since dropped), the new code finds the POC's 21 previous-year duplicate groups exactly, so the normaliser is unchanged.
- HTTP on `:8080`: `GET /questions/:id` and `GET /questions` carry `intelligence` and expose neither the fingerprints nor the plain mirrors; the flag answers `false`; the relation enums are not on `/api/config`.
- `pnpm run build` and lint on every changed file are clean.
- The stack's QA fixture accounts (`qaowner`, `qamember` and the rest) went with the dropped database; they are in the dump if a later phase needs them.

## Phase 4: API, the lease queue, the free work and the option entities

**POC reference:** `de208d5` (queue and jobs half) and `bd26248` (entities half), from these files: `question-intelligence-queue.service.ts`, `question-intelligence-jobs.service.ts`, `schemas/question-intelligence-job/`, `question-intelligence.constants.ts`, the `hashEdges` part of `question-intelligence.service.ts`, `schemas/entity/`, `schemas/entity-edge/` and `question-entity.service.ts`.

**Brief to give:**
- The queue's tick order and caps; one instance only (an in-process guard).
- What runs on publish and promote, never awaited, and costing nothing (R15): fingerprints, the hash relations, `recomputeRepeats`, and attaching each question's option entities. Nothing paid is queued from a publish.
- The backlog scan.
- Splitting the POC's 1,108-line service into index, relations and entity services, ready for the run stages of Phase 8.
- Moving `ENTITY_EDGE_TYPES` into `enums.ts` as an internal block.

**Decisions at the brief (2026-11-29):**
- **Bare numbers and years are not entities** (measured: 138 years in two or more papers, but one year answers unrelated facts: "2005" the RTI Act and NREGA alike). **Nor are statement markers or "all / none of these", in either language** (the owner's rule): an audit of the v3 seed found Malayalam phrasings the word list missed (ഇവരാരുമല്ല, 17 papers; എല്ലാ പ്രസ്താവനകളും ശരിയാണ്, 13; ഒന്നും ശരിയല്ല, 5; രണ്ട് പ്രസ്താവനകളും ശരി / തെറ്റ്; ഒന്ന് / മൂന്ന് / നാല് മാത്രം), now generic, so **`NORM_VERSION` is 2**. Options naming a thing with a number or a letter stay facts ("Vitamin C", "Part III", "National Waterway 3", "Article 21A", "5 years").
- **Gentler on the database** than the POC: jobs claimed and finished in batches (one `updateMany` with a lease token, one `bulkWrite`), the index work paced at 30 writes a second (`WritePacer`, half the attempts budget), and the backlog looked for only when the queue is idle (again next tick while it finds work, otherwise after ten minutes).
- **The probe works at the database** (no route exists yet): two organizations, three questions, the scopes and the previous-year figures checked, everything it made removed.
- In passing: `Intelligence.computedAt` became optional (a question indexed without repeat figures must still save), `qi:relations` writes `intelligence` field by field (it overwrote the whole block), and the queue's figures were added to `GET /api/health/load` (`ops.questionIntelligence`), which shows only probes it names.

- [x] The jobs collection with leases (batched claims); the queue on `SchedulerRegistry` and the `questionIntelligence` ops probe, shown on `GET /api/health/load`.
- [x] Enqueue in `QuestionsService.publish()` and `promote()`, free work only.
- [x] `entities` (without `aliasOf` and `kind`) and `entity_edges`, attached in the free index job; Tier A statistics only. The POC's service split into `QuestionIndexService`, `QuestionHashRelationsService` and `QuestionEntityService`, with `helpers/question-tier.ts`, `helpers/option-entities.ts` and `helpers/write-pacer.ts`.
- [x] Env keys `QUESTION_INTELLIGENCE_QUEUE_ENABLED` and `_INTERVAL_MS`, commented out in `qbank-deploy/.env.example` and passed through in `compose.local.yml`, on the deploy branch (POC `2933498`, without its paid-stage keys).
- [x] `probe:question-intelligence` v1 (two tenants, at the database); the queue off checked by hand (below).
- [x] Docs: `doc/02`, `03` (Entity, EntityEdge, QuestionIntelligenceJob, the new `intelligence` fields), `09`, `11`, `ARCHITECTURE.md`, the API `CLAUDE.md` (environment, commands, rules), and the `qbank-deploy` README.

**Exit:** publishing a question on the stack indexes its free work and entities within a tick; the entity counts match the POC's (4,166 options in two or more papers); the probe passes.

**Verified (2026-11-29):**
- `qi:relations --apply` brought the bank to `NORM_VERSION` 2 (14,858 fingerprints; generic option sets 3,892 to 3,946); edges and repeat figures unchanged (13 and 42; 104).
- With a 10-second interval the queue indexed the whole v3 bank, 14,858 questions, in 64 minutes at the paced 30 writes a second, with no failed job; a new publish is indexed within a tick (3 s in the probe).
- **Entities agree with an independent count** from the bank with the same helper: 29,409 entities, **4,146 options in two or more papers** and 1,063 answers in two or more papers (the POC: 4,166 and 1,088 on its older seed with the older word list); 54,023 `co_option` and 28,743 `answer_distractor` links; no dangling entity id.
- `probe:question-intelligence`: **9 of 9**. Each organization's copy links to the previous-year question and A's twin under its own scope, the two organizations are never linked, the previous-year repeat count, the 29,409 entities and the 93,604 counted links do not move, and A's copy is attached to the seed's 4 entities. It purged its questions, edges and jobs and removed its two organizations.
- **Queue off** (`QUESTION_INTELLIGENCE_QUEUE_ENABLED=false`): `GET /questions` answers 200, a question is created and published, and stays unindexed; its job waits (`pending`). Back on, the job is finished as skipped (its question had been purged), the idle backlog look queues nothing, and a quiet tick takes 27 ms. `ops.questionIntelligence` reads `enabled: 0` off and `1` on.
- `pnpm run build` and lint on every changed file are clean. The stack runs the rebuild branch's api with the queue on at its default 60 s.

## Phase 5: API, the pattern model and the backtest

**POC reference:** `bd26248`, from these files: `patterns/pattern-model.ts` and `src/scripts/qi-backtest-patterns.ts`.

**Brief to give:** the pure pattern model, one implementation for both the snapshots and the backtest; the nine signals and which reach a reader (the owner's pick: the core by recency, the newcomers already repeating, the frequent distractors never yet the answer); the backtest's units (`--unit`, `--track`, `--k`).

**Decisions at the brief (2026-11-29):**
- **Six signals, not nine:** `frequency` (the baseline), `always_asked`, `answer_frequency`, `recency`, `new_and_spreading` and `distractor_to_answer`. The POC's `option_family`, `cross_level` and `due` never beat the baseline, were shown to nobody and cost time in every snapshot rebuild; they wait in the opportunities to-do.
- **The backtest reads the database**, through one corpus query (`loadPatternCorpus`) that the Phase 6 snapshots also use, so papers added through the admin are measured too. The POC read the old v2 seed files.
- **The model is ported in two halves:** the rankings and the backtest now; the snapshot and forecast builders in Phase 6 with the code that uses them. `patternSignal` stays internal until Phase 6.

- [x] `pattern-model.ts`, pure: the entity index, the six signals, `runFold`, the subtopic unit (the concept unit joins in Phase 9).
- [x] `patterns/pattern-corpus.ts`: the one corpus query (Tier A only).
- [x] `pnpm run qi:backtest`, over the database.
- [x] The backtest table cited in the API roadmap (its Phase 4), and the three dropped signals in the opportunities to-do.

**Exit:** `qi:backtest` over the seed reproduces the POC's table (recency edges out frequency; the newcomer and distractor lists sit five to ten times above their base rates).

**Verified (2026-11-29):**
- `qi:backtest` over the stack's v3 bank (14,858 previous-year questions, 2021 to 2025, 56 folds in 4.8 s, peak RSS 479 MB) gives the POC's verdicts: `recency` beats `frequency` at 10th, 12th and degree level and overall (any role: 92 against 91, 49 against 48, 39 against 32, 100 against 99); the newcomers it picks come back at 43% against 6% for all newcomers (POC: 44% against 6%); the distractors it picks become the answer at 32% against 10% (POC: the same).
- One finding the POC's digits hid: **at degree level the distractor list does no better than its cohort** (4% against 4%), so Phase 7 should say less there.
- The same code over the POC's own database (restored from the dump into a scratch database, since dropped) gives identical figures: that database already held the v3 bank. The POC's published table came from the older v2 seed files, which is why its digits differ by a few points.
- `pnpm run build` and lint on every changed file are clean.

## Phase 6: API, snapshots, the forecast and the overlays

**POC reference:** `bd26248` and `d37e35b`, from these files: `pattern-snapshot.service.ts` (`maintain`, `rebuild`, `rebuildOverlay`, `read`, `readOverlay`) and the patterns DTOs. Not `learnerBody` or the public `GET /papers/patterns/:level` (R11).

**Brief to give:**
- The snapshot per level and track, rebuilt after a quiet tick at most every ten minutes.
- `forecast` as the owner's pick.
- An overlay is the caller's own organization's, taken from the token.
- The memory budget: the POC's first rebuild peaked at 725 MB RSS.

**Decisions at the brief (2026-11-29):**
- **Customers read the full forecast too** (the owner: "one of the marketing and selling points"): `GET /analytics/patterns` is open to any staff with `analytics:view`, vendor or customer; the overlay stays each organization's own.
- **Each snapshot carries its lists' track record**: the forecast rebuilt for every year of the track with two years before it (as the backtest picks its folds), scored against that year and averaged, each list against its own cohort. Phase 7 shows it beside the lists and qualifies or hides a list with no lift.
- **Memory is not a limit, but the rebuild is kept lean** (the owner): it holds memory only while it runs, at most every 10 minutes and only when previous-year questions changed; entity statistics are written in paced chunks and one scope is built at a time, toward 450 MB with the heap capped.
- Left out, per R18 and R11: the "later asked" summaries, concept forecasts (Phase 9), the knowledge map (Phase 13), the `due` signal's per-entity fields, and the learner route and its cache.

- [x] `pattern_snapshots`, `maintain` in the queue (System snapshots at most every 10 minutes when the corpus changed; overlays every minute at most when an organization's questions did; none for a removed organization), and entity statistics on `entities` (paced, only where changed).
- [x] The snapshot builders and the track record in `pattern-model.ts`.
- [x] `GET /analytics/patterns` (any staff with `analytics:view`) and `GET /analytics/patterns/overlay` (the caller's own; 404 for the vendor), both behind the flag.
- [x] The `patternSignal` enum on config.
- [x] `probe:question-intelligence` covers the overlays and the routes, and its cleanup now really removes what it makes.
- [x] Docs, including the "before building a feature that reads patterns" checklist in `INTEGRATION.md` (track records beside lists; no learner reader).

**Exit:** 14 snapshots built on the stack; the overlay is built for a customer test organization; RSS within the POC's figures; the probe covers the overlay's scoping.

**Verified (2026-11-29):**
- 14 System snapshots on the stack, over 14,858 previous-year questions; the general track's all-levels core starts ഇന്ത്യ, തിരുവനന്തപുരം, ഇടുക്കി, ജവഹർലാൽ നെഹ്റു, കേരളം.
- **Memory, with the heap capped at 400 MB** (`NODE_OPTIONS`, a new local-only pass-through in `compose.local.yml`): a full rebuild with all 29,409 entity writes peaked at **351 MiB** in 65 s; one with no entity to rewrite, 368 MiB in 10 s. Uncapped on a large box the heap grew to 667 MiB before V8 collected, and fell to 90 MB heap and 174 MB RSS within a minute: garbage, not need.
- **Track records** (general track, three held-out years 2023 to 2025; 7th level 2024 only): all levels, the core 93% against 9% (10.3 times), the newcomers 43% against 6% (6.9), the distractors 32% against 10% (3.1); **degree level, the distractors 4% against 4% (0.9): no lift**, as the backtest found. A first version held out only the latest year, 2025, nine papers so far, and read noise (the distractors 0%); it now averages the years, as the backtest does.
- `probe:question-intelligence`: **16 of 16**, now with each organization's overlay (A: 2 questions, both matching a previous-year one, one duplicate pair in its bank; B: 1 and 1, none), the vendor's overlay 404, a customer reading the full snapshot (50 core entries, its track record), and both routes 404 with the flag off.
- **Found and fixed:** the Phase 4 probe's cleanup never removed its questions (a published question cannot be purged straight away, the vendor cannot delete another organization's question, and the probe did not check the answers), so three probe questions sat published in two removed organizations, and the first overlay pass built overlays for them. The probe now bins each question with its own organization's admin, deletes its test rows from the database and checks it; overlays are no longer built for a removed organization; the three leftovers were deleted.
- The stack is left with the api on its defaults (no heap cap, the 60 s queue), 14 System snapshots, no customer question. `pnpm run build` and lint are clean.

## Phase 7: Admin, the Intelligence menu and Patterns

**POC reference:** `35e6f11` and `8979ff4`, from these files: `components/patterns/*` (including `OverlayCards.jsx`), `usePatterns.js`, `lib/analyticsScope.js` and `lib/patternFormat.js`.

**Where (decided in Phase 2):**
- **The Intelligence menu** (R14) is created here: a top-level item in Main beside Analytics, behind the flag and `analytics:view`.
- **Intelligence › Patterns:** the vendor sees the forecast; a customer sees Patterns as the menu's only child, showing their own bank against the previous-year core.

**Brief to give:** the redesign of the POC's nine stacked cards: what leads, how the views are split (tabs or sections), how evidence is worded (papers and years, never a prediction), the level and track scope control, and the customer's view. Customers read the full forecast too (Phase 6). Each list's **track record** sits beside it, and a list with no lift (degree-level distractors) is qualified or hidden. Mirror `patternSignal`, which the admin's drift check will list until then.

**Decisions at the brief (2026-11-30):**
- **One page, `/intelligence/patterns`, at Main › Intelligence › Patterns**, gated on `analytics:view` and the flag (the menu and the route alike, the superadmin included). Icons: `Radar` for the menu (`BrainCircuit` is Manage › AI), `Waypoints` for Patterns; the page chip takes the Analytics colour.
- **Tabs, held in the address with the level and track** (`?tab=&level=&track=`): **Forecast** (first) and **Topics**, the same for the vendor and a customer. **No Signals tab**: the six raw lists stay in the API; the forecast is what the backtest found worth showing.
- **The customer's comparison against their own bank is deferred** (the owner, 2026-11-30, during the build): no Our bank tab and no "In our bank" mark in this phase. The overlay route from Phase 6 stays as built, unread by any screen. Written up in `qbank-api/doc/to-dos/question-intelligence-opportunities.md` ("A customer's own bank against the patterns") with the placement agreed at the brief (an Our bank tab after Forecast, the coverage as a ring, two tiles, the gaps as a table, each core row marked) and the API change it needs (the overlay's gaps lifted from 25 to the whole core), which this phase reverted rather than ship unread.
- **`patternSignal` is listed as not mirrored** in the admin's drift manifest, with a reason: the page reads the forecast's lists by their keys and matches no signal value, so a mirrored constant would be dead (R8).
- **The forecast leads**: the core list first and widest, the newcomers and the distractors side by side under it. Copy states counts and past results, never "will be asked".
- **Every list carries its track record** in one sentence ("Checked on 2023 to 2025: 93% came up again, against 9% for any option at this level"). **A list below 1.5 times its cohort is folded** to one line saying it has done no better than chance at that level so far, with Show anyway; a list with fewer than 5 papers to check says "Too few papers to check yet" instead of a figure.

- [x] `FLAGS.QUESTION_INTELLIGENCE` and the drift manifest entry (`patternSignal` not mirrored, with its reason, as decided above).
- [x] `API_PATHS.ANALYTICS_PATTERNS` and `getPatterns` in a new `src/services/apis/intelligenceApi.js`.
- [x] The menu entry, its route group (`/intelligence/patterns`, `/intelligence` redirecting there) and its gates (`analytics:view` and the flag; the vendor's and a customer's staff alike).
- [x] The Forecast and Topics views for the vendor and customers; the shared scope helpers (`src/lib/analyticsScope.js` and `src/hooks/useAnalyticsQuery.js`, moved out of the analytics page, which now imports them). The customer's own-bank view is deferred (above).
- [x] Docs: a new `docs/features/intelligence.md` (indexed), `docs/arch/08-layout-navigation.md`, `01-service-layer.md`, `03-routing-auth.md`, `05-enums-constants.md`, the shared-atoms manifest, `analytics-dashboard.md`; `INTEGRATION.md`; the API's to-do list.

**Exit:** a vendor and a customer staff member each see their view on the stack; the flag off hides the menu; `lint`, `check:copy` and `check:drift` are clean.

**Verified (2026-11-30):**
- A browser walk on the prod-parity stack, **24 of 24**:
  - With the flag off, the superadmin has no Intelligence menu and `/intelligence/patterns` goes to the dashboard.
  - With it on, the superadmin, a vendor `admin` and a customer organization's owner each see the menu, land on Patterns from `/intelligence`, and read the core with its record ("93% came up again", against 9%, general track, all levels) and the "Built from 150 previous-year papers (2021–2025)" sentence.
  - Degree folds its distractors (4% against 4%), and Show anyway opens them; Degree on the technical track says "Too few papers to check yet".
  - The Topics tab shows its three cards; an unknown address falls back to Forecast, all levels, general; no em dash on the page.
- The fixture accounts are made by the walk and deleted after: the stack's old QA accounts went with the Phase 3 reseed. The flag's override is cleared, so it reads off as before.
- `pnpm lint`, `check:copy`, `check:drift` against the stack (39 enum groups, 4 flags, 7 keys not mirrored by design) and `check:bundle` (first load 257 KB gzipped, budget 350; the page is its own lazy chunk) are clean.
- **Left for later, recorded in `qbank-admin/docs/features/intelligence.md` and written up with what each would take in `qbank-api/doc/to-dos/question-intelligence-opportunities.md`:**
  - The topic lists carry no track record, because the API scores only the option lists.
  - At Degree level, English grammar options ("isn't it?", "for") reach the core. They are real options of grammar questions, not facts; the owner decides whether to keep them, mark them or leave them out.

## Phase 8: API, runs (batch or queue, a model per stage) and the prompt registry

**POC reference:** none for runs; the AI classifier on `master` is the model: `src/ai-tagging/ai-tagging.controller.ts` (`runs/preview`, `runs`, `runs/:runId`, `cancel`, `retry-failed`), `dto/ai-tagging-runs.dto.ts` (exactly one of `examIds`, `questionIds`, `questionFilter`), `model-presets.ts` and the OpenAI Batch client in `src/ai-tagging/openai/`.

**Brief to give (R15, R19):**
- **What a run is:** a person picks exam papers, chosen questions or a filter, and one or more stages; a preview counts the questions and prices the paid calls; the run is then worked, with progress, cancel and retry of what failed, and its cost recorded. Stages arrive with their phases: concepts (9), embed and match (17), explanations (19).
- **Two modes:** **Batch**, through OpenAI's Batch API (about half the price, back within 24 hours, the classifier's batch client and job folder reused), and **Queue**, direct calls worked by the lease queue (minutes). The preview prices both.
- **A model per stage,** chosen from presets in the shape of `model-presets.ts`, with a default for each stage.
- **The prompt registry (R19):** each stage's prompt lives in code with a version; a route lists every stage's current prompt, and every item a run writes keeps its prompt version and the exact inputs sent, so "Prompt used" can be shown for it. Prompts are viewed, never edited, in the admin.
- The permission: a new `intelligence` resource (for example `intelligence:read` and `intelligence:run`) or an existing one, and its role defaults.

**Decisions at the brief (2026-11-30):**
- **Routes under `/intelligence/*`,** each behind the flag and a permission, and refused in the service for anyone outside the System organization: `GET capabilities`, `GET prompts`, `POST runs/preview`, `POST runs`, `GET runs`, `GET runs/:runId`, `POST runs/:runId/cancel`, `POST runs/:runId/retry-failed`, `POST runs/:runId/second-try`.
- **The permission is a new resource:** `intelligence:read` (runs, prompts, later Overview) and `intelligence:run` (preview, start, cancel, retry, second try). The superadmin holds both, the vendor `admin` holds `read` only, and no customer role holds either; `run` is granted to a person by override.
- **A preview always comes first and prices both modes** (Batch at the Batch rate, Queue at the standard rate), per stage and in all. **No price guard** on starting a run (the owner: only the superadmin runs), so `POST runs` takes no expected cost.
- **The selection is exactly one of** `examIds`, `questionIds`, a `questionFilter` or **`all: true`** (everything published the stage may read). Leaving `stages` out means **every built stage in order, with its default model**; with `all: true` and Batch that is the **one click** that rebuilds the paid results after a database rebuild (Phase 11 gives it a Run everything button).
- **"Already done" is decided from the results, by prompt version and input hash**, never from earlier run items alone, so what the Phase 10 bundle restores is never paid for again and a question whose text changed is sent again. A unit waiting in another run is skipped too. No "redo anyway" switch.
- **A second try with another model** (the classifier's 0049 D4, made general): a stage may declare a gate (low confidence or a failed check) and a second-try preset; a unit under the gate gets a second item on that preset, by itself by default (`auto`), or by hand through `second-try`. Each stage's gate and second-try model are settled at its own brief (Phases 9, 17, 19).
- **The estimate is measured:** tokens per unit from the last finished items of that stage and prompt version, and bytes over four only before any (Malayalam is three bytes a character, so bytes over four misreads it).
- **One OpenAI price table,** `src/common/openai-prices.ts`: standard and Batch prices per model, each dated, kept up to date by hand and read by the runs and the classifier's presets alike. New models are added to it as their stages arrive.
- **Two modes, worked by the existing tick after the free index work:** Batch submits parts lazily (two in flight at most), polls and imports them; Queue makes four direct calls at a time under the `WritePacer`, and the tick runs again at once while a run has work. **No job folder:** a part's file is written to the temp directory and deleted once uploaded; the audit trail is the prompt used on each result.
- **The batch client moves to its own `src/openai/` module** (`src/common` holds no services), takes its endpoint, and its 503 reads `AI is not set up on this server`.
- **The prompt registry:** versions frozen in code; `PromptUsed { stage, version, presetId, model, mode, pass, runId, inputs, at }` on every result (the inputs are the exact user message sent; the system text is named by its version).
- **The stand-in stages** verify it with no paid call: `stand_in` (one item a question, a confidence, a gate) and `stand_in_followup` (its units chosen when it starts, from the first stage's results), both on an in-process provider that answers like OpenAI's direct and Batch calls, finishes a batch on its second check and fails one item in ten on its first try. Only the superadmin runs them; they write their run items and nothing else.
- **No env key and no `qbank-deploy` change in this phase.** The stage, mode and status enums stay internal until the admin shows them (Phase 11).

- [x] The run collection and its routes: preview, create, list, read, cancel, retry failed (`intelligence_runs`, `intelligence_run_items`, `IntelligenceRunsModule` in `src/question-intelligence/runs/`, plus `runs/:runId/items` and `second-try`).
- [x] The two modes and the model presets per stage (`IntelligenceRunWorker` on the queue's tick; `StageDefinition` presets in the shape of `model-presets.ts`).
- [x] The prompt registry route and the stored prompt inputs on each item (`src/question-intelligence/prompts/prompt-registry.ts`, `GET /intelligence/prompts`, `PromptUsed` on every result, the exact `input` on every item).
- [x] The permission and its role defaults (`intelligence:read` for the superadmin and the vendor `admin`, `intelligence:run` for the superadmin).
- [x] The one-click selection (`all: true`, and every built stage when `stages` is left out), the second try with another model under a stage's gate, and the measured estimate (added at the brief).
- [x] One OpenAI price table, `src/common/openai-prices.ts`, read by the runs and the classifier's presets; `OpenAiBatchClient` moved to `src/openai/` (`OpenAiModule`).
- [x] The probe gains a run.
- [x] Docs: `doc/02`, `03`, `04` (the `admin` default), `09`, decision 0015's link, `ARCHITECTURE.md`, the API `CLAUDE.md` and `AGENTS.md`, `INTEGRATION.md`, and the root `CLAUDE.md`.

**Exit:** on the stack, a run with a stand-in stage can be previewed, started in either mode, followed, cancelled and retried; nothing paid starts from a publish.

**Verified (2026-11-30):**
- `probe:question-intelligence` on the prod-parity stack, **42 of 42** (the queue interval at 10 s for the walk, then put back), the 26 new checks being:
  - A publish queues only the `index` job: no run item, no run nobody started.
  - Capabilities list both stand-ins with priced presets; the prompt registry shows `qi-stand-in-v1` as current; every stage over everything is a 400 (`No intelligence stage is built yet`) while none is built.
  - The preview counts 40 units and prices both modes ($0.000358 Batch, $0.000715 Queue, by bytes), prices the second try per unit, and marks the later stage as settled at its start.
  - A Queue run of 40 questions and both stages finishes in 20 s with its 3 planned failures. The 12 unsure answers take their second try by themselves on `stand-in-strong`, and the later stage starts after the first, from its 37 answers. It records its cost, and each item keeps its prompt used (the version, the exact input, the input hash). `retry-failed` sends the 3 again, and the run ends `done` with all 40 later units; a second retry sends nothing. The same questions previewed again send 0 (40 done) with a **measured** estimate.
  - A Batch run of 30 goes out in parts and imports them as they complete (61 s, 3 parts with the failures' re-sends); its 7 unsure answers wait for `second-try`, which sends them; the failures retried in Queue mode finish it.
  - A Batch run cancelled mid-part keeps the half that came back (100 done) and cancels the rest (100). A Queue run cancelled while working cancels the 150 not yet claimed, and the 50 in flight finish.
  - The vendor `admin` reads runs and gets 403 on a preview; a customer's owner gets 403; every run route is a 404 with the flag off; the probe deletes its runs, items and admin.
- `check-organization-isolation`, **461 of 461**. The classifier's capabilities read the same Batch prices from the new table.
- `pnpm run lint` and `pnpm run build` are clean; no em dash in any new message.
- **No admin change:** the access editor names the new `intelligence` resource from its key, and the run enums stay internal until Phase 11.

## Phase 9: API, concepts as a run stage

**POC reference:** `62b651e`, `e2f5313` and `b6f8fe9`, from these files: `question-concept.service.ts`, `schemas/concept/`, `prompts/concept-prompt.ts` (v2) and `src/scripts/qi-export-concepts.ts`.

**Brief to give:**
- The concepts stage (replacing the POC's `POST /concepts/build`), in both modes, with its model preset and prompt `qi-concept-v2` in the registry.
- Merging on the normalised English name only; rejected concepts kept as tombstones; the bare-figure guard.
- **Words with two meanings (R21):** an entity seen in two or more subjects is sent with a sample question per subject and may come back as several concepts, one per meaning; each question's option attaches by its subject. How a reviewer sees a split on the Concepts queue.
- Subtopic and concept forecasts in every snapshot.
- The priced sample (100 calls, about $0.06) before the full run (about $2.2), each on the owner's yes.

**Decisions at the brief (2026-11-30):**
- **Models: GPT-6 Luna first, GPT-6.1 Terra for the second try** (the owner). Terra joins the price table at $1 / $5 standard (OpenAI's rate) and $0.50 / $2.50 Batch (read on aggregator sites only, noted as such). `concept-mini` stays as an alternative preset; `QUESTION_INTELLIGENCE_CONCEPT_MODEL` names the default preset.
- **One prompt, `qi-concept-v3`** (replaced by `qi-concept-v4` after its sample, the owner's call; v4 adds that the model never names a sample question's answer and that a person, place, state, organization or number is one meaning everywhere, and the gate gains a fourth check for such a split): v2's text with its number rule, plus meanings. The user message carries the option, its spellings and a sample question per subject (three for a one-subject entity); the answer is a list of meanings, each naming the subjects it covers. Only v3 is in the registry (v2 never ran in the rebuild). The input leaves out counts that grow with the bank, so "already done" holds until a new subject or spelling appears.
- **The second-try gate is three checks in code, never a confidence the model reports:** a bare figure (the option says what its number counts, the name is the figure only); meanings that do not cover exactly the subjects given; no usable name (an empty English name, or a Malayalam option with no Malayalam name, kind `other` excepted). A unit that fails goes to Terra once; Terra's answer is kept as given, and a bare figure is still keyed by the option's own text so it never merges. A first answer under the gate is not applied while its second try is on its way.
- **Every option is sent** (29,409 entities on the v3 bank, about $1.2 as a Luna Batch), not only those in two or more papers, so one-off spellings can join a concept that has really been asked several times.
- **Words with two meanings (R21):** an entity points at one concept per meaning (`Entity.concepts [{ conceptId, subjectIds }]`, empty subjects meaning all), and a question's option attaches to the meaning of the question's subject, else the meaning with the most papers. Each entity keeps the model's answer and its prompt used (`Entity.conceptAnswer`).
- **Routes under `/intelligence/concepts`** (`GET`, and `PATCH /:id/review`), `question:moderate`, the System organization only, behind the flag. The list gives each concept's members with their subjects, other meanings and prompt used, so Phase 12 can show a split.
- **`conceptKind` and `conceptReviewStatus` go on `/api/config`**; the admin lists them as not mirrored until Phase 12.
- **`qi:export-concepts` is not ported:** the backtest reads concepts from the database (`--unit=concept`), and Phase 10's bundle does the exporting.
- **Verification:** a stand-in preset on the concepts stage (superadmin only, never the default) for the probe, at no cost; then a sample of 100 entities on Luna with Terra for its second tries, run in Queue mode on the stack with `OPENAI_API_KEY` passed from the owner's shell for that run only, after the owner has seen its preview price. The full run waits for a separate yes (or Phase 22).

- [x] `concepts` and `intelligence.conceptIds` (with `Entity.concepts` and `Entity.conceptAnswer`; the resolver in `patterns/concept-resolver.ts`).
- [x] The concepts stage; `GET /intelligence/concepts` and `PATCH /intelligence/concepts/:id/review` (`question:moderate`), vendor only and behind the flag.
- [x] The `conceptKind` and `conceptReviewStatus` enums (on `/api/config`; the admin's `NOT_MIRRORED` until Phase 12).
- [x] The backtest's `--unit=concept` (`qi:export-concepts` not ported, as decided at the brief).
- [x] The env key `QUESTION_INTELLIGENCE_CONCEPT_MODEL` as the stage's default, commented out in `qbank-deploy/.env.example` on the deploy branch.
- [x] Docs: `doc/02`, `03`, `09`, the API `CLAUDE.md`, `ARCHITECTURE.md`, `INTEGRATION.md`, the deploy README, the admin's `05-enums-constants.md`.
- [x] **The sample's quality** (the exit below): v3's sample failed; v4 and its comparison passed (below).

**Exit:** the sample shows no number merges and each concept shows its prompt used; the snapshots carry `conceptForecast`; the probe covers vendor-only.

**Verified (2026-11-30):**
- `probe:question-intelligence` on the stack, **51 of 51**, the concept checks on the stand-in preset: ശനി split by subject (S2, S8), a counted number sent to the second try and named in full, the prompt used on every member, a rejected concept let go of, a customer's owner refused, the real model refused without a key, and cleanup. The one click over everything is the concepts stage alone: 29,409 entities, $1.60 Batch and $3.21 Queue by bytes.
- The snapshots: the rebuild after the sample relinked 711 previous-year questions and 111 concepts in 10 s; `conceptForecast` for every level on the general track has 50 core entries with a track record of 84% against 49% (lift 1.7); ശനി attaches as Saturday in all 17 S8 questions and Saturn in all 4 S2 ones. `qi:backtest --unit=concept` reads them.
- `pnpm run lint` and `pnpm run build` clean.

**Sample (2026-11-30), on the owner's yes:** 96 entities from 31 chosen questions, Luna in Queue mode with Terra for 4 second tries, about $0.015 (measured: 738 tokens in and 59 out an entity, so the full run is about $1.52 as a Luna Batch). The key was read from `qbank-api/.env.local` for that run only and taken off the stack after.
- **Right:** no number merged (every count kept its unit: "3 kilometres", "540 kilocalories per kilogram"); the real two-meaning words split correctly (ശനി, ബുധൻ, വ്യാഴം, വെള്ളി, ചൊവ്വ: planet in science, weekday in mental ability); every member shows its prompt used.
- **Wrong, and the gate did not catch it:** for a place, a person or a state offered as a distractor, Luna named the answer of the sample question instead of the option, so the option was "split" into other things and wrongly merged: തിരുവനന്തപുരം became Kollam in S11, Alappuzha in S12 and Kochi in S5; ജവഹർലാൽ നെഹ്റു became Gulzarilal Nanda, Abul Kalam Azad and Homi J. Bhabha; ഉത്തർപ്രദേശ് became Kerala and Karnataka; 150 രൂപ became "₹250 per day". 10 of 111 concepts are false merges of this kind, and 13 of 18 splits are false.
- **Two smaller faults:** an option in scientific notation ("25 x 10³") counts the `x` as a unit word, so the bare-figure check fired wrongly and sent 3 options to Terra for nothing; and Luna once wrote a subject as "S2 (Geography)" rather than "S2", which the gate caught and Terra fixed.
- **The owner's call:** a v4 prompt, a fourth check, the two small fixes, and a second sample on the same 96 entities with a Terra comparison.

**Second sample (2026-11-30), on the owner's yes, `qi-concept-v4`:** the same 96 entities, the stack's v3 concepts reset first, then reset again between the two runs. The key was read from `.env.local` for those runs only and taken off the stack after.
- **Luna, Terra for the second try** (the decided default): **no false merge** (0 of 100 concepts), the four real two-meaning words split right (ശനി, വ്യാഴം, വെള്ളി, ചൊവ്വ), and one split missed (ബുധൻ named Wednesday in a science question too). 3 second tries: Uttar Pradesh split into two meanings (the fourth check; Terra joined it into one), ചൊവ്വ (Terra kept the real split), "4 കി.മീ." with no Malayalam name (Terra left it so). About $0.014 in Queue mode.
- **Terra for every entity** (`concept-terra-first`, no second try): **no false merge** either (0 of 101); ബുധൻ split right, വ്യാഴം missed, and മരം split into tree and wood. It reads rare Malayalam words better (പിപഠിഷു "one who desires to study", where Luna had "to drink"; ഏകാകകി "solitary person", where Luna gave the grammar question's point); the rest differ in wording only. About $0.115 in Queue mode, eight times Luna.
- **Full run, measured:** about $1.65 as a Luna Batch with the Terra second tries (the one-click preview over the 29,313 entities still to name), against about $18 with Terra for every entity.
- **Exit met:** no number merged; every concept shows its prompt used; the snapshots carry `conceptForecast`; the probe covers vendor-only. The stack keeps the Terra run's 101 concepts; the probe's concept checks now pick a word and a counted number with no concept yet, and leave real concepts alone (51 of 51 again on v4).

## Phase 10: API, the results bundle (export and seed)

**POC reference:** none; the seed files and their manifest are the model: `data/dumb/questions.bulk.v3.json`, `pscdatabuilder.classification-manifest.json`, `src/seeder/`, and `qbank-deploy/scripts/bootstrap.mjs`.

**Brief to give (R16):**
- The bundle's shape: one versioned file beside the question seed files in `data/`, committed, with a manifest (bundle version, `NORM_VERSION`, models, prompt versions, counts, exported at) and one section per kind of result.
- What it holds: the concepts and their reviews now; the embeddings, verdicts and relation reviews (Phase 17) and the explanations (Phase 19) add their sections. What it leaves out: everything rebuilt from the questions.
- Each row keyed by question id with its question's text hash: a row whose question changed is skipped and the question queued again.
- Where the import runs: the seed step, so the server's bootstrap seeds it too; whether a model, dims or prompt change refuses a section or re-queues it.

**Decisions at the brief (2026-11-30):**
- **No export script and no manifest** (the owner: the first brief had too many steps). The owner exports the result collections from MongoDB by hand, as he made the question and paper seed files, with selected fields, and adds them to `data/dumb/` with a version in the file name: `concepts.bulk.v1.json` (collection `concepts`, every row, rejected tombstones included; fields `_id`, `slug`, `kind`, `labels`, `aliases`, `members`, `review`, `model`, `promptVersion`) and `entities.bulk.v1.json` (collection `entities`, filter `{ "conceptAnswer": { "$exists": true } }`; fields `_id`, `norm`, `label`, `labels`, `normVersion`, `concepts`, `conceptAnswer`). Plain JSON arrays in MongoDB's extended JSON, not compressed. Phases 17 and 19 add their collections to the same list.
- **The seeder reads them when present**, in the import the bootstrap already calls, **before the questions**, keeping each exported `_id`, so a concept's members still point at their entities and the queue finds the entities already made. It **fills in and never overwrites**: a missing concept is added; an entity's answer is written only where the database has none or an older one; a review only where the database still has `auto`. An entity from another `NORM_VERSION` is skipped and reported. A dry run reports the counts, and the bootstrap prints them.
- **v1 is made by Claude** from the stack's 101 sample concepts, with one review of each kind, to check the round trip on a reseeded stack (the owner allowed the reseed); **the owner makes the real export himself** after the full run.

- [x] The export, by hand as decided at the brief (no `qi:export` script): the two collections, their filters and fields, written up in the API's `doc/02-modules.md` (SeederModule); and the import in the seed step (`IntelligenceSeedService`, called by `POST /seeder/import` before the questions, its counts in the response's `intelligence` block).
- [x] `qbank-deploy/scripts/bootstrap.mjs` prints the restored counts (the seeder does the import, so the bootstrap needs no step of its own), on the deploy branch.
- [x] v1 committed: `data/dumb/concepts.bulk.v1.json` and `entities.bulk.v1.json`, the stack's 101 sample concepts (Terra, `qi-concept-v4`) with one confirmed (Saturn) and one rejected (Wood, മരം's second meaning).
- [x] Docs: `doc/02`, `03`, the API `CLAUDE.md`, and the `qbank-deploy` README (`scripts/README.md` is not touched: there is no script).

**Exit:** on a fresh stack, seed plus the bundle restores the concepts and their reviews with no paid call.

**Verified (2026-11-30):**
- **The round trip on a fresh stack:** the stack's database dropped and reseeded (taxonomy, 163 papers, 14,858 questions), with no OpenAI key on the API. The seed printed `concepts added 101 of 101 ... entities added 96 ... of 96`, and the database held them before the queue had indexed anything: 101 concepts, 96 named entities, 4 split entities, both reviews, every member resolving to its entity, ശനി as Saturn in S2 and Saturday in S8 with its prompt used (`qi-concept-v4`, the exact inputs, the original date).
- **Fill in, never overwrite:** a second seed changed nothing (101 there already, 96 kept); with Saturn put back to `auto` and one answer dated older and another newer, a seed applied the one review, replaced the older answer and kept the newer; a dry run over a copy of the files with one entity marked `normVersion` 1 left that entity out (95 kept, 1 left out).
- **A second fault, found by the reseed and fixed:** the concepts stage read an option's sample questions from the links the queue writes, which were still being made, so mid-indexing an input changed, a restored answer looked not done, and the probe's stand-in run re-answered 7 real entities and its cleanup removed them (101 concepts fell to 94). The stage now reads options from the questions' text with the queue's own `optionEntities`, and a stand-in answer never replaces a model's. A re-seed restored the 7 (`concepts added 7 of 101 ... answered 7 of 96, 89 kept`), and a preview over the sample's 31 questions at 9,731 of 14,858 indexed read all 96 as done, nothing to send: the inputs match the original run's exactly. Without the fix, a paid run started right after a rebuild would have paid again for what the seed restored.
- **A fault found and fixed on the way:** an earlier probe run had rejected the real Saturday concept (it picked ശനി before the probe learnt to choose an entity with no concept yet). Saturday was put back to `auto` before the export, and the probe now rejects only a concept its own stand-in run made.
- `probe:question-intelligence` on the reseeded stack once the queue had indexed it, **51 of 51**, the real data untouched (101 concepts, 96 answers, both reviews).
- `pnpm run lint` and `pnpm run build` clean.

## Phase 11: Admin, Intelligence › Overview and Runs

**POC reference:** none for runs; the AI classifier on `master` is the model: `src/pages/ai-classifier/` (`PrepareRunModal` with its papers step, `RunDetailDrawer`, `RunHistoryTableRow`, `ApproxCost`).

**Where (decided in Phase 2):**
- **Intelligence › Overview:** what is indexed, the last runs, the queue's health and the month's spend.
- **Intelligence › Runs:** run history and Prepare run (scope, stages, Batch or Queue, model per stage, the cost preview), and each stage's current prompt.
- **Run intelligence** as a row action on Exam Papers and in the question drawer, opening Prepare run with that paper or question chosen.

**Brief to give:** how much of the classifier's prepare-run flow to reuse; how the mode and model choice and the cost preview read; where a stage's prompt is shown; who sees Overview and Runs.

**Decisions at the brief (2026-11-30, the owner took every recommendation):**
- **Places and gates:** Main › Intelligence › **Overview** (`/intelligence/overview`) and **Runs** (`/intelligence/runs`, the run drawer at `?run=<id>`), both `intelligence:read`, vendor only, behind the flag; the menu reads Overview, Runs, Patterns, and shows to anyone with `analytics:view` or `intelligence:read` (a customer still sees Patterns only); `/intelligence` lands on Overview for `intelligence:read`, else Patterns. Prepare run, Run everything, Stop, Retry failed and Send second tries need `intelligence:run`.
- **Run intelligence** in three places, each opening Prepare run with its selection fixed: the Exam Papers row menu (**published original papers only**), the question drawer's footer (a published System question), and **the Questions list's selection bar** (the chosen questions, or all matching the list's filters), the one place the filter selection comes from.
- **Prompts are a second tab on Runs** (`?tab=prompts`), read only, with every version, plus a View prompt dialog from Prepare run and from each item's prompt used.
- **The classifier's published-paper picker is lifted** into `src/components/common/paper-picker/` (its classifier-only props optional) and the classifier imports it from there; `ApproxCost`, `formatUsd` and `formatTokens` move to shared code. Prepare run is three steps: Questions, Work (a stage each with its model, the second try by itself, waiting or off, and a sample limit under More options), Price and start (both modes priced side by side, the mode chosen there).
- **Run everything** opens Prepare run at the price step with everything, every built stage on its default model and **Batch**; Queue stays selectable; Start is a separate click.
- **A new route, `GET /intelligence/overview`** (`intelligence:read`, the flag, System only, held 60 s): indexed questions, waiting and failed index jobs, option entities named, concepts and those waiting for review, the snapshots, the queue's state (with its last tick's time, new), runs working and Batch parts out, and spend **this month and last month** by stage and mode (months in India time; an index on the run items' `finishedAt`). The last runs come from `GET /intelligence/runs`.
- **Smaller API changes:** `createdByName` on every run; `unitLabel` on every item and failure (the option's text for concepts); the concepts stage's and the stand-ins' descriptions and preset texts rewritten as staff copy; the six run enums on `/api/config`.
- **Enum seam:** the admin mirrors `intelligenceRunStatus`, `intelligenceRunMode`, `intelligenceRunItemStatus`, `intelligenceStageState` and `intelligenceRunSelectionMode` with labels; `intelligenceStage` is listed as not mirrored (labels and the stand-in mark come from capabilities). The writer's and learner's drift manifests are left to Phases 21 and 22 with the three keys already missing there.
- **Stand-ins** (the two stages and `concept-stand-in`) show to the superadmin only, marked No charge.

- **Found at the build (2026-11-30):** the Questions list has no row selection at all, so it has no selection bar to put Run intelligence in. It went into the list's header instead, over every question the filters match (`questionFilter`); chosen questions come from the question drawer, one at a time. Row selection on the Questions list would be a change of its own.
- **Also at the build:** Overview's first form held all its figures for a minute, so after a run its Spent tile read $0.00 beside a Last runs row reading $0.0074. Only the bank's counts are held now; the queue, the runs and the spend are read on every request. And a preset's `standIn` mark joined the capabilities, so the admin need not guess a stand-in from its model name.

- [x] The two pages, the prepare-run flow, the run detail and the prompt view (`qbank-admin`: `src/pages/intelligence/overview/`, `runs/` with `components/run-drawer/` and `PromptsTab`, `shared/`, `IntelligenceIndex.jsx`; `src/modals/intelligence-run/` and `intelligence-prompt/`; the paper picker lifted to `src/components/common/paper-picker/`, `ApproxCost` and `src/lib/aiCost.js` shared; the five run enums mirrored with labels, `intelligenceStage` not mirrored. `qbank-api`: `GET /intelligence/overview` (`IntelligenceOverviewService`, `QuestionIntelligenceQueueService.state()`, an index on the run items' `finishedAt`), `createdByName`, `unitLabel`, each preset's `standIn`, the stage and preset texts as staff copy, the six run enums on `/api/config`).
- [x] The row actions: Exam Papers (`usePaperActions().canRunIntelligence`), the question drawer's footer, and the Questions list's header (above).
- [x] Docs: `docs/features/intelligence.md`, `exam-papers.md`, `question-management.md`, `ai-classifier.md`, the features README, `docs/arch/01`, `03`, `04`, `05`, `07`, `08`, `14` and the shared-atoms manifest in the admin; `doc/02`, `03`, `09`, `ARCHITECTURE.md` and `CLAUDE.md` (rule 13) in the API; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** a concepts run started from Exam Papers on the stack shows its preview in both modes, its progress and cost; the gates are clean.

**Verified (2026-11-30):**
- **A browser walk on the prod-parity stack, 41 of 41** (Playwright from `qbank-admin`), as the superadmin and as a vendor `admin` made for the walk and deleted after, with the queue at 10 s:
  - `/intelligence` lands on Overview, which reads 14,858 of 14,858 indexed, 96 of 29,409 options named, 100 concepts, the queue on every 10 seconds; the menu reads Overview, Runs, Patterns.
  - The Prompts tab shows `qi-concept-v4` In use, and the stand-ins for the superadmin. Run everything opens at its price: 29,313 options to send, both modes priced; nothing started.
  - **From an Exam Papers row** (057/2025, 96 questions): Prepare run opens with the paper chosen; on the Stand-in, no charge preset, the second try by itself and a sample of 20, the price reads 259 options, 3 already done, 236 past the sample, **20 to send, $0.0012 in Batch or $0.0025 in Queue**, estimated from the message size, the second try about $0.00062 each in Batch or $0.0012 in Queue. Started in Queue, the drawer followed it to Done: 24 answers (4 second tries), **$0.0074 spent**, nothing failed; an answer shows its prompt used (`qi-concept-v4`, the preset, Queue, first try) and the exact message sent, and the version opens the prompt.
  - Overview then lists the run and reads $0.0074 spent this month, by stage. The Questions list's header and the question drawer open Prepare run on the list's filters and on This question.
  - The vendor admin reads Overview, Runs, the run and the prompts, with no Prepare run, Run everything, Stop or Retry, no stand-in prompts and no Run intelligence on Exam Papers or Questions.
  - The flag off: no Intelligence menu, `/intelligence/runs` goes to the dashboard, the Exam Papers action is gone, and `GET /intelligence/overview` is a 404. The flag was put back as it was found (on, by override).
- **The real data untouched:** each walk's stand-in concepts (43), their links, the run and the accounts were removed after it, as the probe does; the stack holds its 101 concepts with 101 members, 96 named options, Saturn confirmed and Wood rejected, and no run, as before the walk.
- `probe:question-intelligence`, **51 of 51** on the rebuilt api, the real data untouched again. The api is back on its default 60 s queue.
- The API: `pnpm run lint` and `pnpm run build` clean. The admin: `pnpm lint` (warnings in files this phase does not touch only), `check:copy`, `check:drift` against the stack (44 enum groups, 10 keys not mirrored by design) and `check:bundle` (first load 259 KB gzipped of 350; it was 257) clean.

## Phase 12: Admin, Intelligence › Concepts

**POC reference:** `ccd874b`, `src/pages/concept-review/*`.

**Where (decided in Phase 2):** Intelligence › Concepts, the review queue; a concepts run is started from Intelligence › Runs.

**Brief to give:** the merge card (the spellings, papers and as-answer counts) and its "Prompt used" view; the Waiting, Confirmed and Rejected views.

**Found at the brief (2026-11-30):** the stack's 101 concepts each have **one** spelling: no two of the 96 named options came out with the same name, so nothing is joined yet and a "joined" filter is empty until the full run. Four words are split (ശനി Saturn and Saturday, ബുധൻ, വെള്ളി, ചൊവ്വ). Waiting and Confirmed count alike in the patterns; only Reject changes them.

**Decisions at the brief (2026-11-30, the owner):**
- **Place and gate:** Main › Intelligence › **Concepts** (`/intelligence/concepts`), after Patterns, icon `Tags`; `question:moderate` to read **and** review, as the API has it (no API gate change), vendor only, behind the flag; one `canReviewConcepts` in `useIntelligenceAccess` for the menu, the route and the links.
- **Views:** tabs **Waiting for review**, **Confirmed**, **Rejected**, each with its count; **most asked first**; Spellings joined and Words with two meanings are a **Show** filter, not first; a search over names and spellings and a kind filter; all in the address (`?tab=&q=&kind=&show=&page=`).
- **Cards**, not a dense list. One action word, **Reject**, on every card (not the POC's "Not the same thing"); Confirm and Undo beside it; no confirm dialog, since each can be undone.
- **Context, the owner's addition:** a reviewer must be able to read the questions behind a concept before deciding, but most names are plain at a glance, so **the questions stay folded** on each spelling until clicked, and show **only the question and its answer** (a mark when the answer is this spelling), five at a time, each opening the question drawer read only.
- **Rejecting a one-spelling concept** leaves that option with no concept: accepted, with the detail written into the docs (skipped by "already done" until the prompt version or its input changes; never this name again for that spelling, at any version).
- **"Take this spelling out" of a joined concept** is deferred to the opportunities to-do: Reject applies to the whole concept.
- **Patterns' concept forecast** stays unshown, deferred to the opportunities to-do.
- **API changes, small, on the same branch:** `counts.byStatus` (the tabs, under every filter but the status), `review.byName`, and **`GET /intelligence/concepts/:id/questions?entityId=`** (a spelling's previous-year questions in the meaning's subjects, from the questions' own option entities, so a rejected concept has them too; an index on `intelligence.entityIds`). The Questions list's `conceptId` filter is dropped.
- **Prompt used** opens in place under the spelling (version, model, mode, try, when, What was sent in words, Show exactly as sent); the version opens the prompt dialog and **Open the run** its run for `intelligence:read` only.
- **Links:** Overview's Options named tile opens Concepts and reads "N waiting for review"; a concepts answer in the run drawer has **Find in Concepts** (`?q=<option>`); "Also means" on a split word searches for the other meaning.
- **Enum seam:** `conceptKind` and `conceptReviewStatus` mirrored with labels and taken off `NOT_MIRRORED`.

- [x] The page, its route and menu entry, with the permission, the flag and vendor-only (`qbank-admin`: `src/pages/intelligence/concepts/` with its card, folds, address and review hooks; `canReviewConcepts` in `useIntelligenceAccess`; the menu entry, the route, `INTELLIGENCE_CONCEPTS_LINK`; `listConcepts`, `listConceptQuestions`, `reviewConcept`; `CONCEPT_KIND` and `CONCEPT_REVIEW_STATUS` mirrored with labels; `QuestionDetailDrawer readOnly`; Overview's tile linked; Find in Concepts in the run drawer. `qbank-api`: `counts.byStatus`, `review.byName`, `GET /intelligence/concepts/:id/questions`, an index on `intelligence.entityIds`).
- [x] Docs: `docs/features/intelligence.md`, the features README, `docs/arch/01`, `03`, `05`, `07`, `08` and the shared-atoms manifest in the admin; `doc/02` and `doc/09` and the opportunities to-do (one spelling out, the concept forecast) in the API; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** reviewing a merge on the stack changes the next snapshot; "Prompt used" shows the version and inputs; the gates are clean. (The stack has no joined concept, so the snapshot was shown with a one-spelling concept, Kozhikode, rejected and put back.)

**Verified (2026-11-30):**
- **A browser walk on the prod-parity stack** (Playwright from `qbank-admin`, the queue at 10 s), as the superadmin, a vendor `admin` and a customer organization's owner made for the walk (`qiwalk*`) and deleted after, 45 of 47 checks, the two misses being the walk's own timing (below) and passing when checked again:
  - **The flag off:** no Intelligence menu, `/intelligence/concepts` goes to the dashboard, the route is a 404.
  - **Superadmin:** Overview's Options named reads "waiting for review" and opens Concepts; the menu reads Overview, Runs, Patterns, Concepts; the tabs read Waiting for review 99, Confirmed 1, Rejected 1; the sentence reads "96 of 29,409 options in the papers named, in 100 concepts. 4 words have two meanings." with Runs linked; Thiruvananthapuram (88 questions) first; every card's questions folded.
  - **ശനി:** the tabs read Waiting 1, Confirmed 1; Saturday reads "One spelling in the papers, one of its meanings", Here: Mathematics & Mental Ability, Also means: Saturn (Geography); its Questions show 5 of 17 with their answers ("this spelling" where ശനി is the answer), Show more gives 10, and a question opens the drawer with no Edit, Delete, Archive or Publish. Saturn reads "Confirmed by Superadmin on 30 Nov 2026" and "Named by GPT-6.1 Terra with prompt qi-concept-v4", with Undo and Reject only; its Prompt used reads `qi-concept-v4` on GPT-6.1 Terra, Queue, first try, Open the run, and what was sent in words (the option, Malayalam, no other spellings, the Geography and Mathematics samples), Show exactly as sent gives the raw input, and the version opens the prompt. Also means: Saturn searches for it.
  - **Filters:** Words with two meanings shows the seven waiting (Saturday, Friday, Tuesday, Wednesday, Mars, Mercury, Silver); Spellings joined reads "No concepts match" with Clear filters; Place shows places only; all in the address.
  - **Reject and Undo, into the snapshot:** Kozhikode rejected (its toast), its 74 questions let go of it at once, the Rejected tab shows "Rejected by Superadmin" with Undo only and its questions still open. The queue's next rebuild (9.5 s, 14 scopes, 1 concept relinked) left it out of all 14 system snapshots (it was in 12). Undo put it back to Waiting, and the rebuild after that put it back in 12 forecasts and 74 questions, as before. The walk's own two checks of this read the snapshots partway through a rebuild that writes them one by one, and compared the host's clock with the container's; a second check that waits for every scope to be rebuilt, by the database's clock, passed.
  - **Vendor admin:** Concepts in the menu; Confirm on Idukki district reads "Confirmed by QI Walk Admin"; Undo.
  - **Customer owner:** no Concepts in the menu, the address goes to the dashboard, the API answers 403 "Concepts are for the vendor team only".
- **The real data put back as found:** Saturn confirmed, Wood rejected, Kozhikode and Idukki district back to Waiting with their review exactly as before, 101 concepts, no `qiwalk` account, the flag on by override as found.
- **Not walked on screen:** a concepts answer's Find in Concepts in the run drawer, as the stack holds no run.
- `probe:question-intelligence`, **51 of 51** on the rebuilt api, after the walk; its stand-in concepts (49), runs and questions removed, and the real data checked again (101 concepts with 101 members, 96 named options, 99 waiting, Saturn confirmed, Wood rejected, no run). The api is back on its default 60 s queue.
- The API: `pnpm run lint` and `pnpm run build` clean; the three changes checked over HTTP (Saturn's 4 Geography questions, Saturday's 17 Mathematics ones, a wrong spelling a 404). The admin: `pnpm lint` (warnings in files this phase does not touch only), `check:copy`, `check:drift` against the stack (46 enum groups, 8 keys not mirrored by design) and `check:bundle` (first load 259.7 KB gzipped of 350) clean.

## Phase 13: API, the knowledge map and the node route

**POC reference:** `a1d0252`, `7e8a321` and `b6f8fe9` (skip `33e362b`), from these files: `patterns/graph-layout.ts`, `knowledge-node.service.ts`, `schemas/graph-snapshot/`, `dto/knowledge.dto.ts` and `KNOWLEDGE_NODE_THROTTLE`.

**Brief to give:**
- Determinism (Louvain seeded, ForceAtlas2 starting from fixed positions).
- The caps: 6,000 nodes, at most 12 edges a node.
- Stable node ids.
- graphology pinned exactly.
- Port 0083 (superseded) and 0084 (R12).

**Found at the brief (2026-11-30, measured on the stack):** 4,146 options are offered in two or more papers, so the 6,000-node cap is a safety cap only. 2,636 options have at least one link shared in two or more papers, 2.8 links on average; only 45 have more than 12 (ജവഹർലാൽ നെഹ്റു 34, ഇന്ത്യ 33, കേരളം 26), so the twelve-link cap trims those 45 to their strongest twelve on the map. The stack's 101 concepts are Phase 9's priced sample of the 96 most-asked options, not the real number: 58 of them are in two or more papers. The full run (29,313 more options, about $1.65 in Batch) would make an estimated 24,000 to 26,000 concepts, about 3,400 of them in two or more papers and about 2,100 drawn on the all-levels map.

**Decisions at the brief (2026-11-30, the owner took every recommendation):**
- **The knowledge graph is for organizations too, read only** (the owner): the map and the node route answer any staff with `analytics:view`, vendor or organization, behind the flag, as Patterns does; no route writes. The map is the shared previous-year papers', the same for everyone; an organization's own questions are not on it (with the deferred own-bank comparison). A concept's review status, its prompt and its model are never sent to an organization. **This amends R14 and the surface map:** an organization sees Patterns and the Knowledge graph; Overview, Runs and Concepts stay the vendor's.
- **Question-paper words, in the copy and the API alike** (the owner): option, right answer (`asAnswer`), distractor (`asDistractor`), asked in N papers, first asked in; **asked together** for the map's links (any two options in the same question, in two or more papers; was "offered with"); **its distractors** (when it was the right answer, the wrong options beside it) and **the right answer instead** (when it was a distractor, the answer the question wanted) in place of "confused with"; **same question again** for the stored repeats (was "related"); **groups** for the clusters (was "communities"); **not on the map** for what repeats but never beside another repeating option (was "unlinked").
- **The full concepts run is a separate step after this phase** (A): Phase 13 is built and verified on the stack's data; the full run goes through Prepare run, priced in both modes, on the owner's yes, and the map's concept figure is recorded then.
- **Organizations see every concept that is not rejected** (A); the owner reviews at least the concepts the map draws before the flag is released to organizations.
- **A split word in its distractors or the right answer instead** takes the meaning whose subjects overlap this node's subject, else the plain spelling.
- **Same question again ships now** with the hash matches; same-fact matches join it in Phase 17 with no change of shape.
- **The four graphology packages** go into `qbank-api`, pinned exactly (`graphology 0.26.0`, `graphology-communities-louvain 2.0.2`, `graphology-layout-forceatlas2 0.10.1`, `graphology-types 0.24.8`), used by the rebuild only.
- **The node route lists every option asked together** with this one in the scope (two or more papers), not only the twelve the map draws, each marked whether its link is drawn.

- **Found at the build (2026-11-30):** counted from the bank-wide answer-and-distractor pairs, Saturn's "its distractors" listed Monday and Sunday, since those pairs are kept per spelling and ശനി is also the answer of weekday puzzles. Its distractors, the right answer instead and asked together are therefore counted from the node's own questions in the scope, each other option as the node it is in that question; this settles a split word by each question's own subject, and the counts are the scope's, like the map's. Saturn's right answers instead are now Mercury, Jupiter and Uranus.

- [x] `graph_snapshots` built by `rebuild` (`qbank-api`: `patterns/graph-layout.ts` ported and adapted to R21 and the question-paper words, `KnowledgeMapService` called by the snapshot rebuild after the snapshots, one scope at a time, the snapshots stale while a map is behind; `schemas/graph-snapshot/`; the four graphology packages pinned exactly; `pnpm run qi:map`).
- [x] `GET /analytics/knowledge/map` and `GET /analytics/knowledge/nodes/:id` (throttled to 120 a minute; `KnowledgeNodeService`, `dto/knowledge.dto.ts`, `KNOWLEDGE_NODE_THROTTLE`; read only for every organization, a concept's review for the vendor only).
- [x] The `intelligence.entityIds` index (made in Phase 12), and an `intelligence.conceptIds` index for a concept's questions.
- [x] Decisions 0083 and 0084 ported (0083 superseded, 0084 with dated rebuild notes), indexed in `doc/README.md`.
- [x] Docs: `doc/02`, `03`, `09`, `README.md`, `ARCHITECTURE.md` and `CLAUDE.md` (QI rule 14) in the API; `INTEGRATION.md`, the root `CLAUDE.md`, R14 and the surface map here.

**Exit:** after concepts, the map on the stack rebuilds with about 2,100 concept nodes and no number hub; the same input gives the same positions twice. (Decided at the brief: the concept figure waits for the full concepts run, a separate step on the owner's yes; this phase is verified on the stack's 101 concepts.)

**Verified (2026-11-30):**
- **`pnpm run qi:map`** against the stack's database (14,858 previous-year questions, 29,409 options, 101 concepts): **all 14 scopes built twice give the same groups, positions and links**; the all-levels general map draws 2,365 nodes (54 concepts), 1,497 not on the map, 3,055 links, 297 groups; all levels and both tracks 2,531 nodes; the layouts take 1.7 s in all.
- **The real rebuild on the stack** with the heap capped at 400 MB and the queue at 10 s: 14 snapshots and 14 maps in 14.1 s (2.4 s of layout), the api at about 380 MiB at most (351 before), no restart.
- **Over HTTP:** the all-levels general map is 1.2 MB of JSON, **131 KB gzipped** on the wire (the POC's bar was 150 KB). The biggest groups are അയ്യങ്കാളി (58), Jawaharlal Nehru (57), ഓക്സിജൻ (50), India (40), Kerala (39). **No number hub:** the biggest figure nodes are 24 മണിക്കൂർ (11 papers), 1950 ജനുവരി 26 (10), ജൂൺ 5 (9); no node has more than 12 links. **Saturn (S2) and Saturday (S8) are two nodes with no link between them.**
- **The node route** on the biggest node, Thiruvananthapuram (a concept, four spellings): 82 questions (50 shown), right answer 17 and distractor 65 times, 2 same questions again, its distractors Kozhikode 8, എറണാകുളം 7, its right answers instead Kozhikode 8, തൃശ്ശൂർ 8, 22 asked together of which 12 drawn; **54 ms median of ten**. Query plans: the questions through `intelligence.conceptIds_1` or `intelligence.entityIds_1`, the repeats through `a_1_type_1` and `b_1_type_1`, the map through its scope index; no collection scan. An unknown or malformed id answers 404 "This option is not on the map for this selection".
- **`probe:question-intelligence`, 56 of 56**, five of them new: the map built with stable ids and no node over twelve links; the node route's drawn links among what it was asked together with; **a customer reads the same map and node with no review sent**; an id not on the map a 404; both routes a 404 with the flag off.
- **The real data untouched:** 101 concepts with 101 members, 96 named options, 99 waiting, Saturn confirmed, Wood rejected, no run; 14 maps stored. The api is back on its default queue and no heap cap.
- The API: `pnpm run lint` and `pnpm run build` clean.

## Phase 14: Admin, Knowledge graph I (the page, the window and the Map)

**POC reference:**
- Commits: `65fe491`, `ea2dd5a`, `fbd9d5c`.
- Folders: `src/pages/knowledge-graph/{components/graph-window, map, helpers/mapRenderer.js, mapTheme.js, hooks}`.
- Roadmap: the POC's `docs/roadmaps/knowledge-graph-workspace.md` (W1 to W9).

**Where (decided in Phase 2):** Intelligence › Knowledge graph, filling the content area as in the POC.

**Brief to give:**
- The graph window (scope, view switch, about, search inside it).
- The overlay card and full screen.
- Sigma kept lazy and page-local (`check:bundle`).
- Tokens read through `getComputedStyle` (§6.11 rule 7).
- The one animated view, and the showpiece exception carried into `DESIGN.md` §6.13.

**Found at the brief (2026-12-01, measured on the stack):** the all-levels general map is 2,365 nodes (54 concepts, 2,311 options), 3,055 links, 297 groups, 13 subjects, five years (2021 to 2025), 1,497 not on the map; 2,000 of its labels are Malayalam. The sample's concept for വ്യാഴം has one meaning only, "Jupiter", filed under Mathematics & Mental Ability, so the weekday puzzles' Thursday is drawn as "Jupiter" and Saturday is asked together with it in 3 papers; Saturn and Saturday are two nodes with no link, but share group 19 through that node. "Monday" is two nodes (the concept and an English spelling with no concept). The full concepts run, or a Reject in Concepts, settles both; this phase leaves the data alone. `subject-distribution` (the POC's colour key) is scoped to the caller's own bank, so a customer's colours would differ from the vendor's.

**Decisions at the brief (2026-12-01, the owner took every recommendation):**
- **Place and gate:** Main › Intelligence › **Knowledge graph** (`/intelligence/knowledge-graph`), between Patterns and Concepts, icon `Network`; `analytics:view` and the flag on the entry and the route, the vendor's staff and organizations alike, as Patterns. Read only: no review action on the page. An organization sees no review status and no Find in Concepts.
- **Edge to edge:** the graph window fills the content area with no title row (the page's name a screen-reader heading), at least 560 px tall; every control floats inside it (the POC owner's yes to floating controls, 2026-11-26, carried).
- **One view switch, Map | Table**, `?view=`; Phase 15 adds Explorer as a third segment and "Open in the explorer" on the card. The address: `?view=map|table&level=&track=&node=`, the level and track as Patterns has them, unknown values the defaults.
- **Colours from the map's own `subjects[]`:** the eight subjects with the most nodes take the chart series colours, the rest Other; names from the active taxonomy. The same for the vendor and a customer, no extra request; a subject may change colour with the level.
- **The node card** opens at once from the map's row and fills from the node route: Asked together, Its distractors and The right answer instead open; Questions (five at a time, up to 50) and Same question again folded until clicked; a question opens `QuestionDetailDrawer readOnly`. Review status and Find in Concepts for the vendor only (Find in Concepts for `canReviewConcepts`).
- **Links:** a Knowledge graph link in Patterns' header carrying the level and track, and Show on the map on each Concepts card; no per-row link from Patterns.
- **The Table** is the Map's twin, its search shared; the options not on the map behind "Include options not on the map", off by default.
- **Labels follow the zoom** as the owner set them in the POC (none at the fitted view; group names and the most asked one step in; more further in; what is hovered, pinned or searched always named). Drawn by the page on a 2D canvas over sigma's, so Malayalam shapes; the faces loaded first.
- **Motion:** the hover ease (150 ms) and the camera's eases only, one animation loop while something moves, stopped off screen, instant under reduced motion. `DESIGN.md` §6.13 and `CLAUDE.md` hard rule 2 name the page as the admin's one showpiece exception.
- **Libraries pinned exactly:** `sigma 4.0.6`, `graphology 0.26.0`, `graphology-types 0.24.8`, in the Map's own lazy chunk; `check:bundle` refuses them in an eager file.

- **Found at the build (2026-12-01):** Radix closes a popover or the question drawer on Escape in its document listener before a bubbling one runs, so one Escape closed the drawer and the option's card under it; the page now hears Escape on the window in the capture phase and closes one thing at a time. In the Table view the card hid the last columns, so the table makes room for it. The `--font-*` names are in `@theme inline`, so no CSS variable holds them at runtime: the map reads the body's own face stack. The question drawer's first frame, before its question loads, has no title and Radix warns about it on every page that opens it (Questions, Concepts, this one); a shared `AppDrawer` matter, left alone.

- [x] The route and menu entry (`qbank-admin`: `/intelligence/knowledge-graph` in Patterns' route group, `INTELLIGENCE_KNOWLEDGE_GRAPH_LINK` and `knowledgeGraphLink`, the menu entry between Patterns and Concepts, icon `Network`; Patterns' header links to it with its scope, and each Concepts card has Show on the map).
- [x] `sigma` 4.0.6, `graphology` 0.26.0 and `graphology-types` 0.24.8 pinned exactly.
- [x] The window shell, the Map, the node card, search and the Table view (`src/pages/intelligence/knowledge-graph/`: `GraphWindow` and `WindowButton`, the bar's `ViewSwitch`, `NodeSearchBox`, `ScopePopover`, `SubjectsMenu`, `AboutPopover`; `MapView` and the lazy `MapCanvas` over `helpers/mapRenderer.js` and `mapTheme.js`; `NodeCard` with its folds; `MapTable`; `useKnowledgeGraph`, `useKnowledgeAddress`, `useKnowledgeMap`, `useKnowledgeNode`, `useSubjectKey`, `useNodeSearch`, `useGraphWindow`; `getKnowledgeMap` and `getKnowledgeNode`).
- [x] The never-eager patterns in `check:bundle` (the renderer's mark, a sigma setting name and `graphology`).
- [x] Docs: a new `docs/features/knowledge-graph.md` (indexed) and `intelligence.md`, `DESIGN.md` §6.13 (the exception) and its tech stack, `CLAUDE.md` and `AGENTS.md` hard rule 2, `ARCHITECTURE.md`, `docs/arch/01`, `03`, `08`, `09`, `14` and the shared-atoms manifest in the admin; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:**
- The Map draws on the stack in light, dark and Black.
- Malayalam labels shape correctly.
- The eager bundle is unchanged.
- The gates are clean.

**Verified (2026-12-01):**
- **A browser walk on the prod-parity stack, 58 of 58** (Playwright from `qbank-admin`, Chromium with software WebGL), as the superadmin, a vendor `admin` and a customer organization's owner made for the walk (`qiwalk*`, with the organization `qiwalk-institute` and its five paper series) and deleted after:
  - The menu reads Overview, Runs, Patterns, Knowledge graph, Concepts; Patterns' header links to the map with its level and track. At 1366×768 the window is 1110×768 with no page scroll; at 1920×1080 it fills as well.
  - **The Map draws in Light and in Black** (switched live from the menu on the name; the admin has two modes, so "dark" is Black), App-Malayalam loaded; zoomed in, **Malayalam names shape correctly** (ഓക്സിജൻ, എയ്ഡ്സ്, തിരുവനന്തപുരം, ഹിന്ദുസ്ഥാൻ സ്റ്റീൽ ലിമിറ്റഡ്) and no name is written under the bar.
  - **Search** "Thiruvanan" finds it and Enter pins it in the address. **Its card:** "Asked in 54 of 150 papers, the right answer 17 times, first asked in 2021. A distractor 65 times.", 4 spellings, papers by year, Waiting for review and Find in Concepts; Asked together (Kozhikode in 24 papers first), Its distractors and The right answer instead open; Questions 5, then 10; a question opens the drawer read only; Escape closes the drawer and keeps the card, then closes the card; none of "offered", "cluster", "linked" or "confused".
  - **Hover** finds the option under the pointer; **a click pins it**.
  - **Saturn** (ശനി, Geography) and **Saturday** (ശനിയാഴ്ച, Mathematics & Mental Ability) are two nodes with no line between them, and neither card lists the other.
  - A search hit **not on the map** is marked and its card says so. **A level change** (10th Level) reads that level's map and the papers button follows. Subjects singles out one. **The Table** lists Thiruvananthapuram first, the checkbox adds the options not on the map, a row opens the same card (the table making room for it) with Show on the map, which returns to the Map with it pinned. **Full screen** by `F` (1366×768), the papers popover over it, Escape closing the popover, then the card, then full screen; the stage never stretched (1110 window, 1110 stage).
  - The empty states (not drawn yet; no papers, with Show all levels) and a failed read with Try again, by intercepting the map's answer. A Concepts card's Show on the map opens the map on Kozhikode. Under reduced motion a pick is centred and lit at once.
  - **The vendor admin:** the menu entry and the card with Waiting for review and Find in Concepts. **The customer owner:** Intelligence reads Patterns and Knowledge graph only; the same card with **no review status and no Find in Concepts**; a question opens read only.
  - **The flag off:** no menu entry, the address goes to the dashboard, the map route a 404; put back on, by override, as found.
- **Bundle:** the first load 260.1 KB gzipped of 350 (259.7 at Phase 12: 0.4 KB for the menu entry and the route; nothing of the page or the map is eager); the Map's lazy chunk (sigma, graphology, the renderer) **110.6 KB gzipped**, the page's own chunk 16.6 KB.
- The admin: `pnpm lint` (the 17 warnings are all in files this phase does not touch), `check:copy`, `check:drift` against the stack (46 enum groups, 8 keys not mirrored by design) and `check:bundle` clean. No API change, so no API gates were run.
- **The real data untouched:** 101 concepts (99 waiting, Saturn confirmed, Wood rejected), 96 named options, 14 maps, no run; the flag on by override as found. No paid run.
- **Seen on the map, for the owner:** the sample's concept for വ്യാഴം is "Jupiter" only, under Mathematics & Mental Ability, so the weekday puzzles' Thursday is drawn as "Jupiter", and Saturday and Saturn share group 19 through it; "Monday" is two dots. The full concepts run, or a Reject in Concepts, settles both.

## Phase 15: Admin, Knowledge graph II (the concept explorer)

**POC reference:** `50ac29a` and `2c3a447`, `src/pages/knowledge-graph/explorer/*`.

**Brief to give:** what the explorer is for, next to the Map; the cards (thing, question); expanding a node; `@xyflow/react` with `@dagrejs/dagre`, restyled to the tokens.

**Decisions at the brief (2026-12-01, the owner took every recommendation):**
- **A third view, Map | Explorer | Table**, `?view=explorer&node=<start>`; the canvas (which rings are open) stays on the page, not in the address; Clear goes back to the start; a new start, level or track begins a new canvas. Entry: Open in the explorer on the option's card, the search in the Explorer view (a new start), Start from here on any option card. The same readers as the page (`analytics:view`, the vendor's and organizations' staff, read only).
- **Rings:** an option card opens Questions, Asked together, **Its distractors** and **The right answer instead** (two buttons and two kinds of line, not the POC's one "Confused with"); a question card opens **Same question again** (from its option's `sameQuestion`). Six a press, pressed again for six more; 60 cards at most. Options grow to the left (asked together solid, distractors and right answers instead dashed), questions to the right.
- **Clicks:** an option card opens Phase 14's option card over the right; a question card, or its Open the question, opens the read-only question drawer **on this page** (not the Questions page in a new tab: an organization cannot act there). A card's own button does only what it says.
- **Motion:** the view's refit as cards are added eases over 300 ms, instant under reduced motion, counted under the page's exception (`DESIGN.md` §6.13 says so).
- **No start yet:** "Start from an option" with the six most asked options of the map as buttons.
- **Deferred:** a question card's full list of options needs the node route to send them (an API change); written into the opportunities to-do.
- **Libraries pinned exactly:** `@xyflow/react` 13.0.3 and `@dagrejs/dagre` 3.1.4 (the POC's pins, still the latest), in the explorer's own lazy chunk with React Flow's base stylesheet only, its `--xy-*` variables pointed at the tokens; `check:bundle` refuses both in an eager file. dagre lays out the cards in the browser, the one client layout (0084, decision 3); no layout request to the API.

- **Found at the build (2026-12-01):** React Flow 13 renamed `colorMode` to `forceColorMode` and ignores the old name silently, so the POC's explorer never took its dark mode; the rebuild passes `forceColorMode`. Two updates of the address in one tick lose the first (both start from the same address), so the page gained `setMany` for Open in the explorer and On the map. The option cards were 204 px high and clipped their last row; they are 236 px, and the columns are 190 px apart so a line's words sit clear of the cards.

- [x] The explorer view, lazy, with its cards and layout (`qbank-admin`: `components/explorer/` with `ExplorerView`, the lazy `ExplorerCanvas` and `cards/` `OptionCard`, `QuestionCard`, `CardAction`; `hooks/useExplorer.js` over `helpers/explorerModel.js` (the canvas as data) and `helpers/explorerLayout.js` (dagre); `knowledgeNodeQuery` shared with the option's card; the third view in `knowledgeAddress.js`; Open in the explorer and Start from here on the option's card; `setMany` in `useKnowledgeAddress`; `@xyflow/react` 13.0.3 and `@dagrejs/dagre` 3.1.4 pinned; `check:bundle` refusing both in an eager file).
- [x] Docs: `docs/features/knowledge-graph.md` (the Explorer, verified, gaps), `intelligence.md`, the features README, `DESIGN.md` §6.13 and its tech stack, `ARCHITECTURE.md`, `docs/arch/01`, `03`, `08`, `09` (React Flow's `forceColorMode`, its pointer events) and `14` in the admin; the deferred question options in the API's opportunities to-do; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** expanding nodes on the stack reads the node route only; there is no layout request to the API; the gates are clean.

**Verified (2026-12-01):**
- **A browser walk on the prod-parity stack, 28 of 28** (Playwright from `qbank-admin`), as the superadmin and a customer organization's owner made for the walk (`qiwalk*`) and deleted after:
  - The switch reads Map, Explorer, Table; with no start, "Start from an option" and the six most asked as buttons (Thiruvananthapuram first); a pick puts it in the address.
  - From Thiruvananthapuram, **13 cards** (the start, six questions, six asked together), counted in the bar; the start's card reads "Asked in 54 of 150 papers" with More questions (82), Its distractors and The right answer instead; the lines read "asked together in N papers", "the right answer", "a distractor". Its distractors adds cards on **dashed** lines; More questions makes twelve question cards. From India, a question's **Same question again (1)** adds the repeat ("same question again, same question, other options").
  - An option card opens the option's card with Start from here; Escape closes it; a question card opens the drawer read only; Clear goes back to 13 cards; pressing rings **stops at 60 cards** and says so.
  - **Expanding read the node route only:** every API request after the explorer opened was `GET /analytics/knowledge/nodes/:id`; **no layout request**.
  - On the map opens the Map with that option pinned; the Map's Open in the explorer starts from it; a search pick starts again (Saturn, ശനി), and Saturn's canvas holds no Saturday. Black: React Flow's root takes `dark`. A customer owner opens the same canvas, no review status on the option's card. No errors in either console.
- **Bundle:** the first load 260.3 KB gzipped of 350 (260.1 at Phase 14: the third switch segment and the card's buttons); the explorer's lazy chunk **97.4 KB gzipped** plus 2.2 KB of CSS (not in the entry's CSS); the page's chunk 19.5 KB.
- The admin: `pnpm lint` (the same 17 warnings, all in files this phase does not touch), `check:copy`, `check:drift` (46 enum groups) and `check:bundle` clean. No API code change (the to-do only), so no API gates.
- **Phase 14's walk re-run after the change, 58 of 58** (the Map, the Table, the card, full screen, the three roles and the flag off), since the page's selection moved into one hook for both views.
- **The real data untouched:** 101 concepts (99 waiting), 96 named options, 14 maps, no run; the flag switched off by that walk and put back on by override, as found. No paid run.

## Phase 16: Admin, Knowledge graph III (focus and what stands out)

**POC reference:** `c683e0f`, `57a3bfd`, `8ee7a0c` and `a5f83af`.

**Where (decided in Phase 2):** all four kept, inside the Knowledge graph page.

**Brief to give:** each extra as built in the POC; whether What stands out repeats Patterns now that Patterns has its own page; whether Stops stays if Present does. If all four stay and the session runs long, split the phase in two at the brief.

**Found at the brief (2026-12-01, measured on the stack's all-levels general map):** one step out from the most asked option keeps 13 options; two steps out keeps at most 47 (the median of the 20 most asked, 28); no option has more than 12 lines. Three of the POC's six lists repeat Patterns, which carries a track record beside each: Most offered (Keeps coming back), New and already back (New and already repeating), Offered often, never the answer (Often offered, never yet the answer); the last is topped by "isn't it?" (15 papers), the English grammar gap already in the API's to-do. Patterns' hints still say "offered"; left alone.

**Decisions at the brief (2026-12-01, the owner took every recommendation):**
- **All four kept, the phase split in two:** **16** is Focus and What stands out (the Map's reading aids); **16b** is Present and Stops (Stops is used through Present's step keys). One brief covers both; each half is built, verified and committed in its own session.
- **The same readers as the page** (`analytics:view` and the flag, the vendor's staff and organizations alike, read only): an organization presenting to a class gets all four.
- **Focus, on the Map only** (the Explorer already shows only what was opened): **Focus** on the option's card (not on an option with no line) keeps it and the options a line joins it to, one step out or two, and hides the rest through the renderer's reducers, never laid out again; the camera fits what is kept beside the card. A chip at the bottom centre: "Only Thiruvananthapuram and the 12 options asked together with it." (or "within two steps"), **1 step**, **2 steps**, **Whole map**. Focus follows the pin; clearing the pin ends it; `?focus=1|2` beside `?node=`. Escape, one thing at a time: a popover, then Focus, then the card, then full screen.
- **What stands out, four lists of five**, worked out in the browser from the stored map (no route), every figure a count: **Most asked** (the way in), **Most often the right answer**, **Asked together most often** (a pair opens its more asked side), **Biggest groups** (opens the group's most asked option). The two lists Patterns has with a track record are left to it, and the panel's foot links to Patterns with the level and track. A line pins, centres and opens the card; the pinned one is marked.
- **What stands out is open on a first visit**, toggled from a bar button and remembered in the browser; a left panel of the window, stopping above the bottom-centre stack.
- **Present (16b):** a button and `P`; full screen, the window alone Black (the app's mode and the stored one untouched), every floating piece scaled by `clamp(viewport height / 540, 1.25, 2)`; the bar trimmed to the view switch, the search and Stop presenting; no hover highlight; Page Down, Page Up and the arrows step (on the Map the pinned option and what it was asked together with, up to eight, the first step from nothing pinned taking the most asked; in the Explorer the cards in the order opened, React Flow dark on the window only); a hint at the bottom; the Table gives way to the Map.
- **Stops (16b):** Add to stops and Remove from stops on the option's card, at most 12, `?stops=` in the address and nothing on the server; a stops bar (go to one, remove one, Copy link, Clear), a stop not on this level's map counted and kept; while presenting with stops on the map, the walk is the stops, the first step stop 1.

- **Found at the build (2026-12-01):** with the panel open, a pick centred half the card's width left of the middle landed beside the panel rather than in the room left for the map, so the renderer now centres and fits between both sides (`setInsets`, `CARD_ROOM` 332 and `PANEL_ROOM` 268 in `GraphWindow.jsx`); Phase 14's walk, which pointed at that old spot, was moved with it. A focused option dimmed by the pin's highlight was skipped by the names layer, so a kept option is always named. A pair's line was cut off in the 256 px panel, so a line wraps to two.

- [x] Focus (`qbank-admin`: `?focus=1|2` in `knowledgeAddress.js` (`FOCUS_STEPS`) and `useKnowledgeAddress` (`setFocus`; clearing the node clears it), each drawn option's partners in `useKnowledgeMap`, `helpers/mapFocus.js` (`keptAround`, the chip's sentence), the renderer's `setKept` and `setInsets` (the rest hidden through the reducers, the kept fitted between the panel and the card, every kept option named), Focus on the option's card, `components/map/FocusChip.jsx`, Escape leaving Focus first, Open in the explorer dropping it).
- [x] What stands out (`helpers/standOut.js`, `components/map/StandOutPanel.jsx`, the bar's button, the open state in `useLocalStorage`; `GraphWindow`'s `panel` and `bottom` slots with `--graph-bottom`, the card and the panel stopping above the chip).
- [x] Docs: `docs/features/knowledge-graph.md` (Focus, What stands out, verified), `intelligence.md`, the features README, `DESIGN.md` §6.13, `docs/arch/03`, `08` and `14` in the admin; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** both work at 1920×1080 and 1280×720; a link with `?node=` and `?focus=2` reopens the same view; the eager bundle is unchanged; the gates are clean.

**Verified (2026-12-01):**
- **A browser walk on the prod-parity stack, 54 of 54** (Playwright from `qbank-admin`, Chromium with software WebGL), as the superadmin and a customer organization's owner made for the walk (`qiwalk*`) and deleted after, from a browser with nothing remembered:
  - **What stands out** open on the first visit with four lists of five, their first lines as counted from the map (Thiruvananthapuram 54 papers; Jawaharlal Nehru 27 times; India and China in 29 papers; അയ്യങ്കാളി 58 options); no POC words; the foot's Patterns link with the level and track. A line pins and opens its card, marked in every list naming it; a group's line pins its most asked option; 10th Level changes the lists and the link; closed stays closed after a reload.
  - **Focus** on Thiruvananthapuram keeps 13 (the renderer's count, as worked out from the map's lines), 2 steps 26; the chip's sentences; a line of the card moves the pin and the focus; Escape leaves Focus, then the card; **a link with `?node=` and `?focus=2` reopens the same view**; Whole map and the card's X end it; an option not on the map offers none and ignores `?focus=`; in full screen Escape leaves Focus, then the card, then full screen. The Table and the Explorer show neither piece; Open in the explorer drops `?focus=`.
  - **1366×768, 1920×1080 and 1280×720:** the panel, the card and the chip all show, none over another, the bar on one line, no page scroll; 424 px of map between the panel and the card at 1280×720. Black on the card surface. The customer owner: the same lists and Focus. No console errors.
- **Phase 14's walk re-run, 58 of 58** (its pointer moved to where a pick now lands), **Phase 15's, 28 of 28.**
- **Bundle:** the first load unchanged, 260.3 KB gzipped of 350; the page's chunk 22.3 KB (19.5 at Phase 15), the Map's lazy chunk 111.2 KB (110.6).
- The admin: `pnpm lint` (the same 17 warnings, all in files this phase does not touch), `check:copy`, `check:drift` (46 enum groups) and `check:bundle` clean. No API change.
- **The real data untouched:** 101 concepts (99 waiting), 96 named options, 14 maps, no run; the flag on by override, as found. No paid run.

## Phase 16b: Admin, Knowledge graph IV (present and stops)

**Where and what:** decided at Phase 16's brief, above (the owner's "start phase 16b", 2026-12-01, with no new brief).

- **Found at the build (2026-12-01):** with the stops bar, the Focus chip and the hint stacked at the bottom while presenting at 1280×720, a fitted Focus sat partly behind them, since the fit kept clear of the bar only; it now keeps clear of the bottom stack too, and checks the room again 150 ms after a fit, because a chip that appears with Focus is measured a frame or two after it. The React Compiler's lint refuses a ref reached from a hook's render, so the presenting hook is handed a `centre` callback rather than the map's controller.

- [x] Present (`qbank-admin`: `useGraphWindow`'s `presenting`, `present`, `togglePresent` and `scale`; `GraphWindow`'s `dark` class on the window alone, the bar, the card, the panel and the bottom stack grown from their corners through a transform, `--graph-bar` and `--graph-bottom` as drawn, the hint; `hooks/usePresenting.js` with `helpers/presenting.js` (the Map's walk, the Explorer's order, the hints, `P` and the step keys); the renderer's `setPresentation` (names and rings at the scale, no hover) and the colours read again; React Flow's `forceColorMode` with presenting and the stepped card fitted into view; the trimmed bar and Map | Explorer; the Table giving way to the Map).
- [x] Stops (`?stops=` in `knowledgeAddress.js` (`MAX_STOPS`) and `useKnowledgeAddress` (`setStops`); `hooks/useStops.js`; Add to stops, Remove from stops and Stops are full on the option's card; `components/map/StopsBar.jsx` with Copy link and Clear stops; the walk through the stops while presenting; the map's partners ordered heaviest line first).
- [x] Docs: `docs/features/knowledge-graph.md` (Present, Stops, verified), `intelligence.md`, the features README, `DESIGN.md` §6.13 (the window alone Black, the presenting steps' motion), `docs/arch/03`, `08` and `14` in the admin; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** each works on a 1080p screen and a 1280×720 one; presenting darkens the window only and never touches the stored theme; a copied stops link opened fresh shows the same stops; the gates are clean.

**Verified (2026-12-01):**
- **A browser walk on the prod-parity stack, 63 of 63** (Playwright from `qbank-admin`, Chromium with software WebGL), as the superadmin and a customer organization's owner made for the walk (`qiwalk*`) and deleted after:
  - **Present at 1920×1080** from Light: the window `dark` and `<html>` not, **the stored mode untouched**, full screen, the bar trimmed to Map, Explorer, the search and Stop presenting, names at 2, the card's text at 28 px, no hover; Page Down from nothing pinned takes the most asked option (Thiruvananthapuram, "1 of 9"), then the heaviest line (Kozhikode), the arrows too, Page Up back; Focus follows a step; the card and the panel stop above the hint; Escape leaves Focus, the card, then the presentation; `P`, Stop presenting and `F`; the Table gives way to the Map.
  - **The Explorer presenting:** React Flow `dark` with the window only; "Card 1 of 13" with its card open, "Card 2 of 13: a question" brought into view; Page Up back.
  - **Stops:** three added in order, numbered, in the address; **Copy link's address, opened fresh, shows the same stops**; presenting walks Stop 1, 2, 3 of 3; a cross renumbers; a stop not on the 10th Level map counted and back on all levels; Clear stops; twelve make the card read Stops are full.
  - **1280×720 presenting** with Focus and stops: the card, the panel, the stops bar, the chip and the hint, none over another, the focused options fitted above the stops. **With Black stored, presenting and stopping leave Black as it was.** The customer owner: stops and presenting. No console errors.
- **Phases 14, 15 and 16's walks re-run: 58, 28 and 54 of each.**
- **Bundle:** the first load unchanged, 260.3 KB gzipped of 350; the page's chunk 25.6 KB (22.3 at Phase 16), the Map's 111.4 KB (111.2), the explorer's 97.5 KB (97.4).
- The admin: `pnpm lint` (17 warnings, none in the page's files), `check:copy`, `check:drift` (46 enum groups) and `check:bundle` clean. No API change.
- **The real data untouched:** 101 concepts (99 waiting), 96 named options, 14 maps, no run; the flag on by override, as found. No paid run.

### The knowledge graph's regression before Phase 17 (2026-12-01)

The owner asked for a full regression of the Knowledge graph page before moving on: an exploratory browser pass on the stack and an independent read of the page's code. Fourteen problems were found and fixed in `qbank-admin` (listed in `docs/features/knowledge-graph.md`, "Regression before Phase 17"):
- the search's list hidden under What stands out;
- an empty level saying "Check back in a few minutes" for ever;
- Escape in real full screen ending everything at once (Chrome takes the key; the page now asks for it with the Keyboard Lock API);
- a pick opening too far out to read its neighbours;
- the Explorer shrinking out of reading as rings opened, and not refitting after Clear;
- an old Explorer selection over a new canvas;
- a presenting step left marked;
- a subject singled out surviving a level without it;
- a presenting walk reused from another level;
- On the map carrying another option's Focus;
- What stands out listing options not on the map;
- Copy link claiming success when refused;
- `F` and `P` acting behind the drawer;
- an explorer card unreachable by keyboard, and the search's highlighted hit unnamed for a screen reader.

Verified: a walk of the fixes, 18 of 18; the phase walks again, 58, 28, 54 and 63 of each; the gates clean; the first load unchanged at 260.3 KB. Left as gaps: Fit every card's overview is small to read; the bar wraps at 1024 px; the Degree level's grammar options (a data matter, in the API's to-do).

## Phase 17: API, same-fact repeats (embeddings and verdicts as a run stage)

**POC reference:** `de208d5` (vector half), from these files: `question-embedding.service.ts`, `question-vector-index.service.ts`, `schemas/question-vector/`, `prompts/verdict-prompt.ts`, the `vectorEdges`, `runVerdictJob`, `markLaterAsked`, `refreshStandalone`, `listRelations` and `review` parts of the service, and `question-intelligence.controller.ts`.

**Brief to give:**
- The embed-and-match stage, in both modes, with its models (R5) and the verdict prompt in the registry; canonical option order before embedding.
- The auto-accept rule (cosine at or above 0.80, the same answer, the same numbers) and the verdict band from 0.75.
- `later_asked_in_paper`, `standalone` and `matchedPreviousYear`.
- **Asked before by fact:** `intelligence.repeatCount` counts same-fact matches in other papers (near duplicates and variants, plus the hash matches), not wording only.
- The bundle's embeddings, verdicts and relation-review sections (R16).
- The priced sample (about $0.45 to embed the seed) before the first full run (R9).

**Found at the brief (2026-12-01, measured on the stack):** 14,858 published questions, all previous-year (no Tier B or C yet), 12,576 Malayalam and 2,282 English; 55 hash edges (13 `exact_duplicate`, 42 `same_question_other_options`) and 104 questions with a word-for-word repeat. The run machinery (Phase 8) already sends `/v1/embeddings` in both modes and prices `text-embedding-3-large` and `-small`. The POC's figures (Phase 3, 2026-11-25): about 3.3M tokens to embed the seed (about $0.21 in Batch, $0.43 in Queue at large's price), 425 `near_duplicate` by rule and 3,250 verdict candidates (about $0.15 in Batch on Luna), the API between 150 and 165 MiB with the matrix loaded. `repeatCount` is read only by the question routes (no pattern signal reads it); the snapshots' overlays and the knowledge map's node route already read `near_duplicate` and `variant_of`.

**Decisions at the brief (2026-12-01, the owner took every recommendation):**
- **Two stages:** `embed` (one question a unit; the vector stored, then matched in memory at no cost: an edge by the rule at cosine 0.80 or more with the same answer and the same numbers) and `verdict` (one pair a unit, `dependsOn: embed`, its pairs chosen when it starts from the stored vectors: every other candidate at 0.75 or more, the same language, with no edge or verdict yet). "Run everything" runs concepts, embed, verdict in that order.
- **Every published question is embedded**, organizations' own included (QI2): an edge never joins two organizations, and an organization's question links only to the System graph and its own.
- **Verdicts: Luna, one second try on Terra** under a gate of checks in code: a same-fact verdict on a pair whose numbers differ, or a `same_fact_same_ask` on a pair whose answers differ.
- **Every verdict is kept**, `different` included, in a new `question_verdicts` collection with its prompt used and input hash, so "already done" survives a rebuild and the bundle carries it; edges are made from it.
- **Asked before counts direct edges only**, never chains: the other original papers joined to this question by an edge that is not rejected, of the types `exact_duplicate`, `same_question_other_options` and `near_duplicate`. *Amended after the verdict sample (the owner, 2026-12-01): `variant_of` was counted at first; some variants are loose (a chairman against a vice-chairman), so a variant is a relation only, not "asked before".*
- **The bundle by hand, as at Phase 10:** `question_vectors.bulk.v1.json` and `question_verdicts.bulk.v1.json` in `data/dumb/`, restored by the seed step (a vector whose question's text hash changed is skipped); T2 edges are rebuilt from the vectors for nothing, and reviews join with Phase 18.
- **Stand-in presets for both stages** (superadmin only, no model): vectors from hashed character trigrams, so a reworded copy scores high; verdicts by a fixed rule. The probe runs on them, with a Tier B question for `later_asked_in_paper`.
- **Paid steps, each on the owner's yes with its preview price:** embed the whole seed in Batch (about $0.21, which is the sample, since matching needs the bank); a verdict sample of about 100 pairs in Queue mode (about $0.01) for the owner's look; the full verdicts in Batch (about $0.15). The key on the stack for each run only.
- **`qbank-admin`** mirrors the two new stage values (`check:drift`); the relation enums stay internal until Phase 18.

- **Found at the build (2026-12-01):**
  - **Finding the verdict pairs by searching again** would take about two minutes over the whole bank (about 9 ms a search), too long for a preview or a tick; matching now keeps each question's candidates on its vector (on both ends of a pair) as it goes, and the verdict stage reads them with plain queries.
  - **A `Buffer` field read with `lean()` comes back as BSON's `Binary`**, not a Node `Buffer`; the POC's byte read only worked because copying unsigned bytes into an `Int8Array` happens to wrap them right. `int8Of` reads either.
  - **The preview's first estimate (bytes over four) read a third of the real tokens** for Malayalam: 1.47M against the POC's measured 3.28M for the seed. It is now `roughTokens` (an ASCII byte a quarter of a token, any other two thirds), which reads 3.49M, and applies to every stage's first estimate; an embedding's description is not counted, since nothing but the text is sent.
  - **Restored vectors and verdicts arrive before their questions** (the seed restores them first), so the queue matches a vector or writes a verdict's edge only once its questions are published and indexed, puts a question published after the matrix was loaded into it, and drops a vector whose question's text has changed.
  - **`qi:relations --apply` rewrote `repeatCount` from word-for-word groups**, which would undo the same-fact counts; it now counts the queue's way.
  - **No `_EMBED_DIMS` key:** an embedding preset carries its own size, so the model key decides both.
  - **No admin change:** `intelligenceStage` is listed as not mirrored in the admin's drift manifest (Runs reads stages from the capabilities route), so the two new values need nothing there.

- [x] `question_vectors` (int8 `BinData`, with `model` and `dims` on every row, and `candidates` for the verdicts), and the in-memory matrix with its idle eviction (`QuestionVectorIndexService`, `QuestionMatchService`, `QI_THRESHOLDS`; `question_verdicts` beside it).
- [x] The embed-and-match stage; tier scoping (QI2): no edge between two organizations (`runs/stages/embed.stage.ts`, `verdict.stage.ts`, prompts `qi-embed-v1` and `qi-verdict-v1`; `readsFrom` and the preset passed to "already done" in the run machinery; Asked before through `refreshAround`, also used by the free index work and `qi:relations`; the queue's quiet-tick `maintain`).
- [x] `GET /questions/:id/relations` (`question:read`) and `PATCH /question-relations/:id/review` (`question:moderate`), both behind the flag; rejected edges kept as tombstones; the cap of 10 a type (`QuestionRelationsService`, `dto/question-relations.dto.ts`).
- [x] The env keys `_EMBED_MODEL` and `_VERDICT_MODEL` as the stages' defaults, commented out on the deploy branch (`_EMBED_DIMS` not needed, above).
- [x] The probe gains the matching, the review and the flag-off 404s (on the stages' stand-in presets, decided at the brief, in place of `EXPECT_EMBEDDING=1`).
- [x] Docs, including the env keys: `doc/02` (Same-fact matching), `03`, `09`, `ARCHITECTURE.md`, `CLAUDE.md` (rule 15, the keys, the seed files) in the API; `.env.example`, `README.md` and `scripts/bootstrap.mjs` in `qbank-deploy`; `INTEGRATION.md` and the root `CLAUDE.md`.
- [x] **The paid steps, each on the owner's yes with its preview price:** embed the whole seed in Batch; a verdict sample of about 100 pairs in Queue mode for the owner's look; the full verdicts in Batch; then the bundle's export and round trip. *Step 3 done 2026-12-02: run `qir_78b9043e`, 3,146 pairs in Batch (previewed at about $0.46), 842 second tries, 3,988 answers, no failure, $0.40 (1.62M tokens in, 0.20M out). The verdicts: 2,038 different, 855 the same question in other words, 355 the same fact asked another way; with the rule's edges, 1,263 `near_duplicate` and 355 `variant_of` links on the stack, and 1,602 previous-year questions with Asked before (2,637 in all). `build-question-relations --apply` afterwards found nothing to write, as the run's apply keeps the figures current. The key was taken off the stack. Step 4 done in Phase 22a: the owner's export into bundle v2 (api `edf9930`, 2026-12-04) and its round trip on a rebuilt stack (2026-12-05: 14,858 vectors and every verdict restored, Asked before on the same 1,602 questions). Phase 18 did not wait for them: it reads the routes, which already serve the rule's edges and the sample's verdicts (the owner, 2026-12-01).*

**Exit:** on the owner's yes, a run embeds the seed on the stack and reproduces the POC's order of magnitude (about 1,000 questions with a same-fact match); verdicts show their prompt used; the bundle round-trips the vectors and reviews; RSS within the POC's figures.

**Verified so far (2026-12-01), with no paid call:**
- **`probe:question-intelligence`, 77 of 77** on the prod-parity stack (the queue at 10 s, the heap capped at 400 MB), the 21 new checks being: a preview of both stages (six questions to embed, the verdicts settled when they start); a Queue run on the stand-in presets that embeds six questions (each a 256-byte vector, matched, none kept on the run item) and works 14 verdicts with 5 second tries; the vendor's rewording with the same answer and numbers matched by the rule (cosine 0.977, T2, the System graph); a real paper having asked it later (`later_asked_in_paper`, no longer standalone, one previous-year match); each organization's rewording matched in its own scope and the two never joined; another answer a variant (T3) with its verdict and prompt used kept; other numbers sent by the gate to the second try, which said different, no edge; Asked before unmoved by questions off a paper, and up by one for a same-fact match on another paper, down again once rejected, which is never listed; the route by caller (the vendor sees every match and what it rests on, an organization its own, another organization a 404, on a shared question no other organization's match); a review confirmed and undone by its organization and refused to another; the same run previewed again sending nothing; a stand-in's vectors and verdicts never done for a real model; cleanup; and the relations routes a 404 with the flag off. The one click over everything is now concepts, embed and verdicts.
- **The estimate:** over the stack's 14,858 questions the embed stage's first estimate reads 3.49M tokens (the POC measured 3.28M), about $0.23 in Batch and $0.45 in Queue at `text-embedding-3-large`'s price.
- `pnpm run lint` and `pnpm run build` clean. The API at 140 MiB after the probe.
- **The real data untouched:** 101 concepts (99 waiting), 96 named options, 14 maps, the 55 word-for-word edges and 104 repeated questions; no vector or verdict left, no run. No paid run.

**Paid step 1 (2026-12-01, on the owner's yes):** every published question embedded in Batch (`embed-large-256`), run `qir_d746cee6`: 14,858 of 14,858 in three parts, no failure, **3,281,207 tokens, $0.213** (the preview said $0.227 from the 3.49M-token estimate; the POC measured 3,283,215 tokens). The queue matched every vector as it came back: **414 `near_duplicate` edges by the rule** (559 questions, cosine 0.800 to the median 0.849; the POC had 425), **3,248 pairs kept for verdicts** on 2,949 questions (the POC had 3,250), and **Asked before on 630 previous-year questions** (104 before, word for word only). The API at 211 MiB with the matrix loaded, after importing three parts (the POC's 150 to 165 MiB was measured on the queue alone; to be re-measured with the heap capped). The key was read from `qbank-api/.env.local` for the run only and taken off the stack after. The real data otherwise untouched (101 concepts, 96 named options, 14 maps).

**Paid step 2 (2026-12-01, on the owner's yes):** a verdict sample of **102 pairs** (a spread over every closeness: the pairs of 46 questions chosen by a fixed shuffle, since the run's own limit takes the closest first), Queue mode, run `qir_95e32763`: no failure, **$0.033** (the preview said $0.008: it priced the second look per pair but left it out of the total, and the gate sent **37 of 102** to Terra, which costs about ten times Luna). Verdicts: **35 the same question, 9 the same fact asked another way, 58 different**; by closeness 0.75 to 0.80: 20, 3, 46; 0.80 to 0.85: 8, 5, 11; from 0.85: 7, 1, 1. Terra changed 9 of its 37: 7 variants and 2 same questions to different. Read by Claude: the same-question and different verdicts hold (World Wetlands Day, Aardram, the prime series in two languages, Sasthamkotta; operator puzzles with other numbers, the 2021 and 2022 hosts); two variants are loose (a mirror's focal length from its radius and back; the disaster authority's chairman against its vice-chairman); one pair asks the same antonym with two different marked answers, which is a conflicting key. A gate on the stem and answer only (distractors left out) was measured: 28 second looks instead of 37, but 2 of Terra's 9 corrections missed, so the gate stays. The review sheet is `verdict-sample.html` in the session's scratchpad. The key on the stack for the run only.

## Phase 18: Admin, Related questions and Asked before

**POC reference:** `015f23e` and `ad8bcc8`, from these files: `RelatedQuestionsTab.jsx`, `useQuestionRelations.js`, `DetailTabs.jsx`, `AskedBeforeBadge.jsx` and `lib/questionIntelligence.js`.

**Where (decided in Phase 2):**
- **Related questions:** the question drawer's third tab. Confirm and Reject inline on each row, `question:moderate`; no separate review queue.
- **Asked before (N),** counting same-fact matches: on question rows and cards, on the paper editor's bank card (on tokens, not `bg-emerald-*`), and in the drawer header beside Published and Verified.

**Brief to give:** the row design (type, partner, source, review state); whether hash matches show Confirm and Reject at all; opening the partner question; the empty state when nothing is stored (QI10: no live search); the chip's tooltip wording.

**Found at the brief (2026-12-01):**
- The admin has **no `?question=` deep link**: the question drawer opens through the event emitter (`OPEN_QUESTION_DETAIL_DRAWER`), from Questions, Concepts and the Knowledge graph alike.
- The route cannot tell "never checked" from "checked, nothing found": nothing on it says whether the question was matched.
- On the stack after paid steps 1 and 2: 683 questions carry Asked before (486 once, 119 twice, at most 9), 685 have a relation, at most 9 each; no `conflicting_answer` and no `later_asked_in_paper` yet.
- The editor's two Add questions tabs share one card (`QCard`), so "all four places" is the row, the card, the drawer header and `QCard`.

**Decisions at the brief (the owner took every recommendation, 2026-12-01):**
- **The names, in question-paper words:** *Same question* (`exact_duplicate`), *Same question, other options*, *Same question, other words* (`near_duplicate`), *Same fact, asked another way* (`variant_of`), *Answer key differs* (`conflicting_answer`, the danger tone), *Asked later in a paper* (`later_asked_in_paper`). **Two groups:** "Asked before", the kinds the chip counts, and "Also related", the rest, so the count can be checked against the list.
- **No Confirm or Reject on word-for-word matches** (tier T0): the same text and options cannot be wrong. The buttons show on T2 and T3 rows only, with `question:moderate`; Undo once reviewed.
- **Opening a related question in the same drawer**, with **Back** at the top and a trail as one goes further. No `?question=` link is added.
- **`checkedAt` on the relations route** (a small API change): when the question was matched by embedding (its vector's `matchedAt`). The empty state says "Not checked for matches yet. Run intelligence on this question to check it." with Run intelligence for those who may run it, or "No other question asks this." once checked.
- **The chip:** "Asked before N", tooltip "Asked in N other papers, first–last"; in the drawer header a click opens the Related tab; elsewhere a tooltip only.
- **The model's reason folded behind Why**, with the model and prompt version under it, as on Concepts.
- **Settled by earlier phases:** the relation enums go on `/api/config` now (Phase 3 kept them internal until this tab) and are mirrored in the admin; a review refreshes the drawer, the list and the editor's bank queries, since Asked before changes on both questions.

- [x] The relations tab and the review mutation, with query key `["questions", "relations", id]`; opening the partner **in the same drawer with Back** (decided at the brief: there is no `?question=` link) (`question-detail-drawer/components/related-questions-tab/`, `BackToQuestion.jsx`, the tab and the trail in `useQuestionDetailDrawer`).
- [x] The Asked before chip in all four places, and `toEditorQuestion` passing `intelligence` through (`components/common/AskedBeforeChip.jsx` on the rows, the cards and the drawer header; `QCard`'s own pill in the editor).
- [x] Docs: `question-management.md`, `question-paper-editor.md` and the shared-atoms manifest (also `intelligence.md`, arch 01, 05 and 10 in the admin; `doc/02`, `doc/09` and `CLAUDE.md` in the API; `INTEGRATION.md`).

**Exit:** confirm, reject and undo work on the stack; a rejected edge disappears; the chip counts same-fact matches; the flag off hides both; the gates are clean.

**Found at the build (2026-12-01):**
- **A customer could review the vendor's matches (API, from Phase 17).** The review route let anyone with `question:moderate` through on a System-scope edge, and every customer owner and member holds `question:moderate`. So a customer could reject a match between two previous-year questions and change Asked before for every organization. Fixed: `mayReview` (a System match only for the System organization's staff, an organization's only for that organization or a vendor curator), sent with each listed row as `canReview`, which the admin follows. Recorded in the API's `doc/09`.
- **A card that is a button cannot hold buttons.** The first row was one `role="button"` with Confirm, Reject and Why inside it, which a screen reader reads as one long button. The question and its answer are now the button that opens it.
- **A toast's Undo cannot be pressed while the drawer is open** (both are modal; the toaster is outside). A rejected match now stays on screen, faded and marked Rejected, with Undo on its row, until another question is opened; the counts drop at once. Recorded in the admin's arch 10.
- **The chip changed the tab below the fold.** It now brings the tabs into view, and a related question, or Back, starts at the top.
- **13 questions still counted a variant** in Asked before (the sample's variants, applied before the owner left `variant_of` out). `qi:relations --apply` against the stack set them right (676 questions carry Asked before).
- **The probe started a paid run.** Its one check that expects a real-model run to be refused for want of a key went through on a stack holding the key for paid step 3: run `qir_66098126`, 13 questions, GPT-6 Luna in Queue mode, 27,400 input and 2,124 output tokens, about **$0.004**, without the owner's yes. It wrote 33 concepts (waiting for review), named 35 options and added a spelling to two waiting concepts (Abul Kalam Azad, B. R. Ambedkar); nothing reviewed was touched, and no snapshot has been rebuilt since. The probe now runs that check only with `EXPECT_NO_KEY=1` and stops any real run it starts. The owner kept what it wrote (2026-12-01): the 33 concepts wait for review on Concepts and enter the maps at the next rebuild.

**Verified (2026-12-01), on the prod-parity stack:**
- **The walk, 33 of 33** (superadmin): the row's chip and its tooltip ("Asked in 1 other paper, 2021–2024"); the drawer's header chip opening Related and bringing it into view; the two groups and their counts; the kinds and how each was found; the paper, year and level; Why with the reason, GPT-6 Luna and `qi-verdict-v1`; Confirm and its Undo; Reject kept on screen with its Undo, the tab and group counting it out; Asked before unchanged after both were put back; a related question opened in the drawer and onward, Back twice; a word-for-word match with no buttons; "No other question asks this" on a checked question; the card view's chip; the paper editor's bank card on a throwaway custom copy; the flag off hiding the chip, the tab and the header chip; no console errors. Every review it made was put back; its four copies were purged and their four paper-meter rows removed.
- **`probe:question-intelligence`, 77 of 78**, with the real-model refusal skipped: the new checks pass (a matched question's `checkedAt`; the relation enums on `/api/config`; a customer reads a vendor match with `canReview: false`, its review a 404, its own `true`). The one failure is the knowledge map's node route against the stored map (22 asked together on the route, 12 drawn on a map built on 30 November): the accidental concepts changed what the route reads live and the map has not been rebuilt. It passes again once the maps are rebuilt (the owner kept the concepts).
- `check:drift` (49 enum groups against the stack), `check:copy`, the admin's lint and build, the API's lint and build: clean.
- Not seen with a customer's or a member's account on screen; the API rule behind their buttons is the probe's.

## Phase 19: API, explanations as reviewed drafts

**POC reference:** `dec6c8a`, the explanation half only: `question-generation.service.ts` (`listExplanationReviews`, `reviewExplanation`, `runExplainJob`), `explanation-provenance.schema.ts` and `render-question.ts`. **Not** `prompts/generation-prompt.ts` `qi-explain-v1` as it stands (R19), and not variants or distractors (R13).

**Brief to give:**
- **A rewritten prompt (R19):** the POC's explanations restated the question with its answer. The new prompt asks why the answer is right, why each other option is wrong, and one fact worth remembering, and forbids restating the question. A 20-question sample is shown to the owner, with each item's prompt used, before any full run.
- **Structured, with facts for concepts (R22):** the answer comes back as parts (why the answer is right, a note per option, one fact), each option's note attached to that option's concept, and concepts named in the text linked as mentions by their names and spellings. Where the Facts section shows (the concept card on the knowledge graph and the Concepts queue) is settled at Phase 20's brief.
- The explanations stage, in both modes, with its model preset.
- QI8 for explanations: an `ai_draft` explanation is hidden from every reader outside the review queue until accepted (the API's render path; no learner change).
- The permission for queuing and for reviewing (`question:publish` reviews in the POC); the System organization required; the caps.
- The bundle's explanations section (R16).

**Found at the brief (2026-12-01):**
- **No published question has an explanation today** (14,858 previous-year questions, 0 with one), so every explanation will be model-written. 12,576 are Malayalam, 1,551 have statements to check, 1,946 are maths or reasoning, 1,076 current affairs (2021 to 2025).
- An explanation reaches learners today through the learner app's quiz, the paper editor and its downloads, and Telegram quiz polls (only when it fits 200 characters).
- **NCERT's terms forbid its books in "digital content packages or software" and their hosting without written permission**; SCERT Kerala's are under similar government copyright. So no textbook text is copied into the product.
- **OpenAI's Batch API refuses web search** (developer reports; no official statement found), and the runs call Chat Completions, which has no hosted tools. Web search needs the Responses endpoint, one question at a time, at the standard price. Its price per search is reported between $10 and $25 a thousand plus the text it reads; measured on the sample.
- A model knows much of what the textbooks teach but holds no index of them; a book, class and chapter it names may be invented.

**Decisions at the brief (the owner, 2026-12-01; every recommendation taken, with three amendments of his):**
- **Drafts in their own collection,** `question_explanations`; a draft never touches `Question.explanation`. Accepting writes it onto the question with `explanationProvenance` (model, prompt version, who or what accepted it). No reader can show a draft, so the learner app, PDFs and Telegram need no change.
- **On the question:** three blocks, no headings: why; the options as a list, each option's text in bold; the fact; then a **Source:** line when the draft has one. The structured parts stay in the collection for the concepts' facts (R22).
- **Statements and maths:** a note per statement for statement questions; working steps for maths and reasoning, option notes optional.
- **Review:** `question:publish`, the vendor only (the System organization). A reviewer may edit any part before accepting; the model's original is kept beside the edit, with who edited it.
- **Accepted by rule (amends QI8, the owner):** a draft whose checks in code pass, whose **independent answer** (a second, cheap Luna call that answers without the key) agrees with the key, and, where a web source was fetched, whose source supports it, is accepted by rule; the rest go to the review queue (Phase 20). The rule ships only if, on the calibration sample, what it would accept was right at least **98%** of the time; **2%** of what it accepts goes to the queue anyway as a spot-check. QI8 becomes: a model-written explanation reaches no reader until a person or the calibrated rule accepts it; each says which.
- **Sources:** web search on the Responses endpoint, in Queue mode only, limited to linkable open and official sources (Wikipedia in both languages, PIB, gov.in, kerala.gov.in, PRS India), dated to the exam for current affairs. Every draft keeps its sources (title, link, date read). **Textbooks (amended by the owner):** the model may name an NCERT or SCERT reference it is sure of (book, class, chapter; no page, no long quote), kept as an unverified reference; it counts toward nothing until the sample shows how often such references are real. Writing to NCERT (secy.ncert@nic.in) and SCERT Kerala for permission goes on the opportunities to-do.
- **Web search scope:** the current affairs questions and any question whose independent answer disagrees with the key.
- **The samples, within $10 together (the owner):** about 100 questions on GPT-6 Luna and GPT-6.1 Terra side by side, for the model, the quality and the rule's calibration, and **25 current affairs questions with web search** to measure its price and use; the owner marks each right or wrong. The full run may cost more, on his yes.

- [x] The new prompt in the registry, returning the structured parts (R22), and the owner's sample. *The prompt is built (`qi-explain-v2`, with `qi-answer-check-v1` for the independent answer); the samples are paid steps waiting for the owner's yes, priced below.* *Done: the samples ran 2026-12-02 and the owner marked all 224 drafts right (below); the prompt went on to `qi-explain-v9` and `qi-answer-check-v2` in Phase 22a.*
- [x] Each option's note stored against its concept, and the mention links (`QuestionExplanationsService.linkNotes` and `mentions`; each note carries its option's entity and the concepts for the question's subject).
- [x] The explanations stage and the review routes (`runs/stages/explain.stage.ts`, `answer-check.stage.ts`, `explanations/`; `GET /intelligence/explanations`, `GET /:id`, `PATCH /:id/review`; the rule, `settle`, off until `QUESTION_INTELLIGENCE_EXPLAIN_AUTO_ACCEPT=true`; web search on the Responses endpoint, Queue only).
- [x] `explanationProvenance` on `Question`, and the render path dropping an `ai_draft` explanation. *Done by the brief's decision instead: a draft never reaches the question, so no render path changes; `explanationProvenance` is written only on accept.*
- [x] The `explanationProvenanceStatus` enum. *As `explanationStatus` (`draft`, `accepted`, `accepted_by_rule`, `rejected`), internal until Phase 20.*
- [x] The env key `_EXPLAIN_MODEL` as the stage's default, commented out in `qbank-deploy/.env.example` on the deploy branch (POC `5091831`), with `_EXPLAIN_AUTO_ACCEPT` beside it.
- [x] Docs: `doc/02` (Explanations), `03`, `09`, `ARCHITECTURE.md`, `CLAUDE.md` (rule 16, the keys, the seed files) and the opportunities to-do (permission from NCERT and SCERT) in the API; `.env.example`, `README.md` and `scripts/bootstrap.mjs` in `qbank-deploy`; `INTEGRATION.md`.
- [x] **The paid samples, on the owner's yes, within $10 together:** about 100 calibration questions (40 Malayalam general knowledge, 15 English, 15 with statements, 15 maths or reasoning, 10 English grammar, 5 Malayalam grammar) with their independent answers on GPT-6 Luna and explanations on Luna and on GPT-6.1 Terra side by side; 25 current affairs questions with web search; the owner marks each right or wrong; the rule switched on only if what it would accept was right at least 98% of the time.

**Exit:** the owner accepts the sample's quality; an unreviewed explanation reaches no reader outside the queue; the bundle round-trips explanations and their provenance.

**Found at the build (2026-12-01):**
- **The question editor has lists and links switched off, and the learner app draws only paragraphs, line breaks, bold and underline.** So an accepted explanation is paragraphs and bold: the why, a line per option with its text in bold (or "Statement 1"), the fact, and the sources as a last plain line with their addresses (`ഉറവിടം` in Malayalam). This replaces "the options as a list" of the brief.
- A stage's units did not know the run's preset; the web preset needs it to limit itself to current affairs and disagreements, so `units()` and `previewUnits()` take it now.
- A web search is not in the token price, so `usage.webSearches` is counted from the Responses body and priced at `WEB_SEARCH_PRICE` ($0.025 a search, the higher of the reported figures) in a run's spend and Overview's month.
- **The one click (every built stage) now includes the independent answers and the explanations:** over the stack's bank it prices at $5.06 in Batch, most of it the explanations and the 29,278 concepts not yet run. A restored bundle makes both "already done".
- A first build read the parsed notes as raw ones, so every note looked missing and went to a second try; fixed before verification.

**Verified (2026-12-01), on the prod-parity stack with no paid call:**
- **`probe:question-intelligence`, 90 of 90** (the real-model refusal skipped, the key being on the stack for paid step 3), the explanations section on stand-ins over four real previous-year questions it leaves as they were: a draft for each and none on its question; the rule would accept where the checks pass and the answer agrees and not where it disagrees, and is off (`autoAccept: false`); a statements question gets a note per statement; web search refused in Batch (400) and in Queue limited to the current affairs and the disagreeing question, its page kept from an allowed site and each search paid for; accept with an edit (on the question with its provenance, the model's own kept), undo (off the question), a reject never written again; a customer refused; the routes a 404 with the flag off; nothing left behind.
- `pnpm run lint` and `pnpm run build` clean; the admin's `check:drift` 49 of 49 (the writer's fails on enums from earlier phases, left to Phase 21).
- **The samples priced by the preview, nothing spent:** independent answers and Luna explanations over 100 questions $0.05, Terra over the same $0.42, answers for 25 current affairs $0.001, Luna with web search over them $0.01 in tokens plus 25 to 75 searches at $0.025 ($0.63 to $1.88); about $3 at most with every Luna second try. Ids in the session's scratchpad (`explain-sample-ids.json`).

**The paid samples (2026-12-02, on the owner's yes), $1.16 in all, Queue mode:**
- **Calibration, GPT-6 Luna** (run `qir_018c0bf7`): 100 independent answers and 100 explanations, 2 second tries to Terra, **$0.032**. The independent answer agreed with the key on 94 of 100; the checks failed on 1 draft (the reason repeats the question); the rule would accept **93**; 10 drafts named a textbook.
- **Calibration, GPT-6.1 Terra for every question** (run `qir_2ff3074c`, the same 100; Luna's drafts set aside first as `qi-explain-v2~luna-sample` so both could be compared): 1 second try, **$0.19** (previewed at $0.46); the rule would accept 93; 11 named a textbook.
- **Current affairs with web search, GPT-6 Luna** (run `qir_06278435`): 24 of the 25 questions became units, **36 searches**, **$0.94** (searches at $0.025 are most of it; 115,000 of 261,000 input tokens came from the cache). 18 drafts cite pages, every one on an allowed site (PIB 11, Kerala government sites 11, Wikipedia 5, Kerala PSC 3, the President's and External Affairs sites 3); the independent answer agreed on 22 of 24; the rule would accept 22.
- **Found:** a web draft whose first answer failed the checks went to Terra's second try **without** web search (4 of 24), so it came back with no source and was judged as an ordinary draft. To decide: a web second try that searches too, and a current affairs draft accepted only with a source.
- The owner's review sheet (`explain-sample.html` in the session's scratchpad): every draft right or wrong, Luna and Terra side by side; the rule is switched on only at 98%.
- **The owner's marks (2026-12-02): all 224 drafts right** (100 Luna, 100 Terra, 24 web). What the rule would have accepted was right every time (93 of 93 on each model), past the 98% bar (with 93 drafts, an error rate under about 3% can be stated with confidence; the 2% spot-check keeps watching). Terra did no better at about six times the price, so **GPT-6 Luna stays the default**.
- **The owner's correction, `qi-explain-v3`:** a wrong option's note kept saying it was wrong. v3 says, for a wrong option, only what it is (when that shows why it does not fit), or why it is a tempting distractor, or that it has no link to the question; never that it is wrong. v2 stays frozen. Checked on 30 of the same questions on Luna (run `qir_ae26234f`, **$0.009**): 29 the rule would accept, no check failed; the notes now say what each option is. Its sheet for the owner's look: `explain-sample-v3.html` in the session's scratchpad; **the owner marked all 30 right** ("the v3 looks really good"). **The samples spent $1.17 in all.**
- **Still open, for the full run's brief:** a web draft's second try that also searches (4 of 24 came back from Terra with no source), a current affairs draft accepted only with a source, and switching `QUESTION_INTELLIGENCE_EXPLAIN_AUTO_ACCEPT` on for the full run. On the stack, the sample's drafts stay as drafts: v2 Luna set aside (`qi-explain-v2~luna-sample`), v2 Terra, v3 and the web drafts; none is on a question.

## Phase 20: Admin, Intelligence › Explanations

**POC reference:** `572a275`, `src/pages/explanation-review/*` (not `GenerateActions.jsx`, R13).

**Where (decided in Phase 2):** Intelligence › Explanations, the review queue; an explanations run is started from Intelligence › Runs.

**Brief to give:** the queue's card (question, explanation in its parts, provenance) with its "Prompt used" view; the Waiting and Accepted views; and the **Facts** section on a concept's card (R22), on the knowledge graph and the Concepts queue.

**Found at the brief (2026-12-02):** 254 drafts on the stack, none accepted: 124 under `qi-explain-v2`, the 100 v2 Luna drafts set aside for the comparison, and 30 under `qi-explain-v3`, the current prompt. Only 8 drafts link an option to a concept, because 134 concepts exist until the full concepts run, so Facts will be sparse until then.

**Decisions at the brief (the owner took every recommendation, 2026-12-02):**
- **The queue:** Intelligence › Explanations after Concepts, `question:publish`, the vendor only, behind the flag. Tabs Waiting, Accepted (by a person or by the rule) and Rejected, with their counts; the current prompt's drafts by default, older versions behind a Prompt select (kept as data); filters for whether the rule would accept and for spot-checks.
- **The card:** the paper, the question with its key, the independent answer, the parts (why, a note per option or statement, the fact), the sources and any textbook named (unverified), what the rule found, and "Prompt used" folded. Actions: Accept, Edit and accept (each part editable inline, the model's original kept), Reject; Undo and Open the question once reviewed. **No bulk accept**: the rule does the bulk, with its spot-check.
- **Facts:** from accepted explanations only, on the knowledge graph's option card (organizations included, as accepted explanations are part of the questions they read) and on the Concepts cards; up to five with Show all; each says whether the option was the right answer, a distractor, or only named.
- **The question drawer:** a line under an accepted model-written explanation, "Written by a model, accepted by <name>" or "accepted by the rule".
- **Phase 19's open items, folded in:** a web draft's second try searches too, and the rule accepts a current affairs draft only with a page it cites. Switching the rule on waits for the full run's yes.

- [x] The page, its route and menu entry, with the permission, the flag and vendor-only (`src/pages/intelligence/explanations/`; `/intelligence/explanations`, `question:publish`, `BookOpenCheck`; the API's list filters, versions, the paper and the reviewer's name).
- [x] The Facts section on a concept's card (R22): on the knowledge graph's option card (the node route's `facts`) and the Concepts card (`GET /intelligence/concepts/:id/facts`), both from `factsFor` over accepted explanations; `FactsList` shared.
- [x] Docs: `docs/features/intelligence.md`, `knowledge-graph.md`, `question-management.md` (the drawer's line), arch 01, 05, 08 and the shared-atoms manifest in the admin; `doc/02`, `03` and `CLAUDE.md` in the API; `INTEGRATION.md`.

**Exit:** accepting an explanation makes it part of the question; a concept's card shows the facts gathered from its questions' explanations; "Prompt used" shows the version and inputs; the gates are clean.

**Found at the build (2026-12-02):**
- "Prompt used" read every input as a concept's ("Option: (English), no other spellings"); it now shows a question for the explanations and the independent answers (its language, how it was explained, the subject, the paper, the question, its options, and the answer it was told). The block moved to the Intelligence pages' shared folder.
- `ScrollText` and `NotebookPen` are taken in the menu (one icon per meaning), so Explanations takes `BookOpenCheck`.
- The Prompt select read "qi-explain-v3 , current" (the item lays its children out with a gap); one element now.
- The question route populates who accepted a model's explanation, for the drawer's line.

**Verified (2026-12-02), on the prod-parity stack:**
- **The walk, 24 of 24** (superadmin, on the sample's real drafts): the menu entry; the page with the rule off and the current prompt's 30 drafts; the card's paper, key, independent answer, parts and rule; Prompt used with its version and the question it was sent; Accept (on the question with its provenance), the Accepted tab by the reviewer, Open the question (the drawer's "written by a model and accepted by Superadmin"), Undo (off the question); Edit and accept (a box per part, the edit saved, the model's own kept and offered); Reject and its Undo; an older prompt's drafts by the address; the rule filter; a concept's facts through the API, on the knowledge graph's card and in the Concepts card's fold; the flag off hiding the entry and the address; no console errors; every review undone and every edit put back (no explanation on any question, every draft a draft).
- **`probe:question-intelligence`, 92 of 93** with the new checks passing (a current affairs draft without a source is not one the rule would accept; a web preset's second try searches; the list's filters, the reviewer's name, the paper and the versions); the one failure, a stand-in Batch cancelled mid-part finishing all 200 before the cancel, is Phase 8's and timing-bound (it passed in the two runs before); **the re-run passed 93 of 93**.
- `check:drift` 50 of 50, `check:copy`, the admin's lint and build, the API's lint and build: clean.

## Phase 21: Writer, the drift manifest only (no question intelligence in the writer)

*Planned as "the Asked before and Previous years lines"; changed at the brief (below).*

**POC reference:** the writer commits reverted in Phase 1 (R10), `b9b3368` and `cf22ed9` for the lines; not `4008954` (`SOURCE_TYPE.GENERATED`, deferred with R13).

**Where (decided in Phase 2):** two lines under the writer's question, behind the flag, with `writer` added to its `apps`. No relations panel for writers: a writer never sees another writer's question. *Superseded at the brief: no line at all.*

**Found at the brief (2026-12-02, measured on the stack):**
- **The Previous years line could never show for a writer.** A writer adds questions only to original exam papers (`examType=exam_paper`), every one `bank: pyq` and in the System organization, so `tierOf` makes each a previous-year question (Tier A); `matchedPreviousYear` and `standalone` are written for Tier B and C only. The POC's line (`cf22ed9`) was dead for the same reason. 0 of the stack's 14,858 questions carry it.
- **Asked before exists only on a published question**: the queue indexes published questions only (all 14,858 on the stack carry `computedAt`, no unpublished one has the block), so a writer would have seen it on a Verified question only. 676 questions carry it (485 once, 114 twice, at most 7).
- **The flag's `apps` list is descriptive**: OFREP serves every flag to every app.
- **The writer's `check:drift` failed on 13 enums** from Phases 6 to 20: `patternSignal`, `conceptKind`, `conceptReviewStatus`, the six run enums, the three relation enums and `explanationStatus`.

**Decisions at the brief (the owner, 2026-12-02):**
- **The writer app shows no question intelligence.** Its one purpose is entering questions, with the review and audit flow for payout, so it gets no Asked before line, no Previous years line, no helper and no flag key; `AdditionalInfo` is untouched and the `intelligence` block the question routes carry is ignored. Recorded as decision 0086 D9.
- **The flag stays `apps: ['api', 'admin']`**; only its comment changes.
- **The other changes stay:** the 13 enums listed in the writer's `NOT_MIRRORED` as back office only, so its drift check passes against the rebuild API.
- The pre-publish word-for-word check proposed at the brief (a draft's fingerprint looked up against the bank on save) is not taken.

- [x] ~~Both lines (Asked before counting same-fact matches) and the flag key.~~ *Dropped at the brief (the owner): no question intelligence in the writer.*
- [x] The drift manifest's not-mirrored list for the new enums (`qbank-writer/scripts/drift-manifest.mjs`, the 13 enums with their reasons).
- [x] Docs: `qbank-writer/docs/arch/05-enums-constants.md` (no question intelligence here, and why the enums are listed) in place of `my-questions.md`, which is unchanged; `src/common/feature-flags.ts`'s comment, `doc/10-feature-flags.md` and decision 0086 D9 in the API; `INTEGRATION.md` and the root `CLAUDE.md`.

**Exit:** `check:drift` passes against the rebuild API; the writer shows nothing of question intelligence.

**Verified (2026-12-02):**
- The writer's `check:drift` against the stack (`http://127.0.0.1:8080/api/config`): 11 enum mirrors and 5 label maps match, 47 keys not mirrored by design, 3 flags served; `check:copy` (106 files), `pnpm lint` (no errors; 4 warnings in files this phase did not touch) and `pnpm build`: clean. No file under the writer's `src/` changed, so its image was not rebuilt and no walk was needed.
- The API's `pnpm run lint` and `pnpm run build`: clean. A comment-only change, so the stack's api was not recreated: the OpenAI key stays on it for Phase 17's step 3, still out at OpenAI (`qir_78b9043e`), and the probe was not run.

## Phase 22: End to end, the data run and the merge

**Brief to give:** the run order on a fresh stack, the spend so far, the deploy order (API, then admin; the writer carries only its drift manifest, so it needs no deploy for this feature), and the merge.

**Found at the brief (2026-12-02, measured on the stack):**
- **Spend so far about $1.56**: Phase 9's concept samples ($0.14) and the runs of Phases 17 to 19 ($1.42, the accidental $0.004 included); Phase 17's verdicts Batch then added $0.40.
- **The bundle on disk is v1 only**: `concepts.bulk.v1.json` (the 101-concept sample) and `entities.bulk.v1.json`. The stack holds what a v2 would carry: 134 concepts, 131 named options, 14,858 vectors (about 11 MB), the verdicts, 254 explanation drafts and 124 answer checks.
- **A gap against R16:** no bundle file carries the reviewers' confirms and rejects of matches (`question_relations` reviews), so the 6 confirmed matches on the stack would be lost by a rebuild.
- **What is left to pay for, priced by preview:** concepts over every option, 29,278 units, $1.59 Batch ($3.19 Queue); explanations with their independent answers over every question, 14,828 and 14,734 units, $2.87 Batch ($5.74 Queue); web search for current affairs and disagreements (Queue only) about $45 to $70, almost all of it searches at $0.025 each.
- **The stack's database** is 119 MB of data, 53 MB stored, inside Atlas M0's 512 MB.
- **Every trunk is where its branch was cut** and equals `origin`, so every merge is a fast-forward; the learner's branch has no commit; the POC branch `question-intelligence` is still in api and admin.

**Decisions at the brief (the owner, 2026-12-02; every recommendation taken):**
- **Split in two**, like Phase 16: **22a** the data and the proof, **22b** the runbook, the homepage check and the merge.
- **The paid runs:** concepts in full, Batch ($1.59), and explanations in full with their independent answers, Batch ($2.87), each with GPT-6 Luna and GPT-6.1 Terra for the second try. *Order (found while building): concepts first, explanations once concepts are in, because an explanation's notes are linked to concepts only when the draft is written; run the other way, Facts on the concept cards would miss the new concepts.*
- **No web search this time.** A current affairs question gets a plain Luna draft, which the rule never accepts without a cited page, so it waits for a person. Web search over all or some of them is a later, separate run.
- **`QUESTION_INTELLIGENCE_EXPLAIN_AUTO_ACCEPT` on for the full run.** The rule was right 93 of 93 on each model, above the owner's 98% bar; the 2% spot-check stays. An accepted explanation is written onto its question and, once deployed, reaches learners, PDFs and Telegram.
- **Relation reviews join the bundle**: `question_relation_reviews.bulk.v1.json`, a small API change in 22a, as R16 promised.
- **Plain JSON or gzip** is decided after the export, by the bundle's measured size.
- **The export stays the owner's, by hand.** The exact commands go in the API's docs and the runbook.
- The POC branches' deletion is asked at 22b's merge.
- **Amended 2026-12-03 (the owner):** the concept Batch parts took 21 to 23 hours each, so the rest of the concepts run (19,278 entities and every second try) was moved to Queue mode mid-run, by setting its pending items to Queue as Retry in Queue does, and the explanations run goes in Queue mode (about $5.74 instead of $2.87).
- **Amended 2026-12-03 (the owner, from an outside review of v3 drafts):** the full explanations run uses a new prompt, `qi-explain-v4` (fewer and surer claims: optional notes and fact, no "no link", statements as claims or list items, a fact that stands on its own, a textbook only beside a page read, and a `review` note that sends a draft to a person), with its checks changed to match, after a priced sample of 101 questions (the v2 Luna sample's 100 and the NITI Aayog vice-chairman question; $0.047 previewed) that the owner reads first. **Revision capsules** (flashcards) are not generated in this run: they wait for the learner feature, made per concept rather than per question, from accepted explanations; the API's to-do list carries the idea.
- **Amended 2026-12-03 (the owner, from the v4 sample):** v4's sample ($0.022, no second tries) accepted 85 of 101 and its `review` note caught real key problems, but its caution cut the facts (30 of 30 to 10 on v3's questions) and the notes on wrong options the model knows (88% to 61%; the Jnanpith years gone). The full run uses `qi-explain-v5` instead: a related fact in one or two sentences, what a candidate is likely to be asked next, expected on every question but a calculation; a note on every wrong option the model can place, an unplaceable one left out; the review note always in English; a fact that mostly repeats the reason dropped in code. A re-sample on the same 101 questions comes first, and the owner reads it before the full run.
- **Amended 2026-12-03 (the owner, from the v5 sample):** v5's sample ($0.030) brought the facts back (85 of 101) and the notes on wrong options (79%), with every review note in English, but wrote "is not the full form of CPR" three times and called an invented GNP expansion a political party. The full run uses `qi-explain-v6`: options lettered A to D in the message, the answer and the saved explanation (`(B) text`), and on the admin's Explanations page; invented distractors left out altogether; a note stated plainly or left out; never the same fact in other words or only a word's meaning; the fact check raised to nine tenths after it dropped a good fact. Two fixes go with it: an answer that cannot be saved fails its own item only (one refused v4 draft had thrown away whole Queue ticks of paid answers, sent again every five minutes, about $0.25 to $0.50 wasted), and a working question is never held as only repeating the question. A re-sample on the same 101 questions comes first.
- **Amended 2026-12-03 (the owner, from the v6 sample):** v6's sample ($0.028) accepted 88 of 101, named options only by letter and dropped the CPR filler, but still called an invented GNP expansion a political party and closed 75 reasons with "so the answer is option D". The full run uses `qi-explain-v7`, v6 plus two lines: no option notes on a full-form or expansion question, and no closing "so the answer is option X". Small factual slips (the 2019 Jnanpith given to Amitav Ghosh, the Dandi date) are left to the spot check and the owner's reading, not to more prompt versions; v7 is the last revision before the full run.
- **Amended the same day (the owner, while concepts were out at OpenAI):** 22b's items that block on nothing, the runbook and the homepage check, are done during 22a's runs; and the writer's and learner's branches are settled now, because the owner has other work on those repos. The writer's one commit (Phase 21's drift manifest) was fast-forwarded into `main` and its branch deleted: its drift check passes against the production API too, which simply does not serve the 13 enums yet. The learner's branch, which never had a commit (R11), was deleted. The homepage never had a rebuild branch. Nothing pushed.
- **Amended 2026-12-04 (the owner, from the full v7 run):** the full run (`qir_484d5c86`, Queue, 19:53 to 04:54, about $5.34) wrote 14,757 explanations and 14,734 answer checks. The rule accepted and applied 11,236 (76%), held 236 as spot checks, and left 3,386 for a person: 1,098 whose independent answer disagreed with the key, 1,455 flagged or failing a check, 819 current affairs with no cited page and 14 with no answer check (54 checks spent all 600 output tokens thinking). A read of 60 flags found about 45 nitpicks on a key that was fine, about 9 real problems (a wrong key, no right option, a garbled question) and 3 where the model was wrong on Malayalam grammar or a Kerala fact; a read of the disagreements found the checker mostly wrong (not told the year, invited to answer none, PSC's grammar forms). Both checkers were refined before any second pass. `qi-answer-check-v2`: the paper and its year, the best option (none only when no option can be right), PSC's forms, letters, a detailed reason kept on the check, 2,000 output tokens, and a Terra preset. `qi-explain-v8`: `review` only for a key that looks wrong, no single right option, a garbled question or an uncertain fact, written in detail so a person can check and research it, kept whole on the draft's `review`; the admin shows that note and the checker's reason. Samples come first (Terra; v2 on 100 disagreements and the 54 empty checks, v8 on 100 flagged drafts with the 60 read among them; auto-accept off), then, on the owner's yes, v2 in Terra over the disagreements and the empty checks, and v8 in Terra over the flagged drafts and whatever still disagrees (about $6 to $8).
- **Amended 2026-12-04 (the owner, after the v8 run):** the reviewer's note is written in the question's language, Malayalam unless the question is in English, as `qi-explain-v9` (v8 with that one change). A sample of 20 flagged drafts first, then, on the owner's yes, v9 in Terra over the drafts that carry a v8 note (about 731, about $1.25), so the notes a person reads are in their language. The independent answer's reason stays in English and the existing checks are kept (the owner). *Done the same day: the sample of 20 ($0.048; all 15 Malayalam notes in Malayalam, 2 no longer flagged), then v9 in Terra over the 711 drafts with a v8 note (`qir_3927eafa`, Queue, auto-accept on, $1.54): 629 still flagged, every one of the 492 on a Malayalam question now in Malayalam, 54 accepted; no Malayalam draft keeps an English note. The bank after it: 12,698 of 14,858 accepted; 2,160 drafts for a person (1,021 current affairs, 515 disagreeing with the key, 343 with a reviewer note, 268 spot checks, 13 other). The key and auto-accept off after.*
- **Amended 2026-12-04 (the owner, A over a fix in the UI rework):** a question keeps a row per prompt version, and the Explanations list counted them all: 5,421 drafts waiting for 2,160 questions (1,281 of those questions already accepted), and 12,947 accepted rows for 12,698 questions (245 calibration samples of v4 to v6 later replaced by v7). A row now gets `supersededAt` when a newer one replaces it: an unreviewed draft when the explanations stage writes a newer draft, an accepted row when another is written onto its question. Superseded rows stay, so their versions stay done, but the rule, the list with its counts and versions, the Overview and the queue's upkeep leave them out. This also closes two faults: a new answer check could have settled an older draft over a newer accepted one, and a restored bundle, which drops `appliedAt`, would have written every accepted row back onto its question in no set order. The stack's rows were marked once (3,261 drafts, 245 accepted), and the export carries `supersededAt`. After it: 2,160 waiting and 12,702 accepted, one row a question.

## Phase 22a: The data and the proof

- [x] The verdicts in, the key off the stack, Asked before refreshed. *Done in Phase 17's step 3 (2026-12-02, $0.40): 1,602 previous-year questions with Asked before.*
- [x] The full concepts run in Batch, on the owner's yes, with the key on the stack for that run only. *Done 2026-12-03 (run `qir_b82fda47`): 29,278 options named and 132 GPT-6.1 Terra second tries, none failed, $2.61; begun in Batch, the rest moved to Queue mid-run on the owner's word.*
- [x] The full explanations run (answer checks and explanations) in Batch (Queue, as amended), once concepts are in, with `QUESTION_INTELLIGENCE_EXPLAIN_AUTO_ACCEPT=true` on the stack (`qbank-deploy/compose.local.yml` passes it through); the key off after. *Done 2026-12-04 in four Queue runs, about $10.95 in all, the key and auto-accept off after: the full v7 run (`qir_484d5c86`, about $5.34); the v2 and v8 samples ($0.48), applied by a free re-settle of their 249 questions (89 accepted); answer check v2 on GPT-6.1 Terra over the 998 remaining disagreements (`qir_5146016f`, $1.58: 534 now agree, 240 explanations applied as they did); explanation v8 on Terra over 2,122 failed, flagged or still-disagreeing drafts (`qir_26589285`, $3.55: 1,079 accepted, 698 with a reviewer note, 1,934 with a fact). The bank now: 14,858 questions explained, 12,644 accepted (85%); 2,214 drafts for a person: 1,014 current affairs waiting for a cited page, 515 where the independent answer disagrees with the key, 408 with a reviewer note, 266 spot checks, 11 other rule failures. A run's preview prices every input token at the full rate, so a Terra run cost about 55 to 80% of its preview (the cached prompt).*
- [x] The snapshots rebuilt (free), so Patterns and the knowledge map take in every concept. *Done 2026-12-03 by the queue once concepts settled (the pattern snapshots and the map at 18:22 IST).*
- [x] Relation reviews in the bundle: `question_relation_reviews.bulk.v1.json` restored by `intelligence-seed.service.ts`, its export filter and fields in `qbank-api/doc/02-modules.md`. *Done (api 9f33286; the stack holds 6 reviewed matches, exported cleanly 2026-12-04); its round trip is the fresh stack's below.*
- [x] The export commands for bundle v2 written out (`qbank-api/doc/02-modules.md`); the owner exports by hand; the `SEED_*_FILE` constants moved to v2. *Commands written and checked 2026-12-04: the explanations export gained `review`, the independent answers' `reason`, and both `createdAt` and `updatedAt`, which the restore now keeps (it used to stamp every restored row with the time of the restore, which would have let a question's v1 answer or v7 draft read as its newest); all seven run against the stack into a scratch folder, about 146 MB in all (explanations 55 MB, entities 43 MB, answer checks 17 MB, vectors 13 MB, concepts 13 MB, verdicts 5 MB). The constants name concepts and entities v2 and the rest v1, their first export. Done 2026-12-04: the owner's export into `qbank-api/data/dumb/`, checked file by file against the stack, committed as api `edf9930`.*
- [x] A fresh stack (`down -v` only after the owner's export is checked): the seed with the bundle, the free queue; a preview of every paid stage then has nothing to send. *Added 2026-12-04 at the owner's request, for the Intelligence UI rework after the merge: just before `down -v`, `mongodump` `intelligence_runs` and `intelligence_run_items` into `qbank-api/work/` (not committed, never in the bundle, since production starts with an empty run history); once this phase's checks pass on the clean database, confirm the reseed kept the question ids the run items name, then `mongorestore` them, so Overview's spend and last runs and the Runs page show every real run. A run in progress is shown with a stand-in run, which calls no model.* *Done 2026-12-05. **The first rebuild found a race**: the queue ran during the seed, so 186 explanations were applied (marked done) before their questions existed and 863 vectors were matched against nothing. Fixed in `IntelligenceSeedService.run`, which now restores around the question write: concepts, entities and relation reviews before it; vectors, verdicts, explanations and answer checks after it. The files are read one at a time. The stack was rebuilt again: 0 and 0. Every figure matches the stack before it: 14,858 questions with the same ids, 12,702 explained, 1,602 Asked before, 1,679 relations (6 reviewed), 23,505 concepts, 29,409 options named, 18,368 explanations (3,506 superseded), 15,956 answer checks, 14,858 vectors and 3,248 verdicts. The run history was restored once the ids were confirmed (21 runs, 82,836 items). **Memory:** the seed peaks at 1,354 MiB uncapped and 895 MiB at the 1,048 MB heap Node takes in a 2 GB container, and dies at a 400 MB cap; logged as an enhancement in `qbank-api/doc/to-dos/seed-restore-memory.md`, with the runbook's floor (`qbank-deploy/README.md`: never cap the heap below about 1 GB while seeding; the database about 232 MB of data). **Previews afterwards:* embed has nothing to send; concepts 4 and verdicts 42 are new work this rebuild found ($0.0004 and $0.003; the old stack never had those candidates), left for the owner's yes; independent answers (13,706) and explanations (14,127) offer the questions still on an older prompt, which is by design ("already done" counts the current prompt only).* *Run on the owner's yes 2026-12-06 (`qir_306294ce`, Queue, GPT-6 Luna with GPT-6.1 Terra for a second try, none needed, the key off after): 46 of 46 done, none failed, $0.0030. The 42 verdicts: 39 different, 2 the same question, 1 the same fact asked another way, so 3 new matches (1,682 relations) and Asked before on 1,604 questions. The 4 concepts were options whose input had changed since the full run, named again: the two Assertion and Reason options right; "ലോക്‌സഭാ സ്പീക്കർക്ക്" kept its Malayalam text as its English name; and "വടക്ക്-പടിഞ്ഞാറൻ മൺസൂൺ" (northwest monsoon), named "Southwest monsoon" by the full run, joined "Northeast monsoon". That concept already mixed കാലവർഷം (the southwest monsoon) and തെക്ക് കിഴക്കൻ മൺസൂൺ with its right members, so it waits in Concepts for the owner: rejecting it would block the right members too, and taking one spelling out is deferred in the API's to-do list. Bundle v2 does not hold this run; a later rebuild offers the same 46 again for about $0.003, left as it is.*
- [x] The probe (`EXPECT_NO_KEY=1`, the queue at 10 s), the isolation walk and `qi:backtest` all pass on it. *Done 2026-12-05 and 06. Isolation 461 of 461. `qi:backtest` the same as Phase 5's verified figures (recency 92 against frequency 91 at 10th, 49 against 48 at 12th, 39 against 32 at degree, 100 against 99 at all levels; newcomers 43% against 6%; the degree distractors 4% against 4%). **The probe was unsafe on a bank with its paid results**: it stopped at concepts, which needed real options with no concept, and its explanations section would have superseded real drafts waiting for review with stand-in ones. Both sections now write their own previous-year questions (on no paper, with no fingerprints, so outside the statistics and the queue) and their own entities, and delete them. Then 94 of 94, every count in the database the same before and after.*
- [x] Every surface in the map checked at its decided home, flag on and off, as the superadmin, a vendor admin and a customer owner. *Walked 2026-12-06 on the stack (Playwright, the walk's users `qiwalk*` and its organization deleted after, the flag put back as found): 45 checks, then 5 more on a question with matches; 5 of the first 45 were the walk's own mistakes (tile labels in capitals, a first page with no repeats), each confirmed on the screenshot or the follow-up. Superadmin: the menu's seven entries; Overview's tiles ($17.07, 82,836 calls, 25,662 waiting, 1,602 Asked before), spend, coverage and last runs; Runs with the restored history, a run's drawer (Progress, Answers, Failed), New run opening on step 1 (closed without starting); Prompts; Patterns; the map drawn; Concepts' three tabs; Explanations opening on the current prompt (v9: 677 waiting; v8 354 and v7 1,129, so 2,160 in all); Run intelligence on Exam Papers and the Questions list; the Asked before chip on a row and the drawer header, and the Related tab with its match. Vendor admin: the same seven, with no New run. Customer owner: Patterns and Knowledge graph only, the map drawn, Overview, Runs, Concepts and Explanations sending them to the dashboard and the API refusing Overview (403). Flag off: no Intelligence entry, the pages sending the superadmin away, no chip or Run intelligence on Questions, the API 404.*

**Exit:** a rebuilt database holds every paid and reviewed result with nothing left to pay for, and every check passes on it.

## Phase 22b: The runbook, the homepage check and the merge

- [x] Runbook in `qbank-deploy`: the env keys, the bundle and the first-run order. *`README.md` § Switch question intelligence on (the keys, API then admin, the seed's restore, the queue's first hour, the flag last, memory and size), with a pointer in `QUICKSTART.md` and the feature flags' page fixed to Settings > Platform. Done during 22a's runs (2026-12-02); 22a's fresh-stack check may update the memory figure. Beside it since 2026-12-03, at the owner's request, "Rebuild question intelligence from scratch": the free and paid steps in order with why each runs and what it feeds, the cost and time in Batch and Queue, and which changes make the bundle stale.*
- [x] Check the homepage `/engine` and its foundry stage map against what is now built (claims only what is in production). The fix goes in the homepage's own roadmap. Also hand over the stale note found in Phase 1: the homepage-polish roadmap's status, its README index and the root `CLAUDE.md` still call its Phase 6 uncommitted, but it is on homepage `main` (`fc28eaa`). *Done 2026-12-02 as `qbank-homepage/docs/roadmaps/homepage-polish-2026-11.md` Phase 7, open for the owner: one line must change before the API is deployed with explanations accepted by rule ("nothing generated reaches a learner until a person has reviewed it"), and six lines promise what the rebuild dropped or deferred (same options, cross-language matching, matching on publish, distractor to answer, the customer's own duplicates and overlay screen, variants and distractors, the learner block). The foundry section is production-only and right until the deploy. The stale Phase 6 note is fixed in the homepage roadmap, its README and the root `CLAUDE.md`.*
**Found at the brief (2026-12-06):** the root's `main` had not moved, so it fast-forwards; but api `master` (3 commits: the learner's attempts page, Telegram avatars with decision 0087, the marked download mode), admin `master` (1: the marked content type) and deploy `main` (1: the avatars volume) had moved after the branches were cut, all pushed, so those three cannot fast-forward as Phase 22's brief expected. A merge in memory (`git merge-tree`) found no conflict in any of them; the files changed on both sides (the API's docs, `app.module.ts`, `enums.ts`; the admin's `enums.js`; deploy's README, `.env.example`, `compose.local.yml`) hold separate changes, and the decision numbers do not clash (0087 on the trunk; 0083, 0084 and 0086 here).

**Decisions at the brief (the owner, 2026-12-06; every recommendation taken):**
- **A merge commit** (`--no-ff`) into api, admin and deploy, keeping the branch's commits and their hashes, which these docs name; the root fast-forwards.
- **The POC branches deleted** in api and admin; the tag `poc/question-intelligence-2026-11` stays.
- **The rebuild branches deleted** after the merge, their commits being on the trunks.
- **Checked after the merge:** the API built and linted, the admin built with its copy, markup, bundle and drift checks, the stack's api and admin images rebuilt from the trunks with no key, and the probe run again.

- [x] On the owner's yes, merge `question-intelligence-rebuild` into its trunk in every repo that has it, together (`master` for api and admin, `main` for the rest). The learner's branch, which never received a change (R11), is deleted instead. Delete the POC branches only on the owner's yes; the tag stays. *Writer merged and learner deleted early (2026-12-02, above). Done 2026-12-06: merge commits api `ca4cb10`, admin `60f5126`, deploy `33e7c71`, no conflict; the root fast-forwarded. On the merged code: the API builds and lints clean; the admin builds, its copy, template markup and bundle checks pass (first load 261.4 KB gzipped of a 350 KB budget), lint 0 errors and 17 warnings, every one already on the trunk; the stack's api and admin images rebuilt from the trunks (no key) and healthy, `/api/config` serving both the trunk's `marked` mode and the 13 intelligence enums, the admin's drift check 50 of 50 and the writer's passing; the probe 94 of 94 with every count in the database the same before and after. **Found:** the learner's drift check fails against the merged API, its manifest lacking the 13 intelligence enums the writer listed in Phase 21 (its branch was deleted empty); its CI does not run the check, so no deploy breaks, but `pnpm check:drift` there fails once the API is deployed; fixed the same day on the owner's yes (learner `d467eda` on `main`: the 13 in `NOT_MIRRORED` as the writer's, the check passing against the merged stack and production). The POC branches and the rebuild branches deleted; the tag kept. Nothing pushed.*
- [x] Root `CLAUDE.md` and `INTEGRATION.md` set to built; this roadmap marked complete.

**Exit:** every trunk holds the feature. Every rebuild branch is merged and nothing is pushed. The owner has the deploy order.

**After the merge:** the Intelligence › Overview rework (owner, 2026-12-04; the artboard approved the same day) is its own roadmap, [qbank-admin/docs/roadmaps/intelligence-overview-2026-12.md](../../qbank-admin/docs/roadmaps/intelligence-overview-2026-12.md), on a branch `intelligence-overview-2026-12` cut from `master` in `qbank-admin` and `qbank-api` once this phase has merged. It is checked against the run history restored in Phase 22a.

---

## Risks and non-goals

**Risks:**
- **A port carries POC shortcuts.** The review pass in each API brief names what changes; anything left as it was is recorded as such.
- **Placement churn.** Phase 2 settled the map. A later brief may amend one row only, and records it.
- **Paid runs** (R9, R15). Every run is priced first and capped, and nothing paid starts on its own.
- **Explanations stay weak** (R19). The rewritten prompt is judged on a sample before any full run; if the sample fails, the phase stops rather than ships.
- **A stale bundle** (R16). A bundle exported before a normaliser, model or prompt change can restore results the new code would not produce; its manifest names the versions, and the import refuses or re-queues what does not match.
- **Memory on the 2 GB box.** Snapshot rebuilds peaked at 725 MB RSS in the POC. Phase 6 re-measures, and a regression stops the phase.

**Non-goals:**
- Anything shipped to the learner app, including the public learner patterns route (R11).
- Creating new questions from an existing one: variants and new distractors (R13; `qbank-api/doc/to-dos/question-intelligence-opportunities.md`).
- Cross-language matching and Atlas Vector Search (R20; the same to-do).
- Editing prompts in the admin (R19).
- Any "find similar" search (QI10).
- Porting the PC experiment scripts.
- Migrations, since the database is rebuilt.
- Changing the homepage's copy here.
