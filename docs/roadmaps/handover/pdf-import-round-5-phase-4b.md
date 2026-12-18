# Handover: PDF extractor round 5, Phase 4b (the booklet box is page furniture)

Paste the prompt below into a fresh session started at the workspace root.

---

Start **Phase 4b of the PDF extractor's round 5**. Read these first; the repo file is the authority:
- The roadmap, `qbank-api/doc/roadmaps/pdf-import-round-5.md`: Phase 4's "Found" note and the Phase 4b section.
- The decision, `qbank-api/doc/decisions/0096-pdf-import-round-5.md`.

**Where things stand.**
- **Phases 0 to 4 and 5a** are complete and committed. 5a is api `a298cf7`, admin `7448d60a`, learner `c8d9385`, writer `3078d01`, root `c0a3daa`.
- **Phase 5b** (the extractor reads statements as printed, prompt `pdf-import-v5`) is committed: api `3514f99`, admin `696e6e36` (and `5e72b6fb`, a doc fix), root `07432d0`.
- **The stack** runs this branch on the owner's dev bucket. Rebuild it after every phase (`qbank-deploy/scripts/local.sh up -d --build api web`), the owner's standing word.

**Branch.** `pdf-import-round-5-2026-12`, in each repo's own folder (`qbank-api`, `qbank-admin`, `qbank-deploy`, `qbank-learner`, `qbank-writer`, the root).
- No git worktrees, and no copies under `scratchpads/`.
- Check `git status` everywhere first, and leave other sessions' work alone.
- Stage only this phase's files, by name, and read every commit's `--stat`.
- No `sed -i` over a glob. In a node patch script, never `s.replace(a, b)` with a string `b`, since `` $` `` in it copies the file; use `split(a).join(b)` or the Edit tool.

**What Phase 4b fixes** (found in Phase 4):
- **The box.** Seven papers (051, 068, 070, 072, 088, 092, 102) print a booklet box, a black square with "A", at the head of each page as a picture.
- **What it causes.** The parser hangs it under the previous page's last question as a second part, about 72 pt tall: 135 strips on 115 questions.
- **The worst case.** 051's Q70 took six of them and was skipped as `has_diagram`, a plain fill-in-the-blank question.
- **Not text.** Phase 1's furniture rules read text only, so the box is not caught.
- **Already fixed in 5b.** The bare "A" no longer reads as a statement; 5b's lowercase-label rule took care of it.

**What Phase 4b does** (the roadmap's three boxes):
- In `qbank-api/src/pdf-import/helpers/pdf-layout.ts`, a small dark picture or drawing at the same place on most pages counts as page furniture, as the text rules count a P.T.O. Look at how `scanPdf` reports images and paths (`helpers/pdf-document.ts`) and at `pageFurniture`'s repetition pass.
- A continuation part that holds only furniture is dropped, so the previous page's last question ends on its own page, and the box no longer counts toward a question's drawings (`has_diagram`).
- Measure on the 54 papers with `pdf:probe` (no model):
  - the strips from 135 to 0;
  - 5,400 of 5,400 questions, the answers and deletions unchanged;
  - the `has_diagram` skips on 051, 070, 092 and 102 checked one by one (051's Q70 read as a question).

  `pnpm run pdf:probe -- --furniture` and the Phase 4 count script are the tools. Phase 4's counting rule was a second part under 75 pt on another page than the first.

**How to run it:**
- **Open with a brief** (what, why, how, its spend: none, no model is called) and put any decision to the owner in the picker, recommended first. For example: should a question already imported keep its crop, or does a hand crop fix those?
- **Checks:** `pnpm run build` and `lint` in the API; `pdf:probe` over the 54 papers; a free upload of 051 on the branch API (port 5055, over a copy of the stack's database), its Q70 now waiting to be read and not skipped.
- **Stop only what you start**, and drop the copy.
- **Docs in the same change:** API `doc/02-modules.md` (the parser's furniture) and the Phase 4b boxes; the root's `INTEGRATION.md` if the item's shape changes.
- **Close:** tick the boxes and the status header, rebuild the stack, report, write `docs/roadmaps/handover/pdf-import-round-5-phase-6.md`, and **stop**. Commit only on the owner's word; nothing is pushed.
