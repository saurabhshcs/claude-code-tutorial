# Chapter 3.2 — Reading Error Messages with Claude's Help

## Errors Are Information, Not Noise

Most developers read error messages reactively — they scan for a keyword, Google the exact string, and apply the first Stack Overflow answer. This works sometimes. It fails on errors that are context-specific, errors from your own code, and errors that mean something different in your codebase than they do generically.

Claude Code reads error messages analytically: it correlates the error with your code, your dependencies, and your runtime environment simultaneously.

---

## How to Hand Claude an Error

The most effective error-sharing prompt includes four parts:

```
I'm getting this error when I [action that triggers it]:

[full error message and stack trace]

The relevant code is in [file/function]. I'm running [language version, framework, OS].
This error started [when / after what change].
```

Example:

```
I'm getting this error when a user submits the registration form:

ValidationError: 1 validation error for UserCreate
email
  value is not a valid email address (type=value_error.email)

The form submission hits POST /api/users in src/routes/users.py.
I'm running Python 3.11, FastAPI 0.104, Pydantic v2.
This started after upgrading Pydantic from v1 to v2 yesterday.
```

Claude immediately has three hypotheses: Pydantic v2 changed email validation behavior, the input format changed, or the model definition needs updating for v2 syntax. It will check all three against your code.

---

## Categories of Errors Claude Handles Well

### Type and Attribute Errors
```
AttributeError: 'NoneType' object has no attribute 'x'
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```
These errors have a clear null/type safety issue Claude can trace backward through the call chain.

### Import and Dependency Errors
```
ModuleNotFoundError: No module named 'fastapi'
ImportError: cannot import name 'BaseSettings' from 'pydantic'
```
Claude knows package histories, breaking changes across versions, and can identify the correct import path for your installed version.

### Database and ORM Errors
```
sqlalchemy.exc.IntegrityError: UNIQUE constraint failed: users.email
django.db.utils.OperationalError: no such column: users.created_at
```
Claude can trace these to your model definitions, migration history (if visible), and suggest both the fix and a migration if needed.

### Async/Concurrency Errors
```
RuntimeError: This event loop is already running
asyncio.exceptions.CancelledError
```
These are particularly hard to debug without understanding the full async context — Claude can read the call chain and identify where async/sync mixing occurred.

---

## Interpreting Logs with Claude

Error messages are the obvious case. But sometimes the bug hides in logs, not exceptions. Share log snippets the same way:

```
These log lines appear right before a timeout on our payment service.
What do they tell you about what's happening?

[2026-03-14 09:12:01] INFO  Starting transaction txn_8821
[2026-03-14 09:12:01] DEBUG DB pool: 9/10 connections in use
[2026-03-14 09:12:02] DEBUG DB pool: 10/10 connections in use — waiting
[2026-03-14 09:12:32] WARN  Transaction txn_8821 timed out after 30s
```

Claude immediately identifies: connection pool exhaustion. All 10 connections were in use, the transaction couldn't get a connection, and timed out. The real question: why are all connections in use? Claude will ask to see the connection pool configuration and any long-running queries.

---

## The "What Should I Look For?" Pattern

When you don't have a specific error but something feels wrong:

```
Our API response times have degraded from 50ms to 800ms over the last week.
We didn't change any application code. What should I look for to diagnose this?
```

Claude will generate a systematic investigation checklist: database query performance, connection pool settings, external API latency, cache hit rates, infrastructure metrics to check. It gives you a debugging plan, not just a fix.

---

## Common Mistakes

- **Sharing only the error, not the stack trace**: The error message alone often doesn't identify the source. The stack trace tells you the path.
- **Googling the error before sharing with Claude**: Generic search results don't know your codebase. Claude does. Ask Claude first for context-specific errors.
- **Assuming the error location is the bug location**: Stack traces show where an error surfaced, not necessarily where it originated. Claude traces backward; don't stop at the first frame.

---

## In This Chapter You Learned:

- Effective error sharing includes four parts: triggering action, full stack trace, relevant file/runtime, and what recently changed
- Claude handles type errors, import errors, database errors, and async errors particularly well by correlating the error with your specific code
- Log analysis follows the same pattern as error analysis — paste the relevant log section and ask what it reveals
