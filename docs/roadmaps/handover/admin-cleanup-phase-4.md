# Handover: Admin cleanup, Phase 4 (Download history as the organization's choice)

Paste the block below into a fresh session to start Phase 4.

```
Start Phase 4 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin and the root, and cut from main in qbank-homepage.

Where it stands (2026-12-26): Phases 0 (the docs), 1 (the editors follow Black), 2 (Telegram shows only when it is connected) and 3 (Download history off PYQs > Exam Papers) are done. Check git log in qbank-admin first: if Phase 3 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 4, by C1 and C2 and decision 0102 (proposed; accept it in this phase):
- API: Organization.downloadHistory, off by default, read on GET /organizations/me, written by PATCH /organizations/:id under organization:update.
- API, while off: the history and trace lookup routes refuse a customer, and the summary and usage counts leave staff out. Move the staff rule (learnerDownloadsClause in exam-papers.service.ts) to one shared helper so every figure agrees.
- Admin: a Download history switch in Settings > Organization. The menu, the route, the quick link, Paper Builder's row and drawer, and the editor's hint follow it. When on, a customer's page shows staff copies by default.
- Homepage: the line on reviewing the workspace's download history says it can be switched on.
- The vendor (System) always has it. Every copy is still recorded and trace codes are still issued.

Where to look:
- Paper Builder is now the only opener of the per-paper dialog: sections/BuilderPapersTable.jsx (canViewDownloadHistory) and components/modals/builder-paper-detail-drawer/BuilderPaperDetailDrawer.jsx.
- The menu and routes: src/components/sidebar/navConfig.js, src/App.jsx, src/pages/dashboard/components/AdminQuickLinks.jsx. The editor's hint: question-paper-editor/components/modals/settings/WatermarkSection.jsx.
- Phase 2's gate, useTelegramAccess, is the pattern for a menu and routes that follow the organization's state.

Exit: a probe takes one staff and one learner copy. Off: only the learner's is counted everywhere and the routes refuse. On: both show, including copies taken while off. The vendor is unchanged, and trace codes are still issued.

How to work:
- Lint, build, check:copy, check:bundle and check:drift in the admin; the API's build, probes and check:isolation, on a copy of the stack's database.
- Rebuild the stack's api, then web, with qbank-deploy/scripts/local.sh, one image at a time: Docker Desktop crashed during a parallel build on 2026-12-26. Walk it at 127.0.0.1:8080 in Light and Black (the stored theme value is "black").
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing. Deploy the API before the admin.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
