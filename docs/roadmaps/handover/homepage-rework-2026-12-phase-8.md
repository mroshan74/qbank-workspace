# Handover: Homepage rework, Phase 8 (the walk and the merge)

Paste the block below into a fresh session to start Phase 8.

```
Start Phase 8 of the homepage rework, the last one: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 8 walks everything the rework built and, on my word, merges it. Read the whole roadmap first: H1 to H14 and P1 to P6 are settled, so do not ask them again.

Where it stands (2026-12-27): Phases 1 to 7 are done. The API, Studio's offer prices and Enquiries, the look with its themes, Pricing, Contact, the landing page, Question analysis and For learners are built, and /engine, /telegram and /about are gone. Nothing is pushed.

Work in:
- Homepage: qbank-homepage, its own folder, already on the branch. Its main has not moved.
- Copies under scratchpads/homepage-rework-2026-12/: root, qbank-api, qbank-admin, qbank-deploy, qbank-learner, qbank-writer, all on the branch.
Never touch the main folders of the other repos without asking: they may be on another session's branch with its uncommitted files, so do not switch, stash, stage or commit there. The merge itself needs them, so ask me first and check each one is clean and on its trunk.
Check first whether Phase 7 is committed in qbank-homepage, the root copy and the qbank-api copy. If it is not, say so and stop.

First, bring the trunks into the branch. The admin clean-up merged on 2026-12-27, so on that day qbank-api's branch was 10 commits behind master, qbank-admin's 14 and qbank-deploy's 4, and the root's was behind too. A trial merge found conflicts in:
- qbank-api: ARCHITECTURE.md, CLAUDE.md, doc/README.md
- qbank-admin: docs/arch/08-layout-navigation.md, src/components/sidebar/navConfig.js (keep both: the clean-up's menu, with Enquiries under Manage)
Merge the trunk into the branch in each copy, keep both sides' work, and check it. A merge is a commit, so ask me first.

Phase 8 (the roadmap has the full list):
- Every page on the rebuilt stack at 390, 768, 1280 and 1440 wide, in all 13 looks, with reduced motion on and off, in Firefox as well as Chromium.
- Every product window beside the app as it is that day (H13), the bot's post on For learners included.
- By keyboard alone: the theme menu, the editor's steps, the form.
- End to end: change the price, send a request, see the alert's text, mark it Customer, and see it counted under the right price. The alert goes to a stand-in, never my live chat without asking.
- Every check in every touched repo, and both probes (probe:enquiries and check:isolation, last at 93 of 93 and 412 of 412).
- I read the site on my own phone, so tell me how to open it there.
- The commit and the merge on my word, the stack rebuilt from the trunks, the root pointer and the roadmap's status brought up to date.

Things to know:
- The second stack: bash scratchpads/homepage-rework-2026-12/phase-5/stack.sh up -d --build homepage. Studio is on 8180, the learner app on 8181, the site on 8183, over a copy of the database, sharing nothing with the main stack on 8080 to 8083. Rebuild its api and web once the trunks are in.
- The walks, in scratchpads/homepage-rework-2026-12/phase-7/: walk.cjs (the ten addresses, the links, both new pages in 13 looks; "looks" and "links,clicks,keys" can run at the same time), walk6.cjs (Phase 6's walk of the landing page and the form, now over ten addresses), shift.cjs (the layout shift with the font held back), shoot.cjs (whole-page pictures). phase-6/ holds the window comparisons (cap/, diff.cjs) and the paint measurement (paint.cjs).
- walk6.cjs posts a demo request to the second stack's own database.
- Open in Telegram on For learners opens the browser app until the production bot's name is in PREP_TELEGRAM_URL (src/lib/site.js). Ask me for the name.
- The question-intelligence flag ships off. It has to be on in production before the homepage is deployed, because the site sells what is behind it.
- Deploy order: the API, then the admin, then the homepage. Pushing deploys, so never push without my word.

Exit: I have said yes on the phone and on a desktop, and the trunks hold the work.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- Ask before rebuilding the main stack: another session may be using it.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary of the whole rework, what I still owe, and the deploy steps.

Cautions: never open scratchpads/creds-prod.txt or print a .env file. No em dashes in anything a reader sees.
```
