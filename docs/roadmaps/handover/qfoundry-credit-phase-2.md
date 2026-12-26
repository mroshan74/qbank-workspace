# Handover: QFoundry credit, Phase 2 (drawing it)

Paste the block below into a fresh session to start Phase 2.

```
Start Phase 2 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (drawing the credit in the paper PDF, in qbank-api).

What it is: on the plans that carry it, a downloaded question paper ends with a short, labelled QFoundry credit: a strip at the foot of the last page, or a page of its own when there is no room. Black ink, once a file, the paper owner's plan decides. The scan code opens WhatsApp with the paper's code, never the reader's; the phone edition has tappable lines and no scan code.

Done:
- Pre-planning (2026-12-22): the boards approved as drawn at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ (board A is the end of a paper, board G the copy), and D1 to D6.
- Phase 0 (2026-12-26): decision 0098, the "QFoundry credit contract (0098)" in the root INTEGRATION.md, the pointers. Picks P0-1 to P0-4.
- Phase 1 (2026-12-26), on the branch qfoundry-credit-2026-12 in qbank-api, qbank-admin and the root (and qbank-learner and qbank-writer for their drift manifests):
  - the qfoundry-credit setting (src/app-settings/dto/qfoundry-credit.dto.ts), GET and PUT /app-settings/qfoundry-credit under @Roles(superadmin), reading too; seeded with board G's copy, the homepage's phone and email, WhatsApp and the scan code off;
  - Organization.qfoundryCredit (foot, page, off or null), through PATCH /organizations/:id under organization:manage-licence, refused for Community and the System organization, cleared by a plan change (P1-2);
  - the organization read's qfoundryCredit { format, source, override };
  - the pure rules in src/common/qfoundry-credit.ts and OrganizationsService.creditForPaper(organizationId, paperCode), which answers the format, the words, the contacts with their links and scanCodeUrl, or null; it has no caller yet;
  - the enums qfoundryCreditFormat and qfoundryCreditSource on /api/config;
  - Community's licence notice without "Prepared with QFoundry", its Telegram posts keeping the line (P1-1). Until this phase draws the credit, a Community paper carries neither.
  - probe:qfoundry-credit 73 of 73 and check:isolation 396 of 396 on the branch API over a copy of the stack's database.

Read first:
- the roadmap's Phase 2 boxes and its decisions (D1 to D6, B1 to B10);
- qbank-api/doc/decisions/0098-qfoundry-credit.md and 0095 (question paper PDFs on the server);
- the contract in INTEGRATION.md, and the Paper PDF contract (0095) beside it;
- qbank-api/CLAUDE.md (the paper PDF rules, 1 to 9);
- src/paper-files/typst/paper.typ, src/paper-files/model/paper-model.ts, src/paper-files/paper-files.service.ts (CODE_VERSION 6), src/paper-files/stamp/finish-copy.ts, and composeRenderDocument in src/papers/papers.service.ts;
- src/common/qfoundry-credit.ts (QfoundryCredit, creditFor).

Phase 2 in short: the credit goes into the page model and the render document (so a change reaches the kept file's name); a QR drawn as an SVG in Node (the library needs the owner's yes, qrcode is the candidate); paper.typ draws the strip when it fits, else a page of its own with no watermark, footer, page number or P.T.O.; real links; the phone edition's tappable lines; the fit test on a short key and a key that runs to its foot; one credit at a bundle's end; whether the trace stamp skips the page of its own (recommended yes); CODE_VERSION 7; the docs; the probe over every edition for a plan with the credit and one without.

Two things to know:
- WhatsApp is seeded off, so no scan code is drawn. To draw and scan one for the exit, switch WhatsApp and the scan code on in the setting on a copy (a test number is fine), and put it back.
- OrganizationsService is in a forwardRef cycle: anything that captures `this` must be set up in onModuleInit, never in the constructor (Phase 1 found this the hard way).

Open with the owner: the WhatsApp number, and the Malayalam line's wording (board G). Neither blocks the build.

How to work:
- Open with a short brief and put each open choice to the owner in the picker, the recommended option first (the QR library, where a bundle's credit goes, the trace stamp on the page of its own).
- Check against the branch API on port 5055 over a copy of the stack's database (every queue, Telegram, the OpenAI key and SMS off), as Phase 1 did.
- Commit the phase only on the owner's word, staging only its files. Push nothing. Rebuild the stack's api from the branch after the commit.

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*; never print .env files.
```
