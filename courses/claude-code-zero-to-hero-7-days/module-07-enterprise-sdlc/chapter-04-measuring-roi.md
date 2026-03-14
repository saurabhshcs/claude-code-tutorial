# Chapter 7.4 — Measuring ROI and Building the Business Case

## The Board Presentation

When Priya presented to TechStart's board, she didn't say "Claude Code is amazing." She said: "In two weeks, our median time-to-PR for new features dropped from 4.2 days to 2.1 days. Our bug escape rate dropped 30%. We spent zero dollars on external contractors for test coverage improvement." The board approved company-wide rollout before she finished her slides.

Numbers move decisions. Here's how to get the numbers.

---

## Metrics That Matter

### Developer Velocity

**What to measure:** Time from ticket creation to PR opened, PR cycle time (open to merge), time spent on code review.

**Baseline:** Pull 90 days of data from Jira/Linear/GitHub before Claude Code adoption.

**With Claude Code:** Same data, 30–60 days after adoption.

**Typical results:** 30–50% reduction in time-to-PR for new features; 20–40% reduction in PR cycle time.

### Code Quality

**What to measure:** Bug escape rate (bugs found in production per sprint), test coverage percentage, number of PR comments requesting changes.

**Note:** These move slower than velocity — plan to measure at 60 and 90 days, not 30.

**Typical results:** 15–30% reduction in bugs requiring hotfixes; test coverage increases as Claude makes writing tests faster.

### Developer Experience

**What to measure:** Developer NPS (quarterly survey), self-reported time on "boring/repetitive tasks" vs. "interesting/creative work."

**How to measure:** A 5-question Likert survey before and after adoption. Include: "How much time do you spend on tasks you find tedious vs. engaging?"

**Typical results:** Developer NPS improves significantly — developers report spending more time on interesting problems.

### Cost Impact

**What to measure:**
- Anthropic API costs per developer per month
- Reduction in contractor/outsourcing spend
- Engineering hours reclaimed (velocity improvement × average hourly cost)
- Hiring delay: if velocity improves 30%, you may defer one hire

**Caution:** Velocity improvements don't linearly translate to fewer headcount. They translate to more output with the same headcount. Frame it as capacity, not replacement.

---

## Building the Business Case Document

Structure for a 1-page business case:

**Problem Statement:** What is the current velocity/quality gap? What does it cost per quarter?

**Proposed Solution:** Claude Code adoption for the engineering team.

**Investment:** Anthropic API cost × number of developers × months. Typical cost: $50–150/developer/month at moderate usage.

**Expected Return (conservative):**
- Velocity improvement: X% → Y additional features shipped per quarter
- Quality improvement: Z% fewer production bugs → estimated customer impact reduction

**Timeline:** 30 days to pilot, 60 days to team-wide adoption, 90 days to first ROI measurement.

**Risk Mitigation:**
- Pilot with a small team first (2–3 developers, 30 days)
- All AI-generated code goes through standard code review
- API cost caps set in Anthropic console

---

## The Pilot Program Design

Don't try to roll out to 120 developers at once. The TechStart model:

**Week 1–2 (Pilot):** 2–3 developers, ideally at different skill levels. They track their time carefully.

**Week 3–4 (Measure):** Collect velocity data, gather qualitative feedback, identify friction points.

**Week 5–6 (Refine):** Update CLAUDE.md, fix the friction points, develop training materials based on real experience.

**Week 7–8 (Expand):** Onboard 10–20 more developers. Train them using the refined materials.

**Month 3 (Scale):** Full rollout with the team CLAUDE.md, skills library, and onboarding playbook in place.

---

## What Success Looks Like at 90 Days

A successful Claude Code adoption at 90 days looks like:
- CLAUDE.md is maintained by the whole team, not just one person
- At least 5 team skills are in `.claude/skills/` and regularly used
- PR descriptions are consistently better (Claude is helping write them)
- New developers are productive in their first week
- There are fewer "how do I do X in this codebase?" Slack messages

It doesn't look like:
- Every developer is using it maximally from day one (adoption is always gradual)
- Claude Code never makes mistakes (it always will — the question is your review process)
- You've eliminated the need for code review (never eliminate code review)

---

## Common Mistakes

- **Measuring too early**: Velocity improvements take 4–6 weeks to appear in the data. Don't declare failure at 2 weeks.
- **Not establishing a baseline before adoption**: Without a pre-adoption baseline, you have nothing to compare against. Collect the data before you start.
- **Attributing all improvement to Claude Code**: Other factors also affect velocity (team changes, tech debt, sprint planning). Be honest in your analysis.

---

## In This Chapter You Learned:

- The metrics that move business decisions are: velocity (time-to-PR), quality (bug escape rate), developer NPS, and cost impact (API cost vs. output gained)
- A pilot program design (2–3 developers, 30 days with careful measurement) is the right structure before full rollout
- 90-day success is a maintained CLAUDE.md, a team skills library, and developers who are productive faster — not perfect adoption from day one
