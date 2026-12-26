# Handover: QFoundry credit, Phase 6 (the owner's notes after the print test)

Paste the block below into a fresh session to start Phase 6.

```
Start Phase 6 of the QFoundry credit roadmap: qbank-api/doc/roadmaps/qfoundry-credit.md (the owner's notes after the print test), on the branch qfoundry-credit-2026-12 in qbank-api, qbank-admin and the root (qbank-homepage, qbank-learner and qbank-writer have it too).

Where it stands (2026-12-26): Phases 0 to 5 are committed and the owner's print test passed. WhatsApp stays off until its number is chosen (a setting), the Malayalam line is kept, and Telegram is a to-do (qbank-api/doc/to-dos/qfoundry-credit-telegram-check.md).

Phase 6, the owner's picks P6-1 to P6-4 (all as recommended) and two faults from the build:
- P6-1: Community changeable like every plan, with all three choices (At the foot, A page of its own, Off). Its settings row starts at the foot, and one Community organization can be set apart in its drawer. This amends D2 and P1-1's lock. The homepage's wording stays.
- P6-2: a top-level feature flag for the whole credit, default on (apps: api, admin). Off: no credit on any paper, the admin's credit screens and lines hidden, the credit's routes refused with "This feature is not switched on.", and a change drops the held render documents.
- P6-3: QFoundry's own papers keep their settings row as their switch; no second flag.
- P6-4: customers keep their two read-only lines (Plan and usage, and the editor's Download menu).
- Drop "About QFoundry" from the strip, the page of its own, the phone page and a bundle's page, as board A now shows (decision 0098 said "labelled"; the label is fixed in src/paper-files/model/credit-model.ts).
- Even out the strip's line spacing. Mandaram's Malayalam line has a taller box than the English lines, so the fixed gaps around it look bigger. Give each line fixed top and bottom edges as paper.typ's `type` rule does, check the page of its own and the phone page the same way, and bump CODE_VERSION.

The roadmap's Phase 6 lists the files and the exit. Read first: that section, decision 0098, qbank-api/CLAUDE.md (feature flags, and rule 10 of the paper PDFs), doc/10-feature-flags.md, and board A at https://claude.ai/artifact/Czm8w2M6UJFiSTgKwT2RjQ.

How to work:
- A short brief, any open choice in the picker (recommended first), then build.
- Check on the branch API (port 5055) over a copy of the stack's database, and draw the print files again on the stack with Phase 5's walk (scratchpad credit-walk/walk5.mjs, cleaned after), into the root's scratchpads/paper-promo-page/out/phase6/. Look at the redrawn strip at real size before reporting.
- Commit only on the owner's word, staging only the phase's files. Push nothing. Rebuild the stack's api and web (web with --no-deps) after the commit.

Cautions: the stack's api holds the OpenAI key and sends real SMS, so never call /auth/mobile/*; never print .env files. The root has other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md, question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
