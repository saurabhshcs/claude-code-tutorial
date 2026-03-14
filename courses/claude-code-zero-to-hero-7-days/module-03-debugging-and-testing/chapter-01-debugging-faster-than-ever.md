# Chapter 3.1 — Debugging Faster Than Ever Before

## The 90-Second Root Cause

Priya pasted TechStart's payment error into Claude Code:

```
TransactionError: Invalid currency conversion at payments/processor.py:147
  amount_in_cents = int(amount * 100)
  File "payments/processor.py", line 147, in process_transaction
AttributeError: 'NoneType' object has no attribute 'strip'
```

She added: *"This is happening on ~3% of transactions. Find the root cause."*

Claude read `processor.py`, traced the call chain backward, found that `amount` was being populated from `request.get('payment_amount')` without a null check, and identified that the mobile app was sometimes sending `payment_amount: null` for free trial conversions. Root cause: a missing null check four function calls upstream from where the error surfaced. Fix: 3 lines.

The team had been reading that stack trace for two hours. Claude solved it in 90 seconds — not because it's smarter, but because it can read the entire call chain at once.

---

## The Debugging Workflow

### Step 1: Provide the Full Error

Don't summarize the error. Paste the complete stack trace, including:
- The exact error message
- The full traceback (not just the last frame)
- Any relevant log lines before the error

```
I'm seeing this error in production. Here's the full stack trace:
[paste complete output]
```

### Step 2: Give Claude the Context It Needs

Tell Claude what you know:
- When did this start? (After a deploy? After a config change?)
- How often does it happen? (Always? On specific inputs? Randomly?)
- What changed recently? (Even if you think it's unrelated)

```
This started appearing after yesterday's deploy. It only happens for users
with free trial accounts, not paid accounts. We didn't intentionally change
anything in the payment flow.
```

### Step 3: Ask for Root Cause, Not a Fix

There's an important order here: understand first, fix second.

```
Don't fix anything yet. First, trace the root cause of this error and explain
it in plain language so I can understand it before we change any code.
```

This prevents Claude from fixing a symptom while the underlying cause remains.

### Step 4: Validate the Diagnosis

Before applying a fix, sanity-check Claude's reasoning:

```
You said the null check is missing in process_payment(). But that function
is also called by the refund workflow — would your proposed fix affect refunds?
```

Claude will re-examine its analysis with your constraint in mind. This collaborative back-and-forth catches the edge cases that a quick automated fix would miss.

### Step 5: Apply the Minimal Fix

Once you understand and agree with the diagnosis:

```
Apply the minimal fix needed. Don't add any defensive programming beyond
what's needed to solve this specific null check issue.
```

---

## When Claude Gets It Wrong

Claude's diagnosis is usually right. When it isn't, the tell-tale sign is a fix that doesn't address what you described. Signs Claude may have the wrong root cause:

- The fix touches only one location when you've seen the error in multiple places
- The explanation doesn't match what you know about the codebase
- Claude references a function that you know doesn't run in this code path

If this happens:

```
I don't think that's the right root cause. Here's additional context:
[share what you know that contradicts the diagnosis]
What other possibilities should we consider?
```

---

## Common Mistakes

- **Pasting only the last line of the stack trace**: The last line is where the error surfaced, not where it originated. Always paste the full trace.
- **Asking for a fix before understanding the cause**: If Claude fixes the wrong thing, you've changed production code for no reason. Understand first.
- **Not telling Claude what changed recently**: Relevant context about recent changes dramatically narrows the search space.

---

## In This Chapter You Learned:

- The debugging workflow: provide full error → give context → ask for root cause first → validate → apply minimal fix
- Claude can trace call chains across multiple files simultaneously — give it the full stack trace, not just the error message
- When Claude's diagnosis seems wrong, share contradicting knowledge and ask it to reconsider rather than just accepting the first answer
