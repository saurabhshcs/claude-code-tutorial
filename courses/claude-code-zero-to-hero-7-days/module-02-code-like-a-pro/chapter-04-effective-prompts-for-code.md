# Chapter 2.4 — The Art of Writing Effective Prompts for Code

## The Secret Meena Knew

When Priya asked Meena why her prompts worked so well, Meena said: "I write prompts the way I'd write a ticket for a very good contractor. Not a junior dev who needs hand-holding, and not a mind-reader. A professional who'll execute exactly what I specify — and ask if something is unclear."

That framing unlocks everything.

---

## Three Proven Prompt Patterns

### Pattern 1: Constraint-First

Lead with what you DON'T want before describing what you do want. This forces Claude into a narrower solution space immediately.

```
Without adding any dependencies or changing the function signature,
add input validation to validate_payment_amount() in src/payments.py.
The function should raise ValueError with a descriptive message
if amount is negative or exceeds 100000.
```

The constraints come first: no new dependencies, no signature change. Then the behavior. Then the error format.

### Pattern 2: Example-Driven

When the behavior is easier to demonstrate than describe, show Claude an example.

```
Refactor the logging calls in src/api.py to use structured logging.
Current format:
  logger.info(f"User {user_id} logged in")
Target format:
  logger.info("user_login", user_id=user_id, timestamp=datetime.utcnow().isoformat())
Apply this pattern to all logging calls in the file.
```

Claude now has an unambiguous before/after to replicate across the file.

### Pattern 3: Role-Based

When you need Claude to apply a specific lens — security, performance, accessibility — give it a role.

```
Acting as a security engineer reviewing this for OWASP Top 10 vulnerabilities,
identify all SQL injection risks in src/db/queries.py and fix them using
parameterized queries. Explain each vulnerability before fixing it.
```

The role primes Claude to prioritize security reasoning over other concerns (performance, brevity, etc.).

---

## The "Explain Then Act" Pattern

For complex or risky changes, always ask Claude to explain its plan before executing:

```
Before making any changes, describe:
1. What files you'll modify and why
2. What each change will do
3. What could go wrong and how you'll handle it
Then wait for my approval before proceeding.
```

This is essentially a manual Plan Mode (the automated version is covered in Module 4). It catches misunderstandings before they become file changes.

---

## Calibrating Verbosity

Claude's default response length is calibrated to be thorough. Sometimes you want concise:

```
Fix the bug. No explanation needed — just show me the diff.
```

Sometimes you want verbose:

```
Walk me through every change you made and why, so I can explain it in the PR description.
```

Match the verbosity to the task. For quick fixes, suppress the explanation. For learning or PR descriptions, encourage it.

---

## Prompting for Code Quality

Claude defaults to "working code." You can raise the bar explicitly:

```
Generate a Python function to parse CSV files. Requirements:
- Full type hints (Python 3.10+ syntax)
- Handles empty files, malformed rows, and missing headers gracefully
- Uses a generator pattern for memory efficiency on large files
- Includes a docstring in Google format
- 100% compatible with pytest — I'll be writing tests against this
```

Every requirement in that prompt eliminates a class of output Claude might otherwise have generated.

---

## When Prompts Fail: The Feedback Loop

Even with good prompts, Claude sometimes misses. The recovery pattern:

1. **Don't start over** — continue in the same session; Claude has your file context
2. **Diagnose first** — say what was wrong, not just "try again"
3. **Narrow the constraint** — add the missing constraint explicitly

Example recovery:
```
Close — but the function is modifying the input list in place instead of
returning a new one. The original list must remain unchanged.
Fix just that aspect; everything else is correct.
```

This is faster than restarting and produces better results.

---

## Common Mistakes

- **One-word prompts in a complex codebase**: "Refactor" — refactor what? To what pattern? What should stay the same? Give Claude enough to make decisions aligned with yours.
- **Asking for subjective improvements without a standard**: "Make it cleaner" means different things to different engineers. Specify: "Reduce nesting depth to max 2 levels using early returns."
- **Conflicting constraints**: "Make it fast AND make it readable AND keep it under 10 lines" — sometimes these conflict. Know your priority order and say it explicitly.

---

## In This Chapter You Learned:

- Three proven prompt patterns: Constraint-First (lead with what you don't want), Example-Driven (show before/after), and Role-Based (give Claude a professional lens)
- The "Explain Then Act" pattern catches misunderstandings before they become file changes
- When a prompt misses, diagnose specifically what was wrong and add the missing constraint — don't just say "try again"
