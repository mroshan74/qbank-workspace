Continue the question paper editor fixes, round 2026-12: start Phase 1, a published paper opens in Preview.

The plan is qbank-admin/docs/roadmaps/question-paper-editor-fixes-2026-12.md. Read its status header, decisions D1 to D5 (D3 above all), the "Phase 1" section and its exit, and the risks.

Phase 0 is done: the roadmap, its index rows (qbank-admin docs/features/README.md and docs/features/question-paper-editor.md), the root CLAUDE.md paragraph, and the design board the owner approved, https://claude.ai/artifact/VvyJjLRHgXgVpA2hu6EPKe (artboard "D3 · A published paper opens in Preview"). Work on the branch qpe-fixes-2026-12, in the worktrees under the root's ignored scratchpads/qpe-fixes-2026-12/ (qbank-admin/ and root/); the main folders belong to other sessions. Nothing is pushed.

Also read, in the admin worktree:
- CLAUDE.md (hard rules 4, 5, 13 and 14) and docs/arch/12-user-facing-copy.md.
- src/pages/question-paper-editor/QuestionPaperEditor.jsx: the panel group (PANEL_LAYOUT_KEY, savedLayout, onLayoutChanged, SideDock), readOnly, switchViewer and toggleViewer.
- hooks/useSidePanels.js, hooks/store/uiSlice.js (viewerKey, DEFAULT_VIEWER), sections/viewers/index.js.
- sections/top-bar/components/Ribbon.jsx (the View group's Edit and Preview buttons) and RibbonGroup.jsx (RibbonButton's disabled and tooltip).
- hooks/useEditorHotkeys.js (the select path near line 82, toggleViewer near line 101, mod+p), components/modals/CommandPalette.jsx (inEdit), sections/Canvas.jsx (a selection switches to Edit near line 93).
- helpers/paperAccess.js (isPaperReadOnly) and src/lib/paperLifecycle.js.
- docs/features/question-paper-editor.md (read-only papers) and docs/arch/09-known-limitations.md ("react-resizable-panels v4").

Build Phase 1 only:
- A published or archived paper opens in Preview with Layers and Properties closed and no flash of them opening; the closed layout is never written to qpe-panel-layout-v3, so a draft keeps its own.
- Edit greyed with "Published papers can't be changed. Make a copy to edit it." ("Archived papers can't be changed. Make a copy to edit it." for an archived one), and no other way into Edit: the button, Ctrl+P, the palette, a Layers or Checks click.
- The rails stay; Checks, Question and Properties open to read.
- Docs in the same change. pnpm lint, pnpm build and pnpm check:copy pass.

Check it on the stack (the stack's web is master's build: run the branch's dev server against the stack, or rebuild web from the worktree), as the superadmin and a vendor admin, a published, an archived and a draft paper. Tick the boxes in the roadmap, report, file the next handover prompt here, and stop. Commit only on the owner's word, staging only this phase's files.
