# Chapter 7.2 — Team Collaboration with Claude Code

## The Shared Artifact: CLAUDE.md

When TechStart scaled from 12 to 30 developers, Priya's most important contribution wasn't the training she ran. It was the CLAUDE.md she had written and iterated on for two weeks. Every new developer who joined had Claude Code working correctly from their first day — without Priya having to onboard them personally.

The shared CLAUDE.md is your team's most important Claude Code collaboration artifact.

---

## The Team CLAUDE.md Lifecycle

CLAUDE.md should be treated like code — reviewed, iterated, and maintained:

**Week 1:** One developer creates the initial CLAUDE.md based on what Claude keeps getting wrong.

**Month 1:** Every developer adds to CLAUDE.md when Claude produces something they had to correct repeatedly. PRs to CLAUDE.md are reviewed by the team.

**Ongoing:** CLAUDE.md evolves with the project. When you adopt a new testing framework, add it. When you discover a pattern Claude always gets wrong, add a rule. When an old rule no longer applies, remove it.

**Governance:** Treat CLAUDE.md changes like any other configuration change — they affect every developer's AI interactions. Major changes should be discussed before merging.

---

## Onboarding New Developers

Claude Code changes the developer onboarding experience:

**Traditional onboarding:** New developer spends 3 days reading docs, asking questions, and making "new developer" mistakes in their first PRs.

**With Claude Code:** New developer runs `claude` and asks: "Orient me in this codebase. What's the architecture? What are the conventions? Where should I start for my first ticket?"

Claude reads CLAUDE.md, reads the codebase structure, and gives the new developer a personalized orientation. Not a replacement for human onboarding — a force multiplier that makes the human conversations more productive.

**Day 1 script for new developers:**
```
What is this project? Give me a 5-minute orientation.
I'm working on ticket TECH-234. Where should I start and what files will I need to touch?
What are the most important conventions I should follow in my first PR?
```

---

## Avoiding Claude Code Conflicts in Collaborative Work

**Problem:** Two developers are Claude-Code-ing in the same codebase simultaneously. Developer A's Claude edits `auth.py`. Developer B's Claude edits `auth.py` 30 seconds later. Classic merge conflict.

**Solution:** The same practices that prevent human conflicts prevent Claude Code conflicts:
- Feature branches per developer per task
- Small, frequent commits (Claude Code encourages this)
- Daily pulls from main before starting new work
- PR reviews before merge — Claude's changes go through the same review gate as human changes

**Specific Claude Code tip:** Ask Claude to check for conflicts before editing shared files:
```
Before editing auth.py, check git status and confirm nobody else is currently
modifying this file. If there are recent commits to this file in the last 2 hours,
tell me before making changes.
```

---

## The Skill Library as Team Knowledge

Your `.claude/skills/` directory is the team's encoded knowledge base. Skills encode:
- How to run a proper PR review at your company
- How to scaffold a new microservice following your architecture
- How to generate release notes for your release format
- How to run the deployment checklist

Every time a senior developer documents a workflow as a skill, that workflow becomes available to every junior developer on the team. The skill library is how senior engineering judgment scales.

**Governance:** New skills should be PR'd and reviewed like any other code. A skill that encodes wrong conventions will propagate those conventions to everyone.

---

## Common Mistakes

- **Not reviewing CLAUDE.md changes in PRs**: An unreviewed CLAUDE.md change can silently alter Claude Code's behavior for the entire team.
- **Each developer having their own CLAUDE.md conventions but not sharing them**: If a developer discovers a useful rule, it should go in the shared project CLAUDE.md immediately, not just in their global file.
- **Letting Claude Code skip code review**: Claude's output is code. It goes through the same PR review process as human-written code. Autopiloting Claude Code changes to main without review is a governance failure.

---

## In This Chapter You Learned:

- CLAUDE.md is the team's primary collaboration artifact — it makes Claude Code behavior consistent and scalable across all developers
- New developer onboarding with Claude Code shifts from "read docs for 3 days" to "ask Claude to orient you and get productive in hours"
- The `.claude/skills/` library is how senior engineering judgment is democratized to junior developers — skills are team knowledge encoded as commands
