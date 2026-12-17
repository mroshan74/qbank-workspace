Continue the question drawer rework in qbank-admin: start Phase 1, the header and the footer.

The plan is qbank-admin/docs/roadmaps/question-drawer-2026-12.md. Read:
- its status header;
- every decision, D1 to D20 (D2, D6, D7, D9, D11 and D20 above all);
- the Phase 1 section, and Phases 2 and 3 so this phase leaves them nothing to undo;
- the before and after table, and the risks and non-goals.

The approved artboard is https://claude.ai/artifact/VwtFtqPPLTNpYnD9Er29NU (round 3). Read its boards A, B, G, H, I and J with the claude-artifacts tools (read_file on project/*.dc.html). Where the roadmap and the artboard disagree, the artboard wins on the look and the roadmap on the data.

Done so far:
- Phase 0 (the research, D1 to D20 over three rounds, the artboard approved on 2026-12-17) is committed on the branch question-drawer-2026-12: qbank-admin 4a8a15c8, and the workspace root's commit that holds this file.
- Nothing is pushed.

Work in the branch question-drawer-2026-12, which already exists in qbank-admin and the root.

What Phase 1 builds (no API change):
1. The header, through AppDrawer's `header` prop as ConceptDrawer does (src/pages/review/concepts/components/concept-drawer/ConceptDrawer.jsx):
   - the title read from the resolved paper (`source.exam.examName`), else `source.name`. Today a draft whose question has no `source.name` shows no title at all.
   - one line under it ("Exam paper · 2023 · Q 25 · Degree")
   - the status badge and a close button (aria-label "Close")
   - a chip row: medium, Verified or Checked by organization, Asked before. The checks badge leaves the header (D6).
2. The footer:
   - pickPrimaryQuestionAction() beside buildQuestionActions in src/pages/questions/helpers/questionActions.js, per D7:
     - draft: Publish, or Send for review where the caller cannot publish
     - pending: Publish
     - published: no primary move, with Move to draft to edit as the one button
     - archived: Move to draft
     - deleted: Restore
   - Run intelligence and Offer to shared bank join the helper's moves, behind their gates today.
   - The footer is More (the shared ActionMenu) … Edit, then the primary move. Delete goes last in More, in red.
   - No footer when no move is offered. The mutations move out of DetailDrawerFooter.jsx into hooks/useQuestionDrawerActions.js.
3. The docs in the same change: docs/features/question-management.md, docs/arch/07-modals-drawers.md, and docs/arch/11-shared-atoms-manifest.md for the helper's new caller. Tick the roadmap's boxes.

Also read:
- qbank-admin/CLAUDE.md, all of its hard rules: emitter-driven modals, logic in hooks, shadcn first, plain copy, toasts through @/lib/toast. Then DESIGN.md §6.13 and docs/arch/12-user-facing-copy.md (no em dashes in visible copy; run pnpm check:copy).
- The drawer as built, under src/pages/questions/components/modals/question-detail-drawer/: QuestionDetailDrawer.jsx, DetailDrawerHeader.jsx, DetailDrawerFooter.jsx and hooks/useQuestionDetailDrawer.js.
- The row menu's moves, in src/pages/questions/helpers/questionActions.js, and their callers QuestionsTableRow.jsx and QuestionCard.jsx.
- The paper lifecycle rules in src/lib/questionLifecycle.js.

How to work:
- Open with a short brief: what, why, how, and where it sits.
- Put any open point to the owner in the interactive picker, the recommended option first.
- Build only Phase 1, then stop. Do not start Phase 2.
- Verify on the prod-parity stack (http://127.0.0.1:8080). Either rebuild the stack's web from the branch with qbank-deploy/scripts/local.sh up -d --build --no-deps web, or drive the dev server against the stack's API.
- Check as the superadmin, a vendor admin, a writer and a customer owner. Check a draft, a pending, a published, an archived and a deleted question, and a read-only drawer (Review › Concepts), in Light and Black, at 600 and 480 px.
- Run pnpm lint, pnpm build and pnpm check:copy.
- Commit only on the owner's word, staging only this phase's files by name. Never push.
- Close with a change summary and the handover prompt for Phase 2, filed in docs/roadmaps/handover/question-drawer-phase-2.md.

Cautions:
- The stack's OTP provider sends real SMS: never call /auth/mobile/* from a script.
- The stack's api holds the OpenAI key: start no intelligence run that spends.
- Never print .env or .env.local.
