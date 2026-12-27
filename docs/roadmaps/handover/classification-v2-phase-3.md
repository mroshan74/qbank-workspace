# Handover: Classification v2, Phase 3 (the admin)

Paste this into a new session:

> Do Phase 3 of `qbank-api/doc/roadmaps/classification-v2.md` (the admin), on the branch `classification-v2-2026-12`; cut it from `master` in `qbank-admin`. Read that roadmap, decision `qbank-api/doc/decisions/0105-classification-v2.md` and the "Classification v2" note in `INTEGRATION.md` first: the note lists every field, filter and answer that changed.
>
> Open with a brief and put the open choices to me in the picker before any code. The pages keep their design, so no boards. The choices I expect: how names, kinds and years look on the question drawer and the review card; the order of a paper's cards now that nothing is sorted by confidence; how the two reads are shown when they disagree; what bulk confirm offers in place of the percentage; what Quality draws in place of the confidence bars; and where the list of the same question filed in two places goes (`GET /intelligence/filed-apart`; Review is the likely home).
>
> Broken in the admin until this phase ships: a paper's cards on Review, Classifications (it asks for `sort=confidenceAsc`, a 400), the "Least sure first" and "Most sure first" sorts (`least_sure`, `confidenceAsc`, `confidenceDesc`), Confirm suggestions (it sends `minConfidence`, which is ignored, so only `exact` rows are confirmed, and reads `skippedBelowThreshold`), Quality's bars (`confidenceBuckets`), the question form's and the inspector's keywords (dropped on save), the gate in New run and the second try step (`confidenceThreshold`). The Taxonomy page still reads `tags` and `tagPolicy`; take them out of the admin, then out of the API's answer in the same phase.
>
> The stack's bank may have been wiped and rebuilt with no classification (5b, my step), so look before you test, and do not reset it. To see the new fields on screen, import stand-in answers into a copy of the database, as `qbank-api/src/scripts/probe-classification-v2.ts` does, or read a few questions in Queue (about $0.002 each). $5.63 of the $10 test budget is left. Never classify the whole bank, and never score the `judge` half before Phase 4.
>
> `check:drift` is red in the admin until `answerKind` and `classificationFit` are mirrored and `questionSort` loses the two confidence values.
>
> Tick the boxes, update the docs, rebuild the stack, walk it as the superadmin, a vendor admin and a customer owner in Light and Black, report and stop. Commit only when I approve; push nothing.
