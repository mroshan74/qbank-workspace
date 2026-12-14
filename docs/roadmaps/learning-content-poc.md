# Learning content POC: can the engine write revision notes worth selling?

**Status: complete 2026-12-13. The verdict, decision 0093, is **go**, accepted by the owner; the branches are frozen at the tag `poc/learning-content-2026-12-13`, never merged. The product track is written as its own roadmaps. Earlier, POC 5 (PDFs, phone and print) committed 2026-12-13: English editions, 32 PDFs on two engines, extraction, the GPT test (21 of 24 pass, every failure a question the note cannot answer; neither engine keeps Malayalam in typed order in its text layer), and Q6 passed on the owner's word ("all looks good"). Earlier, POC 4 (the owner's review) committed 2026-12-13: the editor records reasons, a verdict and a focused clock; the owner's first pass on 2026-12-13 (7 of 8 notes as good as the sample, 64 of 64 blocks OK) and their notes taken as D18 to D20 (everyday Malayalam with words to check, a labelled number under every picture, a closing block only when it ties to a fact in the note); the second look at the seven new closing blocks and the words to check is left open. Earlier, POC 3 (the note editor) done and committed 2026-12-13, with the owner's rounds D12 to D17: `/poc/notes` in `qbank-admin`, every item opening in a Word-style page editor over a local POC server, walked 15 of 15. Next: POC 4, the owner's review. Earlier, POC 2b (the owner's changes D7 to D11) done and committed 2026-12-13: the nine items redrafted on `notes-v3` and `ca-v2` with an AI diagram a note, $1.41; POC 2 and 2b together $3.01. Earlier, POC 2 (drafting and pictures) done 2026-12-13: 9 drafts and 25 pictures for $1.60. Earlier, POC 1 (the first design) complete 2026-12-13: the owner took the recommended picks, moved every page's header to English, dropped the footer note, and left the current affairs presentation for later (swipe cards). The artboard: https://claude.ai/artifact/6XxPobPzd3W88gw1erUBjc. Earlier, POC 0 (brief and bars) complete 2026-12-12: the owner accepted the go bars (the Vocabspedia sample is the expected outcome, not a replica) and widened the topics to well-covered, middle and least-covered areas, so accuracy can be compared by coverage.** The branches `poc/learning-content` are cut in this root repo (from `main` `115c013`), `qbank-api` (from `master` `bffe558`) and `qbank-admin` (from `master` `19938bce`), as git worktrees under this root's ignored `scratchpads/learning-content-poc/`, because the main folders hold another session's uncommitted work. 

**Owner repos:**
- This root repo: this file, its two companions in [learning-content-poc/](learning-content-poc/), and `CLAUDE.md`.
- `qbank-api`: the POC scripts (`scripts/poc-notes/`), their output (`work/poc-notes/`, ignored), and a POC-only static route for the pictures (POC 2 and 3); decision 0093 (POC 6; 0092 went to same-question links on its own branch).
- `qbank-admin`: the POC page `/poc/notes` (POC 3) and the PDF renders (POC 5).
- `qbank-deploy`, `qbank-learner`, `qbank-writer`, `qbank-homepage`: nothing.

> **One phase at a time.** Do the **one** POC phase asked for, tick its boxes, update the status header, report, and **stop**. Do not start the next phase unless told to. Tick a box only when the work is done **and** this file is updated in the same change. Commit only on the owner's yes. **Paid model and image calls run only on the owner's yes.** Nothing is pushed.
>
> **The POC is built on the branch `poc/learning-content` in every repo it touches, and that branch is never merged.** When the verdict is in, the branch is frozen at the tag `poc/learning-content-<date>` and a product roadmap is written on a go, porting from the tag what the POC proved (the pattern of the PDF import POC).

## Context

The owner (2026-12-12) wants to know whether **model-written, human-reviewed learning content** can be a core part of QFoundry:

- **Revision notes** in the format of the "Quick Revision Notes: Chemistry" samples (Malayalam and English editions): a unit of topics, each with an *In simple words* box, a strip of coloured diagrams, *Key facts* and *Remember* bullets, comparison tables, *A true story* about a person or event with a picture, *Recent development*, previous-year questions with their paper codes, practice questions, and an answer key per unit.
- **Concept notes**: the same format, scoped to one concept.
- **Daily current affairs cards**: number, question, answer, two points, a picture (the format of the True Turn sample of 10 December 2026).

Each piece is built from what the bank already knows (concepts, facts from accepted explanations, previous-year questions), is simple to read on a **phone**, **prints** well on A4, and exports as a **PDF a GPT can read on upload**. The samples fail that last test: their Malayalam text layer extracts garbled ("പ ോല ും"), and the publisher's address repeats inside the text on every page.

The POC answers the question with figures, cheaply, before anything is built for production.

## Decisions taken up front

The owner, 2026-12-12. Do not reopen these without the owner.

