# Chapter 4.2 — Plan Mode: Think Before You Act

## The Team Review Moment

When Priya typed `/plan` before her feature request and Claude generated an 8-step implementation plan instead of immediately writing code, Marcus leaned forward. "Wait — it's asking us to review the plan before it does anything?"

"Yes," Priya said. "And you can edit it."

Marcus changed step 5 — Claude's plan was going to modify a shared utility function that other teams used. He wrote a note explaining why that step should use a different, isolated function instead. Priya approved the revised plan. Claude executed it.

The feature shipped without touching the shared utility. The potential regression never happened.

That's Plan Mode.

---

## What Plan Mode Is

Plan Mode is a two-phase execution model:

**Phase 1 (Planning):** Claude analyzes the task and writes a detailed implementation plan — what files to create, what functions to write, what tests to add, in what order. Claude is read-only during this phase: it can read files, search the codebase, and reason about the approach, but it cannot write or edit anything.

**Phase 2 (Execution):** You review, edit, approve, or reject the plan. If approved, Claude executes it step by step. You can still interrupt mid-execution.

This separation — planning separate from acting — is one of the most powerful patterns in agentic software development.

---

## How to Invoke Plan Mode

**Option 1 — Slash command (any time):**
```
/plan
```
This switches Claude into planning mode for your next prompt.

**Option 2 — In your prompt:**
```
Before implementing anything, create a detailed plan for adding rate limiting
to the API. Include which files you'll modify, in what order, and what tests
you'll add. Wait for my approval before making any changes.
```

**Option 3 — For large tasks by default:** Any time a task touches more than 3 files, use Plan Mode. The overhead is small; the protection from mistakes is large.

---

## Reading and Reviewing a Plan

A Claude Code plan looks like this:

```markdown
# Implementation Plan: Rate Limiting for API

## Context
Adding token-bucket rate limiting to all authenticated endpoints.

## Steps

1. **Add dependency** — `pip install slowapi`
   - Update `requirements.txt`

2. **Create rate limiter configuration** — `src/middleware/rate_limit.py`
   - Define limiter instance with 100 requests/minute default
   - Configure storage backend (in-memory for now)

3. **Register middleware** — `src/main.py`
   - Import and attach the rate limiter to the FastAPI app
   - Add rate limit error handler for 429 responses

4. **Apply rate limits to routes** — `src/routes/payments.py`, `src/routes/users.py`
   - Add `@limiter.limit("100/minute")` decorator to each endpoint

5. **Add tests** — `tests/test_rate_limiting.py`
   - Test that 101 requests in a minute triggers a 429
   - Test that the 429 response includes the correct Retry-After header

## Verification
Run `pytest tests/test_rate_limiting.py` after implementation.
```

What to check when reviewing:
- **Order**: Does the sequence make sense? (Dependencies before usage)
- **Scope**: Is Claude planning to touch something it shouldn't?
- **Gaps**: Is there a step missing? (e.g., no database migration for a schema change)
- **Risk**: Is any step potentially destructive or irreversible?

---

## Editing a Plan

The plan is a markdown document — edit it like any text:

- Add a step: insert it in the right position
- Remove a step: delete it with an explanation
- Modify a step: change the scope or approach
- Add a constraint: "In step 4, don't modify the shared `auth_middleware` function"

After editing, approve the plan and Claude executes your revised version.

---

## When to Use Plan Mode

| Use Plan Mode | Skip Plan Mode |
|---------------|----------------|
| Tasks touching 3+ files | Single-file bug fixes |
| New features being implemented | Formatting/style changes |
| Architectural changes | Renaming a variable |
| Changes near sensitive code (auth, payments, data) | Generating a new standalone script |
| Anything you'd want the team to review | Quick explorations you'll throw away |

---

## Common Mistakes

- **Approving plans without reading them**: A plan that looks long and complete is easy to rubber-stamp. Don't. Read each step, especially steps that involve deleting, moving, or modifying core infrastructure.
- **Not adding your domain knowledge**: Claude's plan is based on code analysis. You have context Claude can't see — team conventions, upcoming architectural changes, known pitfalls. Add that context to the plan before approving.
- **Skipping Plan Mode for "small" features**: Small features often involve unexpected cross-cutting concerns. A plan surfaces these before the code is written.

---

## In This Chapter You Learned:

- Plan Mode separates analysis (read-only) from execution — Claude plans first, you review, then Claude acts
- Review plans for: correct order, appropriate scope, missing steps, and risk — not just whether the plan looks complete
- Add your domain knowledge to plans before approving — you see things Claude cannot from code alone
