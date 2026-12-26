# Handover: QFoundry credit, closing the roadmap

Paste the block below into a fresh session once the owner has looked at Phase 6's redrawn files and given the word to merge.

```
Close the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (decision 0098), on the branch qfoundry-credit-2026-12 in qbank-api, qbank-admin, qbank-homepage and the root (qbank-learner and qbank-writer have it for their drift manifests).

Where it stands (2026-12-26): Phases 0 to 6 are built and committed. The owner's print test passed in Phase 5. Phase 6 came from the owner's notes on those files:
- Community is changeable, with the foot as its default.
- A top-level feature flag, qfoundry-credit, starts on.
- The "About QFoundry" label is gone.
- The strip's lines are measured by their ink, so their gaps are equal.

The redrawn files are in the root's scratchpads/paper-promo-page/out/phase6/. WhatsApp stays off until its number is chosen (a setting), and the Malayalam line is kept. Telegram is a to-do: qbank-api/doc/to-dos/qfoundry-credit-telegram-check.md.

To close:
1. Take the owner's word on the Phase 6 files. If something is off, fix it in typst/credit.typ or model/credit-model.ts, bump CODE_VERSION, draw the files again on the stack as Phase 5's and 6's walks did, and ask again.
2. Mark the roadmap complete in its status. Do the same for decision 0098, the root INTEGRATION.md contract, the root CLAUDE.md pointer, qbank-api/doc/README.md and the admin's docs/features/README.md.
3. Merge, on the owner's word only: fast-forward master in qbank-api and qbank-admin, and main in qbank-homepage, qbank-learner, qbank-writer and the root. Delete the branch in each, and rebuild the stack from the trunks.

Deploy order (nothing is pushed; a push deploys): the API first, then the admin and the homepage together. The learner and the writer only take their drift manifests. The qfoundry-credit flag is on by default, so on the server the credit prints from the first download after the deploy.

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*. Never print .env files. Stage only this roadmap's files: the root has other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md, question-paper-pdfs-migration-start.md).
```
