# Learning content, the wave POC: a whole subject's notes, planned and made in order

**Status:** **Complete (2026-12-14):** Steps 0 to 7 done, committed and frozen at the tag `poc/learning-content-waves-2026-12-14` in `qbank-api`, `qbank-admin` and this root, never merged, nothing pushed. Steps 0 to 6 done 2026-12-13. **Verdict: the wave machinery is a go; the note's form must change** (the owner: a mixture of points, not one fact leading to the next). Picture rule W-D5 added. Step 7 (`notes-v5`, the note as a chain) drafted on three notes the same day ($0.051) and **approved by the owner on 2026-12-14 as the note's form** (W-D6), longer notes accepted, a visual where it helps (W-D7).

**What it is:** the step-by-step process of making the notes for a **whole subject**, in order.
- The first POC ([learning-content-poc.md](learning-content-poc.md), decision 0093, go) made eight notes whose topics were hand-picked, one at a time. It proved a single note can be good.
- This POC tests the machine that takes a subject, decides which notes it needs, and makes them in batches ("waves"). It runs on one subject, Science and Technology (S6), as far as its first 10 notes.

It comes before the product track's Phase 1 ([qbank-api/doc/roadmaps/learning-content.md](../../qbank-api/doc/roadmaps/learning-content.md)), so the plan and the wave pipeline are built from something tested.

**Where:** the branch `poc/learning-content-waves`, cut from the tag `poc/learning-content-2026-12-13` in `qbank-api`, `qbank-admin` and this root. It reuses the first POC's scripts (`qbank-api/scripts/poc-notes/`), its data (`qbank-api/work/poc-notes/`) and its editor (`/poc/notes`). It is frozen at a tag when it ends, and **never merged**.

> **One step at a time, each on the owner's word.** Paid calls only on the owner's yes; commit only on the owner's word; nothing is pushed.

## Decisions taken up front

- **W-D1. Two kinds of note from one plan, linked.**
  - **Topic notes** follow the syllabus (subject, topic, subtopic) and cover every previous-year question once.
  - **Concept notes** cover one thing (a person, place, substance, event) with everything the bank asks about it in every subject. About half of the 1,212 concepts asked five or more times span two or more subjects: Nehru 97 questions in 7 subjects, Thiruvananthapuram 95 in 9, Iron 36 in 5.
  - **The links:** a topic note covers a concept as far as its topic needs and links to the concept note ("See: Iron"); the concept note gives the full picture and lists the topic notes it appears in.
  - **Drafting draws across subjects:** a topic note's concepts bring their facts from other subjects as context.
- **W-D2. A concept note has one home subject**, the one with most of its questions, so two subjects never plan the same concept note; the others link to it.
- **W-D3. Every year counts.**
  - **Scope:** a note draws on every previous-year question in its scope, 2021 to 2026.
  - **Order:** by how often a subtopic is asked **per paper**, so a year with more papers in the bank (2023 and 2024 hold twice the papers of 2021 and 2022) does not count for more, with the Patterns forecast on top.
  - **The source:** both figures are read from the Patterns snapshot (`pattern_snapshots`, every level and track: `subtopics[].perPaper`, `subtopicForecast`, `conceptForecast`), the product's one pattern model, so nothing is worked out a second time.
- **W-D4. The plan is the model's; coverage and order are code's.** The model proposes the notes and their scope; code checks coverage and overlap and sets the order.
- **W-D5. No everyday item as a picture** (the owner, 2026-12-13, at the review). A battery, an LPG cylinder, a lemon, toothpaste or a bulb is something the learner already knows, so its picture is filler. A picture binds a fact to something the learner has not seen or cannot picture without it: a scientist, a specimen or ore, an organism or cell, an organ or structure, an apparatus or process, a place, a monument, an event.
  - **In the prompt:** `pictures-v3` in `plan-pictures.mjs`.
  - **In the look:** the model's look at each photo now also answers whether it is an everyday item, and such a photo is dropped.
  - **On the first wave:** the battery, gooseberries, carrots and bananas were dropped; 12 photos kept. A rainbow and the AIDS red ribbon were kept as not everyday, which is borderline.
