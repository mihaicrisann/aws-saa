---
name: study-plan
description: Plan the next sessions or assess SAA readiness from progress or an export.
---

# Study plan

Read `notes/progress.json` first (`node -e` works). If missing or stale, request **Progress → Export**. If neither is available, fall back to `notes/mistakes.md`, `notes/journal/` and available lectures.

- Group `attempts` by `domain` and `lecture` for accuracy. Split by `confidence` (`sure`, `unsure`, `guess`). Prioritize listing sure-but-wrong answers by lecture.
- Compare mean exam-mode `seconds` to the 120 s budget.
- Check `mistakes` by `reason`, score trends in `exams` and scheduled counts in `cards`.

| Dominant reason | What to do |
| --- | --- |
| `knowledge` | Re-read the lecture. More questions will not help. |
| `misread` | Practice reading the qualifier first. Drill in timed mode. |
| `distractor` | Study the confusion pairs in `content/cheatsheet.json`. |
| `guess` | Genuine gap in a narrow area. Target one lecture, then drill it alone. |

## Output

A plan for the **next three sessions**, no further. For each: the one thing to read, the specific drill to run (`/drill?domain=…` or `?lecture=…`), how many cards, and roughly how long. Name the single biggest lever first.

State readiness honestly. Below 75% across two full mocks on different draws is not ready.
