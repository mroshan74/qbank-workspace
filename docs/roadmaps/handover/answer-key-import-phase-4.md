# Handover: Answer keys for unmarked papers, Phase 4 (the admin)

Written 2026-12-24, at the end of Phase 3. Roadmap: `qbank-api/doc/roadmaps/answer-key-import.md`; decision `qbank-api/doc/decisions/0101-answer-keys.md` (accepted).

## Where things stand

- **Committed on the branch `answer-key-import-2026-12`:**
  - Phase 0: `qbank-api` `845d671`, root `ff568ad`
  - Phase 1: `qbank-api` `a5f2175`, root `83bd274`
  - Phase 2: `qbank-api` `edf779e`, `qbank-learner` `94d265c`, `qbank-writer` `fd9d128`, root `ccf9894`
- **Phase 3 (the publish gate) is built.** Its commits are on the owner's word.
- **What Phase 3 built:**
  - one rule in `qbank-api/src/common/paper-lifecycle.ts`: `isHeldByProvisionalKey`, `provisionalKeyRefusal(answerKey, { isSuperadmin })` and `provisionalKeyQuestionRefusal(answerKey)`
  - it holds `POST /exam-papers/:id/status` to published (from draft and from archived, P3-3), `POST /questions/:id/publish` and `POST /questions/publish-pending`
  - the superadmin's way past: the status route with `withProvisionalKey: true` records `answerKey.release { by, at }` and publishes in one request (P3-1); 403 for anyone else; ignored on a paper not held
  - applying another key rewrites the paper's summary without the mark (P3-2)
  - every paper reply carries `answerKey { keyId, kind, version, appliedAt, release? }`; the key history's `current` carries `release { by, byName, at }`
  - the admin's `src/lib/paperLifecycle.js` mirrors the three helpers word for word, and `publishBlockedReason(paper, count, { isSuperadmin })` puts the key's hold first, so the drawer, the row menu, Paper Builder and the editor already show the reason
- **Checks:** `probe:answer-keys` 57 of 57 (Part 3 is the gate, 17 checks), then `check:isolation` 396 of 396 on the same copy.
- `qbank-admin`'s `check:drift` still flags `PDF_IMPORT_MODE`, `PDF_IMPORT_COMPARE_DECISION` and the three answer key enums, until this phase mirrors them.
- Nothing is pushed.

## How to check against the branch API

As Phase 2's handover (`answer-key-import-phase-3.md`): the branch API from an empty scratch folder (never the repo folder, whose `.env.local` holds an OpenAI key, the R2 keys and a real SMS provider) on port 5055, over a copy of the stack's database made fresh each time (drop `qbank_ak` first, then `mongodump --db qbank --archive | mongorestore --nsFrom "qbank.*" --nsTo "qbank_ak.*"` inside `qbank-local-mongo-1`), `FILE_STORAGE=local`, every queue, Telegram's updates and the watchdog off. Run `check:isolation` directly (`node dist/scripts/check-organization-isolation.js` with `API_BASE_URL`, `SUPERADMIN_USERNAME`, `SUPERADMIN_PASSWORD`), not through `pnpm`, which reads `.env.local`. For the admin, point a dev server at it (`VITE_BACKEND_URL`) on its own port, or walk the stack rebuilt from the branch.

## The prompt for the next session

> Open Phase 4 of `qbank-api/doc/roadmaps/answer-key-import.md`, the admin, on the branch `answer-key-import-2026-12` in `qbank-admin` (and `qbank-api` only if a read-only field is missing), each in its own folder.
>
> **Read first:**
> - the roadmap's K5 to K20, Phase 2's and Phase 3's Done notes, and Phase 4's boxes
> - the approved boards on the PDF extractor canvas (https://claude.ai/artifact/TBpHfeu3zE3EppUPYrEN9f): AK-A to AK-D and every screen, AKW-01 to AKW-16, with their Today | With the change switch
> - `qbank-api/doc/02-modules.md`'s "Official answer keys" section (the routes, the check, the publish gate)
> - `qbank-admin/DESIGN.md` §6.13, `docs/arch/12-user-facing-copy.md`, and the built screens each board was measured on: Review › PDF drafts and its review page (List and Focus), compare mode's check (List and Focus), the upload dialog, the Exam Papers row menu and drawer with Download history, PYQs › Review, the paper editor's Publish
>
> **Start with a brief**, its decisions in the picker, the recommended option first, only where the boards leave something open (the boards are approved: build them as drawn). Then build Phase 4's boxes, one commit on the owner's word:
> - the key dialog from the review page head and the drawer's "…" menu, and the key in the upload dialog behind "Add the official answer key", off by default (K6, K16, AKW-03, AKW-06)
> - the row menu's Publish greyed with no line under it, for every reason (K19, AKW-10)
> - PYQs › Review on a held paper: Publish all and each Approve & publish greyed with `provisionalKeyQuestionRefusal`'s reason, and the dialog's "Also publish the exam paper" held (K13, K20, AKW-15)
> - the review page: no flag on a key-answered card, the key's option marked, the head naming the key and booklet, the mark-against-key flag (K9, K18), Accept all with its confirm, in List and Focus (AKW-04, 05, 07)
> - the check under Review › PDF drafts in compare mode's List and Focus, Correct all from the key and Remove all deleted (K14, AKW-08, 09)
> - the drawer's Official answer key row with View and its history dialog (K15, AKW-11, 13), Add official answer key in the "…" menu (AKW-12), and the superadmin's "Publish with the provisional key" link and confirm, sending `withProvisionalKey: true` (K12, AKW-14)
> - the enum mirrors (`check:drift` green), `check:copy` green, the docs in `docs/arch` and `docs/features`
>
> **Exit:** a walk on the stack rebuilt from the branch as the superadmin and a vendor admin.
>
> **Rules:** never compare a status inline; ask `paperLifecycle.js`. No em dashes in what a reader sees. Report what was done, then stop. Commit only on the owner's word, staging only this phase's files. Push nothing.
