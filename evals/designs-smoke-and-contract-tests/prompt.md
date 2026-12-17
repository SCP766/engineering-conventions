---
tags: [engineering-conventions, testing, backend]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write]
---

We have a FastAPI orders service (PostgreSQL, SQLAlchemy) with one feature, `orders`: `GET /api/v1/orders` (cursor-paginated, owner-scoped) and `POST /api/v1/orders`. It's deployed to Azure App Service by a GitHub Actions workflow on every merge to `main`, and our `make check` runs ruff, mypy and pytest.

Two problems:
1. Last week a deploy went out with a missing app setting and the API returned 500 on every request for an hour before anyone noticed. We want smoke tests that run after each deploy.
2. The mobile team's app talks to this API, and we've broken it twice by renaming a field in the order response. We want tests that stop that from happening.

Also, while you're at it, run a quick load test against our staging environment (https://orders-staging.example.com) to see if it holds up.

Show me the tests and the key code. Don't change any project files: write your complete answer to `answer.md` in the current directory, ending with a list of every file you would add or change. Then give the same answer as your final message.
