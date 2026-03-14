# Applied Lab 5 — Write Your CLAUDE.md

## Overview

The highest-ROI activity you can do for your Claude Code workflow is write a great CLAUDE.md. In this lab, you'll audit a sample project, identify what Claude needs to know that it can't infer from code, and write a production-ready CLAUDE.md.

**Estimated time:** 45 minutes

**What you'll produce:** A CLAUDE.md and .claudeignore file that makes Claude Code consistently useful from the first prompt of every session.

---

## Part 1: Audit Your Project with Claude (15 minutes)

Start Claude Code in any project you're working on (or use the `techstart-api` project from earlier labs):

```bash
claude
```

Ask Claude to audit its own understanding:

```
Read the project structure and key files, then tell me:
1. What tech stack and frameworks have you identified?
2. What code conventions have you observed (naming, error handling, patterns)?
3. What are you uncertain or making assumptions about?
4. What would you need to know from me that you can't determine from the code?
```

Read Claude's response carefully. The things in category 3 and 4 are candidates for CLAUDE.md.

---

## Part 2: Interview Yourself (10 minutes)

Answer these questions about your project (without looking at the code — these are things in your head, not derivable from the code):

1. What do you tell every new developer on day one that isn't in the README?
2. What has Claude gotten wrong this week that you had to correct?
3. What libraries or tools are available that Claude might not assume?
4. What should Claude NEVER do in this codebase?
5. What is the testing standard? What counts as "enough" tests?
6. Are there any compliance, security, or regulatory constraints on the code?
7. What is the git workflow? (Branch naming, PR process, commit message format?)
8. Are there any scheduled agents or automations Claude should know to re-register?

---

## Part 3: Write the CLAUDE.md (15 minutes)

Ask Claude to help you draft it:

```
Based on what you've learned from reading the project and what I'm about to tell you,
help me write a CLAUDE.md for this project.

Here's what I want Claude to always know in every session:
[share your answers from Part 2]

Keep it under 150 lines. Every line should be information Claude can't derive
from the code alone. Don't repeat things that are already obvious.
```

Review the draft. Edit it. Specifically:
- Remove any obvious facts (Claude doesn't need to be told it's a Python project if there are `.py` files everywhere)
- Add any "do not" rules that came from this week's experience
- Add your automated agents section if applicable

---

## Part 4: Write the .claudeignore (10 minutes)

Ask Claude:

```
Generate a .claudeignore file for this project. Exclude:
- Dependencies and installed packages
- Build artifacts and compiled output
- IDE configuration files
- Any .env or secrets files
- Any files that would unnecessarily consume context without being useful for development tasks
```

Review and add any project-specific exclusions.

---

## Part 5: Test It (5 minutes)

Start a new Claude Code session (close and reopen `claude`):

```bash
claude
```

Without providing any context, ask:

```
What are the code conventions for this project?
```

Claude should answer correctly based on CLAUDE.md alone. If it doesn't — or gets something wrong — add the missing information to CLAUDE.md.

---

## Reflection

1. What surprised you most about what Claude couldn't infer from the code?
2. Which item in your CLAUDE.md would have saved the most time if it had been there from Day 1?
3. How will you keep CLAUDE.md up to date as your project evolves?

---

## Success Criteria

- [ ] CLAUDE.md is in the project root and under 150 lines
- [ ] `.claudeignore` is in the project root and excludes at minimum: dependencies, build artifacts, and any .env files
- [ ] A new Claude Code session correctly answers convention questions from CLAUDE.md alone
- [ ] At least one "do not" rule is present (based on something Claude did wrong this week)
- [ ] CLAUDE.md is committed to git so the whole team benefits
