# Chapter 2.2 — Intelligent File Editing: Beyond Find & Replace

## The Diff-First Mindset

Every experienced developer reviews code changes the same way: by reading the diff. Not the full file — the diff. What changed, where, and why. Claude Code's Edit tool is built around this mental model. Every change it makes produces a minimal diff — and you review the diff before anything lands on disk.

This is fundamentally different from "regenerate the whole file." Whole-file rewrites are hard to review. Diffs are easy.

---

## Edit vs Write: Choosing the Right Tool

Both Edit and Write change files. The choice between them determines how reviewable and reversible the change is.

| Situation | Use | Why |
|-----------|-----|-----|
| Changing part of an existing file | **Edit** | Produces a diff; minimal blast radius |
| Adding a function to a file | **Edit** | Inserts at the right location with context |
| Creating a new file from scratch | **Write** | Nothing to diff against |
| Complete structural rewrite of a file | **Write** | When the entire content changes |
| Renaming a variable across a file | **Edit** (replace_all) | Consistent rename with history |

**The rule of thumb:** Default to Edit. Use Write only when creating new files or when the change is so structural that a diff would be more confusing than a fresh file.

---

## How Claude Chooses Where to Edit

When you ask Claude to "add input validation to the `create_user` function," it doesn't search for the string "create_user" blindly. It:

1. Reads the file to understand structure
2. Finds the function by its semantic meaning (not just its name)
3. Identifies the exact insertion point within the function
4. Constructs a replacement that includes enough surrounding context to be unambiguous

This means Claude can say: *"Insert this validation block after the function signature but before the first database call."* The Edit tool requires that the `old_string` it's replacing is unique in the file — this prevents accidental double-replacements.

---

## Directing Edits Precisely

The more specific your edit request, the better the result:

**Vague (leaves decisions to Claude):**
```
Add error handling to the database functions.
```

**Specific (you decide, Claude executes):**
```
In src/db.py, wrap each database call with a try/except that catches
sqlalchemy.exc.SQLAlchemyError and re-raises it as a custom DatabaseError
with the original message. Don't change the function signatures or return types.
```

The specific version constrains Claude's decision space. You're not asking it to design — you're asking it to implement a design you've already made.

---

## The Minimal Change Principle

Ask Claude to make the **minimal** change that achieves the goal. This is not just about aesthetics — it's about safety and reviewability:

- Smaller diffs are faster to review
- Smaller changes have fewer unintended consequences
- Git history is cleaner when each commit is a single logical change

How to invoke it:

```
Rename the variable `usr` to `user` throughout the file. Make no other changes —
don't reformat, don't reorganize, don't update comments unless they reference `usr`.
```

If Claude starts making additional "improvements" beyond what you asked, interrupt it:

```
Stop — I only wanted the variable rename. Undo the other changes.
```

---

## Reviewing Edits Like a Pro

When Claude proposes an edit, don't just check whether the new code looks right. Also check:

1. **Is the old_string correct?** Make sure Claude is replacing what you think it is
2. **Is the context right?** Confirm the edit is in the right function/class/block
3. **Are there side effects?** Would this change break callers, tests, or other files?
4. **Is the scope correct?** If `replace_all` was used, did you want ALL occurrences replaced?

For complex changes, ask Claude to explain before editing:

```
Before making any changes, describe exactly what you plan to edit in auth.py
and why each change is necessary.
```

---

## Common Mistakes

- **Asking for changes in bulk without reviewing individually**: "Refactor all the functions in this file" is hard to review. Do it function-by-function.
- **Not specifying "minimal change"**: Claude is helpful — sometimes too helpful. It will improve things you didn't ask it to improve. Constrain it explicitly.
- **Ignoring Edit failures**: When an edit fails (old_string not found), Claude will try again with a different approach. Watch what it does — the failure often reveals a misunderstanding about the file's structure.

---

## In This Chapter You Learned:

- Edit produces a minimal diff and is the default choice; Write is for new files or complete rewrites
- Claude finds edit locations semantically, not by string matching alone — it understands code structure
- The "minimal change" principle makes code safer to review, easier to commit, and cleaner to git blame later
