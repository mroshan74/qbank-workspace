# Integration Contract — qbank

**This is the single source of truth for the seams between the repos.** The root `AGENTS.md`/`CLAUDE.md` and every sub-project "Sibling project" section link here. When a change spans a frontend and the backend, read this file first.

**One API, three app frontends, and a static marketing site.** They serve different audiences and are never interchangeable:

| Repo | Role | Stack | Governs itself via |
|------|------|-------|--------------------|
| `qbank-api` | Backend (owns data + rules) | NestJS 11 + MongoDB, pnpm, Zod-first DTOs, hybrid RBAC | [qbank-api/CLAUDE.md](qbank-api/CLAUDE.md) |
| `qbank-admin` | **Staff** frontend — the back office | Vite + React/JSX, pnpm, shadcn, Datadog-style UI | [qbank-admin/CLAUDE.md](qbank-admin/CLAUDE.md) |
| `qbank-learner` | **Learner** frontend — mobile-first, sign in by phone, download a traced paper | Vite + React/JSX, pnpm, shadcn, mobile-first light-only UI | [qbank-learner/CLAUDE.md](qbank-learner/CLAUDE.md) |
| `qbank-writer` | **Writer** frontend — a question writer adds questions to the exam papers assigned to them and sees only their own work. A fork of the old writer portal (`psc-data-builder/pdb-client`). **Being built:** [roadmap](qbank-writer/docs/roadmaps/writer-portal.md) | Vite + React/JSX, pnpm, **Mantine** (the old portal's UI, kept on purpose), mobile-first | [qbank-writer/CLAUDE.md](qbank-writer/CLAUDE.md) |

> **The admin and the learner app do not share a surface.** The admin calls `/api/exam-papers/*` and `/api/questions/*` behind `exam-paper:*` / `question:*` permissions; the client calls `/api/papers/*` behind `paper:read` / `paper:download` and can reach nothing else. That split is the reason one stray field on an admin response DTO cannot arrive on a learner's phone — so **never add a consumer route to the admin controller**, and never hand a consumer an admin response DTO. See [decision 0031](qbank-api/doc/decisions/0031-server-minted-trace-code.md).
>
> **`qbank-writer` is the first non-admin frontend on the staff surface.** It calls `/api/exam-papers/*` and `/api/questions/*` with a staff token whose role is `writer`, never `/api/papers/*`. Three rules follow, in every repo:
>
> 1. **It never needs more than the `writer` role's default permissions** (`question:create/read/update/delete/restore`, `exam-paper:read`, `taxonomy:read`). Changing those defaults in `src/common/permissions.ts` is a change to this app.
> 2. **A change to a request or response DTO on `/questions/*` or `/exam-papers/*` names `qbank-writer` in its handoff note**, beside the admin. Its routes and fields are listed in [qbank-writer/docs/roadmaps/writer-portal.md](qbank-writer/docs/roadmaps/writer-portal.md) (the mapping tables).
> 3. **Every list it shows is keyed on the caller** (`assignedTo=me`, `createdBy=<my id>`). Since [decision 0056](qbank-api/doc/decisions/0056-writer-limits.md) (2026-11-07) the API **limits a writer's writes**: a caller without `exam-paper:update` links a question only to a draft paper assigned to them (403 or 400 otherwise, on create and on a PATCH that changes `source.examId`), and only a caller with `question:verify` or `question:publish` may reject. It does **not** yet limit a writer's *reads*; it only filters when asked. Open items: [qbank-writer/docs/todos/writer-portal-backend-gaps.md](qbank-writer/docs/todos/writer-portal-backend-gaps.md).
>
> They also do not share code. The client's PDF engine (`qbank-learner/src/pdf/`) is a **port** of the admin's exporter, not an import — roughly 1,800 lines copied verbatim. Nothing links the two copies; a fix to one is a fix to one. See the "PDF engine" note under the consumer seam changes below.

---

## Topology

```
development (cross-origin)
  qbank-admin  ──HTTP──▶  qbank-api
    Vite dev @ :5173               NestJS @ :5000, global prefix /api
    xior baseURL =                 GET /api/config             (public,  enums)
      VITE_BACKEND_URL + "/api"    GET /api/config/permissions (auth,    registry)
      (= http://localhost:5000/api)
                                 ▲
  qbank-learner ──HTTP─────┤
    Vite dev @ :3000, strictPort   both origins must be named in CLIENT_URL
    same xior baseURL shape        (comma-separated) or CORS refuses one
                                 │
  qbank-writer ──same-origin─────┘ (from Phase 1 of its roadmap)
    Vite dev @ :5180, strictPort   NOT cross-origin: Vite's server.proxy
    axios baseURL = "/api"         forwards /api to :5000, so it needs
                                   no CLIENT_URL entry

production (same-origin per host — four hostnames, four certificates)
  browser ──HTTPS──▶ traefik ──┬─ Host(HOMEPAGE_HOST) qfoundry.in (+ www. ──301──▶ apex)
                               │    homepage (nginx) ── marketing site, static, no /api
                               │
                               ├─ Host(ADMIN_HOST)   studio.qfoundry.in
                               │    web (nginx) ── admin SPA
                               │          ├───── /api/* ──proxy──┐
                               │          └───── /fonts/* (PDF faces)
                               │                                 │
                               ├─ Host(LEARNER_HOST) prep.qfoundry.in
                               │    learner (nginx) ── learner SPA
                               │           ├───── /api/* ──proxy──┤
                               │           └───── /fonts/* (PDF faces)
                               │                                  │
                               └─ Host(WRITER_HOST)  writer.qfoundry.in
                                    writer (nginx) ── writer SPA
                                           ├───── /api/* ──proxy──┤
                                           └───── /fonts/* (Malayalam)
                                                                  ▼
    baseURL = "/api" in all three apps api :5000 — not routed by traefik,
    (no backend host in any bundle)    publishes no host port
```

Two SPAs cannot both own `/` behind one origin, which is why the learner app is a second hostname rather than a path prefix, `qbank-writer` a third `Host()` router, and the marketing site (`qbank-homepage`, carved out of the admin on 2026-11-07) a fourth at the apex. The hostnames are decided (QFoundry, `qfoundry.in`); the server-side cutover that makes them live is Phase 4 of [docs/roadmaps/qfoundry-brand-and-hostnames.md](docs/roadmaps/qfoundry-brand-and-hostnames.md).

- Backend port: **`PORT=5000`** ([qbank-api/.env](qbank-api/.env)), global prefix **`/api`**.
- Frontend base URL: **`VITE_BACKEND_URL + "/api"`** — `VITE_BACKEND_URL=http://localhost:5000` in each frontend's `.env.development`. HTTP client is `xior` (fetch-based); all path strings live in that repo's `src/services/configs/apiPaths.js` ([admin](qbank-admin/src/services/configs/apiPaths.js), [client](qbank-learner/src/services/configs/apiPaths.js)).
- **The client's dev port is pinned.** [qbank-learner/vite.config.js](qbank-learner/vite.config.js) sets `strictPort: true`, so a busy :3000 fails at startup rather than silently landing on :3001. It has to: the API allowlists dev origins **by name**, so a client on an unexpected port fails every request with a missing `Access-Control-Allow-Origin` — which reads as a backend fault several steps away from the actual cause. Widening `CLIENT_URL` instead would make the origin non-deterministic and invite the same confusion on the next free port.
- **The handshake has two halves, with two different mechanisms.** This is deliberate, not an unfinished migration:

| What | Mechanism | Frontend copy? |
|---|---|---|
| **Permission registry** (`list`, `roleDefaults`) | `GET /api/config/permissions` — **authenticated**, fetched at runtime via `usePermissionRegistry()` | **None.** Deleted. *(Admin only — the client never reads the registry: it has no access editor, and a learner's two permissions gate one button.)* |
| **Enums** | `GET /api/config` — public. Each frontend keeps its own `src/lib/enums.js` and verifies it with **`pnpm check:drift`** | Yes, by design — in **both** frontends, independently |
| **A user's own access** | `GET /api/users/me/permissions` | Cached in the auth store *(admin gates on it; the client does not — see below)* |

See [decision 0010](qbank-api/doc/decisions/0010-config-endpoint-as-source-of-truth.md) and [decision 0026](qbank-api/doc/decisions/0026-permission-registry-endpoint.md).

> **Why enums are not fetched.** ~50 frontend files compare against them with `===`. A runtime value that arrives late or missing turns `status === QUESTION_STATUS.PUBLISHED` into a silently dead branch — worse than a stale label, which is at least visible. And several frontend option lists are deliberate curated subsets (`PRIMARY_ROLE_OPTIONS` drops `superadmin`, `SELECTABLE_PAPER_CATEGORY_OPTIONS` drops `exam_copy`, `QUESTION_SORT_OPTIONS` drops `recentlyVerified`) that deriving from config would silently un-filter. **`/api/config` is a validation universe, not a UI menu.** So the copy stays and a build-time diff keeps it honest.
>
> **Why the registry is fetched.** It is pure data — nothing branches on `PERM.FOO`. Groups derive from the `resource` half of `resource:action`, so a permission added to `src/common/permissions.ts` reaches the access editor with **no frontend change**. And the editor previews what a user *would* inherit under an unsaved draft role, a question no per-user endpoint can answer.
>
> **Resolved (August 2026):** all four drifts are closed — `question:bulk-import-formula` is registered in the backend (granting it previously returned a 400), `seeder:run` and `ai-tagging:open-folder` now reach the editor, and `for_tagging` is present. A stray `kas_level`, in no backend enum at all, was removed. *(Since then `ai-tagging:open-folder` was retired with decision 0052, and `question:bulk-import-formula` is being retired with the import wizard, see the Classification contract below; a retired override is filtered out by `knownOverrides` on every response and token.)*

> **Paper type / category sync (done):** `examType` was narrowed from four values to two — `exam_paper` | `custom_paper` — and a new **`paperCategory`** enum (`practice`, `quiz`, `current_affairs`, `exam_copy`) was added for what a builder paper is *for*. Both are published in `/api/config` (`examTypes`, `paperCategory`) and mirrored in [qbank-admin/src/lib/enums.js](qbank-admin/src/lib/enums.js) as `EXAM_TYPE` / `PAPER_CATEGORY` in the same change. `category` is optional with **no schema default**, so seeding and real-paper ingest were untouched and no migration was needed — but that also means the narrowed `examTypeSchema` will reject any pre-existing `practice_paper` / `mock_exam` row on read. See [qbank-api/doc/decisions/0023-paper-type-vs-category.md](qbank-api/doc/decisions/0023-paper-type-vs-category.md) and [qbank-admin/docs/features/paper-builder.md](qbank-admin/docs/features/paper-builder.md).

> **Delete-framework sync (done):** the unified delete framework added `exam-paper:restore` and `question:purge` / `user:purge` / `exam-paper:purge` to the backend registry ([src/common/permissions.ts](qbank-api/src/common/permissions.ts)) and mirrored them in the frontend registry ([user-management/data/constants.js](qbank-admin/src/pages/user-management/data/constants.js)) in the same change. `*:purge` is superadmin-only (in no role default). See [qbank-api/doc/decisions/0019-soft-delete-plugin.md](qbank-api/doc/decisions/0019-soft-delete-plugin.md) and [qbank-admin/docs/features/delete-framework.md](qbank-admin/docs/features/delete-framework.md).

> **Global paper defaults (done):** a new `app-settings` key `paper-defaults` stores workspace-wide default values for editor layout, typography, watermark, and export page size. `GET /api/app-settings/paper-defaults` is ungated; `PUT /api/app-settings/paper-defaults` requires `settings:manage`. The frontend merges these defaults into every loaded paper underneath per-paper saved settings and above the hardcoded `DEFAULT_PAPER` fallback. See [qbank-admin/docs/features/settings.md](qbank-admin/docs/features/settings.md). **For the watermark this is superseded by the [Watermark contract](#watermark-contract-0080)** (decision 0080, 2026-11-21): an organization that is off wins over a paper, and the keys follow key by key.

---

## Cross-project change protocol (contract-first)

When a feature touches both sides, **agree on the contract before writing either side**, then build back-to-front:

1. **Define the contract** — endpoint path, request DTO, response DTO, any new enum values, any new permissions.
2. **Implement the backend** — DTOs, service, controller, enums, permissions; expose anything the UI consumes via `/api/config`.
3. **Consume from the frontend** — add the `API_PATHS` entry + service function, then the UI. Read enums/permissions from config; never hardcode what the backend owns.

### The four seams — keep these in sync in the same change

"Frontend" below means **whichever frontend consumes the change** — and sometimes more than one. A change on `/questions/*` or `/exam-papers/*` reaches **both** the admin and `qbank-writer`. A new enum that only the back office renders needs no client mirror; one both apps render needs two, each verified by that repo's own `pnpm check:drift`.

| Seam | Backend does | Frontend does |
|------|--------------|---------------|
| **1. Enums** | Add a four-export Zod-first block in [src/common/enums.ts](qbank-api/src/common/enums.ts) and wire it into `/api/config` ([app-config.service.ts](qbank-api/src/app-config/app-config.service.ts) + [get-config.dto.ts](qbank-api/src/app-config/dto/get-config.dto.ts)). | Mirror it in that repo's `src/lib/enums.js` — plus a label in [options.js](qbank-admin/src/lib/options.js) (admin) or a `*_LABELS` map beside the values (client) — then run **`pnpm check:drift`**. Register it in that repo's `scripts/drift-manifest.mjs`; a deliberate subset needs a written reason. **A frontend that deliberately does not mirror it still records that**, in the client's `NOT_MIRRORED`. **Writer:** the same `src/lib/enums.js` + `*_LABELS` + `NOT_MIRRORED` shape as the client, with its own `pnpm check:drift` (from Phase 2 of its roadmap). |
| **2. Permissions / RBAC** | Register each `resource:action` in [src/common/permissions.ts](qbank-api/src/common/permissions.ts), decide its role defaults, and gate routes with `@RequirePermissions(PERMISSIONS.X)`. **No config wiring needed** — the registry is served from `PERMISSIONS_LIST` directly. | **Admin:** nothing to mirror; it appears in the access editor automatically. Gate UI on `useHasAccess()`. **Client:** nothing at all — it gates on *being signed in*, not on permissions (see the consumer seam notes below). **Writer:** nothing to mirror; one gate (`WriterGate`) admits an account whose role is `writer`, whose effective permissions include `question:create` and exclude `question:publish`. A change to the `writer` role's defaults is a change to this app. |
| **3. Endpoints** | Every route ships a request **and** response DTO (`createZodDto`). A consumer route goes in `src/papers/`, never in the admin controller. | Add the path to `API_PATHS` ([admin](qbank-admin/src/services/configs/apiPaths.js), [client](qbank-learner/src/services/configs/apiPaths.js), writer: `qbank-writer/src/services/configs/apiPaths.js` from Phase 2) + a function under that repo's `src/services/apis/` (`src/services/network/` in the writer, inherited from its fork source). Never inline URL strings. |
| **4. User-facing copy** | Returns data + mechanisms (schema fields, status codes). **Exception messages are the exception**: they render verbatim in a frontend toast, so they follow the copy rule too. | Translates to plain business language — no schema jargon in UI. The audiences differ: admin copy addresses staff ([docs/arch/12-user-facing-copy.md](qbank-admin/docs/arch/12-user-facing-copy.md)), client copy addresses a learner who has never seen a back office ([docs/arch/12-user-facing-copy.md](qbank-learner/docs/arch/12-user-facing-copy.md)), writer copy addresses a paid question writer who knows the old portal's words ([docs/arch/12-user-facing-copy.md](qbank-writer/docs/arch/12-user-facing-copy.md)). |

> **No em dashes in user-facing copy, in any repo.** Use a comma, a
> colon, parentheses, or two sentences. The only exceptions are an en dash in a
> genuine numeric range (`Questions 1–50`, `A–D`, `70–84%`) and `—` alone as an
> empty-value placeholder. Every frontend gates this with **`pnpm check:copy`**
> (`scripts/check-copy.mjs`, one allowlist per repo); the API has no checker, so
> its exception messages are reviewed by hand against the same rule. Code
> comments, JSDoc, log lines and existing markdown keep their dashes — only what
> a reader sees is in scope. En dashes in `taxonomy-seed.json` topic titles are
> **deliberately left alone**: they are content, not chrome, and changing them
> means a re-seed. Reasoning: [qbank-learner/docs/arch/12-user-facing-copy.md](qbank-learner/docs/arch/12-user-facing-copy.md).

If you can only touch one repo in this session, do your side **and** leave a tagged handoff note (below) so the other side is not silently left out of sync.

4. **Sync the docs in the same change** — each repo has a "Documentation sync rule" in its `CLAUDE.md`/`AGENTS.md` mapping code areas to doc files (API: `doc/0X-*.md` tables; every frontend: `docs/arch/*` + `docs/features/*`). A cross-repo change is not done until every repo it touched has docs reflecting it.

---

## Paper lifecycle contract

**Every feature that creates, edits, lists, downloads, shares or changes the status of a paper follows these rules, in every repo.** The decision is [0040](qbank-api/doc/decisions/0040-paper-lifecycle-rules.md); the work to enforce it is phased in [paper-lifecycle-rules.md](qbank-api/doc/roadmaps/paper-lifecycle-rules.md). Until a phase lands, the code may still behave the old way, so check that roadmap's status table before relying on a rule.

| From | Allowed next steps |
|---|---|
| (create) | `draft`, always. No status picker on any create form. |
| `draft` | `published` (needs at least 1 question); deleted |
| `published` | `archived` only. Never back to `draft`, except the exam paper reopen below. |
| `archived` | `published` (republish); deleted; `draft` for a **superadmin only** |
| deleted | restore (prior status); purge (superadmin, deleted papers only) |
| `published` or `archived`, **`exam_paper` only** | `draft` in one step, with `exam-paper:reopen` (the `admin` role by default; superadmin implicit). [0041](qbank-api/doc/decisions/0041-exam-paper-reopen.md); enforced by the API since Phase 5 of [the admin roadmap](qbank-admin/docs/roadmaps/question-bank-paper-split-and-request-hygiene.md), offered in the admin UI from its Phase 6 |

- **Download:** a final copy needs `published` and at least 1 question. A superadmin may download a final copy at any status. A draft offers only the editor's watermarked preview copy. Nobody downloads a paper with 0 questions.
- **Originals are copy-only for a customer** (decision [0062](qbank-api/doc/decisions/0062-original-exam-papers-are-copy-only-for-customers.md), 2026-11-10). A caller outside the System organization takes no final copy of an `exam_paper` (403 on `POST /exam-papers/:id/downloads/claim` and `/downloads`, so single, bulk and editor downloads alike) and mints no share link for one (403 on `POST /share-links`); a customer's existing link on an original resolves to no link. It also may not read the original's editor document, the layout a PDF is rendered from (403 on `GET /exam-papers/:id/editor-document`, built and verified on 2026-11-10, [original-paper-layout-read.md](qbank-api/doc/roadmaps/original-paper-layout-read.md); the admin editor shows the API's sentence when a customer types an original's editor address; deploy the API first). It lists, opens and copies the original as before, and reads its questions in the Questions list; the copy is its own paper, prints its own name, and downloads and shares like any other. Decided by organization (`isVendorCaller`), never role, in `mayDistributeExamPaper` on both sides. Learners are unchanged. Phased in the admin's [client-feedback-round-5.md](qbank-admin/docs/roadmaps/client-feedback-round-5.md); **built and verified on the prod-parity stack on 2026-11-10** (258 of 258 isolation probes, a four-account browser walk), not merged or pushed. Deploy the API first, then the admin.
- **Visibility:** another organization, **including the vendor's staff and its superadmin**, and every public or shared surface, sees `published` papers only, and only the vendor's curators (`question:promote`) see another customer organization's at all. Archived and deleted papers never appear there. A foreign published paper is read-only: every write on it answers 404, and the vendor's way to take it is `POST /exam-papers/:id/promote`. The vendor's paper-builder pool and the editor's question references are System-only for a System caller. [0044](qbank-api/doc/decisions/0044-vendor-reads-published-writes-own.md), phased in [vendor-workspace-and-shared-library.md](qbank-api/doc/roadmaps/vendor-workspace-and-shared-library.md); until its API phases land, a superadmin still sees and edits everything.
- **Editing:** drafts only. A superadmin may edit a paper's details at any status. **One exception** (decision [0080](qbank-api/doc/decisions/0080-watermark-precedence.md) W6, 2026-11-21; built in the API and in the admin's View group, confirmed before every change): a `published` paper's watermark on/off, and nothing else, may change without unpublishing, through `PUT /exam-papers/:id/watermark` with `exam-paper:update`, asked of `canSwitchPaperWatermark`. See the [Watermark contract](#watermark-contract-0080).
- **Dates:** a `custom_paper`'s date of exam is today or later (Asia/Kolkata) and its year follows the date. An `exam_paper` (superadmin-only original) may carry any past date, year 2021 to the current year.
- **Naming:** "Exam paper" means an original PSC paper; "Custom paper" means one built in Paper Builder, and an exam copy is a custom paper. Titles and actions follow `examType`, which never changes after create.
- **Surfaces split by type:** the admin's Exam Papers page lists `exam_paper` only, and its create route (`POST /exam-papers`) creates nothing else. Custom papers are listed on Question Bank → Custom Papers and in Paper Builder, and are created only by generate, sample or duplicate. The learner list is `exam_paper` only, as before. Rolled out by [the admin roadmap](qbank-admin/docs/roadmaps/question-bank-paper-split-and-request-hygiene.md) (Phases 5 and 7).
- **One helper per side:** `qbank-api/src/common/paper-lifecycle.ts` and its mirror `qbank-admin/src/lib/paperLifecycle.js`. Ask the helper; never compare `status` inline.

### Before building a feature that touches papers

Answer these in the feature's roadmap or PR before writing code:

1. **Which statuses may see or do this?** Does it stay inside the table above?
2. **What happens with 0 questions?**
3. **What does another organization, or a learner, see?** Published only?
4. **Does a superadmin get a bypass,** and is it one the contract already grants?
5. **Does it go through the lifecycle helper** on both sides, with the API as the gate and the UI only hiding what the API would refuse?

---

## Watermark contract (0080)

**Every feature that renders, downloads, copies or configures a paper's text watermark follows these rules, in every repo.** The decision is [0080](qbank-api/doc/decisions/0080-watermark-precedence.md) (2026-11-21); the work is phased in [watermark-precedence.md](qbank-api/doc/roadmaps/watermark-precedence.md). **Complete and verified** (2026-11-21): the API settles every rule below, and the admin's Settings, editor and published-paper control follow them. A vendor × organization × paper matrix passed 18 of 18 on screen, in the final PDF and for the learner. Not deployed; ship the API, then the admin, then the learner. Handoff: [qbank-api/doc/handover/watermark-precedence-frontend-prompt.md](qbank-api/doc/handover/watermark-precedence-frontend-prompt.md).

- **Three levels, one order.** The vendor (the System organization's `paper-defaults` watermark, the one vendor place; `paper-export.textWatermarkOnByDefault` goes), then the organization (its own `paper-defaults` row), then the paper (`ExamPaperEditorState.settings.watermark`). A new organization writes no row and inherits the vendor's, which is seeded **on**.
- **An organization that is off wins.** No paper of an organization that is off prints the text watermark, whatever the paper says; the paper's own choice is kept and applies again when the organization is switched back on. An organization that is on lets a paper override it, on or off. The editor says so where the paper's setting is shown.
- **Key by key.** A level stores a watermark key only when someone set it there; a missing key follows the level above. A paper's blank text or subtext follows its organization's. **An organization never inherits the vendor's `text` or `subText`**: they start empty, and an empty text prints the downloading organization's name in the admin and the owner's (`licensedTo`) for a learner, as before. The on/off and the look follow the vendor until the organization sets them.
- **The owner, never the viewer.** One resolver, `qbank-api/src/common/watermark-policy.ts`, settles the organization's watermark for the paper's owner. `GET /papers/:id/render-document` sends it settled (a paper's own on/off is sent as off when its owner is off), so the learner app needs no change. `GET /exam-papers/:id/editor-document` returns it as `organizationWatermark`, and every admin path that builds a paper uses that, not `GET /app-settings/paper-defaults` (which is the caller's).
- **A copy starts clean.** `duplicate` and `promote` drop the source's whole `watermark` block, its saved `title` and its `branding`, so a customer's copy of a vendor paper follows the customer and prints its own name.
- **A published paper's on/off.** `PUT /exam-papers/:id/watermark` with `{ isEnabled: true | false | null }` (`null` follows the organization), `exam-paper:update`, `published` only (`canSwitchPaperWatermark`, mirrored in `qbank-admin/src/lib/paperLifecycle.js`). It writes that one key through the Mongoose model, so the render cache drops the paper at once. In the admin it is the one watermark control on a published paper, it serves the screen and the download alike, and every change is confirmed first. The per-download Include watermark box and the screen-only View > Watermark eye go.
- **Unchanged:** the trace watermark (vendor-owned, 0058), the PREVIEW stamp on a draft download, and the 5-minute render cache for an organization's own settings change (0065 D2).
- **Twin files.** The merge is `effectiveWatermark` in `helpers/watermarkPolicy.js`, byte-identical in the admin (`question-paper-editor/helpers/`) and the learner (`src/pdf/helpers/`), and used by each `backendDocument.js`; change both (see "The PDF engine is a port, not a shared library").

### Before building a feature that touches the watermark

1. **Which level does it read?** The owner's settled `organizationWatermark`, never the caller's Paper defaults.
2. **Does an organization that is off still win?**
3. **Does it save only the keys set at its own level?**
4. **Does a published paper change only through the W6 route,** with the confirmation in the admin?

---

## Question bank contract

**Every feature that creates, lists, filters, verifies, copies or reports on questions follows these rules, in every repo.** The decisions are [0042](qbank-api/doc/decisions/0042-question-banks-and-verification-scope.md) (two banks, verification scope) and [0043](qbank-api/doc/decisions/0043-question-promotion.md) (promotion); the work is phased in [question-bank-segregation.md](qbank-api/doc/roadmaps/question-bank-segregation.md). Until a phase lands, the code may still behave the old way, so check that roadmap's status table before relying on a rule.

- **Two banks, one field.** Every `Question` carries `bank`: `pyq` (a question of an original PSC paper) or `external` (everything else: standalone questions, custom-paper questions, promoted copies). The API derives it from the linked paper's `examType` on every write and never accepts it from a client; `PATCH` refuses a `source` change that would flip it. Only the System organization owns `exam_paper` rows, so a tenant can never create a `pyq` row.
- **Nothing external bleeds into PYQ.** Analytics, AI-tagging exports and every future feature inferred from previous-year questions read `bank: pyq`, never `source.type`. A custom paper may still reference `pyq` rows.
- **Verification has a scope.** `quality.verifiedScope` is `internal` (verified by the vendor's staff, the System organization) or `external` (verified by a customer organization). The API sets it from the verifier's organization. "Trusted by the vendor" is `isVerified && verifiedScope === 'internal'`. The admin shows internal as "Verified" and external as "Checked by organization".
- **Promotion copies, never mutates.** `POST /questions/:id/promote` (`question:promote`, the `admin` role by default) creates a System-owned copy with `bank: external`, `status: review` and `origin { questionId, organizationId, copiedAt, copiedBy }`. The origin row is untouched; a second promotion answers 409. `POST /exam-papers/:id/promote` does the same for a custom paper and its questions.
- **Offer and browse.** A tenant may offer a published external question (`POST /questions/:id/offer`, stamps `sharing { offeredAt, offeredBy }`). The vendor's curators list every organization's published external rows at `GET /questions/submissions` (`question:promote`), offered rows first. This is the product's one deliberate cross-organization read; it is its own route, never a flag on `GET /questions`.
- **Surfaces split by bank.** The admin's Question Bank is two groups: Previous Year Questions (Questions, My Questions, Add Question, Review, Exam Papers) and External (the same, plus Custom Papers and the vendor's Submissions). Lists send `bank=`; the edit route is shared. A customer's My Workspace is always external. The learner app is untouched.
- **Seams.** Enums `questionBank` and `questionVerificationScope` are published by `/api/config` and mirrored in the admin's `src/lib/enums.js` (`QUESTION_BANK`, `QUESTION_VERIFICATION_SCOPE`); the client lists both as `NOT_MIRRORED`. Response fields `bank`, `quality.verifiedScope`, `origin` and `sharing` are admin-only and never reach `/api/papers/*`. **Deploy order:** the API's config change ships before the admin's drift manifest, because `check:drift` flags unlisted keys. Rows are stamped with `bank` on write; there is no backfill, because the database is rebuilt on each major update.

- **Question lifecycle ([0045](qbank-api/doc/decisions/0045-question-edit-lock-and-source-types.md), built 2026-10-19; phased in [question-bank-fixes.md](qbank-admin/docs/roadmaps/question-bank-fixes.md)).**
  - **Editing:** a question's content is editable in `draft` and `review` only. `PATCH` refuses `published` and `archived`.
  - **Move to draft:** a published question goes back with `POST /questions/:id/move-to-draft`, a plain status change that records no reject reason. The flow is published → draft → review → published.
  - **Direct publish stays.** A draft may still be published directly.
  - **Review quick edit:** `PATCH /questions/:id/review-edit` (`question:publish`) corrects the content of a question in `review`, whoever wrote it.
  - **Source types:** the pickable ones are `current_affairs` and `custom`, published by `/api/config` as `standaloneSourceType` (mirrored in the admin's `STANDALONE_QUESTION_SOURCE_TYPES`; listed in the client's `NOT_MIRRORED`). `exam_paper` stays as the automatic PYQ type. Built 2026-10-19 (Phase 3).
  - **One helper per side:** `src/common/question-lifecycle.ts` and `src/lib/questionLifecycle.js`.
  - **Deploy order:** the API ships before the admin, whose `check:drift` expects `standaloneSourceType`. No row migration: the database is rebuilt on each major update.

- **A question number is an exam-paper fact; the option layout is the writer's choice** (admin rule, 2026-10-19, revised the same day after the client's review; phased in [question-writer-revamp.md](qbank-admin/docs/roadmaps/question-writer-revamp.md)). The admin asks for `source.questionNumber` only on a question of an original exam paper (`examType: exam_paper`, whose questions carry the `exam_paper` source type); any other question (custom paper, standalone) saves no number. `layouts.optionLayout` is offered on every question (the writer chooses how its options print, `twoColumn` by default); the paper editor may still set a layout per item in the paper document and only falls back to the record's value. The API keeps both fields optional and never requires a number for any paper type, so this is a frontend rule with no seam to deploy.

- **A writer links only to their own draft paper, and only a reviewer rejects** ([0056](qbank-api/doc/decisions/0056-writer-limits.md), built 2026-11-07). A caller without `exam-paper:update` may link a question (on create, or on a `PATCH` that changes `source.examId`) only to a paper assigned to them that is still a draft: `403` "You can add questions only to a paper assigned to you", `400` "This paper is no longer a draft, so questions cannot be added to it". `return-to-draft` needs `question:verify` or `question:publish`. Resending an unchanged `source` (the admin form does it on every save) is not checked. No DTO, enum or permission changed; handover: [writer-limits-frontend-prompt.md](qbank-api/doc/handover/writer-limits-frontend-prompt.md).

### Before building a feature that touches questions

1. **Which bank does it read or write?** Does it send or derive `bank`, never `source.type`?
2. **Can it create or move a row into `pyq`?** Only through an `exam_paper`, and only the API decides.
3. **Which verification does it trust?** Vendor-only features need `internal`; an organization's own tooling may accept `external`.
4. **Does it read another organization's rows?** The vendor's curators (System-organization staff holding `question:promote`, the `admin` default, revocable per account; a superadmin always) read every organization's **published** rows (lists, stats, by id) as a library, and the submissions route stays the promotion queue; nobody, the superadmin included, reads another organization's draft, review, archived or deleted rows. A tenant reads its own rows plus the System bank's published rows, and so does a vendor writer or reviewer. [0044](qbank-api/doc/decisions/0044-vendor-reads-published-writes-own.md).
5. **Does it write to another organization's row?** Never, and a superadmin is no exception: a foreign write answers 404. Copy with `origin` instead.
6. **Does it change a question's content?** Only in `draft` or `review`, asked through the question lifecycle helper, never an inline `status` check ([0045](qbank-api/doc/decisions/0045-question-edit-lock-and-source-types.md)).

### Vendor workspace seams (0044, not yet built)

Carried by [vendor-workspace-and-shared-library.md](qbank-api/doc/roadmaps/vendor-workspace-and-shared-library.md). `GET /exam-papers` always answers `organization { id, name }`; `GET /questions` answers it with `includeOrganization=true`; `GET /exam-papers/stats` and `GET /questions/stats` accept `organizationId`; `organizationScope=own` and `system` narrow a superadmin to the System organization, and the enum gained **`others`** (other organizations' published rows only, the vendor's External library; mirrored in the admin's `ORGANIZATION_SCOPE`, unlisted in the client). None of these reach `/api/papers/*`. **Deploy order: the API first.** The admin's My Workspace sends `organizationScope=own`, which an old API ignores for a superadmin, so until the API build carrying 0044 is live a superadmin's My Workspace would list every organization.

---

## Classification contract

**Every feature that classifies a question, reviews a classification, filters by exam level, edits the taxonomy or runs the AI tagger follows these rules, in every repo.** The decisions are [0046](qbank-api/doc/decisions/0046-exam-level-is-a-paper-fact.md) (a question's level is its paper's), [0047](qbank-api/doc/decisions/0047-taxonomy-version-is-the-classification-contract.md) (a taxonomy version carries its rules) and [0048](qbank-api/doc/decisions/0048-ai-tagging-runs-leases-and-provenance.md) (runs, leases, provenance, presets); the work is phased in [classification-contract-and-batch-runs.md](qbank-api/doc/roadmaps/classification-contract-and-batch-runs.md). **As of 2026-10-20 Phases 0 to 6, 8 and 9 and Revision 2 Phase A are built** (the API through runs and partial imports, the admin through the multi-part runs UI, the client's enum mirror, the Malayalam-only seed with no redirects); Revision 2 Phases B (the paper's `track`), C (the automatic second attempt on the API) and D (its admin screens) are built too; the default first-pass preset is still the baseline model (`mini-baseline`), and only a seed-file edit moves a paper between tracks; check that roadmap's status table before relying on a rule.

- **The level is the paper's.** `examLevels` gains `7th_level` (Phase 1). A question has no level of its own: read `source.exam.examLevel` and `source.exam.examDate`, which every admin question response already carries. `classification.examLevels` is **deprecated**: still present on old rows, never written again, read by nothing; do not filter, sort or display on it. A paper's level is set per notification by a curator (a seed-file edit for the PYQ corpus, the paper form otherwise), never inferred from a title.
- **Syllabus applicability stays on the taxonomy.** `applicableLevels` on subjects and topics and the version's `examSubjectMatrix` say which syllabi cover a topic. A "material for level X" view is a query over paper level plus topic applicability, not a stored field.
- **A taxonomy version is a contract** (Phase 3). It gains optional `rules { levelAliases, boundaries, tagPolicy }` and per-node `scope`. `GET /taxonomy/versions/:version` serves any version's tree; `GET /taxonomy/versions/:version/diff?against=` compares two. The October 2026 tree is the bundled seed (Revision 2, 2026-10-20: the database is seeded fresh, so there is no inactive draft and no redirects); a reviewer still loads the row's own `classification.taxonomyVersion`, never only the active one.
- **A manual save is validated and labelled by the server** (Phase 3). `PATCH /questions/:id` with a `classification` validates the IDs against `classification.taxonomyVersion` (default: the active version), re-derives the labels and stamps `status: manual`. Clients stop sending labels and `status`. `subtopicId` may be `null` or empty, meaning topic-only. Migrating a row to the active version is sending that version number with new IDs.
- **Review carries a reason** (Phase 5). New enum `classificationReviewReason`: `ambiguous_category`, `missing_specific_category`, `incomplete_question`, `invalid_model_result`, `model_disagreement`, published by `/api/config`, mirrored in the admin's `src/lib/enums.js`, `NOT_MIRRORED` in the client. A provider failure is `status: failed` with no reason. The response also gains `classification.reviewReason` and a server-written `classification.ai` snapshot (model, preset, prompt and taxonomy version, the model's own IDs and confidence, `proposed`, run and job ids). Lists accept `reviewReason`, `taxonomyVersion` and `model`.
- **Model presets come from the server** (Phase 4). `GET /ai-tagging/capabilities` (`ai-tagging:read`) lists presets with id, model, reasoning effort, token cap, label language and a dated Batch price; preparation sends `presetId`. The admin keeps no model shortlist. This is not an `/api/config` enum. `gpt-6-luna` is piloted against `gpt-5.4-mini`; the default changes only after the Phase 7 benchmark.
- **The paper's track** (Revision 2 Phase B, [0049](qbank-api/doc/decisions/0049-technical-track-and-second-attempt.md)). New enum `examPaperTrack` (`general`, `technical`) on `/api/config`, mirrored in the admin's `EXAM_PAPER_TRACK`, `NOT_MIRRORED` in the client. Every paper response (admin and consumer) carries `track`, default `general`; the admin create and update bodies accept it; `GET /exam-papers` and its stats take `track`. A question reads it as `source.exam.track` with `?includeExam`; `GET /questions` and `/questions/classification-stats` take `track`. Every `/analytics/*` route takes `track`, **default `general`**, which leaves out the technical papers and every S14 row; the admin sends what its Track control shows. The AI export carries `source.track`; prompt `psc-tagging-v5` is the default.
- **The second attempt** (Revision 2 Phase C, [0049](qbank-api/doc/decisions/0049-technical-track-and-second-attempt.md) D4). `GET /ai-tagging/capabilities` presets carry `role` (`first_pass` | `escalation`) and `available`, and the answer names `defaultEscalationPresetId` (`sol-low`). `POST /ai-tagging/runs` and its preview take `escalation { presetId?, auto? }` (automatic by default); a run answers `escalation { presetId, model, auto, sequence?, rows?, decidedAt?, startedAt? }` and the preview `escalation { presetId, model, auto, batchPricePerMTok }`. `POST /ai-tagging/runs/:id/escalate` is the manual form. A row the second attempt touched carries `classification.ai.attempt: 2` and `ai.firstAttempt`; `classificationReviewReason` `model_disagreement` is now stamped. No new enum; nothing new reaches `/api/papers/*`.
- **Runs** (Phase 8). `POST /ai-tagging/runs/preview`, `POST /ai-tagging/runs`, `GET /ai-tagging/runs`, `GET /ai-tagging/runs/:id`, `POST /ai-tagging/runs/:id/cancel`, `POST /ai-tagging/runs/:id/retry-failed`; a job gains `runId` and `sequence`; `aiTaggingJobStatus` gains `partially_imported`. Existing single and batch jobs stay valid.
- **At most five papers per run** ([0050](qbank-api/doc/decisions/0050-at-most-five-papers-per-run.md)) held from 2026-10-20 to 2026-11-07 and is **reversed by 0055 below**: `examIds` has no cap and `maxPapersPerRun` is gone from capabilities.
- **A confident General subtopic is the topic alone** (built 2026-11-07, [0054](qbank-api/doc/decisions/0054-general-subtopic-is-topic-only-and-bulk-review-actions.md) D1, the [bulk actions roadmap](qbank-api/doc/roadmaps/classification-bulk-actions-and-run-sizing.md) Phase 3). The import files a confident (at or above the gate) answer on a real subject and topic whose subtopic is `…ST99` as `auto_tagged` with no `subtopicId` and no reason; `classification.ai.subtopicId` keeps the model's answer. `S99` and `…T99` still route to review as `missing_specific_category`. Prompt `psc-tagging-v6` becomes the default; v5 stays selectable. One shared helper (`src/common/taxonomy-fallback.ts`) answers every `*99` question, with an anchored topic check (`endsWith('T99')` is true for an `ST99` id). No new enum; nothing reaches `/api/papers/*`; the admin's "(general category)" wording stays for a person's own `*99` pick.
- **Bulk confirm and question-scoped runs** (built 2026-11-07, [0054](qbank-api/doc/decisions/0054-general-subtopic-is-topic-only-and-bulk-review-actions.md) D2 to D4, roadmap Phases 4 to 7). New `POST /questions/classification/bulk-confirm` (`question:update` **and** `question:moderate`): exactly one of `questionIds` (up to 5,000) or `filter` (the `GET /questions` filter shape, sent as a body), `minConfidence` (default 0.85), `expectedTotal` (a 409 when the list changed), `dryRun`; answers `{ total, evaluated, confirmed, skippedBelowThreshold, skippedGeneral, skippedManual, skippedNoAi, skippedStale, capped, dryRun }`; every row goes through the reviewer's own save path (snapshot kept, no confidence, `reviewedBy`/`reviewedAt`, an `ST99` subtopic stripped), rows on `S99` or `…T99` are skipped. `POST /ai-tagging/runs` and its preview take exactly one of `examIds`, `questionIds` (up to 10,000) or `questionFilter`; a question-scoped run may re-send `auto_tagged` rows, never `manual` ones, and answers `selection { mode, questionCount?, skippedReviewed }`; its `examIds` are derived. The create request drops `confidenceThreshold` (the response keeps reporting the constant). No new enum, no new permission; nothing reaches `/api/papers/*`. **Order:** API first (additive), then the admin's selection bar, Confirm suggestions and Classify again (Phases 6 and 7). Both sides are built; the admin reads the preview's `selection.skippedReviewed` and the bulk confirm's dry-run counts verbatim.
- **Run sizing is the preset's, and the paper cap is lifted** (built 2026-11-07, [0055](qbank-api/doc/decisions/0055-run-sizing-is-the-presets-and-the-paper-cap-is-lifted.md), roadmap Phases 5 and 8). `examIds` has no upper bound; `maxPapersPerRun` leaves capabilities and each preset there gains `partPolicy { maxRequests, maxBytes, maxEstimatedInputTokens }`; `targetBytes` and `targetRequests` leave the run request; the run's `plan` answers `maxRequests`, `maxBytes` and `maxEstimatedInputTokens`, with `targetRequests` and `targetBytes` kept as deprecated aliases until the admin's Phase 8 ships. The live admin reads a missing `maxPapersPerRun` as "no limit", so the API may ship first. No new enum; nothing reaches `/api/papers/*`.
- **Import questions is retired** (built 2026-11-07, roadmap Phases 1 and 2). The admin's bulk-import wizard, its four packages and every Import control go first; then `POST /questions/bulk-import` and the UI-only `question:bulk-import-formula` permission leave the API (a retired override is filtered by `knownOverrides`, as for `ai-tagging:open-folder`). The deploy seed uses `POST /api/seeder/import` and is unaffected. **Order:** the admin first, then the API.
- **The question seed arrives classified** (21 October 2026, an amendment to [0047](qbank-api/doc/decisions/0047-taxonomy-version-is-the-classification-contract.md)). A freshly seeded database holds 13,348 `auto_tagged` and 1,520 `needs_review` questions (reasons `missing_specific_category`, `ambiguous_category`, `incomplete_question`) against `2026-10-21-review-4`, with `classification.ai` provenance (`gpt-6.1-sol`, prompt `psc-local-seed-v2`). No new enum, field or endpoint, so no frontend change; the admin review queue simply starts non-empty. A re-seed overwrites reviewed classifications, so review in one database and do not re-seed it; the reviewed `questions` collection is meant to replace the seed later. See [local-seed-classification.md](qbank-api/doc/taxonomy/local-seed-classification.md).
- **The seed manifest is version 2, with a re-hash route** (22 October 2026, [0051](qbank-api/doc/decisions/0051-seed-manifest-v2-and-rehash.md)). New endpoint `POST /api/seeder/manifest/rehash` (`seeder:run`, the import's own gate; dry run by default) re-fingerprints the question, exam-paper and taxonomy seed files after an edit, and refuses a change to what the classifier saw unless `allowClassifierInputChange: true`. Writes are local-only by default (`SEEDER_MANIFEST_WRITE_ENABLED`); a server answers a write with 403. No new enum or permission. **Seam status:** the admin's Data Seeder page has no UI for it yet, and nothing breaks without one; handoff at [seeder-manifest-rehash-frontend-prompt.md](qbank-api/doc/handover/seeder-manifest-rehash-frontend-prompt.md). The import's refusal text now names the drifted file, which the admin shows verbatim in its existing toast. Nothing reaches `/api/papers/*`, so the client is untouched.
- **Review simplification** (built 2026-10-22, [0052](qbank-api/doc/decisions/0052-review-keeps-ai-snapshot-and-manual-path-retired.md), [roadmap](qbank-api/doc/roadmaps/classification-review-simplification.md)). A manual save keeps `classification.ai`, stores no top-level `confidence` (never 100%) and carries `classification.reviewedBy` and `reviewedAt`; the admin shows "Reviewed" where a confidence would be. Jobs carry `usage.approxCostUsd` and `usage.priceAsOf`, runs carry `spent { …, approxCostUsd, priceAsOf }`, and `GET /ai-tagging/overview` carries `spend { approxCostUsd, priceAsOf, unpricedJobs }`, all response-only and approximate. `POST /ai-tagging/import`, `POST /ai-tagging/exports`, `POST /ai-tagging/batch-exports`, `POST /ai-tagging/jobs/:jobId/open-folder`, the `ai-tagging:open-folder` permission, `AI_TAGGING_OPEN_FOLDER_ENABLED` and the job response's `inputFilePath`/`expectedOutputFilePath` are removed (the four routes answer 404); `ai-tagging:import` stays for sync. Overrides the registry no longer knows are filtered out of every user response and token (`knownOverrides`), so the access editor never sends a retired one back. **Order:** the admin stopped calling those routes (roadmap Phase 5) before the API deleted them (Phase 6); deploy the admin first. No new enum; nothing reaches `/api/papers/*`, so the client is untouched.
- **Seams and deploy order.** `examLevels` is `exact` in both frontends' drift manifests, so Phase 1 ships the API first, then the client's one-line mirror, then the admin, within one release; the admin offers `7th_level` on paper forms only when both mirrors are live. `classificationReviewReason` (Phase 5) and `partially_imported` (Phase 8) are new keys: API first, then the admin's manifest. No new field reaches `/api/papers/*`. The question-hash bump in Phase 4 is version-aware, so no queue drain is needed. **The November 2026 bulk-actions work ships in three steps** ([roadmap](qbank-api/doc/roadmaps/classification-bulk-actions-and-run-sizing.md)): the admin at its Phase 1 commit (Import questions removed) first, so no live screen calls the route the API then deletes; then the API at its Phase 5 head (the import route gone, bulk confirm, question-scoped runs, the preset's part policy, all additive to the live admin, which reads a missing `maxPapersPerRun` as no limit and still finds the deprecated `plan.target*` aliases); then the admin at its Phase 8 head. The aliases come out of the API after that. No enum moves, so both drift checks stay green throughout.

### Before building a feature that touches classification

1. **Which level does it mean?** The paper's (`source.exam.examLevel`) or the syllabus's (taxonomy applicability)? Never `classification.examLevels`.
2. **Which taxonomy version does it read?** The row's own `classification.taxonomyVersion` for anything that shows or edits a classification; the active version only for a brand-new classification.
3. **Does it decide why a row needs review?** Use the reason enum; never invent a status or a flag.
4. **Does it pick a model?** From `GET /ai-tagging/capabilities`, by `presetId`; never a hardcoded model string.
5. **Does it change the prompt or the rules?** That is a new taxonomy version or a new prompt-registry entry, never an edit in place.
6. **Does it apply an AI result?** Through the import path only, conditioned on the exported `updatedAt` and `status ≠ manual`.

## Analytics contract

**Every feature that draws a chart over the question bank follows these rules, in every repo.** The decision is [0053](qbank-api/doc/decisions/0053-analytics-paper-scope-and-per-paper-averages.md); the work is phased in the admin's [analytics-redesign.md](qbank-admin/docs/roadmaps/analytics-redesign.md) (API Phases 1 to 4 and 10, admin Phases 5 to 8). **As of 2026-10-24 every phase is built and verified on the prod-parity stack**, including the retirement of the three superseded routes; nothing is deployed yet, and the deploy order below matters.

- **Papers first, then questions.** Every `/analytics/*` pipeline resolves the original exam papers in scope (`examType: exam_paper`, not deleted, track per [0049](qbank-api/doc/decisions/0049-technical-track-and-second-attempt.md), level, year range, the caller's readable boundary) and then matches questions on `bank: pyq` plus `source.examId` in that set, never on `source.year`, `source.type` or `classification.examLevels`. The paper count is the denominator of every "per paper" figure.
- **One shared filter.** `organizationScope`, `track` (default `general`), `examLevel`, `yearFrom`, `yearTo` on every route; the admin sends what its one filter row shows and keeps no per-card filter. No new enum: "All levels" is the absence of `examLevel`. No new permission: everything stays behind `analytics:view`.
- **The routes.** New: `GET /analytics/overview`, `/analytics/exam-pattern/typical-paper`, `/analytics/exam-pattern/subject-mix-by-level`, `/analytics/exam-pattern/trend`, `/analytics/topics/recurring` (with each topic's questions per exam year since 2026-11-26), `/analytics/topics/coverage`, `/analytics/classification/health`. Extended: `/analytics/exam-papers/subject-matrix` (takes the filter, answers each paper's level, year, date and question count) and `/analytics/exam-papers/:id/breakdown` (answers the paper's level, year, track and question count); **both retired on 2026-11-26** with the admin's Compare a paper tab, their one consumer. Kept as is: `/analytics/questions/subject-distribution`, which takes track and scope only because it is the **colour key**: the admin gives the first eight subjects of that bank-wide ranking a fixed series token each and every other subject a neutral, so a level or year filter never repaints a subject.
- **Retired** (API Phase 10, 2026-10-24; they answer 404): `/analytics/questions/top-subjects`, `/analytics/questions/subject-summary`, `/analytics/questions/topic-distribution`. The admin stopped calling them in its Phase 5.
- **Seams and deploy order.** No enum, permission or copy seam moves; the endpoint seam is `apiPaths` + `analyticsApi.js` on the admin side. The admin that is live today calls the three retired routes, so ship in this order: the API at its Phase 4 commit (additive), then the admin, then the API's Phase 10 commit. Shipping the API branch head first would break the live Analytics page until the admin follows. Nothing reaches `/api/papers/*`, so the client is untouched.

### Before building a feature that draws over the question bank

1. **Which papers?** Resolve them first through the shared scope helper; never filter questions by a copied paper fact.
2. **What is the denominator?** A count is about the archive; a figure per paper, or papers-appeared-in over papers-in-scope, is about the exam. Say which one the chart shows.
3. **Which colour?** A subject's colour comes from the bank-wide key, never from its rank in the current chart.
4. **Does it need a new route?** Extend the shared filter and add a chart-ready response DTO; do not grow a route into a second shape.

### Download and activity analytics (0059)

One route family sits **outside** the papers-first contract above, on purpose. Decision [0059](qbank-api/doc/decisions/0059-download-and-activity-analytics.md); the work is phased in the admin's [client-feedback-round-3.md](qbank-admin/docs/roadmaps/client-feedback-round-3.md) (API Phases 1 to 3, admin Phases 4 to 8). **As of 2026-11-09 every phase is built and verified on the prod-parity stack** (177 of 177 isolation probes, a four-role Playwright walk, drift and copy checks); nothing is merged or pushed, and the deploy order below matters.

- **What it measures.** Downloads of a paper over time and question additions over time: usage metrics over `createdAt`, with no paper in the denominator. Neither resolves papers first nor takes the shared `track`/`examLevel`/`yearFrom`/`yearTo` filter, and neither is drawn over the question bank's subjects, so the colour key does not apply.
- **The routes.** `GET /exam-papers/downloads` (the cross-paper list: `from`/`to`, `examPaperId`, `downloadedBy`, `kind`, `profile`, `mode`, `q`, `organizationScope`, paging; `q` is free text since 2026-11-26, matching the start of a trace code or part of a paper's name or code; `excludeStaff=true`, on both routes, leaves out staff accounts' copies) and `GET /exam-papers/downloads/summary` (totals, a dated series, top papers, top downloaders; `bucket`, `tz`, `top`), both under the existing `exam-paper:download-audit`; `GET /analytics/activity/questions` (totals, a dated series, a per-writer table; `bank`, `status`, `createdBy`) under `analytics:view`. **No new permission.**
- **Scope.** Every one of them filters like the trace lookup, `scopedListFilter(..., { includeSystem: false, scope })`: a tenant sees its own papers' downloads and its own writers; the vendor sees the System organization's, learner downloads included. The admin always sends `organizationScope=own`.
- **Enum seam.** One new enum, `activityBucket` (`day`, `week`, `month`), on `/api/config` and mirrored in the admin's `enums.js` with `check:drift`. Buckets are cut on the server by `$dateTrunc` in the IANA `tz` the client names, `to` exclusive, weeks from Monday; the series is sparse and the client zero-fills in the same zone. `$dateTrunc` needs MongoDB 5.0 or later.
- **Endpoint seam.** Every download read, the per-paper list and the lookup included, answers an enriched row: `paper { id, examName, paperCode, examType, status, isDeleted }` and `downloader { id, name, isStaff }` beside the flat `downloadedBy` string the dialog reads today. Additive, so an old admin keeps working. Admin side: `apiPaths` + `examPapersApi.js` + `analyticsApi.js`.
- **Copy.** The admin's new pages are **Analytics** (the sidebar group), **Overview**, **Download history**, **Question activity** and **Question bank** (the former `/ai/analytics`, which redirects). A non-staff downloader prints as **Learner**.
- **Deploy order.** The API first: everything is additive and an old admin ignores the new fields. The new admin calls routes the old API lacks.
- **One stamp changed.** The seeder's `bulkUpsert` now writes `createdByRole: system` on every row whoever runs the import, so question activity counts people's additions and not the corpus. Insert-only: a database seeded before this keeps its seed rows as `admin` until reseeded. No frontend reads the value for anything but a fallback label.

---

**A download metric counts final copies (decision [0060](qbank-api/doc/decisions/0060-metrics-count-final-copies.md), 2026-11-10).** An absent `kind` on `GET /exam-papers/downloads`, `/exam-papers/downloads/summary` and `/exam-papers/:id/downloads` means `final`; so do a customer's `downloadsThisPeriod` and the usage history series. `kind=preview` by URL still lists previews, and the trace lookup finds a row of any kind: a preview is traceable, not counted. `totals.byKind` stays in the summary for one round so a round-3 admin build keeps rendering while the API deploys first. Phased in the admin's [client-feedback-round-4.md](qbank-admin/docs/roadmaps/client-feedback-round-4.md); **built and verified on the prod-parity stack on 2026-11-10** (185 of 185 isolation probes), not merged or pushed. Deploy the API first.

## Share links and leads contract (0061)

**Status: decision accepted; Phase 0 (docs and privacy copy) done 2026-11-10; D6 revised the same day (an unticked checkbox in the Download section, not a sheet); all seven phases built and verified on the prod-parity stack 2026-11-10: the API (share links, attribution, the name mask; leads, the consent routes, the CSV export, the reveal; 234 of 234 isolation probes), the learner app (the `?ref=` capture, the checkbox under Download, Profile's Sharing section; a 17-step browser walk), the admin (Share with learners, the Share links page, the Leads page with CSV export, consented learners named on Download history; a 23-step walk as an owner, the superadmin and a member) and a paused organization's link degrading to a plain download. Merged into each repo's default branch, not pushed. Deploy the API first, then the learner, then the admin.** Decision [0061](qbank-api/doc/decisions/0061-share-links-and-consented-leads.md); the work is phased in [qbank-api/doc/roadmaps/share-links-and-consented-leads.md](qbank-api/doc/roadmaps/share-links-and-consented-leads.md) (API Phases 1 and 2, learner Phase 3, admin Phases 4 and 5, verification Phase 6). Read both before touching share links, leads, consent, or the download-audit reads.

- **What it is.** An organization mints a `ShareLink` (token, paper, label) from the admin and shares `https://prep.qfoundry.in/papers/<id>?ref=<token>`. The learner app carries `ref` through sign-up (the query string already survives the welcome → login detour) and, on a referred visit, shows one unticked checkbox under the paper's `Download` heading, naming the organization, to share name, mobile number and district; a download tapped with it ticked sends the consent first. The download proceeds either way, and the box is hidden for that organization once agreed. A yes writes a `Lead` (snapshots, consent version, time), one per organization and learner, withdrawable from Profile. Download rows gain `shareLinkId` and `sharedByOrganizationId`; `organizationId` keeps meaning the paper's owner, so every 0059 scope is unchanged and a tenant gets counters, never rows, for a System paper shared through its link.
- **Which papers (amended by [0062](qbank-api/doc/decisions/0062-original-exam-papers-are-copy-only-for-customers.md), 2026-11-10).** A customer shares its own published papers, copies of originals included. An original `exam_paper` is shared by the vendor alone: a customer's `POST /share-links` on one answers 403, and a customer's link minted on one before the change resolves to no link (the stale-link path: `data: null`, no consent asked, the download proceeds unattributed). The learner app does not change.
- **Permission seam.** One new permission, `share-link:manage` (owner, manager and the vendor's `admin`; not `member`). `lead:read`, `lead:export` and `lead:delete` are already registered and gain their first routes. No wiring: the registry serves the list. **No enum moves**, so neither `check:drift` manifest changes.
- **Endpoint seam.** New: `POST` and `GET /share-links`, `PATCH /share-links/:id`, `POST /share-links/:id/revoke` (admin); `GET /papers/:id/share?ref=`, `POST /papers/:id/consents`, `GET /papers/me/consents`, `DELETE /papers/me/consents/:leadId` (learner); `GET /leads`, `GET /leads/export` (CSV, the API's first non-JSON route), `DELETE /leads/:id` (admin). Widened: `POST /papers/:id/downloads/claim` and `POST /papers/:id/downloads` take an optional `ref`, ignored when invalid; the admin's download DTOs do not change. Changed in meaning: the four download-audit reads answer an empty `downloadedBy` and `downloader.name` for a learner unless the caller's organization holds that learner's consent. Admin side: `apiPaths` + `shareLinksApi.js` + `leadsApi.js`; learner side: `apiPaths` + `papersApi.js`. The API answers a share link's **path**; the admin prefixes `LEARNER_APP_URL` (from `VITE_LEARNER_URL`), because hostnames live with the frontends.
- **Copy seam.** The learner side never says "lead": `{organization} shared this paper with you.`, the checkbox `Share my name, mobile number and district with {organization} so they can tell me about their classes and courses.`, Profile `Sharing`, `Stop sharing`. The admin side: `Share with learners`, the `Leads` group with `Leads` and `Share links`, `Export CSV`; a learner who has not agreed still prints as **Learner**, a consented one by name with a `Shared details` marker. The consent wording is versioned (`2026-11-v1`) and archived at [qbank-api/doc/privacy/lead-consent-versions.md](qbank-api/doc/privacy/lead-consent-versions.md); changing it bumps the version in the learner app and in the API's accepted set together.
- **Privacy copy.** Phase 0 changed the learner Privacy Notice (a new "Sharing with a coaching organization" section, worded to be true before the checkbox exists) and the homepage policy ("Learner details from shared links"). Phase 3 adds the Profile sentence to the learner notice when the Profile section lands.
- **Deploy order.** The API first: everything is additive, the live admin already prints "Learner", and an old learner build sends no `ref`. Then the learner, then the admin. The homepage any time after Phase 0.

### Paper attempts (0066)

**Status: built in the API (2026-11-12), probed 41 of 41 and load-tested on the prod-parity stack; the learner app has used it since Phase 9 (2026-11-12, verified on the stack, not yet on a phone).** A run in progress lives on one phone and does not move to another; its result and review do, because they are read from what the server kept. Phase 8 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md); API decision [0066](qbank-api/doc/decisions/0066-paper-attempts-are-marked-by-the-server.md); the learner-side handoff is [qbank-api/doc/handover/paper-attempts-learner-prompt.md](qbank-api/doc/handover/paper-attempts-learner-prompt.md).

- **What it is.** The phone runs a test or a practice session and the server keeps the score. Two requests in a session and none between: `start` answers a signed stamp and writes nothing; `submit` sends the options chosen (one character a question) and **never a score**. The server marks them against its own copy of the paper.
- **Endpoint seam.** New, all behind a session: `POST /papers/:id/attempts/start` (`{ mode }` → `{ stamp, mode, startedAt, questionCount, durationMs?, graceMs? }`), `POST /papers/:id/attempts` (`{ stamp, attemptId, answers }` → `{ attempt, isFirstTimed, repeated, attempts, correctEver, newlyCorrect }`), `GET /papers/:id/attempts/me`, `GET /papers/me/attempts`. Superadmin: `GET /health/load`.
- **A rule that crosses the seam: the marking is the same code twice.** The API's `src/common/paper-attempt.ts` is a port of the learner app's `questionOrder.js`, `questionAnswer.js`, `buildQuizQuestions` and `scoreAttempt`. A learner's question 7 has to be the server's question 7. **Change either side only with the other**, and run `pnpm run probe:paper-attempts` in the API, which compares the two on a real paper.
- **Permission seam.** One new permission, `paper:attempt`, in the `user` role's defaults. No wiring and no new sign-in: the registry serves the list, and the token carries the role, so open sessions gain it.
- **Enum seam.** One new enum on `GET /api/config`: `paperAttemptMode` (`timed`, `practice`). Listed under `NOT_MIRRORED` in the learner, admin and writer manifests for now; the learner mirrors it in Phase 9.
- **Refusals the app must tell apart.** `404` (the stamp is no good, or the paper is no longer published), `409` (the paper changed while the learner was answering), `400` (a malformed sheet): all three end the session. A network failure or a `5xx` does not: the phone keeps the session and sends it again with the same `attemptId`, and a repeat is counted once.
- **Copy seam.** API messages shown as they are: `This attempt has expired. Start the paper again.`, `This paper changed while you were answering. Start it again.`, `Something went wrong. Start the paper again.`, `This paper has no questions to answer yet`.
- **Server key.** `ATTEMPT_WRITES_PER_SECOND` (optional, default 60): the most documents written a second for attempts. An attempt writes two since 0067 D4 (its own and the learner's progress), so the default is 30 attempts a second. Not in any deploy check; commented out in `qbank-deploy/.env.example`.
- **Deploy order.** The API first; it is additive and nothing calls it until the learner app's Phase 9 is deployed.

### A learner's progress (0067, D4 to D8)

XP and levels, the daily goal and the streak. Owned by `qbank-api` (`src/engagement/`, `src/common/learner-progress.ts`); consumed by `qbank-learner` only. No organization sees any of it.

- **Two calls, and neither sets what was earned.** `GET /papers/me/progress` answers `{ data, rules }`: `data` is XP, the week's XP, the level with where it starts and ends, the rank, the goal, today's count and whether it is met, the streak, ninety days of activity and a count a subject; `rules` are the figures a screen needs to explain it. `PUT /papers/me/progress/goal` with `{ goal }` picks the daily goal and answers the same `data`. Permission `paper:attempt`.
- **A session's reply carries the rest.** `POST /papers/:id/attempts` now also answers `earned` (`xp`, `completionXp`, `goalReached`, `streak`, and `levelFrom` / `levelTo` when it crossed a level) and `progress` (the same object as the read). The learner app writes `progress` into its cached read, so Home is right after a quiz with no request of its own. `GET /papers/:id/attempts/me` gained `everCorrect`, one character a question.
- **What the app sends, and what the server decides.** The app sends the answer sheet and, separately, a goal size. The server decides everything else: what each answer is worth (in full for a first on that paper, a quarter for a repeat, once a day a question), whether the session answered enough of the paper to earn its completion, whether today's goal is met, and the streak. The day is the Indian calendar day.
- **The app holds no copy of the rules.** What an answer is worth, the goal sizes and the ranks arrive in `rules`. The one figure the app works out itself is the chip on a right answer in practice (`expectedAnswerXp` in `qbank-learner/src/lib/progress.js`): the full figure for a first, nothing said for a repeat. The result shows what the server counted.
- **Copy.** A goal size not on offer answers `400` with `Choose one of the daily goals on offer`.
- **Not an enum on `/api/config`.** The goal sizes and the ranks are numbers and names sent with the read they belong to, so neither frontend's drift check has a new entry.
- **Badges (D9).** Twenty-one: eight achievements, which pay 100 XP each, and the thirteen ranks. The server awards them when it marks a session and **names them on that reply**: `earned.badges` is `[{ id, kind: 'achievement' | 'rank', name, line, xp, rankId? }]`, in the order awarded, and `earned.xp` includes what they paid. `PUT /papers/me/progress/goal` answers `newBadges` in the same shape (almost always empty). The shelf is `GET /papers/me/badges`: every badge, held or not, with `line`, `hint`, `current`, `target`, and `earnedAt` and `questionsThen` once held. **The wording is the API's** (`qbank-api/src/config/engagement.config.ts`) and follows the copy rule. **The pictures are the learner app's**: a rank's shield is `public/images/ranks/<rankId>.webp`, keyed by the id the API sends, and an achievement's medal icon is chosen from the start of its id with a plain medal as the fallback, so a badge added on the API appears in the app with no release. Adding a rank needs a picture of that name in the app.

### Rank lists and the leaderboard (0068)

The first screens that show a learner other learners. Owned by `qbank-api` (`src/attempts/ranks.service.ts`, `src/engagement/leaderboard.service.ts`, `src/common/rank-list.ts`); consumed by `qbank-learner` only. No organization is given either list.

- **Three calls, each made only when its screen is opened.** `GET /papers/:id/ranks`: how many are on a paper's list, the average and the top score, the first fifty and the caller's own place. `GET /papers/me/leaderboard?week=this|last`: the first fifty by XP earned in that week, how many earned anything, and the caller's own place. `PUT /papers/me/progress/visibility` with `{ showName }`: appear by name, or stay anonymous. Permission `paper:attempt`.
- **A result's place costs no call.** A learner's first timed attempt handed in on time gets `standing: { rank, total, average, topper }` on the reply to its submit. The learner app draws "How you compare" from it. Anything not ranked (practice, a later sitting, a test that ran over, staff) has no `standing`.
- **What a rank list is made from.** Each learner's first timed attempt handed in on time: the higher score, then the shorter time, then the earlier. The app must say so on the list, and that a rank rewards an honest first attempt and cannot prove one, because the answers are in the paper (0066).
- **Names.** A row's `name` is `Fathima N` for a learner who chose to be named and `Learner 4821` otherwise, with `photoUrl` only for the first. **The app shows `name` as sent and never works a name out for a list.** The only row it marks itself is the caller's own, from `isMe`. No account id is sent, so nothing in the app can tie a row to a person. Everyone starts anonymous; the alias is `visibility.alias` on `GET /papers/me/progress`.
- **A change of mind is at once.** The API drops every list it holds when `showName` changes. The learner app drops its own cached lists at the same moment (`QUERY_KEYS.rankListsAll`).
- **Lifecycle.** A rank list is `404` for a paper a learner cannot see, the same as the paper.
- **Copy.** A value that is not yes or no answers `400` with `Choose whether to show your name`.
- **Privacy Notice.** `qbank-learner`'s notice has a section, "Rank lists and the leaderboard", that says who can see them and exactly what is shown of a learner who chooses to be named. Change the two together.

### Practice by subject (0069)

**Status: built in the API and the learner app (2026-11-12), verified on the prod-parity stack (probe 77 of 77, a 44-step walk). Not yet seen on a phone.** Phase 14 of the learner roadmap. Owned by `qbank-api` (`src/papers/practice-sets.service.ts`, `src/common/practice-sets.ts`, and `AttemptsService` for the attempts); consumed by `qbank-learner` only.

- **Fixed sets.** A subject's and a topic's previous-year questions are cut into sets of 25, the same for every learner, oldest first. The app shows them newest first and never renumbers them.
- **Endpoint seam.** `GET /papers/subjects` (every subject with its topics and counts, cacheable); `GET /papers/subjects/:scopeId/sets` (a subject's or topic's sets with the caller's `mine` on each); `GET /papers/sets/:setId` (one set's questions, answers included, each with `paperId`, `paperLabel`, `paperCode`); `POST /papers/sets/:setId/attempts/start` (no body), `POST /papers/sets/:setId/attempts` and `GET /papers/sets/:setId/attempts/me`, which answer exactly as the paper routes do. `GET /papers/me/attempts` gains `?includeSets=true`; without it the list is papers only, so an older learner build is unaffected.
- **A set's id is its content.** The app reads, starts, links and keeps a set by `set.id`, never by its subject and number. When a set's questions change the id changes, the old one is `404` on every route, and `mine` is absent on the new one. The app must treat that `404` as "open the subject again".
- **The order is the server's.** The app plays a set's questions in the order sent and writes its answer sheet in that order. It must not sort them, as it does a paper's.
- **A set is practice, and not a paper.** No timed mode, no `standing`, no rank list (`GET /papers/:id/ranks` is `404` for a set's id). It earns as practice does and counts for the day's goal, the streak and accuracy by subject; it is not a paper attempted and does not earn First paper. The server decides all of it.
- **Accuracy by subject is not a new call.** It is `subjects` on `GET /papers/me/progress`, which the app already holds.
- **Lifecycle.** Sets are cut from published original papers only. A paper archived by staff takes its questions out of every set on the next request. Nothing in the app decides availability.
- **Permission and enum seams: nothing new.** `paper:read` for the two reads from memory, `paper:attempt` for the rest. `scopeId` is the taxonomy's own id (`S1`, `S1T3`), sent and read as a string.
- **Copy seam.** Learner: `By subject`, `Subjects and topics`, `Start Set 56`, `Next: Set 53`, `Carry on with Set 53`, `Practice set`, `Strong`, `Needs work`, `What you have handed in`. API messages shown as they are: `Subject not found`, `This set is not available any more. Open the subject again to see its sets.`, `These questions changed while you were answering. Start the set again.`
- **Deploy order.** The API first; an older learner build never calls any of it.
### Saved questions (0067)

**Status: built in the API and the learner app (2026-11-12), verified on the prod-parity stack. Not yet seen on a phone.** Phase 10 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md); API decision [0067](qbank-api/doc/decisions/0067-one-document-per-learner.md).

- **What it is.** A learner saves a question while practising or reviewing, and finds it again on a Bookmarks screen grouped by subject, where they can practise from the saved ones. A question is saved once, by its own id, however many papers contain it.
- **Endpoint seam.** All behind a session and `paper:read`: `GET /papers/me/bookmarks` (`{ data: [{ questionId, paperId, subjectId?, subjectName?, savedAt }], total, max }`), `PUT /papers/me/bookmarks/:questionId` (`{ paperId }`), `DELETE /papers/me/bookmarks/:questionId`, `GET /papers/me/bookmarks/questions?page&limit&subjectId` (the same rows with `paperLabel?`, `paperCode?`, `available` and `question?`, at most 25 a page). Learner app: `API_PATHS.MY_BOOKMARKS`, `MY_BOOKMARK`, `MY_BOOKMARK_QUESTIONS`; `getMyBookmarks`, `saveBookmark`, `removeBookmark`, `getBookmarkedQuestions`.
- **The app sends the paper, the server decides the rest.** A save names the paper the learner is looking at. The server checks that published paper holds the question and reads the subject from its own copy; the app never sends a subject.
- **A saved question can stop being shown.** If its paper is archived, the row answers `available: false` with no `question`. The app must show that row as unavailable with a way to remove it, not hide it and not treat it as an error.
- **Limit.** 500 a learner. The 501st save answers `409` with a sentence the app shows as it is.
- **Enum and permission seams: nothing new.**
- **Copy seam.** Learner: `Save`, `Saved`, `Saved questions`, `Practise saved questions`, `Remove`, `No saved questions yet`, `This question is no longer available`. API messages shown as they are: `Question not found`, and the limit sentence.
- **Deploy order.** The API first; an older learner build never calls it.

### Following an institute (0065, amends 0061's learner flow and 0034 D21)

**Status: built in the API, the learner app and the admin (2026-11-12), verified on the prod-parity stack (isolation script 336 of 336; a 23-step walk of both apps). Not yet seen on a phone.** Phase 7 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md); API decision [0065](qbank-api/doc/decisions/0065-paper-catalogue-and-in-memory-paper-cache.md), D4 to D7.

- **What changes about a share link.** The signed-in `GET /papers/:id/share?ref=` still resolves the token, names the organization and counts an open. It now also **makes the learner a follower of that organization**, and its answer gains `organizationId` and `following`. Nothing else about share links, attribution, consent or leads changes. A staff account is never made a follower.
- **Following is not sharing.** The checkbox, its wording version, the lead row and the CSV are exactly as in 0061. A follow carries no name and no number and ticks nothing. The organization is told how many learners follow it and never who.
- **Endpoint seam.** Learner: `GET /papers/me/organizations` → `{ data: [{ id, name, followedAt, paperCount }] }`; `DELETE /papers/me/organizations/:id`; `GET /papers/organizations/:id/published` (optional `?category=`) → `{ organization: { id, name }, data: ConsumerPaper[], total }`, **404 unless the caller follows it**. A consumer paper now carries `organizationId` and `organizationName` when it is an organization's own paper. Learner app: `API_PATHS.MY_ORGANIZATIONS`, `MY_ORGANIZATION`, `ORGANIZATION_PAPERS`; `getMyOrganizations`, `unfollowOrganization`, `getOrganizationPapers`. Admin: `GET /followers/count` → `{ data: { followers } }` (`API_PATHS.FOLLOWERS_COUNT`, `getFollowerCount`).
- **Which papers a follower sees.** That organization's own published papers (`custom_paper`, `published`), nothing wider, and each still opens through `GET /papers/:id`. This is the paper lifecycle contract unchanged: an archived or deleted paper leaves the list on the next request. The learner app sorts the list into Papers, Quizzes and Current affairs from each row's `category`, on the phone.
- **Permission and enum seams: nothing new.** The learner routes use `paper:read`; the count uses `lead:read`, the permission of the Leads page it is shown on. The learner app already mirrors `paperCategory`.
- **Copy seam.** Learner: `My institutes`, `From my institutes`, `More from {name}`, `Added to My institutes. You can unfollow from your Profile.`, `Unfollow`, `Unfollow {name}?`, `Keep following`, `Unfollowed {name}`, `Institute not found`, `Papers` / `Quizzes` / `Current affairs`. Admin: `{n} learners follow you`, `No learners follow you yet`, and the line saying it is a number, not names. API message shown as it is: `Institute not found`.
- **Privacy copy.** The learner Privacy Notice has a new section, "Following an institute". The homepage's organization rules say the same since 2026-11-15 (a learner who opens a share link follows the organization; the organization is told how many, never who), beside a new "Learner details you receive" section for consented leads (`qbank-homepage/docs/roadmaps/learner-telegram-leads-marketing.md`, Phase 7).
- **Deploy order.** The API first: an older learner build ignores the two new fields on the share context, and its learners are followed all the same, which only shows once the newer app is deployed. Then the learner app and the admin, in either order.

### A learner's own details (`PATCH /users/me`, 2026-11-14)

**Status: built in the API and the learner app (2026-11-14), verified on the prod-parity stack.** Phase 15 of [qbank-learner/docs/roadmaps/telegram-ui-revamp.md](qbank-learner/docs/roadmaps/telegram-ui-revamp.md) (Profile).

- **Endpoint seam.** `PATCH /users/me` now also takes `dateOfBirth` (`YYYY-MM-DD`) and `district` (a `keralaDistrict` value), validated with the sign-up schemas (`dateOfBirthSchema`, `keralaDistrictSchema`); the reply is the updated user. It is still refused (403) for staff other than the superadmin (0058 D5). Learner app: `API_PATHS.MY_ACCOUNT`, `updateMyDetails` in `src/services/apis/accountApi.js`, one field per request from Profile's Account rows; the session takes the reply's two fields (`useAuthStore.updateUser`). The one route outside `/auth/*` and `/papers/*` the learner app calls.
- **A learner is no longer refused on `/users/me`.** `mayShowProvenance` threw for a caller with no organization, so a learner whose account a staff member had created (the QA fixtures) got a 403 on `GET` and `PATCH /users/me`. Such a caller now sees no provenance instead (0057, addendum 2026-11-14). Self-registered learners were never affected.
- **Enum, permission seams: nothing new.** `districts` is already mirrored as `KERALA_DISTRICT_OPTIONS`; the route needs only a session.
- **Copy seam.** Learner: `Change your date of birth`, `Change your district` (labels), `Date of birth updated`, `District updated`, `Failed to save your details`. A refusal shows the API's message as it is (`Validation failed` for a value the phone's own picker should never offer).
- **Deploy order.** The API first: an older API refuses the two fields with a 400, which the app would show as a toast.

## Telegram contract (0063)

**Status: decision accepted 2026-11-11. Channel posting is built in the API (Phases 1 to 3) and the admin (Phases 4 and 5) and has run against real Telegram with the owner's dev bot: a private channel connected from Workspace settings (since 2026-11-14 that page is in the admin's main menu under **Integrations**: **Integrations > Telegram** at `/integrations/telegram` until 2026-11-19, then **Channels** at `/integrations/channels`, beside Post history and Your Telegram; both old addresses redirect), and a link, a PDF and a quiz posted from a paper's menu. That run added a third quiz form and a formatted post the same day. Phase 6's copy and settings are written (the homepage's organization rules state the Telegram exception; `qbank-deploy` documents "Switch Telegram on"); the production bot and a first post there are the owner's. Sign in with Telegram (Phase 7) is built in the API and the learner app against a stand-in login server, and has been on in production since 2026-11-11, when the owner set the Login credentials and reported it working against Telegram's own login server. The PDF in the learner's own chat (Phase 8) is built in both: a learner who signed in with Telegram picks "My Telegram" on the paper page and the bot sends their traced copy to their own chat; checked against stand-ins and once against real Telegram with the dev bot. New-lead messages (Phase 9) are built in the API and the admin: when a consent creates a lead through a channel post's share link, the bot tells the person who connected that channel, never naming the learner, with a switch per channel. Every phase is built, pushed and deployed (2026-11-11); the phone checks and a first post from the production bot are the owner's.** Decision [0063](qbank-api/doc/decisions/0063-telegram-integration.md); the work is phased in [qbank-api/doc/roadmaps/telegram-integration.md](qbank-api/doc/roadmaps/telegram-integration.md) (API Phases 1 to 3, admin Phases 4 and 5, rules copy and production Phase 6, learner sign-in Phase 7, the PDF in the learner's chat Phase 8, lead alerts Phase 9). Read both before touching anything under `src/telegram/`, the Telegram sign-in routes, or a paper's Post to Telegram action.

- **What it is.** One shared QFoundry bot, a module of the API. An organization connects a channel once (a one-time code, then Telegram's own chat picker, so only someone who administers the channel can link it) and posts from the admin: a paper link, the paper's PDF, or questions as quiz polls. Every post is credited through a share link minted automatically per channel and paper, so opens, downloads and leads (0061) keep working. A learner may sign in with Telegram instead of an SMS code and have the traced PDF sent to their own chat.
- **Which papers.** Exactly what may be share-linked (0061 as amended by 0062): the caller's own published papers with questions, and the System's for the vendor. A customer never posts an original. One check on the API, shared with `POST /share-links`; the admin mirrors it as `canPostToTelegram` in `usePaperActions` and only hides what the API would refuse.
- **Permission seam.** One new permission, `telegram:manage`, **in no role's defaults**: a superadmin grants it to an organization's owner in User Management, and the owner may pass it on. No wiring: the registry serves the list. The learner routes use `paper:download`.
- **Enum seam.** Four new enums on `GET /api/config`, mirrored in the admin's `src/lib/enums.js` (`pnpm check:drift`): `telegramChannelStatus`, `telegramPostKind`, `telegramPostStatus`, `telegramSkipReason`. On the API from Phase 1. The admin mirrors all four (it uses them from Phase 4); the learner and the writer list them under `NOT_MIRRORED`, since posting is a staff action.
- **Endpoint seam.** Admin: `GET /telegram/status`, `POST /telegram/link-codes`, `GET /telegram/channels` (each row carries `notifyLeads`), `DELETE /telegram/channels/:id`, `PATCH /telegram/channels/:id` (`{ notifyLeads }`, the new-lead switch), `POST /telegram/posts` (`{ channelId, examPaperId, kind: 'paper_link', message? }`), `POST /telegram/posts/document` (multipart, the API's first upload: the same fields plus `traceId?`, `mode?` and `profile?` (which file it is, in the download's own enums) and the PDF under `file`, at most 1.9 MB), `POST /telegram/posts/preview` (`{ examPaperId, fromNumber?, toNumber? }`, answers what a quiz run would send and skip, by reason, with `direct`, `described` and `lettered` counts for the three shapes a poll takes), `POST /telegram/posts/:id/cancel`, `GET /telegram/posts`. A quiz is `POST /telegram/posts` with `kind: 'quiz'` and an optional range; it answers a `queued` row at once and the admin follows `quiz { total, sent, pending, failed, skipped, skippedByReason }` on `GET /telegram/posts` (there is no push: poll while a run is `queued` or `sending`). Learner: `GET /auth/telegram/config` (public: `{ enabled, clientId, authorizeUrl, scope, redirectPath }`), `POST /auth/telegram/verify` (`{ code, codeVerifier, redirectUri }` → a session exactly like `mobile/verify`'s, or `{ isRegistered: false, registrationTicket, suggestedName }`), `POST /auth/telegram/register` (`{ registrationTicket, fullName, dateOfBirth, district }` → a session), `GET /papers/me/telegram` (`{ enabled, linked, botUrl? }`: offer the choice only when both are true), `POST /papers/me/telegram/check` (asked before the file is built: `{ ready: true }`, or `{ ready: false, botUrl? }` when the learner has to open the bot and press Start), `POST /papers/:id/downloads/telegram` (multipart: `traceId`, `mode`, `profile?` and the PDF under `file`, at most 1.9 MB → `{ sent: true }`; there is no destination field, the file goes to the caller's own Telegram account; the app then records the download through `POST /papers/:id/downloads` as after a save), and, inside the Mini App only, `POST /papers/:id/downloads/file` (the same multipart → `{ path, fileName, expiresAt }`) with the public `GET /papers/files/:token` that Telegram's `downloadFile` fetches it from ([0070](qbank-api/doc/decisions/0070-telegram-file-handoff.md): "This device" inside Telegram, because a page there cannot save a file it built; the file waits on the API's disk up to five minutes and leaves 30 seconds after Telegram has fetched it and the download is recorded only once the learner accepts Telegram's prompt). The learner app's return page is `/login/telegram`; that full address must be registered in BotFather and its origin must be in the API's `CLIENT_URL`. With no bot token `GET /telegram/status` answers `enabled: false` and every other `/telegram/*` route answers 503.
- **The learner host crosses the seam (0061 D12 amended).** The bot builds the button under a post, so the API needs `LEARNER_APP_URL`. The admin still prefixes its own `VITE_LEARNER_URL` for a link it shows; the two must name the same host per environment.
- **Copy seam.** Staff: `Telegram` (the Settings entry), `Connect a channel`, `Post to Telegram`, `Paper link`, `PDF file`, `Quiz`. Learner: `Continue with Telegram`, `Send to my Telegram`. No em dashes in any of it, exception messages included.
- **One-time codes do not change.** SMS codes stay with Message Central (0030, 0033). Telegram Gateway is a non-goal.
- **Deploy order.** The API first (additive; inert without a token), then the admin, then the homepage's rules line; the learner after Phase 7. **No server key is needed for any of these deploys to work:** `TELEGRAM_BOT_TOKEN` is commented out in `qbank-deploy/.env.example`, so `deploy.sh`'s key check does not ask for it, and `LEARNER_APP_URL` is derived from `LEARNER_HOST` in `compose.prod.yml`. Telegram stays off until the token is added by hand (`qbank-deploy/README.md`, "Switch Telegram on").

### Post templates and two buttons (0072)

**Status: decision accepted 2026-11-15, and revised the same day to a template library. Phase 1 is built in the API (2026-11-15): the template engine, the built-in template and the two buttons, which every post now carries. Phase 3 is built in the API (2026-11-15): the library routes, `/telegram/templates*`. Phase 4 is built in the API (2026-11-15): `templateId` on the post routes, `defaultTemplateId` on the channel, and the template on the post row, so the API side is complete. Phase 5 is built in the admin (2026-11-15): the template library and its editor, on their own page, Integrations > Templates. Phase 6 is built in the admin (2026-11-15): the Post to Telegram dialog picks a template and previews the post as sent, and each channel has a default template; the handoff was [qbank-api/doc/handover/telegram-post-templates-frontend-prompt.md](qbank-api/doc/handover/telegram-post-templates-frontend-prompt.md). Phase 7 (2026-11-15): run against real Telegram with the dev bot, and reported working as expected by the owner. The roadmap is complete. Deploy the API first, then the admin.** Roadmap: [qbank-api/doc/roadmaps/telegram-post-templates.md](qbank-api/doc/roadmaps/telegram-post-templates.md). The API owns Phases 1, 3 and 4; the admin owns Phases 5 and 6.

- **What changes: a template library, and a post picks from it.**
  - **Provided templates** are owned by the System organization. Only a superadmin writes them, and every organization can use them straight away.
  - **Default** (the built-in template, fixed id `default`, the old post exactly) is always first among them, and cannot be edited or deleted.
  - **An organization's own templates** are private to it, written by staff with `telegram:manage`.
  - **Make a copy** turns any readable template into one of your own. Nobody edits another organization's template or a provided one, as with the shared question bank (0034, D5 and D15).
  - **Posting only picks.** A post uses the template chosen in the dialog, else the channel's default, else Default. A deleted default falls back to Default quietly. The optional note stays and fills `{{note}}`.
- **Template format.** One template serves the link message, the PDF caption and the quiz intro.
  - It is plain text with `{{placeholders}}` and WhatsApp-style `*bold*`, `_italic_` and `~strike~`.
  - The API turns the markers into Telegram entities and inserts every placeholder value as plain text, so a paper's name can never format a post.
  - Licence attribution lines are always in the post.
- **Placeholders are a shared vocabulary.** The set is `heading`, `paper_name`, `paper_code`, `exam_date`, `level`, `level_tag`, `questions`, `quiz_line`, `note`, `channel` (`@username`, or the title for a private channel), `channel_title`, `organization`, `call_to_action` (the sentence that is the link), `link` and `licence` (where the licence lines go; they are added at the end if it is left out). The API owns the list (`PLACEHOLDERS` in `qbank-api/src/telegram/helpers/telegram-post-template.ts`, from Phase 1) and refuses an unknown name on save. The admin's insert chips show the same list. **Add a placeholder on both sides or neither.**
- **Buttons.** One row with **View in App** (`https://t.me/<bot>?startapp=p_<paperId>_<ref>`, shown only with `TELEGRAM_MINI_APP_ENABLED`) and **View in Web** (the learner URL, shown only when Telegram accepts the address). This replaces the single "Open the paper" button on every new post. A channel cannot carry a `web_app` button, so the app button is a URL button. Both carry the share token, so credit is unchanged. The labels are fixed: a template has none of its own (0073, R1, since revision 2's Phase 1).
- **Endpoint seam (Phases 3 and 4).** All routes are `telegram:manage`, and another organization's id answers 404.

  | Route | Does |
  |---|---|
  | `GET /telegram/templates` | Default, then the provided templates, then the caller's own. Rows are `{ id, name, text, provided, builtIn, canEdit, copiedFromId?, updatedAt? }`, and the response also carries `placeholders`. |
  | `POST /telegram/templates` | Creates a template. A superadmin's is a provided one. |
  | `PATCH /telegram/templates/:id`, `DELETE /telegram/templates/:id` | Change or delete a template the caller may write. |
  | `POST /telegram/templates/:id/copy` | Copies a template into the caller's own list. |
  | `POST /telegram/templates/preview` | Renders a template without sending: `{ text, entities, buttons, problems, captionTooLong }`. The post dialog adds `mode`/`profile` (a PDF) or `quizCount` (a quiz) so its preview is the post, share code aside. |
  | `PATCH /telegram/channels/:id` | Takes `defaultTemplateId` (`null` or `default` clears it) beside `notifyLeads`, either or both. Channel rows return `defaultTemplate { id, name }`, Default when none was chosen or the chosen one is gone. |
  | `POST /telegram/posts` and `/telegram/posts/document` | Take an optional `templateId`, never template text. Post rows return `templateId` and `templateName`. |
- **Enum and permission seams: nothing.** No new enum and no new permission. Writing a provided template is decided by the superadmin role, not by a permission.
- **Copy seam.** Admin: `Post templates`, `Provided`, `Your templates`, `Make a copy`, `Default template`, `View in App` and `View in Web` (the default labels). API: `Unknown placeholder {{x}}. Choose one from the list.` No em dashes.
- **Not built: custom (premium) emoji.** In a channel, Telegram allows them only to a bot that owns a username bought on Fragment. *Planned without one on 2026-11-18: see "Premium emoji in templates (0076)" below.*
- **Deploy order.** The API first (Phase 1 changes the buttons on its own; the routes in Phases 3 and 4 are additive, and a post without `templateId` behaves as before), then the admin.
- **Amended by 0073** (below). Until each of its phases lands, this subsection is the contract in force.

### Post templates, revision 2 (0073)

**Status: decision accepted 2026-11-15; Phase 0 (this contract, the decision and the roadmap) done; Phase 1 (fixed buttons) built in the API and the admin, and folded into the 0072 subsection above. Phase 2 (a template has a kind) built in the API and Phase 3 in the admin (2026-11-15), so both sides speak the shapes below again. Phase 4 (Standard renamed Default, editable by the superadmin) built in both (2026-11-15). Phase 5 (the placeholder registry) built in the API (2026-11-15); its routes are additive, and the template list's `placeholders` keep their shape with a `group` added, and Phase 6 adds the Placeholders tab and groups the editor's chips (2026-11-15). Phase 7 (admin only) draws tokens green or red and suggests names at `{{`. A real run on phones (Phase 8) remains. Deploy them together, API first. The 0072 subsection above stays the contract for whatever is not yet built.** Decision [0073](qbank-api/doc/decisions/0073-telegram-post-templates-per-kind-and-placeholders.md); roadmap [qbank-api/doc/roadmaps/telegram-post-templates-revision-2.md](qbank-api/doc/roadmaps/telegram-post-templates-revision-2.md). The API owns Phases 1, 2, 4 and 5; the admin owns Phases 1, 3, 4, 6 and 7. Each phase is committed only on the owner's approval.

- **Fixed buttons (Phase 1, built).** View in App and View in Web keep those labels on every post. `appButtonLabel` and `webButtonLabel` leave the template row, its requests and the preview request.
- **A template has a kind (Phases 2 and 3; built).** The template list's `placeholders` carry `onlyIn` (`quiz` for `quiz_line`), so the admin offers a placeholder only where it belongs. The kind is `link`, `pdf` or `quiz`, set on create and never changed (a copy keeps it). It is a new enum, `telegramTemplateKind`, on `GET /api/config` and mirrored in the admin's `src/lib/enums.js` (`pnpm check:drift`).
  - A post may use only a template of its own kind; another kind's answers 400.
  - `{{quiz_line}}` belongs to quiz templates only.
  - A saved template's preview takes its kind from the template.
- **A channel choice per kind (Phases 2 and 3; built).** `PATCH /telegram/channels/:id` takes `{ defaultTemplates: { link?, pdf?, quiz? } }` (each an id or `null`) in place of `defaultTemplateId`. Channel rows return `defaultTemplates: { link: {id,name}, pdf: {...}, quiz: {...} }`. A post uses the request's `templateId`, else the channel's choice for its kind, else that kind's Default.
- **Default (Phase 4, built).** The built-in template is renamed from Default to **Default**, id `default` in place of `default`, one per kind.
  - The superadmin edits a kind's Default with `PATCH /telegram/templates/default?kind=`, and `POST /telegram/templates/default/restore?kind=` brings back the original.
  - Anyone else gets a 404 from both.
  - The list marks an edited Default with `edited: true`.
- **Placeholders (Phases 5 and 6; built).** New routes, all `telegram:manage`:
  - `GET /telegram/placeholders` lists the caller's usable set, with descriptions and switch states.
  - `POST`, `PATCH /:id` and `DELETE /:id` write the system's placeholders (superadmin) or an organization's own.
  - `PATCH /telegram/placeholders/built-in/:name` takes `{ enabled }` (superadmin only; `licence` is refused).

  The rules:
  - **Core names** (`paper_name`, `paper_code`, `exam_date`, `level`, `level_tag`, `questions`, `channel`, `channel_title`, `organization`, `link`, `note`, `licence`) are refused as names for anyone.
  - `heading`, `quiz_line` and `call_to_action` may be overridden. Since 0077 (P3), `call_to_action`'s override is words only: a link on it is refused, its rows carry `wordsOnly: true`, and the post links the words to the paper.
  - **A token's value** is the organization's own, else the system's, else the built-in.
  - A value is text or an `https` link, and may differ per kind.
  - The superadmin never reads an organization's own placeholders.
  - The template list's `placeholders` field comes from the registry. **The admin's chips and suggestions read the API's list, never a copy.**
- **Copy seam.** Admin: `Default`, `Restore original`, `Template for a link` / `for a PDF` / `for a quiz`, `Placeholders`, `Reserved`, `Override`, `Different for each kind`. API messages follow the no-em-dash rule.
- **Deploy order.** The shapes change (labels removed, `defaultTemplates`, `default`), so the API and the admin deploy together, API first. No migration: the database is rebuilt.

### Premium emoji in templates (0076)

**Status: complete (2026-11-18), every phase built and the last run on real Telegram. Decision accepted 2026-11-18; Phase 0 (this contract, the decision, the roadmap and a test on real Telegram) done. Phase 1 is built in the API (2026-11-18): the template format below, `premiumEmoji` on rows and previews, and the two emoji routes. Phase 2 is built in the API (2026-11-18): the three `/telegram/me` routes below, and the bot linking the account that opens the one-time link. Phase 3 is built in the API (2026-11-18): `/template` in the bot's chat. No route changed; a template saved there is an ordinary row of the library, named "From Telegram, <date, time>". Phase 4 is built in the API (2026-11-18): `delivery` on the two post routes, the post row's `delivery` and `draft { forwarded, buttonsRefused, premiumLost, expiresAt }`, the channel row's `canEditMessages`, and the bot putting the buttons back on a forwarded draft. Phase 5 is built in the admin (2026-11-18): Your Telegram (connect, disconnect, the Premium note), Add from Telegram and a Premium emoji tag on Integrations > Templates, the preview drawing underline, quote boxes and the real premium emoji (`GET /telegram/emoji*`, lottie-web for `.tgs`), and Send to my Telegram in the post dialog (`delivery: 'me'`; a premium template has no Post). `telegramPostDelivery` is on `GET /api/config` and mirrored in the admin's `src/lib/enums.js` (`pnpm check:drift`). The rest is not built yet: until each phase lands, the 0072 and 0073 subsections above are the contract in force.** Decision [0076](qbank-api/doc/decisions/0076-telegram-premium-emoji-by-forward.md); roadmap [qbank-api/doc/roadmaps/telegram-premium-emoji.md](qbank-api/doc/roadmaps/telegram-premium-emoji.md). The API owns Phases 1 to 4, the admin Phase 5, `qbank-deploy` Phase 6. Each phase is committed only on the owner's approval.

- **Why the shape.** A bot sends custom emoji into a channel only with a Fragment username, but into a private chat with just its owner's Premium. So a template with premium emoji is sent to the staff member's own chat, and they forward it to the channel with the sender hidden. There is no Fragment username and no userbot.
- **Template format (Phase 1).** Three additions to the 0072 format, all turned into entities, never a parse mode:
  - `{{emoji:<id> <fallback>}}`, a premium emoji: its numeric id and one ordinary emoji that Telegram shows where the custom one is unavailable. It counts toward the template limit as the fallback's length.
  - `> ` at a line's start, a quote box (`blockquote`).
  - `__text__`, underline (`underline`).
  - The preview's `entities` gain the kinds `underline`, `blockquote` and `custom_emoji` (with `custom_emoji_id`); template rows and the preview gain `premiumEmoji: boolean`. **The admin's preview must draw all three.**
- **Endpoint seam.** All `telegram:manage`.

  | Route | Phase | Does |
  |---|---|---|
  | `GET /telegram/emoji?ids=` | 1 | `{ id, fallback, format: 'lottie' \| 'video' \| 'image' }` for up to 100 ids, from Telegram. |
  | `GET /telegram/emoji/:id/file` | 1 | The emoji's file, cached by the API, `Cache-Control: private, max-age=31536000, immutable`. The bot token never reaches the browser. |
  | `POST /telegram/me/link-code`, `GET /telegram/me`, `DELETE /telegram/me` | 2 | Link the caller's own Telegram account (a `t.me/<bot>?start=<code>` deep link, `{ data: { url, expiresAt } }` as a channel's), read it (`{ data: { linked, username?, firstName?, isPremium?, linkedAt? } }`), unlink it (answers `linked: false`). |
  | `POST /telegram/posts`, `/telegram/posts/document` | 4 | Take `delivery: 'channel' \| 'me'` (default `channel`). `me` sends the same post to the caller's linked chat. A premium template with `channel` answers 400. |
- **Buttons after the forward (Phase 4).** A forward with the sender hidden drops View in App and View in Web. The bot adds them back to the forwarded post when it holds **Edit messages of others** in that channel (it matches the post to the draft by content). Channel rows gain `canEditMessages`; the admin asks for the right and says when it is missing. A premium template must also hold `{{call_to_action}}` or `{{link}}`. A staff member without Premium loses the premium emoji on a forward with the sender hidden; the bot reads `is_premium` from their messages and warns them, and the admin shows the same note (a forward with the sender shown keeps everything, under a "Forwarded from" line).
- **The bot (Phase 3).** `/template` from a linked staff member asks for the kind, and the next message, forwarded or typed, is saved as one of their organization's templates. `/cancel` stops it. Links, spoilers and code in that message are dropped and named in the reply.
- **Enum seam:** `telegramPostDelivery` (`channel`, `me`) on `GET /api/config`, mirrored in the admin (`TELEGRAM_POST_DELIVERY`). **Permission seam: nothing new.**
- **Copy seam.** Admin: `Your Telegram`, `Connect my Telegram`, `Connected as <name>`, `Add from Telegram`, `Premium emoji`, `Send to my Telegram`, `Sent to forward` (the full list is in the admin's `docs/features/telegram.md`). The admin says connect, never link (its copy rule). Bot and API messages follow the no-em-dash rule.
- **Deploy order.** The API first (every route and field is additive), then the admin. `TELEGRAM_EMOJI_CACHE_DIR` is optional; on the server it sits on a named volume (Phase 6).

#### Revision 2 (0077)

**Status: decision accepted 2026-11-18; complete (2026-11-19): every phase built, and the owner's run on real Telegram passed all four checks.** Decision [0077](qbank-api/doc/decisions/0077-telegram-premium-emoji-revision-2.md); roadmap [qbank-api/doc/roadmaps/telegram-premium-emoji-revision-2.md](qbank-api/doc/roadmaps/telegram-premium-emoji-revision-2.md). The API owns every phase; the admin has a part of Phases 2 and 3.

- **`/template` adds `{{call_to_action}}`** to a post without `{{call_to_action}}` or `{{link}}`, at its end. No route changes. *Built (Phase 1).*
- **A quiz to `me` sends only its opening post**; once it is forwarded into the channel the bot posts the polls there. The post row gains a waiting state the admin's history names. *Built (Phase 3):* the row's `draft.awaitingForward` (a boolean in the response's `draft`) is the waiting state, the status reads `sending` meanwhile, and a quiz not forwarded within a day is `failed` with "The opening post was not forwarded to the channel within a day."
- **A `{{call_to_action}}` override is words only**: `PATCH`/`POST /telegram/placeholders*` refuse a link on it, and the admin's override form shows no link field for it. The post always links the words to the paper. *Built (Phase 2):* placeholder rows carry `wordsOnly: true` for it, which is what the admin reads; the refusal is `400` "The call to action always links to the paper. Change its words only."
- **A channel's `title` and `username` are kept current** from Telegram; `{{channel}}` is unchanged. *Built (Phase 4):* from every channel post and from `getChat` before a post, so the channel list and the post dialog show the new title or @ too. No route or field changes.
- **A template holds up to 100 premium emoji** (P6, 2026-11-18, from the owner's Phase 5 run), Telegram's own limit; it was 50. `GET /telegram/emoji?ids=` takes up to 100 ids to match.
- **Not built, on purpose:** the bot posting or forwarding a draft into a channel itself (it shows "Forwarded from" or loses the premium emoji).

#### Visual editor, emoji picker and premium emoji library (0078)

**Status: built (2026-11-19), Phases 0 to 7; the owner's run on real Telegram (Phase 8) is open. Nothing pushed; deploy the API first, then the admin.** Decision [0078](qbank-api/doc/decisions/0078-telegram-template-editor-and-emoji-library.md); roadmap [qbank-api/doc/roadmaps/telegram-template-editor-and-emoji-library.md](qbank-api/doc/roadmaps/telegram-template-editor-and-emoji-library.md). The API owns Phases 4, 5 and 7, the admin Phases 1, 2, 3, 6 and 7. Each phase is committed only on the owner's approval.

- **The template text does not change.** The admin's visual editor reads and writes the same text the API parses (0072, 0076). **Grammar seam:** the admin carries a port of the formatting part of `parseTemplate` and of the capture's escaping (`template-editor/helpers/` in the admin's template drawer); a change to the template language changes the API, the admin's port and the shared round-trip cases (`qbank-api/src/scripts/fixtures/template-markup-cases.json`, copied in `qbank-admin/scripts/fixtures/`) in one change. The API's `probe:telegram-post-template` and the admin's `pnpm check:template-markup` both check them. *Built (Phase 1, 2026-11-19); the toolbar is Phase 2.*
- **Endpoint seam, built (Phase 4, 2026-11-19):** `GET /telegram/emoji/library` (the organization's premium emoji and the provided ones, grouped by pack), `DELETE /telegram/emoji/library/:id`, `DELETE /telegram/emoji/library/packs/:setName`; the superadmin writes the provided library through the same routes. All `telegram:manage`; another organization's row is a 404. Saving or capturing a template adds its emoji. The admin's `apiPaths` (`TELEGRAM_EMOJI_LIBRARY*`) and `telegramApi.js` call them.
- **Built (Phase 5, 2026-11-19):** `POST /telegram/emoji/library/packs` (`{ address }`: a `t.me/addemoji/<name>` address, `tg://addemoji?set=<name>` or the bare name; `201` `{ data: { name, title, added, already, full } }`; 30 an hour), called by the admin's `addTelegramLibraryPack`, and `/emoji` in the bot's chat (the next message's premium emoji join the library).
- **Built (Phase 7, 2026-11-19):** `POST /telegram/emoji/own` (multipart: a 100×100 PNG or WEBP under `file`, cropped by the admin, and `fallback`), an uploaded image made into a premium emoji in the organization's own pack (`qf_<organizationId>_by_<bot>`), owned by the connected Telegram account of whoever made its first emoji; called by the admin's `addOwnTelegramEmoji`. Library packs gain `owner` (who holds a bot-made pack).
- **Enum and permission seams:** none. A library row's `source` (`template`, `pack`, `forward`, `own`) stays internal (`telegramEmojiSource`, not on `GET /api/config`): the admin reads only a pack's derived `own`. No new permission.
- **Delivery is unchanged:** a template with premium emoji still goes only to the staff member's own chat (0076 E1, E2).

### Mini App sign-in (0064)

**Status: built in the API and the learner app (2026-11-12), verified on the prod-parity stack against a stand-in bot; a phone check with the real bot is owed.** Phase 4 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md); API decision [0064](qbank-api/doc/decisions/0064-telegram-mini-app-sign-in.md).

- **What it is.** The learner app, opened by Telegram as a Mini App, signs the learner in from Telegram's signed launch data. The same account and the same session as the other two consumer doors; the phone number is still the identity, and it arrives once, through the bot, when the learner taps to share it. No one-time code is sent.
- **Endpoint seam.** `POST /auth/telegram/mini-app` (`{ initData }` → a session with `telegramId`, or `{ contactRequired: true }`, or a `registrationTicket` for the existing `POST /auth/telegram/register`), and `POST /auth/telegram/mini-app/link` (needs a learner's session; ties it to the Telegram account in hand after a code sign-in inside Telegram). Learner: `AUTH_TELEGRAM_MINI_APP`, `AUTH_TELEGRAM_MINI_APP_LINK`, `signInFromTelegramMiniApp`, `linkTelegramMiniApp`.
- **One field added to an existing answer.** The session user of every consumer door now may carry `photoUrl`, the address of the learner's Telegram picture. Additive; the learner's `UserAvatar` draws it.
- **Enum and permission seams: nothing.** The answer is told apart by two booleans, and a learner needs no new permission.
- **Copy seam.** Learner: `Share phone number`, `Continue with Telegram`, `Use a mobile number instead`, and the start screen's lines (listed in `qbank-learner/docs/features/consumer-auth.md`). API messages shown as they are: "Staff accounts cannot sign in here. Use QFoundry Studio instead.", "Signing in with Telegram needs an Indian mobile number. Sign in with your mobile number instead."
- **Staff are refused at this door**, by name. The admin is where staff sign in.
- **No new server key.** It is on wherever `TELEGRAM_BOT_TOKEN` is set, and needs the API's update loop for a first sign-in. Until the bot has a Mini App configured in BotFather (Phase 5) nothing can reach it.
- **A side effect every app gets:** the API now sets `trust proxy`, so its per-IP rate limits count the visitor, not the frontend's nginx. Before, ten wrong sign-ins from one person locked the door for everyone behind the same nginx.
- **Deploy order.** The API first (additive), then the learner app. An older learner build simply never calls the new routes.

### Opening a paper inside Telegram (0064 D10)

**Status: built in the API and the learner app (2026-11-12), verified on the prod-parity stack against a stand-in bot (probe 20 of 20 with the switch on and off; browser walk 17 of 17). A post in a real channel, opened on a phone, is owed, and needs the BotFather step below.** Phase 5 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md).

- **One grammar, parsed on both sides.** A Telegram start parameter that names a paper is `p_<paperId>` or `p_<paperId>_<ref>`: 24 hex characters, then optionally the ten-character share token. The API builds and parses it in `qbank-api/src/common/telegram-start-param.ts`; the learner app parses it in `qbank-learner/src/lib/platform/launch.js` (`parseStartParam`, `startParamPath`). **Change both or neither.** The learner's `pnpm check:telegram` and the API's `probe:telegram-bot-chat` each hold their own side.
- **The learner app now writes that grammar too** (learner roadmap Phase 15). Sharing a paper from inside Telegram builds `https://t.me/<bot>?startapp=p_<paperId>[_<ref>]` from the `botUrl` on `GET /papers/me/telegram` (`paperStartParam` in `qbank-learner/src/lib/share.js`). So there are three writers of one grammar: the API's posts, the bot's own buttons and the learner app's Share. `pnpm check:telegram` in the learner holds its writer and its reader together; a change of the grammar is still both repos or neither. A shared link is only as good as the bot's Main Mini App: where that is not set in BotFather, `startapp` opens the bot's chat, not the paper.
- **What the learner app does with it.** Before React renders, a launch whose `start_param` names a paper has its address moved to `/papers/<paperId>?ref=<ref>`, exactly what a share link opens. Everything after that (the sign-in detour, the consent question, the download's credit) reads `?ref=` as it always has, so a post opened inside Telegram is counted on the same share link as one opened in a browser. Once per launch; a reload does not put the learner back on the paper.
- **What the bot does.** A learner who writes to the bot gets a welcome and a button into the app; `/start p_<paperId>[_<ref>]` gets a button to that paper. A staff member's one-time channel code is still tried first, so connecting a channel is unchanged. `/help` carries the channel instructions.
- **One server key, off by default: `TELEGRAM_MINI_APP_ENABLED`.** Off, every button the bot sends is an ordinary link and a post is what it was. On, the bot's own buttons and its menu button open the learner app in place, and a channel post carries a View in App button to `https://t.me/<bot>?startapp=p_<paperId>_<ref>` beside View in Web (0072, since 2026-11-15; before that it was the post's one button). The web address stays in the post's text either way. It needs a public https learner address and **the bot's Main Mini App set to that address in BotFather**; a `startapp` link to a bot without one opens nothing. Runbook: `qbank-deploy/README.md`, "Open the app inside Telegram".
- **Enum, permission and endpoint seams: nothing.** No route was added or changed. The admin's Post to Telegram dialog is untouched: where the button leads is decided on the server.
- **Copy seam.** Bot, to a learner: `Open QFoundry`, `Open the paper`, the welcome line and "Here is your question paper..." (`qbank-api/src/telegram/telegram-messages.ts`). Commands: `/start` (Open QFoundry), `/help` (Connect a channel (for institutes)).
- **Deploy order.** Either first. An older learner build ignores a start parameter and opens on Home; an older API never sends one. Switch the key on only when both are deployed and BotFather is set.

### The paper catalogue (0065)

**Status: built in the API and the learner app (2026-11-12), verified on the prod-parity stack (API probe 25 of 25; learner walk 31 of 31). Not yet seen on a phone.** Phase 6 of [qbank-learner/docs/roadmaps/telegram-learner-app.md](qbank-learner/docs/roadmaps/telegram-learner-app.md); API decision [0065](qbank-api/doc/decisions/0065-paper-catalogue-and-in-memory-paper-cache.md).

- **What it is.** The learner app's Exams tab is now a Practice hub: previous-year papers by exam level, then by year, with a year filter, a track filter and a search. The API hands over every published original paper in one answer and **the phone does the rest**: grouping, counts, filters and search make no further request.
- **Endpoint seam.** New: `GET /papers/catalogue` (public) → `{ data: [{ id, examName, examLevel, track, paperCode, examDate, examYear, questionCount }], total }`, newest first, not paged. Learner: `API_PATHS.PAPERS_CATALOGUE`, `getPaperCatalogue`, `QUERY_KEYS.paperCatalogue`. `GET /papers/published` stays and is no longer called by the learner app.
- **Caching is part of the contract.** The catalogue carries `Cache-Control: public, max-age=300` and an `ETag`; `GET /papers/:id/render-document` carries `private, no-cache` and an `ETag`. Both are sent already compressed. A frontend must not strip `If-None-Match` or add a cache-buster to either address, or every visit becomes a full download again. Any nginx in front must leave `Content-Encoding: gzip` responses from the API alone (the default).
- **How fresh.** A paper's status change (archive, delete, publish) shows on the next request. Anything else (a corrected question, an organization's licence line or page defaults) can take up to five minutes to reach a learner, plus whatever the learner's own app is holding (the learner app keeps a render document for 10 minutes).
- **Enum seam.** Nothing new on the API. The learner app now mirrors `examPaperTrack` (`EXAM_PAPER_TRACKS`, for the track filter), which it used to list under `NOT_MIRRORED`.
- **Permission seam: nothing.** The catalogue is public like the list beside it; the render document's gate is unchanged.
- **Copy seam.** Learner: `Practice`, `Previous year papers`, `Your level`, `Set as my level`, `Which exam are you preparing for?`, `All years`, `General`, `Technical`, `Search by name or paper code`, `Show N more`, `No papers match`. The tab bar is Home, Practice, Progress, Profile; Downloads is a row on Profile.
- **The learner's level is kept on the device**, not on the account: no API field. A learner on a second phone is asked again.
- **Deploy order.** The API first: an older learner build keeps calling `published`, which is unchanged. A newer learner build against an older API would get a 404 for the catalogue and show its "Failed to load exam papers" state.

## Feature flags contract (0074)

**Status: the plumbing is built in every app and the deploy runbook written (Phases 1 to 4 and 6, 2026-11-16); the first real flags (Phase 5) are next, by the owner's choice, from `qbank-api/doc/to-dos/feature-flags-first-flags.md`.** Roadmap [qbank-api/doc/roadmaps/feature-flags.md](qbank-api/doc/roadmaps/feature-flags.md), decision [0074](qbank-api/doc/decisions/0074-feature-flags.md). Phases 1 to 4 build the plumbing in the API, the admin, the learner and the writer; Phase 5 puts the first real features behind flags.

- **What it is.** A platform-wide on/off switch per feature, no A/B, no per-organization value. The registry is code in the API, `src/common/feature-flags.ts` (key, label, description, default, which apps read it); the overrides are one global `app_settings` row. The API evaluates in memory through the OpenFeature NestJS SDK; each SPA reads every flag through the OpenFeature React SDK and the stock OFREP web provider, polling once a minute. The superadmin flips a flag on Settings › Platform › Feature flags in the admin (Manage > Feature flags until 2026-11-26).
- **The one rule.** **A flag never gates data access.** It decides whether a feature is offered; roles and permissions decide who may read or do what. The flags endpoint is public, so a flag's name and value are visible to anyone, including a learner who is not signed in. Anything that must stay unseen goes behind a permission, whose registry is not public.
- **Endpoint seam.** `POST /api/ofrep/v1/evaluate/flags` (public, `Cache-Control: no-store`, `ETag`, `304` on `If-None-Match`; body `{ context? }` is accepted and ignored) → `{ flags: [{ key, value, reason: "STATIC", variant: "on" | "off" }] }`, every registered flag. Management, all `@Roles(superadmin)`: `GET /api/feature-flags` → `[{ key, label, description, apps, defaultValue, enabled, overridden }]`; `PUT /api/feature-flags/:key` `{ enabled }` and `DELETE /api/feature-flags/:key` (clear the override), both answering the full list. A route behind a flag that is off answers `404` with `This feature is not switched on.`; the guards run first, so an unauthenticated caller still gets `401`.
- **The flag seam (a fifth mirror, like enums).** Each SPA keeps a `FLAGS` object in `src/lib/featureFlags.js` with the keys it reads, and its `check:drift` compares that to the public OFREP answer. Permissions and enums are unchanged by a flag.
- **Propagation.** The API's own view refreshes every 30 seconds and at once after a write; a tab follows within 60 seconds, or on becoming visible again. One API container is assumed.
- **Fallbacks.** The second argument of every flag read in a SPA, and the `defaultValue` in the registry, is the safe value: `true` for a kill switch on a live feature, `false` for one not yet released. An API outage must never hide a shipped feature or show an unreleased one.
- **Copy seam.** Admin: `Feature flags`, `Switch a feature on or off for everyone. The apps follow within about a minute, with no new release.`, `Set by hand`, `Reset`, `Read by Admin, Learner`, `Ships on` / `Ships off`, `<Label> switched on` / `off`, `<Label> reset to its default`. API: `This feature is not switched on.`, `Unknown feature flag.` No em dashes.
- **Deploy order.** The API first, always: an older SPA ignores the endpoint; a newer SPA against an older API gets a 404 from the provider and falls back to the call-site values, which is the designed behaviour, not an error.

### Before putting a feature behind a flag

1. Is it a platform-wide switch? A per-customer capability is an entitlement on the organization, not a flag. A question of who may act is a permission, not a flag.
2. Add the registry entry in the API (`kebab-case`, noun first: `telegram-integration`, `learner-maintenance`), with the `apps` that read it and a `defaultValue` that is the shipped state.
3. Gate the API routes with `@RequireFeature(key)` beside, never instead of, their `@RequirePermissions` or `@Roles`.
4. Add the key to `FLAGS` in every SPA that reads it, and gate the route, the menu item or the component with a fallback chosen per rule D7. Hide only what the API would refuse.
5. Run `check:drift` in each touched SPA and `probe:feature-flags` in the API.
6. To remove a feature: delete the flag's registry entry together with the code behind it, in the API first. A stale override in the row is ignored.

## Monitoring contract (0075)

**Status: the API's watchdog (Phase 2) and error reporting from the three apps to the API (Phase 3) are built, 2026-11-16, and the watchdog is not yet switched on on the server; the outside uptime checks and the ops bot exist (Phase 1); in `qbank-monitoring` the app-box agent and the local dashboards are built (Phase 4) and the agent is not yet installed on the server; the two collector destinations in the apps are built (Phase 5) and switched off, with no collector address in any production build yet; the monitoring VPS's stack (Traefik, the two dashboards, Bugsink) is built and rehearsed locally (Phase 6) and not yet started on the VPS; the log shipper and the log store are built and rehearsed locally (Phase 7) and run on neither server yet; each app's image build can upload its source maps to a collector (Phase 8), and no repo has the secret that makes it; the API sends its own errors to the same collectors when given an address (Phase 9), and has none yet. Every phase is built; the steps on the servers are the owner's.** Roadmap [qbank-api/doc/roadmaps/monitoring-and-error-telemetry.md](qbank-api/doc/roadmaps/monitoring-and-error-telemetry.md), decision [0075](qbank-api/doc/decisions/0075-monitoring-and-error-telemetry.md), API note [doc/11](qbank-api/doc/11-monitoring-and-alerts.md). The seams below are the target; each is marked with the phase that builds it, and this section's status line is updated in that phase.

- **What it is.** A watchdog inside the API that counts errors and bottlenecks and messages the owner's Telegram through a separate ops bot (Phase 2). Error capture in the three SPAs, sent to up to three places (Phases 3 and 5). A monitoring stack in its own repo, `qbank-monitoring` (compose, one script, runbooks; no application code), that runs on its own VPS, which comes and goes, and in a small form on the owner's PC (Phases 4, 6 and 7). It is deliberately not in `qbank-deploy`, which pulls itself on every app deploy. `qbank-homepage` is not part of it.
- **The one rule.** **The app side never waits for the monitoring side.** A missing VPS, a dead collector address or an unset key must never fail a request, slow a page, block a container or fail a deploy. No deploy script and no required `.env` key changes; the app containers keep Docker's `json-file` log driver; every agent is capped and drops instead of queueing; the SPA reporter sends in the background, never retries, and stops after 10 events a session.
- **The flag seam (built, Phase 3).** Three flags in the API's registry, each one a destination; each SPA mirrors all three in `FLAGS`: `error-reporting-api` (the API, then Telegram; ships on), `error-reporting-self-hosted` (Bugsink on the monitoring VPS; ships off), `error-reporting-cloud` (Sentry's free plan; ships off). Any combination; all three off is the off switch. **The call-site fallback is `false` for all three**: an app that cannot read the flags sends nothing. This is the one place the kill-switch rule of the flags contract does not apply, because the safe value of a reporter is silence.
- **Endpoint seam (built, Phase 3).** `POST /api/ops/client-errors`, public, behind `error-reporting-api` (off answers the flags' `404`), 10 a minute an address, and the `Origin` must be the page the API sits behind or one in `CLIENT_URL` (else `403`). Strict body, 2 KB at most: `{ app: "admin" | "learner" | "writer", build, kind: "error" | "unhandledrejection" | "react" | "chunk", message, stack?, route? }` → `204`. Nothing is written to the database. In each SPA the path is `API_PATHS.OPS_CLIENT_ERRORS`, and it is **the one path with no service function**: `src/lib/errorReporting.js` posts to it with a bare `fetch`, outside the shared HTTP client, so a report carries no session token and can never trigger the client's sign-out on a 401. That file is the same in the three apps but for the app's name; change all three together. `GET /api/health/load` (superadmin) answers an `ops` object (built, Phase 2): `{ since, alerts { enabled, sent, failed, held }, problems[], serverErrors, throttled { byThrottler, byRoute }, telegram, handoff, host }`; its other fields and its reset-on-read are unchanged, and no frontend reads it. **No error body changed**: the 429 and 500 bodies both frontends parse are byte for byte what they were, checked by hash before and after.
- **Build seam (built, Phase 5).** Two public build args per SPA, from the repository's GitHub Actions **variables** of the same names into Vite's `define` (`__ERROR_DSN_SELF__`, `__ERROR_DSN_CLOUD__`): `ERROR_REPORTING_DSN_SELF` and `ERROR_REPORTING_DSN_CLOUD`. Empty is valid and means that collector is not used. They are never put in `.env.production`, so a local build reports to no collector, and a page on a local address reports only to a collector on a local address, whatever is in its build. The release a report carries is `__BUILD_VERSION__`, the same `YYMMDDHHMM-rc<sha>` the API reports as `buildId`. The collector half is `src/lib/errorCollector.js` in each SPA, loaded with `import()` only when a collector's flag is on and an error has been caught; it uses `@sentry/browser` as a transport with no integration switched on. The API takes no part in it.
- **Env seam (built, Phase 2).** `OPS_TELEGRAM_BOT_TOKEN`, `OPS_ALERT_CHAT_ID`, `OPS_ENV_LABEL`, `OPS_HEARTBEAT_URL` (and, for checks only, `OPS_TELEGRAM_API_BASE_URL`, `OPS_WATCHDOG_INTERVAL_MS`, `OPS_WATCHDOG_ENABLED`): all optional, the first four commented out in `qbank-deploy/.env.example` (a key listed there uncommented blocks every deploy until the server has it). The monitoring stack's own keys live in `qbank-monitoring/.env.example`, never in `qbank-deploy/.env.example`. Since Phase 9 two more, also optional and commented out: `OPS_ERROR_DSN_SELF` and `OPS_ERROR_DSN_CLOUD`, where the API sends its own errors (5xx, a crash). **Each sends only while its flag is on, and they are the SPAs' two collector flags**, so `error-reporting-self-hosted` and `error-reporting-cloud` now switch four senders, not three: the registry lists `api` among their apps, and the admin's Feature flags page shows it with no change there.
- **What is never sent or stored.** A URL's query or hash (the Mini App hash carries `tgWebAppData`); a throttle tracker; a hand-off token; a phone number (digit runs in a message are masked). A route is reported as its pattern (`/papers/files/:token`). No session replay, no tracing.
- **Source map seam (built, Phase 8).** Two optional Actions **secrets** per SPA, `SOURCEMAPS_UPLOAD_SELF` and `SOURCEMAPS_UPLOAD_CLOUD`, each a whole upload address (`https://<token>@<host>/[<organization>/]<project>`). The workflow passes them as build secret files; `scripts/build-image.sh`, the same file in the three SPAs and the one `RUN` that builds, writes maps only when one is present, stamps a debug id into each JavaScript file, uploads, and **always deletes every map** before the step ends. Unset, the image is what `pnpm build` alone gives; a failed upload warns and never fails a deploy. Three rules: **no map is ever in an image**, the token is never an `ARG` or a variable, and the three copies of the script change together. With the cloud secret set, the SPA's source is uploaded to Sentry.
- **Log seam (built, Phase 7).** Only `qbank-monitoring` changes. The app containers keep Docker's `json-file` driver; a shipper on the app box (profile `logs`) reads their lines back out of Docker and sends them to the store on the monitoring VPS, which keeps 14 days. Before a line leaves the box it masks the hand-off token (`/papers/files/:token`), the value of every query parameter, email addresses and runs of ten or more digits. **It does not mask a visitor's internet address, and it does not understand a line**: anything else a container writes to its output travels as written. So a new log line in any repo that names a person, a short number or a token is a line in the store too, and a new route with a secret in its path needs a pattern in `qbank-monitoring/vector.yaml` in the same change.
- **Permissions and enums.** None. A flag is not an access control, and the report route is public by design.
- **Copy seam.** No new user-facing string in Phases 2 and 3: the route's refusals are the existing `This feature is not switched on.` and `Too many requests. Please wait a moment and try again.` Telegram messages to the owner are operator text, not UI copy. The privacy notices changed in Phase 5, in the same change that made the cloud destination usable: the learner app's notice has an "Error reports" section and names Sentry, and the homepage's policy lists error reports among what is collected and Sentry among the service providers. If a report ever carries more, or goes to another service, both change with it.
- **Deploy order.** The API first, as with any flag: an older SPA sends nothing; a newer SPA against an older API reads no flag and sends nothing.

### Before adding a signal, an agent or a destination

1. Does it pass the one rule? Stop the thing it talks to and check that a deploy passes and the apps load as before.
2. Is every new key optional, and absent from the required list in `qbank-deploy/.env.example`?
3. Does it send or store anything in the "never" list? Scrub at the source, not at the collector.
4. Does it write to the database on the learner's hot path? It must not: counters are in memory, and the free Atlas plan's budget belongs to attempts.
5. Is its memory capped, and is the cap in the roadmap's cost table?

## Question intelligence contract (0079)

**Status: built (2026-12-06).** The rebuild's branches were merged into `master` in `qbank-api` and `qbank-admin` and into `main` in `qbank-deploy` and this root on 2026-12-06, at Phase 22b of [docs/roadmaps/question-intelligence-rebuild.md](docs/roadmaps/question-intelligence-rebuild.md), with every Phase 22a check passing on a database rebuilt from the bundle; nothing pushed. Deploy the API, then the admin, and change the homepage's `/engine` line first. The history below is kept as written. *Before:* **the target contract, being rebuilt (2026-11-26).** Everything below was built once, as a POC, on the `question-intelligence` branch of `qbank-api` and `qbank-admin`. That branch is frozen at the tag `poc/question-intelligence-2026-11` and will not be merged; **none of it is on a trunk.** The feature is rebuilt per [docs/roadmaps/question-intelligence-rebuild.md](docs/roadmaps/question-intelligence-rebuild.md), on a `question-intelligence-rebuild` branch in every repo it touches, and the seams below are what that rebuild builds. Where a seam says "built" or names a phase, read it as the POC's 0079 phase; the table gives the rebuild phase that builds it on the branch, and each rebuild phase updates its seam here, including any change of place agreed at its brief. **Since rebuild Phase 2 (2026-11-27), decision 0086 (on the API's rebuild branch) changes what the seams below still describe the POC's way:** every admin surface for checking the engine sits under one **Intelligence** menu in Main (Overview, Runs, Patterns, Knowledge graph, Concepts, Explanations; a customer sees Patterns only, as their own bank against the core), where the POC put them on Analytics › Question bank, Manage › AI and Main; paid work (embeddings, verdicts, concepts, explanations) runs only in a run someone starts, as a Batch or through the Queue with a model per stage, never on publish; every prompt is viewable and versioned in code, and each result keeps its prompt used; paid and reviewed results are kept as a seed bundle in the API's `data/`; the word-for-word Repeats view and the `same_answer_same_subtopic` and `same_option_set` relations are dropped, and Asked before counts same-fact matches; **nothing ships to the learner app**, so the public `GET /papers/patterns/:level` and the learner handoff note are not built; creating new questions from an existing one, the `generated` source type and `generationKind` are deferred. Each rebuild phase rewrites its seam to match. Roadmap [qbank-api/doc/roadmaps/question-intelligence.md](qbank-api/doc/roadmaps/question-intelligence.md) and decision [0079](qbank-api/doc/decisions/0079-question-intelligence.md) are on the trunk; decisions 0083 and 0084 and their roadmaps are only on the tag until rebuild Phase 13 ports them, so their links below resolve on the tag only.

| POC phase (0079) | What | Rebuild phase |
|---|---|---|
| 1 | The measured experiment on the seed | kept as findings, not re-run (R5) |
| 2 | Fingerprints, `question_relations`, `qi:relations`, repeated questions, Asked before | 3 (API, no user-facing route); the word-for-word Repeats view dropped; Asked before by fact in 18 |
| 3 | The lease queue, vectors, verdicts, the relations routes, Related questions | 4 (API, the queue and free work on publish), 8 (API, runs in Batch or Queue with a model per stage, the prompt registry), 10 (API, the results bundle), 11 (admin, Intelligence › Overview and Runs), 17 (API, embeddings and verdicts as a run stage), 18 (admin, Related questions and Asked before) |
| 4 and 5 | Entities, the pattern model and backtest, snapshots, forecast, overlays, the learner route | 4 (entities), 5 and 6 (API), 7 (admin, the Intelligence menu and Patterns); the learner route not built (0086, D6) |
| 4b | Concepts | 9 (API, a run stage), 12 (admin, Intelligence › Concepts) |
| 6 | Generation as reviewed drafts | explanations only, with a rewritten prompt: 19 (API, a run stage), 20 (admin, Intelligence › Explanations); creating new questions deferred (0086, D7) |
| 0084 | The knowledge map and the node route; the Knowledge graph page | 13 (API), 14 to 16 (admin, Intelligence › Knowledge graph) |
| writer | **Nothing** (the owner, 2026-12-02): the writer app shows no question intelligence; its drift manifest lists the enums as back office only (0086 D9) | 21 |

**Rebuild progress (built on the `question-intelligence-rebuild` branches, all merged into the trunks on 2026-12-06):** Phase 3 (2026-11-27) built the data seam's foundation in `qbank-api`: `Question.fingerprints` (never exposed) and `Question.intelligence { repeatCount, firstAskedAt, lastAskedAt, computedAt }` (exposed on `GET /questions` and `GET /questions/:id`), worked out with `NORM_VERSION` 1 (the POC's final rules, renumbered); the `question_relations` collection with T0 edges only (`exact_duplicate`, `conflicting_answer`, `same_question_other_options`) from `pnpm run qi:relations`; the relation enums kept internal (not on `/api/config`) until Phase 18; and the `question-intelligence` flag registered, off, `apps: ['api', 'admin']`. No route and no admin change yet. On the v3 seed: 13 `exact_duplicate`, 42 `same_question_other_options`, 104 questions asked in more than one paper. Phase 4 (2026-11-29) added the lease queue's free work on every published question in `qbank-api` (the hash edges, the repeat figures, the option entities in `entities` and `entity_edges`, Tier A only for anything counted), enqueued on publish and promote and paced at 30 writes a second, with `NORM_VERSION` 2 (bare numbers, years, statement markers and "all / none of these" in either language are never entities), and the two queue keys in `qbank-deploy` (commented out). Phase 5 (2026-11-29) added the pure pattern model (six signals; `option_family`, `cross_level` and `due` dropped), the one corpus query every statistic is computed from (Tier A only), and `pnpm run qi:backtest` over the database. Phase 6 (2026-11-29) added the first two routes, both behind the flag and `analytics:view`: `GET /analytics/patterns?examLevel&track` (the stored System snapshot with its `forecast { core, newThisYear, distractors }`, `subtopicForecast` and `trackRecord`; **customers read it too**, the owner's call, 2026-11-29) and `GET /analytics/patterns/overlay?examLevel&track` (the caller's own organization's bank against the core, off the token; 404 for the vendor). **Enum seam:** `patternSignal` (`frequency`, `always_asked`, `answer_frequency`, `recency`, `new_and_spreading`, `distractor_to_answer`) is on `/api/config`. Phase 7 (2026-11-30) is the admin's first surface: **Main › Intelligence › Patterns** (`/intelligence/patterns`, `analytics:view` plus the flag, the menu and the route alike, the vendor's and a customer's staff alike), reading `GET /analytics/patterns` through `getPatterns` (`API_PATHS.ANALYTICS_PATTERNS`, query route `patterns`) with each list's track record beside it and a list below 1.5 times its cohort folded. **Flag seam:** the admin mirrors `FLAGS.QUESTION_INTELLIGENCE` (fallback `false`). **Enum seam:** the admin lists `patternSignal` in `NOT_MIRRORED` with a reason (the page reads the forecast's lists by their keys and matches no signal). **The overlay route has no reader:** a customer's comparison against its own bank was deferred by the owner on 2026-11-30 (`qbank-api/doc/to-dos/question-intelligence-opportunities.md`). Nothing else changed in a frontend. Phase 8 (2026-11-30) added the **runs** in `qbank-api`, the machinery every paid stage will use, with no admin screen yet (Phase 11): a person picks exam papers, chosen questions, the question list's filter or **everything** (`all: true`), one or more stages (left out: every built stage, so `all` plus Batch is the one click that rebuilds the paid results after a database rebuild) and a model preset per stage; a **preview** counts the units, skips what is already done (decided from the results by prompt version and input hash, so a restored seed bundle is never paid for again) or waiting in another run, and **prices both modes** from one price table, `qbank-api/src/common/openai-prices.ts` (the classifier reads it too); the run is worked on the queue's tick as **Batch** parts through OpenAI's Batch API or **Queue** direct calls, with progress, cancel, retry of what failed, a **second try with another model** for units under a stage's gate (by itself, or by hand), and its spend from reported usage. Every stage's prompt is versioned in code and every result keeps its `promptUsed`. **Endpoint seam** (all behind the flag, the System organization only, for the admin's Phase 11): `GET /intelligence/capabilities`, `GET /intelligence/prompts` (`intelligence:read`); `POST /intelligence/runs/preview`, `POST /intelligence/runs` (`intelligence:run`); `GET /intelligence/runs`, `GET /intelligence/runs/:runId`, `GET /intelligence/runs/:runId/items` (`intelligence:read`); `POST /intelligence/runs/:runId/cancel`, `/retry-failed`, `/second-try` (`intelligence:run`); shapes in `qbank-api/doc/02-modules.md` ("Runs"). **Permission seam:** a new resource, `intelligence:read` (the superadmin and the vendor `admin`) and `intelligence:run` (the superadmin only by default, granted by override); the admin's access editor lists both from the registry with no change. **Enum seam:** the stage, mode, selection, status and item-status enums stay internal until Phase 11 renders them. Only two stand-in stages exist, which call no model; concepts arrive as the first real stage in Phase 9. No frontend changed. Phase 9 (2026-11-30) added the **concepts** stage in `qbank-api`: one call per option entity (every one a previous-year question offers) names the thing it refers to with prompt `qi-concept-v4` (the POC's v2 plus meanings, and never a sample question's answer), on GPT-6 Luna with GPT-6.1 Terra as the second try for an answer that fails four checks in code (a bare figure for a counted number, meanings that miss a subject, no usable name, a person, place, organization or number split); a word that means different things in different subjects is split into one concept a meaning (R21), and each previous-year question's options resolve to the meaning of its subject. **Endpoint seam:** `GET /intelligence/concepts?status&kind&merged&split&q&page&limit` and `PATCH /intelligence/concepts/:id/review` (`question:moderate`, behind the flag, vendor only; shapes in `qbank-api/doc/02-modules.md`, "Concepts"); `GET /analytics/patterns` gains `conceptForecast { unit: 'concept', questionCount, core, newThisYear, trackRecord }`, its entries carrying `conceptId`; a run's stage choice takes `limit` (a priced sample). **Enum seam:** `conceptKind` and `conceptReviewStatus` are on `/api/config`; the admin lists both in `NOT_MIRRORED` until Intelligence > Concepts (Phase 12). **Env seam:** `QUESTION_INTELLIGENCE_CONCEPT_MODEL` (optional, the stage's default preset), commented out in `qbank-deploy/.env.example`. The learner's and the writer's drift checks list neither these nor `patternSignal` (Phase 6) yet: the writer's comes with its Phase 21, the learner's at the Phase 22 merge. Phase 10 (2026-11-30) seeds the paid and reviewed results back: `qbank-api/data/dumb/concepts.bulk.vN.json` and `entities.bulk.vN.json`, exported by hand from MongoDB (collections, filters and fields in the API's `doc/02-modules.md`, SeederModule), restored by `POST /seeder/import` before the questions, overwriting nothing; its response gains an `intelligence` block of counts, which `qbank-deploy`'s bootstrap prints. No frontend changes. Phase 11 (2026-11-30) is the runs' admin surface: **Main › Intelligence › Overview** (`/intelligence/overview`) and **Runs** (`/intelligence/runs`, a run's drawer at `?run=`, the prompts at `?tab=prompts`), both `intelligence:read`, vendor only, behind the flag, and **Prepare run** (`intelligence:run`), opened from Runs (Prepare run, Run everything), the Exam Papers row menu (a published original exam paper), the question drawer and the Questions list's header (its filters). **Endpoint seam:** a new `GET /intelligence/overview` (`intelligence:read`, the flag, the System organization) answers the bank's counts (held a minute), the queue's state, the runs working, the Batch parts out and this month's and last month's spend by stage and mode; every run gains `createdByName`, every item and failure `unitLabel`, every preset `standIn`; admin `API_PATHS.INTELLIGENCE_*` and eleven functions in `intelligenceApi.js`, query keys under `["intelligence", ...]`. **Enum seam:** `intelligenceStage`, `intelligenceRunMode`, `intelligenceRunSelectionMode`, `intelligenceRunStatus`, `intelligenceRunItemStatus` and `intelligenceStageState` are on `/api/config`; the admin mirrors all but `intelligenceStage` with labels (`INTELLIGENCE_RUN_STATUS` Waiting, Running, Done, Done, some failed, Stopped; `INTELLIGENCE_RUN_MODE` Batch, Queue; `INTELLIGENCE_RUN_SELECTION_MODE`; `INTELLIGENCE_RUN_ITEM_STATUS`; `INTELLIGENCE_STAGE_STATE` Not started, Running, Finished) and lists `intelligenceStage` as not mirrored (its names come from capabilities); the writer's and the learner's drift manifests are left to Phases 21 and 22 with `patternSignal`, `conceptKind` and `conceptReviewStatus`. **Copy seam:** a stage's and a preset's texts in the API are staff copy since Prepare run shows them (no em dashes, no owner notes); the admin's words are in `qbank-admin/docs/features/intelligence.md`. Phase 12 (2026-11-30) is the concepts' review: **Main › Intelligence › Concepts** (`/intelligence/concepts`, `?tab=waiting|confirmed|rejected&q=&kind=&show=&page=`), `question:moderate` to read and review as the API checks it, vendor only, behind the flag. **Endpoint seam:** the list gains `counts.byStatus` and `review.byName`, and a new `GET /intelligence/concepts/:id/questions?entityId=` (same gate) gives one spelling's previous-year questions with their answers, for the reviewer's context; admin `listConcepts`, `listConceptQuestions`, `reviewConcept`. **Enum seam:** the admin mirrors `conceptKind` and `conceptReviewStatus` with labels (Waiting for review for `auto`); the writer's and learner's manifests still wait for Phases 21 and 22. Taking one spelling out of a joined concept and showing Patterns' concept forecast are deferred to `qbank-api/doc/to-dos/question-intelligence-opportunities.md`. Phase 13 (2026-11-30) is the knowledge map in the API: `graph_snapshots`, one per level and track, built by the snapshot rebuild with graphology (Louvain groups, ForceAtlas2 positions, deterministic), nodes by meaning (R21) with stable ids `c:<conceptId>` and `e:<entityId>`. **Endpoint seam:** `GET /analytics/knowledge/map?examLevel&track` and `GET /analytics/knowledge/nodes/:id?examLevel&track` (120 a minute a user), `analytics:view` behind the flag, **read only for every organization, vendor and customer alike** (the owner amended R14: an organization sees Patterns and the Knowledge graph); a concept's review is sent to the vendor's staff only; decisions 0083 (superseded) and 0084 ported with notes. **Copy seam:** the fields carry question-paper words, which the admin's Phase 14 copy follows: option, right answer (`asAnswer`), distractor (`asDistractor`), asked together (a link; `askedTogether`), its distractors (`distractors`), the right answer instead (`answersInstead`), same question again (`sameQuestion`), groups, not on the map (`notOnMap`). Phase 14 (2026-12-01) is the page: **Main › Intelligence › Knowledge graph** (`/intelligence/knowledge-graph`, `?view=map|table&level=&track=&node=`), `analytics:view` plus the flag on the menu entry and the route, the vendor's and an organization's staff alike, read only. **Endpoint seam:** the admin reads both routes as they are, with no API change: `getKnowledgeMap` (`API_PATHS.KNOWLEDGE_MAP`, query route `knowledge-map`) and `getKnowledgeNode` (`API_PATHS.KNOWLEDGE_NODE`, key `["intelligence", "knowledge-node", id, params]`); it lays nothing out and counts nothing. An organization gets no `review`, so its card shows no review status, and no Find in Concepts. **Copy seam:** the page's words are the fields' (asked in N papers, the right answer N times, a distractor N times, first asked in, asked together, its distractors, the right answer instead, same question again, group, not on the map), never offered, cluster, linked or confused with. **No enum, permission or flag change.** The admin adds `sigma` 4.0.6, `graphology` 0.26.0 (the API's version) and `graphology-types` 0.24.8, pinned, in the Map's own lazy chunk; `DESIGN.md` §6.13 names the page as the admin's one showpiece exception. Phase 15 (2026-12-01) adds the **concept explorer** as the page's third view (`?view=explorer&node=<start>`): cards grown from one option, each option card reading `GET /analytics/knowledge/nodes/:id` through the same query as the option's card, laid out in the browser by dagre (the one client layout, 0084 decision 3), with **no new route and no layout request**. **Copy seam:** its lines read "asked together in N papers", "its distractor N times", "the right answer instead N times", "the right answer", "a distractor" and "same question again". A question's every option on its card waits for the node route to send them (an API change, in `qbank-api/doc/to-dos/question-intelligence-opportunities.md`). Phase 16 (2026-12-01) adds the Map's **Focus** (`?focus=1|2` beside `?node=`: the pinned option and the options a line joins it to, one step out or two, worked out from the stored map's lines) and **What stands out** (four lists from the stored map), both in the browser, with **no new route**. **Copy seam:** "Only X and the N options asked together with it.", "within two steps", Most asked, Most often the right answer, Asked together most often, Biggest groups; the forecast's own lists stay on Patterns. Phase 16b (2026-12-01) adds **Present** (full screen, the graph window alone Black, the stored mode untouched, Page Down and Page Up through a walk) and **Stops** (`?stops=`, up to twelve node ids, so a copied link holds a class's walk; nothing saved on the server), with **no new route**. **Copy seam:** Present, Stop presenting, Add to stops, Remove from stops, Stops are full, Copy link, Clear stops, "Link copied, with the stops in it", "Failed to copy the link", "N more not on this map" and the hints ("Stop 2 of 5: …", "Card 2 of 13: …"). The page's regression before Phase 17 (2026-12-01) fixed fourteen problems on the admin side only; one reads the API's contract: `GET /analytics/knowledge/map` answers `builtAt: null` both for a selection with no previous-year paper (no map is kept) and for one the queue has not reached, so the admin says "No map for this selection yet" and names both. Phase 17 (2026-12-01, `qbank-api` only, its paid steps waiting for the owner's yes) builds **same-fact matching**: the `embed` and `verdict` run stages (two new `intelligenceStage` values on `/api/config`, which the admin does not mirror), free matching in memory, every verdict kept in `question_verdicts`. **Endpoint seam** for Phase 18: `GET /questions/:id/relations` (`question:read`) → `{ questionId, standalone?, matchedPreviousYear?, relations: [{ id, type, score, tier, review, evidence, question { id, question, medium, answer?, status, organizationId?, source? } }] }`, best first, ten a type, rejected never listed, the caller's scopes only; `PATCH /question-relations/:id/review` (`question:moderate`) with `{ status: auto | confirmed | rejected, note? }`; both behind the flag, a 404 for anything outside the caller's scopes. The relation enums stay off `/api/config` until Phase 18 renders them. **Data seam:** `Question.intelligence.repeatCount` ("Asked before") now counts the other original papers a previous-year question's direct edges reach, word for word and the same question in other words (`near_duplicate`), none rejected, never chains; a `variant_of` (the same fact asked another way) is a relation only, not "asked before" (the owner, after the verdict sample); a question off a paper carries `matchedPreviousYear` and `standalone` instead, on the question routes too. The admin reads them (Phase 18); the writer does not (Phase 21, 0086 D9). **Rebuild Phase 18 (2026-12-01, admin with a small API change):** the relation enums `relationType`, `relationTier` and `relationReviewStatus` are now on `/api/config` and mirrored in the admin (`RELATION_TYPE`, `RELATION_TIER`, `RELATION_REVIEW_STATUS`, `check:drift`); `GET /questions/:id/relations` adds `checkedAt` (when the question was matched by embedding, absent before). The admin reads the route in the question drawer's **Related** tab (two groups, "Asked before" for the three counted kinds and "Also related" for the rest; Confirm and Reject on T2 and T3 rows only, where the row's new `canReview` is true (`question:moderate`, and a System-scope match only for the vendor's staff: before, every customer, which holds `question:moderate`, could reject a vendor match and change the shared Asked before); a related question opens in the same drawer with Back) and shows `intelligence.repeatCount` as **Asked before N** on the Questions rows and cards, the drawer header and the paper editor's bank card, all behind the flag. **Rebuild Phase 19 (2026-12-01, API only):** explanations as reviewed drafts in `question_explanations`; `Question.explanationProvenance` (staff DTO) says when a model wrote an accepted explanation and whether a person or the calibrated rule accepted it; `Question.explanation` is written only on accept, so the learner app, downloads and Telegram need no change and never see a draft. New run stages `answer_check` and `explain` on `intelligenceStage` (the admin's Prepare run shows them from the capabilities; the admin does not mirror the stage enum). The explanation statuses stay internal until Phase 20. **Rebuild Phase 20 (2026-12-02, admin with small API additions):** `explanationStatus` is on `/api/config` and mirrored in the admin (`EXPLANATION_STATUS`, `check:drift`); the admin's Intelligence › Explanations reads `/intelligence/explanations` (new filters `promptVersion`, `acceptedBy`; `versions`, `currentVersion`, each row's paper and reviewer's name); the knowledge graph's node route and `GET /intelligence/concepts/:id/facts` send **facts** from accepted explanations; the question route sends `explanationProvenance.acceptedByName`. **Copy seam:** *Explanations*, *Waiting for review*, *Accepted*, *Accepted by the rule*, *Rejected*, *Edit and accept*, *Save and accept*, *The rule is off*, *The rule would accept*, *Spot-check*, *Independent answer: picked another option. Check the key.*, *Facts*, *As the right answer*, *As a distractor*, *Named in*, *No facts yet. They come from accepted explanations.* **Copy seam:** *Same question*, *Same question, other options*, *Same question, other words*, *Same fact, asked another way*, *Answer key differs*, *Asked later in a paper*; *Not reviewed*, *Confirmed*, *Rejected*; the tooltip *Asked in N other papers, 2021–2025*; *Not checked for matches yet*, *No other question asks this*. **Rebuild Phase 21 (2026-12-02, writer manifest only):** the owner decided at the brief that **the writer app shows no question intelligence** (0086 D9): no Asked before, no Previous years, no related question, and the flag is not read, so `question-intelligence` keeps `apps: ['api', 'admin']`. A writer's question is always a previous-year question, so `matchedPreviousYear` could never have reached it. **Enum seam:** the writer lists the 13 intelligence enums on `/api/config` (`patternSignal`, `conceptKind`, `conceptReviewStatus`, the six run enums, the three relation enums, `explanationStatus`) in its `NOT_MIRRORED` as back office only; its `check:drift` passes against the rebuild API. No endpoint, permission or copy change.

- **What it is.** Repeated and similar question detection (same text, same option set, same answer in a subtopic, the same fact in other words or in the other language), an option-entity graph over the facts the papers ask about, pattern snapshots per `examLevel x track` (what is always asked, what is new this year and already repeating, cross-level lag, distractor to answer, recurring option families), a forecast built only from the signals that beat a frequency baseline, and, last, generated explanations and variants as drafts. All of it is built by offline and queued jobs inside the API and **materialised** as documents the apps read like any other list.
- **The one rule.** **Nobody queries embeddings.** No route, in any app, ever accepts a text or a vector to search with; there is no "find similar" box. Every output is a precomputed document (a relation, an entity's statistics, a pattern snapshot, a count on the question), rebuilt by the queue after a publish batch or an import, and read through ordinary list endpoints cached like the paper catalogue. A frontend that wants a similarity answer reads the stored relations; it never computes one.
- **Three tiers, one source of truth (QI2).** Tier A is the previous-year corpus (`bank: pyq`, `source.type: exam_paper`, the paper an `exam_paper`, System organization): the only input to every statistic, every pattern signal and every forecast (decisions 0042 and 0049 still hold). Tier B is the System organization's published external and generated questions, Tier C an organization's own published questions. Every published question in every tier is fingerprinted, embedded and matched; a Tier B or C question is **standalone** until a Tier A question with a later `examDate` matches it (the `later_asked_in_paper` relation, the "this came true" measure). Tier C relations and overlays carry the organization's id and are read by that organization only; they never add to Tier A's counts and never appear in another organization's view. Drafts are in no tier.
- **Data seam (Phase 2 built; Phases 3 and 4 extend it).** On `Question`: `fingerprints { text, optionSet, answer, optionSetGeneric, normVersion }` (built, never exposed), `intelligence { repeatCount, firstAskedAt, lastAskedAt, computedAt }` (built, exposed on the question routes; `standalone` joined it in Phase 3, `entityIds[]`, `answerEntityId` and `entitiesIndexedAt` in Phase 4 (built: the entities the options are, System entities only), and `conceptIds[]` comes in Phase 4b; Phase 4 also added the side collections `entities` (one node per normalised non-generic option, statistics from Tier A only), `entity_edges` (`co_option` and directed `answer_distractor`, counted once per previous-year question) and `pattern_snapshots` (one per level and track, the whole document written by the rebuild and read as is)). Side collections: `question_vectors` (`BinData`, 256 dims, `model` and `dims` on every row), `question_relations` (`a < b`, `type`, `score`, `tier`, `evidence`, `scope.organizationId`, `review { status: auto | confirmed | rejected }`; a rejected edge is a tombstone and is never shown), `entities` and `entity_edges`, later `concepts`, and `pattern_snapshots` (one per level and track, plus one per organization overlay). The `$text` index on `question` is dropped in Phase 2; nothing reads it today.
- **Endpoint seam.** Phase 2 (built): `GET /analytics/questions/repeated?<filter>&match=text-answer|text-options|text&limit=` (`analytics:view`, the paper scope of 0053) → `{ paperCount, groupCount, questionCount, items: [{ key, question, medium, answer, questionCount, paperCount, years, levels, sameOptions, questionIds, papers[] }] }`; admin `API_PATHS.ANALYTICS_REPEATED_QUESTIONS`, `getRepeatedQuestions`, query route `questions-repeated`. The question routes carry `intelligence { repeatCount, firstAskedAt, lastAskedAt, computedAt, standalone }`; the admin's editor mapper (`toEditorQuestion`) passes it through. Phase 3 (built): `GET /questions/:id/relations` (`question:read`, behind the flag) → `{ questionId, standalone?, relations: [{ id, type, score, tier, review { status, by?, at?, note? }, evidence?, question { id, question (plain text), medium, answer?, status, organizationId?, source? { paperCode, examName, examYear, examLevel } } }] }`, best first, rejected edges left out, at most 100; `PATCH /question-relations/:id/review` (`question:moderate`, behind the flag) `{ status: auto | confirmed | rejected, note? }` → the edge. Admin: `API_PATHS.QUESTION_RELATIONS`, `QUESTION_RELATION_REVIEW`, `getQuestionRelations`, `reviewQuestionRelation`, query key `["questions", "relations", id]`; writer: nothing yet (Phase 5); it reads `intelligence.repeatCount` off the question it already loads. Phase 3: `GET /questions/:id/relations` (staff), `PATCH /question-relations/:id/review` (`question:moderate`). Phase 4 (built): `GET /analytics/patterns?examLevel&track` (`analytics:view`, behind the flag) → `{ scope { level, track }, builtAt (null before a build), paperCount, questionCount, entityCount, years[], entities[], subtopics[] (with `label { en, ml }`), signals { <patternSignal>: [{ entityId?, norm, label, score, evidence }] } }`, no year range; admin `API_PATHS.ANALYTICS_PATTERNS`, `getPatterns`, query route `patterns`, hook `usePatterns`. The public, cached `GET /papers/patterns/:level?track=` (behind the flag, `public, max-age=300`, `ETag`) → `{ level, track, builtAt, paperCount, questionCount, years[], alwaysAsked[], newThisYear[], oftenADistractor[], topics[] }`, labels and counts only, on the consumer surface `src/papers/` and never the admin controller; the learner app has no call yet (its handoff note is `qbank-learner/docs/todos/question-intelligence-patterns-handoff.md`). Phase 5 (built): `forecast { core[], newThisYear[], distractors[] }` and `laterAsked { questions, byYear, byLevel }` on `GET /analytics/patterns`; `GET /analytics/patterns/overlay?examLevel&track` (`analytics:view`, behind the flag; the caller's own organization off the token, 404 for the vendor) → `{ scope { level, track, organizationId }, builtAt, paperCount, questions, coreSize, covered, coveredAsAnswer, gaps[], matchedPreviousYear { questions, byType }, duplicatesInBank { edges, questions }, laterAsked }`; admin `API_PATHS.ANALYTICS_PATTERNS_OVERLAY`, `getPatternsOverlay`, query route `patterns-overlay`, asked for only by a customer organization's staff. The question routes' `intelligence` gains `matchedPreviousYear` (a Tier B or C question's count of previous-year matches), which the writer shows as `Previous years: matches N questions from real exam papers`. The learner route's `alwaysAsked`, `newThisYear` and `oftenADistractor` now come from `forecast`. Phase 4b (built): `POST /concepts/build` `{ minPapers, limit }` → `{ queued, remaining }` (`question:generate`, vendor only); `GET /concepts?status&kind&merged&q&page&limit` → `{ data: [{ id, slug, kind, labels { en, ml }, aliases[], entities: [{ id, norm, label, labels[], papers, asAnswer }], subtopicIds[], questionCount, review { status, by?, at? }, model, promptVersion, createdAt }], total, page, limit, pendingMerges, concepts, entitiesWithConcept, entitiesWithout }` and `PATCH /concepts/:id/review` `{ status: auto | confirmed | rejected }` → the concept (`question:moderate`, vendor only); `GET /analytics/patterns` gains `subtopicForecast` and `conceptForecast { unit, questionCount, core[], newThisYear[] }`, `GET /papers/patterns/:level` gains `concepts: [{ label, papers, asAnswer, years }]`. Admin: `API_PATHS.CONCEPTS`, `CONCEPTS_BUILD`, `CONCEPT_REVIEW`; `listConcepts`, `buildConcepts`, `reviewConcept`; query key `["concepts", params]`. Phase 6 (built): `POST /questions/generation/explanations` `{ examLevel?, subjectId?, medium?, limit }` → `{ queued, remaining }` and `POST /questions/:id/generate` `{ kind: variants | distractors, count }` → `{ jobId, kind, count }` (`question:generate`, behind the flag, vendor only); `GET /questions/explanations/review?status&examLevel&page&limit` → `{ data: [{ id, question, statements, options, answerIndex, answer, medium, explanation, provenance { model, promptVersion, status, at, reviewedBy? }, source?, classification? }], total, page, limit, pending, withoutExplanation }` and `PATCH /questions/:id/explanation/review` `{ status: reviewed | rejected }` → `{ id, status }` (`question:publish`, behind the flag, vendor only). The question routes' rows gain `explanationProvenance { provider, model, promptVersion, status, reviewedBy?, at }` and `generated { kind, model, promptVersion, sourceQuestionIds[], at }` when present; `GET /papers/:id/render-document` and the practice sets drop `explanation` while its provenance is `ai_draft`. Admin: `API_PATHS.QUESTION_GENERATE`, `QUESTION_GENERATION_EXPLANATIONS`, `QUESTION_EXPLANATIONS_REVIEW`, `QUESTION_EXPLANATION_REVIEW`; `generateFromQuestion`, `requestExplanations`, `listExplanationReviews`, `reviewExplanation`; query key `["questions", "explanations", params]`. Each route gets its two DTOs; none takes a text or vector.
- **Enum seam.** Phase 3 (built): `relationType` (`exact_duplicate`, `same_question_other_options`, `conflicting_answer`, `same_option_set`, `same_answer_same_subtopic`, `near_duplicate`, `variant_of`, `shares_concept`, `later_asked_in_paper`), `relationTier` (`T0`, `T1`, `T2`, `T3`, `human`) and `relationReviewStatus` (`auto`, `confirmed`, `rejected`) are four-export blocks in `enums.ts`, on `/api/config`, and mirrored in the admin (`RELATION_TYPE`, `RELATION_TIER`, `RELATION_REVIEW_STATUS` with their labels), checked by `check:drift`; the writer lists them as not mirrored and has no relations panel. Phase 4 (built): `patternSignal` (`frequency`, `always_asked`, `answer_frequency`, `recency`, `new_and_spreading`, `distractor_to_answer`, `option_family`, `cross_level`, `due`), a four-export block on `/api/config`, mirrored in the admin as `PATTERN_SIGNAL` with labels and listed as not mirrored in the writer. Phase 6 (built): `sourceType` gains `generated` (mirrored in the admin's `QUESTION_SOURCE_TYPE` with the label `Generated` and the writer's `SOURCE_TYPE`, both exact; **not** in `standaloneSourceType`, so no form offers it), and two new four-export blocks on `/api/config`, `explanationProvenanceStatus` (`ai_draft`, `reviewed`) and `generationKind` (`variants`, `distractors`), mirrored in the admin (`EXPLANATION_PROVENANCE_STATUS`, `GENERATION_KIND` with labels) and listed as not mirrored in the writer. Phase 4b (built): `conceptKind` (`person`, `place`, `organization`, `year`, `act`, `scheme`, `river`, `award`, `event`, `work`, `term`, `number`, `other`) and `conceptReviewStatus` (`auto`, `confirmed`, `rejected`), mirrored in the admin (`CONCEPT_KIND`, `CONCEPT_REVIEW_STATUS` with labels) and listed as not mirrored in the writer. Planned: `source.type: generated` (Phase 6).
- **Permission seam.** Reads sit under `analytics:view` and the existing question permissions, relation review under `question:moderate`, explanation review under `question:publish`. **Rebuild Phase 8:** paid runs sit under a new resource, `intelligence:read` (the superadmin and the vendor `admin`) and `intelligence:run` (the superadmin only by default), on `/intelligence/*`, the System organization only. Phase 6 added one action, `question:generate` (queue a model's drafts for the shared bank), registered in `permissions.ts` in the `admin` defaults only; the service additionally requires the System organization. The admin's access editor picks it up from the registry; the admin's drawer offers Generate variants and New distractors on it, and the Explanations queue sits under `question:publish`.
- **Flag seam (Phase 3, built).** One flag, `question-intelligence`, ships off, read by `api` and `admin`, and gates UI surfaces only: the two relation routes and the admin's Related questions panel now (the writer's panel waits for Phase 5, because a writer must never be shown another writer's question; since rebuild Phase 21 the writer shows no question intelligence at all and does not read the flag, 0086 D9), the admin's Patterns tab and both patterns routes (Phase 4, built; the tab is left out of the Analytics tab list while the flag is off), the learner's surfaces when its design gates open (the route is ready; `qbank-learner/docs/todos/question-intelligence-patterns-handoff.md`). It never gates data: a relation or a snapshot is readable by the roles that may read the question or the analytics. The queue itself is switched by an env key, `QUESTION_INTELLIGENCE_QUEUE_ENABLED`, not by the flag, and runs whatever the flag says.
- **Env seam (Phase 3, built).** `QUESTION_INTELLIGENCE_QUEUE_ENABLED`, `QUESTION_INTELLIGENCE_QUEUE_INTERVAL_MS`, `QUESTION_INTELLIGENCE_EMBED_MODEL`, `QUESTION_INTELLIGENCE_EMBED_DIMS`, `QUESTION_INTELLIGENCE_VERDICT_MODEL`, all optional, documented in the six places and commented out in `qbank-deploy/.env.example`; `compose.local.yml` passes the first two through for a demo stack. The OpenAI key is the existing `OPENAI_API_KEY`; no new vendor key.
- **Copy seam.** Phase 2 (admin): `Questions that come back`, `Same answer`, `Identical options`, `Same wording`, `Papers that ask it`, `Copies`, `No question comes back in this selection`, `Asked before (N)` with the tooltip `Asked in N other papers, from 2021 to 2024`. Phase 3 (admin; the POC's writer line was dropped at rebuild Phase 21): the panel `Related questions`; the types `Asked before, word for word`, `Same question, other options`, `Same question, different answer`, `Same options`, `Same answer in this topic`, `Same question, other words`, `Same fact, asked another way`, `Shares a concept`, `Asked later in a real paper`; the review states `Not reviewed`, `Confirmed`, `Rejected` and the actions `Confirm`, `Reject`, `Undo`; the empty state `Nothing related yet` with `The checks run after a question is published and take a few minutes.`; the standalone line `Not yet asked in a real paper`. API refusals: `Question not found`, `Relation not found`. Pattern copy states evidence and never a prophecy: "asked in 6 of the last 8 papers at this level", "new in 2025, repeated 3 times since", never "will be asked". Relations are "Asked before", "Same fact, other words", "Same options, different answer"; never "duplicate", "embedding", "vector", "cosine" or "edge" in a learner- or staff-facing string. No em dashes.
- **Deploy order.** The API first, every phase: an older SPA ignores a field or a route it does not read; a newer SPA against an older API gets a 404 for a patterns route and shows its empty state behind a flag that is off.

- **Rebuild Phases 13 to 16.** **Knowledge graph page (decision [0084](qbank-api/doc/decisions/0084-knowledge-graph-page.md), roadmap [knowledge-graph-page.md](qbank-api/doc/roadmaps/knowledge-graph-page.md); Phase 0 done 2026-11-25, nothing built; it revises the 0083 version below).** The graph becomes a page of its own in the admin (`/knowledge-graph`, right after Dashboard, `analytics:view`, `vendorOnly`, behind the flag) with views as tabs, drawn with page-local, lazy graph libraries. Endpoint seams, both under `analytics:view` and the flag, both reading stored rows only (QI10, QI2):
  - **Map (API Phase 1 and admin Phase 2, both **built** 2026-11-25; the admin's awaits the owner's look):** `GET /analytics/knowledge/map?examLevel&track` → the scope's `graph_snapshots` document: every concept or option offered in two or more papers (3,949 for every level on the seed), clustered by Louvain and laid out by ForceAtlas2 per connected group, packed by subject (graphology, in the queue). Drawn nodes (those with a link, 2,404) `{ id, kind, label, labelMl?, subjectId?, community, papers, asAnswer, firstYear, byYear (counts aligned to years), x, y, size }`, edges `{ a, b, weight }` (node ids), `unlinked` (the 1,545 with no link: `{ id, kind, label, labelMl?, subjectId?, papers, asAnswer, firstYear }`, for search, the table and the explorer, not drawn), plus `communities` (`{ id, nodes, label, subjectId }`, three nodes or more, largest first), `subjects`, `years`. About 130 KB gzipped for the all-levels map. Node ids are stable: `c:<conceptId>` or `e:<entityId>`. Drawn by sigma on the admin's `/knowledge-graph` page (`API_PATHS.KNOWLEDGE_MAP`, `getKnowledgeMap` in `knowledgeApi.js`, query route `knowledge-map`), labels on a 2D layer so Malayalam is shaped. **`GET /analytics/patterns/graph` and the Analytics > Question bank tab are retired in the same release: API Phase 1 and admin Phase 2 deploy together, the API first.**
  - **Node (API Phase 3, **built** 2026-11-25; admin Phase 4):** `GET /analytics/knowledge/nodes/:id?examLevel&track` (the id URL-encoded; 120 a minute a session) → `{ id, scope, kind, label, labelMl, spellings, review, subjectId, subtopic { id, en, ml }, linked, community, papers, paperCount, asAnswer, firstYear, years, byYear, questions: [{ id, text, answer, role, paper { id, name, code, year, level } }] (newest first, at most 50), questionTotal, related: [{ type, score, questionId, partner { id, text, paper } }], confusedWith: [{ nodeId (null when not on this map), label, asAnswer, asDecoy }] (across every level), offeredWith: [{ nodeId, label, weight }] }`; 404 `This option is not on the map for this selection`. About 40 ms for the biggest node. Drawn by the concept explorer on React Flow (admin Phase 4, **built** 2026-11-25; `API_PATHS.KNOWLEDGE_NODE`, `getKnowledgeNode`), its few dozen cards arranged in the browser by dagre; a question card opens the Questions page's drawer through `?question=<id>`.
  - Concept coverage (API Phase 5) is a paid run behind a priced sample and the owner's yes. Copy stays evidence, never a prediction.
- **Superseded, not rebuilt (R6); kept as history.** **Knowledge graph, first version (decision [0083](qbank-api/doc/decisions/0083-knowledge-graph-view.md), roadmap [knowledge-graph-view.md](qbank-api/doc/roadmaps/knowledge-graph-view.md); Phases 0 to 2 built and committed 2026-11-25; replaced by the page above).** The engine, seen: one `graph_snapshots` document per level and track, built by the queue beside the pattern snapshots with its **layout computed in the API** (positions in the document), so no client runs physics and no graph library is added anywhere. Nodes are the things the papers ask about (spellings merged through concepts), sized by papers and coloured by the subject colour key; edges are per scope, weighted by papers together, floored at two and capped at twelve per node. Endpoint seam (Phase 1, **built**): `GET /analytics/patterns/graph?examLevel&track` (`analytics:view`, behind the flag) → `{ scope, builtAt, paperCount, questionCount, nodeCount, edgeCount, layoutMs, nodes: [{ id, kind, label, labelMl?, subjectId?, subtopicId?, papers, asAnswer, years, firstYear, byYear, x, y, r }], edges: [{ a, b, weight, answerPairs }], subjects: [{ subjectId, nodes }], years: [{ year, papers }] }`, or the empty shape with `builtAt: null` before a build; positions and `r` in a 0 to 1000 square; node ids are opaque, only meaningful inside one answer; `subjectId` null in `subjects` is unclassified. About 20 KB gzipped for the all-levels graph. Admin (Phase 2, **built**): the `Knowledge graph` tab on Analytics > Question bank, `API_PATHS.ANALYTICS_PATTERNS_GRAPH`, `getPatternsGraph`, query route `patterns-graph`; the admin's one showpiece, its motion stopping off screen and under reduced motion. Later, behind their gates: the learner's Topic map on a public `GET /papers/patterns/:level/graph` (Phase 3) and a static copy on the homepage's `/engine` Graph stage (Phase 4). Copy is evidence ("Offered in 25 of 64 papers, the answer 13 times"), never a prediction. Deploy the API first.

### Before building a feature that reads relations or patterns

1. Does it compute a similarity, or ask the API to? It must not; it reads what the queue materialised. If the stored answer is missing, the feature shows an empty state, never a live search.
2. Which tier is the reader in, and which tier is the data from? Staff of any organization read Tier A statistics (the snapshots; no learner surface in the rebuild); an organization also reads its own Tier C relations and overlay; nobody reads another organization's. Filter `scope.organizationId in [null, myOrg]` and go through the scoped loader.
3. Does the input to a statistic include a custom paper, a draft, or a Tier B or C question? It must not. Use the one shared corpus query builder, and add the case to `probe:question-intelligence`.
4. Are rejected relations filtered out, and is the review action behind `question:moderate`?
5. Is the surface behind the `question-intelligence` flag beside, never instead of, its permission?
6. Is the copy evidence, not prophecy, and free of model vocabulary? Where a list is shown, show its track record beside it, and qualify or hide a list with no lift (degree-level distractors).

## Subscription contract (0081)

**Status: complete apart from Phase 8 (2026-11-24): the API (model, enforcement, routes), the admin (the superadmin's Payments tab, Paid until column and Renewal filter; the customer's plan dates and banner), and the homepage's billing wording, verified on the prod-parity stack. Nothing is pushed. Deploy the API, then the admin, then the homepage. A payment processor (Phase 8) waits for the owner.** Roadmap [qbank-api/doc/roadmaps/organization-subscriptions.md](qbank-api/doc/roadmaps/organization-subscriptions.md), decision [0081](qbank-api/doc/decisions/0081-organization-subscriptions.md). Phases 1 to 3 are the API (model, enforcement, routes), 4 and 5 the admin (the superadmin's renewal screens, the customer's banner and history), 6 the homepage's Terms, Cancellation and FAQ wording, 7 the verification; Phase 8, a payment processor, waits for the owner.

- **What it is.** Every customer organization has a paid-through date. A pure function in the API works out, on every read, whether it is `trial`, `active`, `grace` (full access, a banner), `read_only` (reads, downloads and exports of existing work only) or `lapsed` (refused, like a paused organization). The lengths are one superadmin setting, `subscription-policy`: 7 grace days and 30 read-only days by default. The superadmin records a payment, a goodwill extension or a trial as a row in an append-only ledger; the date is recomputed from the rows that are not voided. A processor's webhook will later call the same function.
- **The one rule.** **The API decides, from the server's record, on every request.** No licence key, no expiry in the token, no frontend check that grants or refuses: a frontend shows the state it is told and hides only what the API would refuse.
- **No date, no expiry.** `paidThrough: null` never lapses: the System organization, Community, and every organization that exists when this ships. Nothing changes for anyone until a superadmin records a first entry. A manual pause (`status: disabled`) stays separate and wins.
- **Learners.** Nothing changes for a learner until the organization is `lapsed`; then its share links, institute page and Telegram posts behave exactly as a paused organization's do today (0034). `qbank-learner` and `qbank-writer` need no change: writers belong to the System organization, which never lapses.
- **Endpoint seam (built, Phase 3).** Superadmin, `organization:manage-licence`: `POST /organizations/:id/subscription/entries` `{ kind: payment | extension | trial, licence, billingPeriod?, periods?, days?, amountRupees?, reference?, receivedAt, note? }`, `POST /organizations/:id/subscription/entries/:entryId/void` `{ reason }`, `GET /organizations/:id/subscription`. The organization itself, `organization:read`: `GET /organizations/me/subscription` (state, dates, entries without `note` or `recordedBy`). `GET /organizations` gains `paidThrough` and `subscriptionState` per row, filterable by `state` and `expiringWithinDays`. A repeated `reference` from one source returns the existing entry with `duplicate: true`. Every organization response (`GET /organizations`, `/organizations/:id`, `/organizations/me`) carries `subscription: { state, expires, paidThrough, trialEndsAt, graceEndsAt, readOnlyEndsAt, billingPeriod }`; the banner reads that, not the ledger. The admin's handoff is `qbank-api/doc/handover/subscriptions-frontend-prompt.md`.
- **The 403 seam (built, Phase 2).** A refusal keeps `message` (user copy, rendered verbatim) and adds `reason: "subscription_read_only" | "subscription_lapsed"`. A manual pause sends no reason and its old message. Sign-in for a lapsed organization is a 401 with the lapsed message. Routes that stay open in read-only carry `@AllowWhenReadOnly()`: `POST /users/me/change-password`, `PATCH /users/me`, and the download claim and record routes under `/exam-papers/:id/downloads*` and `/papers/:id/downloads*`. The admin's `xior.js` reads `reason` to show the read-only explanation rather than "no access", and `useAuthGate.js` treats `subscription_lapsed` on `GET /users/me` like the paused message, ending the session.
- **Enum seam (built, Phases 1 and 2).** `subscriptionState` (`trial, active, grace, read_only, lapsed`), `billingPeriod` (`monthly, annual`) and `accessRefusalReason` (`subscription_read_only, subscription_lapsed`) on `/api/config`. The admin mirrors all three (`SUBSCRIPTION_STATE`, `BILLING_PERIOD` since Phase 4, `ACCESS_REFUSAL_REASON` since Phase 5); the learner and the writer keep them in `NOT_MIRRORED`. The entry kind and source stay internal until the admin renders them.
- **Permission seam.** None new: writes are `organization:manage-licence` (in no role's defaults), reads `organization:read`.
- **Copy seam.** API (built, Phase 2): `Your workspace is read-only because your plan has ended. Renew it to make changes again.`, `Your organization's plan has ended. Please contact us to renew it.`, the bot's `Your workspace is read-only because your plan has ended. Renew it to save templates again.`, and a quiz run's failure reason in Post history, `The organization was paused, or its plan ended, before the quiz finished.` Admin banner (Phase 5), per state: ends in N days, in grace, read-only. No em dashes.
- **Deploy order.** The API first: an older admin ignores the new fields and shows the API's `message` in a toast; a newer admin against an older API gets 404 on the subscription routes and hides the Subscription tab. Then the homepage's wording, once the admin is out.

### Before building a feature that writes

1. Is the route a write (`POST`, `PUT`, `PATCH`, `DELETE`)? Under `read_only` it is refused unless it carries `@AllowWhenReadOnly()`. Add the decorator only if a customer whose plan has ended must still be able to do it (sign out, change a password, download or export what already exists). Creating, editing, publishing, sharing and posting stay closed.
2. Does it run outside a request (a queue worker, a scheduled send)? The guard does not see it: check `OrganizationsService.isActive()` before each unit of work.
3. Does it read the state? Read it through `subscriptionState()` or the API's answer, never by comparing dates in a frontend.
4. Add the case to `probe:subscription-access`.

### Revenue (0082)

**Status: complete, 2026-11-24 (Phases 0 to 5): the figures (`src/common/revenue.ts`) and the three routes in the API; the admin's Revenue page, its renewals worklist with one-click Renew, every payment and the export (Phases 2 and 3); a price list that pre-fills a first payment (Phase 4); verified on the stack, the summary matching the pure function field by field (Phase 5). Nothing pushed.** Roadmap [qbank-api/doc/roadmaps/revenue-dashboard.md](qbank-api/doc/roadmaps/revenue-dashboard.md), decision [0082](qbank-api/doc/decisions/0082-revenue-dashboard.md).

- **What it is.** A superadmin Revenue page under MANAGE in the admin, over the 0081 ledger: collected this month and year, MRR, ARR, ARPA, the counts by state, renewals due in 7 and 30 days, at risk, new and lapsed this month, the mix by plan and period, every payment across customers, a CSV export. The per-organization Payments tab stays where it is; both open one Record payment dialog.
- **The one rule.** **The API works the figures out** (`src/common/revenue.ts`); the admin draws them and does no arithmetic, exactly as it already reads states and dates (0081).
- **Endpoint seam (built, Phase 1).** All `@Roles(superadmin)`. Amounts in rupees; a renewal row carries `dueInDays` and the organization's `lastPayment`. `revenueYear` (`fy`, `calendar`) is on `/api/config`. `GET /subscriptions/summary?year=fy|calendar` (the figures, plus the renewal and at-risk rows with each organization's last payment, for Renew); `GET /subscriptions/entries?from&to&organizationId&kind&includeVoided&page&limit`; `GET /subscriptions/entries/export?from&to` (CSV). A customer owner gets 403 from all three.
- **The year.** `fy` (April to March, the default) or `calendar`; the export follows it.
- **A manual payment needs an amount and a reference** (owner, 2026-11-24; 0082 R7 amended): `POST /organizations/:id/subscription/entries` with `kind: payment` refuses either missing with a 400, and the admin's form marks every field required but the note.
- **The price list (Phase 4).** `GET /app-settings/plan-prices` (anyone signed in) and `PUT` (`@Roles(superadmin)`): `{ data: { <licence>: { monthlyRupees, annualRupees } }, effective: { <licence>: { monthly, annual } } }`. A yearly price left unset is ten months; a monthly `null` is a plan priced by conversation. The admin fills a first payment from `effective` and does that one multiplication (price × periods); it is a hint, and the ledger keeps what was received. `qbank-homepage`'s `plans.js` is a second, static copy: **a change of price is made in both.**
- **Copy seam.** Collected and MRR are named apart on screen; "N payments have no amount" when some do. No em dashes.
- **Deploy order.** The API first, then the admin.

## PDF import contract (0088)

**Status: the POC is complete with the verdict go (2026-12-08, [decision 0088](qbank-api/doc/decisions/0088-pdf-question-import.md)), frozen at the tag `poc/pdf-question-import-2026-12-08` on the branch `poc/pdf-question-import` in `qbank-api`, `qbank-admin` and this root, never merged. The product track is being built on the branch `pdf-question-import` cut from the trunks, per [qbank-api/doc/roadmaps/pdf-question-import.md](qbank-api/doc/roadmaps/pdf-question-import.md) (the API phases) and [qbank-admin/docs/roadmaps/pdf-extractor-ui.md](qbank-admin/docs/roadmaps/pdf-extractor-ui.md) (the admin's boards and phases); Phases 0 to 2b are built on that branch (2026-12-08): the docs and the artboard the owner approved, the helpers and the probe, and the API's `PdfImportModule` whole (the upload, the reads, cancel, the four stages and the overview; start, the worker's reading on prompt v2, accept with the duplicate-number guard, reject, delete, restore, undo, the two reason enums, the file removal after 30 days); the admin's Phase 3 (the PDF extractor group with Overview and Runs, the import drawer, the upload dialog, Import from PDF, the seven enum mirrors) built 2026-12-08 and walked on the stack; its Phase 4 (Review and its papers-waiting table, Open the review in the drawer, and the import's review page: one card a question with the crop above the draft, every decision one question at a time, folding in place with Undo, Reject and Delete with a reason, Restore, Quick edit, the answer picked on the card, Skipped and Failed with Enter by hand) built the same day and walked on the stack as the superadmin and a vendor admin, 50 of 50, with one field added to the API's accept body (`optionLayout`); the API's Phase 5 (the deploy files in `qbank-deploy` on a branch of the same name: the import folder on a named volume, the admin's nginx cap to 5 MB, the keys documented and commented out, "Switch the PDF extractor on" with what the box needs first; three real papers read by Terra under the 400 MB heap cap, every question read, the process peaking at 647 MiB on a 40-page upload) built the same day; Phase 6, the pilot, remains; nothing of it is on a trunk yet.** The POC record and the owner's decisions P1 to P11 and U1 to U9 are in this root's [docs/roadmaps/pdf-question-import.md](docs/roadmaps/pdf-question-import.md). Where a seam below says "the POC", read the tag; the product track rebuilds it on the trunk and updates the seam here.

- **What it is.** The vendor's staff upload an annotated previous-year exam PDF (the answers highlighted green or yellow, the deleted questions marked red). The API reads the question numbers, the option labels, the English text and every mark from the text layer and the annotation geometry in code, cuts a picture of each question from the rendered page, and, once a person has seen a price and pressed Start, has GPT-6.1 Terra transcribe the Malayalam from each picture, one question a call. A reviewer reads every draft against its crop in the admin and accepts it as a draft question on the paper, or rejects it. Deleted, match-the-following and figure, table or diagram questions are never imported and are listed with their reason.
- **The three rules.** (1) **Geometry sets the answer; the model only transcribes.** The green mark's position gives `answerIndex`, the red mark the deletion, and the model's own reading of the highlight is a cross-check that flags a disagreement, never the answer. (2) **Paid work starts on a click after a price**: an upload is parsed, cropped and priced in the request and answers `priced`; `start` is the paid step. (3) **The feature runs on the owner's PC and the flag stays off on the server**: accepted questions reach production through the `data/dumb/` seed export (`questions.bulk.vN.json`, `exam-papers.bulk.vN.json`), never a direct write to the production database. The flag goes on for the server only when the VPS has been scaled and the measured memory and CPU fit it (the owner's call).
- **Data seam (built, product Phase 2a, 2026-12-08).** Two collections, both scoped by `organizationId` (System only): `pdf_imports` (the file, its `sha256`, `pageCount`, `status`, `layout`, `header { paperCode, printed, booklet }`, `presetId`, `model`, `promptVersion`, `estimate`, `spend { usd, promptTokens, completionTokens, calls }`, `counts { questions, pending, waiting, noModelNeeded, skipped, accepted, rejected, failed, flagged, deleted }` recounted per question, `stages` (always four: `parse`, `crop`, `read`, `review`, each `{ stage, state, startedAt, finishedAt, total, done, failed, figures, spend? }`, the state an `intelligenceStageState`), `paperFlags`, the lease, `examPaperId`, `createdBy`, `filesRemovedAt`) and `pdf_import_items` (one a question: `number`, `language`, `pages`, the crop path, `hints` from the text layer, `geometry { answerIndex, answerLetter, deleted, flags }`, `status`, `skipReason`, `draft`, `checks`, `promptUsed`, `usage`, `costUsd`, `questionId`, `reviewedBy/At`, `rejectReason`, `rejectNote`, `statusBeforeReview`, and the soft delete's `deletedAt`, `deletedBy`, `deleteReason`, `deleteNote`; unique on `importId` and `number`). Nothing is written to `Question` except through `QuestionsService.create` on accept, as the reviewer's own entry (`source.type: exam_paper`, `status: draft`), so the paper lifecycle and the bank rules apply unchanged.
- **Endpoint seam (built, Phases 2a and 2b, 2026-12-08).** All under `question:import` and the flag, the System organization only. **Phase 2a:** `POST /pdf-imports` (multipart `file`, `examPaperId` of a draft original paper, optional `presetId`; answers the import in `priced` with its `estimate`, `stages` and `report`), `GET /pdf-imports` (`status`, `page`, `limit`; each row carries what the admin's `RunsTable` needs: `paper { id, name, code, year }`, `layout`, `createdByName`, `model`, `stages`, `progress { decided, total }`, `spend`, `createdAt`, `startedAt`), `GET /pdf-imports/overview` (spend this month and last with `usd`, `calls` and `imports`; `questions { readByModel, fromTextLayer, skipped }`; `review { waiting, papers }`; `accepted.thisMonth`; `queue { enabled, intervalSeconds, lastTickAt, lastTickMs, importsReading, leased }`), `GET /pdf-imports/:id` (with `report { skipped: [{ number, reason }], flagged: [{ number, flags }] }`), `POST /pdf-imports/:id/cancel`, `GET /pdf-imports/:id/items` (`status`; `includeDeleted=true` for the admin's Show deleted), `GET /pdf-imports/:id/items/:number/crop` (a PNG, streamed; the admin fetches it with its token and shows the blob; 404 once the files were removed 30 days after the import closed). **Phase 2b:** `POST /pdf-imports/:id/start` (the paid click; 409 for a real preset without `OPENAI_API_KEY`, 409 a second time), `POST /pdf-imports/:id/items/:number/accept` (the draft plus the body's edits: `question`, `statements`, `options`, `answerIndex`, `medium`, each optional, and since the admin's Phase 4 `optionLayout`, how the options print, for the review card's layout toggle; a field with `$…$` becomes the editor's `mathInline` document, and the admin sends its quick edit back as plain strings with `$…$` through a port of the API's maths helper; **refuses a number the paper already holds**, 409 naming it, which the admin toasts as the API says it; from waiting, from the text layer or rejected), `POST /pdf-imports/:id/items/:number/reject` (`{ reason, note? }` from `pdfImportRejectReason`; from waiting, from the text layer or failed), `/delete` (`{ reason, note? }` from `pdfImportDeleteReason`; the house soft delete, the item keeps its status, leaves every count and list unless `includeDeleted`, and counts as decided; from waiting, from the text layer, failed or rejected), `/restore` (while the import is open) and `/undo` (a rejected or accepted item back to the status it had; an accepted one's draft question removed only while still a draft and untouched since the accept, else 409 and it stays). Every decision is 409 once the import is `done` or `cancelled`. The PDF and crops are removed 30 days after an import closes (`done` or `cancelled`); the rows stay. **There is no bulk accept**: the owner withdrew 0088's "Accept all unflagged" at the artboard's round 3 (2026-12-08); every question is reviewed one by one.
- **Enum seam (the API side built in Phases 2a and 2b, 2026-12-08; the mirrors come with the admin's Phase 3).** Seven four-export blocks on `/api/config`, to be mirrored in the admin (`PDF_IMPORT_STATUS`, `PDF_IMPORT_ITEM_STATUS`, `PDF_IMPORT_SKIP_REASON`, `PDF_IMPORT_LAYOUT`, `PDF_IMPORT_STAGE`, `PDF_IMPORT_REJECT_REASON`, `PDF_IMPORT_DELETE_REASON`, exact in `check:drift`) and listed as back office only in the writer's and the learner's drift manifests: `pdfImportStatus` (`priced`, `extracting`, `review`, `done`, `failed`, `cancelled`), `pdfImportItemStatus` (`pending`, `waiting`, `no_model_needed`, `skipped`, `accepted`, `rejected`, `failed`), `pdfImportSkipReason` (`deleted_by_commission`, `match_the_following`, `has_figure`, `has_table`, `has_diagram`), `pdfImportLayout` (`malayalam_only`, `bilingual_pages`, `english_only`, `mixed`; U9, decided at Phase 2a: yes, since the admin labels it) `pdfImportStage` (`parse`, `crop`, `read`, `review`; a stage's `state` reuses `intelligenceStageState`), `pdfImportRejectReason` (`needs_edit`, `needs_cross_check`, `provisional`, `withdrawn_for_now`, `other`) and `pdfImportDeleteReason` (`no_answer_marked`, `not_a_general_question`, `out_of_syllabus`, `other`). Mirrored in the admin's Phase 3 (2026-12-08): `check:drift` is green against a stack running this API. The writer's and the learner's drift manifests still list nothing for them and flag the seven until they do. Product Phase 2b adds two more four-export blocks on `/api/config`, mirrored the same way: `pdfImportDeleteReason` (`no_answer_marked`, `not_a_general_question`, `out_of_syllabus`, `other`) and `pdfImportRejectReason` (`needs_edit`, `needs_cross_check`, `provisional`, `withdrawn_for_now`, `other`).
- **Permission seam.** One new action on the `question` resource, `question:import` (the `admin` default and the superadmin; a reviewer by override), gating every `/pdf-imports/*` route; the service additionally requires the System organization. The admin gates the menu, the routes and the Exam Papers row action on it through `useHasAccess`.
- **Flag seam.** `pdf-question-import` (`apps: ['api', 'admin']`, `defaultValue: false`), beside the permission on every route (`@RequireFeature`) and on the admin's menu and routes. It never gates data: a flag that is off answers 404 and hides the menu; the permission decides who may act. **It stays off on the server** (P3).
- **Env seam (built in Phase 2a; documented in `qbank-api/CLAUDE.md`, `ARCHITECTURE.md` and `.env.example`, commented out).** `PDF_IMPORT_QUEUE_ENABLED` (default `true`), `PDF_IMPORT_QUEUE_INTERVAL_MS` (`5000`), `PDF_IMPORT_MODEL` (`terra`, the default; `luna`; `stand-in`, no model), `PDF_IMPORT_DIR` (`data/jobs/pdf-import`, made by the API's Dockerfile); the key is the existing `OPENAI_API_KEY`, and `start` refuses a real preset without it. The API container is checked with `NODE_OPTIONS=--max-old-space-size=400` on the local stack (377 MiB peak on a 40-page upload, 416 MiB while Terra read a paper). The preview is the cold price: OpenAI's prompt cache bills a prompt repeated within minutes at a twentieth, so the same crops read twice in a row cost about half. All optional; product Phase 5 (2026-12-08) documented them in `qbank-deploy/README.md` (the key table and "Switch the PDF extractor on", which says what the box needs before the flag goes on there) and `.env.example`, commented out, gave the import folder a named volume in both compose files (`qbank-pdf-import`; without it an api rebuild or deploy dropped every open import's pictures), and raised `qbank-admin/nginx.conf`'s `client_max_body_size` to 5m, the dialog's limit.
- **Copy seam (the admin, Phases 3 and 4, from the approved boards; both built 2026-12-08).** The menu is **PDF extractor**, a group like Intelligence with **Overview**, **Runs** and **Review** (the artboard's round 2, 2026-12-08); an import is drawn as a run of four stages, Parse, Crop, Read, Review, with the Intelligence pipeline's marks, which needs `stages` on the import and a `GET /pdf-imports/overview` route (product Phase 2a). The statuses: Priced, Reading, In review, Done, Failed, Stopped. An item: Being read, Waiting, From the text (no model needed), Skipped, Accepted, Rejected (held with a reason: Needs an edit, Needs a cross-check, Provisional, Withdrawn by the board for now), Deleted (the house soft delete with a reason: No answer marked, Not a general question, Out of syllabus; behind Show deleted, with Restore), Failed. The skip reasons: Deleted by the commission, Match the following, Has a figure, Has a table, Has a diagram. The layouts: Malayalam only; Bilingual, facing pages; English only; Mixed. A flag names what to do (No mark: pick the answer; Two options marked: pick one; The two pages disagree; Check the mark: model read B, the mark says C; Could not be read), and a note on why the model read a question stays grey in the card's footer. The review page's other words (Phase 4): the segments Waiting, Accepted, Rejected, Skipped, Failed; Show's Every question, Needs a look, Read by the model, From the text layer; Show deleted; a folded line's Accepted, Accepted with your edit, Rejected: reason, Deleted: reason, with Undo, Back to waiting or Restore; the card's Read by GPT-6.1 Terra, From the text, Prompt used, English version, Edited; Enter by hand; Open the review; Open the paper. No em dashes; `pnpm check:copy`.
- **Deploy order.** The API first, every phase (an older admin never sees the menu while the flag is off; a newer admin against an older API gets 404 on the routes and hides the menu behind the flag). The server deploy carries the code with the feature off; what reaches learners is the seed export, on the usual deploy.

### Before building a feature that touches an import

1. Does it read or write a draft question? Go through `QuestionsService.create` and the question lifecycle; never write `Question` from the import module another way, and never accept a number the paper already holds.
2. Does it call a model? Only from the worker, after `start`, under a price shown first; never from an upload or a read.
3. Does it show a figure the segmented control, a tile or a row already shows? Say it once.
4. Does it name a new enum value, flag or reason? Add it to the four-export block, `/api/config`, the admin's mirror and the two drift manifests in the same change.
5. Does it touch the server? It must work with the flag off, and nothing of it may run there until the owner switches the flag on.

## The "tagging" handoff workflow

The repos already hand work to each other through cross-repo notes. Formalize it — an agent working in one repo requests work from another by dropping a note the sibling repo's agent will pick up:

- **Backend → Frontend:** `qbank-api/doc/handover/<feature>-frontend-prompt.md` — "here's the new endpoint/enum/permission shape; build the UI." Prior art: [ai-tagging-dashboard-frontend-prompt.md](qbank-api/doc/handover/ai-tagging-dashboard-frontend-prompt.md). **Say which frontend it is for** — the three have different audiences, and a change on `/questions/*` or `/exam-papers/*` reaches both the admin and `qbank-writer`.
- **Frontend → Backend:** `<that repo>/docs/todos/<feature>-backend-gaps.md` — "the UI needs these fields/endpoints/permissions that the API doesn't provide yet." Prior art: [user-management-backend-gaps.md](qbank-admin/docs/todos/user-management-backend-gaps.md) (admin), [consumer-auth-backend-gaps.md](qbank-learner/docs/todos/consumer-auth-backend-gaps.md) and [quiz-module-backend-gaps.md](qbank-learner/docs/todos/quiz-module-backend-gaps.md) (client), [writer-portal-backend-gaps.md](qbank-writer/docs/todos/writer-portal-backend-gaps.md) (writer).

Each note should name: the endpoint(s), the DTO/enum/permission changes, and which of the four seams are affected. When you launch a workspace-root session that spans several repos, you can act on every side directly instead — but still record the seam changes so future single-repo sessions stay in sync.

---

## Known contract quirks (don't get caught by these)

- **Port is 5000, not 3000.** The code default is 3000, but [.env](qbank-api/.env) sets `PORT=5000` and the frontend targets 5000. Trust 5000. Swagger UI: `http://localhost:5000/api/docs`.
- **`/api/config` is public; `/api/config/permissions` is not.** The enum payload is anonymous-readable; the permission registry needs a token because it enumerates every capability the system has — the same reason Swagger is off in production. Neither is a settings-write surface.
- **Three different things are called "permissions." Don't mix them up.**
  - `GET /api/config/permissions` → the **static registry** (what exists, what each role grants by default).
  - `GET /api/users/me/permissions` → the signed-in user's **effective set**. **This is what gates the UI.**
  - `user.permissions` on `GET /users/me` and in the JWT → the raw **override layer** (bare grants, `!`-prefixed revokes). Empty for most users. Gating on it hides every action a writer or reviewer owns, because their access comes from role defaults. The frontend edits this field in the access editor and gates on nothing else.
- **Guard style on the backend is mostly `@RequirePermissions` now.** Users, Questions, AiTagging, ExamPapers, and Taxonomy routes use permission gates; paper status moves through `POST /exam-papers/:id/status` behind `EXAM_PAPER_PUBLISH`, and `PATCH` refuses `status` ([0040](qbank-api/doc/decisions/0040-paper-lifecycle-rules.md), see the Paper lifecycle contract above). The remaining unenforced registered permissions are for future modules (`REPORTS_EXPORT`, `AUDIT_LOG_READ`, `LEAD_*`). See [qbank-api/doc/07-future-work.md](qbank-api/doc/07-future-work.md).
- **`SETTINGS_MANAGE` is live again, on exactly one key.** `PUT` and `DELETE /api/app-settings/paper-defaults` carry it (decision [0037](qbank-api/doc/decisions/0037-organization-manager-and-owner-bindings.md), R9): that row gained an `organizationId`, and neither route can address an organization other than the caller's, so an organization admin saving it changes only their own workspace's papers. **`paper-export` and `export-limits` are still `@Roles(superadmin)` and must not be changed to match** — they carry no owner, so one row still backs every organization ([0036](qbank-api/doc/decisions/0036-global-app-settings-are-superadmin-only.md)). In the admin app that means Paper defaults gates on `anyPerm: ["settings:manage"]` while Paper exports and Download limits gate on `roles: ["superadmin"]`.
- **A cross-organization request is a 404, and a 403 means something else entirely.** Every scoped loader answers "not found" for another organization's document, on purpose, so an error cannot confirm which ids are real; a foreign id arriving inside a request **body** answers 400. That leaves 403 meaning "this account cannot do this at all" (the two global permission/role guards) or "its organization is out of service" (`OrganizationStatusGuard`). A frontend writing copy for a tenancy refusal is writing it for a 404. The full audit is [qbank-api/doc/09-tenancy-audit.md](qbank-api/doc/09-tenancy-audit.md), and `dist/scripts/check-organization-isolation.js` is the 103-probe script that keeps checking it (the 32 newest probes cover promotion, the product's one deliberate cross-organization read, and the rule that a tenant never mints a previous-year question; see the Question bank contract below).
- **Backend 403 messages are not all fit to show.** Most are written for a reader ("Your organization is not active at the moment…"), but both global guards throw `Insufficient permissions`, and the grant-cap refusal ends with a list of raw `resource:action` keys. The admin app's [xior interceptor](qbank-admin/src/services/configs/xior.js) rewrites those three cases to plain copy and passes the rest through; `qbank-learner` does **not** yet, and should when it next grows a surface that can be refused.
- **Auth is plaintext-by-default + `mustChangePassword`.** Passwords are stored plaintext until the user changes them; only `POST /api/users/me/change-password` hashes. The login response carries `mustChangePassword`; the JWT does not. Frontend must honor the first-login change-password flow.
- **Admin URLs use the Mongo `_id`** (the `id` virtual / ObjectId hex), e.g. `GET /api/users/:id` — not `shareId`/`registrationId`.
- **`?reviewScope` can't be combined with `status` / `verified` / `rejected`** on `GET /api/questions`. They filter the same Mongo fields, so the backend returns a **400** rather than letting one silently win. The same rule applies to `GET /api/questions/classification-stats`, which shares the filter shape. See [ADR 0020](qbank-api/doc/decisions/0020-reviewer-review-history-and-send-to-review.md).
- **A reviewer's history scope is server-forced.** `?reviewedBy` accepts an ObjectId or the `me` sentinel, but for anyone who isn't an admin the backend **overrides** it with the caller's own id whenever a reviewed slice is requested. The frontend sends `?reviewedBy=me` for legibility, not enforcement — don't read its absence as "show everything".
- **"Approved" is `quality.reviewedAt`, not `quality.isVerified`.** The seeder and the legacy backfill set `isVerified` in bulk across the imported corpus with no reviewer, so keying a reviewer-facing "Verified" view on it returns the whole archive. `reviewedAt` exists only where a human decided through the review flow. The two `quality` pairs are documented in [doc/03-data-model.md](qbank-api/doc/03-data-model.md).
- **`send-to-review` and `return-to-draft` are both real, and different.** Reject (`return-to-draft`) sends a question back to **the writer**; `send-to-review` sends it back to **the reviewer queue** (a writer resubmitting, or a reviewer undoing a decision). Don't consolidate them.
- **Edit-and-resubmit is two calls** — `PATCH /api/questions/:id` then `POST /api/questions/:id/send-to-review`. `update()` stays pure and there is no combined flag, so the frontend has to handle a save that lands with a failed resubmit.
- **A learner's token is not a weaker admin token.** It carries `paper:read` / `paper:download` and nothing else, so `/api/questions`, `/api/exam-papers/*` and `/api/users` are all closed to it. Anything the learner app needs is a route under `/api/papers`, added to `src/papers/` — never a permission bolted onto an admin route.
- **Staff list routes cap `limit` at 100, and the admin offers exactly that much** (7 November 2026). The admin's rows-per-page select is one app-wide, persisted choice of 10, 25, 50 or 100 on every table ([02-state-management.md](qbank-admin/docs/arch/02-state-management.md#rows-per-page-is-one-app-wide-choice)), matching the `limit` ceiling on `/questions`, `/questions/submissions`, `/exam-papers`, `/exam-papers/:id/downloads`, `/users`, `/organizations`, `/ai-tagging/jobs` and `/ai-tagging/runs` ([02-modules.md](qbank-api/doc/02-modules.md#list-page-size)). A larger option needs the API's cap raised first, and deployed first, or every list answers 400.
- **pnpm only** in every repo — never npm or yarn.

---

## Recent seam changes (Question Paper Editor live-data + identity)

The following four seams were added in the same cross-repo change and are now
shipped:

1. **Enum** — `paperExportMode` (`paper` | `both` | `key`) is exposed in
   `GET /api/config` and mirrored in the frontend as `PAPER_EXPORT_MODE`.
2. **Permission** — `exam-paper:download-audit` was added to the exam-paper
   group in `src/common/permissions.ts` and mirrored in the frontend registry. It
   gates the **Download history** section in the exam-paper detail drawer.
3. **Endpoints** — four new routes:
   - `POST /api/exam-papers/sample-questions` — shared sampling endpoint used by
     Paper Builder's generate flow and the editor's Auto Builder modal.
   - `POST /api/exam-papers/:id/downloads` — records a PDF export (trace code,
     filename, mode, bytes, page count, snapshots).
   - `GET /api/exam-papers/:id/downloads` — paginated download history.
   - `GET /api/exam-papers/downloads/lookup?traceId=...` — exact lookup by trace
     code; returns `{ data: null }` on a miss, not 404.
4. **Copy translations** — editor placeholders and labels:
   - `Untitled` / `TBA` for missing values.
   - `Customer code` label and hint for the trace watermark.
   - `Download history` section copy and lookup strings.

### A fifth, implicit seam: the editor settings blob

The same change replaced `settings`' free-form `z.record` with a typed
`ExamPaperEditorSettingsSchema`. That turned a shape the frontend previously
owned outright into a **cross-repo contract**, and it broke immediately: the
schema declared `instructions` as `{ text, language }` objects while the editor
has always stored plain strings, so every `PUT /:id/editor-document` 400'd until
the backend was corrected.

Two rules when touching that schema:

- **The frontend authors this shape.** Read what `EDITOR_OWNED_SETTING_KEYS` /
  `pickEditorSettings` actually send
  (`qbank-admin/src/pages/question-paper-editor/helpers/paperFields.js`)
  before typing a key. Leave a key untyped rather than guessing — `.passthrough()`
  tolerates unknown keys, never wrongly typed ones.
- **Enforcement is write-only.** `ZodSerializerInterceptor` is registered globally
  but only acts on handlers carrying `@ZodSerializerDto(...)`, which the
  exam-paper handlers do not. Responses are not validated against this schema;
  the risk lives entirely on the save path.

## Recent seam changes (Paper Builder export + licence notice)

Paper Builder gained row-level PDF downloads and a merged batch download, plus a
licence notice on every export. Seams touched:

1. **Enum** — none. `paperExportMode` already covered `paper|both|key`, and the
   batch reuses it per paper.
2. **Permission** — no new entry. `settings:manage` was already registered but
   **unenforced**; it now gates `PUT /api/app-settings/paper-export` and was
   added to `ROLE_DEFAULT_PERMISSIONS[admin]` (what it guards is what gets
   printed on a paper, which content-admins own). The frontend gates the
   Settings → Paper exports section on the same string, and gates Settings →
   Export limits on the `superadmin` role instead.
3. **Endpoints** — a new `AppSettings` module, two keys with **different write
   gates**:
   - `GET /api/app-settings/paper-export` — authenticated, **no permission
     gate**: everyone who can export a paper must be able to read what is printed
     on it. Returns `{ data: { licence, cover }, updatedAt? }`.
   - `PUT /api/app-settings/paper-export` — `settings:manage`. **Full replace,
     not a patch.**
   - Planned (2026-11-19): Phase 1 of
     [qbank-admin/docs/roadmaps/question-paper-editor-fixes-2026-11.md](qbank-admin/docs/roadmaps/question-paper-editor-fixes-2026-11.md)
     adds `textWatermarkOnByDefault` (boolean, default `true`) to `data`, the
     workspace-wide baseline for the text watermark. Because the PUT is a full
     replace, the admin's Paper exports form must send it on every save.
   - Since Phase 4a of that roadmap (2026-11-21) a paper's editor settings
     carry `watermark.isEnabled` only when someone switched it on that paper;
     otherwise it follows the owner's `paper-defaults`, then this switch.
     `duplicate` and `promote` drop it from the copy, and
     `GET /papers/:id/render-document` settles `paperDefaults.watermark.isEnabled`
     against this switch, so the learner app needs no change.
   - **Superseded by the [Watermark contract](#watermark-contract-0080)**
     (decision 0080, 2026-11-21): `textWatermarkOnByDefault` is removed and the
     System organization's Paper defaults are the one vendor place. Until its
     Phase 1 lands, the two notes above still describe the code.
   - `GET /api/app-settings/export-limits` — authenticated, ungated: the batch
     screen must know the ceiling before it can enforce it.
   - `PUT /api/app-settings/export-limits` — **`@Roles(superadmin)`**. The only
     route in the API gated by role rather than permission, deliberately: the
     limit protects every user's browser and the people exporting (admins) must
     not be able to raise it on themselves.
4. **Copy translations** — `Paper exports`, `Export limits`, `Licence line`,
   `Usage rules`, `Where it appears`, `Most papers in one download`, `Customer
   name`, and the batch modal's plain-language strings (`Download together`,
   `Select N papers or fewer to download them together`, `Not recorded`).

Three contract details worth carrying forward:

- **`{customer}` / `{traceCode}` / `{date}` are substituted by the frontend.** The
  backend stores the sentence with the placeholders literal — only the client
  knows who a download is for and which trace code that file carries.
- **Font sizes cross the seam in points.** The API stores and returns points; the
  frontend applies them directly to the PDF renderer. It must **not** route them
  through its 96→72 dpi `px()` helper, which is what originally rendered a
  configured `9` at 6.75pt.
- **No PDF work moved to the server.** Every byte is still rendered in the
  browser; the backend's only involvement is the licence text and the
  per-paper download log. A merged batch records **each paper** under its own
  trace code, after the file reaches the user. Since decision
  [0071](qbank-api/doc/decisions/0071-one-trace-code-per-paper-per-user.md) the
  code is the account's one code for that paper, and the record adds a download
  to that copy's row; the claim's `claimId`, sent back on the record, is what
  makes a replay idempotent and lets the client retry a failed record safely.

See [decision 0025](qbank-api/doc/decisions/0025-app-settings-store.md) for
why this is a new module rather than a field on `/api/config`.

## Recent seam changes (phone-friendly export edition)

Every download surface can now produce a second *edition* of the same paper on
narrow 420 × 747pt pages, for learners reading on a handset. The seam is small
and additive — the rendering stayed entirely in the browser.

1. **Enum — one new four-export block.** `paperExportProfileSchema` =
   `print | mobile` in [enums.ts](qbank-api/src/common/enums.ts), exposed
   as `paperExportProfiles` on `GET /api/config`, mirrored in the frontend's
   `src/lib/enums.js` as `PAPER_EXPORT_PROFILE`, and registered in
   `scripts/drift-manifest.mjs` so `pnpm check:drift` covers it.

   It is **orthogonal to `paperExportMode`**, not an extension of it: the mode is
   *what goes in the file* (paper / key / both), the profile is *what shape it
   comes out*. Conflating them would have turned three menu items into six.
2. **Permission** — none. Anyone who can export a paper can export either
   edition.
3. **Endpoint** — no new route. `POST /api/exam-papers/:id/downloads` gained an
   optional `profile` field, and the `ExamPaperDownload` schema an optional
   `profile` prop defaulting to `print`.

   **Optional is deliberate, on both sides.** This log is append-only, so rows
   written before the phone edition have nothing to backfill; and the file is
   already on the user's disk by the time the record is posted, so a client that
   forgets to send `profile` must get its row written, not a 400.
4. **Copy translations** — `Phone-friendly paper` (the row-menu and editor item),
   `Page size` with `A4 — for printing` / `Phone-friendly — narrow pages` (the
   batch modal), and `Phone-friendly` in Download History. "Profile", "export
   profile" and "mobile" are all avoided as jargon or ambiguous.

Two contract details worth carrying forward:

- **The profile is a download-time argument, never a saved paper field.** The
  same paper must export as both A4 and phone without the user flipping a
  setting. The frontend applies it as a pure `withExportProfile(paper, profile)`
  reshape at its single render gate; the result is render-only and never
  round-trips to `PUT /:id/editor-document`. The backend's editor-settings schema
  is `.passthrough()`, so nothing server-side would catch it if that rule were
  broken — the guards are all on the client
  ([09-known-limitations.md](qbank-admin/docs/arch/09-known-limitations.md)).
- **Still no PDF work on the server.** The phone edition is a different page size
  and layout computed in the browser, exactly like A4. The backend's only new
  knowledge is which edition a given trace code refers to.

## Recent seam changes (consumer client)

The Consumer Download MVP added a **second frontend** and the API surface behind it: a learner opens a paper link shared over Telegram, signs in with their mobile number and a one-time code, and downloads the paper as a PDF stamped with a trace code tied to their account. Plan and phase-by-phase record: [qbank-learner/docs/roadmaps/consumer-download-mvp.md](qbank-learner/docs/roadmaps/consumer-download-mvp.md).

**1. Enums — one new four-export block.** `keralaDistrictSchema` (14 values) in [enums.ts](qbank-api/src/common/enums.ts), exposed as `districts` on `GET /api/config`, mirrored in the client as `KERALA_DISTRICTS` + `KERALA_DISTRICT_OPTIONS`.

- **The order is part of the contract.** Districts are declared **north to south** — how the PSC itself lists them — not alphabetically. The client's drift checker marks both exports `ordered`, so re-sorting the sign-in picker fails the check even though the set still matches.
- `otpPurposeSchema` was added in the same work and is **deliberately absent** from `/api/config`: it is internal to the OTP module and no UI renders it. That is the rule-4 "internal-only" case, and it is recorded next to the schema.
- The admin renders no district and mirrors none, but a frontend that deliberately *skips* an enum still has to say so: `districts` is registered in the admin's `NOT_MIRRORED` with that reason. Until it was, `pnpm check:drift` in `qbank-admin` failed on an unlisted key — working exactly as intended, and the reason the "record the non-mirroring too" rule is in the seams table above.

**2. Permissions — a new consumer resource.** `paper:read` and `paper:download` were added to [permissions.ts](qbank-api/src/common/permissions.ts) and to `ROLE_DEFAULT_PERMISSIONS[user]`, **which was previously empty** — the `user` role existed but granted nothing.

- Kept separate from `exam-paper:*` on purpose. `paper:*` reaches only `src/papers/`, the consumer surface; a learner's token can no more read `/api/questions` than an anonymous visitor can.
- **The client mirrors nothing and gates on nothing.** Its auth store has an `effectivePermissions` slot but it is seeded empty and no screen reads it: with exactly two permissions, both implied by having an account, "signed in" *is* the gate. `RequireAuth` guards the two private routes; the paper page is public and gates only the download button. If the client ever needs a real permission check, it fetches `GET /users/me/permissions` — the sign-in response's `user.permissions` is the **override** layer and is empty for every learner.
- **The JWT gained `registrationId`.** The trace code is derived from it, and it was not in the payload before — the first verification run minted `CUS00000` for everybody. A token predating the change is **refused** at the download routes rather than falling back: a code identifying nobody is worse than no code, because two such accounts would mint into one namespace and could each record against the other.

**3. Endpoints — ten new routes, in two groups.**

| Route | Gate | Notes |
|---|---|---|
| `POST /api/auth/mobile/start` | `@Public()` | Returns `isRegistered` — branch on **this**, not on `register`'s copy. Sends a code **only for a known number** |
| `POST /api/auth/mobile/register` | `@Public()` | Holds the profile on the OTP challenge and sends the code; returns the same shape as `start`. **Creates no account** |
| `POST /api/auth/mobile/verify` | `@Public()` | Creates the account from the held profile when this was a sign-up, then calls `login()` verbatim — one token shape for staff and learners |
| `POST /api/auth/mobile/resend` | `@Public()` | |
| `GET /api/papers/published` | `@Public()` | Learner list. Fixes `examType` to `exam_paper` rather than inheriting the admin default |
| `GET /api/papers/:id` | `@Public()` | Summary for the shared link **before** sign-in. No questions, no answers |
| `GET /api/papers/:id/render-document` | `paper:read`, 20/min | The one content endpoint |
| `POST /api/papers/:id/downloads/claim` | `paper:download`, 60/hr | → `{ traceId, customerId, claimId }`. **The entitlement gate**. The learner's existing code for the paper since 0071 |
| `POST /api/papers/:id/downloads` | `paper:download` | Records the completed download on the copy's row; idempotent on the claim's `claimId` (0071) |
| `GET /api/papers/me/downloads` | `paper:download` | The learner's own history |

**4. Copy — and an inversion worth knowing.** On this seam the API writes learner-facing sentences itself (`"That code is incorrect."`, `"Please wait 48 seconds before asking for another code."`), and the client surfaces `message` **verbatim** rather than mapping per status code. Two different `429`s — the OTP cooldown and the throttler — are already distinguishable in plain language, so mapping them would only make the wording worse.

> **The one place that breaks:** a rejected request answers `{ message: "Validation failed", errors: [...] }`, so a `400` surfaces the developer headline instead of the field message. The client validates all five sign-in fields against the same rules first, so this is a bug-only path today. Widening the client's shared `parseError` to prefer `errors[]` was tried and reverted — it fixes the fields carrying custom messages and regresses the ones on Zod defaults, where a bad district emits a raw schema dump. **The fix belongs on the API.** Logged at [consumer-auth-backend-gaps.md](qbank-learner/docs/todos/consumer-auth-backend-gaps.md).

### Contract details that catch people out

- **Every not-allowed outcome on `/api/papers/*` is a `404`** — including a malformed id, which the admin path answers with `400 Invalid exam paper id`. A learner following a mangled link has hit a missing page, not made a bad request, and a shared link must not be usable to confirm that an unpublished paper exists.
- **The server mints the trace code; the browser only draws it.** The record route ignores any client-supplied `customerId` / `downloadedBy`, and the client's ported PDF engine deliberately has **no** `generateTraceId`. [Decision 0031](qbank-api/doc/decisions/0031-server-minted-trace-code.md).
- **One trace code per paper per account** ([decision 0071](qbank-api/doc/decisions/0071-one-trace-code-per-paper-per-user.md), 2026-11-14). The contract, for every client that downloads (admin row, editor, batch, Post to Telegram; learner save, Send to my Telegram, Mini App file):
  - Both claims (`POST /exam-papers/:id/downloads/claim`, `POST /papers/:id/downloads/claim`) answer the account's **existing** code for the paper when it has one, plus a fresh **`claimId`**. A new code comes only for a first download, or after the paper is reopened, edited and published again.
  - **Send `claimId` back on the record** (`POST /exam-papers/:id/downloads`, `POST /papers/:id/downloads`). It is what makes a retried record a no-op; without it (an older client) every record counts.
  - A row is a **copy**: download reads answer one row per code with `downloadCount` (downloads that contain the paper; an answer key on its own is not one), `modeCounts`, `profileCounts`, `lastDownloadedAt`, and for staff `traceIdAliases` (older codes of the same copy, which the lookup and the `q` search also match). Lists sort by the latest download.
  - The summary counts each download in the range, not each row, and adds `totals.copies`. The learner's `GET /papers/me/downloads` rows carry `lastDownloadedAt` and `downloadCount` (every content type).
  - Deploy the API first; both frontends tolerate an API without the new fields. No migration: the database is rebuilt on each major update.
- **`otpSent: false` is a normal answer, not a failure.** A new learner's journey is `start` (code sent) → `register` (`otpSent: false`, because the code from `start` is still live) → code step. The client keeps the `devCode` from `start` and renders the code step on `false`.
- **The mobile number goes in the request body on every mobile-auth call** — the per-number rate limit reads it from there, and normalises first, so `+91 98…` and `098…` cannot be alternated for two budgets.
- **`dateOfBirth` is `YYYY-MM-DD` in, full ISO out.** The request accepts what a native `<input type="date">` submits; the response returns `"1998-05-14T00:00:00.000Z"`.
- **Three throttlers now, guard-ordered.** `ThrottlerGuard` runs **before** `JwtAuthGuard`, so the per-user throttler is tracked by a SHA-256 of the bearer token rather than the user id — `req.user` does not exist yet. Both opt-in throttlers are skipped on every route that does not carry their decorator; without that, `phone` would have counted `POST /users` and `PATCH /users/me`.
- **`CLIENT_URL` must name both dev origins.** Setting it *replaces* the fallback list, so a value naming only `:5173` silently breaks the client. Unset, `main.ts` falls back to both.
- **The OTP env keys gate real risk, and the risk is now on both sides of the default.** `OTP_PROVIDER=console` returns the code in the response body — guarded on `NODE_ENV !== 'production'`, so a deployment that forgets `NODE_ENV` hands out sessions. But `console` is also the *code* default, so a server that never sets the key sends no SMS at all and **no learner can sign in**. Production runs `message_central` (Message Central VerifyNow) with `MESSAGE_CENTRAL_CUSTOMER_ID` and `MESSAGE_CENTRAL_KEY` (the account password, base64-encoded). Every provider validates its credentials in the sender's constructor, so a missing key fails the boot rather than the first learner's sign-in — `OtpModule` throwing stops staff login too, which is intended. [Decision 0030](qbank-api/doc/decisions/0030-otp-sender-abstraction.md).
- **One provider owns the code, and the client cannot tell.** `message_central` generates and checks the code itself (no DLT registration, which is why `msg91` is dormant), so its challenge rows carry a `providerRef` instead of a `codeHash` and `OTP_TTL_SECONDS` governs the lifetime — the vendor never reports its own, and the field that looked like it did was proven not to be. None of that reaches this seam: the four `/auth/mobile/*` request and response shapes are unchanged, `devCode` is simply absent, and a provider's verdict maps onto a closed set of reasons so it can never introduce a new user-facing string. [Decision 0033](qbank-api/doc/decisions/0033-delegated-otp-verification.md), which amends 0030.

### The PDF engine is a port, not a shared library

`qbank-learner/src/pdf/` is ~2,400 lines, ~1,800 copied verbatim from `qbank-admin/src/pages/question-paper-editor/`. **Nothing links the two copies.** The port was verified byte-for-byte against the admin across five paper/mode/profile combinations — identical page counts, page sizes and content streams — so "the same file an admin would produce" is a measured claim today, and an ageing one tomorrow. A change to the admin's exporter does **not** reach learners, and vice versa; a fix that matters to both has to be made twice, deliberately. The engine's quirks (a mutated module-level `PAGE_FORMATS.mobile`, point-vs-pixel sizing, pre-blended opacity, a font filename containing spaces) came across intact and are documented in [qbank-learner/ARCHITECTURE.md](qbank-learner/ARCHITECTURE.md#the-pdf-engine-srcpdf).

**The rich-text work doubled the list of twins**, and re-proved the claim at a stronger level: the same fixture rendered through both apps produces the **same drawing operators, in the same order, at the same coordinates, on every page** of every mode/profile combination. Nine files are now byte-identical apart from import depth and must be changed in both repos in the same change:

| Admin | Client |
|---|---|
| `question-paper-editor/components/pdf/` → `PdfQuestionBlock.jsx`, `PdfQuestionPage.jsx`, `PaperDocument.jsx`, `toPdfElements.jsx`, `questionMath.js` | `src/pdf/components/` |
| `question-paper-editor/helpers/` → `autoPagination.js`, `answerKeyLayout.js`, `watermarkPolicy.js` (decision 0080) | `src/pdf/helpers/` |
| `src/lib/questionAnswer.js`, `components/common/rich-text/helpers/{richTextUtils,mathRender}.js` | `src/pdf/helpers/` — all three sit **inside** `src/pdf/` in the client, because anything outside it is a route for a static import back into the 2.1 MB engine |
| `src/lib/fonts/catalog.js` | `src/pdf/fonts/catalog.js` |

Two further asymmetries to keep in mind: the client needs `mathjax-full`'s six CommonJS entrypoints in `optimizeDeps.include` or **`pnpm dev` cannot load MathJax at all** while the production build hides it completely; and the client's `toEditorQuestion` is a trimmed half of the admin's, so it had to be taught to read `answerIndex` — without which the whole port looks fine and prints a wrong answer key.

### Both frontends now have a real drift checker

`pnpm check:drift` exists in **both** frontends and is the same shape in each: a `scripts/drift-manifest.mjs` declaring what is compared, and `scripts/check-backend-drift.mjs` diffing it against a live `GET /api/config`. They are separate scripts against separate mirrors, and each repo runs its own.

The client's adds two checks the admin's does not have, because the client has two exposures the admin does not:

- **Order.** Entries can be marked `ordered`, so re-sorting `KERALA_DISTRICT_OPTIONS` alphabetically fails even though the set still matches. The admin has no list whose rendered sequence comes from the backend.
- **Label coverage.** Every hand-kept `*_LABELS` map must name every value of its enum, or a screen renders `undefined`. The admin keeps its labels in `options.js` and does not check them.

> **A Windows trap both scripts hit, now fixed in both.** They called `process.exit()` immediately after `fetch`, while undici still held the keep-alive socket — which trips a libuv assertion and reports `3221226505` instead of `0`. A *passing* check read as a failing one, which is precisely the value CI gates on. Both now set `process.exitCode` and return.

## Recent seam changes (rich-text question content)

Question content gained **bold, underline and inline math**, and the correct answer stopped being matched by text. It touched all three repos and, unusually, **added no enum and no permission**. Roadmap with per-phase measurements: [qbank-admin/docs/roadmaps/rich-text-questions.md](qbank-admin/docs/roadmaps/rich-text-questions.md); backend rationale: [decision 0032](qbank-api/doc/decisions/0032-rich-text-question-content.md).

1. **Enums — none.** The formatting vocabulary (bold, underline, math) is a document schema the editor owns, not a backend-validated value set, so nothing was added to `/api/config` and neither frontend's `check:drift` changed.
2. **Permissions — none.** Anyone who can write a question can format one.
3. **Endpoints — no new route; six existing field shapes widened.** `question`, `statements[]`, `options[]`, `explanation` and `hint` now accept **`string | object`** (a TipTap document), and `answerIndex` (0-3) was added. The change is entirely in the DTOs and the schema.
4. **Copy translations** — the editor's `Bold` · `Underline` · `Math`, the math tooltip (`Add a formula, for example x squared`) and its failure line (`That formula could not be read. Check it and try again.`). "Rich text", "LaTeX", "TipTap", "JSON" and "raster" are all banned from what a user sees.

### Contract details that catch people out

- **The dual shape is permanent, not a migration window.** A field stores a plain string when it has no formatting and a document only when it does; no legacy row is ever converted. All ~14,900 archived questions are still plain strings. **Every consumer on both sides must read either shape** — the frontends through `toPlainText`, the backend through `extractPlainText`.
- **`toPlainText` is a port of the backend's `extractPlainText`, and the two must stay character-identical.** The backend derives `questionPlain` and the correct answer's text from its copy, so a one-space difference silently breaks answer matching and moves every AI-tagging hash. [qbank-api/src/common/rich-text.ts](qbank-api/src/common/rich-text.ts) ↔ `<frontend>/…/rich-text/helpers/richTextUtils.js`. Change one, change all three, and re-run the parity check.
- **`answerIndex` is the identity; `answer` is a derived plain-text mirror.** The backend rewrites `answer` from `options[answerIndex]` on every save. `answer` is still *accepted* as a compatibility input (its text is matched back to an option) but never stored as authored. Two traps: an update sending `answer` **without** `answerIndex` drops the stored index first, deliberately, so reordered options cannot silently mark the wrong option correct; and an out-of-range index is re-resolved from the answer text rather than rejected, so a stale index can never make a legacy row unsaveable.
- **The `*Plain` mirrors are what search and AI tagging read.** `?q=` filters `questionPlain`, not `question` — MongoDB never matches a regex against an object, so a formatted question would drop out of search with no error. The backfill is therefore a **prerequisite, not cleanup**: a row without `questionPlain` is invisible to search.
- **The question hash is version 2.** Phase 3's bump moved every hash, so the AI-tagging queue must be drained before that version deploys or every exported-but-unimported job is stranded as stale. Later phases moved no hash (verified over all 14,868 rows).
- **A formula-only field extracts to its LaTeX source**, which is what stops it becoming an empty option to search, to the hash and to the derived answer. So `answer` for such a question is the source string.
- **Explanation and hint never reach the PDF**, so formatting in those two fields is screen-only by design.

### The react-pdf patches are part of the deployment contract

Inline math needs **two one-line patches**, and each frontend carries both against its own resolved versions — four patch files in all, with the changed line byte-identical across each pair:

| Package | What it fixes | Admin | Client |
|---|---|---|---|
| `@react-pdf/layout` | **Where the formula is drawn.** Adds `yOffset` to the attachment it builds, landing the formula's own baseline on the text baseline. Without it every fraction and subscript floats above its line by its own depth, up to 4.49pt at 12pt body text. | 4.6.1 | 4.7.0 |
| `@react-pdf/textkit` | **How much room the line reserves.** Subtracts that same shift from the line ascent. Without it the line still reserves the formula's full height and drops by exactly the depth, printing a question's first line up to 5.72pt below its own question number. | 6.3.0 | 6.4.0 |

Both failures are **silent, with no error**. Stock react-pdf cannot place inline math with depth at all, and neither line has landed upstream, so an upgrade is not a route.

Four things follow, and the first three have bitten already:

- **The repos resolve different transitive versions** despite both pinning `@react-pdf/renderer` 4.5.1. The patched blocks are identical in each pair, so a patch written for one repo transplants to the other by changing only its version key.
- **pnpm 10 declares them in `pnpm-workspace.yaml`, not `package.json`.** Each repo has a `pnpm-workspace.yaml` with `patchedDependencies` plus a `patches/` directory, and the lockfile records the same block.
- **Both `Dockerfile`s must copy those two into the install layer**, alongside `package.json` and `pnpm-lock.yaml`. They did not, and `pnpm install --frozen-lockfile` aborted with `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH` before fetching a single package — so **neither SPA image could be built at all** between the patch landing and 2026-08-18. Never relax that to `--no-frozen-lockfile` to get a green build: it would install the packages unpatched and ship silently misplaced math.
- **Verifying them takes two different measurements, because they move different things.** The layout patch is checked by reading a formula's image placement off the PDF's own transform matrix (its bottom edge must sit exactly `depthPt` below the baseline beside it); the textkit patch by reading a question number's baseline against the first body baseline on its line. Checking only one would miss a regression in the other.

## Recent seam changes (consolidated user-role model)

`writer` and `reviewer` became **primary** roles, and two hardcoded `admin` role
checks became permissions. Two repos: `qbank-api` and
`qbank-admin`; `qbank-learner` is untouched, because a learner
gates on being signed in rather than on a role. Roadmap:
[qbank-api/doc/roadmaps/user-role-consolidation.md](qbank-api/doc/roadmaps/user-role-consolidation.md);
rationale: [decision 0035](qbank-api/doc/decisions/0035-consolidated-user-role-model.md).

1. **Enums — `primaryRoles` gained `writer` and `reviewer`** (`/api/config`).
   `assignableRoles` is unchanged, so its **exact** drift check needs no work. A
   staff account takes its organization from its *primary* role, so as
   assignable-only roles those two had to ride on `primaryRole: "user"`, which is
   a learner: no organization, not staff, and therefore unable to create
   anything.
2. **Permissions — two new strings**, `question:moderate` (change anyone's
   question, reject your own, verify your own) and `question:review-audit` (see
   the whole team's review history). Both are in the `admin` and
   `organization_admin` defaults. **Neither needs frontend registry work**: the
   access editor derives its groups from the `resource:action` prefix and
   `question` is already a known resource. This is the seam-2 case that mirrors
   itself.
3. **Endpoints — no new route.** `GET /api/users` and `GET /api/users/stats` are
   now organization-scoped, every by-id user route 404s outside the caller's
   organization, and `POST /users` / `PATCH /users/:id/roles` return **400** for
   a learner primary role carrying a non-empty `assignedRoles`. The frontends
   needed no change for the scoping: existing callers simply receive a narrower
   list.
4. **Copy** — the access editor's "no longer available" branch now reads "This
   role is set up with the organization and cannot be changed here.", which is
   what it always meant.

### The one ordering rule that can break a build

**Ship the API first.** `PRIMARY_ROLE_OPTIONS` is checked in `subset` mode, which
discards values the backend has and the picker omits but fails on a value the
picker offers and the backend does not. So the API alone passes, and the
**frontend alone fails**. Note too that `pnpm check:drift` exits 0 when the API
is unreachable — use `--strict` or `CI=true`, or a green run proves nothing.

**Development databases need a reseed, not a patch** (D9). Existing writers are
`primaryRole: "user"` + `assignedRoles: ["writer"]` with no organization, and
after this change they are neither staff nor writers, and unsaveable.

## Recent seam changes (organization provisioning, plans and seats)

Organizations became a thing a superadmin can create, plan, seat and pause. Two
repos: `qbank-api` and `qbank-admin`. **`qbank-learner` is
untouched and is owed no handoff note** — a learner belongs to no organization
and the consumer surface is unchanged. Roadmap: phase 2 of
[qbank-admin/docs/roadmaps/multi-tenant-organization.md](qbank-admin/docs/roadmaps/multi-tenant-organization.md);
rationale: [decision 0034](qbank-api/doc/decisions/0034-multi-tenant-organizations.md).

1. **Enums — two mirrors moved out of `NOT_MIRRORED`.** `organizationLicenses`
   and `organizationStatus` had been on `/api/config` since phase 1 with a note
   in `scripts/drift-manifest.mjs` saying to mirror them "when the organization
   management page lands". It landed, so `ORGANIZATION_LICENSE` and
   `ORGANIZATION_STATUS` are now in `src/lib/enums.js` with **exact** drift
   checks and their `NOT_MIRRORED` entries deleted. No new backend values, so
   there is no ordering hazard this time.
2. **Permissions — no new strings.** The whole `organization:*` group was
   registered in phase 1 and reaches the access editor by itself. What changed is
   *which route uses which*, and one choice is worth carrying forward: **disable
   and delete are gated on `organization:delete`, not `organization:update`**,
   because `update` is an `organization_admin` default and a tenant must not be
   able to pause itself. The same reasoning gates the admin app's
   `/organizations` page on `organization:create` rather than `organization:read`.
3. **Endpoints — seven new, one widened.** `POST /organizations` (provisions the
   workspace, its one owner and its five default paper series in a call),
   `GET /organizations`, `GET /organizations/:id`, `PATCH /organizations/:id`,
   `POST /organizations/:id/disable`, `POST /organizations/:id/restore`,
   `DELETE /organizations/:id`. `GET /organizations/me` already existed and now
   also returns `seatsInUse` and `isSystem`. Widened: `GET /api/users` and
   `GET /api/users/stats` take a **`staffOnly`** flag, ignored whenever `role` is
   set.
4. **Copy** — plans are described by what they allow, never by the stored value:
   "You may sell the papers you create", not "commercial". Seats say what is left
   and how to free one ("Every seat is taken. Block or remove someone to free
   one."), never "seat quota exceeded". An organization is **paused**, not
   "disabled". Full table in `qbank-admin/src/pages/organizations/data/constants.js`.

### Two contract details that catch people out

**A cross-organization read is a 404, not a 403.** Every by-id organization and
user route answers "belongs to someone else" identically to "does not exist".
A 403 would confirm that an id names a real customer, turning the endpoint into
a directory of who buys the product. Frontends must not treat 404 here as a bug.

**A 403 on `GET /users/me` ends the session.** Every account may read its own
profile, so a 403 there is never an ordinary permission refusal: it is
`OrganizationStatusGuard` turning away a paused organization. That guard is what
makes pausing reach a browser tab that is already open — tokens last seven days,
carry no organization status, and there is no refresh flow or denylist. It caches
each organization's status for **30 seconds**, so a pause binds within half a
minute rather than within a week. The admin app clears the session and toasts on
that 403; any future client must do the same or it will sit on a dead session.

## Recent seam changes (the licence line names the organization)

**The first time tenancy reaches `qbank-learner`.** D21 said that repo needed no
change, and that held until the licence line stopped naming a person. All three repos.
Roadmap: phase 6 of
[qbank-admin/docs/roadmaps/multi-tenant-refinements.md](qbank-admin/docs/roadmaps/multi-tenant-refinements.md);
rationale: [decision 0037](qbank-api/doc/decisions/0037-organization-manager-and-owner-bindings.md), R8.

**The defect it closes: the same paper printed two different notices.** The admin exporter
read the **global** `paper-export.licence`; the learner app read the **per-organization**
notice the backend resolves. So a `community` workspace's mandatory attribution appeared on
the learner's copy and not on the back office's, which is the one place D24 says a licence
is machine-enforced.

1. **Enums** — none. Nothing to mirror, and `check:drift` is unaffected.
2. **Permissions** — none. The notice is read through routes that already existed.
3. **Endpoints — one widened, one gained a field.**
   `GET /exam-papers/:id/editor-document` now answers `{ data, licence, licensedTo }`, both
   resolved from **the paper's owning organization**. They are siblings of `data`, not
   fields inside it: they are still true when a paper has no editor document, and
   `data.settings` round-trips through the `PUT`, so a licence inside it would be a term a
   client could rewrite. `GET /papers/:id/render-document` gained `licensedTo` beside the
   `licence` it already carried.
4. **Copy** — `{customer}` now resolves to the organization's printed name
   (`branding.displayName`, else its registered name) and to nothing else. **The System
   organization is the exception to "its registered name": it prints as its public name,
   "QFoundry Studio" (`SYSTEM_ORGANIZATION_PUBLIC_NAME`), never the stored "System"**, so a
   tenant downloading a shared archive paper reads "Licensed to QFoundry Studio - not for
   resale" in both apps ([0057](qbank-api/doc/decisions/0057-provenance-is-visible-only-inside-the-owning-organization.md), D3). The per-paper and
   per-default "Prepared for" inputs are gone from both Watermark forms, and
   `traceWatermark.customerName` is gone from both `defaultPaper.js`. Two admin strings that
   still said "not for redistribution" now say **"not for resale"**, which is what D24
   settled: every licence may distribute, only resale varies.

### Three things to know before touching this

**`licenceLine.js` is byte-identical in both frontends and nothing enforces it.** A change
applied to one and not the other means the same paper prints differently depending on who
downloaded it, which is the exact bug this work closed. Both copies keep the dash character
class in `resolveLicenceLine` and both stay named in their repo's `check-copy.mjs`
allowlist: those dashes are a regex, not copy.

**`loadEditorState` is the single path every admin export goes through** — the editor, the
row downloads and the batch. That is what made one fix cover all three, and it is why the
licence hangs off the editor document rather than off a hook a caller chooses.

**A batch cover prints a licence only when the whole bundle agrees on one.** A batch can mix
a tenant's own papers with papers from the shared archive, which have different owners and
different terms. The cover speaks for everything behind it, so it now drops the block rather
than print the first paper's notice across somebody else's work; each paper in the body
still carries its own.

## Recent seam changes (a customer team is an owner and members)

The first customer asked for no roles and no permissions on their screens. Two repos:
`qbank-api` and `qbank-admin`; `qbank-learner` is untouched and is
owed no handoff note. Roadmap:
[qbank-admin/docs/roadmaps/first-client-simplification.md](qbank-admin/docs/roadmaps/first-client-simplification.md);
rationale: [decision 0039](qbank-api/doc/decisions/0039-tenant-member-role-and-hidden-access-editor.md).

1. **Enums — `primaryRoles` gained `member`.** A customer organization's one non-owner
   role: the owner's content permissions with none of the administrative ones. Mirrored in
   the admin's `src/pages/user-management/data/constants.js` (`ROLE_META`,
   `PRIMARY_ROLE_OPTIONS`, `ROLE_FILTER_OPTIONS`, `STAFF_PRIMARY_ROLES`). `assignableRoles`
   is unchanged: a member never carries extra roles.
2. **Permissions — no new strings.** `member` is one more entry in `roleDefaults`, which
   the access editor already derives. What changed is **who is shown the machinery**: the
   admin app gates the customer-facing simplifications on
   `useIsVendorWorkspace()` (`useMyOrganization().isSystemOrganization`), never on a role
   name or a permission. A customer owner still *holds* `user:manage-roles`; they are not
   shown an editor for it.
3. **Endpoints — no new route; three behaviours.** `POST /users` defaults a missing
   `roleProfiles.primaryRole` to `member` when the caller is in a customer organization
   (still a learner for the vendor). `PATCH /users/:id`, `DELETE /users/:id` and
   `POST /users/:id/reset-password` now carry the role ceiling, so a non-superadmin acting
   on the owner gets a 403, and `status: "blocked"` on your own account is a 403 with
   "Cannot block your own account". A paper may be assigned to a member.
4. **Copy** — a customer sees "person", "owner", "member", "blocked"; never "role",
   "permission" or "access". The vendor's screens are unchanged.

### The ordering rule, again

**Ship the API first**, for the same two reasons as the consolidated-role change: the
admin's `pnpm check:drift` checks `PRIMARY_ROLE_OPTIONS` in subset mode, so the API alone
passes and the frontend alone fails; and the admin's own `STAFF_PRIMARY_ROLES` gates
sign-in, so a member created before the admin change lands cannot sign in at all.

## Recent seam changes (client feedback round 2)

The vendor's second testing round. Owner repo `qbank-admin`; `qbank-api` changes in most
phases, `qbank-learner` in Phase 1 and `qbank-writer` in Phase 3. Roadmap:
[qbank-admin/docs/roadmaps/client-feedback-round-2.md](qbank-admin/docs/roadmaps/client-feedback-round-2.md);
rationale: [decision 0058](qbank-api/doc/decisions/0058-vendor-testing-round-2.md). Each
phase adds its seams here as it lands.

1. **Editor settings blob (Phase 1)** — a tenant's `paper-defaults` row never stores
   `traceWatermark` and every read overlays the System row's, so the render document a
   learner downloads always carries the vendor's trace setting. An editor-document save
   from anyone but a superadmin or a vendor `admin` keeps the stored trace setting. The
   default `watermark.text` and `subText` are empty, and an empty text prints
   `licensedTo` in both PDF engines (`withWatermarkText`, mirrored in the admin and the
   learner). Since the admin editor-fixes roadmap's Phase 1 (2026-11-19) the admin
   prints the **downloading** organization's name there instead (`watermarkName`); the
   learner still prints `licensedTo`. Decision 0080 keeps both and adds that an
   organization never inherits the vendor's text.
2. **Enums, permissions, endpoints (Phase 3)** — `assignableRoles` left `/api/config`,
   `user:manage-roles` left the registry, `PATCH /users/:id/roles` is gone (404), and
   `roleProfiles.assignedRoles` is no longer read, written or returned. The admin dropped
   its `ASSIGNABLE_ROLE_OPTIONS` mirror and drift check; the learner's and the writer's
   drift manifests dropped their `assignableRoles` "not mirrored" entries; the writer
   portal admits a primary-role `writer` only. **Ship the API first**: an old admin
   still compares `ASSIGNABLE_ROLE_OPTIONS` against a key the new API no longer
   publishes, but every check against the new API passes once all three repos are on
   this change.
3. **Endpoints (Phases 4 and 5)** — `PATCH /users/:id` follows the parent tier
   (`assertMayEditProfile`), and `PATCH /users/me` refuses staff other than a superadmin;
   the admin mirrors the rule in `utils/profileEditRights.js`. `POST /users/:id/reset-password`
   takes an optional `{ password }` and answers `{ mustChangePassword, temporaryPassword? }`;
   `POST /organizations` takes an optional `admin.password`. A typed password is final and
   is never echoed back, so every caller must treat a missing `temporaryPassword` as "you
   set it" rather than as a failure. The writer and learner apps call neither route.
4. **Endpoints and copy (Phase 7)** — two new reads, `GET /organizations/me/usage/history`
   and `GET /organizations/:id/usage/history` (`?months=` 1 to 12), with `apiPaths` and
   service functions in the admin. Their periods are the allowance periods, so the last
   one equals `/me/usage`. Copy: the admin's sidebar, Dashboard link and page title say
   **Workspace settings**, and its avatar menu and account modal say **Account settings**.
   (Since 2026-11-26 both are one **Settings** group with Account, Organization, Papers and
   Platform submenus: `qbank-admin/docs/roadmaps/settings-by-scope.md`.)

### The ordering rule, once more

**Ship the API first.** The admin's new screens call routes the old API lacks
(`/usage/history`, a reset body). An old admin against the new API still works, except
that its role editor would call the removed `PATCH /users/:id/roles` and get a 404, and
its `check:drift` expects `assignableRoles`. The learner and writer frontends tolerate
either order: the learner's change is render-only, and the writer only narrows who it
admits.

## Deployment — the infrastructure repo, and why the origin model flips

Deployment config lives in a **separate sibling repo, `qbank-deploy`** (next to the app repos, on **`main`**, not `master`). It holds the compose files, the deploy scripts, and the runbook. Details: [qbank-deploy/README.md](qbank-deploy/README.md) and [qbank-api/doc/08-deployment.md](qbank-api/doc/08-deployment.md). Commands to stand a torn-down server back up: [qbank-deploy/QUICKSTART.md](qbank-deploy/QUICKSTART.md). Plan and status: [qbank-admin/docs/roadmaps/deployment-pipeline.md](qbank-admin/docs/roadmaps/deployment-pipeline.md).

### Bootstrapping a database is one command, and it crosses the seam

A fresh database is populated by **`docker compose … --profile seed run --rm seed`**, the same profile and the same `scripts/bootstrap.mjs` in both `compose.local.yml` and `compose.prod.yml`. It does four things in an order that is load-bearing, and each one is owned by a different part of the system:

| # | What | Owned by |
|---|---|---|
| 1 | **System organization**, then the **superadmin**, at fixed `_id`s, written straight to MongoDB | `qbank-api/src/scripts/seed-superadmin.ts` |
| 2 | Wait for `GET /api/readyz` | the api container |
| 3 | **Taxonomy**, only when the database has none | `POST /api/taxonomy/seed` |
| 4 | 163 exam papers, 14,868 questions, each with its AI classification | `POST /api/seeder/import` |

Four things about it are worth carrying across the seam:

- **Step 4 now depends on step 3's revision, not only its existence** (API commit `36b2fd3`, 21 October 2026). The question seed carries classifications locked by a manifest to the bundled taxonomy `2026-10-21-review-4`, and the seeder refuses the whole import unless that is the active version. A fully emptied database passes, because step 3 seeds that revision. A database with an older taxonomy fails step 4 until it is re-run with `SEED_TAXONOMY_FORCE=1`. A re-run also replaces every question's classification, reviewed ones included. Since [0051](qbank-api/doc/decisions/0051-seed-manifest-v2-and-rehash.md) the lock also covers the paper file, and a seed-file edit is settled by re-hashing the manifest in the API repo (never on the server) before the image is built. The lock is a temporary MVP measure: see [local-seed-classification.md](qbank-api/doc/taxonomy/local-seed-classification.md).

- **The organization must exist before the superadmin.** Since [0034](qbank-api/doc/decisions/0034-multi-tenant-organizations.md)/[0035](qbank-api/doc/decisions/0035-consolidated-user-role-model.md) every staff role requires an `organizationId`, so the script writes the System organization first. It duplicates `OrganizationsService.seedSystemOrganization` deliberately (no Nest container on a bare Mongoose connection), which means **both copies must keep writing the same fields** — a divergence over `licenceNotice` already happened once.
- **Steps 3 and 4 are HTTP, but never leave the box.** They go to `api:5000` over the compose network. Nobody signs in or POSTs the seeder by hand any more, which was the previous procedure and was easy to aim at the wrong host.
- **Taxonomy is the one non-idempotent piece, and the guard lives in the deploy repo, not the API.** `POST /api/taxonomy/seed` mints a new `TaxonomyVersion` per call and activates it, so `bootstrap.mjs` reads `GET /api/taxonomy/versions` first and seeds only into an empty list (`SEED_TAXONOMY_FORCE=1` overrides). **That leaves every other caller carrying the trap** — Swagger, or a future admin-app button. A frontend that ever grows a "reseed taxonomy" action must not assume the endpoint is safe to call twice. Tracked in [qbank-api/doc/07-future-work.md](qbank-api/doc/07-future-work.md).

Production runs on MongoDB Atlas and has no `mongo` container, so `down -v` clears nothing and **nothing in the deploy repo deletes data**. Starting a fresh MVP round means emptying the database in Atlas by hand first.

### Four frontends, four origins

Each frontend is its own compose service, its own image, and its own Traefik router. The API container is routed by none of them and publishes no host port — the three app nginx tiers reach it over the internal network; the homepage never calls it.

| Repo | Service | Image | Host | Deploy |
|---|---|---|---|---|
| `qbank-homepage` | `homepage` | `ghcr.io/mroshan74/qbank-homepage` | `qfoundry.in` (`HOMEPAGE_HOST`; `www.` redirects to it) | push to **`main`** → `deploy.sh homepage <sha>` (probed at `/healthz`, it has no `/api`) |
| `qbank-admin` | `web` | `ghcr.io/mroshan74/qbank-admin` | `studio.qfoundry.in` (`ADMIN_HOST`) | push to `master` → `deploy.sh web <sha>` |
| `qbank-learner` | `learner` | `ghcr.io/mroshan74/qbank-learner` | `prep.qfoundry.in` (`LEARNER_HOST`) | push to **`main`** → `deploy.sh learner <sha>` |
| `qbank-writer` | `writer` | `ghcr.io/mroshan74/qbank-writer` | `writer.qfoundry.in` (`WRITER_HOST`) | push to **`main`** → `deploy.sh writer <sha>` |

> **Adding a tier touches every deploy once.** `deploy.sh` pulls the deploy repo and checks the server's `.env` against `.env.example`, which names three keys per tier (`WRITER_HOST`/`TAG`/`IMAGE`, `HOMEPAGE_HOST`/`TAG`/`IMAGE`). Until they are in the server's `.env`, **every** service's deploy stops at that check. Add them (and the DNS records) before the deploy repo's commit reaches the server: [qbank-deploy/QUICKSTART.md → Adding a frontend tier](qbank-deploy/QUICKSTART.md#adding-a-frontend-tier-to-a-running-server). `CLIENT_URL` lists the three app origins only; the homepage makes no API call.

**Two SPAs cannot both own `/` behind one origin** — that is why this is a second hostname rather than a path prefix. A prefix (`/app/`) would have needed a matching Vite `base`, a router `basename`, and a shift in every absolute asset path including `/fonts/…`. The rejected alternative is recorded in [qbank-learner/docs/todos/client-deployment-gaps.md](qbank-learner/docs/todos/client-deployment-gaps.md).

Consequences that cross the seam:

- **`ADMIN_HOST` was `APP_HOST`.** Renamed when one host name stopped describing the deployment. A server whose `.env` still has the old key stops on `deploy.sh`'s environment check — which runs *before anything is touched*, so it fails clean.
- **`CLIENT_URL` must name every origin.** It *replaces* the API's fallback list rather than extending it, so adding a frontend without updating it silently drops the others. This is the same trap as the dev-origin one below, at a different scale.
- **Traefik router and service names must be unique across the whole Docker provider** — the admin's are `archiver`, the learner's are `learner`.
- **The PDF fonts are the sharpest risk in the whole deployment, and now in both images.** Each app fetches its faces from `/fonts/` at render time — six files, one of them `Century Schoolbook Std Regular.otf`, spaces and all, requested `encodeURI`'d. **Both** [qbank-admin/nginx.conf](qbank-admin/nginx.conf) and [qbank-learner/nginx.conf](qbank-learner/nginx.conf) now carry the same `location ^~ /fonts/` block: it supplies the `font/otf` / `font/ttf` MIME types nginx's stock `mime.types` lacks, and `try_files $uri =404` so a missing face fails as a 404. Without that last line the request falls through to the SPA catch-all and a **missing font is served as `index.html` with a 200**, which fontkit then fails to parse several layers away from the cause. That was the admin's behaviour until 2026-08-18. A real 404 kills every Malayalam export and there is no CDN fallback, so **verify on the prod-parity stack, never on the dev server**, which serves these off Vite.
- **Filename casing is load-bearing.** The Mandaram regular ships as `MANDARAM.ttf` and its bold cut as `Mandaram-Bold.ttf`. The container filesystem is case-sensitive and the developer machines are not, so a catalog string that drifts from the file passes locally and 404s only in production. Both catalogs carry a comment saying so.

**The seam that matters here: dev is cross-origin, production is same-origin.**

| | `VITE_BACKEND_URL` | `baseURL` | Origin |
|---|---|---|---|
| dev ([.env.development](qbank-admin/.env.development)) | `http://localhost:5000` | `http://localhost:5000/api` | **cross-origin** — needs the API's CORS allowlist |
| production ([.env.production](qbank-admin/.env.production)) | *(empty)* | `/api` | **same-origin, relative** |

In production each SPA's nginx serves that SPA **and** proxies `/api/*` to the API container ([qbank-admin/nginx.conf](qbank-admin/nginx.conf), [qbank-learner/nginx.conf](qbank-learner/nginx.conf)). The API is not routed by Traefik and publishes no host port. Three consequences worth carrying in your head:

- **CORS does not apply in production.** Do not "fix" a production issue by widening `CLIENT_URL`. (It is env-driven now — a comma-separated list read in [main.ts](qbank-api/src/main.ts) — but the SPA never exercises it.)
- **One web image works in every environment**, because no backend hostname is baked into the bundle.
- **Anything you add under `/api/*` is reachable through the proxy automatically**; anything at another path prefix is not. If a new top-level route is ever added to the API outside the `/api` prefix, **both** `nginx.conf` files need a matching block in the same change.

**Build-time vs runtime env — a real trap:**

| Repo | When env is read | Implication |
|---|---|---|
| `qbank-admin` | **Build time.** Vite inlines `VITE_*` and `BUILD_VERSION` | A running container cannot be re-pointed; you must rebuild |
| `qbank-learner` | **Build time.** Same Vite mechanism, same `.env.production` shape (empty `VITE_BACKEND_URL` → relative `/api`) | Same. Note `.env.production` is tracked here on purpose — `.gitignore` negates it — because `vite build` and the Docker context both read it |
| `qbank-api` | **Runtime.** Ordinary `process.env` | Change `.env` on the server and restart |

**Health + version seams:** the API exposes public `GET /api/healthz` and `GET /api/readyz` (see [doc/02-modules.md](qbank-api/doc/02-modules.md)); each nginx tier exposes its own static `GET /healthz`, which deliberately does *not* depend on the API. CI stamps the build into the API as `BUILD_ID` (which lands in every issued token, retiring old sessions on deploy) and into each SPA as `__BUILD_VERSION__`. All use the same format, `YYMMDDHHMM-rc<short-sha>`. The admin renders it in its sidebar footer; **the client has no surface for it yet**, so its stamped value is currently write-only.

## Run the full stack

**For development** (hot reload — one terminal per app; run whichever frontends you need):

```bash
# terminal 1 — backend on :5000
cd qbank-api && pnpm install && pnpm run start:dev

# terminal 2 — staff frontend on :5173
cd qbank-admin && pnpm install && pnpm run dev

# terminal 3 — learner frontend on :3000 (strictPort — fails loudly if taken)
cd qbank-learner && pnpm install && pnpm run dev

# terminal 4 — writer frontend on :5180 (strictPort; Vite proxies /api, so no
# CLIENT_URL entry). From Phase 1 of qbank-writer/docs/roadmaps/writer-portal.md.
cd qbank-writer && pnpm install && pnpm run dev
```

Both dev origins must be named in the API's `CLIENT_URL`, or unset it and take the fallback (`http://localhost:5173,http://localhost:3000`). Setting it **replaces** that list.

**To see or demo the apps as they actually run in production** (each single-origin behind real nginx, its own throwaway MongoDB — no hot reload):

```bash
cd qbank-deploy
docker compose -f compose.local.yml up -d --build
docker compose -f compose.local.yml --profile seed run --rm seed   # safe to re-run
# → http://localhost:8080  (admin)
# → http://localhost:8081  (learner)
# → http://localhost:8082  (writer)
```

The seed step runs `scripts/bootstrap.mjs` inside the api image and covers the System organization, the superadmin, the taxonomy and the whole paper corpus. It is idempotent, so re-running it is how you pick up a correction to the seed data, not a first-run-only step. The **server uses the identical profile** against `compose.prod.yml`, so this rehearses the real thing rather than a local approximation.

Use this when a change involves the `/api` proxy, the containers, or anything a dev run cannot reproduce. It now serves **both** frontends, against the same api container — mirroring production, where the only difference is Traefik and TLS in front.

> **Two things are exercised here and nowhere else.** A dev run proves neither, so a change to either must be checked on this stack before it ships: each SPA's single-origin `/api` proxy (dev is cross-origin to `:5000`), and the learner app's PDF fonts, served from `/fonts/` including the space-containing `Century Schoolbook Std Regular.otf`. For the fonts, download a paper and watch the network tab for all four requests returning 200.

Registered backend resources today: `user`, `question`, `exam-paper`, `paper-series`, `paper`, `taxonomy`, `ai-tagging`, `analytics`, `reports`, `settings`, `audit-log`, `seeder`. **`paper` is the consumer resource** (`paper:read`, `paper:download`, served by `src/papers/`) and is the `user` role's default set; `exam-paper:*` is the back office. Never conflate the two.
