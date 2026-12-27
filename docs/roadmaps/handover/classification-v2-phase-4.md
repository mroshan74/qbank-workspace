# Handover: Classification v2, Phase 4 (the test on a few papers)

Paste this into a new session:

> Do Phase 4 of `qbank-api/doc/roadmaps/classification-v2.md` (the test on a few papers), on the branch `classification-v2-2026-12` in every repo. Read that roadmap, decision `qbank-api/doc/decisions/0105-classification-v2.md` and `qbank-admin/docs/features/classification-v2.md` first.
>
> Open with a brief and put the open choices to me in the picker before anything is spent: which three papers (a 10th level, a degree and a technical one), the pass bar (the roadmap proposes subject right in 97% and topic in 93% of the Bank group, same-question pairs alike in 95%, under 6% sent to a person), and the price of each step.
>
> Then, in this order: score the `judge` half of the answer key once, v7 on GPT-6.1 Terra, by group (never tune on it, never score it twice); run the three papers through the real pipeline in Queue; run **one** Batch part of about 100 questions to measure how much of the prompt Batch reads from OpenAI's cache (about $0.20, or $1.12 with none of it cached); count how many questions reach a person and time a few on Review, Classifications; price the full run from those figures, Batch and Queue side by side.
>
> $5.63 of the $10 test budget is left and this phase should spend about $2. Never classify the whole bank. The stack's bank may have been wiped and rebuilt (5b, my step), so look before you test and do not reset it; if the three papers would lose filings I want kept, use a copy of the database.
>
> Watch for: `AI_TAGGING_QUEUE_ENABLED` has to be on for the run and back as it was after it; a Batch part took 21 to 23 hours before, so it finishes the next day; the second try waits for the first; 60 of the 200 answer key questions are on 174/2025 and 086/2026, which the rebuild drops until they are imported again.
>
> Tick the boxes, write the figures into the roadmap, update the docs, report and stop. Say plainly whether the bar is met and what you would change if it is not. Once the bar is met and I say so, merge the branch into the trunks and rebuild the stack from them; that is this phase's last box, since what follows is mostly data. Commit and merge only when I approve; push nothing.
