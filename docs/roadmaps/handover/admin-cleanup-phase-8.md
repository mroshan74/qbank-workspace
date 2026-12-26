# Handover: Admin cleanup, Phase 8 (seed files out of git and the image)

Paste the block below into a fresh session to start Phase 8.

```
Start Phase 8 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-api, qbank-admin, qbank-deploy and the root.

Where it stands (2026-12-26): Phases 0 to 7 are done (7: content is seeded by dist/scripts/seed-content.js, a process of its own that bootstrap.mjs runs after seed-superadmin and apply-taxonomy; no route seeds). Check git log in the four repos first: if Phase 7 is still uncommitted, ask before starting. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 8, in this order:
- Copy qbank-api/data/dumb/ to a folder outside the repo BEFORE untracking it: switching branches would delete it. Check the copy by SHA-256.
- Commit a small data/seed-bundle.json (file, bytes, SHA-256, R2 key). The classification manifest stays in git. The unused questions.bulk.v3.json is dropped.
- Scripts seed:push, seed:pull and seed:verify over the ObjectStore (src/file-store/object-store.ts), under seed/ in the private bucket. An uploaded file is never overwritten: a change is a new version.
- SEED_DATA_DIR in both compose files mounts that folder on the seed service only. The step verifies every file, fetches missing ones from R2, and stops before any write if one is wrong. With no R2 keys, copying the folder by hand works.
- The export scripts write to the same folder. New settings go into both env examples commented out.
- Dockerfile: stop copying data/ and create the empty runtime folders with the right owner. .dockerignore excludes all of data/ but the two small files.

Where to look:
- API: decision 0103 (D3 to D6 are what this phase accepts; add "As built"), src/seeder/seed-files.ts (it refuses a folder outside the working directory: fine for a mount under /app, but the exports and seed:rehash-manifest now need the outside folder on a developer's machine), src/seeder/seed-manifest.ts, src/question-intelligence/intelligence-seed.service.ts and src/learning-content/helpers/learning-bundle.ts (every seed file's name is a constant there), src/scripts/seed-content.ts, export-questions-seed.ts, lc-export.ts and rehash-seed-manifest.ts, scripts/classify-question-seed.cjs, Dockerfile (COPY data, then a chown that rewrites the layer), .dockerignore, .env.example.
- The manifest lives in data/dumb/ beside the files it locks, and it stays in git while they leave: decide where it sits and what reads it. SEEDER_DATA_DIR is today's name and the roadmap says SEED_DATA_DIR: keep one, and say which.
- src/seeder/quiet-process.ts drops the bots, the OpenAI key and the alert addresses from the seed's process. It leaves the R2 keys, which this phase needs.
- Deploy: both compose files' seed service (mem_limit 1400m, the learning_content mount), scripts/bootstrap.mjs, deploy-latest.sh --seed (it stops the api for the seed), README.md ("What a seed needs", "Bootstrap a fresh database"), QUICKSTART.md, .env.example and .env.local.example (change both together, then scripts/check-env-examples.sh).
- qbank-api/data/ also holds local working folders that are not the seed's (jobs, learning-content, learning-content-walk 112 MB, paper-files). Leave them on disk; only keep them out of the image. Look before deleting anything there, and ask.
- Grep every repo for data/dumb before moving it.

Exit: the image is about 0.9 GB smaller (1.81 GB today); a fresh database seeds from an empty folder through R2 and from a hand-copied folder with no R2; a corrupted file is refused.

Uploading 326 MB to the owner's real R2 bucket is an outside action: check the scripts against the local S3 stand-in first (qbank-deploy, --profile s3), and ask the owner before the first real seed:push.

How to work:
- scratchpads/admin-cleanup-2026-12/phase-7/fresh.sh runs the real bootstrap.mjs in the branch's API image over a database of its own beside the stack's: DB=<name> IMG=<image> bash fresh.sh seed | hash | down; EXTRA adds docker options (a mount, a memory limit). a-h1.txt there is every collection's hash and count after a fresh seed. Compare counts across databases and hashes only within one.
- run-branch-api.sh there runs the branch API on port 5066 over a copy named qbank_ac7 (dropped; make a fresh one with mongodump | mongorestore inside qbank-local-mongo-1). checks.sh runs isolation alone and then the probes (isolation 500 of 500 after Phase 7); walk.mjs is the walk pattern, 20 seconds.
- API: build, lint:ci, probes and check:isolation (alone, with nothing else using that API). The admin changes only its roadmap in this phase. Never on the stack's own database. Never run down -v.
- Rebuild the stack's api with qbank-deploy/scripts/local.sh, one image at a time, and see that it starts and reads its volumes.
- Report, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; post nothing to a real Telegram channel; start no paid model run; never print .env files or R2 keys. Git history is not rewritten. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
