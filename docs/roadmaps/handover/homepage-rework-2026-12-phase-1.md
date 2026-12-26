# Handover: Homepage rework, Phase 1 (rules and contract, docs only)

Paste the block below into a fresh session to start Phase 1.

```
Start Phase 1 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 1 is documents only, no code. Read the whole roadmap first: its status, decisions H1 to H14 and "H13 in full" are settled, so do not ask them again.

Where it stands (2026-12-26): every board is approved (https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v), the page "Real windows and other pages" for H13 and H14 included. The roadmap is committed in qbank-homepage on its branch (a2c8384), cut from main. No phase has started. Nothing is pushed.

First, two things:
1. Settle P1 to P6 (the roadmap's "Proposed" table) with me in the interactive picker, the recommended answer first, with a short brief on each in the reply. The picker takes four questions at a time.
2. Work the API and the root in separate copies. Their main folders are on admin-cleanup-2026-12 with another session's uncommitted files: do not switch, stash, stage or commit there. The root copy is ready at scratchpads/homepage-rework-2026-12/root, on the branch homepage-rework-2026-12, cut from main. Make the API one from the workspace root:
   git -C qbank-api worktree add ../scratchpads/homepage-rework-2026-12/qbank-api -b homepage-rework-2026-12 master
   qbank-homepage is worked in its own folder, already on the branch.

Phase 1 (the roadmap has the full list):
- Write the answers to P1 to P6 into the roadmap.
- API copy: doc/decisions/0104-public-prices-and-enquiries.md, indexed in doc/README.md. 0102 and 0103 belong to the admin cleanup and are not on master yet, so the gap in the numbers is expected. It covers the two public routes, what is stored, who reads it, how long it is kept, the P2 exception to 0075 (D12: ops alerts carry nothing personal), and why the server looks up the price an enquiry records.
- Root copy: a "Public prices and enquiries contract (0104)" section in INTEGRATION.md; the lines there and in CLAUDE.md that call the homepage static, or say it never calls the API, corrected; a short pointer to this roadmap in CLAUDE.md.
- qbank-homepage: CLAUDE.md ("No API, no CORS entry, no seams" becomes two public routes and nothing else; rule 9 rewritten to H8; a new rule 10 from H13 and H14); docs/features/marketing-pages.md ("purple only", the mockups being "always light", the Contact form section); a note at the head of homepage-conversion-funnel-2026-11.md and homepage-polish-2026-11.md saying this roadmap replaces them, with their rows in docs/roadmaps/README.md.
- Write the rules so they are true today: the site calls no API until Phase 5, and the old windows stay until Phases 6 and 7. Say which phase changes what.

Where to look:
- API: doc/decisions/0082 (plan prices and Revenue), 0075 (the ops bot), 0061 (consented leads, the closest shape to an enquiry); src/common/plan-prices.ts, src/app-settings/dto/plan-prices.dto.ts, src/leads/, src/ops/ops-alert.sender.ts, src/config/throttler.config.ts. Check each claim in 0104 against these.
- Root: INTEGRATION.md's topology drawing, the hosts table, the Subscription contract's price list (GET /app-settings/plan-prices, for signed-in users, stays as it is) and the Monitoring contract.
- Homepage: nginx.conf (every /api/ address answers 404 today), vite.config.js, src/lib/site.js.

Exit: I have read decision 0104 and the contract, and no document still tells a new session that this site may never call the API or may only be purple. Search all three repos for "calls no API", "static", "purple only" and "always light" to prove it.

How to work:
- One phase, then stop. Tick a box only when it is done. Show me 0104 and the contract section before asking to commit.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- pnpm check:copy and pnpm lint in qbank-homepage. No stack rebuild is needed: nothing that runs changes.
- Close with a short summary of what changed and the Phase 2 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply.

Cautions: never open scratchpads/creds-prod.txt or print a .env file; the local stack sends real SMS, so never call /auth/mobile/*. No em dashes in anything a reader of the site sees.
```

For Phases 4 to 7: the boards' source, and the real screens captured on 2026-12-26 with the
scripts that took them, are in `scratchpads/homepage-rework-2026-12/boards/` (not in git; see
its README).
