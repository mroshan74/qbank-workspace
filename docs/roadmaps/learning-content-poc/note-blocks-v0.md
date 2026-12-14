# `note-blocks` v0: the draft schema for the learning content POC

Part of [../learning-content-poc.md](../learning-content-poc.md) (decision P2). A draft for the POC only: POC 2 turns it into a zod schema in `qbank-api/scripts/poc-notes/` and exports it as the JSON Schema the model answers in; POC 6 records what had to change.

## Rules

- **Malayalam first, English on demand** (D6). `Text = { ml: Rich, en?: Rich }`. The model drafts `ml` only; `en` is filled by a separate translate step when someone asks for the English edition, over the reviewed Malayalam, so figures, questions and pictures carry over unchanged. The renderer shows the edition asked for; an empty `en` offers Make English.
- **Inline text is the admin's TipTap JSON subset**: paragraphs, bold, and `mathInline` (LaTeX, with `\ce{}` from KaTeX `mhchem` for chemistry). The model writes a plain string with `**bold**` and `$…$`; the script converts it, as the PDF importer does for maths (its P5).
- **Figures come from data, not the model** (P3). `pyq` holds question ids only; the renderer reads the question, its paper code and year from the bank. Unit and topic counts are computed. `answerKey` is computed from `pyq` and `practice`.
- **Every block keeps the model's draft** in `original` once a person edits it, and a review mark (`ok | edited | wrong`), so POC 4 can count Q1 and Q2.
- **Since D7 to D11 (2026-12-13):** no `practice` block (D10); a picture request is Commons only, an illustration is made on demand with a reviewer's description (D7); a diagram also carries `imagePrompt` and its AI image `asset` (D8), its facts kept in `caption` and `alt`; credits are listed at the end of the note (D11).
- **Pictures are requests until POC 2 resolves them.** The model asks for a Commons subject or an illustration; the pictures script fills `asset`.

## Shape

```ts
type Note = {
  version: 'note-blocks/v0';
  kind: 'revision' | 'concept' | 'current_affairs';
  title: Text;
  glossary?: GlossaryBlock;            // "Word help", before the first unit
  units: Unit[];                        // a concept note has one unit with one topic
  cards?: CaCard[];                     // current affairs only (no units)
  generation: { model: string; promptVersion: string; inputHash: string; costUsd: number; at: string };
};

type Unit = {
  title: Text;
  syllabusLine?: Text;                  // the syllabus words for the unit
  taxonomy: { subjectId: string; topicId: string; subtopicIds: string[] };
  stats: { questions: number; papers: number; years: number[] };   // computed, never written by the model
  topics: Topic[];
  answerKey?: AnswerKeyBlock;           // computed
};

type Topic = {
  title: Text;
  conceptIds: string[];                 // the concepts the topic was gathered from
  blocks: Block[];
};

type Block = { id: string; review?: { mark: 'ok' | 'edited' | 'wrong'; note?: string }; original?: unknown } & (
  | { type: 'simpleWords'; heading?: Text; body: Text[] }                       // the analogy box
  | { type: 'keyFacts' | 'remember'; items: { term?: Text; text: Text }[] }
  | { type: 'table'; caption: Text; columns: Text[]; rows: Text[][] }          // stacks into cards on a phone
  | { type: 'diagram'; caption: Text; template: DiagramTemplate; data: unknown; alt: Text }
  | { type: 'figure'; caption: Text; request: PictureRequest; asset?: Asset }
  | { type: 'story'; title: Text; body: Text[]; figure?: { request: PictureRequest; asset?: Asset } }
  | { type: 'recent'; date: string; body: Text[]; sources: { title: string; url: string }[] }   // web search, sources required
  | { type: 'pyq'; heading: Text; questionIds: string[] }                      // bank ids only
);

type DiagramTemplate = 'comparisonCards' | 'processSteps' | 'scaleBar' | 'rankedBars' | 'freeSvg';
// comparisonCards: { cards: { title: Text; points: Text[]; tone: 1..6 }[] }
// processSteps:    { steps: { label: Text; detail?: Text }[]; result?: Text }
// scaleBar:        { min: number; max: number; zones: { from; to; label: Text }[]; markers: { at: number; label: Text }[] }
// rankedBars:      { bars: { label: string; value: number }[]; divider?: { after: string; label: Text } }
// freeSvg:         { svg: string }   // sanitised; tried on one topic only (P4)

type PictureRequest =
  | { source: 'commons'; subject: string; wikidataHint?: string }             // a real person, place or event
  | { source: 'illustration'; prompt: string };                              // symbolic only, never a person or event

type Asset = {
  file: string;                         // under work/poc-notes/images/, or the Commons URL (P5)
  kind: 'photo' | 'ai_illustration';
  credit?: { author: string; licence: string; licenceUrl: string; sourceUrl: string };
  label?: 'Illustration';               // always on an AI picture
  costUsd?: number; model?: string; quality?: string;
};

type PracticeQuestion = { stem: Text; statements?: Text[]; options: Text[]; answerIndex: number; explain?: Text };

type CaCard = {
  number: number; question: Text; answer: Text; points: Text[];
  subjectId?: string; figure?: { request: PictureRequest; asset?: Asset };
  sources: { title: string; url: string }[];
};

type GlossaryBlock = { items: { word: Text; meaning: Text }[] };
type AnswerKeyBlock = { entries: { number: number; letter: 'A' | 'B' | 'C' | 'D' }[] };
type Text = { ml: string; en?: string };   // en made on demand (D6)
```

## Mapped from the sample

| Sample heading | Block |
|---|---|
| ലളിതമായി പറഞ്ഞാൽ / In simple words | `simpleWords` |
| The coloured strip of drawings | `diagram` |
| പ്രധാന വസ്തുതകൾ / Key facts | `keyFacts` |
| ഓർമിക്കുക / Remember | `remember` |
| The comparison tables (gas laws, alloys, series) | `table` |
| ഒരു യഥാർഥ സംഭവം / A true story | `story` |
| സമീപകാല വികാസം / Recent development | `recent` |
| 2026-ലെ ചോദ്യങ്ങൾ / 2026 questions | `pyq` (shown as *Asked in PSC exams*, with years, since the bank holds 2021 to 2025) |
| പരിശീലന ചോദ്യങ്ങൾ / Practice questions | `practice` |
| Answer key per unit | `answerKey` (computed) |
| വാക്കുകളുടെ അർഥം / Word help | `glossary` |
