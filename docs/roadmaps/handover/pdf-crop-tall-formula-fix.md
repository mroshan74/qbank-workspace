# Handover: the PDF extractor's crop cuts the top off a tall formula

Written 2026-12-25, after the answer keys roadmap's Phase 5 pilot found it. The finding is in `qbank-api/doc/to-dos/answer-key-phase-5-findings.md` (its second section). No roadmap owns the fix yet.

## What was found

086/2026 is an English paper, mostly mathematics, read on the stack on 2026-12-25 with GPT-6.1 Terra on prompt `pdf-import-v8`. Every one of its 96 read crops was compared with its draft. Four questions whose first line is a tall formula lost the formula's top to the crop above:

| Q | The draft had | The print has | The missing part sits at the foot of |
|---|---|---|---|
| 14 | a 2 × 3 matrix | the 3 × 3 matrix, first row `-2 0 0` | Q13's crop |
| 27 | `$\int_{0} x\ln x\,dx$` | upper limit 1 | Q26's crop |
| 29 | `$\int_{0} f(x)\,dx$` | upper limit 2a | Q28's crop |
| 58 | exponents read as `\ldots` | exponents 3 and 2 | Q57's crop |

The model read what it was shown and raised no flag on three of the four. Accept all would have taken them.

Their questions were accepted with the print's text, and 086/2026 is published. Their stored crops still show the cut. The crops are on the stack, and copies are in `scratchpads/answer-key-import-2026-12/walk5/crops86/` (`q13.png` with `q14.png`, `q26.png` with `q27.png`, `q28.png` with `q29.png`, `q57.png` with `q58.png`).

## Where the cut is made

In `qbank-api/src/pdf-import/helpers/pdf-layout.ts`, in `analyseLayout`'s loop over a page's anchors (about line 1172), a question's region starts at its number's own top:

```ts
const top = spanTop(a.span) + 1;
const bottom = i + 1 < anchors.length ? spanTop(anchors[i + 1].span) + 1 : band.bottom;
```

`spanTop` is the number glyph's top (`s.y + max(s.height, 6)`), and the question above ends at the same line. Anything on the question's first line that rises above its number, such as an integral's upper limit, a matrix's top row or a power over a bracket, lands in the previous region.

Other code reads these regions too, so a change ripples:
- the crops and the page draws (`pdf-render.ts`)
- the text layer's read (`regionText`, `contentIn`, `contentBottom`)
- each field's box (`fieldBoxes` in `pdf-fields.ts`, decision 0097, stored all or none)
- the furniture strip (`furnitureInRegions`)
- the hand crop (`recrop`, round 5 Phase 4, `geometry.parts`)

## What to know before starting

- **Measure first, free.** Run `pnpm run pdf:probe -- <folder> --crops` (after `pnpm run build`) over two sets:
  - the 54 annotated papers the round 5 probe uses, in `C:\00 FILES\PSC_ARCHIVE\ALL_PAPERS`
  - the unmarked question papers in `C:\00 FILES\PSC_ARCHIVE\KEYS` (`86-26 qp.pdf`, `qp 92-26.pdf`, `qp 109-26.pdf`, `qp 110-26.pdf`)

  Count the questions whose first line has text or drawn paths above the number's top. Then check what must not change: 5,400 of 5,400 questions found on the 54, every answer and deletion as before, and the furniture count (`--furniture`, 0 crop boxes holding page furniture since round 5's Phase 1). No model, no cost.
- **A precedent:** round 5's Phase 4b (the booklet box) changed regions and left imports made before with their crops (P4b-1). Such an import can be mended by a hand recrop.
- **The rules in `qbank-api/CLAUDE.md` hold:**
  - Geometry sets the answer, and the model only transcribes.
  - A field's boxes are all or none.
  - A prompt that has been sent is frozen. This fix should need no prompt change.
- **Probes to rerun after the change:**
  - `pnpm run pdf:probe` on the 54, 5,400 of 5,400
  - `probe:pdf-import` and `probe:pdf-compare`, each against a branch API over a copied database; `probe:pdf-import` reads a few questions with the real model, about $0.08
  - `probe:paper-downloads`, if the page draw changes
- **The admin** reads `geometry.parts` and `geometry.fields` (the List's print beside the draft, Focus's row by row, the crop dialog). Check those screens on an import read after the fix.

## The prompt for the next session

> Fix the PDF extractor's crop cutting the top off a tall formula, found in the answer keys pilot on 086/2026, in `qbank-api` (and in `qbank-admin` only if the review screens need it).
>
> **Read first:**
> - this handover, `docs/roadmaps/handover/pdf-crop-tall-formula-fix.md`
> - the finding, the second section of `qbank-api/doc/to-dos/answer-key-phase-5-findings.md`
> - `qbank-api/src/pdf-import/helpers/pdf-layout.ts` (`analyseLayout`'s anchor loop, `spanTop`, `contentBand`, `regionText`) and `pdf-fields.ts` (`fieldBoxes`)
> - decisions 0088 (geometry sets the answer), 0096 (round 5: crops, furniture, the hand crop) and 0097 (field boxes, all or none)
>
> **First measure, free:** `pnpm run pdf:probe -- <folder> --crops` over the 54 annotated papers in `C:\00 FILES\PSC_ARCHIVE\ALL_PAPERS` and the unmarked question papers in `C:\00 FILES\PSC_ARCHIVE\KEYS`. Find how many questions have text or drawn paths on their first line above the number's top, and confirm 086/2026's Q14, Q27, Q29 and Q58 are among them.
>
> **Then a brief**, its decisions in the picker, recommended first. They include:
> - where it is recorded: a small roadmap of its own in `qbank-api/doc/roadmaps/`, or a phase on the round 5 roadmap
> - the rule for a region's top, for example the first line's tallest glyph or drawn path within a limit above the number, measured against the line above
> - whether imports made before keep their crops (round 5's P4b-1) or 086/2026's four are recropped by hand
> - whether a sample is read again with the model to check the drafts (a cost to name)
>
> Then build it on a branch cut from the trunks, each repo in its own folder, no worktrees.
>
> **Exit:**
> - the probe finds 5,400 of 5,400 on the 54, with answers, deletions and furniture unchanged
> - the tall-formula questions are cropped whole, 086/2026's four among them
> - `probe:pdf-import` and `probe:pdf-compare` pass against a branch API over a copied database
> - the review screens checked on an import read after the fix
>
> **Rules:**
> - Never compare a status inline; ask the helpers.
> - No em dashes in what a reader sees.
> - Report what was done, then stop.
> - Commit only on the owner's word, staging only this work's files (`qbank-api/doc/README.md` holds another session's uncommitted QFoundry credit row).
> - Push nothing.
