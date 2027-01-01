# Batches for institutes: the order of work

> **Status: roadmap 1 (Hub) complete, merged into the trunks 2027-01-01. Now: roadmap 2 (Academy
> look), its API built 2027-01-01; next its Phase 2, Studio and the learner app.** The branch stays
> for the roadmaps after it.
>
> **One roadmap at a time, in this order, and one phase at a time inside it.** Do the phase asked
> for, tick its boxes, commit, rebuild the batches stack, say what to look at, and stop.

An institute runs its students through QFoundry: batches, fees, tests, materials, its own Telegram
group, and later its own bot. It is eight pieces of work, each with its own roadmap, so each can be
settled again, built, looked at and finished before the next one starts.

| # | Roadmap | What it gives | Needs | Status |
|---|---|---|---|---|
| 1 | [Hub tab](../../qbank-learner/docs/roadmaps/hub-tab.md) | The learner app's fifth tab: everything that is the learner's own in one place | nothing | Complete, merged 2027-01-01 |
| 2 | [Academy look](../../qbank-api/doc/roadmaps/academy-look.md) | One logo, background, line and contact for an institute, the same wherever a student meets it | nothing | Phase 1, the API, built 2027-01-01; next Phase 2, Studio and the learner app |
| 3 | [Batches and students](../../qbank-api/doc/roadmaps/batches-and-students.md) | Batches, invite links, joining, importing a list, the learner's batch page | 1, 2 | Waiting |
| 4 | [Batch fees](../../qbank-api/doc/roadmaps/batch-fees.md) | Pay first, or join and then pay; proofs checked by hand; receipts | 3 | Waiting |
| 5 | [Batch tests](../../qbank-api/doc/roadmaps/batch-tests.md) | Tests given to batches, opening hours, held results, ranks, test series | 3 | Waiting |
| 6 | [Batch materials and announcements](../../qbank-api/doc/roadmaps/batch-materials-and-announcements.md) | PDFs, links, notes and messages for a batch | 3 | Waiting |
| 7 | [Batch Telegram](../../qbank-api/doc/roadmaps/batch-telegram.md) | A private group or channel a batch, entry for its students only, reminders | 3, and 5 for test reminders | Waiting |
| 8 | [The institute's own bot](../../qbank-api/doc/roadmaps/institute-own-bot.md) | The whole learner app in the institute's own bot, led by the institute | 2, 3 | Waiting |

Fees come before tests because Pay first decides who gets into a batch at all. Both need only
roadmap 3, so the two can change places.

## How every roadmap runs

1. **Refine.** Open with a short brief: what, why, what breaks, what it costs. Put the open questions
   to the owner in the picker, the recommended answer first. The boards below are the starting point,
   not the final word.
2. **Artboard.** Draw that roadmap's screens again from the apps' own parts, with the answers in them.
   Learner screens go on the learner app's canvas in Day and Night; Studio screens on the batches
   canvas in Light and Black. **Stop until the owner confirms.** No app code before that.
3. **Build** on the branch `institute-batches-2027-01`, the docs in the same change. A large change is
   explained in full first and built in one phase.
4. **Check.** Every check and probe of the repos touched, then rebuild the batches stack and hand the
   owner a short list of what to look at.
5. **Commit** with a clear message when the phase is done. Nothing is pushed: a push deploys.
6. **Next** phase, or the next roadmap's Refine. A finished roadmap is merged into the trunks on the
   owner's word.

Each phase ends with a handover prompt in [handover/](handover/).

## The boards

- **Batches for institutes**, 64 boards, private: https://claude.ai/artifact/UmYMdkCCE7FgruZxfn62S5. Read its Workflow page first.
- **The learner app**: https://claude.ai/artifact/DVw6HLmY36kDmJ4h31Yyjb#page-batches-hub, the page
  "Hub, batches and own bot".
- Both are drawn from `scratchpads/batch-boards/` here, which git ignores.

## The stack for this work

The main stack (8080 to 8083) holds the PDF import review. **Nothing here builds on it, writes to it
or restarts it.** The batches stack is a copy beside it, with its own containers, database, images and
files, run by `qbank-deploy/scripts/batches.sh`:

| | |
|---|---|
| Studio | http://localhost:8090 |
| Learner app | http://localhost:8091 |
| Writer, homepage | http://localhost:8092, http://localhost:8093 |
| Database | mongodb://localhost:27028 |
| Rebuild | `cd qbank-deploy && ./scripts/batches.sh up -d --build` |
| A learner's sign-in code | `./scripts/batches.sh code` |

The accounts and passwords are the main stack's as they were when it was copied (2027-01-01). It has
no OpenAI key, no bot, no SMS and no file bucket, so it spends nothing and messages nobody; pictures
kept in the bucket do not show. **While the repos are on this branch, do not rebuild the main stack:**
it builds whatever is checked out. Switch the repos to their trunks first.

Probes and `check:isolation` write test data, so they run on a database of their own, never on either
stack's.

## Decisions that hold for all eight (the owner, 2027-01-01)

1. Batches, products and examinations stay separate. A batch joins students to tests; one paper can be
   given to many batches.
2. The screens are the apps' own, as built. No new design system, and nothing that gets in a learner's
   way: no popup, no banner, no tab for batches.
3. A switch for each organization turns batches on. Off to begin with.
4. The academy's look is set once and is the same everywhere, and it always says "On QFoundry".
5. Two academies never see each other, and neither sees a student's work elsewhere.
6. Any number of teachers can be named. Managing a batch takes an account and a staff seat.
7. Everything a learner does counts in their one QFoundry account, wherever they did it.

## Left out

Online payment, tax invoices, matching a bank statement, products and subscriptions, video hosting,
attendance, timetables, chat in the app, messages by SMS or WhatsApp, and the institute's own website.

## Risks that run through

- **Load.** 500 students opening one test at once on a small server. Measured in roadmap 5.
- **Under 18s.** Consent for a minor's details under the DPDP Act. Settled in roadmap 3's Refine.
- **Answers leaking early.** A held result must stay on the server. Roadmap 5.
- **Telegram's limits** on messages, groups and bots. Roadmaps 7 and 8.
