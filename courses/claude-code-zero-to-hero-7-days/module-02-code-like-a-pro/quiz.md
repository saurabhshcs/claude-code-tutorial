# Module 2 Quiz — Code Like a Pro

*Answer all five questions before checking the answer key.*

---

**Question 1**

Meena asks Claude: *"Without adding any imports, add input validation to `calculate_discount()` in `pricing.py`. The function should raise `ValueError` if discount is not between 0 and 100."* Which prompt pattern is Meena using?

A) Example-driven — she's showing Claude what the output should look like
B) Role-based — she's giving Claude a specific professional perspective
C) Constraint-first — she leads with what NOT to do before describing the behavior
D) Explain-then-act — she's asking Claude to plan before executing

---

**Question 2**

A developer needs to rename the variable `usr` to `user` in a 500-line file. The variable appears 34 times. Which approach should they use?

A) Write — rewrite the entire file with the rename applied
B) Edit with replace_all — make all 34 occurrences in a single Edit operation
C) Edit without replace_all — make 34 individual Edit calls for safety
D) Bash with sed — use a shell command for reliability on large files

---

**Question 3**

During a long Claude Code session involving reading 15 large files, you notice Claude's answers are getting less precise and it seems to have forgotten facts it mentioned earlier. What is the most likely cause?

A) The API key has expired and Claude is running in degraded mode
B) Claude's context window is filling up, reducing the quality of recent reasoning
C) The model version changed mid-session
D) Too many tool calls triggered a rate limit

---

**Question 4**

A developer wants Claude to fix a bug but the first attempt changes more than intended — Claude also "improved" three unrelated functions. What is the BEST way to prevent this on the next attempt?

A) Use `/clear` and start a completely new session
B) Add the constraint "Only change what is necessary to fix this bug — make no other modifications" to the prompt
C) Switch to a less capable model that won't proactively improve code
D) Ask Claude to explain the bug first, then tell it to fix it in a second prompt

---

**Question 5**

Which of the following correctly describes when to use Write vs Edit for file changes?

A) Write is for small changes; Edit is for large changes
B) Write is for creating new files or complete rewrites; Edit is for targeted changes to existing files
C) Edit is preferred for new files because it preserves git history; Write clears it
D) Write should always be used because it produces a cleaner diff than Edit

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **C** | Constraint-first — she leads with "without adding any imports" (the constraint) before describing the validation behavior (the outcome). |
| 2 | **B** | Edit with replace_all handles all occurrences in one operation, producing a single reviewable diff. A whole-file Write is harder to review; individual Edits are tedious and error-prone; sed bypasses Claude's safety checks. |
| 3 | **B** | Context window saturation is the most common cause of quality degradation in long sessions. Use `/clear` and restart with a focused prompt. |
| 4 | **B** | Adding an explicit constraint is the direct fix. Claude respects "make no other modifications" — it prevents the helpful-but-unwanted behavior. `/clear` is more disruptive than necessary. |
| 5 | **B** | Write creates or completely overwrites; Edit makes targeted string replacements. Edit is the default for existing files; Write is for new files or structural rewrites. |

---

**Score:**
- 5/5 — Excellent — you've internalized the prompting patterns
- 3–4/5 — Review the missed chapters, especially the prompt patterns section
- 0–2/5 — Re-read Module 2 before continuing — these patterns are foundational for all remaining modules
