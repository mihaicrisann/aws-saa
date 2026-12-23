---
name: add-question
description: Append SAA drill or mock exam questions to content/questions.json.
---

# Add question

## Schema (all fields required except `distractors`)

```json
{
  "id": "q141",
  "domain": "secure | resilient | perf | cost",
  "lecture": "<id from content/curriculum.json>",
  "anchor": "<slug of the lecture h2 that answers it>",
  "difficulty": 1,
  "stem": "Scenario, complication, ask, qualifier.",
  "options": ["...", "...", "...", "..."],
  "correct": [2],
  "explanation": "Why the correct answer is correct.",
  "distractors": ["why A is wrong", "why B is wrong", "", "why D is wrong"]
}
```

- `correct` holds **zero-based indices**. More than one index makes it a multi-response question. Say "(Choose TWO.)" in the stem.
- `distractors` is parallel to `options`; leave `""` for correct ones.
- `id` continues the sequence. Check the last id in the file.
- `anchor` is required. The app deep-links every miss to that section, and `npm run check` rejects unknown anchors.
- Vary correct positions. Include a qualifier, plausible distractors and the mechanism behind the answer.

List anchors with the lecture ID substituted below. After writing, run `npm run check` and report the new count.

```bash
node -e "import('./lectures/_assets/sections.mjs').then(m=>console.log(m.sectionsOf(require('fs').readFileSync('lectures/_src/<id>.html','utf8'))))"
```
