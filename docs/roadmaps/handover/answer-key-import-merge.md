# Handover: Answer keys for unmarked papers, the merge

Written 2026-12-25, at the end of Phase 5. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`; decision `qbank-api/doc/decisions/0101-answer-keys.md` (D1 to D11).

## Where things stand

- **Every phase is committed on the branch `answer-key-import-2026-12`** in `qbank-api`, `qbank-admin` and the root (and the learner's and writer's drift manifests since Phase 2). Phase 5's are docs only, `qbank-api` 9a5a62c and root 6a07113 plus the box 2 commit after them. Nothing is pushed.
- **Phase 5 ran on the stack's own database** (P5-6). The scripts are in `scratchpads/answer-key-import-2026-12/walk5/`.
  - **110/2026:** the hold shown, nothing written; its 2 waiting questions are the owner's.
  - **092/2026:** keyed provisional, then final. Its check was decided (3 corrected, 2 removed), and its 100 questions sit in PYQs › Review, **unpublished, the owner's to publish**.
  - **086/2026:** keyed from its final key only and published with its 96 questions, no override.
- **Keys are not seeded** (P5-5, D11). Only the questions are backed up, through `pnpm run seed:export-questions`, which has not been run for these papers.
- **Two findings** are in `qbank-api/doc/to-dos/answer-key-phase-5-findings.md`:
  - Accept all let 13 misreads through on 092.
  - A tall formula's top lands in the crop above, on 086 (Q14, Q27, Q29 and Q58). Those four crops still show the cut, though their questions were saved with the print's text.

## The exit

The walk passes. What is left is **the owner's word to merge**: fast-forwards into `master` in `qbank-api` and `qbank-admin`, and into `main` in `qbank-learner`, `qbank-writer` and the root; then delete the branch, rebuild the stack from the trunks (`./scripts/local.sh up -d --build api web` in `qbank-deploy`), and push nothing. Deploy the API before the admin.

## The prompt for the next session

> Merge **Answer keys for unmarked papers** (`qbank-api/doc/roadmaps/answer-key-import.md`, decision 0101) on the owner's word. The branch `answer-key-import-2026-12` is in `qbank-api`, `qbank-admin`, `qbank-learner`, `qbank-writer` and the workspace root, each in its own folder.
>
> **Read first:** this handover (`docs/roadmaps/handover/answer-key-import-merge.md`), the roadmap's Phase 5, and `qbank-api/doc/to-dos/answer-key-phase-5-findings.md`.
>
> **Steps:**
> 1. Check each repo's branch is clean apart from other sessions' files: `qbank-api/doc/README.md`'s QFoundry credit row and `doc/roadmaps/qfoundry-credit.md`, and the root's other handovers.
> 2. Fast-forward each trunk (`master` in the api and admin, `main` in the others) and delete the branch.
> 3. Rebuild the stack from the trunks, and run `check:drift` in the admin, learner and writer.
> 4. Mark the roadmap complete, and update the root `CLAUDE.md` pointer and the API doc index.
>
> **Rules:**
> - Commit only on the owner's word, staging only this roadmap's files.
> - Push nothing.
> - No em dashes in what a reader sees.
> - Report what was done, then stop.