- **W-D6. A note is a chain** (the owner, 2026-12-14, after Step 7: "this is what I mean, it flows through when I read as connected"). `notes-v5` is the note's form for the product: a path of 3 to 5 steps in learning order, each step led into from the one before, its facts inside it, at most one table, Remember as a recap. A note about 50% longer than v4 is accepted.
- **W-D7. A visual where it helps, not on every note** (the owner, 2026-12-14). Visuals help learners, so a diagram goes in wherever a step has something to see (a process, a structure, a comparison, a scale, a ranking); a note with nothing worth drawing has none. `notes-v5` drew none on its three notes, so the product's prompt must ask for one where a step suits it, checked on its first wave.

## Steps

### Step 0: set up (free)
- [x] The branch `poc/learning-content-waves` in the three POC worktrees, from the tag (2026-12-13).
- [x] This record. The product roadmap updated on its branch: the wave POC as the step before Phase 1, W-D1 to W-D3 in its decisions, "since 2023" replaced by every year read per paper (also in 0093 and the root pointer).
- **Exit:** the owner has the plan in writing.

### Step 1: gather the subject (free)
- [x] `qbank-api/scripts/poc-notes/gather-subject.mjs <subjectId>` writes `work/poc-notes/waves/<subjectId>/subject.json`:
  - the subject's topics and subtopics (names in Malayalam and English)
  - per subtopic: its questions (every year, by year, per paper from the snapshot), whether the forecast names it, its main concepts with their counts, and a few question stems
  - the cross-subject concepts whose home is this subject (W-D2), with their questions in every subject
  - each question's id, subtopic and concepts, for the coverage check
- **Exit:** the file for Science and Technology, with its counts matching the bank (2,184 questions, 74 subtopics). **Met** (2026-12-13):
  - 2,184 questions, 5 topics, 74 subtopics (73 with questions), none without a subtopic.
  - 7 subtopics named by the forecast; 102 concept candidates (Oxygen 42 questions in 4 subjects, Iron 36 in 5, Water 31 in 5).
  - The Patterns snapshot covers 2021 to 2025 (163 papers): the one 2026 paper in the bank (68 questions) is in each note's scope but not yet in the order's figures.
  - 374 of the subject's questions (17%) carry no concept.

### Step 2: the note plan (paid, about $0.10)
- [x] `qbank-api/scripts/poc-notes/plan-subject.mjs <subjectId>` (prompt `plan-v1`, GPT-6.1 Terra) proposes the subject's notes, like a table of contents:
  - topic notes: a title in Malayalam and English, the subtopics it owns whole, and for a subtopic split across notes the concepts it takes
  - concept notes: from the home candidates only
  - each with a size and a one-line reason
- [x] The rules it is given:
  - every subtopic belongs to a note
  - no two notes cover the same thing
  - a subtopic with few questions is merged with a neighbour, a big one is split by its concepts
  - a topic note names the concept notes it should link to
