# Chapter 5.1 — CLAUDE.md: Your Project's Persistent Brain

## The Monday Morning Problem

Every Monday at TechStart, the developers would start Claude Code and immediately type:
- "This is a Python FastAPI project."
- "We use pytest, not unittest."
- "All API endpoints are versioned under /api/v1."
- "Don't use print() — use `logger = logging.getLogger(__name__)`."
- "Our error handling pattern is: catch specific exceptions, re-raise as HTTP exceptions with status codes."

Five facts. Every session. Every developer.

Priya created a `CLAUDE.md` file in the repo root and put all of this there. The next Monday, nobody had to type any of it. Claude already knew.

---

## What CLAUDE.md Is

`CLAUDE.md` is a markdown file in your project root (or any subdirectory) that Claude Code reads automatically at the start of every session. It's your project's standing instructions — the context Claude needs that can't be derived from the code alone.

Think of it as your project's onboarding document, written for Claude instead of a new developer. Anything you'd tell a new team member on their first day that isn't already obvious from the code belongs in CLAUDE.md.

---

## What Belongs in CLAUDE.md

### 1. Technology Stack (only non-obvious choices)

```markdown
## Tech Stack
- Language: Python 3.11
- Framework: FastAPI (not Flask — do not suggest Flask)
- Database: PostgreSQL via SQLAlchemy 2.0 (async)
- Testing: pytest with pytest-asyncio
- Package manager: poetry (not pip/requirements.txt)
```

Only include choices where Claude might default to something else. If you're using a very standard setup, skip this.

### 2. Code Style and Conventions

```markdown
## Code Conventions
- All functions must have type hints (Python 3.10+ syntax: `int | None`, not `Optional[int]`)
- Use Google-style docstrings for all public functions
- Log with `logger = logging.getLogger(__name__)` — never use print()
- Exception handling: catch specific exceptions, re-raise as HTTPException with status codes
- Constants in SCREAMING_SNAKE_CASE in a `constants.py` file
```

### 3. Architecture Patterns

```markdown
## Architecture
- API routes: src/routes/{resource}.py (e.g., src/routes/users.py)
- Business logic: src/services/{resource}.py
- Database models: src/models/{resource}.py
- Pydantic schemas: src/schemas/{resource}.py
- Do NOT put business logic in route handlers — always call a service
```

### 4. Testing Requirements

```markdown
## Testing
- All new routes need integration tests using FastAPI TestClient
- All new service functions need unit tests with mocked dependencies
- Test file naming: test_{module_name}.py in tests/
- Minimum coverage: 80% for new code
```

### 5. What NOT to Do

This is often the most valuable section:

```markdown
## Do Not
- Do not add try/except around every line — use targeted exception handling
- Do not use the requests library — use httpx (it's already installed)
- Do not commit .env files
- Do not modify alembic migration files that have already been applied to production
- Do not use synchronous SQLAlchemy calls — this is an async application
```

### 6. Automated Agents and Scheduled Tasks

```markdown
## Automated Agents
### course-creator (daily at 21:00 GMT / 02:30 IST)
At the start of every session, re-register the daily cron:
  CronCreate: cron "30 2 * * *", prompt "[SYSTEM TRIGGER: Daily course creation time 21:00 GMT]..."
```

---

## CLAUDE.md Hierarchy

Claude Code supports CLAUDE.md at multiple levels:

```
/project-root/CLAUDE.md         ← applies to all sessions in the project
/project-root/src/CLAUDE.md     ← applies when Claude is working in src/
/project-root/tests/CLAUDE.md   ← applies when Claude is working in tests/
```

Subdirectory CLAUDE.md files inherit from the root and can add or override. This lets you set different conventions for different parts of the project (e.g., stricter rules in the payments module).

---

## What CLAUDE.md Should NOT Contain

- **Code that changes frequently**: Don't put version numbers or dependency lists that update often — they'll go stale.
- **Sensitive information**: No API keys, passwords, or secrets. Claude reads CLAUDE.md, and CLAUDE.md is usually in git.
- **Everything**: CLAUDE.md is loaded into every session. Keep it focused. If it's too long, Claude will truncate it. Aim for under 100 lines; 200 is the limit.
- **Obvious things**: "This is a web application" — Claude will figure this out. Reserve space for non-obvious conventions.

---

## Common Mistakes

- **Not creating CLAUDE.md at all**: The single highest-ROI file you can add to any project that uses Claude Code.
- **Making it too long**: If CLAUDE.md exceeds ~200 lines, content is truncated. Every line should earn its place.
- **Treating it as a one-time document**: CLAUDE.md should grow as you discover things Claude keeps getting wrong or as your conventions evolve.

---

## In This Chapter You Learned:

- CLAUDE.md is read automatically at every session start — it eliminates repetitive context-setting and makes Claude's behavior consistent across the team
- What belongs in it: non-obvious tech choices, code conventions, architecture patterns, testing requirements, and explicit "do not" rules
- CLAUDE.md supports a hierarchy — root applies everywhere, subdirectory files add specificity for particular areas of the codebase
