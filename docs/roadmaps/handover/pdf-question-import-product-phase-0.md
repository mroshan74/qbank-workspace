Start the product track of the PDF question import: Phase 0, docs, research and the artboard. No UI code in this phase.

The plan is the workspace root's docs/roadmaps/pdf-question-import.md. Read:
- its status header: the POC is complete and its verdict is go;
- the decisions taken up front (P1 to P11) and the Malayalam conventions table;
- "The owner's UI direction for the product track" (U1 to U9), which binds this phase and the two admin phases;
- the "Product track" phases, Phase 0 above all, and Phases 3 and 4 so the artboard covers what they will build;
- the POC track's figures under POC 1 to 4, for what was measured.

The verdict with the measured table is qbank-api/doc/decisions/0088-pdf-question-import.md: read it whole, including "What the product track changes".

The POC is frozen at the tag poc/pdf-question-import-2026-12-08 in this root repo, qbank-api and qbank-admin, on the branch poc/pdf-question-import. Never commit to that branch and never merge it. Read it with git show poc/pdf-question-import-2026-12-08:<path>. What to read there:
- qbank-api: src/pdf-import/ (the module, the pure helpers under helpers/, the prompt under prompts/), src/scripts/pdf-import-probe.ts and src/scripts/probe-pdf-import.ts, doc/02-modules.md's PdfImportModule section and doc/03-data-model.md's two collections.
- qbank-admin: src/pages/pdf-imports/ (the POC's list, upload dialog and review page: what they do, not how they look), src/services/apis/pdfImportsApi.js, docs/features/pdf-import.md with its "Known gaps".

The product track works on the trunks: cut a branch pdf-question-import from master in qbank-api and qbank-admin and from main here before the first change, as the earlier roadmaps did; the trunks stay untouched until the owner merges. Check each repo's trunk is clean and where it stands first (the root may be on another docs branch with the owner's own uncommitted changes: leave those alone).

The house process for this phase is the one the admin's reworks used: research, then an artboard of every component on the design canvas, then code only once the owner has approved the boards. Read qbank-admin/docs/roadmaps/intelligence-explanations-2026-12.md as the model (its Context, Research, Decisions, Picks and Phase 0 sections), and the memory notes on the design canvas (DesignSync reads a design project; design changes go through the canvas). Also read qbank-admin/CLAUDE.md's hard rules and DESIGN.md §6.13 (no showpieces, restyled shadcn, "not vibe coded"), docs/arch/12-user-facing-copy.md (no em dashes, plain business words), docs/arch/08-layout-navigation.md (how a main menu is declared and gated), and the two reference pages the owner named:
- Analytics › Overview, src/pages/analytics/AnalyticsOverview.jsx and its parts: the shell, the tiles, the quiet amount of text (U3).
- Integrations › Post history, src/pages/integrations/post-history/: the coloured key words that make a row scan (U4).
Also the question paper editor, src/pages/question-paper-editor/, for how a paper reads down the page (U8), and the Explanations and Concepts toolbars for UNDER_THE_FIELD on a select (U7).

What this phase delivers, in order:
1. The docs: qbank-api/doc/roadmaps/pdf-question-import.md takes over the product track from the root file (the root keeps the POC record and points there); the "PDF import contract" section in INTEGRATION.md (the permission question:import, the flag pdf-question-import, the routes, the three enums, the seed export as the road to production); the root CLAUDE.md pointer refreshed; everything indexed where its folder's docs are indexed.
2. The research (U2): how PDF upload, extraction and import screens are done where it is done well (document processing and OCR review tools, data import wizards, side-by-side verification), with what each gets right and wrong for a person reading print against a draft, written into the admin's roadmap file for this feature (qbank-admin/docs/roadmaps/pdf-extractor-ui.md) with a short table of the patterns and a recommendation each.
3. The artboard on the design canvas, drawn from the local stack's real imports where it helps (the stack has four imports of papers 066, 003, 120 and 011 from the POC walks; the stack's flag pdf-question-import is on, the compose superadmin signs in): the PDF extractor main menu after Intelligence (U1) and its list; the upload flow with its price step, the dropdowns under their fields (U7); an import's page with its summary, one segmented control, no tabs (U6); the review as crop then question down the page (U8), coloured to scan (U4), the layout type where it helps (U9); Skipped with reasons; the empty states; Light and Black. Say less on every board (U3, U5): no repeated labels, no figure twice. Give the recommended picks first where a choice is open, as the Explanations rework did, and put the boards' links and picks into the admin's roadmap file.
4. The brief to the owner: the research findings, the boards and the open picks. Then stop and wait for the approval. Phase 1 (the probe ported to the trunk) and the API phases may start on the owner's word; Phases 3 and 4 only after the boards are approved.

Rules that hold through the product track:
- Decision 0088 and P1 to P11 stand: geometry sets the answer, one question a call to GPT-6.1 Terra, deleted and non-text questions skipped with a logged reason, maths as LaTeX, Malayalam in the bank's conventions, a price before the paid click, drafts on a draft original paper, the vendor only, the flag off on the server.
- What the product track changes, from the decision: the prompt's v2 (a bare arithmetic line and a degree sign stay text; a list of pairs is not a table), the writer's QuestionSheet on the review card, Accept all unflagged, undo, counts recounted per question, and a guard against accepting a number the paper already holds.
- One phase a session, the brief first, the owner's discussion, then the work; tick the boxes, report and stop. Commit only on the owner's yes. Nothing is pushed, because a push deploys.
- The stack is the test bench (127.0.0.1:8080; its API container needs OPENAI_API_KEY passed at recreate for a real reading and refuses Start without it; the stand-in preset spends nothing). Do not read qbank-deploy/.env.
