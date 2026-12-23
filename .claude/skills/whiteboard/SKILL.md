---
name: whiteboard
description: Sketch AWS architectures in ASCII for design and exam questions.
---

# Whiteboard

Fence the ASCII sketch in chat. For lectures, use `write-lecture` to translate it into a captioned `<figure class="diagram">`. Reserve `<pre><code>` for config or CLI snippets.

```
Region boundary   ┌──────────────┐ with AZs as columns
AZ                labelled AZ-a / AZ-b, always at least two
Subnets           "public" / "private" spelled out
Resource          [ ALB ]  [ EC2 ]  [ RDS primary ]
Flow              │ ▼ → ⇄
Annotation        ← trailing, explaining WHY not what
```

Show the route that makes each subnet public or private and separate state from compute.

Follow with exactly three lines covering resilience, cost and the one exam change that would flip the answer.
