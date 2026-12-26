# Handover: Homepage rework, Phase 4 (the look, the themes, header and footer)

Paste the block below into a fresh session to start Phase 4.

```
Start Phase 4 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 4 is the look: the approved tokens, three modes and six colours, the palette menu, the header and footer, the shared parts, and the legal, loading and 50x pages. Read the whole roadmap first: H1 to H14 and P1 to P6 are settled, so do not ask them again.

Where it stands (2026-12-27): Phases 1 to 3 are done. The API answers public prices and takes demo requests, and Studio sets the offer and lists the requests. The homepage still calls no API, and that does not change until Phase 5. Nothing is pushed.

Work in:
- Homepage: qbank-homepage, its own folder, already on the branch. This is the only repo whose code changes.
- Root: the copy scratchpads/homepage-rework-2026-12/root (the pointer in CLAUDE.md, the handover).
Never touch the main folders of the other repos: they may be on another session's branch with its uncommitted files, so do not switch, stash, stage or commit there. Read qbank-admin and qbank-learner only to copy their colour tokens.
Check first whether Phase 3 is committed in every copy (qbank-admin, qbank-api, root) and in qbank-homepage. If it is not, say so and stop.

Phase 4 (the roadmap has the full list). Boards, on https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v: Themes, Parts, the header and footer on every page, and on "Real windows and other pages" Terms, Rules, States, TermsPhone and RealThemes. That page wins where two boards differ. The boards' source is in scratchpads/homepage-rework-2026-12/boards/canvas/project/.
- src/pages/landing/landing-theme.css: the tokens in Light, Dark and Black, then six colours as one hue and strength each. Marigold sits outside the colour tokens and means "asked again" only.
- src/store/usePublicTheme.js: a `colour` beside `theme`, in the same stored entry, so a saved mode survives. An unknown value reads as Indigo.
- The script in index.html that runs before the first paint sets the colour too. No flash of indigo.
- PublicThemeToggle.jsx becomes the palette menu; PublicHeader.jsx and PublicFooter.jsx as drawn. Links to Question analysis point at /engine until Phase 7.
- Shared parts: buttons, headings, the "Asked in N papers" tag, the year strip.
- PolicyPage.jsx for the five legal and rules pages. Their words do not change.
- PageLoader.jsx in the visitor's theme, and public/50x.html with no scripts.
- PreviewWindow.jsx and PhoneFrame.jsx stop pinning every window to light (H13). A window not yet redrawn stays light until Phase 6 or 7.
- A contrast check kept in scripts/, over all 13 looks.
- Docs: Colour mode and Design in docs/features/marketing-pages.md.

Things to know:
- No page is rebuilt in this phase. The old main pages must still read correctly in the new colours.
- Black has no colour: the six are greyed there with "Black has no colour. Your pick is kept."
- The logo's colours never change.
- Motion plays once and never loops, and stops for a visitor who asked for less motion.

Exit: the contrast check passes for all 13 looks (4.5 to 1 for text, 3 to 1 for large text). Reloading in any of them shows no flash. The menu works by keyboard and on a phone. The five legal and rules pages match their boards. Every route, the loading state and 50x.html are walked in Light, Dark and Black with nothing left in the old look. lint, build, check:copy and check:env pass.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- The homepage's own dev server (pnpm dev, port 5190) is enough; it needs no API. The local stack was running the admin cleanup's images on 2026-12-27: ask before rebuilding it.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary and the Phase 5 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply. Phase 5 must be released together with Studio's Phase 3, because Billing already says "Shown on the homepage".

Cautions: never open scratchpads/creds-prod.txt or print a .env file. No em dashes in anything a reader sees.
```
