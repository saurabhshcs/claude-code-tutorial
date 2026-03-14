# Applied Lab 7 — Build Your Adoption Plan

## Overview

This lab has no code. It's a structured planning exercise — the most important planning you can do after completing this course. You'll design a realistic, specific 30-day Claude Code adoption plan for your real team or organization.

**Estimated time:** 45–60 minutes

**What you'll produce:** A 30-day adoption plan document that you could actually execute.

---

## Part 1: Assess Your Starting Point (15 minutes)

Answer these questions honestly:

### Your Team

1. How many developers are on your team?
2. What is the current average time-to-PR for a new feature (in days)?
3. What percentage of code has test coverage today?
4. How would you rate your team's openness to new tools? (1–10, 10 = very open)
5. Who are the 2–3 developers most likely to be early adopters?

### Your Codebase

6. What languages and frameworks does your codebase use?
7. What are the 3 most important conventions new developers always get wrong?
8. What repetitive tasks do your developers complain about most?
9. Are there any sensitive files or directories that should be in `.claudeignore`?

### Your Organization

10. What approval is required to adopt a new paid tool?
11. Who is your decision-maker for this?
12. What would make this decision maker say yes? (cost savings? velocity? quality?)

---

## Part 2: Design the 30-Day Plan (20 minutes)

Using your answers, complete this template:

```markdown
# Claude Code 30-Day Adoption Plan: [Your Team Name]

## Pilot Team (Week 1-2)
- Participants: [names or roles — 2-3 people]
- Reason selected: [why these specific people]
- Measurement method: [how will you track their time and output?]

## Week 1: Setup
- [ ] Install Claude Code for pilot participants
- [ ] Draft initial CLAUDE.md covering: [list 5 most important conventions]
- [ ] Set up .claudeignore for: [list sensitive directories]
- [ ] Daily 15-minute check-in to capture friction points

## Week 2: Measurement
- [ ] Pilot participants log time on feature tickets
- [ ] Compare to their previous 2-week average
- [ ] Collect qualitative feedback: what worked, what didn't?
- [ ] Identify 3 conventions to add to CLAUDE.md

## Week 3-4: Expand to [N] developers
- Training format: [lunch & learn? 1:1 pairing? video walkthrough?]
- Success criterion: [what does "they're using it effectively" look like?]
- First team skill to create: [/skill-name — what would it do?]

## Month 2: Full Team
- Rollout completion date: [date]
- CLAUDE.md review cadence: [monthly? quarterly?]
- Skills library goal: [how many skills by month 2?]

## Metrics I Will Track
| Metric | Baseline (today) | 30-day target | 90-day target |
|--------|-----------------|---------------|---------------|
| Time-to-PR (avg days) | | | |
| Test coverage % | | | |
| Developer NPS | | | |
| Bugs per sprint | | | |

## Budget
- Developers: [N]
- Estimated monthly API cost: $[N × $80 estimate]
- Approval needed from: [name/role]
- How I'll justify the cost: [one sentence]
```

---

## Part 3: Write Your CLAUDE.md First Draft (10 minutes)

Based on your answers in Part 1, write the first draft of your team's CLAUDE.md right now:

Ask Claude Code to help:

```
Based on the following project characteristics, help me write a CLAUDE.md.
I want it under 100 lines, focused on non-obvious conventions only.

[paste your answers from Part 1]
```

Review, edit, and save the draft. Even if you can't deploy it this week, having it written is the first step.

---

## Part 4: The Decision-Maker Pitch (5 minutes)

Write 3 sentences you would say to your manager or CTO to make the case for this adoption:

1. **The problem sentence**: "Today, our developers spend X hours per week on [specific tedious task] that Claude Code can automate."
2. **The evidence sentence**: "TechStart saw a 40% velocity improvement in 2 weeks — our team is similar in size and tech stack."
3. **The ask sentence**: "I'd like to run a 30-day pilot with 3 developers at approximately $[cost]/month — here's what we'd measure."

Write yours. Practice saying them out loud.

---

## Reflection

After completing the lab:

1. What is the single biggest barrier to Claude Code adoption at your company?
2. What's the first skill you would build for your team?
3. If you could only give one piece of advice to your team's first Claude Code user, what would it be?

---

## Success Criteria

This lab is complete when:
- [ ] You have a specific pilot team (real names/roles, not hypothetical)
- [ ] You have a written 30-day plan with actual dates
- [ ] You have a CLAUDE.md first draft for your project
- [ ] You have baseline metrics for at least 2 of the 4 measurements
- [ ] You can deliver the 3-sentence decision-maker pitch confidently
