# Handover: Admin cleanup, Phase 9 (database backup)

Paste the block below into a fresh session to start Phase 9.

```
Start Phase 9 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-deploy, qbank-admin (its roadmap only) and the root.

Where it stands (2026-12-27): Phases 0 to 8 are done (8: the seed files are out of git and the image, in qbank-seed-data/ beside the repos, with seed:verify, seed:pull and seed:push over the private bucket). Check git log in the four repos first: if Phase 8 is still uncommitted, ask before starting. The seed files are in the development bucket (qfoundry-learning-dev) since 2026-12-27; the server's bucket has none yet, which is not this phase's work. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 9, in this order:
- scripts/backup-db.sh: mongodump as one compressed archive to the external folder and R2 (backup/db/), keeping the last 7.
- scripts/restore-db.sh: names the target, asks for confirmation, and refuses a database that is not empty unless forced.
- Runbook in README.md and QUICKSTART.md, with an optional cron line the owner may add. The archive holds personal data, so the bucket stays private.

Where to look and what to settle:
- qbank-deploy/scripts/deploy-latest.sh and local.sh for the house style (how they read .env, name the compose file and project, and refuse).
- README.md near its end says "MongoDB is Atlas, so database backups are Atlas's job, not this repo's": this phase changes that line.
- The server has no mongo container (Atlas), and the api image has no mongodump. The local stack has both in its mongo container. Decide where mongodump comes from on the server (a one-off container of the same mongo image is the likely answer) and keep its version in step with the database's.
- The external folder: Phase 8 used SEED_DATA_DIR for the seed files alone, and qbank-seed-data/ holds nothing else. A backup holds personal data, so give it a folder of its own with owner-only permissions, ignored by git in qbank-deploy and in the root. A new setting goes into both env examples commented out, then scripts/check-env-examples.sh.
- backup/ in the bucket already holds backup/v1/, learning content's bundle, which a seed needs. Pruning to the last 7 must touch backup/db/ alone, and only names the script itself makes.
- The R2 upload: ObjectStore in qbank-api (src/file-store/object-store.ts) is code in the api image; seed-push.ts shows its use, and putNew never writes over a taken key. It reads a whole file into memory, so check the archive's size first. If that means a small script in qbank-api, say so before writing it, since the roadmap names qbank-deploy only.
- Never put the connection string on a command line that ps shows, or in a log. mongodump takes --config with a file.
- A dump of a live database is not one moment in time without --oplog, which Atlas's shared tiers do not offer. Say so in the runbook.

Exit: the local stack backed up, restored into a second empty database, and document counts match for every collection.

How to work:
- Reading the stack's own database with mongodump is fine. Never write to it: restore only into a database of your own beside it (qbank_ac9_x in qbank-local-mongo-1), and drop only that one afterwards. qbank_ak, qbank_hr3, qbank_lc_scratch and qbank_pbm there belong to other work.
- scratchpads/admin-cleanup-2026-12/phase-8/hash.sh <db> prints every collection's count and hash, to compare the two.
- The R2 part is checked against the local S3 stand-in (qbank-deploy, --profile s3) first. Sending a backup to the owner's real bucket is an outside action with personal data in it: ask before the first one.
- Try the refusals: a target that is not empty, a wrong confirmation, an eighth backup, a failed upload that must not prune.
- Never run down -v. Nothing in this phase deletes data from a database.
- Report, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files, R2 keys or connection strings. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
