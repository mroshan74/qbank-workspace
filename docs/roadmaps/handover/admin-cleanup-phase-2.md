# Handover: Admin cleanup, Phase 2 (Telegram shows only when it is connected)

Paste the block below into a fresh session to start Phase 2.

```
Start Phase 2 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin and the root.

Where it stands (2026-12-26): Phase 0 (the docs) and Phase 1 (the editors follow Black) are done. Check git log in qbank-admin first: if Phase 1 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 2, by C3: Telegram is offered only where it can work.
- With no channel, an organization sees only Channels and Your Telegram. Templates appears once a channel is connected. Post history also stays if there are past posts.
- With no bot, customers see no Telegram group; the superadmin still does.
- Send to my Telegram, Add from Telegram and Make your own emoji are hidden until the person's own Telegram is linked. One exception: a premium emoji template can only be sent that way, so the dialog keeps its connect link there.

Where to look:
- API: GET /telegram/status in qbank-api/src/telegram/telegram.controller.ts gains hasChannel, hasPosts and linked, scoped to the caller's organization. Isolation checks for the new fields go in with it.
- Admin: canPostToTelegram in src/hooks/usePaperActions.js covers four places at once (PapersTableRow, BuilderPaperRow, PostToTelegramDrawerRow in both drawers). It checks only the permission today. Put one shared gate over useTelegramStatus (src/pages/integrations/hooks/useTelegramStatus.js), asked only with the permission and hidden while loading.
- src/components/sidebar/navConfig.js and the route guards follow C3. Refresh the status when a channel connects and when an account is linked or unlinked.
- Read the "Telegram contract" in INTEGRATION.md and update it in the same change.

Exit: walked in five states: no bot, not entitled, no channel, channel only, channel plus linked account.

How to work:
- Build, lint, check:copy and check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config) in the admin; build and the isolation check in the API on a copy of the stack's database.
- Rebuild the stack's api and web with qbank-deploy/scripts/local.sh and walk it at 127.0.0.1:8080. Make each state by answering the status request in the browser, or on a copy of the database, never by changing the real bot or a real channel.
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
