# Chapter 3.4 — Common Debugging Mistakes (and How to Avoid Them)

## The Mistakes That Cost TechStart Hours

Marcus, TechStart's skeptical senior engineer, eventually became the team's most effective Claude Code user. But his first week was rough. He made the same mistakes most experienced developers make when they first use an AI debugger: they don't trust it enough to give it everything, and they trust it too much to apply fixes blindly.

Here are the mistakes he learned from.

---

## Mistake 1: Giving Claude a Symptom Instead of the Context

**What Marcus did:**
```
Why does my API return 500?
```

**What he should have done:**
```
My API returns 500 on POST /api/v1/payments for users with trial accounts.
Here is the full stack trace: [...]
Here is the relevant code path: [...]
This started after PR #247 was merged yesterday. Here's the diff: [...]
```

A 500 error could have 100 causes. The stack trace, the code path, and the recent change reduce it to 1–3 hypotheses. Give Claude the context it needs to narrow the search.

---

## Mistake 2: Accepting the First Fix Without Verification

Claude proposes a fix. It looks plausible. Marcus approves it without running the tests. The fix solves the immediate error — but introduces a regression in a related code path that wasn't covered by tests.

**The rule:** Every Claude-generated fix must be verified:
1. Run the existing test suite
2. Add a test that specifically covers the bug scenario
3. Confirm the fix doesn't affect adjacent code paths

```
Before we apply this fix: what other code paths call the function you're changing?
Could this fix break any of them?
```

---

## Mistake 3: Debugging in the Wrong Layer

Marcus spent 45 minutes debugging a database timeout error in the application code. Claude kept finding potential issues in the ORM queries. Nothing worked.

Priya looked over and asked: "Did you check if the database server itself is slow?"

The database was running a long migration. Nothing in the application code was broken.

**The rule:** Before debugging application code, rule out infrastructure:
```
Before looking at the application code, help me rule out infrastructure causes.
What should I check at the database server / network / deployment level?
```

---

## Mistake 4: Over-Trusting Claude's Confidence

Claude Code states its analysis confidently even when uncertain. It uses phrases like "the issue is" and "this is caused by" — not "I think" or "possibly." This confident tone can lead you to accept a diagnosis that's actually a guess.

**Signs to be skeptical:**
- The fix is in a location that seems unrelated to the error
- Claude hasn't read the relevant file before proposing the fix
- The explanation doesn't quite match your mental model of the system

**What to do:**
```
How confident are you in this diagnosis? What alternative explanations
could produce the same error? What would you need to see to be certain?
```

Asking Claude to steelman alternative explanations often surfaces the correct one.

---

## Mistake 5: Not Closing the Loop

Marcus would debug a bug with Claude, apply the fix, and move on. Three weeks later, the same class of bug would appear elsewhere. He'd forgotten everything he'd learned.

**The rule:** After every non-trivial debugging session, capture the learning:

```
Summarize what the root cause was, what the fix was, and what the general
pattern is — so I can add this to our team's debugging playbook.
```

Then add it to your team wiki, CLAUDE.md, or a debugging notes file. Claude's institutional memory doesn't persist between sessions — yours does.

---

> **Pro Tip:** The best debugging partners are the ones who say "wait, let me understand this better before we fix it." Be that partner. When Claude rushes to a fix, slow it down with: "Before fixing — explain exactly why this is the root cause, not just a contributing factor."

---

## Common Mistakes Summary

| Mistake | Prevention |
|---------|------------|
| Providing symptoms without context | Always include: full stack trace + recent changes + triggering conditions |
| Accepting fixes without verification | Run tests, add a specific regression test, check adjacent code paths |
| Debugging the wrong layer | Rule out infrastructure before application code |
| Over-trusting confident language | Ask for alternative explanations and confidence level |
| Not capturing the learning | Summarize and document after every non-trivial debug session |

---

## In This Chapter You Learned:

- The five most common debugging mistakes: insufficient context, unverified fixes, wrong layer, over-trust, and no follow-through documentation
- Asking Claude for alternative explanations and confidence levels surfaces better diagnoses than accepting the first answer
- Every debugging session should end with a documented summary — Claude's session memory doesn't persist, but yours should
