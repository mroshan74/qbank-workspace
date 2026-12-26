# Handover: Homepage rework, Phase 2 (public prices and enquiries, the API)

Paste the block below into a fresh session to start Phase 2.

```
Start Phase 2 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 2 is the API: the prices anyone can read, the offer, the price periods, and the demo requests. Read the whole roadmap first, then decision 0104 in full: H1 to H14, P1 to P6 and D1 to D15 are settled, so do not ask them again.

Where it stands (2026-12-26): Phase 1 is done, documents only. Decision 0104 is written and marked proposed. The contract is "Public prices and enquiries contract (0104)" in the root copy's INTEGRATION.md. Nothing that runs has changed. Nothing is pushed.

Work in the copies, never in the main folders (they may be on another session's branch with its uncommitted files: do not switch, stash, stage or commit there):
- API: scratchpads/homepage-rework-2026-12/qbank-api. It has no node_modules yet: run pnpm install there.
- Root: scratchpads/homepage-rework-2026-12/root.
- Deploy: make one from the workspace root, for one line in the compose files:
  git -C qbank-deploy worktree add ../scratchpads/homepage-rework-2026-12/qbank-deploy -b homepage-rework-2026-12 main
- Homepage: qbank-homepage, its own folder, already on the branch (the roadmap's boxes).
Check first whether the admin cleanup has merged into master and main since. If it has, say so and ask before bringing it in.

Phase 2 (the roadmap has the full list):
- Prices: an optional offer beside the list prices, a pure function that answers the price on a given day in Indian time, the refusals in D3, each change kept as a period (D5), GET /api/public/plan-prices.
- Enquiries: src/enquiries/ shaped like src/leads/, POST /api/public/enquiries, the staff routes (superadmin only), one row a number while New (a partial unique index), Closed ones expiring after 12 months (a TTL index), the counts per period (D14).
- The alert: page, plan and a link, never who. Export OpsAlertSender from OpsModule, and give it an hourly allowance of its own. STUDIO_APP_URL comes from ADMIN_HOST in qbank-deploy's compose files, as LEARNER_APP_URL comes from LEARNER_HOST.
- Two enums on GET /api/config. The learner's and writer's drift manifests list them as back office only: those two repos need copies of their own on the same branch, for that one change each.
- pnpm run probe:enquiries, and the staff routes in check:isolation.
- Docs: doc/02-modules.md, doc/03-data-model.md, 0104 marked accepted, and the final staff paths and shapes written into the contract.

Where to look:
- src/common/plan-prices.ts, src/app-settings/dto/plan-prices.dto.ts and updatePlanPrices (it overwrites, with no history)
- src/leads/ (the module's shape), src/common/phone.ts, src/common/month-ist.ts
- src/ops/ops.module.ts, src/ops/ops-alert.sender.ts, OPS_TIMING, and maxClientErrorAlertsPerHour for an allowance of its own
- src/config/throttler.config.ts and CLIENT_ERROR_THROTTLE for a public route's limit
- src/otp/ for the TTL index
- src/subscriptions/ revenue.controller.ts for a superadmin controller

Exit: probe:enquiries, probe:revenue and check:isolation pass over a copy of the stack's database. An offer ending today shows today and not tomorrow. A customer's owner and a learner are refused on every staff route.

How to work:
- One phase, then stop. Open with a short brief: the module, the routes with their shapes, and anything 0104 left open. Put a real choice to me in the picker, the recommended answer first.
- Run the branch's API on its own port (5055) over a copy of the stack's database, with every queue off, no OpenAI key, and no Telegram or ops bot token. Never probe the stack's own database: the probe writes.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary and the Phase 3 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply.

Cautions: never open scratchpads/creds-prod.txt or print a .env file; the local stack sends real SMS, so never call /auth/mobile/*. No em dashes in an exception message or anything a reader sees. Nothing from the form in a log line.
```
