# Handover: Paper Builder and Add questions, after Phase 1

Phase 1 (`qbank-api`) was built on 2026-12-22 on the branch `paper-builder-add-questions-2026-12`. It is in decision 0099.

**What the API now does:**
- `generate` and `sample-questions` take an optional `medium` and `organizationScope`.
- A subject the shared bank holds 99% or more in one medium keeps that medium. Today those are General English and Malayalam Language.
- Each bucket in a draw's reply names the medium it drew in.
- `POST /exam-papers/pool-counts` answers how many questions each subject, topic or subtopic could give.

**Checks:** `probe:paper-builder-medium` passed 53 of 53 and `check:isolation` 396 of 396. Both ran against the branch API on port 5055 over `qbank_pbm`, a copy of the stack's database. The launcher is `scratchpads/paper-builder-add-questions/tools/run-branch-api.sh`.

**Decisions taken during the phase (the owner, in the picker):**
- **D14:** the language rule reads the shared bank's split, cached for ten minutes.
- **D15:** the line is 99%, not 95%. At 95%, Geography, Current Affairs and Social Welfare would have counted as Malayalam-only.
- **D16:** New paper offers Malayalam or Any, not English.
- **D17:** English questions come in only through Add questions.
- **D18:** a row's number is capped at what the bank holds.

**Numbering:** decision 0098 belongs to another session's QFoundry credit work. Its `doc/roadmaps/qfoundry-credit.md` and its row in `doc/README.md` sit uncommitted in qbank-api's folder; leave them alone.

The prompt to paste into the next session:

```
Paper Builder and Add questions rework: boards A and E round 2, then Phase 2 (the admin's New paper).

Read first: qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (status, D1 to D18, Phase 2), qbank-admin/CLAUDE.md, and qbank-api/doc/decisions/0099-paper-builder-medium-and-source.md.

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees). Phases 0 and 1 are done; nothing pushed.
- Design canvas: https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP. Its tooling is in scratchpads/paper-builder-add-questions/ (node build.mjs <Board>, node preview.mjs <Board> key=val, then publish the project/ files).
- The API (Phase 1, decision 0099):
  - medium and organizationScope on POST /exam-papers/generate and /sample-questions;
  - the 99% language-subject rule;
  - each bucket's medium in the reply;
  - POST /exam-papers/pool-counts { medium?, organizationScope?, publishedOnly, verifiedOnly, bank?, excludeQuestionIds, selections: [{ subjectId, topicId?, subtopicId? }] } -> { data: { counts: [{ ..., medium?, available }] } }.
- To run the branch API over a copy: rebuild qbank-api (pnpm run build), copy the database (mongodump --db qbank | mongorestore --nsFrom qbank.* --nsTo qbank_pbm.* inside qbank-local-mongo-1), then bash scratchpads/paper-builder-add-questions/tools/run-branch-api.sh. The stack's own api is rebuilt from the branch after each commit.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder; never stage them.

What to do.
- First, boards A and E round 2 on the canvas, for D16 to D18:
  - New paper's Questions in becomes Malayalam | Any.
  - Each row's number is capped at its "of N" (no red short row; the "Short in English" state goes).
  - Build from rules shows Malayalam | English | Any with the same cap.
  - Preview each board locally, update the brief's decisions, and put the look to the owner in the picker. No code until it is confirmed.
- Then Phase 2 only (New paper as one flat dialog):
  - The roadmap's tasks: apiPaths and a service function for pool-counts, the medium sent as ml or none, the counts debounced per row and capped, the copy tab out and the link in, Purpose, opening the editor after Create (D6), and the toasts from board G.
  - Docs in the same change.
  - The walk on the stack as the superadmin, a vendor admin and a customer owner.
  - Tick the boxes.
- Decisions go to the owner in the picker, recommended first.
- Commit only on the owner's word, staging files by name, one commit a repo. Then rebuild the stack's web (and api if it changed) from the branch.
- End with a summary and the next handover (Phase 3, the Add questions window) filed in docs/roadmaps/handover/.
```
