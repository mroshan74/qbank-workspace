# Handover: Homepage rework, Phase 5 (Pricing and Contact, live)

Paste the block below into a fresh session to start Phase 5.

```
Start Phase 5 of the homepage rework: qbank-homepage/docs/roadmaps/homepage-rework-2026-12.md, on the branch homepage-rework-2026-12. Phase 5 makes Pricing and Contact live: the site reads its prices from the API, and "Request a demo" becomes a form that reaches Studio's Enquiries. Read the whole roadmap first: H1 to H14 and P1 to P6 are settled, so do not ask them again.

Where it stands (2026-12-27): Phases 1 to 4 are done. The API answers public prices and takes demo requests, Studio sets the offer and lists the requests, and every page has the new look in Light, Dark and Black with six colours. The homepage still calls no API; this phase changes that. Nothing is pushed.

Work in:
- Homepage: qbank-homepage, its own folder, already on the branch.
- Copies under scratchpads/homepage-rework-2026-12/: qbank-deploy (comments and docs), root (the pointer in CLAUDE.md, INTEGRATION.md's status line, the handover), and qbank-api, qbank-admin, qbank-learner and qbank-writer for the one line about this site in their docs.
Never touch the main folders of the other repos: they may be on another session's branch with its uncommitted files, so do not switch, stash, stage or commit there.
Check first whether Phase 4 is committed in qbank-homepage and in the root copy. If it is not, say so and stop.

Phase 5 (the roadmap has the full list). Boards, on https://claude.ai/artifact/MJLqMC44qerkR3hhAy6k7v: Pricing, Contact, Parts, and their phone versions. Their source is in scratchpads/homepage-rework-2026-12/boards/canvas/project/. The contract is "Public prices and enquiries contract (0104)" in INTEGRATION.md, and decision qbank-api/doc/decisions/0104-public-prices-and-enquiries.md.
- nginx.conf and vite.config.js pass on exactly GET /api/public/plan-prices and POST /api/public/enquiries. Every other /api/ address keeps its 404. nginx sends X-Forwarded-For, which the limit per address reads, and the site still starts with the API down.
- src/services/publicApi.js on fetch, with no HTTP library.
- Pricing.jsx and components/pricing/ rebuilt: the figures leave data/plans.js, what each plan includes stays. Four states: loading, the normal price, an offer, and unreadable ("Ask for today's price"). An old price is never shown as today's. "2 months free" only while it is true of every plan shown (P6). Prices out of the structured data. The FAQ cut to the approved four.
- Contact.jsx rebuilt with the form and its states: a number we can't use, sending, sent, and not sent, which keeps what was typed and offers WhatsApp. Every "Request a demo" and "Ask for" button carries its page and plan along.
- WhatsApp and the phone number in src/lib/site.js. WhatsApp hides while its number is empty.
- Privacy.jsx: what an enquiry holds, why, and how long it is kept (P3).
- The docs that say this site calls no API, here and in the other repos.

Things to know:
- The look is built. Use the tokens in landing-theme.css, Button, SectionHeading and PageHero as they are; a new pair of colours goes in scripts/check-contrast.mjs. "Theme and colour" and "Design" in docs/features/marketing-pages.md explain them.
- Marigold means "asked again" only, so an offer is not marigold.
- Contact is no longer in the header: it is behind every Request a demo, and in the footer.
- Moving between pages keeps the old page up until the next is ready, so the prices need a loading state of their own.
- The visitor's details never go in an address, because nginx logs addresses.

Needed from me: which number is on WhatsApp, which number takes calls, and whether support@qfoundry.in receives mail.

Exit: on the stack at 127.0.0.1:8083, a price changed in Studio shows within 5 minutes; a request sent from a phone width lands in Studio with the right page, plan and price; with the API stopped, both pages still open and say what to do. /api/config and /api/auth/login on this host answer 404. Every state is walked in Light, Dark and Black. lint, build, check:copy, check:env and check:contrast pass.

How to work:
- One phase, then stop. Open with a short brief, and put a real choice to me in the picker, the recommended answer first.
- The exit needs the local stack with this branch's API and Studio. It was running the admin cleanup's images on 2026-12-27: ask before rebuilding it.
- Tick a box only when it is done and its docs are updated in the same change.
- Commit only on my word, one commit per repo, naming the files. Push nothing.
- Close with a short summary and the Phase 6 prompt, filed in the root copy's docs/roadmaps/handover/ and pasted in the reply. Release this phase together with Studio's Phase 3, because Billing already says "Shown on the homepage": the API first, then the admin and the homepage.

Cautions: never open scratchpads/creds-prod.txt or print a .env file. No em dashes in anything a reader sees.
```
