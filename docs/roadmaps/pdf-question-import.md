# PDF question import: an annotated exam PDF to reviewed draft questions

**Status: the POC is complete, POC 4's verdict is go (2026-12-08); decision 0088 in `qbank-api`; the three repos tagged `poc/pdf-question-import-2026-12-08`. The product track started on 2026-12-08 and is owned from here on by [qbank-api/doc/roadmaps/pdf-question-import.md](../../qbank-api/doc/roadmaps/pdf-question-import.md), where its boxes are ticked, with the admin's boards and UI phases in [qbank-admin/docs/roadmaps/pdf-extractor-ui.md](../../qbank-admin/docs/roadmaps/pdf-extractor-ui.md); this file keeps the POC record and the owner's decisions.** It is built on the branch `pdf-question-import` cut from the trunks in `qbank-api`, `qbank-admin` and this root; Phase 0 (docs, research, the artboard) is complete, the boards approved by the owner on 2026-12-08. *Earlier:* POC 3: the thin product slice in `qbank-api` (`PdfImportModule`: upload, price, start, the worker, items, crops, accept and reject, `question:import`, the flag) and `qbank-admin` (PYQ › PDF imports, the upload dialog, the review page of cards), walked on the prod-parity stack with GPT-6.1 Terra 12 of 12 (a reading of 97 questions in 2 minutes for $0.197). Next: POC 4, the verdict. *Earlier:* POC 0 (2026-12-07): the branch `poc/pdf-question-import` in this root repo (from `e1a23f4`), `qbank-api` (from `master` `0985944`) and `qbank-admin` (from `master` `4a89a67`), this roadmap. POC 1 (2026-12-08): `pnpm run pdf:probe` in `qbank-api` reads every question, answer and deletion from the text layer and the marks with no model; over the 54 papers all 5,400 questions are found, 4,930 answers and 139 deletions placed, one mark unplaced, and the 1,085 questions marked on both pages of a bilingual paper agree on the letter in 1,083 (the two are double marks). POC 2 (2026-12-08): each question cropped from the rendered page and read by a model; on paper 066 **GPT-6.1 Terra is the model** ($0.197 a paper, about ₹18; 8 of 8 spot checks exact), GPT-6 Luna rejected (invents words in 7% of the characters); the figures are under POC 2 below. The owner commits each phase on their yes. Next: POC 3, the thin product slice.

**Owner repos:**
- This root repo: this file and `CLAUDE.md`.
- `qbank-api`: the parser, the renderer, the model stage, the worker, the routes, the permission and the flag (POC 1 to 3; product Phases 1, 2a, 2b).
- `qbank-admin`: the PDF imports page, the upload dialog and the review page (POC 3; product Phases 3 and 4).
- `qbank-deploy`: the deploy files and env keys, product Phase 5 only. Nothing of the POC touches it.
- `qbank-writer`, `qbank-learner`, `qbank-homepage`: nothing.

> **One phase at a time. Each phase is one Claude session.** It opens with a short brief (what, why, how, where it sits) and the owner's discussion, then builds. Do that **one** phase, tick its boxes, update the status header, report, and **stop**. Do not start the next phase unless told to. Tick a box only when the work is done **and** its docs are updated in the same change. Commit only on the owner's yes. Nothing is pushed, because a push deploys.
>
> **The POC track is built on the branch `poc/pdf-question-import` in every repo it touches, and that branch is never merged** into `master`, `main` or any other branch (P2). When the verdict is in, the branch is frozen at a tag and the product track builds on the trunk, porting from the tag what the POC proved.

## Context

Entering a previous-year paper by hand costs about ₹200 (one person, 3 papers a day) plus ₹50 for a second person's review: ₹250 a paper, 3 papers per entry person per day. A new batch of 54 annotated papers sits in `C:\00 FILES\PSC_ARCHIVE\NEW_PAPERS\VOCABSPEDIA` (2025 and 2026 exams, answers highlighted green, deleted questions marked red). The owner wants a module where staff upload such a PDF, a model reads the questions, options and answers, and a person reviews the result, so entry labour and hiring fall and more papers finish a day. Malayalam wins when a paper is bilingual.

**Intended outcome:** a reviewer alone turns an annotated PDF into a paper of draft questions in under an hour, at a model cost of a few rupees, with every skipped question listed and its reason given; the entry role goes.

## Decisions taken up front

The owner, 2026-12-02 and 2026-12-06. Do not reopen these without the owner.

