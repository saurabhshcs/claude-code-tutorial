# Chapter 6.2 — Hooks: Automating Repetitive Workflows

## The Security Checklist Problem

TechStart's security policy requires that every file in the `payments/` directory be reviewed by a second engineer before merging. The problem: Claude Code can edit those files without triggering that review — it's just a file write.

Priya's solution: a PreToolUse hook that intercepts every Write operation targeting the `payments/` directory and adds a warning to the output: "⚠️ This file requires security review per policy SR-2026-03. Ensure a second engineer reviews before merging."

Three lines of shell script. Every developer on the team now sees the reminder automatically whenever Claude edits a payments file.

That's what hooks do.

---

## What Are Hooks?

Hooks are shell commands that Claude Code runs automatically in response to events:

| Hook Type | When It Fires | Use Cases |
|-----------|---------------|-----------|
| **PreToolUse** | Before Claude calls a tool | Block dangerous commands, add warnings, prompt for confirmation |
| **PostToolUse** | After Claude calls a tool | Run linters, update logs, trigger notifications |
| **UserPromptSubmit** | When user submits a prompt | Add context, transform prompts, enforce prompt patterns |
| **Notification** | When Claude sends a notification | Route alerts, log activity |

---

## Configuring Hooks

Hooks are configured in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash /Users/priya/techstart/.claude/hooks/check-payments-write.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash /Users/priya/techstart/.claude/hooks/run-formatter.sh"
          }
        ]
      }
    ]
  }
}
```

The hook receives tool context via environment variables:
- `$CLAUDE_TOOL_NAME` — name of the tool being called
- `$CLAUDE_TOOL_INPUT` — JSON-encoded input to the tool
- `$CLAUDE_SESSION_ID` — current session identifier

---

## Example: Security Warning Hook

```bash
#!/bin/bash
# .claude/hooks/check-payments-write.sh
# Fires before every Write operation

# Parse the file path from tool input
FILE_PATH=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('file_path',''))" 2>/dev/null)

# Check if writing to payments directory
if echo "$FILE_PATH" | grep -q "payments/"; then
  echo "⚠️  SECURITY REVIEW REQUIRED"
  echo "File: $FILE_PATH"
  echo "This file is in the payments module and requires review per policy SR-2026-03."
  echo "Ensure a second engineer reviews before merging to main."
fi

# Exit 0 to allow the write to proceed
# Exit 1 to block the write with an error
exit 0
```

---

## Example: Auto-Formatter Hook

```bash
#!/bin/bash
# .claude/hooks/run-formatter.sh
# Fires after every Edit operation on Python files

FILE_PATH=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('file_path',''))" 2>/dev/null)

# Run black formatter on Python files
if echo "$FILE_PATH" | grep -q "\.py$"; then
  black "$FILE_PATH" --quiet 2>/dev/null
fi
```

---

## Blocking vs. Warning Hooks

A hook that exits with code `0` allows Claude's tool call to proceed.
A hook that exits with non-zero code blocks the tool call and surfaces the exit message as an error.

**Warning hook** (exit 0): "Hey, be aware of X" — the action still happens.
**Blocking hook** (exit 1): "This action is not allowed" — Claude Code surfaces the error and cannot proceed until the condition is resolved.

Use blocking hooks sparingly — only for genuine hard stops, not soft warnings. A blocked tool call that Claude can't work around may require you to intervene manually.

---

## Common Mistakes

- **Writing hooks with side effects that fail silently**: If your formatter hook fails because the file doesn't exist, make sure it exits gracefully (exit 0) rather than blocking Claude unnecessarily.
- **Using blocking hooks for warnings**: If the hook is informational, use exit 0. Blocking hooks (exit 1) should only be used for genuine policy violations.
- **Hardcoding paths in hook scripts**: Use environment variables or paths relative to the project root so hooks work across team members' machines.

---

## In This Chapter You Learned:

- Hooks fire before (PreToolUse) or after (PostToolUse) Claude's tool calls — they're shell commands that can add warnings, block actions, or trigger side effects
- Exit 0 warns and allows; exit 1 blocks the action — use blocking only for genuine hard stops
- Hook scripts receive tool context via environment variables, enabling precise matching on file paths, tool names, and input parameters
