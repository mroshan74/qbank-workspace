# Handover: Academy look, Phase 2 (Studio and the learner app)

Paste this to start the next session. Phase 1, the API, was built on 2027-01-01.

```
Build the academy's look in Studio and the learner app: Phase 2 of qbank-api/doc/roadmaps/academy-look.md,
roadmap 2 of 8 in docs/roadmaps/institute-batches.md. Read both first, then "Institute page contract
(0109)" in INTEGRATION.md: the routes are built. Build what the confirmed boards show, and ask me only
if something cannot be built that way.

The boards: Studio's at https://claude.ai/artifact/UmYMdkCCE7FgruZxfn62S5#page-look and the learner's,
section 2 of https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub.

Easy to miss: an upload is shown to nobody until the branding is saved with its file; a picture's url
starts with /api/ and may redirect; branding.logoUrl is read and never sent, so the address box goes from
Settings and from the Organizations drawer; the two new enums are to be mirrored in both apps and taken
off the learner's NOT_MIRRORED list; a_<link> goes into qbank-learner/src/lib/platform/launch.js; a
website may have no https://; an unknown, a paused and a removed link get one answer.

On the branch institute-batches-2027-01 in the root, qbank-api, qbank-learner and qbank-writer.
qbank-admin is on master and joins now. Do not touch, restart or rebuild the main stack (8080 to 8083):
the PDF import review is on it. The stack for this work is qbank-deploy/scripts/batches.sh (Studio 8090,
learner 8091). Never let a script reach /auth/mobile/*. Commit when the phase is done, tell me what to
look at, and stop. Push nothing.
```
