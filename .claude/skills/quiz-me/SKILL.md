---
name: quiz-me
description: Run a conversational SAA quiz on a requested topic, one question at a time.
---

# Quiz me

- **One question at a time.** Never print a list. Wait for the answer before continuing.
- Write real SAA-style questions: a scenario, a complication, an ask, and a qualifier (`MOST cost-effective`, `LEAST operational overhead`, `MOST secure`, `HIGHEST availability`). Four options, or five when it is a "choose TWO".
- Do **not** reveal the answer in the question, and do not hint.
- After Mihai answers: say right or wrong, give the reasoning, and **say why each wrong option is wrong**. Then ask the next one.
- Escalate difficulty while he is getting them right. Drop back a level after two misses in a row.
- Prefer questions that probe the confusion pairs in `content/cheatsheet.json`.

## Sourcing

Draw roughly half from `content/questions.json` (filter by the requested domain or lecture, prefer ones not in the store's attempt history if he pastes an export) and write the rest fresh.

Default to 10 questions. End with the score, two or three confusions behind misses and one lecture or drill to tackle next. Offer `add-question` for strong new questions and `add-card` for gaps.
