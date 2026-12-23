# Handover: Paper Builder and Add questions rework, round 3, Phase 13

Written 2026-12-23, at the end of Phase 12. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D56).

## What Phase 12 did (`qbank-admin`)

- **New paper makes an empty draft (D47, D56).** Subjects left blank is the empty draft:
  - the total bar reads "An empty draft. Add questions in the editor; it needs 10 to be published.";
  - Review drops the subject table, Questions in and Questions;
  - the button reads Create empty draft, and the toast "Empty draft created.".
- **A total of 1 to 9** is allowed with a plain line ("It needs 10 questions to be published. Add 5 more in the editor."). Over 100 is still refused in red, with Next shut.
- **The code:** `useGeneratePaperForm` (`totalRefusal`, `totalNote`, `validateSubjects`), `SubjectsStep`'s total bar, `ReviewStep` and `GeneratePaperModal`.
- **7th Level** fills 100 from the API's blueprint (Phase 11).
- **Walks:**
  - `scratchpads/paper-builder-add-questions/tools/phase12-walk.mjs`, 96 of 96, as three roles, Light at 1440 and 1920, Black at 1280.
  - Phase 8's walk again, 153 of 153, its two checks under 10 moved to the new rule.
- **Checks:** lint, build, `check:copy`, `check:bundle` and `check:drift` pass.
- **Docs:** `docs/features/paper-builder.md`, `docs/arch/12-user-facing-copy.md`, the features index, the roadmap and the root pointer.
- **Two things learned:**
  - The admin's `.prettierrc` does not match how its files are written, so never run prettier on an admin file: it rewraps the whole file.
  - 7th Level's label is "7th Level (LGS)".

## The prompt for the next session

```
Paper Builder and Add questions rework, round 3, Phase 13 (qbank-admin): the draw topped up, the cards and the keys (D50, D52 to D54).

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D47 to D56, Phase 13)
- qbank-admin/CLAUDE.md, qbank-admin/DESIGN.md §6.13, and the root CLAUDE.md pointer for this roadmap

Where things stand:
- Branch paper-builder-round3-2026-12 in qbank-api, qbank-admin and the root, each in its own folder (no worktrees).
- Phases 11 (the API) and 12 (New paper's empty draft) are committed. Nothing is pushed. The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files sit in qbank-api's folder and the root, with other handovers. Never stage them.

What to do, Phase 13 only:
- Open with a short brief, with any new decision in the picker, recommended first.
- D50: a rule's draw and Draw again are topped up after Skip nearly the same (rejectNearDuplicates).
  - Ask again for what the skip removed, leaving those ids out, up to three rounds, so a rule gets its count whenever the bank can give it.
  - Where: rules-step/hooks/useAutoBuilder.js (generate, drawAgain, load) and helpers/autoQuery.js.
- D52: a folded QCard no longer says "4 options" (src/pages/question-paper-editor/components/QCard.jsx).
- D53: a card names the subject when the filters show every subject, the topic when one subject is chosen, and nothing when a topic is chosen. In Preview the same, read from the rule. This amends D46.
- D54: in the Add questions window, the status bar's keyboard button (WindowStatusBar, "Keys") shows and hides the key hints on screen, and the title bar's keyboard icon opens the list of keys. The PDF review's Focus does this already (R6-P24; look at its FocusKeys and how it toggles the hints).
- Docs: docs/features/question-paper-editor.md, docs/arch/12-user-facing-copy.md, the roadmap's boxes and status, and the root CLAUDE.md pointer.
- Walk on the stack rebuilt from the branch (qbank-deploy: ./scripts/local.sh up -d --build web), as a vendor admin and a customer owner the walk makes and removes, in Light (D23). Check:
  - a rule of 5 on a paper holding near copies of bank questions gives 5 of 5, and Draw again 5 each time;
  - the card's tags on all subjects, on one subject and on a topic;
  - no "4 options";
  - the hints on and off from the status bar, and the list from the title bar.
  Then run the Phase 3a, 3b, 4, 5 and 9 walks again (scratchpads/paper-builder-add-questions/tools/), moving only checks whose rule changed.
- The admin's lint, build, check:copy, check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config) and check:bundle. Never run prettier on an admin file.
- Commit on the owner's word only, staging by name; rebuild the stack's web from the branch. Nothing is pushed.
- End with a summary and the Phase 14 handover in docs/roadmaps/handover/, with its prompt in the reply.
```
