# Chapter 6.3 — Skills and Slash Commands

## Repeatable Workflows, One Command

Every developer on TechStart has a routine at the start of each PR review: check for missing tests, verify conventional commit format, look for hardcoded credentials, confirm the PR description matches the changes. Doing this manually takes 10 minutes. Asking Claude Code to do it takes 30 seconds.

The problem: asking Claude to do it requires a 5-sentence prompt that nobody wants to type every time.

The solution: a skill. A skill packages that 5-sentence prompt and its associated workflow into a single slash command: `/review-pr`.

---

## What Are Skills?

Skills are markdown files with YAML frontmatter that define reusable workflows Claude Code can invoke. When you type `/skill-name`, Claude Code loads the skill's instructions and follows them.

Skill file structure:

```markdown
---
name: review-pr
description: "Perform a thorough PR review covering tests, security, conventions, and PR description quality."
allowed-tools: ["Bash", "Read", "Grep", "Glob"]
---

# PR Review Workflow

## Step 1: Run the test suite
Run all tests and report any failures.

## Step 2: Check for missing tests
For every new function or class added in this PR, verify there is a corresponding test.
List any functions without tests.

## Step 3: Security scan
Search for: hardcoded credentials, debug print statements left in production code,
TODO comments that reference security concerns, and any .env file references in code.

## Step 4: Convention check
Verify: conventional commit format, type hints on all new functions, Google-style docstrings.

## Step 5: PR description quality
Read the PR description and verify it accurately describes the changes in the diff.
Flag any gaps.

## Report Format
Provide a structured report with pass/fail for each section and specific line references for any issues.
```

---

## Where Skills Live

Skills can be organized in multiple locations:

```
~/.claude/                           ← Global skills (available everywhere)
└── skills/
    └── review-pr/
        └── SKILL.md

.claude/                             ← Project skills (this project only)
└── skills/
    └── deploy-check/
        └── SKILL.md
```

Project-level skills are shared via git — every team member gets them automatically.

---

## Invoking Skills

Type the skill name with a forward slash:

```
/review-pr
```

Claude Code loads the skill instructions and executes the workflow from top to bottom. You can also pass arguments:

```
/review-pr --focus security
```

Skills can be designed to accept arguments and adjust their behavior accordingly.

---

## Building a Team Skill Library

The real value of skills is the team library. Common skills worth building:

| Skill | What It Does |
|-------|-------------|
| `/review-pr` | Full PR review: tests, security, conventions |
| `/commit` | Stage, write conventional commit message, commit |
| `/debug` | Systematic debugging workflow with guided diagnosis |
| `/new-endpoint` | Scaffold a new API endpoint following team patterns |
| `/document` | Generate or update docstrings for a module |
| `/release-notes` | Generate release notes from git log since last tag |

Each skill encodes team knowledge. A new developer who runs `/new-endpoint` gets the same output as a senior engineer who knows all the conventions by heart.

---

## Skills vs CLAUDE.md

- **CLAUDE.md**: Always-on context. Passive. Shapes every interaction.
- **Skills**: On-demand workflows. Active. Invoked for specific tasks.

CLAUDE.md tells Claude how to behave. Skills tell Claude what to do for a specific task. They're complementary.

---

## Common Mistakes

- **Making skills too long**: A skill that tries to do 15 things in one invocation becomes unreliable. Keep each skill focused on one well-defined workflow.
- **Not sharing skills via git**: If your best skills live only in `~/.claude/`, your teammates don't have them. Put project skills in `.claude/skills/` and commit them.
- **Reinventing skills that already exist**: Check the available skills list in Claude Code's documentation before building from scratch — many common workflows already have skills.

---

## In This Chapter You Learned:

- Skills are markdown files with YAML frontmatter that define reusable workflows invoked with slash commands
- Project skills in `.claude/skills/` are shared via git — the team skill library is a first-class artifact
- Skills and CLAUDE.md are complementary: CLAUDE.md is passive always-on context; skills are active on-demand workflows
