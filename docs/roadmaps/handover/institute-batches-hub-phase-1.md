# Handover: Hub, Phase 1 (build it)

Paste this to start the next session.

```
Build the Hub tab: Phase 1 of qbank-learner/docs/roadmaps/hub-tab.md, roadmap 1 of 8 in
docs/roadmaps/institute-batches.md. Read both first. Phase 0 is confirmed: build what the boards
show, and ask me only if something cannot be built as drawn.

The boards: https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub (the first two rows;
"Hub, later" is roadmap 3's, not this phase's). Copies are LearnerHub*.dc.html in
qbank-learner/docs/design/telegram-learner-app/project/, and the drawing code to copy the rows from
is scratchpads/batch-boards/ui/learner/hub.jsx.

Settled: everything under /hub with no redirects; today's row lines with their counts; Blank OMR
sheets opens today's panel, not a page; Profile keeps the rest in today's order; a first visit says
nothing. Downloads already has its own large title (done with Phase 0), so its new address must stay
in SELF_TITLED_ROUTES.

Easy to miss, all listed in the roadmap: unfollowing the last institute must land on Hub; the
Privacy Notice and the sharing consent name Profile; scripts/check-telegram.mjs checks the old
parents; the Badges links on Home's level card and the badge award sheet.

One repo, no API change, on the branch institute-batches-2027-01. Do not touch, restart or rebuild
the main stack (8080 to 8083): the PDF import review is on it. Check on the batches stack
(qbank-deploy/scripts/batches.sh up -d --build learner, http://127.0.0.1:8091). The omr-capture
switch is off there, so Hub shows four rows until it is on. Never let a script reach /auth/mobile/*.
Commit when the phase is done, tell me what to look at, and stop. Push nothing.
```
