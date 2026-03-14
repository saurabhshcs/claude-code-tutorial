# Chapter 3.3 — Writing Tests the Right Way with Claude Code

## The Test Coverage Trap

Claude Code can generate test files instantly. The trap is accepting test generation without thinking about what's actually being tested. A test file with 20 tests that all test the happy path is worse than 5 tests that cover the critical edge cases — it creates a false sense of security.

Good test generation with Claude Code starts with you defining what matters, not with Claude deciding.

---

## The Right Prompt for Test Generation

Weak test generation prompt:
```
Write tests for the payments module.
```

This produces: happy path tests, obvious edge cases, and a reasonable coverage percentage. It misses: the edge cases specific to YOUR business logic.

Strong test generation prompt:
```
Write pytest tests for process_payment() in src/payments.py. Cover:

1. Happy path: valid amount, valid currency, successful charge
2. Edge cases from the business rules:
   - amount exactly at the $0.50 minimum (should succeed)
   - amount below $0.50 (should raise ValueError)
   - amount exactly at the $10,000 maximum (should succeed)
   - amount above $10,000 (should raise ValueError)
3. Error conditions:
   - payment gateway timeout (mock requests.post to raise Timeout)
   - gateway returns 402 decline (should raise PaymentDeclinedError)
   - null amount passed (should raise TypeError)

Use pytest fixtures for the mock gateway. Each test should assert
both the exception type AND the exception message content.
```

The second prompt produces tests that actually protect your production system.

---

## Test-Driven Prompting

One of Claude Code's most underused patterns: describe the tests FIRST, then ask it to write code that passes them.

```
I want you to first write failing tests for a function called
`calculate_prorated_charge(days_used: int, monthly_amount: float) -> float`
that calculates a prorated subscription charge. The tests should cover:
- Full month (30 days): returns full monthly_amount
- Half month (15 days): returns monthly_amount / 2
- Zero days: returns 0.0
- Negative days: raises ValueError
- Days > 30: raises ValueError

Write the tests first. Then I'll ask you to write the function to pass them.
```

This is test-driven development with Claude Code as the implementation engine. You define the contract; Claude implements it.

---

## Generating Tests for Existing Code

When you have existing code and need test coverage:

```
Read src/auth/jwt.py and generate a comprehensive pytest test file.
Focus especially on:
- Token expiration edge cases (expires in 1 second, already expired)
- Malformed tokens (truncated, wrong signature, missing claims)
- The refresh flow — especially what happens when both access and refresh tokens are expired simultaneously
```

Asking Claude to "focus especially on" guides it toward the high-value tests, not just the obvious ones.

---

## Integration vs Unit Tests

Be explicit about which type you need:

**Unit test prompt:**
```
Write unit tests for validate_user_input() using pytest. Mock all external
dependencies (database calls, external API calls). Test only this function's logic.
```

**Integration test prompt:**
```
Write integration tests for the POST /api/v1/users endpoint using FastAPI's
TestClient. Use a real SQLite in-memory database — don't mock the database layer.
Test the full request-to-database flow.
```

Claude will honor the distinction when you make it explicit. Without the instruction, it defaults to unit tests (faster, more isolated).

---

## When Tests Fail After Generation

Claude generates tests that should work with the code as it exists. If tests fail immediately:

1. Paste the exact failure output
2. Say which tests passed and which failed
3. Ask whether the fix is in the test or the code

```
3 out of 8 tests are failing. Here's the output:
[paste pytest -v output]

For each failing test: is the test wrong, or does it reveal a real bug?
```

Claude will diagnose each failure individually and propose fixes for the tests and/or the code as appropriate.

---

## Common Mistakes

- **Accepting tests without checking what they assert**: A test that only checks `response.status_code == 200` without checking the response body is nearly worthless for catching bugs.
- **Generating tests after the fact with no specific cases in mind**: "Write tests for this module" produces coverage, not safety. Define the cases first.
- **Not mocking the right boundaries**: Unit tests that make real HTTP calls or database queries are slow and flaky. Be explicit about what to mock.

---

## In This Chapter You Learned:

- Strong test prompts specify exact business-rule edge cases — don't let Claude decide what matters without guidance
- Test-driven prompting (tests first, then implementation) is one of Claude Code's most powerful underused patterns
- When generated tests fail immediately, paste the output and ask Claude to diagnose whether the fix belongs in the test or the code
