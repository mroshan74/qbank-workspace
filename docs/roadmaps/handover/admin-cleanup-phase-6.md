# Handover: Admin cleanup, Phase 6 (the taxonomy is view only)

Paste the block below into a fresh session to start Phase 6.

```
Start Phase 6 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin and the root, and in qbank-deploy, which joins now: cut the branch there from main.

Where it stands (2026-12-26): Phases 0 (the docs), 1 (the editors follow Black), 2 (Telegram shows only when it is connected), 3 (Download history off PYQs > Exam Papers), 4 with 4b (staff downloads left out of Download history unless the organization includes them) and 5 (paper promotion removed; another organization's custom paper is never copied) are done. Check git log in qbank-api, qbank-admin and the root first: if Phase 5 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 6:
- API: a new taxonomy:apply script applies the bundled taxonomy only when its content differs from the active version. It reports what it did and is safe to repeat. bootstrap.mjs runs it in place of the HTTP call, which closes today's gap for an existing database.
- API: remove POST /taxonomy/import, POST /taxonomy/seed, PATCH /taxonomy/:id/activate, the diff route, their dead service code and the taxonomy:update permission. All other reads stay (pickers, classifier, review).
- Admin: delete src/pages/taxonomy/. Taxonomy becomes one menu link to the viewer, which loses Open Editor and shows the active version and its date.
- Deploy docs: drop SEED_TAXONOMY_FORCE; give the update and rollback steps (roll back by restoring the file in code and applying it).

Where to look:
- API: src/taxonomy/ (taxonomy.controller.ts, the service, data/taxonomy-seed.json), src/common/permissions.ts (TAXONOMY_UPDATE), src/scripts/ for the script shape, package.json, doc/02-modules.md, doc/07-future-work.md items 4 and the bootstrap's taxonomy revision, doc/08-deployment.md, decision 0047 (the version is the classification contract), doc/taxonomy/local-seed-classification.md. Read 0047 before writing the script: the questions import compares the active version with the bundled revision.
- Several scripts and probes read the taxonomy (check-organization-isolation, probe-ai-tagging-runs, probe-paper-builder-medium, probe-paper-limits, probe-subject-block): grep for the routes going away.
- Admin: src/pages/taxonomy/, src/pages/taxonomy-view/ (sections/HeaderActions.jsx has Open Editor), App.jsx, src/components/sidebar/navConfig.js, src/utils/routeLinks.js, src/services/apis and apiPaths.js, src/events/listeners.js. No redirect for the old address (D9 of the app audit).
- Deploy: scripts/bootstrap.mjs (step 3), .env.example and .env.local.example (change both together, then scripts/check-env-examples.sh), README.md, QUICKSTART.md. Never print .env.local; it names SEED_TAXONOMY_FORCE in a comment.
- Phase 7 replaces the rest of bootstrap.mjs's HTTP calls, so keep the taxonomy script a one-off process it can reuse.

Exit: a fresh database seeded; a second run changes nothing; an edited file applies as a new version; the viewer and every subject picker walked.

How to work:
- Lint, build, check:copy, check:bundle and check:drift in the admin (check:drift against a branch API: CONFIG_URL=http://127.0.0.1:5066/api/config FLAGS_URL=http://127.0.0.1:5066/api/ofrep/v1/evaluate/flags pnpm check:drift --strict); the API's build, lint:ci, probes and check:isolation, on a copy of the stack's database, never on the stack's own. scratchpads/admin-cleanup-2026-12/phase-5/run-branch-api.sh runs the branch API on port 5066 over a copy named qbank_ac4 (make a fresh copy with mongodump | mongorestore inside qbank-local-mongo-1); walk.mjs beside it is the walk pattern.
- Seed the fresh database into a database of its own name beside the stack's. Never run down -v.
- Run check:isolation alone, not beside another probe: they share the login rate limit, and it stops with a 429. Read its last line for the count. It was 496 of 496 after Phase 5.
- Rebuild the stack's api, then web, with qbank-deploy/scripts/local.sh, one image at a time: Docker Desktop crashed during a parallel build on 2026-12-26. Walk it at 127.0.0.1:8080 in Light and Black (the stored theme value is "black").
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
