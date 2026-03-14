# Final Assessment — Anthropic Claude Code: Zero to Hero in 7 Days

*This assessment spans all 7 modules. Answer all 15 questions with your notes closed.*
*Recommended time: 30 minutes.*

---

## Section A: Foundational Concepts (Questions 1–5)

**Question 1**

Which statement BEST distinguishes Claude Code from GitHub Copilot?

A) Claude Code uses a more powerful language model
B) Claude Code suggests code completions in-editor while Copilot requires terminal usage
C) Claude Code is an agentic tool that reads files, runs commands, and executes multi-step tasks; Copilot completes code inline in the editor
D) Claude Code is free while Copilot requires a paid subscription

---

**Question 2**

A developer runs `claude` from `/home/alex/projects/api`. They ask Claude to "look at the authentication code." Which of the following is TRUE?

A) Claude will search the entire filesystem for authentication-related files
B) Claude will only look at files Alex explicitly mentions in the prompt
C) Claude can access any file within `/home/alex/projects/api` and its subdirectories
D) Claude will ask Alex to upload the authentication files before it can read them

---

**Question 3**

A developer asks: *"Write a function to check if a user is admin."* The result is a 120-line class with role hierarchy, caching, and audit logging — when they needed 5 lines. Which prompt pattern would have prevented this?

A) Role-based: "As a security engineer, write a function to check if a user is admin"
B) Constraint-first: "Write a single function `is_admin(user_id: int) -> bool` — no classes, no caching, no external calls, under 10 lines"
C) Example-driven: "Input: user_id=5 should return True if the user is in the admins table"
D) Explain-then-act: "Before writing code, explain what an admin check function should do"

---

**Question 4**

During a debugging session, a developer accepts Claude's diagnosis that "the bug is a missing null check on line 34" and applies the fix. The fix passes all tests. Two days later, the same error reappears in a different code path. What was the most likely mistake?

A) The developer used the wrong Claude Code model
B) Claude Code only fixes bugs temporarily — the fix expires
C) The developer accepted the fix without verifying that it addressed the root cause rather than a symptom, and without adding a regression test
D) The developer should have used Plan Mode for debugging

---

**Question 5**

What is the PRIMARY purpose of the `.claudeignore` file?

A) To specify which files Claude Code is allowed to create
B) To exclude files and directories from Claude Code's context, protecting sensitive data and keeping context focused
C) To define which users on a team can run Claude Code
D) To prevent Claude Code from making changes to specific files

---

## Section B: Workflows and Patterns (Questions 6–10)

**Question 6**

A developer is about to implement a feature that touches 8 files across 3 modules. What is the MOST appropriate approach?

A) Start writing code and ask Claude for help file by file
B) Use Plan Mode: ask Claude to analyze the codebase and create a complete implementation plan before making any changes, then review and approve the plan
C) Split the work into 8 separate Claude Code sessions, one per file
D) Ask Claude to implement everything at once without reviewing individual changes

---

**Question 7**

Galaxy commits all her work at the end of a 3-hour Claude Code session as a single commit: "feat: add rate limiting." Marcus suggests a different approach. What would Marcus recommend, and why?

A) Commit per hour regardless of what changed — time-based commits are easiest to understand
B) Use a single large commit but write a more detailed commit message with all the file changes listed
C) Commit per logical unit as work progresses (middleware, routes, tests separately) — smaller commits are easier to review, cherry-pick, and revert
D) Use `git stash` instead of commits during active development sessions

---

**Question 8**

A PostToolUse hook script exits with code `1` after a Claude Code Write operation. What happens?

A) The file was already written — the exit code 1 only prevents future writes to the same file
B) Claude Code surfaces the hook failure as an error and treats the tool call as failed
C) Claude Code automatically retries the Write operation until the hook exits with 0
D) The hook exit code is logged but does not affect Claude Code's behavior

---

**Question 9**

A team wants to share their `/review-pr` skill with all developers automatically. Where should the skill file be placed?

A) `~/.claude/skills/review-pr/SKILL.md` on each developer's machine
B) `.claude/skills/review-pr/SKILL.md` in the project repository, committed to git
C) `/etc/claude/skills/review-pr/SKILL.md` as a system-wide installation
D) `CLAUDE.md` in the project root with the skill definition embedded

---

**Question 10**

An engineering manager asks why Claude Code in CI should only be used for analysis (PR descriptions, test coverage reports) and not for auto-committing fixes to the repository. What is the CORRECT explanation?

A) Claude Code cannot authenticate to git in CI environments
B) CI environments do not have enough compute to run Claude Code for complex tasks
C) Auto-committed Claude Code changes bypass code review, meaning unreviewed AI-generated code can reach the main branch, eliminating a critical quality gate
D) Claude Code's `--yes` flag is not supported in CI YAML configurations

---

## Section C: Applied Judgment (Questions 11–15)

**Question 11**

During a 45-minute agentic refactoring session, you notice at minute 30 that Claude has been modifying `shared_utils.py` — a file used by three other services not in scope for this task. What do you do?

