# Handover: question paper editor, a one-line ribbon, the merge

Phases 0 and 1 are committed on `qpe-one-line-ribbon-2026-12` in `qbank-admin` (6b87e23e) and here, and the local stack's `web` is built from it. Nothing is pushed.

Paste this to start the next session:

```
Paper editor one-line ribbon: merge it. Read
qbank-admin/docs/roadmaps/question-paper-editor-one-line-ribbon.md. I have
looked at the ribbon on the stack. Merge the branch qpe-one-line-ribbon-2026-12
into master in qbank-admin and main in the workspace root (fast-forward; if a
trunk has moved, update the branch first and run lint, build, check:copy and
check:bundle again). Mark the roadmap, qbank-admin/docs/features/README.md and
the root CLAUDE.md as complete and merged, delete the branch in both repos and
rebuild the stack's web. Push nothing.
```

The walk is `scratchpads/qpe-ribbon-2026-12/walk.mjs` (run it in that folder with `WALK_BASE=http://127.0.0.1:8080`); it stops every write in the browser. It was run as the superadmin only, and drew no real PDF.
