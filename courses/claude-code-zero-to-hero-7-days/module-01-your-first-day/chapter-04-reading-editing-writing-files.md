# Chapter 1.4 — Reading, Editing & Writing Your First File

## The Three Core Operations

Priya's first real task at TechStart was deceptively simple: update the API version comment at the top of 23 files. Previously, that would have been a find-and-replace across the repo, checking each file manually to make sure the replacement didn't break anything. With Claude Code, she wrote one sentence:

> *"Update the API version comment at the top of every file in `src/` from `v1.2` to `v1.3`."*

Claude read each file, made surgical edits, showed her a diff for each one, and asked for approval. The whole thing took 90 seconds.

Three underlying operations made this possible: **Read**, **Edit**, and **Write**. These are Claude Code's core file tools — and understanding them helps you predict how Claude will handle any file task.

---

## Read — Understanding Before Acting

Claude Code uses the **Read** tool before making any changes to a file. This is not optional — it's a hard constraint. Claude cannot edit a file it hasn't read.

This is actually a safety feature: Claude is never editing files "blind." It always understands the current state before proposing changes.

**What triggers a Read:**
- Any time you ask Claude about a file's contents
- Before Claude edits a file
- When Claude is exploring your codebase to answer a question

**What you see in the output:**
```
Reading: src/api/users.js (lines 1-150)
```

**What you should know:** For very large files (thousands of lines), Claude may read in chunks. If it needs to see a specific section, it will read just that range. You can direct it: *"Read just the authentication middleware in auth.js."*

---

## Edit — Surgical Changes

The **Edit** tool makes targeted string replacements in existing files. It's designed for precise, minimal changes — the kind that produce a clean, reviewable diff.

**How it works under the hood:**
1. Claude reads the file (if not already read)
2. Claude identifies the exact text to replace (must be unique in the file)
3. Claude proposes the `old_string → new_string` replacement
4. You approve or deny

**What you see:**
```
Editing: src/api/users.js
  - const API_VERSION = 'v1.2';
  + const API_VERSION = 'v1.3';
Allow this edit? (y/n)
```

**Pro Tip:** Ask Claude to make edits one at a time when you're learning. Once you trust the patterns, you can approve batches. But for the first few sessions, review each one.

**When Edit fails:** If the text Claude wants to replace doesn't exist exactly as specified (whitespace, casing, context changed), the edit fails and Claude will re-read the file and try again. This is intentional — it prevents accidental changes to the wrong location.

---

## Write — Creating New Files

The **Write** tool creates new files or completely overwrites existing ones. Claude uses this when:
- Creating a new file from scratch
- Generating a new module, test file, or configuration
- Performing a complete rewrite (rare — usually Edit is preferred)

**Important:** Write does NOT show a diff before creating — it shows you the full content it's about to write and asks for approval. For large files, review the key sections carefully.

**What you see:**
```
Writing: src/api/v2/payments.js
[preview of file contents]
Create this file? (y/n)
```

---

## Putting It Together: A Real Example

Here's what Priya's session looked like when she asked Claude to add error handling to an existing function:

```
> The processPayment function in src/payments.js doesn't handle network timeouts.
  Add a 30-second timeout with a user-friendly error message.

Reading: src/payments.js

I can see processPayment on line 47. It uses axios for HTTP calls but has no
timeout configured. I'll add a timeout option and wrap the call with a try/catch
that surfaces a clear error message.

Editing: src/payments.js
  - const response = await axios.post(PAYMENT_API_URL, payload);
  + const response = await axios.post(PAYMENT_API_URL, payload, { timeout: 30000 });

Allow this edit? y

Editing: src/payments.js
  - return response.data;
  + try {
  +   return response.data;
  + } catch (error) {
  +   if (error.code === 'ECONNABORTED') {
  +     throw new Error('Payment service timed out. Please try again in a moment.');
  +   }
  +   throw error;
  + }

Allow this edit? y

Done. processPayment now has a 30-second timeout and surfaces a user-friendly
message for timeout errors. Would you like me to add a test for this case?
```

Notice the pattern: Read → Edit → Edit → Offer next step. This is Claude Code in its natural rhythm.

---

## Controlling What Gets Changed

You are always in control of what changes land. Key techniques:

- **Say no**: Type `n` at any approval prompt and Claude will ask what you'd like instead
- **Be specific about scope**: *"Only change the function signature, not the implementation"*
- **Set constraints upfront**: *"Make the minimal change possible — don't refactor anything else"*
- **Review diffs carefully**: The `+/-` lines in edits show you exactly what changes. Read them.

---

## Common Mistakes

- **Asking Claude to "just make it work" without specifying constraints**: Claude may make more changes than you wanted. Specificity is kindness.
- **Approving Write on large files without scrolling through the preview**: Check the key sections — Claude is usually right, but not always.
- **Letting Claude read sensitive files (`.env`, credentials)**: If your `.env` contains secrets, be aware that Claude can and will read it if asked. Use `.claudeignore` (covered in Module 5) to exclude sensitive files.

---

## In This Chapter You Learned:

- Claude always Reads before Editing — it never makes changes blind, and you see every proposed change before it happens
- Edit makes surgical string replacements and shows you a diff; Write creates or overwrites entire files
- You control every action through approval prompts — saying no and redirecting is a normal, expected part of the workflow
