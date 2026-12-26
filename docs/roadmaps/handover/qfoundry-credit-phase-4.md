# Handover: QFoundry credit, Phase 4 (where people meet it)

Paste the block below into a fresh session to start Phase 4.

```
Start Phase 4 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (where people meet it: qbank-admin boards C to E, and qbank-homepage).

What it is: on the plans that carry it, a downloaded question paper ends with a short, labelled QFoundry credit (a strip at the foot of the last page when it fits, else a page of its own; the phone edition always a page; every contact a link; no scan code). The paper owner's plan decides; the superadmin sets it in Settings › Platform › QFoundry credit and sets one organization apart.

Done, on the branch qfoundry-credit-2026-12 (qbank-api, qbank-admin and the root; qbank-learner and qbank-writer for their drift manifests):
- Phases 0 to 2 in qbank-api: decision 0098 and the contract in INTEGRATION.md; the qfoundry-credit setting; Organization.qfoundryCredit (foot, page, off or null; PATCH /organizations/:id under organization:manage-licence; refused for Community and the System organization; cleared by a plan change, P1-2); the organization read's qfoundryCredit { format, source, override } (source plan | override | locked); the credit drawn in every paper PDF; no scan code (P2-1).
- Phase 3 (2026-12-26) in qbank-admin: Settings › Platform › QFoundry credit (src/pages/settings/sections/qfoundry-credit/), the enums QFOUNDRY_CREDIT_FORMAT and QFOUNDRY_CREDIT_SOURCE in src/lib/enums.js, the labels QFOUNDRY_CREDIT_FORMAT_OPTIONS and getQfoundryCreditFormatLabel in src/lib/options.js, and POST /app-settings/qfoundry-credit/sample in qbank-api (P3-1 to P3-4). A refused save toasts the API's first errors[0].message.

Phase 4's boxes (the roadmap has them in full):
- the Organizations drawer (OverviewTab.jsx): "Credit line" becomes "QFoundry credit" with the resolved format; a Features row beside Telegram with Follow the plan, At the foot, A page of its own, Off, saving at once like useTelegramEntitlement.js; locked on Community; the Branding tab's locked box reworded (board C);
- Plan and usage (PlanIncludes.jsx, LICENCE_META in src/pages/organizations/data/constants.js, planOffers.js): the Creator line, Community's line reworded, "No QFoundry credit on your papers" on Standard's card only (board D);
- the editor's Download menu (DownloadButton.jsx): one quiet line at its foot from the paper owner's resolved credit, only when it applies (board E). The contract says GET /exam-papers/:id/editor-document gains the owner's resolved credit for it: that is an API change in this phase (or read the owner organization's qfoundryCredit another way; put it in the picker);
- qbank-homepage: the pricing page's plan lines say the same (Community and Creator carry the credit, Standard and up do not), on its own branch of the same name, keeping its own copy rules;
- the docs in each repo.

Read first: the roadmap's Phase 4 and the notes of Phases 1 to 3; boards C, D, E and G at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ; qbank-admin/CLAUDE.md, DESIGN.md §6.13; qbank-homepage/CLAUDE.md; the Telegram entitlement row in the drawer (useTelegramEntitlement.js) as the pattern.

Open with the owner: the WhatsApp number, and the Malayalam line's wording (board G).

How to work:
- Approved boards: a short brief, the open choices in the picker (recommended first), then build.
- Walk as the superadmin, a vendor admin, a Creator owner, a Community owner and a Standard owner, Light and Black, 1280 and 1440 wide, on the branch's admin over the branch's API (port 5055) and a copy of the stack's database. Make the owners as fixture organizations in the walk and remove them after.
- Commit only on the owner's word, staging only the phase's files. Push nothing. Rebuild the stack's api and web (web with --no-deps) from the branch after the commit.

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*; never print .env files. A toast can sit over a Save button in a walk: submit the form directly rather than changing the app's toasts.
```
