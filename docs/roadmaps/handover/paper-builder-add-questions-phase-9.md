# Handover: Paper Builder and Add questions rework, Phase 9 (the window in the Word style, boards I to K)

Written 2026-12-23, when Phase 8 was built. Roadmap: `qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md` (D31 to D45, and Phase 9).

## What Phase 8 did (qbank-admin)

- **New paper in three steps.** Details, then Subjects, then Review, with a stepper: a done step can be clicked to go back, and a later step opens only through Next (D44).
  - **Details:** More options is gone; its fields sit here.
  - **Subjects:**
    - no "of N" on a row;
    - a row past the bank turns red and is set to the ten below ("The bank has only 47 History questions in Malayalam. Set to 40.", D33);
    - the total shows as a bar out of 100, red with its reason past 100 or under 10, and Next stays shut;
    - Fill from the blueprint replaces the rows at once, with Undo on its line (D45).
  - **Review:** everything once, then Create, which opens the editor.
- **Publish held at 10.** `paperLifecycle.js` mirrors decision 0100, and every Publish now says when a custom paper needs 10. The editor's Publish is `blocked` rather than `disabled`, so its tooltip reason shows (a walk finding).
- **The checks.**
  - The Phase 8 walk passes 153 of 153 (`tools/phase8-walk.mjs`, which replaces `phase2-walk.mjs`).
  - The earlier walks pass again: 3a 106, 3b 62, Phase 4 86, and the Phase 5 walk 84 with its old New paper part switched off. Each walk's paper is now made with 10 questions and saved down to 3.
- **The commits.** Phase 8 is committed only on the owner's word. Nothing is pushed.

## The prompt for the next session

```
Paper Builder and Add questions rework, Phase 9 (qbank-admin): the Add questions window in the paper editor's Word style (boards I to K).

Read first:
- qbank-admin/docs/roadmaps/paper-builder-and-add-questions-2026-12.md (D31 to D45, Phase 9)
- boards I, J and K at https://claude.ai/artifact/8eTyC2ye4sRsYQcLxr5YbP#page-round-2 (their sources are in scratchpads/paper-builder-add-questions/src/I-Window.mjs, J-Card.mjs, K-Limit.mjs, r2.mjs and r2.css)
- qbank-admin/CLAUDE.md and qbank-admin/DESIGN.md
- the Add questions section of qbank-admin/docs/features/question-paper-editor.md

Where things stand.
- Branch paper-builder-add-questions-2026-12 in qbank-admin, qbank-api and the root, each in its own folder (no worktrees).
- Phases 0 to 8 are done. Nothing is pushed. The stack's api and web are built from the branch.
- Another session's uncommitted QFoundry credit files (decision 0098) sit in qbank-api's folder and the root, with two other handovers there. Never stage them.
- The walk tools are in scratchpads/paper-builder-add-questions/tools/:
  - phase3a-walk.mjs, phase3b-walk.mjs, phase4-walk.mjs, phase5-walk.mjs and phase8-walk.mjs;
  - measure-r2.mjs, which measured the editor beside the window.

What to do.
- Phase 9 only. Open with a short brief, and put any open decision to the owner in the picker, recommended first, before code.
- Build boards I to K as approved (D36 to D40), reusing the editor's own parts rather than copies: PanelHeader, the inspector primitives (Section, Row, Segment, the checkbox row), EditorSidebarRail's icon docks, the canvas backdrop and the word-theme tokens.
  - Sources on the left, like Layers.
  - A fixed Filters panel on the right, like the Question panel, never a bar that opens. Its sections: Find (Subject, Topic, Medium, From for a customer, Added by on Our questions) and Show (the four ticks, with the hidden count).
  - A Picked tab beside Filters on the right icon dock, at every width (D39).
  - The grey dotted canvas, with one question card drawn as the paper draws it in Find, Review and Preview: Malayalam at 16 and 15 px (D38), the whole question when unfolded.
  - The pager in the status bar's right end (D40), and Add n to paper as the ribbon's last button.
  - On Build from rules, a Rule settings panel (Questions in, From, Draw only, Skip) and in Preview a This draw panel.
  - The 100 limit (D31, D41; a custom paper only):
    - the status bar counts the room left;
    - a tick past the room greys out and says why where it was pressed;
    - Select this page greys when the page would overfill;
    - rules past the room turn the total red, with Preview shut;
    - the editor at 100 keeps Add questions greyed with its reason, as on an original;
    - an Undo of a delete that would make 101 is refused with the same words.
  - Keep every function the window has (the roadmap's parity list).
- Docs, in the same change:
  - docs/features/question-paper-editor.md
  - docs/arch/12-user-facing-copy.md
  - docs/arch/11-shared-atoms-manifest.md, for any atom shared or added
  - the roadmap's boxes and status
  - the root CLAUDE.md pointer and qbank-admin/docs/features/README.md
- Walk it on the stack's rebuilt web, as a vendor admin and a customer owner the walk makes and removes, Light only (D23), at 1280, 1440 and 1920:
  - every view of board I;
  - board K's three states;
  - the card's sizes.
  Then re-run phase3a, 3b, 4, 5 and 8 walks for regressions; their locators will move with the new layout, so update them where the layout changed and never where a behaviour changed.
- Run check:copy, check:drift, check:bundle, lint and the build.
- Commit only on the owner's word, staging files by name, one commit per repo. Then rebuild the stack's web.
- End with a summary and the Phase 10 handover (the walk and the merge), filed in docs/roadmaps/handover/, with its prompt in the reply.
```
