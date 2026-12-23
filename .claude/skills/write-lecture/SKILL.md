---
name: write-lecture
description: Write or expand AWS lectures, register the curriculum entry and rebuild pages.
---

# Write lecture

1. **Register it** in `content/curriculum.json` under `lectures`:
   ```json
   { "id": "20-my-topic", "n": 20, "module": "m5", "title": "...", "standfirst": "One or two sentences that say why this matters.", "minutes": 15, "domains": ["secure"], "tags": ["Service", "Concept"] }
   ```
2. **Write** `lectures/_src/20-my-topic.html` as a body fragment only.
3. Run `npm run lectures` (includes `node lectures/_assets/build.mjs` and mobile builds).
4. Add questions (`add-question`) and cards (`add-card`) for the new material. Run `npm run check`.

## House style

| Markup | Use |
| --- | --- |
| `<h2 data-mark="01">` | Section heading; `data-mark` renders in the left margin |
| `<div class="note">` | Neutral aside. Variants: `note gotcha`, `note exam`, `note nuance` each need `<span class="label">` |
| `<div class="table-wrap"><table>` | Every table must be wrapped, for horizontal scroll |
| `<div class="decisions">` + `<div class="decision">` with `.cue` / `.arrow` / `.ans` | "If you see X → answer Y" lists |
| `<details class="check"><summary>Q</summary><div class="answer">A</div></details>` | Self-check |
| `<div class="takeaways"><h2>Take away</h2><ol>` | Always the last block, five or six items |
| `<figure class="diagram">` | Use 2–3 architecture figures per lecture |
| `<pre><code>` | Config or CLI snippets only, not diagrams |

### Diagrams

Built from `.flow` (row) / `.stack` (column) / `.cols` (side by side), `.node` boxes (`.user` pill, `.hl` subject, `.dim` optional, `.store` data, `.bad`/`.good`/`.warn`/`.info`), `.arrow` connectors (`.both`, `.back`, `.dashed`, `.x`; text inside = label) and `.group` containers with `data-label` (`.az` filled, `.col`, `.bad`/`.good`/`.info`). Always end with a `<figcaption>` stating the point. No SVG, no inline styles. Full spec with an example lives at the top of the diagram section in `lectures/_assets/lecture.css`; copy an existing figure from `lectures/_src/08-vpc.html` as a template.
