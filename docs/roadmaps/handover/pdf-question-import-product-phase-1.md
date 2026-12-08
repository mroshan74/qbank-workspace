Start Phase 1 of the PDF question import's product track in qbank-api: the probe and the figures on the trunk. API code only, no module, no routes, no admin.

The plan is qbank-api/doc/roadmaps/pdf-question-import.md. Read its status header (Phase 0 complete, the boards approved on 2026-12-08), "What the product track builds, against the POC", the decisions table (P1 to P11, U1 to U9) and Phase 1 itself, then skim Phases 2a and 2b so you know what the helpers must serve next. The verdict with the measured table is qbank-api/doc/decisions/0088-pdf-question-import.md. The POC record is the workspace root's docs/roadmaps/pdf-question-import.md (POC 1 and POC 2 hold the figures Phase 1 must reproduce).

Work on the branch pdf-question-import in qbank-api, cut from master and already carrying Phase 0's commit 7c3e336. Check `git status` first: doc/api-spec/environments/local.yml is the owner's uncommitted file, leave it alone. The same branch exists in qbank-admin and the root; neither changes in this phase.

The POC is frozen at the tag poc/pdf-question-import-2026-12-08 on the branch poc/pdf-question-import: never commit to that branch and never merge it. Read it with `git show poc/pdf-question-import-2026-12-08:<path>`. Port these as they are, with their comments, into the same paths on the trunk branch:
- src/pdf-import/helpers/pdf-document.ts, pdf-layout.ts, pdf-marks.ts, paper-header.ts, pdf-render.ts, malayalam-normalise.ts, math-fields.ts, transcribe.ts
- src/pdf-import/prompts/pdf-import-prompt.ts (the prompt pdf-import-v1 and the presets luna, terra, stand-in; a sent version is frozen, so v2's changes from decision 0088 wait for Phase 2b)
- src/pdf-import/pdf-import.constants.ts (PDF_IMPORT_ESTIMATE 1,109 prompt and 173 completion tokens a question, PDF_IMPORT_DEFAULT_PRESET terra, the queue constants)
- src/scripts/pdf-import-probe.ts, and the `pdf:probe` line in package.json
- the dependencies as the POC pinned them: pdfjs-dist 5.7.284 and @napi-rs/canvas pinned to the exact version pdfjs resolves as its optional dependency (0.1.100 in the POC); check the lockfile holds one copy of the canvas package, or every fill fails with "not a valid enum value of type CanvasFillRule"
Leave out of this phase: the module, the service, the controller, the DTOs, the schemas, the queue service, probe-pdf-import.ts, the enums, the permission, the flag, the Dockerfile line. They are Phases 2a and 2b.

Pitfalls the POC hit, so you do not hit them again: pdfjs detaches the buffer it is given, so scanPdf and PdfRenderer.open copy it first; prettier turns \uXXXX escapes into literal invisible characters, so the Malayalam normaliser builds its constants with String.fromCharCode; the lint rules no-control-regex, no-misleading-character-class and the unsafe-any rules on pdfjs's annotation objects need the typed AnnotationData the POC wrote; `pnpm run pdf:probe -- <file>` passes the `--` through, so run `node --env-file-if-exists=.env --env-file-if-exists=.env.local dist/scripts/pdf-import-probe.js <file>` after `pnpm run build`.

Then reproduce the POC's figures, with no database and no model:
- the 54 papers in C:\00 FILES\PSC_ARCHIVE\NEW_PAPERS\VOCABSPEDIA: 5,400 of 5,400 questions found, 4,930 answers and 139 deletions placed, 1 mark unplaced, 1,083 of 1,085 bilingual questions agreeing across their two pages; about 1.5 s a paper
- the three hand-checked papers, 066 (Malayalam only), 003 (bilingual, facing pages) and 120 (English only): every answer and deletion and the same flags as the POC's JSON under qbank-api/work/pdf-import/<paper>/ (git-ignored, still on disk), compared with the probe's --out
- `--crops` on 066 writes 100 pictures of about 1,104 by 195 px; `--transcribe stand-in` runs the whole reading path and spends nothing. Do not run a real preset in this phase: Phase 2b's stack walk is where the key is spent.
Record the figures in the roadmap's Phase 1 box as measured, not copied.

Docs in the same change: tick Phase 1 in qbank-api/doc/roadmaps/pdf-question-import.md and update its status header; the `pdf:probe` line in qbank-api/CLAUDE.md's "Build, run, test" and in ARCHITECTURE.md's run commands; the helpers table in doc/02-modules.md as a "PdfImport helpers (Phase 1; the module comes in Phase 2a)" section, ported from the tag's PdfImportModule section with the module parts left out; the root CLAUDE.md pointer's last sentence (Phase 1 done, Phase 2a next). Run `pnpm run lint` and `pnpm run build`.

Rules that hold: decision 0088 and P1 to P11 stand (geometry sets the answer, one question a call to GPT-6.1 Terra, deleted and non-text questions skipped with a logged reason, maths as LaTeX, Malayalam in the bank's conventions). One phase a session: open with a short brief (what, why, how), take the owner's discussion, then do Phase 1 alone, tick its boxes, report and stop. Commit only on the owner's yes, one commit; nothing is pushed, because a push deploys. Do not read qbank-deploy/.env.
