Finish the question paper editor fixes, round 2026-12: merge the branch.

The plan is qbank-admin/docs/roadmaps/question-paper-editor-fixes-2026-12.md. Phases 0 to 4 are built and committed on the branch qpe-fixes-2026-12, in worktrees under the root's ignored scratchpads/qpe-fixes-2026-12/ (qbank-admin, qbank-api, qbank-learner, root). Every walk passed, the last 56 of 56 on the stack running the branch's images (built from the worktrees as qbank-admin:qpe and qbank-learner:qpe; the stack was put back on :local afterwards).

On the owner's word only:
- Fast-forward each trunk from its branch: qbank-admin and qbank-api master, qbank-learner and the root main (git -C <repo> merge --ff-only qpe-fixes-2026-12 in each main folder, after checking it is clean and on its trunk). If a trunk has moved, merge rather than rebase, and run the checks again.
- Delete the branches and remove the worktrees (git worktree remove).
- Rebuild the stack's web and learner from the trunks (./scripts/local.sh up -d --build --no-deps web learner in qbank-deploy).
- Tick the merge box in the roadmap's Phase 4, mark the roadmap complete there, in qbank-admin docs/features/README.md and in the root CLAUDE.md.
- Nothing is pushed. The admin and the learner each deploy alone; the API has nothing to deploy (one comment and one doc line).

Separate and not part of the merge: the Typst POC, qbank-admin/docs/roadmaps/question-paper-typst-poc.md, Phase 1 next.
