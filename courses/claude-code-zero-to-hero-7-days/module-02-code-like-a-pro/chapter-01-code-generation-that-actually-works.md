# Chapter 2.1 — Code Generation That Actually Works

## Arjun vs Meena

Arjun types: *"Write a function to validate email addresses."*

Claude generates a 150-line class with regex validation, DNS lookup, MX record checking, disposable email domain blocking, and three configurable options. Arjun pastes it in, spends 30 minutes integrating it, then realizes he only needed `return '@' in email`.

Meena types: *"Write a single Python function `is_valid_email(email: str) -> bool` that checks if the string contains exactly one @ with non-empty local and domain parts. No external libraries. Under 10 lines."*

Claude generates exactly that. She pastes it, moves on.

Same tool. Completely different outcomes. The difference is not Claude — it's the prompt.

---

## The Anatomy of a Good Code Generation Prompt

The best code generation prompts share a structure. Think of it as four layers:

### Layer 1: Outcome (What)
State what you need specifically — function name, return type, what it does.

❌ "Write something that handles user auth"
✅ "Write a function `verify_jwt_token(token: str) -> dict | None` that..."

### Layer 2: Constraints (How)
Tell Claude what NOT to do. This is the layer most beginners skip.

- "No external libraries"
- "Under 20 lines"
- "Follow the existing error handling pattern in this file"
- "Don't use classes — this should be a standalone function"
- "Match the code style of the functions already in this module"

### Layer 3: Context (Why)
Give Claude the information it needs to make good decisions.

- "This is called from a hot path — performance matters more than readability"
- "This function will be tested with pytest — include type hints"
- "Junior developers will maintain this — prioritize clarity over cleverness"

### Layer 4: Examples (Show)
When behavior is hard to describe, show Claude an example.

- "Input: `['a', 'b', 'c']` should return `{'a': 0, 'b': 1, 'c': 2}`"
- "Use the same pattern as `process_payment()` in this same file"

---

## Iteration Is Normal

First-generation code from Claude is often 80% right. The remaining 20% is where you add your engineering judgment. This is not a failure of the tool — it's the workflow.

**Pattern for iteration:**
1. Generate with a specific prompt
2. Read the output critically
3. Identify what's wrong (too complex? wrong pattern? missing edge case?)
4. Refine the prompt with the specific feedback

Example of refinement:
```
> "This is correct but uses a class when I only needed a function.
   Rewrite it as a standalone function with the same logic."
```

You don't need a perfect prompt on the first try. You need to know how to iterate.

---

## Leveraging Existing Code as a Pattern

One of Claude Code's most powerful generation features: it can read your existing code and match its patterns exactly.

```
Generate a new route handler for GET /api/v2/invoices/{id}. Follow the exact
same pattern as the GET /api/v2/payments/{id} handler in src/routes/payments.js —
same error handling, same response format, same middleware usage.
```

Claude reads `payments.js`, identifies the pattern, and replicates it for invoices. No style inconsistency. No pattern drift. This is how Claude Code helps maintain codebases at scale.

---

## Common Mistakes

- **Asking for too much in one prompt**: "Build me a complete authentication system" — Claude will generate something, but it won't match your architecture. Break it down: function by function, file by file.
- **Skipping the constraints layer**: Without constraints, Claude defaults to comprehensive and defensive. Sometimes that's right. Usually you want minimal.
- **Not specifying the language or framework**: In a multi-language repo, always specify. *"Write this in Python using FastAPI, not Flask"* beats *"write this in Python."*

---

## In This Chapter You Learned:

- Effective code generation prompts have four layers: Outcome, Constraints, Context, and Examples — most beginners only use the first
- Iteration is a normal part of the workflow — refine the prompt with specific feedback rather than accepting suboptimal output
- Asking Claude to match existing patterns in your codebase produces consistent, maintainable code