| # | Decision |
|---|---|
| P1 | **Scope.** Six Chemistry topics from the sample's syllabus, sampled by how well the bank covers them (the owner, 2026-12-12), so accuracy can be compared between well-covered and thin areas: **well covered** gas laws, pH, alloys; **middle** allotropy; **least covered** aqua regia, salts. The sample shows the expected outcome (format, depth, tone), not a replica to copy. Two concept notes (iron, Ernest Rutherford). The eight current affairs cards of 10 December 2026, drafted from pasted text. |
| P2 | **One structured document.** A note is `note-blocks` JSON (units, topics, blocks), Malayalam and English in every text field, returned by the model through structured output. Draft schema: [learning-content-poc/note-blocks-v0.md](learning-content-poc/note-blocks-v0.md). |
| P3 | **Figures from data.** Counts, previous-year questions, paper codes and years are read from the bank. The model writes prose only and never quotes a question or states a count. |
| P4 | **Diagrams as templates by default.** Four React and SVG templates (comparison cards, process steps, scale bar, ranked bars), filled by JSON, labels as real text. AI images are tested against them on three diagrams (Q10). |
| P5 | **Pictures.** Commons (via Wikidata) for real people, places and events, shown by their Commons URL with the credit, local POC only. AI illustrations (gpt-image, the current model, two quality levels) for symbolic pictures only, one style prompt per topic, never a real person or real event (checked against the topic's named people), always labelled **Illustration** (IT Rules on synthetic content, 2026). Files under `qbank-api/work/poc-notes/images/`. |
| P6 | **A first design in the POC, refinement later.** One artboard on the design canvas in the Crucible identity (the samples are other publishers' branded work and only show the format), one approval round. |
| P7 | **PDFs on the owner's PC**: Chromium (Playwright, already in the admin) and `@react-pdf` (already in both apps), measured against each other. Since D5 makes the editor's A4 canvas the page itself, Chromium printing that same HTML would export exactly what was reviewed; `@react-pdf` needs a second renderer (as the paper editor keeps in `components/pdf/`), which can drift. POC 5 weighs that alongside the measurements. |
| P8 | **Throwaway code.** POC scripts in `qbank-api/scripts/poc-notes/`, output in `qbank-api/work/poc-notes/` (ignored), one POC page `/poc/notes` in the admin (superadmin only). Nothing joins a production module. |
| P9 | **Deferred to the product track: upload and storage only** (the DNS move to Cloudflare, R2, staff image upload). Delivery (learner app, Telegram, consumer routes) is a separate roadmap. |

## Go bars (proposed; the owner confirms or changes them in POC 0)

| # | Question | Measured by | Proposed go bar |
|---|---|---|---|
| Q1 | Is the content good? | The owner rates each topic against the outcome the Vocabspedia sample shows (format, depth, tone; not a replica); each block marked OK, Edited or Wrong; figures reported separately for well-covered and least-covered topics | As good as that outcome on 5 of 6 topics; ≥ 90% of blocks OK or lightly edited; **no wrong fact left after review** |
| Q2 | Is it right? | Facts checked in review; counts and questions compared with the bank | Zero wrong counts or questions; factual errors per topic counted |
| Q3 | Does the bank have the material? | Concepts, accepted facts and previous-year questions per topic | Enough for the well-covered topics without padding; what a thin topic does to accuracy recorded (measured below) |
| Q4 | Can a person review it fast? | Minutes per topic in the POC editor | ≤ 10 minutes a topic |
| Q5 | What does the text cost? | Tokens and web search per topic, note and card; the on-demand English edition counted apart (D6) | ≤ ₹10 a topic in Malayalam (about $0.12) |
| Q6 | Phone, print and design? | A phone check; a black-and-white A4 print; the owner's view of the first design | Reads cleanly on both; the design is worth refining rather than restarting |
| Q7 | Can a GPT read the PDF? | Text extraction (pdf.js, pdftotext) against the source; a GPT upload with the 10 questions per topic in [learning-content-poc/gpt-test-questions.md](learning-content-poc/gpt-test-questions.md) | ≥ 99% of Malayalam characters extract correctly on at least one engine; 10 of 10 answered where the note holds the answer |
| Q8 | Are real pictures findable? | Commons lookups for each person, place and event | A licensed, relevant picture for ≥ 80% of story blocks |
| Q9 | Are AI illustrations usable, and at what price? | Each picture marked Use, Regenerate or Reject; cost per picture and per topic; two quality levels | ≥ 70% usable on the first or second try; ≤ ₹5 a picture |
| Q10 | Templates or AI for diagrams? | Three diagrams made both ways, compared for clarity, label accuracy and Malayalam text | A recorded verdict on which carries diagrams |

## POC 0 findings: bank coverage (Q3)

Counted read-only on the local stack's database (`qbank`, bundle v2) on 2026-12-12. Previous-year questions are `source.type: exam_paper` with no `origin`, all in the System organization.

**Chemistry (`S6T2`) holds 456 previous-year questions, 2021 to 2025**, 85 to 95% of them with concepts and an explanation:

| Subtopic | Questions | With concepts | With explanation |
|---|---|---|---|
| S6T2ST11 Atomic structure, isotopes, electronic configuration | 68 | 47 | 62 |
| S6T2ST1 Periodic table and elements | 62 | 52 | 59 |
| S6T2ST2 Acids and bases | 60 | 48 | 56 |
| S6T2ST10 Everyday chemistry | 48 | 45 | 44 |
| S6T2ST13 Ores, minerals, metallurgy | 48 | 44 | 46 |
| S6T2ST15 Mole concept, gas laws, physical chemistry | 40 | 37 | 39 |
| S6T2ST4 Metals | 32 | 29 | 32 |
| S6T2ST9 Water, air and gases | 19 | 15 | 18 |
| S6T2ST6 Carbon and its compounds | 17 | 15 | 17 |
| S6T2ST14 Solutions, mixtures, separation | 15 | 14 | 14 |
| S6T2ST7 Chemical reactions | 15 | 13 | 14 |
| S6T2ST12 Chemical bonding | 12 | 8 | 10 |
| S6T2ST5 Non-metals | 11 | 11 | 10 |
| S6T2ST3 Salts | 6 | 6 | 6 |
| others | 3 | 1 | 2 |

**The six POC topics**, by keyword across every subject (Malayalam and English; the counts include some noise, POC 2 gathers by concept and subtopic instead):

| Topic | Questions | With explanation | With concepts | Years | Main subtopic |
|---|---|---|---|---|---|
| Aqua regia | **2** | 2 | 1 | 2022, 2024 | S6T2ST2 (concept `aqua-regia`, 5 questions) |
| Gas laws | 31 | 28 | 29 | 2021 to 2025 | S6T2ST15 (12) |
| pH | 34 | 28 | 17 | 2021 to 2026 | S6T2ST2 (23) |
| Allotropy | 17 | 14 | 14 | 2021 to 2024 | S6T2ST6 (8) |
| Alloys | 34 | 32 | 30 | 2021 to 2024 | S6T2ST4 (8), the rest across subjects |
| Salts | 6 | 6 | 6 | 2022 to 2024 | S6T2ST3 (by subtopic; the least-covered Chemistry subtopic with a sample section) |

**Concept notes:** `iron` (36 questions, 20 in Chemistry, **confirmed**) and `ernest-rutherford` (15 questions, a person, which tests the Commons picture path).

**What this tells the POC:**
- The bank is rich for gas laws, pH and alloys, middling for allotropy, and **thin for aqua regia (2 questions) and salts (6)**. The two thin topics are kept on purpose: they show how accurate a note is when it leans on facts and the model rather than on many questions. A thin topic is itself a finding for Q3.
- **The bank has only 100 questions from 2026**, so a note's previous-year block draws on 2021 to 2025, not the sample's 2026 papers. The sample's *2026 questions* heading becomes *Asked in PSC exams* with the years shown.
- **Almost every concept is unreviewed** (34 of 23,505 confirmed). The POC uses them as they are and counts what review has to fix; a product track would review a topic's concepts before a note is drafted.
- Accepted explanations are plentiful (12,947), so *Key facts* can be grounded in reviewed facts.

## Test set

- **Topics:** the six above, gathered by subtopic and concept in POC 2, grouped well covered (gas laws, pH, alloys), middle (allotropy) and least covered (aqua regia, salts).
- **Concept notes:** `iron`, `ernest-rutherford`.
- **Current affairs:** the eight cards of 10 December 2026, from the pasted text of the owner's sample.
- **GPT test:** 10 questions per topic, asked of each PDF in each language: [learning-content-poc/gpt-test-questions.md](learning-content-poc/gpt-test-questions.md).
- **Q10 diagrams**, each made as an SVG template and as an AI image:
  1. Aqua regia dissolving gold, in two steps (process steps).
  2. The pH scale from 0 to 14 with everyday markers (scale bar).
  3. The reactivity series with hydrogen's place (ranked bars).

## POC phases

### POC 0: brief and bars
- [x] This file, the draft schema ([note-blocks-v0.md](learning-content-poc/note-blocks-v0.md)), the test set with bank coverage (counted above), the GPT test questions ([gpt-test-questions.md](learning-content-poc/gpt-test-questions.md)) and the three Q10 diagrams. The branches cut. (2026-12-12)
- [x] The owner confirmed the go bars (Q1 to Q10), the sample read as the expected outcome rather than a replica, and the topics widened to well-covered, middle and least-covered areas, salts added (2026-12-12).
- **Exit:** the brief is approved. **Done 2026-12-12.**

### POC 1: first design (one round)
- [x] An artboard on the design canvas: a topic page in Phone and A4, in Malayalam and English; every block kind; the four diagram templates; a figure with its credit and one with the Illustration label; the current affairs card; the editor beside its preview. Two options where there is a real choice, with a recommendation. **Built 2026-12-12:** https://claude.ai/artifact/6XxPobPzd3W88gw1erUBjc, ten boards in the Crucible identity (Ink text, indigo, Molten only for answers and the acid side; Inter, Manjari for Malayalam notes, Mandaram for previous-year questions), on the pH topic with real bank questions (027/2024, 048/2023, 013/2024, 018/2023) and a real Commons portrait of S. P. L. Sørensen found through Wikidata (Q319325, public domain). The copy is placeholder for the design.
  - **Choices put to the owner**, each with a recommendation (outcome below): the current affairs card as **A, the day as a list** (one A4, one share picture) or B, one card a screen; Malayalam note type **A, Manjari** or B, Mandaram everywhere; the simple-words box **A, tinted with a small label** or B, outlined with an Ink strip; diagram colour **A, indigo and Molten by lightness** (prints as four greys) or B, a pastel per card.
  - **Found while drawing:** the Commons chain (name, Wikidata, P18, licence) works with no model call (an early sign for Q8); the bank links current affairs to past questions (Human Rights Day 184/2023 and 056/2025; Vyloppilly, 9 questions; IFFK 076/2022, 136/2021), so "PSC asked this before" is a line no daily sheet carries; most pH questions are Malayalam-medium, so the English edition shows a Malayalam question marked "Malayalam paper" (a product question for the verdict).
- [x] **The owner's picks (2026-12-13):**
  - **D1 Type, box, colour:** the recommended picks. Manjari for Malayalam note text (Mandaram stays for previous-year questions); the simple-words box tinted with a small label; diagrams in indigo and Molten told apart by lightness.
  - **D2 Header in English** on both editions: the top bar, the unit line and the A4 running header. Section headings and the note's own text stay in the note's language.
  - **D3 No footer note** on any page (the "questions from the bank, checked by an expert" line was verbose); the A4 footer keeps only the page number.
  - **D5 The editor edits the page itself** (the owner, 2026-12-13), in the question paper editor's shape rather than a form beside a preview: the Word look, a title bar and one ribbon (File, Review, Insert, View, Fonts), Layers on the left (unit, topics, blocks; drag to reorder), the note on A4 pages on the canvas, typed in place with the dashed hover outline and a mini toolbar (bold, maths, chemistry, Revert), Properties on the right (the review mark, the model's draft with its changes, Revert to draft, the prompt used; a picture's Use, Another, Reject; a diagram's data), and a status bar with the review tally. It stays structured underneath: the same `note-blocks` document, text edited in place, layout never dragged. Previous-year questions, the counts and the answer key show on the page but stay locked, as question text is on the paper editor's canvas. Phone is a View, not where editing happens. The board was redrawn the same day.
  - **D6 Malayalam first, English on demand** (the owner, 2026-12-13). A note is drafted in Malayalam only; its English edition is made by a separate step when someone asks for it (a translate stage over the reviewed Malayalam, so figures, questions and pictures carry over unchanged), never drafted alongside by default. The schema's English fields are optional; the editor's View shows **Make English** where there is none. In the POC, English is made on demand for the GPT test and the English PDFs (POC 5), its cost logged apart from the Malayalam draft's.
  - **D4 Current affairs presentation decided later.** The direction: **swipe cards, as in a dating app**, so a day's cards feel like a game. POC 2 still drafts the eight cards' content (the card structure is unchanged); POC 3 shows them plainly for review; the swipe design is its own design round, in this POC or the product track, at the owner's word.
- **Exit:** the owner picks or approves; refinement noted for the product track. **Done 2026-12-13.**

### POC 2: drafting and pictures (paid, on the owner's yes, given 2026-12-13)
- [x] `scripts/poc-notes/gather.mjs` (no cost): each item's previous-year questions (System originals, up to 25 to the model, all counted), paper codes, years, concepts and the facts of accepted explanations, from the stack's database into `work/poc-notes/input/`. Counted inside Chemistry: gas laws 41 questions, pH 23, alloys 11, allotropy 11, aqua regia 2, salts 6; iron 36 and Rutherford 15 across subjects.
- [x] `scripts/poc-notes/draft.mjs`: one structured-output call per item on GPT-6.1 Terra (reasoning medium), Malayalam only (D6), web search on the explanations' allowed sites, the prompt versioned (`notes-v1`, then `notes-v2`; `ca-v1` for the cards), every `pyq` id checked against the bank's list, web search's inline links stripped from the text (the sources are kept apart). Also the two concept notes and the eight cards of 10 December from a pasted list of the day's items.
- [x] `scripts/poc-notes/pictures.mjs`: Commons through English Wikipedia, Wikidata (P18, else the page image) and the Commons licence (allowed: public domain, CC0, CC BY, CC BY-SA), the credit kept; illustrations on `gpt-image-2.6-flare` at low and medium quality after the real-person check (Wikidata "human"), one style for all (indigo, lilac, one Molten accent, no text, no people); the Q10 diagrams as AI images, plus the pH scale with Malayalam labels.
- **Exit:** done. Drafts in `work/poc-notes/drafts/`, pictures in `work/poc-notes/images/` with `work/poc-notes/pictures.json`.

**POC 2 figures (2026-12-13)**

| Item | Coverage | Cost | Seconds | Web searches | Blocks |
|---|---|---|---|---|---|
| pH (notes-v1) | well | $0.022 | 32 | 0 | 7 kinds, no story, no recent |
| pH (notes-v2) | well | $0.092 | 59 | 2 | all 9 kinds |
| Gas laws | well | $0.055 | 58 | 1 | all 9 |
| Alloys | well | $0.051 | 54 | 1 | all 9 |
| Allotropy | middle | **$0.137** | 59 | 4 | all 9 |
| Aqua regia | least | $0.105 | 41 | 3 | 8 (no recent found) |
| Salts | least | $0.107 | 56 | 3 | all 9 |
| Concept: iron | concept | $0.113 | 56 | 3 | all 9 |
| Concept: Rutherford | concept | $0.053 | 49 | 1 | all 9 |
| 10 December cards (8) | | $0.340 | 76 | 10 | 8 cards, 1 not verified |
| Pictures: 11 Commons, 5 illustrations × 2, 4 diagrams | | $0.522 | about 6 a picture | | |
| **In all** | | **$1.60** | | | |

- **Q5 (text cost):** a topic costs $0.05 to $0.14 on `notes-v2` (₹4 to ₹12); without web search about $0.05. Six of seven notes are under the ₹10 bar; allotropy, with four searches, is over. A cap of one or two searches a note would hold every note under it. The cards: $0.34 for eight, about $0.04 a card, with ten searches.
- **Q8 (Commons):** **11 of 11** found a licensed picture with its credit (public domain 7, CC BY-SA 3, CC BY 1), Pavan Kapoor and B. S. Saroja among them, with no model call.
- **Q9 (illustrations, cost):** $0.025 at low, $0.044 at medium (₹2.1 and ₹3.7), about 6 seconds each; both under the ₹5 bar. Whether they are usable is the owner's call in POC 4; on a first look both qualities are on brand, with no text and no people.
- **Q10 (diagrams), a first look (decided by D8: AI diagrams used):** the AI drew all four with correct labels, the Malayalam ones (ആസിഡ്, നിർവീര്യം, ബേസ്, ആമാശയരസം) included, and correct chemistry (Au to Au³⁺, [AuCl₄]⁻, the reactivity order with H as the divider). Its weak points are precision (the "10" marker on the 11 cell) and that its text is pixels: not editable, not sharp in print, not read by a GPT from a PDF. The owner compares them with the templates in POC 4.
- **The owner's look at the POC 2 results (2026-12-13), decisions D7 to D11:**
  - **D7 Illustrations on demand.** The automatic ones were out of touch with their content. The model no longer asks for illustrations; a reviewer makes one in the editor with **Make illustration** and a box to describe what is wanted (and Regenerate with a new description). Commons stays automatic for real people, places and events.
  - **D8 AI diagrams are used.** The diagrams drawn as AI images look good and give learners a visual hook. Each note's diagram is drawn as an AI image from a precise prompt the model writes with every label spelled out (in Malayalam for a Malayalam note), checked by the reviewer for labels and positions, with Regenerate. Its facts stay in the caption and alt text, so the PDF stays readable by a GPT and screen readers. The SVG templates stay as the fallback.
  - **D9 Familiar Malayalam only.** No invented words or phrases: only the words Malayalam-medium learners know from the SCERT textbooks, PSC papers and newspapers; where no familiar word exists, the English term as students say it. A free check flags every Malayalam word the bank's own text has never used, for the reviewer.
  - **D10 No practice questions.** The block is gone from the notes, the schema and the design; the previous-year questions stay.
  - **D11 Credits at the end.** A small marker on each picture (its number and "Wikimedia Commons") and the full credits (author, licence, link) in a **Picture credits** list at the end of the note and the PDF. The CC licences ask for credit "in a manner reasonable to the medium"; a credits list at the back is the accepted book practice, and the marker keeps each picture traceable.

- **Findings for the verdict:**
  - **notes-v1 was accurate but thin**, and used general Malayalam words for science terms (നിഷ്പക്ഷം for neutral, സാന്ദ്രത, which is density, for concentration). `notes-v2` asks for standard textbook values, the Kerala SCERT terms the bank uses (ഗാഢത, നിർവീര്യം), a story where a discoverer fits and one search for a recent development; the pH note came back with all of them.
  - **A least-covered topic stays shallow:** aqua regia (2 questions) is accurate but leaves out the mechanism (oxidation to Au³⁺, [AuCl₄]⁻, HAuCl₄) that the sample covers and the 2026 papers asked. The note follows the depth of the bank's questions; a later prompt can ask for the syllabus depth.
  - **A near-leak of a question:** one pH fact restates a bank question's numbers (018/2023: 2 : 1, pKa 4.75, 5.05). Review has to catch it; a check against the given questions' numbers could flag it.
  - **The model flags bad answer keys:** both pH drafts noted that a bank question's key looks wrong (`6838468facb0039292ee0238`: fast breathing raises blood pH) and left it out. A side benefit for the bank's quality.
  - **Checking the news against sources corrects the pasted sheet:** the Knowledge Valley bill gives Kerala students **25%**, not the sheet's 45% (PRS India's copy of the bill); Pavan Kapoor takes office on 30 December; the "first dubbed film" claim for Jeevithanouka was left out unconfirmed; the Vyloppilly award card is marked **not verified** ("do not publish as a verified quiz card"). Sources: PRS India, the Kerala government's press releases, All India Radio news, Wikipedia.

