# Handover: Admin cleanup, Phase 5 (remove paper promotion)

Paste the block below into a fresh session to start Phase 5.

```
Start Phase 5 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin and the root (qbank-homepage has the branch too, from Phases 4 and 4b; its files are as on its trunk, and it is not needed here).

Where it stands (2026-12-26): Phases 0 (the docs), 1 (the editors follow Black), 2 (Telegram shows only when it is connected), 3 (Download history off PYQs > Exam Papers) and 4 with 4b (Download history always shows; staff downloads are left out unless the organization includes them, decision 0102) are done. Check git log in qbank-api, qbank-admin and qbank-homepage first: if Phase 4b is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 5, by C4:
- API: delete POST /exam-papers/:id/promote, its DTO, promote() and mapQuestionsIntoSystemBank(). duplicate() refuses another organization's custom paper; copying an original paper still works.
- Admin: delete PromotePaperModal.jsx with its event, API function, path and menu item; hide Duplicate on a customer's paper.
- Keep question:promote and all of question submissions. The vendor's read-only Custom Papers page stays.
- Trim the promotion probe in check-organization-isolation.ts, keeping its vendor read checks, and add the Duplicate refusal. Amend decisions 0043 and 0044.

Where to look:
- API: src/exam-papers/exam-papers.controller.ts, exam-papers.service.ts (promote, mapQuestionsIntoSystemBank, duplicate), dto/paper-builder.dto.ts, and the comments in src/common/organization-scope.ts and permissions.ts.
- Admin: src/pages/exam-papers/components/modals/PromotePaperModal.jsx, ExamPapers.jsx, src/services/apis/examPapersApi.js, src/services/configs/apiPaths.js, src/events/listeners.js, src/hooks/usePaperActions.js.
- Grep every repo before removing the route (qbank-writer, qbank-learner, qbank-homepage and qbank-deploy as well).
- The isolation check uses the promoted System copy as its write control, so that control needs another System paper.
- Found in Phase 3, not fixed: a paper of a deleted organization has no organizationId, and the admin reads it as the vendor's own (ownsDocument). It bears on "hide Duplicate on a customer's paper".

Exit: isolation check green, a question submission still reaches the shared bank, no reference to paper promotion left in any repo's code.

How to work:
- Lint, build, check:copy, check:bundle and check:drift in the admin; the API's build, lint:ci, probes and check:isolation, on a copy of the stack's database. scratchpads/admin-cleanup-2026-12/phase-4/run-branch-api.sh runs the branch API on port 5066 over a copy named qbank_ac4 (make the copy with mongodump | mongorestore inside qbank-local-mongo-1); walk-4b.mjs beside it is the walk pattern.
- Run check:isolation alone, not beside another probe: they share the login rate limit, and it stops with a 429. Read its last line for the count, not only the exit code. It was 496 of 496 after Phase 4b.
- Rebuild the stack's api, then web, with qbank-deploy/scripts/local.sh, one image at a time: Docker Desktop crashed during a parallel build on 2026-12-26. Walk it at 127.0.0.1:8080 in Light and Black (the stored theme value is "black").
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing. This phase removes a route, so on the server the admin goes out with the API, straight after it.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
