# Module 4 Quiz — Agentic Workflows & Multi-Step Tasks

*Answer all five questions before checking the answer key.*

---

**Question 1**

During Plan Mode execution, Claude Code is about to modify `shared_auth.py` — a file used by both the payments and notification services. You didn't realize this file was in scope when you approved the plan. What should you do?

A) Let Claude proceed — it likely knows what it's doing if it identified the file
B) Press ESC to interrupt, discuss the impact with your team, then revise the plan before continuing
C) Use `/clear` to cancel the session and start over with a more restricted prompt
D) Wait until Claude is done, then use `git revert` to undo the shared file change

---

**Question 2**

Which of the following tasks is MOST appropriate for Plan Mode?

A) Renaming a single variable across one file
B) Fixing a one-line null check
C) Refactoring the authentication module from sessions to JWT across 15 files
D) Adding a comment to a function

---

**Question 3**

Priya asks Claude Code to commit changes at the end of a 2-hour coding session. What is the RISK of this approach compared to committing incrementally?

A) Claude cannot stage files effectively in large sessions
B) One giant commit is harder to review, impossible to partially revert, and pollutes git history
C) Claude's commit messages are less accurate for larger changesets
D) Large commits exceed GitHub's file size limits

---

**Question 4**

A developer notices Claude Code is taking much longer than expected on one step of a plan. What is the MOST appropriate response?

A) Kill the process immediately and restart
B) Wait patiently — all long tasks eventually complete
C) Press ESC after the current tool call, ask Claude what it's doing and why it's taking long, then decide whether to continue
D) Increase the timeout settings in Claude Code configuration

---

**Question 5**

What is the primary purpose of adding explicit checkpoints in a Plan Mode plan (e.g., "pause after step 5 and show a summary")?

A) To slow Claude down so it makes fewer mistakes
B) To allow the developer to review intermediate state, catch unexpected scope changes, and decide whether to continue before Claude proceeds further
C) To give Claude time to re-read files it may have forgotten
D) To create automatic git commits at each pause point

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **B** | Interrupt, evaluate the impact, revise the plan. This is exactly the scenario Plan Mode is designed to catch. ESC stops Claude cleanly after the current tool call completes. |
| 2 | **C** | Multi-file refactors with architectural impact are the prime use case for Plan Mode. Single-file, single-change tasks don't need it. |
| 3 | **B** | One giant commit at the end is opaque in git log, impossible to partially revert (you'd have to cherry-pick individual file changes), and makes code review painful. Incremental commits are the professional standard. |
| 4 | **C** | Interrupt, ask what's happening, then decide. A step taking too long often indicates Claude is looping or has hit an unexpected situation it should surface to you. |
| 5 | **B** | Checkpoints are review gates — they let you verify intermediate state before Claude continues further. They're especially valuable for long tasks where scope can drift. |

---

**Score:**
- 5/5 — You're ready to direct agentic workflows confidently — move to Module 5
- 3–4/5 — Review the Plan Mode and long-running task chapters
- 0–2/5 — Re-read the agentic workflow chapters before continuing
