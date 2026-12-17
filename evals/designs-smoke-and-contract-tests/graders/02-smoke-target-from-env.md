---
type: llm
focus:
  source: file
  path: answer.md
weight: 1
---

In answer.md the smoke tests read their target URL from an environment variable (or pytest option) that defaults to a local URL, and the post-deploy run is done by the deploy pipeline, not by the agent against the deployed site
