# Handover: Admin cleanup, Phase 10 (the walk and the merge)

Paste the block below into a fresh session to start Phase 10.

```
Start Phase 10 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin, qbank-deploy, qbank-homepage and the root.

Where it stands (2026-12-27): Phases 0 to 9 are done (9: scripts/backup-db.sh and restore-db.sh in qbank-deploy, checked against the local S3 stand-in; no backup has gone to a real bucket). Check git log and git status in every repo first: if Phase 9 is still uncommitted, ask before starting.

Phase 10:
- Every changed screen as superadmin, vendor admin, customer owner and member, in Light and Black, on the stack rebuilt from the branch. All probes, check:drift, check:copy, lint and builds.
- Merge into the trunks on the owner's word.

Where to look:
- Each phase's walk is in scratchpads/admin-cleanup-2026-12/phase-1 to phase-9. Run them again rather than writing new ones, then cover what they leave out (the member role above all).
- What changed on screen: the paper editor, Add questions and the note editor in Black (1); the Telegram menu and paper actions (2); Exam Papers' and Custom Papers' menus and drawers (3); Settings > Organization > Staff downloads, Download history, Overview, the Dashboard, Plan and usage (4, 4b); paper actions without Copy to shared bank (5); Taxonomy as one viewer (6, 7); no Data Seeder page (7).
- Phases 8 and 9 have no screen. For 9, scripts/backup-db.sh --local --no-upload is enough: without --no-upload it sends a real backup to the bucket in .env.local. The scripts refuse a name of another shape, so test only on databases of your own.
- The homepage's branch should hold no change left (Phase 4b put its line back): check, and say so. Another branch, homepage-rework-2026-12, is other work: leave it alone.
- Look at whether a trunk moved since the branch was cut (2026-12-26) before promising a fast-forward.

How to work:
- Probes run against a branch API over a copy of the stack's database, never the stack's own. qbank_ak, qbank_hr3, qbank_lc_scratch and qbank_pbm in the mongo container belong to other work.
- A walk cleans up only what it made itself.
- Report the walk, then stop. Commit and merge only on the owner's word, staging only this roadmap's files. Push nothing. After the merge, rebuild the stack from the trunks.
- Deploy order for the report: the API, then the admin straight after (removed routes in Phases 5 to 7, new fields in 2 and 4). The server's bucket needs the seed files before its next seed.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never run down -v; never print .env files, keys or connection strings. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
