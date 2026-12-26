# Handover: Homepage rework, Phase 3 (offer prices and Enquiries in Studio)

Paste the block below into a fresh session to start Phase 3.

```
Start Phase 3 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 3 is Studio (qbank-admin): offer prices on the Billing settings, what each price brought in, a first payment pre-filled from the offer, and a new Enquiries page. Read the whole roadmap first, then decision 0104 in full with its "Settled in Phase 2": H1 to H14, P1 to P6 and D1 to D15 are settled, so do not ask them again.

Where it stands (2026-12-26): Phases 1 and 2 are done. The API answers public prices and takes demo requests; nothing uses it yet. The routes and shapes are in "Public prices and enquiries contract (0104)" in the root copy's INTEGRATION.md. Nothing is pushed.

Work in the copies, never in the main folders (they may be on another session's branch with its uncommitted files: do not switch, stash, stage or commit there):
- Admin: make one from the workspace root, then run pnpm install in it:
  git -C qbank-admin worktree add ../scratchpads/homepage-rework-2026-12/qbank-admin -b homepage-rework-2026-12 master
- API: scratchpads/homepage-rework-2026-12/qbank-api (built, node_modules in place). Root: .../root.
- Homepage: qbank-homepage, its own folder, already on the branch (the roadmap's boxes).
Check first whether Phase 2 is committed in every copy, and whether the admin cleanup has merged into master and main since. If it has, say so and ask before bringing it in: it changes the same admin's menu and settings.

Phase 3 (the roadmap has the full list). Boards: Billing and Enquiries, on the Studio side page of https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v. The alert drawn on the Enquiries board is overruled (P2).
- Billing settings: offer prices beside each plan's, the offer's name and last day, and the hint "Shown on the homepage and pre-fills a first payment."
- Under it, What each price brought in: GET /enquiries/price-periods.
- Record payment: a first payment starts from `today`, not `effective` (useRecordSubscriptionEntry.js reads `effective` now). Renew does not change.
- Manage > Enquiries at /enquiries, after Revenue. The Telegram message already links to that address. Tabs New, Contacted, Customer, Closed with counts; one move per row; delete; filters behind the filter button.
- apiPaths, a service file, and three enum mirrors: enquiryRuns, enquiryStatus, enquiryPage. check:drift flags them until then.
- Docs: a feature doc for Enquiries, and the Billing part of the settings doc.

Things to know:
- Saving prices without `offer` ends a running offer, so the form must always send the one it loaded.
- The API refuses a bad offer with a sentence meant for a reader ("The offer's last day has passed. Choose today or a later day."). Show it as it is.
- The list's filter for the page asked from is `askedFrom`; `page` is the paging.
- `price` on a row is null if its period can't be read, and `offer` is null once the offer has ended.
- An enquiry holds a person's name and number. Keep both out of the address bar, of log lines and of error reports.

Where to look:
- src/pages/settings/sections/paper-exports/PlanPricesSection.jsx and hooks/usePlanPricesSettings.js
- src/modals/record-subscription-entry/
- src/pages/revenue/ for a superadmin page, src/pages/leads/ for a list of people
- src/components/common/table/filter-bar/ for the filters, StatusSegmentedControl for the tabs
- DESIGN.md section 6.13

Exit: walked as the superadmin, a vendor admin and a customer owner, in Light and Black, at 1280 and 1440 wide. A price saved here is on the public route within 5 minutes. lint, build, check:copy and check:drift pass.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- The local stack was running the admin cleanup's images on 2026-12-26. Ask before rebuilding it. Until then use the branch's API on port 5055 over a copy of the stack's database (every queue off, no OpenAI key, no Telegram or ops bot token) and the branch's own dev server.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary and the Phase 4 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply.

Cautions: never open scratchpads/creds-prod.txt or print a .env file; the local stack sends real SMS, so never call /auth/mobile/*. No em dashes in anything a reader sees.
```
