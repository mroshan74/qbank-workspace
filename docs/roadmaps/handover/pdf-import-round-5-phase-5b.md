# Handover: PDF extractor round 5, Phase 5b (extraction reads statements as printed)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 5b of the PDF extractor's round 5**. Read these first; the repo file is the authority:
- The roadmap, `qbank-api/doc/roadmaps/pdf-import-round-5.md`: Phase 5, its picks P5-1 to P5-5, and the "5b" boxes.
- The decision, `qbank-api/doc/decisions/0096-pdf-import-round-5.md`.
- Boards Q (the review card drawing statements as printed) and P on https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f.

**Where things stand.**
- **Phases 0 to 4** are complete and committed. Phase 4 is api `d919dec`, admin `2ea0b94e`, root `5d16f30`.
- **Phase 5a** is built: check `git log` in `qbank-api`, `qbank-admin`, `qbank-learner`, `qbank-writer` and the root, and if the owner has not given the word to commit it, ask first and stage only 5a's files.
  - **The question:** it carries `statementLabelStyle` (`roman`, `number`, `letter`; stored only when set, else worked out from the options by `statementStyleOf` in `qbank-api/src/questions/helpers/question-content.ts`, with the rule in `src/common/statement-labels.ts`), `afterStatements` (rich) with `afterStatementsPlain`, and up to six statements.
  - **Where it shows:** every PDF edition (`CODE_VERSION` 2), Telegram, the admin (the sheet's style control and After the statements line, the shared renderer, the paper editor), the learner and a learning note draw them.
  - **The model stages** add the after line only when present.
- **Phase 4b** (the booklet box as page furniture) comes after Phase 5 (P5-4).
- **The stack** runs this branch (api, web, learner, writer) on the owner's dev bucket. Rebuild it after every phase, the owner's standing word.

**Branch.** `pdf-import-round-5-2026-12`, in each repo's own folder (`qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer`, the root).
- No git worktrees, and no copies under `scratchpads/`.
- Stage only this phase's files, by name, and check the stat of every commit.
- No `sed -i` over a glob.

**What 5b does** (the roadmap's 5b box):
- **The parser:** `STATEMENT_RE` in `src/pdf-import/helpers/pdf-layout.ts` takes 1 to 6 and a to f (today i to vi and a to e), only indented past the question-number column, and records the style it saw. The lines after the last statement go to the draft's after line, not the stem.
- **The prompt:** `pdf-import-v5` (v4 frozen) adds `statementStyle` and `afterStatements` to the answer schema and tells the model to keep "Which of the above…" out of `question`. The `Draft` type in `helpers/transcribe.ts` carries both.
- **The checks:** `checkDraft` compares the model's statement count and style with the geometry's (a new check, a flag the admin names).
- **Accept** writes `statementLabelStyle` and `afterStatements` (`AcceptPdfImportItemSchema`, `QuestionsService.create`; the admin's `useItemEdits` sends them, and the review card's `QuestionContent` already draws both).
- **Measure** on the 54 papers with `pdf:probe` (no model): statements found by style, questions with an after line, nothing lost (5,400 of 5,400). Then a few Terra reads on v5 over questions with numbered statements and an after line (name the spend first; cents).

**How to run it:**
- **Open with a brief** (what, why, how, where it sits, its spend) and put any decision to the owner in the picker, recommended first. For example: does an after line the model reads but the geometry does not see count, or the other way round?
- **Check over HTTP** with the branch API on port 5055 over a copy of the stack's database (a script reading the stack's secrets with `docker inspect`, never printed). `probe:pdf-import` gains a check that an accepted statement question keeps its style and after line.
- **Stop only what you start** (a stopped Vite leaves its child: check the port), and drop the copy.
- **Docs in the same change:** API `doc/02-modules.md` and `doc/03-data-model.md` (the item's draft, the prompt v5); the admin's feature doc; the root's `INTEGRATION.md`.
- **Close:** tick the 5b box and the status header, rebuild the stack, report, write `docs/roadmaps/handover/pdf-import-round-5-phase-4b.md`, and **stop**. Commit only on the owner's word; nothing is pushed.
