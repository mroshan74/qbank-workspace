# Handover: Academy look, Phase 1 (the API)

Paste this to start the next session, once the boards are confirmed.

```
Build the academy's look in the API: Phase 1 of qbank-api/doc/roadmaps/academy-look.md, roadmap 2 of 8
in docs/roadmaps/institute-batches.md. Read both first. I confirm Phase 0, decisions 12 to 22
included: tick its last box. Build what the decisions say, and ask me only if something cannot be
built that way.

The boards, for what each answer has to carry: Studio's at
https://claude.ai/artifact/UmYMdkCCE7FgruZxfn62S5#page-look and the learner's, section 2 of
https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub.

Easy to miss, all in the roadmap: PATCH /organizations/:id takes a slug from any customer who may edit
branding, and must not; a removed organization frees its slug today, and must not; the page's
pictures load with no sign-in, while a bucket address lasts two hours; an unknown, a paused and a
removed link answer alike.

On the branch institute-batches-2027-01 in the root and qbank-api (qbank-admin is on master and joins
in Phase 2). Do not touch, restart or rebuild the main stack (8080 to 8083): the PDF import review is
on it. Probes and check:isolation run on a database of their own. The stack for this work is
qbank-deploy/scripts/batches.sh. Never let a script reach /auth/mobile/*. Commit when the phase is
done, tell me what to look at, and stop. Push nothing.
```
