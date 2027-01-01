# Handover: Academy look, Phase 0 (refine and draw)

Paste this to start the next session.

```
Start the academy's look: Phase 0 of qbank-api/doc/roadmaps/academy-look.md, roadmap 2 of 8 in
docs/roadmaps/institute-batches.md. Read both first.

This phase is refine and draw. Write no app code.
1. Give me a short brief: what it gives an institute, why, what breaks, what it costs. Say what it
   changes in decision 0034 D21 (no branding in the learner app).
2. Put the roadmap's open questions to me in the picker, the recommended answer first.
3. Draw the boards from the apps' own parts. Branding goes on the batches canvas
   (https://claude.ai/artifact/UmYMdkCCE7FgruZxfn62S5) in Light and Black; the institute's page and the
   signed-out page go on the learner app's canvas
   (https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub) in Day and Night, each with a look
   set and with none. Start from the boards the roadmap names; their source is in
   scratchpads/batch-boards/. The learner canvas is public: sample names only, and change no board of
   another page.
4. Copy the learner's boards into qbank-learner/docs/design/telegram-learner-app/project/, write my
   answers into the roadmap, and stop for my confirmation.

Since the Hub tab was built: an institute's page is opened from Hub, Connections, Following, and
lights Hub.

The Hub tab is merged into the trunks. The root, qbank-api, qbank-learner and qbank-deploy stay on the
branch institute-batches-2027-01, which is level with them; qbank-admin is on master and joins the
branch in Phase 2. Do not touch, restart or rebuild the main stack
(8080 to 8083): the PDF import review is on it. The stack for this work is
qbank-deploy/scripts/batches.sh (Studio 8090, learner 8091). Never let a script reach /auth/mobile/*.
Commit when the phase is done. Push nothing.
```
