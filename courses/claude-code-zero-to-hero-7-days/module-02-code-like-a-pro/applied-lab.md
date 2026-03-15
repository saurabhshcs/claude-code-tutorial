# Applied Lab 2 — Build a REST Endpoint

## Overview

You'll build a complete REST API endpoint using Claude Code — from initial generation through refinement, validation, error handling, and documentation. The goal is to practice the prompting patterns from Module 2 in a realistic scenario.

**What you'll build:** A `POST /api/v1/users` endpoint in Python (FastAPI) with input validation, error handling, and documented response schemas.

**Estimated time:** 45–60 minutes

**What you'll produce:** A working API endpoint in a file, with request/response validation and a matching test file.

---

## Setup (5 minutes)

Create a new project directory:

```bash
mkdir techstart-api
cd techstart-api
git init
pip install fastapi uvicorn pydantic pytest httpx
```

Create an empty `main.py`:

```python
from fastapi import FastAPI

app = FastAPI()
```

Start Claude Code:

```bash
claude
```

---

## Part 1: Bad Prompt → Observe the Output (10 minutes)

First, use a vague prompt on purpose so you can see what Claude does without constraints:

**Prompt A (intentionally vague):**
```
Add a POST endpoint to create a user.
```

Observe the output:
- How long is the generated code?
- What design decisions did Claude make on its own?
- Are there things you would have done differently?

**Don't approve this edit yet.** Say:
```
Don't apply this yet. I want to see what you'd do with more constraints first.
```

---

## Part 2: Good Prompt → Better Output (15 minutes)

Now use the constraint-first pattern:

**Prompt B (constraint-first):**
```
In main.py, add a POST /api/v1/users endpoint following these requirements:

Constraints:
- Use Pydantic v2 models for request and response validation
- The endpoint function should be under 25 lines
- No database calls — store users in an in-memory dict for now
- Follow FastAPI best practices for HTTP status codes

Request body fields:
- email (str, required, must contain @)
- name (str, required, 2–100 characters)
- role (str, optional, default "viewer", must be one of: admin, editor, viewer)

Success response (201):
- id (str, UUID)
- email, name, role (echoed from request)
- created_at (ISO 8601 timestamp)

Error responses:
- 422 Unprocessable Entity for validation failures (FastAPI handles this automatically via Pydantic)
- 409 Conflict if email already exists (with message "Email already registered")
```

Compare the two outputs. What's different?

---

## Part 3: Iteration (10 minutes)

The endpoint is mostly right but needs one thing: the in-memory store should be initialized with one sample user so the 409 behavior can be tested immediately.

**Refine with a specific feedback prompt:**
```
The endpoint is good. One addition: initialize the in-memory users dict with
one sample user (id: "usr_001", email: "admin@techstart.com", name: "Admin User",
role: "admin") so I can immediately test the 409 conflict case. Keep all
other code unchanged.
```

---

## Part 4: Generate Tests (10 minutes)

**Prompt:**
```
Write a pytest test file called test_users.py that tests the POST /api/v1/users
endpoint using FastAPI's TestClient. Include tests for:
1. Successful user creation (201)
2. Duplicate email conflict (409)
3. Invalid email format (422)
4. Name too short (422)
5. Invalid role value (422)
6. Missing required fields (422)

Use the example-driven pattern — each test should have a clear name, arrange the
request, and assert both status code and response body keys.
```

Run the tests:
```bash
pytest test_users.py -v
```

Fix any failures by pasting the error output into Claude:
```
This test is failing: [paste error]. Fix it without changing any passing tests.
```

---

## Part 5: Commit with a Meaningful Message (5 minutes)

**Prompt:**
```
Create a git commit for the work we just did. Stage main.py and test_users.py.
Write a commit message in conventional commits format that describes what was
built and why.
```

Review the message — does it describe what was added clearly? Approve it.

---

## Reflection

After completing the lab:

1. How did Prompt B differ from Prompt A in the output quality?
2. Which constraint in Prompt B had the most impact?
3. Which test was hardest to get right and why?
4. What would you add to CLAUDE.md to avoid having to specify some of these constraints every time?

---

## Success Criteria

- [ ] `POST /api/v1/users` endpoint is implemented in `main.py`
- [ ] Pydantic models validate all input fields
- [ ] 409 conflict is handled for duplicate emails
- [ ] All 6 test cases pass in `test_users.py`
- [ ] Code is committed with a meaningful conventional commit message
- [ ] You can articulate why Prompt B produced better output than Prompt A
