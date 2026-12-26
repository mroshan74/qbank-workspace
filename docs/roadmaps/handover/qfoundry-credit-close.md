# Handover: QFoundry credit, closing the roadmap

Paste the block below into a fresh session once the owner has done the print test.

```
Close the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (decision 0098), on the branch qfoundry-credit-2026-12 in qbank-api, qbank-admin, qbank-homepage and the root (qbank-learner and qbank-writer have it for their drift manifests).

Where it stands (2026-12-26): Phases 0 to 4 are committed. Phase 5's walk on the stack passed 155 of 155 in every edition and way out except Telegram, which the owner left out (P5-2). That check is a to-do: qbank-api/doc/to-dos/qfoundry-credit-telegram-check.md. Every probe and check is green. Three things are open with the owner:
- the print test, with its files and checklist in the root's scratchpads/paper-promo-page/out/phase5/ (CHECKLIST.md);
- the WhatsApp number: "Also on WhatsApp" stays off until it is chosen (P5-4);
- the Malayalam line's wording (board G at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ).

To close:
1. Take the owner's print-test result. If a line fails on paper or on the phone, fix it in typst/credit.typ or model/credit-model.ts (bump CODE_VERSION), draw the files again on the stack with the walk, and ask again.
2. If the owner gives the WhatsApp number or the Malayalam line, set them in Settings › Platform › QFoundry credit on the stack. They are setting values, not code. Download a sample to show them.
3. Tick Phase 5's print-test box, set the roadmap's status to complete, and mark decision 0098, the root INTEGRATION.md contract, the root CLAUDE.md pointer and qbank-api/doc/README.md complete.
4. On the owner's word only, merge the branch into the trunks by fast-forward: master in qbank-api and qbank-admin; main in qbank-homepage, qbank-learner, qbank-writer and the root. Delete the branch in each, and rebuild the stack from the trunks.

Deploy order (nothing is pushed; a push deploys): the API first, then the admin and the homepage together. The learner and the writer only take their drift manifests.

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*; never print .env files. Stage only the phase's files: the root has other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md, question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
