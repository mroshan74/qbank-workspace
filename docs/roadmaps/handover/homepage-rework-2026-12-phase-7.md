# Handover: Homepage rework, Phase 7 (Question analysis and For learners)

Paste the block below into a fresh session to start Phase 7.

```
Start Phase 7 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 7 builds the Question analysis and For learners pages and removes /engine, /telegram and /about. Read the whole roadmap first: H1 to H14 and P1 to P6 are settled, so do not ask them again.

Where it stands (2026-12-27): Phases 1 to 6 are done. The API, Studio, the look with its themes, Pricing, Contact and the landing page are built. The old /engine, /telegram, /about and /learners pages are still there in the new colours. Nothing is pushed.

Work in:
- Homepage: qbank-homepage, its own folder, already on the branch.
- Copies under scratchpads/homepage-rework-2026-12/: root (the pointer in CLAUDE.md and the next handover). qbank-learner there is for reading the screens to copy. qbank-admin there is older than the trunk: the admin clean-up merged on 2026-12-27 is not in it, so read the trunk's files with git show master:<path>.
Never touch the main folders of the other repos: they may be on another session's branch with its uncommitted files, so do not switch, stash, stage or commit there.
Check first whether Phase 6 is committed in qbank-homepage and in the root copy. If it is not, say so and stop.

Phase 7 (the roadmap has the full list). Boards, on https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v: Analysis, AnalysisPhone, Learners and LearnersPhone; RealLearner, RealPhone and RealThemes win for any window. Their source is in scratchpads/homepage-rework-2026-12/boards/canvas/project/, and photographs of the real screens in boards/real/.
- Question analysis at /question-analysis: the four views, "How QFoundry gets there" (the Foundry as an HTML part that recolours and stacks on a phone, without "Questions from writers"), and "What we won't tell you".
- For learners at /learners: Telegram or browser, nothing to install; one mobile number, one record; what to study next; the channel post.
- Each figure taken again from the bank and dated in src/pages/landing/data/figures.js. Each claim checked against what a customer's own account and the learner app show, not what the vendor sees.
- /engine, /telegram and /about go, with components/engine/, components/telegram/, sections/foundry/, components/walkthrough/ and any mockup left unused, and every link to them, in the other repos too. No redirects (H1). A change another repo needs is put to me first.
- routes.js, App.jsx, public/sitemap.xml, header and footer, and rule 9's /engine exception.

Things to know:
- The landing page's parts are in src/pages/landing/components/home/. ScaledScreen draws an app screen at its real size and scales it; PrepPractice and PrepHome are the two real Prep screens; YearStrip and AskedTag are in use. "Product windows" in docs/features/marketing-pages.md says how a new one is made.
- .landing-studio, .landing-studio-editor and .landing-prep in landing-theme.css carry the apps' colours. Never nest two of them. .landing-illustration and .landing-illustration-prep pin the old drawings to light and go with them.
- routes.js already sends a demo request from /engine as "question_analysis"; move that to the new address.
- Marigold means "asked again" only, and 42% always stands beside 5%.
- A new pair of colours goes in scripts/check-contrast.mjs.
- public/docs/sample_paper.pdf carries the previous brand and nothing links to it. It is mine to decide on, so ask before removing it.
- The second stack: bash scratchpads/homepage-rework-2026-12/phase-5/stack.sh up -d --build homepage. Studio is on 8180, the site on 8183, over a copy of the database, beside the main stack on 8080 to 8083 and sharing nothing with it. Its Studio is older than the trunk; the main stack's image qbank-admin:local, in a throwaway container on that stack's network, shows the trunk's screens.
- phase-6/walk.cjs, paint.cjs, full.cjs, diff.cjs and cap/ are Phase 6's walk, paint measurement, page photographs and window comparisons.

Exit: ten addresses in the sitemap, each opening, and no link anywhere to a page that is gone. Both pages match their boards at 1440, 1280 and 390 wide. lint, build, check:copy, check:env and check:contrast pass, and Phase 6's walk still passes.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- Ask before rebuilding the main stack: another session may be using it.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Leave pnpm-lock.yaml out when only its line endings changed. Push nothing.
- Close with a short summary and the Phase 8 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply.

Cautions: never open scratchpads/creds-prod.txt or print a .env file. No em dashes in anything a reader sees.
```