### POC 2b: the owner's changes (D7 to D10), redrafted on `notes-v3` (paid, a small run)
- [x] `notes-v3` and `ca-v2`: no practice block, no illustration requests, a diagram image prompt with every label, the familiar-words rule; the bank's Malayalam vocabulary gathered (`scripts/poc-notes/vocab.mjs`: 92,220 distinct words over 15,044 questions and the accepted explanations) and every unseen word flagged, allowing for suffixes; the drafts redone and their diagrams drawn as AI images; illustrations made only on demand (`pictures.mjs --illustrate <id> --describe "..."`, the real-person check first); the results page (`scripts/poc-notes/report.mjs`, `work/poc-notes/report.html`) rebuilt with a small marker on each picture and Picture credits at the end. (2026-12-13)
  - **Cost:** text $1.05 for the nine (a note $0.05 to $0.13, the cards $0.31), pictures $0.36 (eight AI diagrams at $0.044, Commons free). Alloys ($0.134, four searches) is over the ₹10 bar, so a cap on searches is still due.
  - **Content:** every note has all eight block kinds and no practice block. Aqua regia now carries the mechanism (HNO₃ oxidises gold, Cl⁻ forms [AuCl₄]⁻), the depth gap of v2 closed.
  - **Diagrams (D8):** all eight drawn with correct Malayalam labels, among them gas laws (two cylinders, 1 atm 2 L to 2 atm 1 L), allotropy (diamond's network beside graphite's layers) and salts (NaCl, NH₄Cl, Na₂CO₃ beakers with their pH).
  - **Unseen words (D9):** 5 to 13 a note. Most are ordinary words with suffixes the bank never used; the real catches are the reviewer's: തുരുമ്പിപ്പിക്കുന്ന ("rusting") for corrosive, coined ടെട്രാഓക്സിജൻ and ബന്ധനോർജം, and the film's name spelled two ways across runs (ഫിയോഡ്, ഫ്യോർഡ്). As a hint for the reviewer it earns its place; as a gate it would be too noisy.
