# Handover: PDF extractor round 5, after Phase 9b

Phase 9b (the pilot's findings fixed, picks P9b-1 to P9b-9) was built and checked on 2026-12-20 on the branch `pdf-import-round-5-2026-12` in `qbank-api`, `qbank-admin`, `qbank-learner` and the root. What remains of round 5 is the commit, the owner's open checks, and the merge.

The prompt to paste into the next session:

```
Finish the PDF extractor's round 5. Read these first; the repo files are the authority:
- The roadmap, qbank-api/doc/roadmaps/pdf-import-round-5.md: the status header, Phase 9 ("The pilot as run", its open boxes) and Phase 9b (picks P9b-1 to P9b-9, its boxes and figures).
- The findings note, qbank-api/doc/to-dos/pdf-import-round-5-phase-9-findings.md, including its last section (what stays open).
- Decision 0096's amendment of 2026-12-20, and the Phase 9b block of the "PDF import contract" in the root's INTEGRATION.md.

Where things stand.
- Phases 0 to 9 are committed on `pdf-import-round-5-2026-12`. Phase 9b is built and checked; whether it is committed is in the roadmap's status header (it waited for the owner's word). Nothing is pushed.
- Prompt `pdf-import-v8` is current (v7, which gave the model the English page, was dropped after its 49-question sample). A stem asking for the right word, form, sentence or sandhi raises `spelling_question`; roman labels are drawn in capitals where the options cite capitals (`CODE_VERSION` 4); compare mode refuses a change of medium (`mediumDiffers`).
- The stack runs the branch's `api`, `web` and `learner` with 9b. Its bank holds the pilot's four new papers (out of any seed export until the owner reviews them) and the two old papers corrected in place.

What is left, one step at a time, each on the owner's word:
1. If 9b is not committed yet: commit it, one commit a repo, staging only its files by name (api, admin, learner, root), then rebuild the stack's changed services.
2. The owner's open checks from Phase 9: the Telegram quiz report and PDF post on the development bot, one file in Acrobat; and the screens not yet walked: the Table tag on Review > Explanations, learning content's panels, the writer app's save of one of its own questions, and 9b's two new review pills and the capital labels in the admin and the learner.
3. The owner's review of the four new papers (174/2025 Q72 holds the reviewer's slip സുരജ് for the print's സൂരജ്), then their seed export if the owner wants them in it.
4. The merge into the trunks: master in qbank-api and qbank-admin, main in qbank-learner, qbank-writer, qbank-deploy and the root (check repos.json); fast-forwards where possible; the branch deleted. Deploy order: the API first, then the admin and the learner.
```