| # | Decision |
|---|---|
| P1 | **Deleted questions (red marks) are never imported**, only listed in the import's report with their numbers. No schema field for a withdrawn question. |
| P2 | **A POC first, on its own branch, never merged** (2026-12-06, replacing "wait for the rebuild merge"). `poc/pdf-question-import` in `qbank-api`, `qbank-admin` and this root repo, cut from each trunk after the question-intelligence rebuild merged into it on 2026-12-06 (the root's from its current docs branch, `e1a23f4`, a superset of `main`). Frozen at a tag `poc/pdf-question-import-<date>` when its verdict is in; read it with `git show <tag>:<path>`. The product build happens on the trunks, porting from the tag. The POC runs on the owner's PC only, with a stand-in model unless the owner's key is set, and never deploys. |
| P3 | **Local first, behind a flag in production.** Imports run on the owner's PC (the local prod-parity stack, `qbank-deploy/compose.local.yml`). The flag `pdf-question-import` stays **off** on the server, so nothing there renders a PDF or calls a model. Accepted questions reach production as every question does: the owner exports the bank into `qbank-api/data/dumb/` (a new `questions.bulk.vN.json` and `exam-papers.bulk.vN.json`), and the server's seed step restores them on the next deploy. **No direct write to the production database.** The flag goes on for the server only when the VPS is scaled and the measured memory and CPU (Phase 5) fit it: the owner's call later, not a phase here. |
| P4 | **Skipped, never imported, each with its reason logged:** match-the-following questions; questions with an image, table, diagram or any other non-text content; deleted questions. `skipReason`: `deleted_by_commission`, `match_the_following`, `has_figure`, `has_table`, `has_diagram`. A skipped item keeps its crop and sits on a Skipped tab and in the report, so the reviewer sees why a paper has fewer than 100 questions and enters those by hand. `no_answer_marked` is a flag, not a skip. |
| P5 | **Maths is written as LaTeX.** The model returns inline maths between `$…$`; the importer turns a field that carries one into the admin's TipTap document (a `paragraph` of `text` runs and `mathInline` nodes with `attrs.latex`; the node name is `MATH_INLINE_NAME` in `qbank-admin/src/components/common/rich-text/helpers/richTextUtils.js`, and the API reads only `attrs.latex` in `src/common/rich-text.ts`). A field with no maths stays a plain string, the bank's convention (0 of 14,858 seed rows are documents; maths there is Unicode superscripts such as `15⁵`, which LaTeX supersedes for new entries). MathJax renders it in the admin, the learner app and both PDF exports already. |
| P6 | **Malayalam matches the bank's spelling conventions**, measured on the 14,858 seed rows and applied by a normaliser to every model output before it is shown or saved (`qbank-api/src/pdf-import/helpers/malayalam-normalise.ts`; a sibling of `src/common/text-normalise.ts`, which is for fingerprints and must not change). The table is below. The prompt shows two examples spelled this way. |
| P7 | **Geometry sets the answer; the model only transcribes.** The green mark's position against the option rows gives `answerIndex`, the red mark's gives the deletion; the model's own reading of the highlight is a cross-check that flags a disagreement. |
| P8 | **The unit of work is one question**, cropped from the rendered page, not a page: a smaller image, a small answer, one item to retry, and the crop is what the reviewer sees beside the fields. A region that runs over a page break is stitched from both pages. |
| P9 | **Bilingual papers store the Malayalam version** (`medium: ml`); the English version, free from the text layer, stays on the import item as the reviewer's aid and is not stored as a question (one `medium` a question). An English-only paper is built from the text layer with no model call. |
| P10 | **Accepted questions are drafts** created through `QuestionsService.create` as the reviewer, on the paper, in number order, as an admin's own entry would be. Publishing the paper stays the existing lifecycle step. Vendor (System organization) only in v1. |
| P11 | **Paid work starts on a person's click, after a price**, the house rule: the upload dialog shows the price before Start. Queue (direct calls) in v1; Batch is a later option. |

### The bank's Malayalam conventions (P6)

| Convention in the bank (measured on the seed) | Rule for imported text |
|---|---|
| Chillu letters atomic, U+0D7A to U+0D7F (31,905) against consonant + virama + ZWJ (143) | consonant + virama + ZWJ → the atomic chillu |
| ZWJ almost absent (144); ZWNJ kept where typed (1,459) | a stray ZWJ removed; ZWNJ kept as the model wrote it, never added |
| "nta": ന്റ (1,403) against ൻ്റ (657) and ൻറ (73) | ൻ + virama + റ and ൻറ → ന്റ |
| The au sign ൗ U+0D57 (602) against ൌ U+0D4C (70) | ൌ → ൗ |
| No dot reph U+0D4E; no Malayalam digits U+0D66 to U+0D6F | either one is refused by a check and flagged |
| NFC (182 texts off by it) | NFC applied |

## What the 54 PDFs are (measured on 2026-12-02 with pdfjs, read only)

| Fact | Value |
|---|---|
| Papers / pages | 54 / 1,405 (16 to 48 a paper, 26 on average) |
| Questions a paper | 100, every paper |
| Born digital, not scanned | Vector text. English, digits and option labels in Helvetica, Century Schoolbook or Arial read as clean Unicode. **Malayalam is in legacy Shree-Lipi fonts (SHREE-MAL7-0501, SHREE-MAL-0501-Normal, Shree-Mal-001) and Kartika with no ToUnicode map, so the text layer gives gibberish for it.** |
| Answer marks | Real PDF annotations: `Highlight` (7,140), `Ink` (185), `Square` (26), `Popup` (5,911, ignored). Green is the answer (6,967), red the deletion (379, about 7 a paper). Three green and three red shades, by annotator. |
| Papers with no marks | 2 (056 Fire and Rescue Driver, 083 Sales Assistant Gr II) |
| Layouts | Malayalam only (about 36 papers); **bilingual, alternating pages**: an English page, then the same numbers in Malayalam on the next (16 papers: Degree Prelims, KAS, Administrative Assistant, Auditor and others); English only (2: Field Officer, Office Assistant) |
| Page header | The paper code and booklet on every page: `66/26-M A`, `003/2026-M A` |
| Page 1, last pages | Instructions, blank: no option labels |
| One 1536×1024 image at the origin of every page | A stamp or watermark, not content |

So the question numbers, the option labels `(A)` to `(D)`, the English text and the answer and deletion marks are all read deterministically and free from the text layer and the annotation geometry. **Only Malayalam text needs a model**, read from a rendered image of the question. Converting Shree-Lipi encoding to Unicode is a non-goal: no reliable converter exists for these fonts.

## Cost a paper, estimated (the POC measures it)

Assumptions: ₹90 a US dollar; a question crop at 144 dpi about 1,224×350 px, about 1,000 image tokens (the 32-px patch formula with a 1.6 to 2.5 multiplier; the price table has no image figure yet); 500 prompt tokens, cached where priced; 400 output tokens a Malayalam question; 93 Malayalam crops a paper (100 minus about 7 deleted); the English half of a bilingual paper free from the text layer; an English-only paper with no model call.

| Model (`qbank-api/src/common/openai-prices.ts`) | Tokens a paper | Direct call (Queue) | Batch |
|---|---|---|---|
| GPT-6 Luna ($0.10 / $0.50 a million) | 149k in, 37k out | **$0.034, about ₹3** | ₹1.5 |
| GPT-6.1 Terra ($1 / $5, cached $0.05) | same | $0.29, about ₹26 | ₹13 |
| GPT-5.4-mini ($0.75 / $4.50) | same | $0.28, about ₹25 | ₹12 |
| Luna first pass, Terra second try on about 10% flagged | | **about ₹6** | ₹3 |

Even at three times the assumed image tokens, Luna stays under ₹10 and Terra under ₹60. **Model cost does not decide the model; Malayalam accuracy does**, so POC 2 picks it by measured character error rate.

| | Manual today | With the module |
|---|---|---|
| Entry | ₹200 | ₹0, plus the model (₹3 to ₹30) |
| Review | ₹50 | ₹50, the same person, now correcting against the crop beside the fields |
| **A paper** | **₹250** | **₹55 to ₹80** (a saving of ₹170 to ₹195, 68 to 78%) |
| 100 papers | ₹25,000 | ₹5,500 to ₹8,000 |
| The 54 papers at hand | ₹13,500; 18 entry person-days, then review | ₹160 to ₹1,600 model, ₹2,700 review; about 6 reviewer-days |
| Throughput | 3 papers a day an entry person, then review | extraction about 5 minutes a paper (93 calls, 4 at a time); review 45 to 60 minutes a paper: **8 to 10 papers a day a reviewer**, no entry role |

Risks to the figure: Malayalam conjunct and chillu errors (measured in POC 2; a bad rate slows review, it does not make the model dearer); statement questions (longer output); image-token pricing of Luna and Terra unverified until measured.

## Design

**Pipeline** (an API worker in the lease-queue shape of `ai-tagging-queue.service.ts`, one import at a time):

1. **parse**: pdfjs-dist text and annotations. Anchors `^\d{1,3}\.$` at the left margin on pages that also carry option labels (so the instruction page is skipped); option anchors `^\(?[A-D]\)?$`; a region runs from an anchor to the next; the language by font name (Shree or Kartika is Malayalam); bilingual pairing by number; the layout; the header's paper code. A green or red annotation's rectangle (the union of its QuadPoints; an Ink or Square's bounding box) falls in a question's region on either language page and overlaps an option's row: `answerIndex` or `deleted`. Conflicts become flags: two greens on different options, the two language pages disagreeing, red and green together, no mark. A region holding an image XObject or a dense run of drawing operators is pre-skipped (`has_figure` or `has_diagram`), so no model call is paid for it.
2. **render**: pdfjs-dist with `@napi-rs/canvas`, one page at a time at scale 2; each Malayalam region cropped to a PNG under `data/jobs/pdf-import/<importId>/`. English-only regions are built from the text layer (`no_model_needed`).
3. **extract**: one chat completion a crop (the image as a data URL, the region's Latin text as hints, a strict `json_schema`): `{kind: plain | statement | match_the_following, question, statements[], options[], medium, highlightedOption, hasFigure, hasTable, hasDiagram, mathUsed}`, maths inline as `$…$`. `match_the_following` or a content flag skips the item with that reason (P4). Checks in code: four options, Malayalam script where expected, no legacy-range characters, the normaliser's refusals, balanced `$` pairs and LaTeX that MathJax parses, the option count against the labels found, the highlight against the geometry. A failing check gets a second try on Terra (the `secondTry` gate pattern of `concepts.stage.ts`) and stays flagged. The output is normalised (P6) and maths fields converted to the document shape (P5). Usage is priced with `costUsd`; the prompt is versioned in code (`pdf-import-v1`) and kept on the item as `promptUsed`.
4. **review**, by a person in the admin: Accept creates the question (P10); Reject keeps the item with a reason; Skipped and deleted items are listed, never created.

**Collections:** `pdf_imports` (organizationId, examPaperId, fileName, fileSha256, bytes, pageCount, status `uploaded | parsing | extracting | review | done | failed | cancelled`, layout, header, counts, preset, spend, createdBy, error) and `pdf_import_items` (importId, number, regions, cropPath, latinText, englishText, geometry, the model output with `promptUsed` and usage, checks, flags, status `waiting | accepted | rejected | skipped | no_model_needed`, `skipReason`, questionId, reviewedBy and reviewedAt). Each item has an input hash (file sha256, number, region), so a retry never pays twice. `GET /pdf-imports/:id` carries a `report`: every skipped number with its reason and every flag.

**Access:** a new permission `question:import` (superadmin and `admin` by default; a reviewer by override); the flag `pdf-question-import` (`apps: ['api', 'admin']`, fallback `false`); the System organization only in v1.

**Where it sits in the admin:** PYQ › **PDF imports** (the sidebar's `question-bank` group, gated by the flag and the permission, vendor only): a table of imports with Upload PDF; the upload dialog (a file drop, the draft original paper from `ExamPaperPicker` or a new draft paper prefilled from the file name and the header code, the price step, Start); an import page with Waiting, Accepted, Rejected and Skipped tabs, a card a question: the crop on the left, the narrowed `QuestionSheet` on the right (the Review quick-edit pattern), the geometry answer against the model's highlight, the flags, Accept, Reject, Edit and accept, Accept all unflagged, Stop while running. The Exam Papers row menu gets **Import from PDF** on a draft original paper.

**Reused:** `qbank-api/src/openai/openai-batch.client.ts` (`chatCompletion`), `src/common/openai-prices.ts` (`modelPrice`, `costUsd`), `src/question-intelligence/runs/stages/concepts.stage.ts` (checks and the second try), `src/ai-tagging/ai-tagging-queue.service.ts` (the lease queue), `src/telegram/helpers/pdf-upload.ts` (`assertPdfUpload`, `safePdfName`), `src/questions/questions.service.ts` (`create`, `assertMayAddToPaper`), `src/common/permissions.ts`, `src/common/enums.ts`; `qbank-admin/src/pages/question-form/components/question-sheet/QuestionSheet.jsx`, `pages/question-review/review-quick-edit-form/`, `pages/intelligence/explanations/` (the tabbed card review), `modals/intelligence-run/components/PriceStep.jsx`, `pages/question-form/components/ExamPaperPicker.jsx`, `pages/intelligence/runs/components/run-drawer/hooks/useRunDetail.js`, `components/sidebar/navConfig.js`, `services/configs/apiPaths.js`, `hooks/useFeatureFlag.js`, `lib/featureFlagKeys.js`, the dashed file `<label>` of `OwnEmojiForm.jsx`.

## POC track, on `poc/pdf-question-import`

### POC 0: the branches and the roadmap

- [x] `poc/pdf-question-import` cut in this root repo (from `e1a23f4`), `qbank-api` (`master`, `0985944`) and `qbank-admin` (`master`, `4a89a67`).
- [x] This roadmap written at `docs/roadmaps/pdf-question-import.md` and pointed to from the root `CLAUDE.md`.
- [x] No decision record yet: POC 4 writes it from the figures.

**Exit:** three branches, the roadmap indexed. Done 2026-12-07.

### POC 1: parse and geometry, no model

- [x] `qbank-api/src/scripts/pdf-import-probe.ts`, `pnpm run pdf:probe <file|folder> [--out <dir>]`, with `pdfjs-dist` 5.7.284 added to the API. The pure helpers sit in `qbank-api/src/pdf-import/helpers/` (`pdf-document.ts`, `pdf-layout.ts`, `pdf-marks.ts`, `paper-header.ts`) for POC 3 to wrap in a service.
- [x] Prints a table, a number a row (pages, language, answer, deleted, skip reason, flags), and a per-paper summary; writes the same as JSON under `--out`; `--text`, `--debug n` and `--page n` for a hand check.
- [x] Run over all 54 papers (`work/pdf-import/`, ignored by git); the figures are below.
- [x] Checked on three papers: 066 (Malayalam only, 100 of 100 answered, no flag but one figure), 003 (bilingual, 100 of 100 answered, the twelve first English questions read with their mapped answer and every one is the factually right option, and every question marked on both language pages gives the same letter), 120 (English only, 30 of 100 marked by the annotator, the 30 placed). The owner's own look at 066 against the PDF stands open until POC 2 shows the crops beside the fields.
- [x] Docs: the script in `qbank-api/CLAUDE.md` "Build, run, test", a section in `qbank-api/doc/02-modules.md`, a line in `qbank-api/ARCHITECTURE.md`.

**Exit:** met on 2026-12-08: no answer or deletion misplaced on the three papers; the 54-paper figures below.

**What the 54 papers taught the parser (all handled):** the Malayalam faces are Shree-Lipi (`SHREE-MAL7-0501`, `SHREE-MAL-0501-Normal`, `SHREE-MALX-0501`, `Shree-Mal-001`) and Kartika; the question numbers and option labels are ASCII even inside a Malayalam font; a label is `(A)`, `A)`, `(A` + `)` in two fonts, `(` + `A)`, a lower-case `d)`, a bare `d` with its `)` lost, or a bare `(` or `)` with the letter lost; an assertion-reason question writes `A)` and `R)` or `(A)` and `(R)` above and inside its options; a question's own text may say `(a) and (b)`; the Symbol font's parentheses are mathematics; the page watermark is a 524 by 345 point image in the middle of every page; page furniture (code, page number, booklet letter) is at the paper code's row or within 45 points of an edge, and a stray `3` or italic `a` near the top is content; a lost leading digit shifts the number right (`8.` for `68.`); a bilingual paper's facing page is the other language even for a question made of digits; four papers were left unmarked or half marked by the annotator (056 and 083 wholly, 120 and 107 half).

| Figure, 54 papers | Value |
|---|---|
| Questions found | 5,400 of 5,400 |
| Layouts | Malayalam only 21, bilingual facing pages 15, Malayalam with an English section ("mixed") 17, English only 1 |
| Answers placed | 4,930; deleted 139 |
| Not marked by the annotator | 325 (056: 100, 083: 100, 120: 70, 107: 50, five elsewhere) |
| Two options marked | 7 (the reviewer settles) |
| Deleted and answered | 1 |
| Marks the geometry could not place | 1 |
| Both language pages marked and agreeing | 1,083 of 1,085 |
| Skips | deleted 139, match the following 19 (by the English text; the model confirms in POC 2), image 20, drawings 29 |
| Questions with superscripts or subscripts (the text layer misreads them, so English ones go to the model too) | 232 |
| Time | about 1.5 s a paper, text and marks only |

### POC 2: render and transcribe

- [x] `@napi-rs/canvas` added, pinned to the version pdfjs resolves as its own optional dependency (0.1.100; two copies make pdfjs's `Path2D` and the canvas different modules and every fill fails); rendering proved on Windows (578 ms a page at 144 dpi) and inside `node:22-alpine` (the musl binary loads and draws); `PdfRenderer.crop` writes a question's PNG, a region over a page break stacked from both pages.
- [x] The prompt `pdf-import-v1` and its strict JSON schema (`src/pdf-import/prompts/pdf-import-prompt.ts`); the checks in code; the Malayalam normaliser (`malayalam-normalise.ts`, P6, counting what each rule changed); the `$…$` to `mathInline` conversion (`math-fields.ts`); the `stand-in` preset; the real call through `OpenAiBatchClient.chatCompletion` with the crop as a data URL and the text layer's hints, never the answer.
- [x] `pnpm run pdf:probe -- 066.pdf --out work/pdf-import --transcribe luna --transcribe terra` on 2026-12-08: the figures below; `drafts-luna.json`, `drafts-terra.json` and `sheet-terra.html` (the crop beside the draft, the geometry's answer marked) under `qbank-api/work/pdf-import/066_2026/`.
- [x] Accuracy: eight of the 84 questions where the two models disagree read against their crops, and all eight are Terra exact and Luna wrong (Q4, Q16, Q23, Q25, Q62, Q65, Q68 and Q13: "ബോംബെ പ്ലാൻ" read by Luna as "ഭോഗബല പ്ലാറ്റ്ഫോം", "ശാസ്ത്രജ്ഞരും കർഷകരും" as "ഗ്ലാസ്‌ജാറും കാർബൺകുറ്റിയും"); Luna differs from Terra in 7.15% of the characters, 16 questions identical, and its errors are plausible words that no check in code can catch. `--compare` reports the error rate before and after the normaliser; the owner's full corrected copy of 066 (from `sheet-terra.html` to `corrected.json`) is welcome but no longer decides anything.
- [x] The model picked: **GPT-6.1 Terra** for the first pass; Luna rejected. The tokens and cost are in the table below. Both models' spelling came out in the bank's conventions already (829 atomic chillu, 0 joiner forms, 0 ZWJ, 73 ന്റ and 0 ൻ്റ, 21 ൗ and 0 ൌ across both drafts), so the normaliser changed one NFC form in 200 drafts; it stays as the guard.

**Exit:** met on 2026-12-08, the spend $0.21 in all (the owner's "go ahead with POC 2").

**For POC 3's prompt v2:** Terra writes a bare arithmetic line ("16 + 8 ÷ 2 × 6 − 20 =") and a degree ("150°") as LaTeX, where the bank keeps them as text; say so in v2 (LaTeX only for a fraction, a root, a power, a subscript or a structured equation). The two unmarked papers (056, 083) and the half-marked ones (107, 120) need no model change: the geometry's `no_answer_marked` flag already carries them to the reviewer.

| Figure, paper 066, 100 Malayalam questions | GPT-6 Luna | GPT-6.1 Terra |
|---|---|---|
| Prompt tokens a question (the system prompt about 520, the crop and hints the rest) | 1,109 | 1,109 |
| Completion tokens a question | 121 | 173 |
| Cost a question / a paper (standard rate) | $0.00017 / $0.017 (about ₹1.5) | $0.0020 / $0.197 (about ₹18) |
| Time a call, four at a time | 0.58 s | 1.16 s (2 minutes a paper) |
| Highlight read where the geometry put it | 100 of 100 | 100 of 100 |
| Checks raised | 1 (medium read as English) | 0 |
| Kinds read | 84 plain, 15 statement, 1 assertion-reason | the same |
| Spot check against the print (8 disagreements) | 0 of 8 right | 8 of 8 right |
| A crop | 1,104 by 195 px, 61 KB on average; 100 crops in 2.2 s | |

### POC 3: the thin product slice

- [x] API: `src/pdf-import/` (`PdfImportModule`) with `pdf_imports` and `pdf_import_items`, the worker in the lease-queue shape (`PDF_IMPORT_QUEUE_ENABLED`, `PDF_IMPORT_QUEUE_INTERVAL_MS`, a five-minute lease, 40 questions a tick four at a time), `POST /pdf-imports` (multipart, a 5 MB cap; the upload parses, crops and prices in the request and answers `priced`), `POST /pdf-imports/:id/start` (the paid click; refused without a key unless the stand-in), `GET /pdf-imports`, `GET /pdf-imports/:id` with its report, `GET /pdf-imports/:id/items`, `GET /pdf-imports/:id/items/:n/crop` (streamed PNG), `POST .../items/:n/accept` (the reviewer's edits; `QuestionsService.create` as the reviewer, `$…$` to the editor's document) and `/reject`, `POST /pdf-imports/:id/cancel`; `question:import` (the `admin` default); the flag `pdf-question-import`; the statuses and skip reasons on `/api/config`; `PDF_IMPORT_MODEL`, `PDF_IMPORT_DIR`; the Dockerfile's `data/jobs/pdf-import`. An English question whose text layer reads whole needs no model (`no_model_needed`); one with superscripts goes to the model.
- [x] Admin: PYQ › PDF imports (the nav entry, `FileUp`, behind the flag and the permission, vendor only), the upload dialog in two steps (file, draft paper, model; then what was found and the price, Start or Not now), the import page (the summary, Start or Stop, Waiting | Accepted | Rejected | Skipped | Failed, a card a question with the crop beside plain editable fields, the geometry's answer on letter buttons, Accept and Reject), polling every five seconds while reading. The narrowed `QuestionSheet` was left for the product track: plain fields were quicker and the review reads the same.
- [x] `check:drift` (53 enum groups and 5 flags against the rebuilt stack), `check:copy`, `pnpm build` and lint pass in the admin; the API builds and lints.
- [x] Docs: `qbank-api/doc/02-modules.md` (the module and its routes) and `03-data-model.md` (both collections), the permission in `CLAUDE.md` and `AGENTS.md`, the env keys in `CLAUDE.md`, the module in `ARCHITECTURE.md`; `qbank-admin/docs/features/pdf-import.md` (status POC, with the POC's gaps) and its README row, the service-layer, routing and navigation docs.
- [x] `pnpm run probe:pdf-import -- <pdf> [--preset stand-in|terra]`: the walk over HTTP against the stack (sign in, the flag on, the draft paper, upload, price, start, wait, a crop, five accepts, a reject, a second accept refused, the questions on the paper in number order).

**Exit:** met on 2026-12-08 on the prod-parity stack (the API and admin images rebuilt): with the stand-in 11 of 12 then 12 of 12 (a list query over its limit, fixed); with GPT-6.1 Terra **12 of 12**: upload parsed, cropped and priced in 4.6 s (100 questions, 97 to read, 2 from the text layer, 1 skipped for a figure), the estimate $0.19, the reading 2 minutes 1 second for 97 questions at $0.197, 2 flagged, five accepted drafts on the paper as draft questions 1 to 5. The pages checked by a Playwright sign-in and screenshot on the stack. The stack's API container needs `OPENAI_API_KEY` passed at recreate for a real reading; without it Start answers 409 as designed. One finding for POC 4: the worker recounts after each batch of 40, so the page's counts move in steps while the cards fill one by one.

### POC 4: the verdict

- [x] Three papers more through the slice on the stack with GPT-6.1 Terra, the API container's heap capped at 400 MB and its memory sampled every two seconds: **003 bilingual** (40 pages: upload 11.8 s, 89 read in 2 min 1 s, $0.201 against $0.176 estimated, 10 from the text layer, 12 of 12), **120 English only** (upload 4.2 s, 32 read in 35 s, $0.064, 67 from the text layer, 70 unmarked by the annotator so the probe's blind accepts were rightly refused, 10 of 12 until the probe learnt to accept only marked questions), **011 Malayalam with an English section** (upload 10.5 s, 90 read in 2 min 6 s, $0.204 against $0.178, 5 skipped, 12 of 12). Peak container memory 418 MiB and 389 MiB on the two runs; the renderer now lets go of pages as the cut advances (two held at a time, 37 MiB of heap on the 48-page paper). Two bugs found and fixed: a deleted question's empty hint text failed the schema's `required` (paper 011's upload answered 500), and a statement's wrapped second line was read into the question on the text-layer path (paper 120); the 54-paper figures unchanged after the fix.
- [x] Spot checks on the new layouts: every Terra draft read against its crop exact (4 on 003, 4 on 011); the model skipped two pair-list questions on 011 as tables, over-cautious (a prompt v2 item). A final walk of 120 on the rebuilt stack read the statement questions whole from the text layer (11 of 12, the one miss the probe's own check); the statements' printed labels are now stripped, since the editor numbers them. Two imports of one paper accepted the same number twice: a duplicate-number guard on accept is a product-track item (decision 0088).
- [x] The measured cost and throughput table in decision 0088 replaces the estimate above: about ₹18 of model a paper, about ₹70 a paper with the review against ₹250 by hand, 2.5 minutes of upload and reading a paper, 8 to 10 papers a day a reviewer.
- [x] `qbank-api/doc/decisions/0088-pdf-question-import.md` (0087 was taken meanwhile) written from the figures: **go**, with what the product build changes (prompt v2, the writer's `QuestionSheet` on the card, Accept all unflagged, undo, counts per question).
- [x] The branch tagged `poc/pdf-question-import-2026-12-08` in the three repos, on the POC's own commits.

**Exit:** met on 2026-12-08. The owner has the measured table in decision 0088; the product track waits for the owner's go.

## Product track, on the trunks, after the POC's go

Each phase ports from the tag what the POC proved and builds the rest to the house rules. One phase a session, on a branch `pdf-question-import` cut from each trunk, merged together on the owner's yes.

> **Since 2026-12-08 the product track is owned by [qbank-api/doc/roadmaps/pdf-question-import.md](../../qbank-api/doc/roadmaps/pdf-question-import.md)**, which carries the live checklist; the admin's boards, picks and UI phases are in [qbank-admin/docs/roadmaps/pdf-extractor-ui.md](../../qbank-admin/docs/roadmaps/pdf-extractor-ui.md). The phases below are kept as planned at the POC's verdict and are not ticked here.

### The owner's UI direction for the product track (2026-12-08)

Taken at the end of the POC, from the owner's look at the POC screens. These bind Phases 0, 3 and 4 and supersede the POC's placement and layout; the API phases are unchanged.

| # | Decision |
|---|---|
| U1 | **PDF extractor is a main sidebar menu of its own**, at the same level as Intelligence and listed after it, not an item under PYQs. Its pages sit under it (the list, an import's page); the Exam Papers row action stays as a way in. |
| U2 | **Nothing is built until an artboard is approved.** Phase 0 researches how PDF upload, extraction and import screens are done elsewhere (web research, with what each gets right and wrong), and draws an artboard of every component on the design canvas, in the house process of the Overview, Runs, Patterns, Knowledge graph, Concepts and Explanations reworks (`qbank-admin/docs/roadmaps/intelligence-explanations-2026-12.md` is the model). Code for a UI phase starts only once the owner has approved its boards. |
| U3 | **Not verbose.** The page, the drawer and the modals say less: no repeated button labels, no figure said twice, nothing the row already shows. The style and colours of Analytics › Overview (`qbank-admin/src/pages/analytics/AnalyticsOverview.jsx` and its parts) are the reference for the shell and the tiles. |
| U4 | **Text coloured to scan**, as Integrations › Post history does (`qbank-admin/src/pages/integrations/post-history/`): the key words of a row or a card carry the tone, the rest stays quiet, so the eye lands on the number, the answer and the flag. |
| U5 | **Everything shown, nothing dumped**: the data is there but digestible, folded or in a drawer where it is not needed at a glance. |
| U6 | **No tabs where the rest of the app uses the segmented control** (the POC's Waiting, Accepted, Rejected, Skipped, Failed) and no toggle that the rest does not use; one set of controls, the app's. |
| U7 | **Dropdowns open under their field**, not offset from it (the POC's selects in the upload dialog); the `UNDER_THE_FIELD` props the Explanations and Concepts toolbars use. |
| U8 | **The review page reads like the question paper editor**: the question's crop followed by the question itself, the way `qbank-admin/src/pages/question-paper-editor/` lays a paper out, so a reviewer reads print then draft down the page. |
| U9 | **The layout type is recorded when the text is extracted** (Malayalam only, bilingual facing pages, English only, mixed; the API stores it as `layout` on the import and the language of each question on its item) and shown where it helps a reviewer. |

> **These phases are owned and recorded by [qbank-api/doc/roadmaps/pdf-question-import.md](../../qbank-api/doc/roadmaps/pdf-question-import.md) since 2026-12-08**, which took over from this file as its Phase 0 says; the boxes below are the plan as first written, ticked here only to say a phase is done, with the owner's amendments (no Luna default, no accept-unflagged, Delete beside Reject, no Retry, the random ten-paper pilot) recorded there. Phases 0 to 5 done 2026-12-08; Phase 6 started the same day and open: the review, the rest of the 54 on a fresh database and the export are the owner's.

### Phase 0: docs, research and the artboard (an owner gate, no UI code)

- [x] `qbank-api/doc/roadmaps/pdf-question-import.md` takes over from this file for the product track (this file keeps the POC record and points there); decision 0088 cited; the "PDF import contract" in `INTEGRATION.md` (permission, flag, routes, enums); the pointer in the root `CLAUDE.md` refreshed.
- [x] Research (U2): how PDF upload, extraction and import screens are done in the products that do it well (document processing, OCR review, data import wizards), what each gets right and wrong for a reviewer reading print against a draft, written up in the admin's roadmap as the Explanations rework did.
- [x] The artboard on the design canvas (U2 to U9): the PDF extractor menu and its list, the upload flow with its price step, an import's page with its summary, the segmented control and the review of crop then question (U8), the Skipped view, the empty states, and a Light and Black board each; the picks recommended first, for the owner's approval.
- [x] `qbank-admin/docs/roadmaps/pdf-extractor-ui.md` (or a section of the admin's copy of this roadmap): the boards, the picks and what each UI phase builds from them.

**Exit:** the owner has approved the artboard; the docs are indexed. Not before.

### Phase 1: the probe and the figures on the trunk

- [x] `pnpm run pdf:probe` ported from the tag: the parser, the normaliser, the LaTeX conversion, the prompt; the measured image tokens a crop and output tokens a question in the price table or a `PDF_IMPORT_ESTIMATE` constant.

**Exit:** the probe reproduces the POC's answers on the three papers.

### Phase 2a: API parse, render, upload, worker

- [x] `pdfjs-dist` and `@napi-rs/canvas` (the musl build checked on `node:22-alpine`); `src/pdf-import/` schemas, `pdf-parser.service.ts`, `pdf-renderer.service.ts`, `pdf-import-queue.service.ts`; the upload, list, detail, items, crop and cancel routes; `question:import`; the flag; the enums on `/api/config`; a `probe:pdf-import` script with a stand-in model.

**Exit:** the probe parses the three papers on the stack with the stand-in; items and crops written; answers and deletions match Phase 1.

### Phase 2b: API extraction and review

- [x] `POST /pdf-imports/preview` (Luna default, `PDF_IMPORT_MODEL`), the extract step with the checks and the Terra second try, spend from usage; accept with an edited payload, reject, `POST /pdf-imports/:id/accept-unflagged`; crops and the PDF removed 30 days after `done`.

**Exit:** the probe passes with the stand-in; one real Luna run on one paper within the preview's price; accepted items on the paper as drafts in number order.

### Phase 3: admin PDF extractor menu, list and upload (from the approved boards)

- [x] The PDF extractor main menu after Intelligence (U1), the list page in the Overview's style (U3, U4), the upload flow with its price step and dropdowns under their fields (U7), the Exam Papers row action; `apiPaths`, `pdfImportsApi.js`, `docs/features/pdf-import.md`; the drift and copy checks. The POC's pages under PYQs are removed.

**Exit:** an upload starts and its row shows progress on the stack.

### Phase 4: admin import review page (from the approved boards)

- [x] The review page as the paper editor reads (U8): the crop followed by the question in the quiet `QuestionContent`, with the writer's `QuestionSheet` as the quick edit (maths rendered), the tones to scan (U4), the segmented control (U6), the layout type where it helps (U9), flags, Accept, Reject with a reason, the soft Delete with a reason, Quick edit kept on the card until Accept, Undo, Stop, polling, Skipped with each number's reason and crop and Enter by hand, a guard against accepting a number the paper already holds (decision 0088). No Accept all: the owner withdrew it at the artboard's round 3 and again at the Phase 4 brief (every question is reviewed one by one), so the "Accept all unflagged" this line once named is not built. Built in `qbank-admin` on 2026-12-08 (its roadmap, Phase 4, D21) and walked on the stack, 50 of 50.

**Exit:** met on 2026-12-08: a reviewer walks one paper end to end on the stack; every accepted question is on the paper as a draft in number order; the checks pass.

### Phase 5: the local stack, the measurements and the deploy files

- [x] `qbank-admin/nginx.conf` `client_max_body_size` 2m to 5m; the API Dockerfile's `data/jobs/pdf-import` and the canvas build; the env keys in `qbank-deploy/README.md` and `.env.example` (where, whether needed, how to get); the flag on in the local stack only, `false` in the registry and on the server.
- [x] Three real papers (one per layout) on the prod-parity stack with the API heap capped at 400 MB; peak memory, CPU time a paper and spend against the preview recorded here, with a line on what the VPS needs before the flag goes on there.

**Exit:** the walk passes within the cap; the server deploy carries the code with the feature off.

### Phase 6: the pilot on the 54 papers, locally

- [ ] The reviewer imports all 54 on the local stack; the time a paper and the spend recorded; the second-try gate and the prompt tuned if the error rate warrants; the two unmarked papers imported with no answers and answered by the reviewer.
- [ ] The owner exports the bank to a new `data/dumb/` version; the next server deploy seeds it.

**Exit:** the measured table replaces the estimate; the papers are on the server through the seed.

## Risks and non-goals

**Risks.** Malayalam transcription errors (POC 2 measures them; review catches the rest). `@napi-rs/canvas` on Alpine (the fallback is poppler's `pdftoppm` in the image). Memory and CPU on the 2 GB box (never exercised there until the flag goes on; one page rendered at a time, one import at a time, off-request, measured under the 400 MB cap). The hand export to `data/dumb/` as the only road to production (the owner already does it for the intelligence bundles). A paper code already in the bank (the upload dialog shows it and lets the owner pick that draft paper). The POC branch drifting from the trunks while they move (it is never merged, so only the port in Phase 1 pays for it).

**Non-goals.** Entering skipped questions (match the following, figures, tables, diagrams) by any automatic means. Shree-Lipi to Unicode conversion. Batch mode (halves the cost, 24 hours; add it if the volume grows). Customers' own uploads. Scanned image-only PDFs (vision would read them, but the anchors need the text layer). Storing the English twin of a bilingual question. Anything in `qbank-writer` or the learner app.
