# Learning content, after the pilot: handover

Paste this into a new session to pick up learning content after the fresh build (decision 0093) closed.

---

Learning content's fresh build is complete. Its roadmap is `qbank-api/doc/roadmaps/learning-content.md`, whose status header says so, and Phase 9 (the pilot) closed on 2026-12-17. The work sits on the branch `learning-notes-2026-12` in six repos: qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer and the workspace root. Every repo is committed and nothing is pushed.

Read before anything else:
- the roadmap's status header and Phase 9: N1 to N23, the exit, the figures and the $20 ledger (about $5.47 spent);
- decision `qbank-api/doc/decisions/0093-learning-content.md`;
- `qbank-admin/docs/roadmaps/learning-content-ui.md`, Phase 9 and its rounds;
- the "Learning content contract (0093)" in `INTEGRATION.md`.

Where things stand on the local stack:
- All 21 pilot notes are published with their PDFs and text editions in R2 (`qfoundry-learning-dev`): Science and Technology and Geography, 17 drafted in the pilot plus the 4 exit notes.
- Bundle v1 is in `qbank-api/data/dumb/learning_*.bulk.v1.json`, with every file copied under `backup/v1/` in the bucket. A fresh seed restored it exactly, 184 of 184 rows.
- The figures:
  - review: about 1 minute a note (the clock counts active minutes only);
  - edits: one text edit in 336 blocks, one picture in five removed;
  - spend: $0.195 a note drafting, $0.155 in Batch against the reference's $0.153.

What is open, each the owner's to start:
1. **The deploy.** The branch was merged into every trunk on 2026-12-17 (fast-forwards; the branch deleted). The push is the owner's. Deploy the API before the admin. On a server:
   - the R2 keys must be set;
   - the `backup/v1/` objects must be in the server's bucket before a seed restores the bundle;
   - `learning-content` must be switched on after a fresh seed (it defaults off).
2. **Learner delivery** (A9) has no roadmap yet. Nothing in this build reaches `qbank-learner`.
3. **A run over a whole subject or the bank.** Before it:
   - revisit `DRAFT_ESTIMATE`'s 1.8 diagrams a note: Science and Technology asked for about 2.6, Geography 1.6;
   - keep runs in Batch: the watchdog now waits 24 hours and never starts direct calls by itself;
   - price it first and count it against the monthly budget.
4. **Not used in the pilot:** the note verdict ("as good as the format") and Reject on a picture (pictures were deleted instead). Ask the owner whether to keep, change or drop them before the whole-bank run.

How to work, unchanged:
- decisions go in the picker, the recommended one first;
- a design round on the canvas before any new screen (A13);
- one phase at a time;
- commit on the owner's word, naming the files staged, and rebuild the stack after each commit; never push;
- paid runs only on the owner's yes, priced first and entered in the ledger;
- check a note's live revision before writing to it;
- for anything that writes, use a copy of the database (`mongodump --archive --db=qbank | mongorestore --archive --nsFrom="qbank.*" --nsTo="qbank_<x>.*"` inside the mongo container) and drop it after;
- the stack's database also holds the PDF extractor's pilot mid-review, so back it up before any wipe;
- stop only the processes you started;
- pnpm only, and no em dashes in any string a reader sees.
