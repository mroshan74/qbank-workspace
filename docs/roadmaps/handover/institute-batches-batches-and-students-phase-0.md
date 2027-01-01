# Handover: Batches and students, Phase 0 (refine and draw)

Paste this to start the next session. Roadmap 2, the academy's look, was finished on 2027-01-01.

```
Start batches and students: Phase 0 of qbank-api/doc/roadmaps/batches-and-students.md, roadmap 3 of 8 in
docs/roadmaps/institute-batches.md. Read both first, then "Institute page contract (0109)" in
INTEGRATION.md: an invite uses the same header. This phase is refine and draw. Write no app code.

Open with a short brief: what, why, what breaks, what it costs. Then put the roadmap's open questions to
me in the picker, the recommended answer first. Students under 18 is the one to settle with most care.
Then draw the screens from the apps' own parts, as built, and stop until I confirm them.

Studio's screens go on the batches canvas, https://claude.ai/artifact/UmYMdkCCE7FgruZxfn62S5, in Light and
Black. The learner's go on https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub in Day and
Night, with copies in qbank-learner/docs/design/telegram-learner-app/project/. Both are drawn from
scratchpads/batch-boards/. The learner canvas is public: sample names only, and change no board of
another page. Draw the empty and the failed states too.

Already built and to be reused: the institute's header (InstituteHeader, SignInFrame and Landing in
qbank-learner), the page at a link that keeps its place through signing in (src/pages/institute-link/),
Hub, and ListFilters, AppDrawer and the Organizations drawer's Features switch in qbank-admin.

On the branch institute-batches-2027-01 in the root, qbank-api, qbank-admin, qbank-learner, qbank-writer
and qbank-deploy. Do not touch, restart or rebuild the main stack (8080 to 8083): the PDF import review is
on it. The stack for this work is qbank-deploy/scripts/batches.sh (Studio 8090, learner 8091). Never let a
script reach /auth/mobile/*. Commit when the phase is done. Push nothing.
```
