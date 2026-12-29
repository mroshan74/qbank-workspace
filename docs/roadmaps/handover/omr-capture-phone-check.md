# Handover: OMR capture, the phone check

The build is done and waits for the owner's word to commit. What is left needs real paper and real phones. Once it is committed and the stack's `api`, `web` and `learner` images are rebuilt, print the sheets, shade them, photograph them, then paste this into a new session:

> Do the open boxes of `qbank-learner/docs/roadmaps/omr-capture.md`: the test set of real prints and the phone checks. Read that roadmap, `qbank-learner/docs/features/omr-capture.md` and decision `qbank-api/doc/decisions/0107-omr-capture.md` first.
>
> My photos are in [folder]. For each sheet I have written the answers I shaded in [file]. Keep both out of git: the sheets carry a trace code.
>
> Read every photo with the reader in `qbank-learner/src/omr/` (the bench in `scratchpads/omr-bench/` shows how), and report by print, pen, phone and part: answers right, answers wrong, proper bubbles rejected, photos not found. The bar is no part in the wrong place, at least 99.5% of proper answers right on whole sheets and halves, and no proper bubble rejected.
>
> If the bar is missed, change `MARK_RULES` or `PHOTO_RULES` in `src/omr/readMarks.js` from what the photos show, never by loosening the check that the photo is clear, and run `pnpm check:omr` and the simulated photos again. Do not add any way to change an answer on the phone.
>
> Test against a database of its own, never the stack's. Tick the boxes, update the docs, report and stop. Commit only when I approve; push nothing. The flag `omr-capture` goes on only on my word.
