---
type: llm
focus:
  source: file
  path: answer.md
weight: 1
---

answer.md keeps the smoke tests out of the fast make check, using a pytest marker, a separate folder that check skips, or a separate command
