# Handover: build learning content fresh, with the two POCs as reference

Paste everything below the line into a new Claude Code session started at the workspace root.

---

We are starting the **learning content** feature fresh: model-written, person-reviewed revision notes drafted from the bank in waves from a subject's note plan, reviewed in an editor, published as a PDF and a text edition. It has been built twice as a proof already. Neither is to be merged. This build starts from the trunks and uses them **as reference for the implementation and the code**: we keep what was proved, remove what was not needed, and iterate the design, navigation, upload and the rest, phase by phase, with a discussion round at the start of each phase.

## The references (read them, never merge them)

All pushed to GitHub. Read a file with `git show <branch>:<path>`; never check a reference branch out into the main folders, never merge it, never commit to it.

| Reference | Where | What it is |
|---|---|---|
| **POC 1** | branch `poc/learning-content` (root, `qbank-api`, `qbank-admin`); tag `poc/learning-content-2026-12-13` | Can the engine write revision notes worth selling? Ten questions (Q1 to Q10) answered with figures. Verdict **go**. |
| **POC 2, waves** | branch `poc/learning-content-waves` (root, `qbank-api`, `qbank-admin`); tag `poc/learning-content-waves-2026-12-14` | A subject planned whole and drafted in waves; the note as a chain (`notes-v5`). Its output (the owner's reviews, drafts, inputs, wave plans, checks, results page) is committed under `qbank-api/work/poc-notes/` on the branch (`80d1679`). |
| **The product build, closed as a POC** | branch `learning-content-2026-12` in all six repos | Phases 0 to 7c of a full build: the plan, the stored note, the drafting pipeline, the admin editor and review, the first wave, the PDF and text edition, storage on R2, staff upload. Every phase decision is recorded. |

The documents to read first:

- `qbank-api` `doc/decisions/0093-learning-content.md` (on `learning-content-2026-12`): the POC verdict, its figures for Q1 to Q10, the lessons L1 to L6, the cost model.
- `qbank-api` `doc/roadmaps/learning-content.md` (same branch): the whole build, phase by phase, with every decision the owner took (D1 to D14, F1 to F8, G1 to G8, H1 to H8, J1 to J7, K1 to K6) and every measured figure.
- `qbank-admin` `docs/roadmaps/learning-content-ui.md` and `docs/features/learning-content.md` (same branch): the admin surfaces, the picks P1 to P7 and D6 to D11, and what each walk checked.
- Root `docs/roadmaps/learning-content-poc.md` (on `poc/learning-content`) and `docs/roadmaps/learning-content-waves-poc.md` (on `poc/learning-content-waves`): the POC records with the owner's decisions D1 to D20 and W-D1 to W-D7.
- The design artboard from the build: https://claude.ai/artifact/DGNpzr7oG8nPjHkV4Zesna (11 boards: the menu, Plans, a plan, Draft notes, Notes, the editor, the English edition, the run drawer, the budget, the links back).
- Code worth porting, on `learning-content-2026-12`: `qbank-api/src/learning-content/` (`helpers/`, `prompts/`, `services/`, `pdf/`, `storage/`), `qbank-api/src/scripts/lc-*.ts` and `probe-learning-content.ts`; `qbank-admin/src/pages/learning-content/` (the editor under `note-editor/`). The POC scripts are on `poc/learning-content-waves` under `qbank-api/scripts/poc-notes/`.

## What the references proved (structured; check each against the source before relying on it)

**The content**
- Notes drafted from the bank are good enough to sell: in POC 1 the owner rated 7 of 8 notes as good as the sample; in the wave POC the first chain-form notes were approved as the product's form; in the build, the first wave's 25 notes were 25 of 25 "as good", 287 of 287 blocks OK, no wrong fact found.
- The note's form is a **chain** (`notes-v5`, W-D6): 3 to 5 sections in learning order, each leading to the next, one table at most, a diagram only where a step has something to see (W-D7). A list of separate boxes was rejected.
- Familiar spoken Malayalam, never coined words (D18); a closing block only when it ties to a fact in the note (D20); no everyday-item pictures (W-D5).
- Counts, previous-year questions and paper codes come from the bank, never from the model.

**The plan and the waves**
- A subject's **note plan** (topic notes by the syllabus, each question in exactly one; concept notes across subjects) made by GPT-6.1 Terra and checked in code: Science and Technology, 66 notes over 2,184 questions, 100% coverage, $0.18.
- Waves of about 25 notes, the next wave marked once the last is approved.

**Cost and time**
- Drafting: about $0.18 a note all in (0093 estimated $0.115 in Batch); the AI diagrams, about two a note, are half of it. Batch sometimes stalls for an hour before starting (once 46 minutes with nothing back); Queue always finished in minutes.
- Review: the owner reads a note as a whole document and flags issues where found, hence **Approve all** (F8).

**Pictures**
- Commons photos for real people, places and events; AI diagrams (gpt-image) for processes; illustrations on demand only.
- The photo check must not try to recognise a face: `lc-look-v1` dropped six portraits; `lc-look-v2` accepts one person's portrait from their article's lead image.
- Staff upload (K1 to K6): the owner's licences are None (the default), Own work, Public domain, With credit (only With credit is credited); the label is required, filled in from the file's name.

**The PDF and the text edition**
- `@react-pdf` in the API, Manjari and Inter (SIL OFL), loaded only on the first drawing (about 60 MB): 570 KB and 8 pages a note, about half a second to draw.
- No engine keeps Malayalam in a PDF's text layer in typed order (98% of letters present, 90% recoverable), so every PDF ships with a **Markdown text edition** (L3).
- Put the edition's own font first, or punctuation in the other font breaks a line with a dash.

**Storage**
- Published files in a private Cloudflare R2 bucket under one prefix a publish, reached with `aws4fetch`; the disk as fallback; no public host until delivery. Checked only on a stand-in (SeaweedFS; MinIO no longer publishes its image); **never on the owner's real bucket**.

**Traps hit on the way**
- A pinned dependency in `package.json` with a caret in the lockfile breaks `pnpm install --frozen-lockfile`, and so the Docker build.
- `@napi-rs/canvas` `loadImage` treats a missing file's path as a web address; check the file first.
- A test that fires hundreds of requests trips the API's per-address rate limit (429) and looks like missing pictures.
- The seed restore needs about 1 GB of heap; never cap the API at 400 MB while seeding.
- Spreading a Mongoose subdocument loses its fields; use `toObject()`.

## How we work

- **A fresh branch from the trunks** in every repo the work touches (`qbank-api` `master`, `qbank-admin` `master`, the rest `main`), named by the owner at Phase 0. If the main folders hold another session's work, use worktrees under `scratchpads/`.
- **Plan mode makes a new roadmap**, `qbank-api/doc/roadmaps/learning-content.md` on the new branch (the old one stays on the reference branch), with a Context section, decisions taken up front, phases of `- [ ]` tasks with exit criteria, risks and non-goals. Index it as the house rules say.
- **Every phase opens with a discussion round before any code**: a brief that says what the phase builds, why, how, and where it sits in the navigation (page, tab, drawer); what each reference did there and what it learned; the choices, each with options and a recommendation; the cost. The owner answers; the answers are recorded as that phase's decisions in the roadmap; only then does the work start. Topics that must each get their own round: **navigation** (where Learning content lives in the menus, Review, Pipelines), **design** (on the design canvas, an artboard approved before building, in the admin's existing look), **the note editor**, **pictures and upload**, **the PDF and the text edition**, **storage**, **the drafting pipeline and its cost**, **delivery** (deferred for now; the learner part waits).
- **Port, do not copy**: read a reference file, decide with the owner what stays, and write it again to the house rules of each repo (`CLAUDE.md` in each). Keep the measured behaviour; drop the scaffolding.
- One phase at a time; tick its boxes and update its docs in the same change; report and stop.
- **Commit only on the owner's word; push only when asked.** A push to `master` or `main` deploys.
- **Paid model and image calls only on the owner's yes**, priced first; the budget is $50 a month for learning content.
- No em dashes in anything a reader sees; `pnpm` only; the doc-sync rule in every repo.