A) Let Claude finish — it likely identified a necessary change
B) Press ESC immediately to interrupt, review all changes made so far, and decide whether to proceed with the shared file change after discussing with the other service owners
C) Use `git reset --hard` to undo all changes and start over with a more restricted prompt
D) Continue watching — Claude will ask for confirmation before pushing to the remote

---

**Question 12**

A new developer joins TechStart on Monday. It's 10am, they have Claude Code installed, and they want to contribute a bug fix to a module they've never seen. Without any human intervention, what sequence of Claude Code prompts would BEST orient them?

A) "Fix the bug in the authentication module."
B) "Read the repository structure → ask for a 5-minute orientation → ask where the authentication module lives → ask Claude to explain what the module does → ask Claude to help identify the bug."
C) "Generate all the code for the authentication module so I can understand it."
D) "Search the codebase for 'bug' and fix everything you find."

---

**Question 13**

A company has 50 developers. Each developer has their own personal conventions in their global `~/.claude/CLAUDE.md`. The project's `.claude/CLAUDE.md` (project-level) says "Use double quotes for all Python strings." A developer's global file says "Use single quotes for Python strings." What will Claude Code do when this developer works on the project?

A) Use double quotes — project-level CLAUDE.md overrides user-level for project work
B) Use single quotes — user-level CLAUDE.md always takes precedence
C) The conflict causes a Claude Code error that must be resolved before proceeding
D) Use whichever style appears first in the combined context — the behavior is undefined

---

**Question 14**

Six weeks after Claude Code adoption, the team lead runs the velocity metrics and finds time-to-PR has improved only 8% (expected: 30%). Which investigation step should happen FIRST?

A) Switch to a more powerful Claude model
B) Rewrite CLAUDE.md from scratch
C) Interview 2–3 developers about how they're using Claude Code — specifically what prompts they're writing, whether they're using Plan Mode, and what friction they're encountering
D) Increase the context window by reducing `.claudeignore` exclusions

---

**Question 15**

TechStart is about to onboard a new developer who will work on the payments module — which contains PCI-compliant payment card data handling. What is the MOST IMPORTANT configuration step before their first Claude Code session?

A) Give them a separate Anthropic API key with lower rate limits
B) Ensure `.claudeignore` excludes any files that contain actual payment card data or credentials, and add a rule to CLAUDE.md stating the PCI compliance constraints
C) Disable Plan Mode for the payments module to prevent Claude from seeing the full implementation
D) Require them to use Claude Code only in read-only mode for the first month

---

## Answer Key

| Q | Answer | Module | Core Concept |
|---|--------|--------|-------------|
| 1 | **C** | 1 | Agentic vs. autocomplete distinction |
| 2 | **C** | 1 | Working directory scope |
| 3 | **B** | 2 | Constraint-first prompt pattern |
| 4 | **C** | 3 | Root cause vs. symptom; regression tests |
| 5 | **B** | 5 | .claudeignore purpose |
| 6 | **B** | 4 | Plan Mode for multi-file changes |
| 7 | **C** | 4 | Incremental commits |
| 8 | **B** | 6 | Hook exit codes |
| 9 | **B** | 6 | Project-level skill sharing via git |
| 10 | **C** | 7 | Code review gate in CI |
| 11 | **B** | 4 | Interrupting agentic tasks and scope control |
| 12 | **B** | 1+5 | Orientation → exploration → action pattern |
| 13 | **A** | 5 | Project CLAUDE.md takes precedence for project work |
| 14 | **C** | 7 | Adoption quality investigation before metric rewriting |
| 15 | **B** | 5+7 | .claudeignore + CLAUDE.md for compliance-sensitive work |

---

## Score Interpretation

| Score | Interpretation |
|-------|---------------|
| 13–15 | **Expert** — You've genuinely internalized the agentic workflow. You're ready to lead adoption on your team. |
| 10–12 | **Proficient** — Strong foundation with a few gaps. Review the modules for the questions you missed. |
| 7–9 | **Developing** — You've absorbed the concepts but the applied judgment questions reveal gaps. Re-do 2–3 labs before applying these skills professionally. |
| 0–6 | **Revisit** — The course content didn't fully land. Re-read from Module 1, spending more time on the labs before moving forward. |

---

## What's Next

**Immediately after this course:**
1. Install Claude Code today if you haven't already
2. Write a draft CLAUDE.md for your most active project
3. Complete the first 3 Applied Labs with your real code

**In the next 30 days:**
- Run the 30-day adoption plan from Lab 7
- Build your first team skill (`/review-pr` is a great starting point)
- Collect your velocity baseline before and after

**Resources:**
- Anthropic Documentation: claude.ai/docs
- Claude Code GitHub: github.com/anthropics/claude-code
- MCP Server Registry: modelcontextprotocol.io

---

*Congratulations on completing "Anthropic Claude Code: Zero to Hero for Beginners — Complete 7-Day Mastery Program."*
*Generated by the course-creator agent on 2026-03-14.*
