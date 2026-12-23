# Handover: Paper Builder and Add questions rework, round 3, Phase 14

Written 2026-12-23, at the end of Phase 13. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (round 3, D47 to D58).

## What Phase 13 did (`qbank-admin` `cb488162`)

- **The draw topped up (D50).** `drawRules` in `rules-step/hooks/useAutoBuilder.js` draws, loads and drops the near copies (`rejectNearDuplicates`). Then each rule asks again for as many as it lost, leaving out every id drawn so far (the skipped ones too), up to three rounds (`TOP_UP_ROUNDS`). `generate` and both of Draw again's asks use it, and Draw again's fallback to the old questions leaves out everything the first ask drew.
- **The card (D52, D53, D57).**
  - A folded `QCard` shows the chevron alone, with no "4 options".
  - `placeOf` (`browse-bank-tab/helpers/bankFilters.js`) names the subject when every subject shows, the topic when one subject is chosen, and nothing when a topic is chosen.
  - Review has no filters, so its cards name the subject alone (D57).
  - `RulesPreview` passes each rule as the filters, so a subject-only rule's cards name their topic.
- **The keys (D54, D58).**
  - The status bar's **Keys** is the PDF review's `KeyHintsToggle`, and switches the keys on the buttons: the ribbon's Ctrl Enter and Review's F, both now marked `data-key-hint`.
  - The window has its own choice, `qpe-add-questions-keys` (`ADD_QUESTIONS_KEY_HINTS`). The status bar puts it on `<html>` while the window is open and takes it off on close.
  - The title bar's keyboard icon opens the list of keys (`FocusKeys` with `icon`), and so does `?`.
  - `useKeyHints` and `useKeyHintsOnPage` take a `storageKey`. The PDF review keeps its default.
- **Walks** (on the stack's `web` rebuilt from the branch):
  - `scratchpads/paper-builder-add-questions/tools/phase13-walk.mjs`, 59 of 59, as a vendor admin and a customer owner, Light, 1440.
  - Each walk paper holds 60 Renaissance in Kerala questions that each have a near copy in the bank, found by `tools/phase13-twins.mjs` with the browser's own rule.
  - Every draw and every Draw again gave 5 of 5, none nearly the same, and 11 of 12 draws needed a top-up.
  - The earlier walks again: 3a 106 of 106, 3b 62 of 62, Phase 4 86 of 86, Phase 5 84 of 84, Phase 9 154 of 154. Phase 9's "4 options" check and its Review "History · ..." check moved to D52 and D57.
- **Checks:** lint (no errors, the 9 warnings already on `master`), the build, `check:copy`, `check:bundle` (270.6 KB of 350) and `check:drift` (95 groups) pass.
- **Docs:** `docs/features/question-paper-editor.md`, `docs/arch/11-shared-atoms-manifest.md`, `docs/arch/12-user-facing-copy.md`, `src/index.css`'s comment, the roadmap and the root pointer.
- **Learned:**
  - The newest 383 bank rows are PDF imports not yet classified, so with no subject chosen Find's first pages name nothing. A walk searches "Kerala" to bring classified cards from several subjects.
  - Each rule's Preview shows three cards until "n more" opens it, so a walk counting lines must open it.
  - At a 0.3 share of near copies, three rounds of top-up leave about a 1-in-25 chance that a draw of 5 is still short. If a real draw comes up short, that is the cause.

## The prompt for the next session

```
Paper Builder and Add questions rework, round 3, Phase 14 (qbank-admin): one Preview for both sources (D49, D51, D55).

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D47 to D58, Phase 14)
- qbank-admin/CLAUDE.md, qbank-admin/DESIGN.md §6.13, and the root CLAUDE.md pointer for this roadmap

Where things stand:
- Branch paper-builder-round3-2026-12 in qbank-api, qbank-admin and the root, each in its own folder (no worktrees).
- Phases 11 (the API), 12 (New paper's empty draft) and 13 (the draw topped up, the cards and the keys) are committed. Nothing is pushed. The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files sit in qbank-api's folder and the root, with other handovers. Never stage them.

What to do, Phase 14 only:
- Open with a short brief, with any new decision in the picker, recommended first.
- D51: Find then Preview. The bank's Review step becomes a Preview drawn as the rules' Preview is.
  - Cards with a tick and the number each pick will take; a tick off takes a pick out.
  - Fold all and Unfold all.
  - A panel with the count and where they go.
  - Add on the Preview in both sources.
  - The grip, the drag to reorder and As picked go; picks land in the order picked.
  - Where: review-step/ (ReviewStep, ReviewCard, WherePanel) folded into a shared Preview with rules-step/components/RulesPreview.jsx and DrawPanel.jsx; window/components/WindowRibbon.jsx (ReviewCommands); AddQuestionsModal.jsx.
- D49: the state stays apart. useBankSelection and useAutoBuilder keep what they hold; only the Preview is shared. This draw's rule counts and Replace all stay on a draw only.
- D55: the ribbon's line "Drawn from the rules you set; nothing is in the paper yet" goes, and Preview gains Fold all and Unfold all.
- Keep D53 and D57 as Phase 13 built them: a pick's card names its subject, and a rule's card is one step below its rule (placeOf). Mark any new key hint data-key-hint (D54).
- Docs: docs/features/question-paper-editor.md, docs/arch/11-shared-atoms-manifest.md, docs/arch/12-user-facing-copy.md, the roadmap's boxes and status, and the root CLAUDE.md pointer.
- Walk on the stack rebuilt from the branch (qbank-deploy: ./scripts/local.sh up -d --build web), as a vendor admin and a customer owner the walk makes and removes, in Light (D23), at 1280, 1440 and 1920. Check:
  - Find then Preview and Rules then Preview drawn alike;
  - no grip;
  - Fold all in both;
  - Add from both;
  - the room and the 100 limit as in Phase 9.
  Then run the Phase 3a, 3b, 4, 5, 9 and 13 walks again (scratchpads/paper-builder-add-questions/tools/), moving the Review checks to Preview and only checks whose rule changed.
- The admin's lint, build, check:copy, check:drift (CONFIG_URL=http://127.0.0.1:8080/api/config) and check:bundle. Never run prettier on an admin file.
- Commit on the owner's word only, staging by name; rebuild the stack's web from the branch. Nothing is pushed.
- End with a summary and the Phase 15 handover in docs/roadmaps/handover/, with its prompt in the reply.
```
