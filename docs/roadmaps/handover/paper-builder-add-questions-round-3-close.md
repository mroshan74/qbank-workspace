# Handover: Paper Builder and Add questions rework, round 3, closed

Written 2026-12-23, at the end of Phase 15. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D60), **complete**.

## Where things stand

- **Merged into the trunks on the owner's word on 2026-12-23**, as fast-forwards, with the branch `paper-builder-round3-2026-12` deleted in each:
  - `qbank-api` `master` `a349f94`
  - `qbank-admin` `master` `dec75ab3`
  - the root `main` `c90dd5e`, then the closing commit
- The stack's `api` and `web` are rebuilt from the trunks.
- **Nothing is pushed.** Deploy the API before the admin: the admin's empty draft and short draws need decision 0100's D6 and D7 on the server.
- **Phase 15's walk** ran on the stack rebuilt from the branch:
  - every phase walk again, 1,007 checks, all passing: 3a 106, 3b 60, 4 86, 5 84, 8 153, 9 160, 10 73, 12 96, 13 59, 14 130;
  - on a branch API over a fresh copy of the stack's database: `probe:paper-limits` 43 of 43, `probe:paper-builder-medium` 53 of 53, `check:isolation` 396 of 396;
  - every admin check green.

  Nothing was found to fix.

## What round 3 built

- **Phase 11 (`qbank-api`, decision 0100's D6 and D7).** A custom paper can be made with 0 to 100 questions and is published with 10. Every level's blueprint adds up to 100 over the subjects that level offers.
- **Phase 12 (D56).** New paper with no subject rows makes an empty draft, under the button Create empty draft. A total of 1 to 9 is allowed, with a plain line saying how many more it needs to publish.
- **Phase 13 (D50, D52 to D54, D57, D58).**
  - A rule's draw is topped up after Skip nearly the same.
  - Folded cards no longer say "4 options".
  - A card names its place one step below the filters.
  - Keys on the status bar shows or hides the key hints, and the title bar's keyboard icon opens the list.
- **Phase 14 (D49, D51, D55, D59, D60).**
  - One Preview for both sources, from `add-questions-modal/preview/`: the grip and drag are gone, Fold all works on both, one Where they go panel, Add from both.
  - An unticked pick stays greyed until Preview is left.
  - P opens Preview.

## Open, for the owner

- **383 shared questions have no classification.** They are the PDF extractor's pilot papers, published on 2026-12-20: 064/2025 (92), 109/2025 (95), 122/2025 (95), 174/2025 (100) and 233/2023 (1).
  - Find lists the newest first, so on All subjects its first 38 pages show cards with no subject to name. That is the right behaviour for an unclassified question (D53), but it reads as a fault.
  - The same questions cannot be found by subject or topic, and Build from rules never draws them.
  - **The fix: classify the five papers** from Pipelines › New run, which prices the run before anything is spent. It is a paid model run, so it is the owner's call.
  - Optional, separately: a muted "Not classified" on such a card, a small `QCard` change with its own copy line. Not built.
- **Deploy:** push and deploy the API first, then the admin.

## Prompt for the next session (if the classifier run is taken up)

```
Classify the PDF extractor's pilot papers that reached the bank unclassified.

Read first:
- docs/roadmaps/handover/paper-builder-add-questions-round-3-close.md (the "Open" section)
- qbank-admin/docs/roadmaps/pipelines-2026-12.md and qbank-admin/docs/roadmaps/ai-classifier-rework-2026-12.md (how a classifier run is started and reviewed)

Where things stand:
- 383 published System questions have no classification: 064/2025 (92), 109/2025 (95), 122/2025 (95), 174/2025 (100), 233/2023 (1), imported by the PDF extractor's Phase 9 pilot on 2026-12-20.
- In the Add questions window, on All subjects, their cards name no subject. They also cannot be found by subject or topic, and Build from rules never draws them.
- Everything is on the trunks. Nothing is pushed.

What to do:
- Count them again on the stack (qbank-local-mongo-1, classification.subjectId missing, status published).
- Open Pipelines > New run for the AI classifier over those five papers and read its price, in Batch and in Queue. Spend nothing until the owner says yes to the price.
- On the owner's yes, run it, review what waits in Review > Classifications, and check that the Add questions window's cards on All subjects now name a subject.
- Report the figures and what was spent. Commit nothing unless code or docs changed.
```
