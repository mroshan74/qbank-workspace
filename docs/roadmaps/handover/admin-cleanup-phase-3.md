# Handover: Admin cleanup, Phase 3 (Download history off PYQs > Exam Papers)

Paste the block below into a fresh session to start Phase 3.

```
Start Phase 3 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-admin and the root.

Where it stands (2026-12-26): Phases 0 (the docs), 1 (the editors follow Black) and 2 (Telegram shows only when it is connected) are done. Check git log in qbank-api and qbank-admin first: if Phase 2 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 3, in qbank-admin only: Download history comes off PYQs > Exam Papers.
- Remove the row menu item ("View download history"), the drawer row and their wiring.
- The shared dialog (src/modals/download-history/) stays: Paper Builder uses it.
- No API change. Making it an organization's choice is Phase 4; do not start it.

Where to look:
- src/pages/exam-papers/components/PapersTableRow.jsx (canViewDownloadHistory, onViewDownloadHistory), sections/PapersTable.jsx, hooks/useExamPapersTable.js (handleViewDownloadHistory) and components/modals/exam-paper-detail-drawer/ExamPaperDetailDrawer.jsx (DownloadHistoryDrawerRow).
- The same table serves other organizations' custom papers (Question Bank > External > Custom Papers). Check what the item did there before removing it, and say so in the report.
- Docs: docs/features/ and docs/arch/11-shared-atoms-manifest.md where they name the row or the menu item.

Exit: gone for the superadmin and a vendor admin; Analytics > Download history still works, and so does Paper Builder's.

How to work:
- Lint, build, check:copy, check:bundle and check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config).
- Rebuild the stack's web with qbank-deploy/scripts/local.sh and walk it at 127.0.0.1:8080 in Light and Black (the stored theme value is "black", not "dark"). Build one image at a time: Docker Desktop crashed during a parallel api and web build on 2026-12-26.
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
