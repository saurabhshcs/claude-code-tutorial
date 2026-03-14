# Module 3 Quiz — Debugging & Testing with Claude Code

*Answer all five questions before checking the answer key.*

---

**Question 1**

A developer gets `AttributeError: 'NoneType' object has no attribute 'split'` on line 89 of their code. What information should they provide to Claude Code for the most effective debugging session?

A) The error message and line 89 of the file
B) The full stack trace, the triggering action, the relevant files in the call chain, and any recent changes
C) The full file contents and the error message
D) The error message, their Python version, and their operating system

---

**Question 2**

Priya wants to ensure tests cover the exact business rule: "Transactions under $0.50 must be rejected." Which test generation prompt is MOST effective?

A) "Write tests for the transaction validation function."
B) "Write a comprehensive test suite covering all edge cases in payments.py."
C) "Write a pytest test that sends amount=0.49 and verifies ValueError is raised, and a test that sends amount=0.50 and verifies it succeeds."
D) "Write tests that achieve 90% code coverage on the payments module."

---

**Question 3**

After Claude Code proposes a bug fix, what should a developer do BEFORE approving the edit?

A) Apply the fix immediately to avoid losing context
B) Ask Claude to explain what other code paths call the function being changed, then run the existing test suite after applying
C) Create a new branch, apply the fix, then merge to main
D) Search for the same fix on Stack Overflow to verify it's a known pattern

---

**Question 4**

A developer notices that Claude Code stated its diagnosis very confidently: "The issue IS a missing null check in user.py line 34." But the explanation doesn't quite match their understanding of the code. What is the BEST response?

A) Accept the diagnosis — Claude Code is highly accurate and confident statements indicate certainty
B) Ask Claude to explain what alternative causes could produce the same error and what evidence would confirm the diagnosis
C) Start a new session and describe the bug differently to get a second opinion
D) Apply the fix anyway and see if it resolves the error in production

---

**Question 5**

What is the key difference between test-driven prompting and standard test generation with Claude Code?

A) Test-driven prompting generates tests automatically without any developer input
B) Test-driven prompting asks Claude to write tests first that define the expected behavior, then write implementation code to pass those tests
C) Test-driven prompting is slower and produces fewer tests than standard generation
D) Test-driven prompting only works for unit tests, not integration tests

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **B** | Effective debugging requires: full stack trace (not just one line), the triggering action, the relevant call chain, and recent changes. Python version and OS are secondary for application logic errors. |
| 2 | **C** | Option C specifies the exact boundary value (0.49 fails, 0.50 succeeds) — this directly tests the business rule. Options A and B are too vague; D (coverage %) doesn't ensure the right cases are tested. |
| 3 | **B** | Check adjacent code paths before applying, then run the test suite after. Applying immediately risks missing side effects. Stack Overflow verification adds no value for context-specific fixes. |
| 4 | **B** | When Claude's confident diagnosis doesn't fit your mental model, ask for alternative explanations. Claude's confident tone doesn't indicate certainty — asking for alternatives often surfaces the correct diagnosis. |
| 5 | **B** | Test-driven prompting reverses the order: tests define the contract first, then implementation follows. This ensures the implementation is tested against intent, not against its own behavior. |

---

**Score:**
- 5/5 — Excellent debugging instincts — move to Module 4
- 3–4/5 — Review the chapters on verification and prompt specificity
- 0–2/5 — Re-read the debugging workflow chapters before continuing
