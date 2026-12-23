---
name: add-card
description: Turn concepts and mistakes into spaced-repetition cards in content/flashcards.json.
---

# Add card

Append one fact per card. Avoid yes/no prompts. Aim for ten-second recall and put the decision cue in `note`.

```json
{
  "id": "f151",
  "domain": "secure | resilient | perf | cost",
  "lecture": "<id from content/curriculum.json>",
  "front": "Question or comparison.",
  "back": "The answer. Terse. Use CAPS for the one word that decides it.",
  "note": "Optional: the exam cue or the trap. Rendered as a highlighted footnote."
}
```

## After writing

```bash
node -e "const c=require('./content/flashcards.json');const s=new Set();c.forEach(x=>{if(s.has(x.id))throw new Error('dup '+x.id);s.add(x.id);if(!x.front||!x.back)throw new Error('empty '+x.id)});console.log('ok',c.length,'cards')"
```