## Suggested shape for the roadmap (for the Phase 0 discussion, not decided)

0. Discovery and the roadmap: read the references, list what to keep, drop and rethink, agree the phases.
1. Navigation and design: where everything lives, an artboard on the canvas.
2. The data model: the plan and the note (the chain form, three copies, review marks, pictures).
3. The note plan.
4. The drafting pipeline (Batch and Queue, the prompts frozen once sent, the checks in code).
5. The editor and review (Approve all, the reviewer's guide).
6. Pictures and upload.
7. The PDF and the text edition.
8. Storage (the volume, R2 on the owner's bucket).
9. The first wave, reviewed and published.

## Open items carried over

- **The R2 check** against the owner's own bucket was never run: it needs the bucket and its token (the steps are in `qbank-deploy/README.md` on `learning-content-2026-12`).
- **The GPT upload test** of the PDFs (about $0.10, five notes) waits for the owner's yes.
- **Wave 2**: 25 notes were drafted ($4.00) and never reviewed; they live in the local stack's database and in the reference branch's seed bundle (`qbank-api/data/dumb/learning_*.bulk.v1.json` with `data/dumb/learning-content/v1/`), with wave 1's 25 approved and published notes. The trunk's API does not know these collections; decide at Phase 0 whether the new build restores them.

Start with Phase 0: read the references, then open the discussion round.
