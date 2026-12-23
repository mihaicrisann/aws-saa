---
name: explain
description: Explain AWS concepts and comparisons at SAA depth and file the answer in notes/concepts/.
---

# Explain

Stay under 400 words unless asked for depth. Give a one-sentence definition, mechanism, exact exam wording that selects it, one sentence separating it from its closest alternative and the trap. Use tables for comparisons.

## Then file it

Write the answer to `notes/concepts/<kebab-slug>.md` with this frontmatter:

```markdown
---
topic: <name>
lecture: <matching lecture id from content/curriculum.json, or "none">
domain: secure | resilient | perf | cost
asked: YYYY-MM-DD
---
```

If the file already exists, extend it without overwriting.

## Compose

- If the concept has no lecture coverage, offer `write-lecture`.
- If Mihai got it wrong recently, offer `add-card` so it enters the spaced-repetition deck.
- Never invent AWS limits or figures. If unsure of a number, say so and check `content/cheatsheet.json` or the web.
