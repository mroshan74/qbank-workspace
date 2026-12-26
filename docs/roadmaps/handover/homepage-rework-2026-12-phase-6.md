# Handover: Homepage rework, Phase 6 (the landing page)

Paste the block below into a fresh session to start Phase 6.

```
Start Phase 6 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 6 rebuilds the landing page to its boards. Read the whole roadmap first: H1 to H14 and P1 to P6 are settled, so do not ask them again.

Where it stands (2026-12-27): Phases 1 to 5 are done. The API answers public prices and takes demo requests, Studio sets the offer and lists the requests, every page has the new look in Light, Dark and Black with six colours, and Pricing and Contact are live against the API. The landing page is still the old one in the new colours. Nothing is pushed.

Work in:
- Homepage: qbank-homepage, its own folder, already on the branch.
- Copies under scratchpads/homepage-rework-2026-12/: root (the pointer in CLAUDE.md and the next handover). qbank-admin and qbank-learner there are for reading the screens to copy.
Never touch the main folders of the other repos: they may be on another session's branch with its uncommitted files, so do not switch, stash, stage or commit there.
Check first whether Phase 5 is committed in qbank-homepage and in the copies. If it is not, say so and stop.

Phase 6 (the roadmap has the full list). Boards, on https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v: Main and HomePhone; for the windows RealStudio, RealLearner, RealPhone and RealThemes, which win over the sketches on Main. Their source is in scratchpads/homepage-rework-2026-12/boards/canvas/project/, and photographs of the real screens in boards/real/.
- The hero with its three highlights, What comes back, the editor's three steps, Why the answer is right, the knowledge map, the learner's phones, Leads with the Kerala map, plans from the live prices, a short FAQ and the contact band.
- Every product window drawn to H13 (hard rule 10 in CLAUDE.md): copied from the app, as a customer sees it, and compared side by side with the running app.
- Three moving moments and no fourth (H8), each once, none under reduced motion.
- What it replaces goes: logo-strip/, proof/, and the old sections and walkthroughs no other page uses. The Foundry stays until Phase 7.
- Every figure in src/pages/landing/data/figures.js, with where it came from and when.

Things to know:
- Prices: useLivePlanPrices gives { status, prices }, and PlanPrice draws all four states. Never type a price.
- Every Request a demo is a DemoLink, which carries the page and the plan. LandingCTAButtons already uses it.
- AskedTag, YearStrip and the themed option on PreviewWindow and PhoneFrame are built and used by nothing yet. Marigold means "asked again" only.
- A card on the tinted top takes its ordinary line back through bg-card (landing-theme.css).
- A new pair of colours goes in scripts/check-contrast.mjs.
- A second stack for this work: bash scratchpads/homepage-rework-2026-12/phase-5/stack.sh up -d --build homepage. Studio is on 8180, the site on 8183, over a copy of the database, beside the main stack on 8080 to 8083 and sharing nothing with it. phase-5/look.cjs, keys.cjs and exit.cjs are Phase 5's walks.
- The paint time to beat is today's landing page, so measure it before changing anything.

Exit: the built page matches the boards at 1440, 1280 and 390 wide, and no window shows a label or control the app does not have. Each moving moment plays once, and none does under reduced motion. The page does not shift as it loads. The paint time is no worse than the page it replaces, measured the same way on the same machine. lint, build, check:copy, check:env and check:contrast pass.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- The windows need the apps running with the trunk's screens, signed in as a customer. Ask before rebuilding the main stack: another session may be using it.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary and the Phase 7 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply.

Cautions: never open scratchpads/creds-prod.txt or print a .env file. No em dashes in anything a reader sees.
```
