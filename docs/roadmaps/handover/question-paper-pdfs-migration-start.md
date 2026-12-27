Start the migration of question paper PDFs to the server, for the admin app and the learner app, using the Typst POC.

Today each reader's browser or phone makes the PDF with react-pdf. The POC proved the API can make it with Typst, and I gave the verdict "go" on 2026-12-18. This session writes the migration roadmap and does its Phase 0 only. No product code yet.

READ FIRST
- qbank-admin/docs/roadmaps/question-paper-typst-poc.md: the verdict V1, every decision (Q1 to Q11, G1 to G4), the findings F1 to F24, and "What the migration takes" under Phase 5.
- The report: https://claude.ai/artifact/FJBeQ2n2wp5dGDUxjHKwPv
- The CLAUDE.md of the root, qbank-api, qbank-admin and qbank-learner, and the Paper lifecycle and Watermark contracts in INTEGRATION.md.

THE POC'S CODE
It is at the tag poc/question-paper-typst-r2-2026-12-18 in qbank-api, qbank-admin and qbank-learner. Read it with `git show <tag>:<path>`. Never merge that branch, commit to it or check it out over other work. Bring files over one at a time, reviewed as product code.
- qbank-api: src/paper-files/ (start with its README.md), the changes to src/papers/papers.service.ts and src/exam-papers/exam-papers.service.ts, and src/scripts/probe-paper-files.ts (44 checks).
- qbank-admin: helpers/exportPaperPdf.js and hooks/usePaperEditor.js under src/pages/question-paper-editor/, and getExamPaperFile in src/services/apis/examPapersApi.js. Its bench is in poc/paper-typst/ (walk.mjs presses the buttons, sweep.mjs draws every published original, load.mjs is the load test).
- qbank-learner: src/pages/paper/hooks/usePaperDownload.js, and getPaperFile in src/services/apis/papersApi.js.

SETTLED, do not reopen
- The server draws with Typst, in a child process (a worker thread crashed Node).
- No R2. Recent clean files stay in a 500 MB folder on the server's disk, the least recently used dropped first. Each file is named by a hash of what it prints.
- Each of the five downloads is its own stored file. The clean file never leaves the server.
- The trace code is stamped for each reader, and the download is recorded as the file is sent.
- A blank watermark prints the paper owner's name on every copy.
- A correction shows on the next download, within five minutes.

WHAT THE ROADMAP MUST COVER, one phase at a time
1. Measure the real server (2 cores, 2 GB) before building, and settle whether it needs 4 GB. Write a script and its instructions for me to run. Do not connect to the server yourself.
2. The API: the module, the two download routes, a feature flag for switching over and back, a decision record, the probe. In qbank-deploy, a volume for the folder and the two optional settings.
3. The learner app: its Download buttons. The PDF engine and its fonts leave the app only once the new way has proved itself.
4. Telegram: the server sends the file straight to a learner's chat, to "This device" inside Telegram, and to a channel post. The POC never tested Telegram. Test it on the development bot before anything is switched over.
5. The admin app: the paper lists, batch export joined on the server, the read-only editor's Download.
6. The editor's Preview and a draft's copy. This is the largest piece, because it prints what is on screen before it is saved.
7. Retire react-pdf for papers in both apps once nothing uses it, with its fonts, nginx rules and docs.
Every phase needs exit criteria, the probe and the walk on the local stack, a file opened in Acrobat at least once, and a way to switch back.

PUT TO ME IN THE PICKER, your recommendation first
- Make a paper when it is published? (The POC suggests the phone edition and the paper with its key.)
- Where is the editor's Preview made? (The POC suggests the browser, with the Typst engine the learning notes already use.)
- Do the learner app and the admin switch together, or the learner first?
- Two faults are live today: 279 questions on 123 published papers misprint powers, roots and fractions (F4), and a download can fail to be recorded when an account's share ID has changed (F16). Fix them now in today's code, or wait for the migration?
- Anything else you find that is mine to decide.

HOW TO WORK
- Check that every repo is on its trunk (master in qbank-api and qbank-admin, main elsewhere) and clean. Then cut one branch, question-paper-pdfs-2026-12, in each repo the work touches.
- Suggested home for the roadmap: qbank-api/doc/roadmaps/question-paper-pdfs-on-the-server.md, since most of the work is there. Index it, point to it from the root CLAUDE.md, and say in the other repos' docs what changes for them.
- Decision record: 0094 is promised to the syllabus gaps stage, so take the next free number after it.
- Open with a short brief, ask me the questions, write the roadmap, then stop and wait for my yes. After that, one phase at a time: do it, tick its boxes, update its docs, report, stop.
- Commit only on my word, naming the files. Never push. Deploy order is the API first, then the apps.

CAUTIONS
- The local stack sends real SMS: never call /auth/mobile/* from a script.
- The stack's API holds the OpenAI key: start no run that spends.
- Its Telegram bot is the development one, but it posts for real: ask me before any post or message.
- Never write to the stack's database from a script. A copy for tests is in the stopped container qpe-poc-mongo (port 27029), and scratchpads/qpe-typst-poc/run-api.sh starts a branch API over it on port 5055 with the paid and sending keys blanked.
- Never print .env or .env.local, and never open scratchpads/creds-prod.txt.
