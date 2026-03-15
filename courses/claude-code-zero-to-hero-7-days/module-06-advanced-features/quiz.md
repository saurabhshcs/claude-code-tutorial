# Module 6 Quiz — Advanced Features: MCP, Hooks & Skills

*Answer all five questions before checking the answer key.*

---

**Question 1**

A developer configures a PostgreSQL MCP server to give Claude Code access to their production database. The MCP connection string uses a user with full read/write access. What is the PRIMARY security risk?

A) Claude Code will automatically push database changes to a public git repository
B) If Claude makes a mistake (wrong UPDATE or DELETE), there is no guard against it — a read-only user would limit the blast radius
C) The MCP server will expose the connection string in the terminal output
D) Claude Code will cache database credentials in plain text

---

**Question 2**

A PostToolUse hook script exits with code `1` after a Claude Code Edit operation. What happens?

A) The edit is applied but Claude Code logs a warning
B) The hook failure is surfaced as an error and Claude Code treats the tool call as failed
C) Nothing — PostToolUse hooks cannot block actions since the action already completed
D) Claude Code retries the edit up to 3 times before giving up

---

**Question 3**

A team wants Claude Code to use their internal documentation wiki as a context source. Which approach is MOST appropriate?

A) Copy and paste relevant wiki pages into every prompt
B) Add the wiki URL to CLAUDE.md so Claude reads it on startup
C) Build or configure an MCP server that exposes the wiki content as a searchable resource
D) Ask Claude to memorize the wiki content in auto-memory

---

**Question 4**

What is the primary advantage of storing team skills in `.claude/skills/` (project directory) rather than `~/.claude/skills/` (global directory)?

A) Project-level skills run faster because they're loaded locally
B) Project-level skills can be committed to git and shared automatically with all team members
C) Global skills cannot be invoked with slash commands
D) Project-level skills override global skills when conflicts occur

---

**Question 5**

A developer notices that when they select a block of code in the JetBrains Claude Code extension and ask a question, the response is much more accurate than when they ask the same question without selecting. Why?

A) JetBrains sends more tokens to the model when code is selected
B) The selection is automatically included in Claude Code's context, giving it the exact code to reason about rather than requiring Claude to search for it
C) Selected code triggers a different Claude Code model that is better at code analysis
D) JetBrains auto-formats the selected code before sending it to Claude

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **B** | Write access in production means Claude could accidentally execute a destructive query. Read-only database users are the correct default — they limit the blast radius of any mistake to SELECT operations only. |
| 2 | **B** | A PostToolUse hook exit code 1 is surfaced as an error. Unlike PreToolUse (which can block before the action), PostToolUse with exit 1 signals that something went wrong after the action — Claude Code surfaces this to the user. |
| 3 | **C** | An MCP server is the correct architecture for integrating external data sources. CLAUDE.md URLs are not fetched automatically; auto-memory is for learned patterns, not external references; copy-paste doesn't scale. |
| 4 | **B** | Project-level skills committed to git become part of the shared codebase — every team member automatically gets them when they pull. Global skills are personal and not shared. |
| 5 | **B** | Code selection automatically provides Claude Code with the exact relevant context. Without selection, Claude Code would need to read and search the file to find the relevant code. Selection is a precision tool for focused questions. |

---

**Score:**
- 5/5 — Ready for the final module — enterprise SDLC integration
- 3–4/5 — Review the chapters where you missed, especially MCP security and hook exit codes
- 0–2/5 — Re-read Module 6 before the final module
