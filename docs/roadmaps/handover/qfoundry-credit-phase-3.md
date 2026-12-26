# Handover: QFoundry credit, Phase 3 (Settings › Platform › QFoundry credit)

Paste the block below into a fresh session to start Phase 3.

```
Start Phase 3 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (Settings › Platform › QFoundry credit, in qbank-admin, board B).

What it is: on the plans that carry it, a downloaded question paper ends with a short, labelled QFoundry credit: a strip at the foot of the last page when it fits, else a page of its own; the phone edition always a page. Black ink, once a file, the paper owner's plan decides. Every contact is a link; there is no scan code.

Done, on the branch qfoundry-credit-2026-12 (qbank-api, qbank-admin and the root; qbank-learner and qbank-writer for their drift manifests):
- Pre-planning (2026-12-22): boards approved at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ (board B is this page, board G the copy); D1 to D6.
- Phase 0: decision 0098, the "QFoundry credit contract (0098)" in INTEGRATION.md.
- Phase 1: the qfoundry-credit setting (GET and PUT /app-settings/qfoundry-credit, @Roles(superadmin), reading too), Organization.qfoundryCredit, the organization read's qfoundryCredit { format, source, override }, creditForPaper, the enums qfoundryCreditFormat and qfoundryCreditSource on /api/config (P1-1, P1-2).
- Phase 2 (2026-12-26): the credit drawn in every paper PDF (typst/credit.typ), a bundle's one page of its own, no stamps on it; probe:qfoundry-credit 106 of 106. The owner's picks: P2-1 no scan code at all (board B's Scan code group goes; the setting's scanCode block went, its message is contacts.whatsappMessage, and the setting's schema is strict), P2-2 a bundle always ends with a page of its own, P2-3 no trace stamps on that page.

The setting's shape (src/app-settings/dto/qfoundry-credit.dto.ts):
- formats { creator, standard, commercial, system }: foot | page | off (community has none: locked at foot, and sending one is a 400);
- words { stripHeadline, pageHeadline, pageLine, malayalamLine, points[≤3] { title, text }, pageBoxFoot };
- contacts { phone, whatsapp, whatsappMessage (keeps {paperCode}), email, website }.
Seeded with board G's copy, the homepage's phone and email, WhatsApp off.

Read first:
- the roadmap's Phase 3 boxes, its decisions and Phase 2's notes;
- qbank-admin/CLAUDE.md and qbank-admin/DESIGN.md (§6.13);
- board B on the canvas, and how Settings › Platform's other entries are built (src/pages/settings/helpers/settingsAreas.js, the Paper exports section, SettingsPanel, SettingsGroupHeading, SettingsRow, SettingsSaveBar);
- the samples the server draws today: scratchpads/paper-promo-page/out/phase2/ (PDFs and PNGs of 057/2025, 010/2023 and 139/2021 in every edition, "-wa" with WhatsApp on).

Phase 3 in short: the entry after Paper exports, superadmin only; the groups Who gets it (Community locked), What it says, Ways to reach us (with the WhatsApp message), As it prints; apiPaths and the service functions; the enums mirrored in src/lib/enums.js (check:drift green: it names both until now); the copy from board G, pnpm check:copy green; the docs. There is no sample route in the API: "Download a sample" downloads a sample paper after saving, its hint saying so, unless the owner asks for a route (an API change).

Open with the owner: the WhatsApp number, and the Malayalam line's wording (board G).

How to work:
- A revamp on an approved board: open with a short brief, put the open choices in the picker (recommended first), then build.
- Walk it on the stack as the superadmin (edit, save, sample, Light and Black) and check a vendor admin does not see the entry.
- Commit only on the owner's word, staging only the phase's files. Push nothing. Rebuild the stack's web from the branch after the commit (with --no-deps).

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*; never print .env files.
```
