# Handover: Admin cleanup, Phase 7 (seeding is a script, not a page)

Paste the block below into a fresh session to start Phase 7.

```
Start Phase 7 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin, qbank-deploy and the root.

Where it stands (2026-12-26): Phases 0 to 6 are done (6: the taxonomy is view only; dist/scripts/apply-taxonomy.js applies the bundled one, and bootstrap.mjs runs it as a process of its own through runScript). Check git log in the four repos first: if Phase 6 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 7:
- API: a one-off seed-content script runs SeederService in its own process with every background worker off (queues, Telegram polling, watchdog and its start alert). It keeps the dry run, the unmatched questions refusal, SEED_FORCE and SEED_WITHOUT_CLASSIFICATION.
- The manifest re-hash becomes a script too. Remove SeederController and seeder:run.
- bootstrap.mjs runs the scripts in order. It no longer signs in, so it also works after the superadmin's password has changed.
- Admin: delete src/pages/data-seeder/, seederApi.js, and the route, nav, path, event and permission labels.

Where to look:
- API: src/seeder/ (the controller, the service, seed-manifest.ts, the bundles it restores), src/scripts/apply-taxonomy.ts and seed-superadmin.ts for the script shape, src/common/permissions.ts, package.json, decision 0103 (its D1 is accepted, "As built: D1"; accept the part this phase builds), doc/02-modules.md, doc/04-auth.md, doc/08-deployment.md. Both existing scripts use a bare mongoose connection; SeederService needs the Nest container, so find every OnModuleInit, OnApplicationBootstrap and interval that starts work and prove each is off.
- qbank-api/doc/to-dos/seed-restore-memory.md: the restore needs about 1 GB of heap. The seed container has no NODE_OPTIONS of its own; the exit asks for the measured peak in the runbook.
- Admin: src/pages/data-seeder/, App.jsx, src/components/sidebar/navConfig.js (with Seed Data gone, the Editors heading holds Taxonomy alone: say where you put it), src/utils/routeLinks.js, src/services/, src/events/listeners.js, docs/features/users-roles-permissions.md (names seeder:run as an example). No redirect for the old address (D9 of the app audit).
- Deploy: scripts/bootstrap.mjs, both compose files' seed service, .env.example and .env.local.example (change both together, then scripts/check-env-examples.sh), README.md, QUICKSTART.md. Never print .env.local.
- Grep every repo for seeder:run and the seeder routes before removing them.

Exit: a fresh database seeded this way matches one seeded the old way on every count the seeder reports; a repeat run changes nothing; peak memory measured and written in the runbook.

How to work:
- scratchpads/admin-cleanup-2026-12/phase-6/fresh.sh runs the branch's API image over a database of its own beside the stack's, with no key, no bot and no paid queue: up (its own API on port 5067), seed (the real bootstrap.mjs), hash (every collection's hash and count), tax, down (drops that database). seed-1.log, seed-2.log and fresh-counts-old-way.txt beside it are the old way's two runs and counts, to match. Ids made at seed time differ between databases, so compare counts across databases and hashes only within one.
- run-branch-api.sh there runs the branch API on port 5066 over a copy named qbank_ac6 (dropped; make a fresh one with mongodump | mongorestore inside qbank-local-mongo-1); walk.mjs is the walk pattern (three roles, two themes, about 90 seconds).
- Lint, build, check:copy, check:bundle and check:drift in the admin (CONFIG_URL=http://127.0.0.1:5066/api/config FLAGS_URL=http://127.0.0.1:5066/api/ofrep/v1/evaluate/flags pnpm check:drift --strict); the API's build, lint:ci, probes and check:isolation (496 of 496 after Phase 6; run it alone, with nothing else using that API). Never on the stack's own database. Never run down -v.
- Rebuild the stack's api, then web, with qbank-deploy/scripts/local.sh, one image at a time. Walk it at 127.0.0.1:8080 in Light and Black (the stored theme value is "black").
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The seed script must not poll Telegram or send the watchdog's start alert, also when the environment names real bots. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md, question-paper-pdfs-migration-start.md and homepage-rework-2026-12-phase-1.md) that are not this roadmap's.
```
