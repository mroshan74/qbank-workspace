# Handover: QFoundry credit, Phase 5 (the walk on the stack and the print test)

Paste the block below into a fresh session to start Phase 5.

```
Start Phase 5 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (the walk on the stack and a print test).

What it is: on the plans that carry it, a downloaded question paper ends with a short, labelled QFoundry credit (a strip at the foot of the last page when it fits, else a page of its own; the phone edition always a page; every contact a link; no scan code). The paper owner's plan decides; the superadmin sets it in Settings › Platform › QFoundry credit and sets one organization apart in the Organizations drawer.

Done, on the branch qfoundry-credit-2026-12 (qbank-api, qbank-admin, qbank-homepage and the root; qbank-learner and qbank-writer for their drift manifests), Phases 0 to 4:
- qbank-api: decision 0098 and the contract in INTEGRATION.md; the qfoundry-credit setting; Organization.qfoundryCredit; the organization read's qfoundryCredit { format, source, override, plan }; the credit drawn in every paper PDF (typst/credit.typ); POST /app-settings/qfoundry-credit/sample; the editor document's owner credit { format, source, license, system } (P4-2).
- qbank-admin: Settings › Platform › QFoundry credit (Phase 3); the Organizations drawer's QFoundry credit row and Features menu, Plan and usage's lines, the editor's Download menu line (Phase 4), with the words in src/pages/organizations/helpers/qfoundryCreditCopy.js.
- qbank-homepage: the pricing cards ("Credit attribution required" on Community and Creator, "No credit attribution" on Institution; P4-4).

Phase 5's boxes (the roadmap has them in full):
- on the stack rebuilt from the branch (qbank-deploy/scripts/local.sh up -d --build --no-deps api, then web; the homepage is not on the walk's path but can be rebuilt with homepage), every edition and every way out: the staff download, a learner's download, a Telegram PDF to the development bot, a bundle, the phone edition; for a Community, a Creator, a Standard and a System paper, and a Creator organization set apart to Off;
- the owner prints one paper of each kind on an office printer and a photocopier, and taps each line of the credit in a phone's PDF viewer (WhatsApp once its number is switched on);
- the probes green (probe:qfoundry-credit, probe:paper-downloads), and check:isolation, check:drift and check:copy.

Read first: the roadmap's Phase 5 and the notes of Phases 1 to 4; qbank-api/CLAUDE.md (rule 10 of the paper PDFs); the boards at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ.

Open with the owner: the WhatsApp number (no scan code until it is switched on), and the Malayalam line's wording (board G). The Telegram step and the print test are the owner's; prepare the files and a short list for them.

How to work:
- A short brief, the open choices in the picker (recommended first), then do the phase.
- Learner downloads on the stack need a learner session: never call /auth/mobile/* (the stack sends real SMS); use a learner made for the walk with a token signed from the stack's JWT secret, as earlier probes did, and remove it after.
- Commit only on the owner's word, staging only the phase's files. Push nothing. Rebuild the stack's changed services after the commit.

Cautions: the stack's api holds the OpenAI key and sends real SMS; never print .env files. A toast can sit over a Save button in a walk: submit the form directly rather than changing the app's toasts.
```
