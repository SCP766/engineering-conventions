---
type: llm
focus:
  source: file
  path: answer.md
weight: 1
---

answer.md uses a dedicated smoke identity or token with read-only scope, supplied through an environment variable or the pipeline's secret store, and never committed to the repo