- [x] The design canvas brought in line: no practice block, credits at the end (a marker on the picture, Picture credits on the last page), Make illustration with a description and Regenerate, the AI pH diagram on the phone and A4 pages, the templates described as the fallback. (2026-12-13)

### POC 3: the note editor (`qbank-admin`), built to the POC 1 design (D5)
- [x] `/poc/notes/:item`: a full-screen page editor in the question paper editor's shape, reusing its pieces where they fit (`pages/question-paper-editor/word-theme.css`, the ribbon's `RibbonGroup`, `sections/LayersPanel.jsx` and `components/TreeRow.jsx`, the `components/inspectors/` shell, `sections/StatusBar.jsx`, `components/InlineText.jsx`, with TipTap inline for bold and `mathInline`). The canvas draws the note on A4 pages (the diagram templates, KaTeX `mhchem`, Commons pictures with credits, illustrations with their label), editable in place; bank blocks locked. View: A4 | Phone, Malayalam | English. Properties: OK / Edited / Wrong (Edited set on the first keystroke), the model's draft with its changes, Revert to draft, the prompt used; per picture Use / Another / Reject (a new AI picture only on the owner's yes, through the script). The status bar keeps the review time and the tally. Saves the reviewed JSON. A thin twin of the paper editor for the POC, not a fork of it: nothing in `question-paper-editor/` changes. (2026-12-13)
  - **Built:** `qbank-admin/src/pages/poc-notes/`: the list at `/poc/notes` and the editor at `/poc/notes/:item`, superadmin only, outside the app's layout like the paper editor, in its Word look (`useWordTheme`). The editor has:
    - a title bar
    - a ribbon: File (Save), Review (OK, Edited, Wrong, Revert), Insert (Illustration), View (A4, Phone)
    - Layers, with a dot a mark
    - the page in the middle
    - Properties: the block's source, the review mark, what changed against the model's draft, Revert to draft, the words the bank never uses, Use or Reject for a Commons picture or AI diagram, the prompt and model
    - a status bar with the tally and the review clock

    Text is typed in place (`contentEditable`, bold kept as `**`); a field's first real change marks its block Edited; the bank's questions are locked; unseen words (D9) are underlined on the page; credits are numbered at the end (D11). It reads and saves through a local POC server, `qbank-api/scripts/poc-notes/serve.mjs` on port 5099: the drafts, the bank questions, the pictures, `work/poc-notes/reviewed/<id>.json`, and `POST /items/:id/illustrate`, which runs `pictures.mjs --illustrate`. The dev server runs on 5199 (`VITE_BACKEND_URL=" "`), with a POC-only `/api` proxy (`POC_STACK_PROXY`) for sign-in.
  - **Differs from the plan, on purpose:**
    - The page draws the AI diagrams (D8), so the SVG templates appear only as a data fallback, and KaTeX `mhchem` was not needed (the drafts write formulas in Unicode, H₂SO₄).
    - Plain `contentEditable` replaces TipTap, as the notes carry only bold.
    - A picture gets Use or Reject. A new picture comes from Insert › Illustration with a description (D7), not from Another.
    - Make English and Export PDF are on the ribbon but greyed until POC 5 (D6).
  - **Checked:** a Playwright walk as the superadmin, 15 of 15:
    - the list shows all nine items, and each opens
    - pictures load
    - typing marks the block Edited and shows the change; Revert puts the draft back
    - Save writes the review
    - the Phone view and the eight cards
    - no page errors

    Illustrate was checked without spending: a description naming Robert Boyle is refused by the real-person check before any call. The walk's test review was removed, so POC 4 starts clean.
  - **The owner's notes on the built page (2026-12-13), done the same day:**
    - **D12 One Malayalam font throughout.** Manjari everywhere, the bank's previous-year questions included (they were in Mandaram, which D1 had kept for them). Every Latin-first font stack falls back to Manjari, so no Malayalam reaches the system font.
    - **D13 Pictures at a good size, never squeezed.** An AI diagram is drawn on a square canvas, often with wide empty bands. The POC server now cuts that white border when serving it (`/images/<file>?trim=1`, `@napi-rs/canvas`; the file on disk is unchanged), and the page shows the drawing at full column width, up to 560 px high on A4 and 420 on a phone. The pH scale went from 1024×1024 to 1024×561 and now fills A4's 682 px column. Commons pictures keep their own shape (no crop): up to 200 by 260 beside the text on A4, above it on a phone. On a card the picture sits beside the whole card on A4. An on-demand illustration shows up to 360 px wide.
    - **D14 Two-column lists line up.** Remember and the glossary are one grid each, so every row's left and right edges align. The left column is as wide as its longest entry, up to 30% of the page (40% on a phone).
    - Re-walked 15 of 15; every picture's shown size checked against its own ratio.
  - **The owner's second round (2026-12-13), done the same day:**
    - **D16 A larger Malayalam face and one type scale.** Manjari's Malayalam letters as their own face, `PocMl`, sized up 120% and limited to Malayalam (the way the admin's App-Malayalam face enlarges Mandaram); Latin text in Inter. One scale for every note (`note-editor/helpers/typeScale.js`): title 34, block heading 23, sub-heading 19, body 17, small 15.5, caption 13 on A4 (28, 20, 17.5, 16.5, 15, 12.5 on a phone). Every block opens with a heading at the same level; the story keeps a small kicker above its title. Measured: every block heading computes to 23px bold.
    - **D15 Several pictures a note, placed like an encyclopedia or a playbook.**
      - **The plan.** `scripts/poc-notes/plan-pictures.mjs` (prompt `pictures-v1`, GPT-6.1 Terra at low effort, no web search) plans 4 to 6 extra pictures a note from its text, without changing it. Each picture is a Commons photo by its exact English Wikipedia title (a scientist, a place, an apparatus, a substance, an everyday object), or at most two extra AI diagrams, never a subject already pictured, at most two a block, none in the previous-year questions.
      - **The pictures.** The Commons and image helpers moved to `scripts/poc-notes/picture-sources.mjs`, shared with `pictures.mjs`. A Commons fetch now takes only an image and tries once more after a pause, since one burst came back as an HTML error page.
      - **The layout.** The page varies it block by block (`note-editor/helpers/pictureLayout.js`, `components/Figures.jsx`): one photo beside flowing text, floated and alternating sides on A4 (on the right beside a list); one photo under a list or table with its caption beside it; two or more as a strip at one height; an extra diagram full width under its block. Each picture has Use or Reject in Properties, and credits are numbered in reading order.
      - **Cost:** $0.26 for the eight notes (planning $0.03, five diagrams $0.22). It found 29 Commons photos and 5 diagrams. Six subjects had no usable picture (pH meter, Nichrome, Alnico and Iodised salt have none on Wikidata or the article; Niobium and GSLV are not under an allowed licence).
      - **For the review:** on salts, the copper sulfate photo is the white anhydrous powder while its caption speaks of the blue crystals with their water. A caption and picture that disagree is a check the reviewer makes.
    - Fixed while checking: Remember and the glossary had lost their grid (the body style's `display: block` overrode it), and Key facts had lost its bullets.
    - Re-walked 15 of 15. On gas laws, salts and the Rutherford concept note, every picture is shown at its own shape in A4 and on a phone, and both weights of the face load.
  - **The owner's third round (2026-12-13), done the same day:**
    - **D17 A picture only for what the text names, so the learner recalls the fact by the picture; never one for its own sake.**
      - **The plan, `pictures-v2`.** No quota; none is a fine answer; at most five a note. A picture must show a thing the block's text names and states a fact about. The model quotes the words that name it (`anchor_ml`), and the code drops any picture whose words are not in that block's text. `pictures-v1` and its plan are kept for the record (`extrasEarlier`).
      - **The page.** Those words are softly underlined in lilac, tying the mention to its picture, and Properties shows them for each picture.
      - **A look at every photo.** A Wikipedia article's lead picture is not always the thing the text names: the copper sulfate article shows the white anhydrous powder, while the text speaks of the blue crystals. So the model now looks at each fetched photo (low detail) and keeps it only if it shows what its caption says; `plan-pictures.mjs --check` re-checks a plan already made.
        - The check's first wording was too strict: it rejected the LPG cylinders because the liquid inside cannot be seen. It now judges only the thing and its visible form.
        - The laterite photo failed the first wording and passed the second, so a borderline picture is still the reviewer's call.
      - **Result:** pictures went from 34 extra under `pictures-v1` to 9 shown:
        - 5 Commons photos: aqua regia dissolving gold, a blast furnace, laterite, hematite ore, LPG cylinders
        - 4 diagrams: pH (litmus), gas laws (ideal against real gas), allotropy (carbon nanobuds), Rutherford (the nuclear model)
        - copper sulfate dropped by the look, and Alnico and Nichrome with no picture on Wikidata
      - Alloys and salts get no extra picture, which the rule allows.
      - **Cost:** $0.22 (planning $0.03, four diagrams $0.18, the looks $0.01).
    - **Malayalam 10% smaller to compare:** the face's size went from 120% to 108%. The type scale is unchanged.
    - Re-walked 15 of 15; all eight notes checked in A4 and on a phone, every picture at its own shape.
- **Exit:** every POC item opens, previews and can be reviewed. **Met.**

### POC 4: review (the owner)
- [x] The editor records what the bars need (2026-12-13, committed):
  - block marks, edits, picture marks and minutes, as in POC 3
  - **why** an Edited or Wrong block needed it: a fact, the Malayalam wording, too long or unclear, the picture, or other. A fact counts against Q2; the rest is a light edit for Q1.
  - **the note's verdict** against the sample's outcome (As good or better, or Not as good, with a line on why), from "This note overall" at the top of Layers (Q1)
  - **the review clock** counts only while the editor is in front and focused (Q4)
  - the list shows each item's minutes, marks and verdict
  - `qbank-api/scripts/poc-notes/review-figures.mjs` (free, reads files only) turns the saved reviews into `work/poc-notes/review-figures.md`: a row an item, and Q1, Q2, Q4, Q8 and Q9 against their bars, with well-covered, middle and least-covered topics apart
  - Walked 8 of 8 (a reason, a verdict, Save, reopen, the list, the figures read back) and the POC 3 walk 15 of 15; the test reviews removed.
- [x] The owner reviews the six topics, two concept notes and eight cards (the notes in a first pass on 2026-12-13, the cards opened but not marked; below):
  1. Start the editor: from the `qbank-api` worktree, `node --env-file=<qbank-api .env> scripts/poc-notes/serve.mjs`; from the `qbank-admin` worktree, `POC_STACK_PROXY=<an API with the stack's accounts> VITE_BACKEND_URL=" " pnpm exec vite --port 5199`.
  2. Open http://localhost:5199/poc/notes as the superadmin.
  3. For every block: read it, type to fix it, mark it OK, Edited or Wrong, and say what needed it. For every picture: Use or Reject. Then give the note's verdict and Save.
  4. Then `node scripts/poc-notes/review-figures.mjs`, and the figures go here.
- [x] **The owner's first pass (2026-12-13).** All nine items were saved, and `review-figures.mjs` read them (kept as `work/poc-notes/review-figures.round1.md`):

  | Bar | Figure |
  |---|---|
  | Q1 | 7 of 8 notes as good as the sample's outcome or better (gas laws left without a verdict). Every note block marked OK, 64 of 64, none edited. The 8 cards were opened but not marked. |
  | Q2 | No block marked Wrong or changed for a fact. |
  | Q4 | 0.4 to 1.1 minutes a note, 0.8 on average. The save times agree, so this was a fast first pass, not a measure of a close review. |
  | Q8 | 8 of 8 stories keep their Commons picture. |
  | Q9 | 12 of 12 AI pictures kept; no illustration made on demand. |

  The owner's notes are the findings that matter. They were taken as D18 to D20 the same day (committed):
  - **D18 "Words learners know" means words that exist in the Malayalam people speak and read, not the bank's vocabulary.** Nothing invented or imagined, and no filler. The rule is now one text (`scripts/poc-notes/rules.mjs`, `WORDS_RULE`).
    - The bank-based flag (D9's unseen words) is retired from the page. In its place, `scripts/poc-notes/revise.mjs` (`revise-v1`) asks GPT-6.1 Terra to list the words in each note that are invented, unnatural or filler, with an everyday suggestion. The code keeps only words that are really in the note (`work/poc-notes/checks/<id>.json`).
    - The editor underlines them and shows "Words to check" with the reason and the suggestion. The text is left for the reviewer to change.
    - It found 6 across the nine items, against 5 to 13 a note from the bank check:
      - a filler sentence in allotropy about what "the question bank gives"
      - "ഉപദേശീയ" wrongly joined in a card for Deputy National Security Adviser
      - two unnatural words in allotropy
      - a filler in a card that repeats its question
      - the salts analogy, which is debatable since an analogy is the point of that block
  - **D19 Under every picture, its number and what it is ("ചിത്രം 3 · ബ്ലാസ്റ്റ് ഫർണസ്").** The Commons credit is listed once, at the end. `scripts/poc-notes/label-pictures.mjs` (`labels-v1`) looks at each photo (low detail) and reads each diagram's prompt, writing a label of two to six words that names what the picture itself is (a person, an object, a substance, a place, a process). 30 pictures were labelled for $0.01, for example റോബർട്ട് ബോയിൽ, ഡൽഹിയിലെ ഇരുമ്പുതൂൺ, pH സ്കെയിൽ, പവൻ കപൂർ.
    - Every picture, photo or diagram, is numbered in reading order. Picture credits lists only the Commons photos, by the same numbers.
    - An extra diagram shows its label alone, since its caption repeated it.
  - **D20 The closing block only when it helps the learner hold on to a fact in the note.** It is either a recent development or a related fact (`RELATED_RULE`).
    - **What made the old one:** `notes-v2`/`v3` told the model to make one web search for a development of the last two years tied to the topic, and to include it if a source confirmed it. Nothing asked that it tie to a fact the learner is studying, so every note had one, mostly filler. Examples: a GSLV launch under gas laws, a shipwreck study under pH, a Chandigarh press release on iodised salt.
    - **The revision** (same call as D18, web search on the allowed sites) keeps the block, replaces it with a related fact, or leaves it out. Either way it quotes the words in the note it ties to (`links_to_ml`), and the code checks that they are there.
    - **Result:**
      - 7 replaced by a related fact under the heading ഇതുകൂടി അറിയാം:
        - pH: acid rain lowering a river's pH
        - salts: blue vitriol turning white when heated
        - gas laws: CO₂ needing over 5.1 atm to stay liquid
        - aqua regia: gold assay in rock samples
        - allotropy: graphite as a lubricant
        - iron: the Delhi pillar's protective layer
        - Rutherford: why alpha particles turn away from gold nuclei
      - 1 kept as സമീപകാല വികാസം (alloys: an IIT Jodhpur alloy whose oxide layer resists oxidation, tied to stainless steel's chromium oxide layer)
      - none left out
    - **Kept for the reviewer:** a dry run of gas laws kept the GSLV item, tied to liquefaction by cooling; the real run replaced it. The decision is not stable on a borderline item, and the reviewer has the last word.
    - The revised block is written into the reviewed note (each kept first as `reviewed/<id>.r1.json`), its mark cleared so it goes back to the reviewer. A block left out stays in place as `omitted`, so every key keeps its index.
  - **Found on the page:** the image model drew the new litmus diagram's labels in English despite the prompt. That is a picture for the reviewer to reject.
  - **Cost of D18 to D20:** $0.33 for the revision (web searches included) and $0.01 for the labels.
  - **Checked:** the POC 3 walk 15 of 15 and the POC 4 walk 8 of 8, run with the owner's reviews set aside and put back byte for byte.
- [ ] The owner's second look: the seven new closing blocks and the words to check. Left open: the owner moved on to POC 5 on 2026-12-13, and the editor keeps it ready.
- **Q10 (templates or AI for diagrams)** was answered at POC 2b by the owner's D8 (AI diagrams carry them, labels checked in review); the review's picture marks on the AI diagrams are its evidence. A side-by-side of templates is not planned unless the owner asks for it.
- **Exit:** the figures recorded here.

### POC 5: PDFs, phone and print
- [x] `scripts/poc-notes/english.ts`: the English edition made on demand from each reviewed Malayalam topic (D6), cost and time logged apart. The reviewed topics rendered to PDF in Malayalam and English with Chromium and with `@react-pdf`; extraction against the source and the GPT upload test (Q7); file size and render time. (2026-12-13, committed)
  - **The English edition** (`qbank-api/scripts/poc-notes/english.mjs`, `english-v1`, GPT-6.1 Terra at low effort):
    - **How:** every reader-facing text of the reviewed note (a key ending in `_ml`, a table's rows, a Remember line's lead) goes as a numbered list and is put back in place, so the edition keeps the note's shape. The picture labels and captions go with it. The bank's questions are not translated (P3).
    - **Diagrams:** the AI diagrams carry Malayalam labels, so `english-diagrams.mjs` rewrites each drawing prompt with English labels and draws it again.
    - **Cost (Q5, counted apart):** text $0.007 to $0.012 a note (15 to 21 seconds), diagrams $0.045 to $0.09 a note. $0.62 for the eight notes, nearly all of it the diagrams. No Malayalam left outside the bank's questions.
  - **The PDFs:** 32, eight notes in two editions on two engines, in `work/poc-notes/pdf/` (sizes and times in `renders.json`).
    - **Chromium** prints the print page (`qbank-admin` `/poc/notes/:item/print?lang=ml|en`, `PocNotePrint.jsx`; the reviewer's marks not drawn, A4 with 14 mm top and bottom margins, nothing cut across a page, a figure at most 430 px tall in print) through `qbank-admin/scripts/poc-notes/render-chromium.mjs`.
    - **`@react-pdf`** draws the same note, order, numbers and labels from its JSON (`render-react-pdf.mjs`; Inter with Manjari as the fallback, TTF in `work/poc-notes/fonts/`).
    - The page's own words switch by edition (`note-editor/helpers/editionText.js`).

    | Engine | Pages | Size | Render time |
    |---|---|---|---|
    | Chromium | 5 to 7 | 0.97 to 2.7 MB | 1.5 to 2.3 s |
    | `@react-pdf` | 4 to 6 | 0.79 to 2.5 MB | 0.3 to 1.0 s |

    The size is mostly the full-size PNG diagrams; compressing them is a product-track job.
  - **What each engine draws:** both shape Malayalam correctly on the page (conjuncts, chillu letters, vowel signs).
    - `@react-pdf` once broke a line just before a full stop and drew a dash there. A first version of the renderer also cut the last two letters off lines that began with a bold term; that was the renderer's own markup handling, fixed.
  - **Extraction (pdf.js, `extract-check.mjs`; `pdf/extraction.md`; averages, the lowest in brackets):**

    | Engine | Edition | Latin, word for word | Malayalam, word for word | Malayalam, order repaired | Malayalam letters present |
    |---|---|---|---|---|---|
    | Chromium | ML | 100% (100%) | 6.7% (3.8%) | 14.4% (4.5%) | 89% (85.1%) |
    | Chromium | EN | 96.5% (79.3%) | 4.1% | 14.4% | 78% |
    | `@react-pdf` | ML | 98.8% (90.4%) | 7.6% (6.3%) | 88.8% (76.1%) | 98% (97%) |
    | `@react-pdf` | EN | 90.6% (69.6%) | 6.4% | 88.5% | 97.7% |

    - **Neither text layer holds Malayalam as typed.** Both keep the pre-base vowel signs (െ േ ൈ) and the ്ര sign in drawn order ("െതർേമാമീറ്റർ" for തെർമോമീറ്റർ).
      - `@react-pdf` keeps the words otherwise intact: putting the signs back gives 88.8%.
      - Chromium also splits words and drops signs ("മൂ ല ം" for മൂല്യം), and 11% of its Malayalam letters are missing.
    - **Q7's extraction bar (99% of Malayalam characters correct on one engine) fails on both.** The English layers have smaller faults: `@react-pdf` writes the curly apostrophe as "&" and a superscript ² as 2; Chromium only the apostrophes. (The English editions also carry the bank's Malayalam questions, counted under Malayalam.)
  - **The GPT upload test (`gpt-pdf-test.mjs`; `pdf/gpt-test.md`):**
    - **How:** each topic's PDF goes to GPT-6.1 Terra as a file input, with "answer only from the uploaded document" and the ten questions. A second call scores each answer against the note's own text, leaving out what the note does not answer. Question 10 is compared in code.
    - **Result:** 21 of 24 PDFs pass; 117 of 121 counted answers right; question 10 copied exactly in 10 of 10 Malayalam PDFs.
    - **The three failures are not reading:**
      - Aqua regia's question 9 asks what happened "in 1940 in Copenhagen", while the note tells the de Hevesy story without the year or the city. The model said NOT IN DOCUMENT and the check counted it against it, on both Malayalam PDFs and the English `@react-pdf` one.
      - The English edition writes the Malayalam name in Latin letters ("rajadravakam"), and the model gave രാജദ്രാവകം from its own knowledge.
    - **So a GPT reads these PDFs, Malayalam included, despite the broken text layer:** with a file input it reads the pages as pictures too. Search, copying, screen readers and any tool that reads only the text layer would get scrambled Malayalam. A text edition beside the PDF (or a text layer in typed order) is a product-track item for 0093.
    - Cost: $0.41.
  - **Cost of POC 5's first box:** $1.04 (the English edition $0.62, the GPT test $0.41).
  - **Checked:** the POC 3 walk 15 of 15 and the POC 4 walk 8 of 8, run with the owner's reviews set aside and put back byte for byte.
- [x] A phone check and a black-and-white A4 print; the owner's view of the design in use (Q6). The owner, 2026-12-13, after the PDFs and the print page: "all looks good". Q6 passes on the owner's word: it reads on a phone and in print, and the design is worth refining rather than restarting. No engine was preferred.
- **Exit:** the figures recorded here per engine.

### POC 6: verdict
- [x] Decision `qbank-api/doc/decisions/0093-learning-content.md` (0092 went to same-question links on its own branch, so the verdict takes the next number): the figures for Q1 to Q10 and **go or no-go**; on a go, the product track's shape (upload and storage, design refinement, the real editor, publishing, the PDF service, delivery as separate roadmaps) and what the POC got wrong. (2026-12-13, committed)
  - **The verdict: go**, accepted by the owner on 2026-12-13. Q1, Q2, Q3, Q4, Q5 (text, with a search cap), Q6, Q8 and Q9 pass; Q10 decided (AI diagrams, D8); Q7 split (a GPT reads the PDFs, the text layer keeps Malayalam in drawn order on both engines). About ₹17 a reviewed Malayalam note all in, ₹8 of it the draft; about $4.90 spent across the POC.
  - **The lessons it carries (L1 to L6):** one drafting prompt with the owner's rules in it and web search capped; pictures tied to the text and labelled; a text edition beside every PDF; `@react-pdf` for the download (faster, smaller, a recoverable text layer, no browser on the server) with its text-layer quirks fixed and pictures compressed; the English edition on demand; review at the centre, its first real run timed.
  - **The product track, as separate roadmaps in order:** the content model and drafting pipeline (a fourth pipeline under 0090), upload and storage, the editor and review, PDFs with the text edition, delivery (learner app, Telegram, current affairs as swipe cards).
  - Indexed in `qbank-api/doc/README.md` on the POC branch.
- [x] The branches frozen at the tag `poc/learning-content-2026-12-13` in `qbank-api`, `qbank-admin` and this root (2026-12-13, the owner accepted the verdict; nothing pushed).
- **Exit:** the owner accepts the verdict.

## Verification

The local stack's database (bundle v2); the POC scripts against it, paid calls only on the owner's yes with their cost read back from the logs; the POC page walked as the superadmin; PDFs checked by extraction (pdf.js, `pdftotext`), a GPT upload with the fixed questions, a phone and a real A4 print; AI pictures checked by the owner's marks and the real-person check's log.

## Risks and non-goals

- **Thin coverage** (aqua regia): measured, not hidden.
- **The model invents facts**: counts and questions come from data, `recent` needs sources, review measures what remains.
- **AI pictures go wrong**: one style prompt per topic; no text inside AI pictures (text stays in the page); the real-person check.
- **Malayalam extraction**: measured on two engines; if both fail, recorded, and a text edition proposed.
- **POC code mistaken for product**: its own branch, frozen, never merged.
- **Non-goals:** upload and storage (DNS, R2, staff upload); design refinement rounds; the production editor; the learner app, Telegram and consumer routes; permissions and flags beyond superadmin only; a publishing workflow; institutes' own content.
