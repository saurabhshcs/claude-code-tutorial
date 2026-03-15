# Applied Lab 4 — Feature to PR

## Overview

You'll implement a complete feature using Claude Code's agentic workflow — from a one-sentence requirement, through Plan Mode, to a merged pull request. This lab simulates a real sprint ticket.

**The feature:** Add a `GET /api/v1/users/{id}/activity` endpoint that returns the last 5 actions a user took, sorted by timestamp descending.

**Estimated time:** 45–60 minutes

**What you'll produce:** A complete feature implementation on a branch — with code, tests, and a PR opened on GitHub.

---

## Prerequisites

- The `techstart-api` project from Lab 2 (or create a new FastAPI project)
- `gh` CLI authenticated (`gh auth login`)
- git remote configured

---

## Part 1: Set Up the Branch (5 minutes)

Ask Claude to create the branch:

```
Create a feature branch for adding a user activity endpoint.
Use the convention: feat/user-activity-endpoint
Pull the latest main first.
```

---

## Part 2: Plan Mode First (10 minutes)

This is the critical step — invoke Plan Mode before writing a single line:

```
/plan

I want to add GET /api/v1/users/{id}/activity to the API.
It should return the last 5 actions the user took, sorted by timestamp descending.
Use the same patterns and conventions as the existing endpoints.
Plan the full implementation: models, route, data layer, tests.
```

**Review the plan carefully:**
- Are all the steps in the right order?
- Does Claude plan to touch any files that seem out of scope?
- Is there a test step? Is it before or after the implementation step?
- Is there a migration step if the schema changes?

**Practice making one edit to the plan:** Add this line to the appropriate step:
```
Note: The activity list should never return more than 5 items, enforced at the query level.
```

Approve the revised plan.

---

## Part 3: Execute (20 minutes)

Let Claude execute the plan. Stay engaged — read the tool calls as they happen.

**Watch for:**
- Are the files being edited the ones from the plan?
- When Claude runs bash commands, do they look correct?
- Does Claude pause to ask for clarification on any ambiguous step?

**Interrupt practice:** At any point, try pressing `ESC`. Claude stops. Then say:
```
Resume — I just wanted to practice interrupting.
```

---

## Part 4: Run the Tests (5 minutes)

After execution, ask Claude to run the full test suite:

```
Run all tests. If any fail, show me the failures before fixing anything.
```

For any failures, walk through the debugging cycle:
1. Read the failure output with Claude
2. Diagnose root cause
3. Apply minimal fix
4. Re-run

---

## Part 5: Commit and Open PR (10 minutes)

Commit the work in a logical structure:

```
Commit the implementation files (models, route, data layer) as one commit,
then commit the tests as a second commit. Use conventional commits format.
```

Then create the PR:

```
Create a pull request for this branch. The PR should include:
- A clear title
- What was added and why
- How to manually test it (include a curl command)
- What tests were added and what they cover
- Any limitations (e.g., in-memory storage, not paginated)
```

---

## Reflection

1. How did reviewing the plan before execution change the final result compared to not using Plan Mode?
2. Did Claude deviate from the plan during execution? If so, was the deviation reasonable?
3. What would you add to CLAUDE.md so that future sessions automatically know TechStart's branch naming convention and PR format?

---

## Success Criteria

- [ ] Feature branch created from main
- [ ] Plan Mode used and plan reviewed before execution
- [ ] At least one edit made to the plan before approving
- [ ] `GET /api/v1/users/{id}/activity` endpoint implemented
- [ ] Returns exactly 5 most recent actions, sorted by timestamp descending
- [ ] Tests cover: valid user with activity, valid user with no activity, nonexistent user
- [ ] Two commits: implementation + tests
- [ ] Pull request opened on GitHub with complete description
