# Handover: Classification v2, Phase 2 (the prompt, the fields and the review rule)

Paste this into a new session:

> Do Phase 2 of `qbank-api/doc/roadmaps/classification-v2.md` (the prompt, the fields and the review rule), on the branch `classification-v2-2026-12` in `qbank-api` and the workspace root; cut it from `main` in `qbank-learner` and `qbank-writer` for their drift manifests. Read that roadmap, decision `qbank-api/doc/decisions/0105-classification-v2.md` and `qbank-api/doc/taxonomy/classification-v2/README.md` first.
>
> Open with a brief and put the open choices to me in the picker before any code: the list of answer kinds, how a name is matched to a concept, one id a question (D5), fit in place of confidence (D7), and the same-question list (D9).
>
> If `answer-key.json` still has pending rows, ask me for `classification-v2-marks.json` and merge it first. The prompt is tuned on the `tune` half only; the `judge` half waits for Phase 4.
>
> The taxonomy is `2026-12-27-v2`. Ids are only added; `taxonomy:build-seed` refuses anything else.
>
> Phase 5a is built: the seed is back to `questions.bulk.v3.json`, two files, and seeds only with `SEED_WITHOUT_CLASSIFICATION=1`. I may already have wiped the stack and be adding papers on it (5b and 5c), so look before you test: do not reset the stack, do not switch its classifier, question intelligence or learning content queues on, and do not classify anything on it. Confirmed same-question pairs are gone after the wipe, so test D9 on pairs a probe makes.
>
> Spend: under $0.50 in this phase, in Queue, of the $5.85 left. The stack's api holds the OpenAI key, so run writing probes against a copy of the database with a keyless second api. Never classify the whole bank.
>
> One box came out of Phase 1: a pattern snapshot must go stale when a new taxonomy is applied.
>
> Tick the boxes, update the docs, rebuild the stack, report and stop. Commit only when I approve; push nothing.
