# Handover: QFoundry credit, Phase 1

Paste into a new session started at the workspace root.

```
Start Phase 1 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (the setting, the plan defaults and the organization override, in qbank-api).

What it is: on the plans that carry it, a downloaded question paper ends with a short, labelled QFoundry credit.
- Who carries it: Community always (it replaces the attribution line in src/organizations/helpers/licence-notice.ts), Creator by default, and QFoundry's own papers.
- What it looks like: a strip at the foot of the last page, or a page of its own when there is no room. Black ink.
- The scan code opens WhatsApp with the paper's code, never the reader's.
- The paper owner's plan decides. The superadmin sets it in its own app-settings row, and overrides it for one organization through Organization.qfoundryCredit.

Done:
- Pre-planning (2026-12-22): the boards approved as drawn at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ, and D1 to D6 picked.
- Phase 0 (2026-12-26), docs only, on the branch qfoundry-credit-2026-12 in qbank-api, qbank-admin and the root:
  - decision 0098;
  - the "QFoundry credit contract (0098)" in the root INTEGRATION.md;
  - the root CLAUDE.md paragraph;
  - the admin's feature index row.
  The picks P0-1 to P0-4: the branch; a field of its own, foot, page, off or null to follow the plan; a setting row of its own, qfoundry-credit; and the WhatsApp number not decided, so it is seeded off and no scan code is drawn until it is switched on.

Read first:
- the roadmap (Phase 1's boxes);
- qbank-api/doc/decisions/0098-qfoundry-credit.md;
- the contract in INTEGRATION.md;
- qbank-api/CLAUDE.md;
- decisions 0034 (D24), 0036, 0080 and 0091;
- src/app-settings/dto/paper-export.dto.ts and src/organizations/helpers/licence-notice.ts;
- the entitlements files: organization-entitlements.schema.ts and src/common/entitlements.ts.

Phase 1, qbank-api only, nothing drawn yet:
- the qfoundry-credit row and its DTO, with GET and PUT /app-settings/qfoundry-credit under @Roles(superadmin), seeded with board G's copy, the homepage's phone and email, and WhatsApp off;
- Organization.qfoundryCredit through PATCH /organizations/:id (organization:manage-licence), refused for Community and System;
- creditForPaper beside licenceForPaper;
- ATTRIBUTION_LINES removed;
- qfoundryCredit { format, source, override } on the organization read;
- the enum qfoundryCreditFormat in enums.ts and /api/config, plus the learner's and writer's drift manifests on the same branch;
- the docs (02-modules, 03-data-model, the decision's status);
- probe:qfoundry-credit, with check:isolation still green.

How to work:
- Open with a short brief and put any open choice to the owner in the picker, the recommended option first.
- Commit the phase only on the owner's word, staging only its files. Push nothing.
- Rebuild the stack's api from the branch after the commit.

Cautions:
- The stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*.
- Never print .env files.

Still open with the owner: the WhatsApp number, and the Malayalam line's wording (board G).
```