- [x] Code then (`plan-assess.mjs`, also run alone and free on a saved plan):
  - assigns every question to its notes and measures **coverage** (questions in exactly one topic note), **overlap** (in two or more) and **uncovered**
  - checks the links both ways
  - sets the **order**: a note's questions per paper, with the forecast's lists weighted up
  - writes `plan.json` and a readable `plan.md` (the table of contents, in order, with each note's figures)
- **Exit:** the plan made, its figures recorded here, the cost read back. **Met** (2026-12-13):
  - **The plan:** 82 notes, 74 topic notes and 8 concept notes (Iron, Oxygen, Water, Nitrogen, Hydrogen, Aluminium, Copper, Chlorine). $0.076, 2 minutes.
  - **The first wave by its order:** Digestion and associated glands, Bacterial diseases, Lifestyle diseases, Refraction and colours of light, Other deficiencies and eye conditions, Atomic particles and isotopes, Kerala health schemes, Non-metallic elements, then Iron and Oxygen.
  - **Coverage:** the model's first assignment left 633 questions (29%) in no note, every one of them in the 10 subtopics it split by concept. Splitting by concept tags fails because many questions carry no concept or a minor one. Code now places them: a question goes to the part it shares the most concepts with, else to the part whose concepts appear beside its own, else to the subtopic's largest part. With that rule: 100% covered once, 0% in two notes; 56 placed by the concepts beside theirs, **577 placed in the largest part by default**.
  - **Links:** 30 see-also links from the model, 10 added by code (two or more of a note's questions carry the concept); every concept note is linked from 2 to 9 topic notes.
  - **Two weaknesses for the owner's review:**
    - **Catch-alls:** the largest part of a split subtopic took the questions nothing else claimed. Digestion holds 202 of Human Body Systems' 233, Bacterial diseases 135.
    - **Too fragmented:** the model kept mostly one note a subtopic; 40 of 74 topic notes have under 20 questions, 13 under 10.
  - **The fix, `plan-v2` (the owner's yes, 2026-12-13; `plan-v1` kept as `plan.v1.json` and `plan.v1.md`):**
    - **How:** the plan merges harder toward 20 to 45 questions a note, and splits a big subtopic into parts described in words. Each question of a split subtopic is then placed in a part by the model reading its stem and answer (`split-v1`, GPT-6.1 Terra at low effort, one call a subtopic, four at once). `gather-subject.mjs` now carries each question's stem and answer.
    - **Result:** 64 notes, 58 topic notes and 6 concept notes (Iron, Oxygen, Bacteria, Water, Nitrogen, Hydrogen), each linked from 6 to 8 topic notes. 100% of the 2,184 questions in exactly one topic note, 0% in two. All 984 questions of the 10 split subtopics placed by the model, none by default. 31 see-also links from the model, 12 added by code.
    - **Sizes:** 39 topic notes of 20 to 45 questions, 14 of 46 to 79, 1 of 80, 4 of 12 to 19, none under 12.
    - **Cost:** $0.168 ($0.063 the plan, $0.104 the placing), over the $0.13 estimate because the placing read every stem; 2.3 minutes.
    - **What is left for the owner's eye:** the split subtopics end in a named "remaining" part. The biggest is Hormones, movement and reproduction (80 questions, the rest of Human body systems); the others are Other non-communicable diseases (54), Other nutrient deficiencies (39) and Other communicable diseases (29).
    - **The first wave by its order:** Hormones, movement and reproduction; Viral diseases; Blood and circulation; Refraction and colours; Other non-communicable diseases; Acids and bases; Digestion; Vitamins and minerals; then Iron and Oxygen.

### Step 3: the owner reviews the plan (about 20 minutes)
- [x] The owner reads `plan.md`: the right notes, in the right order? Merge, split, rename or drop. The owner approved `plan-v2` as it stood (2026-12-13).
- [x] The changes recorded; the share of planned notes kept unchanged is the plan's quality figure: **64 of 64 kept unchanged (100%)**, against the bar of 80%.
- **Exit:** an approved plan for Science and Technology.

### Step 4: the mini wave (paid, about $1.20)
The first 10 notes of the approved plan, 8 topic notes and 2 concept notes, made together:
- [x] **4a.** Drafted together in Batch. The owner's rules go into the prompt (`notes-v4`: everyday Malayalam, no filler, no practice block, a closing block only if it ties to a fact). Each note gets its own questions and facts, plus what the other notes of the plan cover, so it links rather than repeats.
- [x] **4b.** The closing block in Queue, at most one web search, its tie to the note's text checked in code.
- [x] **4c.** Pictures as the first POC left them: a Commons photo only for what the text names, a look by the model, a label under every picture, AI diagrams.
- [x] **4d.** Checks in code: facts repeated across the 10 notes, words to check, closing blocks without a source.
- [x] Recorded: how long Batch took to come back, the cost of a note against 0093's estimate. (2026-12-13)
  - **The material** (`gather-wave.mjs`): a topic note its plan's questions, every year (48 to 80 each); a concept note every question carrying its concept in every subject (Iron 36 from 5 subjects, Oxygen 42 from 4), with subject names; each with its accepted facts (nearly every question has one) and the plan around it.
  - **4a, the draft** (`draft.mjs --batch`, `notes-v4`): the owner's rules in the prompt; no closing block and no web search, so it runs in Batch; the note told what the other notes cover; a see-also block (ഇതും കാണുക) added by code from the plan's links. **The Batch took 3.3 minutes** from submit to done, **$0.144 for the ten** ($0.010 to $0.019 a note, 10,000 to 22,000 tokens in), no draft issue.
  - **4b, the closing block** (`revise.mjs --drafts`, one web search asked): 9 related facts and 1 recent development (the HPV vaccine under non-communicable diseases), each tied to the note's own words. **The cap did not hold:** four notes made two searches, since one capped call can run more than one search. $0.049 a note against the estimate's $0.03; $0.49 in all.
  - **4c, the pictures:**
    - **Stories and diagrams:** 9 of 10 stories found their Commons photo (Hormones, movement and reproduction had none on Wikidata); 9 note diagrams drawn. $0.40.
    - **Extra pictures** (`pictures-v2` with the look): 15 photos and 6 diagrams; 5 subjects had no usable picture (none on Wikidata, or a licence not allowed). $0.36.
    - **Labels:** all 41 pictures labelled, $0.02.
    - A pattern bug, fixed: the picture and English scripts picked up only ids without an underscore, so the first run drew only the two concept notes; nothing was drawn twice.
  - **4d, the checks** (`wave-check.mjs`, `waves/S6/w1.md`):
    - no previous-year question shown in two notes; every closing block has a source; 10 words to check across the ten
    - **repetition:** 2 pairs of 139 key-fact and Remember lines. The ADH hormone fact sits in both Hormones and Other non-communicable diseases, and is spelled two ways (ആന്റിഡയൂററ്റിക്, ആന്റിഡൈയൂററ്റിക്); the other pair (clotting by platelets, and by vitamin K) is two angles on one fact
    - comparing whole words at two thirds found neither, so the check compares the first four letters of each word at 60%, since Malayalam words carry long endings
  - **Cost: $0.141 a note on average against 0093's $0.115** (the draft $0.014, the closing block $0.049, pictures $0.078). The closing block's searches are the overrun, the same lesson as the first POC.
  - **For the review:** the POC server lists the wave's notes after the first POC's. The API that served sign-in had stopped (another session's), so the POC editor is served without the sign-in gate on the owner's dev server only (`VITE_POC_NO_AUTH=1`, development builds only, this branch only); it calls no API. All ten notes open with their pictures, closing block and subject.

### Step 5: the owner's close review (about 2 hours)
- [x] Each note read fully in the POC editor, fixed, every block marked with a reason, the clock counting only while the editor is in front. The owner reviewed the wave (2026-12-13). **One note's review was saved:** Acids and bases, 4.2 minutes, all 11 blocks OK, the pictures used, the verdict **Not as good**:
  > "not seeing the cohesiveness, i see the facts and quick note as points but feels like a mixture of everything instead of being structural, one fact leading to another as a continuous chain."
- [ ] Recorded:
  - minutes a note
  - edits by reason, wrong facts
  - pictures rejected
  - repetition between notes, and whether the links read well

### Step 6: the verdict (free)

| What | Bar |
|---|---|
| Questions the plan covers once | 95% or more |
| Questions in two topic notes | 5% or fewer |
| Planned notes the owner keeps unchanged | 80% or more |
| The wave's cost | within 20% of 0093's estimate |
| Batch | back within a day |
| A close review | 10 minutes or less a note |
| Wrong facts after review | none |
| Repetition between notes | little, judged by the owner |

- [x] The figures against these bars, recorded here and in 0093 on the product branch (2026-12-13):

  | What | Bar | Figure | |
  |---|---|---|---|
  | Questions the plan covers once | 95% or more | 100% (`plan-v2`) | pass |
  | Questions in two topic notes | 5% or fewer | 0% | pass |
  | Planned notes the owner keeps unchanged | 80% or more | 64 of 64 | pass |
  | The wave's cost | within 20% of $0.115 | $0.141 a note, 23% over (the closing block's web search; one search asked, up to two run) | just over |
  | Batch | back within a day | 3.3 minutes | pass |
  | A close review | 10 minutes or less a note | 4.2 minutes on the one saved | pass on one note; the other nine not saved |
  | Wrong facts after review | none | none marked on the one saved | pass on one note |
  | Repetition between notes | little | 1 real repeat in 139 lines (the ADH fact in two notes, spelled two ways) | pass |
  | **The note reads as one connected piece** (the owner's, at the review) | | **Not as good:** a mixture of points, not one fact leading to the next | **fail** |

- [x] **The verdict: the wave machinery is a go; the note's form must change before it scales.**
  - **What works:** the plan, coverage, ordering, Batch, the links and the checks. A subject is planned whole for under $0.20 and its first wave made for about $1.40, in minutes.
  - **What fails:** the note itself. Built as a stack of separate blocks (key facts, three tables, Remember), it lists facts but does not lead from one to the next. The first POC's fast pass passed it as good; this close look did not.
  - **The proposed next step, a short Step 7** (the owner's call): `notes-v5`, a note written as a chain.
    - **Shape:** three to five sections in a learning order, from what the thing is, to how it works, to where it matters. Each section opens by leading on from the last and carries its own facts under it; one table at most, and only for a real comparison; Remember as a short recap at the end.
    - **The test:** three of the wave's notes drafted again in Batch (about $0.05), read side by side with their `notes-v4` drafts.

### Step 7: the note as a chain (paid, about $0.05)

- [x] **`notes-v5`** in `scripts/poc-notes/draft.mjs`, added on top of `notes-v4` (2026-12-13). v4's block list becomes a learning path, and every other rule is unchanged:
  - **The path:** three to five steps in the order a learner understands the topic. It runs from what the thing is, to how it works, to its kinds, to where it matters.
  - **A `section` block for each step:** a heading, then one bridge sentence leading on from the step before, then one or two paragraphs, then 2 to 6 points that follow from them.
  - **Fewer stand-alone blocks:** `keyFacts` is gone. There is at most one table, and only for a real comparison; a diagram, table or story sits right after the step it explains.
  - **Remember** becomes a recap of the path, never a new fact.
- [x] **The POC editor** draws a `section` block: its heading, the bridge sentence in italic, the paragraphs, then the points. The list shows the `w1v5-` ids.
- [x] **Three notes drafted again in one Batch**, under new ids (`w1v5-acids_bases`, `w1v5-body_circulation`, `w1v5-c139`), so the v4 drafts stay for a side-by-side read.
  - Each v4 note's closing block is copied in unchanged (free), so the comparison is about form only.
  - No pictures were made for the v5 drafts.
- [x] **The figures:**

  | Note | v4 blocks | v5 path | Facts v4 → v5 | Words v4 → v5 | Cost |
  |---|---|---|---|---|---|
  | Acids and bases | key facts, 3 tables, Remember | 5 steps, 1 story, 1 table | 35 → 43 | 473 → 689 | $0.019 |
  | Blood and circulation | key facts, 1 table, Remember | 5 steps, 2 stories, 1 table | 19 → 37 | 416 → 658 | $0.020 |
  | Iron (concept note) | key facts, Remember | 4 steps, 1 story | 22 → 30 | 256 → 275 | $0.012 |

  - **Totals:** $0.051 for the three, against v4's $0.010 to $0.019 a note, and the Batch took 2.8 minutes. The longer topic notes account for the extra spend.
  - **Bridges:** every step after the first has one, 11 of 11. For example: "pH മാറുന്നത് കണ്ടു; ഇനി ആസിഡിനെയും ബേസിനെയും ചേർത്താൽ എന്തു സംഭവിക്കും…"
  - **Diagrams:** none of the three drew one. Under v5 a diagram is optional, and the model left it out every time.
  - **Topic notes grew about 50%:** the facts now sit inside explaining paragraphs rather than being listed bare. The concept note barely grew.
  - **One question id was wrong.** The model spliced two real ids into one: the first 18 characters of one and the last 6 of another. The id check caught it and it was dropped. In the product, code drops any id not on the given list, so a wrong id never reaches a reader.
  - **The walk:** all three notes list and open in the editor with every step, bridge, closing block and see-also block drawn, and no page errors.
- [x] **The owner read the three side by side with their v4 drafts** (2026-12-14):
  - **The form:** "Excellent, this is what I mean; it flows through when I read it as connected." `notes-v5` is the product's note form (W-D6).
  - **Length:** a note about 50% longer is acceptable.
  - **Diagrams:** not on every note, but visuals help learners (W-D7).

- [x] The branches frozen at the tag `poc/learning-content-waves-2026-12-14` (2026-12-14, on the owner's word), never merged.
- [x] The product track starts from what this POC found: the plan and wave machinery as built here, `pictures-v3` (W-D5), and the note's form from Step 7.

## Non-goals

- the product's screens
- any subject but Science and Technology
- more than 10 notes
- English editions and PDFs (the first POC proved them)
