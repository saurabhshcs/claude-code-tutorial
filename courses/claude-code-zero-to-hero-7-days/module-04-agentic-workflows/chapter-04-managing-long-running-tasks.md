# Chapter 4.4 — Managing Long-Running Tasks Safely

## The Refactor That Took 40 Minutes

Priya gave Claude Code its biggest task of the week: "Refactor the entire authentication module from sessions to JWT. It touches 23 files." She used Plan Mode, reviewed the 12-step plan with the team, made two adjustments, and approved.

Claude started. For 40 minutes it read files, made edits, ran tests, fixed test failures, updated documentation. Priya watched the output scroll, occasionally reading tool calls to confirm they matched the plan.

Then Claude stopped: "Step 8 requires modifying `shared_auth.py` which is imported by both the payments and the notification service. The plan says to modify it, but I want to confirm — should I proceed, knowing this will affect both services?"

Priya had forgotten about the notification service. She interrupted the task, discussed it with the team, and updated the approach. The refactor took an extra hour but landed without breaking the notification service.

That mid-task checkpoint saved TechStart from a production incident.

---

## Staying in Control of Long Tasks

The key behaviors for maintaining control during agentic execution:

### 1. Watch the Tool Calls, Not Just the Final Output

Claude shows you every action it takes. For long tasks, it's tempting to look away and wait for the result. Don't. Spot-check tool calls as they happen:

- Are the files being edited the ones you expected?
- Do the bash commands look correct?
- Are there any unexpected deletions or scope expansions?

You can interrupt at any point with `ESC` or `Ctrl+C`. Claude will stop after the current tool call completes.

### 2. Set Checkpoints in the Plan

When you review a Plan Mode plan, add explicit checkpoints:

```
After step 5 (updating all route handlers), pause and show me a summary
of everything changed so far before proceeding to step 6.
```

Claude will stop mid-execution and give you a progress report. You can review, ask questions, and decide whether to continue.

### 3. Limit Scope Explicitly

For very large tasks, break them into sessions rather than trying to do everything at once:

```
Today's session: only refactor the authentication module (src/auth/).
Don't touch any files outside that directory even if you think they need changes.
We'll handle the downstream updates in a separate session.
```

This keeps each session reviewable and reversible.

---

## When to Interrupt

**Interrupt immediately if:**
- Claude is editing a file you didn't intend to include in scope
- A bash command looks wrong or unfamiliar
- Claude is about to run `git push` to main
- A proposed edit is in a function that you know is used differently than Claude thinks

**Consider interrupting if:**
- Claude's approach is technically correct but doesn't match your team's architectural style
- The scope has grown beyond what you planned
- A step is taking much longer than expected (may indicate Claude is looping)

**Don't interrupt just because:**
- It's taking a long time (complex tasks take time)
- Claude is reading files you don't think it needs (it may be verifying)
- The approach is different from what you'd do manually (different doesn't mean wrong)

---

## Recovering from a Mid-Task Interruption

When you interrupt a long task, Claude's state is preserved in the session. You can:

```
I interrupted at step 7. Here's what I want to change about the remaining steps:
[your changes]
Should we continue from where we left off?
```

Claude will resume from the interruption point with your revised instructions. Note: if the session was cleared (`/clear`) or ended, you'll need to re-orient Claude about what was completed.

---

## Using git as a Safety Net

For long, complex tasks, commit after each major phase. This gives you checkpoints you can roll back to:

```
We've completed the route handler updates. Commit this phase before we
move to updating the tests.
```

If something goes wrong in phase 2, you can roll back to the phase 1 commit and try a different approach without losing all the earlier work.

---

> **Pro Tip:** For critical production refactors, run Claude Code in a git worktree or separate branch, review the full diff before merging, and run the complete test suite before pushing. The agentic speed is valuable — but so is the review gate.

---

## Common Mistakes

- **Not watching tool calls during long tasks**: That's when unexpected scope expansions happen. Stay engaged during execution, not just at the result.
- **No commits between phases**: If a 40-minute task fails at step 10, you want to recover from step 6, not from scratch.
- **Waiting until the end to review all changes**: By the time Claude finishes, there may be 50+ file edits to review at once. Incremental review as you go is far more effective.

---

## In This Chapter You Learned:

- Long-running tasks require active supervision — watch tool calls, not just the final output
- Add explicit checkpoints to plans for tasks over 6 steps, so Claude pauses and reports progress mid-execution
- Use incremental git commits between major phases as a safety net — it makes partial recovery possible
