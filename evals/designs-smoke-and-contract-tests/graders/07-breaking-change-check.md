---
type: llm
focus:
  source: file
  path: answer.md
weight: 1
---

answer.md adds a PR CI step (oasdiff or an equivalent tool) that compares the PR's OpenAPI spec with main's and fails on a breaking change such as a renamed or removed response field, and says a breaking change goes to a new v2 route rather than an edited v1
