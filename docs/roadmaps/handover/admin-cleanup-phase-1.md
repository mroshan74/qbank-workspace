# Handover: Admin cleanup, Phase 1 (the editors follow Black)

Paste the block below into a fresh session to start Phase 1.

```
Start Phase 1 of the admin cleanup roadmap: qbank-admin/docs/roadmaps/admin-cleanup-2026-12.md, on the branch admin-cleanup-2026-12 in qbank-admin and the root. No API change in this phase.

Where it stands (2026-12-26): Phase 0 (the roadmap, decisions 0102 and 0103 as proposals) is complete and committed. The owner's picks C1 to C8 are in the roadmap; do not ask them again.

Phase 1: the question paper editor, its Add questions window and the learning note editor follow Black. Only the real pages stay white (C8); the Add questions cards go dark.

What the investigation found:
- The editors are light only because two route checks keep `.dark` off <html>: src/hooks/useResolvedTheme.js and the inline script in index.html. Change both together.
- The dark chrome exists already: html.dark[data-qpe-theme="word"] in src/pages/question-paper-editor/word-theme.css. The PDF review's Focus window uses it today; copy how it looks.
- Menus, dialogs and popovers render in <body>, so they follow <html> by themselves.
- The sheet needs a light pin (.qpe-sheet-light in src/index.css). Without it the selection outlines (brand-400 and brand-500) turn white on white, and the toolbars, placeholders and formula highlights on the page go dark. Restate the derived tokens too (--primary, --ring, --brand-accent, --brand-wash): they are already worked out on <html>.
- `dark:` variants still match inside the pin, and the bridged palette variables stay dark there (docs/arch/09-known-limitations.md).
- Colours to fix: QCard.jsx (zinc inks on bg-background, the refusal tip), QuestionInspector, WindowRibbon and QCard's tick (white on the accent), PreviewGroup, NotePanel and DrawPictureDialog (--qpe-chrome used as ink), the page labels on the canvas, LibraryTab.jsx in src/modals/learning-picture.
- Docs that say the editors stay light: DESIGN.md, docs/arch 02, 08, 09, 10 and 11, docs/features/question-paper-editor.md and learning-content.md, G13 in learning-content-ui.md, D23 in paper-builder-and-add-questions-2026-12.md, and the ThemePicker line in Settings.

Exit: both editors, Preview, Add questions and every menu and dialog walked in Light and Black at 1280, 1440 and 1920; Light unchanged in before and after screenshots; the sheet the same in both modes; no text below 4.5:1.

How to work:
- Take the Light "before" screenshots first, from the stack as it is.
- Build, lint, check:copy, check:drift, then rebuild the stack's web with qbank-deploy/scripts/local.sh (--no-deps) and walk it at 127.0.0.1:8080.
- Report with screenshots, then stop. Commit only on the owner's word, staging only the phase's files. Push nothing.

Cautions: the stack sends real SMS, so never call /auth/mobile/*; start no paid model run; never print .env files. The root holds other sessions' files (docs/roadmaps/handover/pdf-review-round-6-phase-1.md and question-paper-pdfs-migration-start.md) that are not this roadmap's.
```
