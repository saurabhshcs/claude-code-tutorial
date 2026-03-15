# Applied Lab 6 — Extend and Automate

## Overview

You'll configure one MCP server and create one hook that enforces a real coding convention. By the end, Claude Code will have a new external capability and an automatic quality gate.

**Estimated time:** 45–60 minutes

---

## Part 1: Configure a GitHub MCP Server (20 minutes)

### Step 1: Get a GitHub Personal Access Token

1. Go to GitHub Settings → Developer Settings → Personal Access Tokens → Tokens (classic)
2. Create a token with these scopes: `repo`, `read:org`, `read:user`
3. Copy the token — you'll only see it once

### Step 2: Set the Environment Variable

```bash
export GITHUB_TOKEN="ghp_your_token_here"
# Add to ~/.zshrc for persistence
```

### Step 3: Configure the MCP Server

Create or edit `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Step 4: Test It

Restart Claude Code and ask:

```
List the last 3 open issues in the saurabhshcs/claude-code-tutorial repository.
```

If you get a response listing issues, the MCP server is working.

**Troubleshooting:**
- `command not found: npx` → install Node.js
- `Authentication failed` → verify your GitHub token has the correct scopes
- `Repository not found` → confirm the repository name is correct and you have access

---

## Part 2: Create a Coding Convention Hook (25 minutes)

### The Convention to Enforce

**Rule:** Whenever Claude edits a Python file, automatically run `black` to format it after the edit.

This eliminates the manual "run formatter" step and ensures every Claude-generated Python file is consistently formatted.

### Step 1: Create the Hook Script

Create the directory and script:

```bash
mkdir -p .claude/hooks
```

Create `.claude/hooks/format-python.sh`:

```bash
#!/bin/bash
# PostToolUse hook: format Python files after Claude edits them

# Get the file path from the tool input
FILE_PATH=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "
import sys, json
try:
    d = json.load(sys.stdin)
    print(d.get('file_path', ''))
except:
    print('')
" 2>/dev/null)

# Only run on Python files
if [[ "$FILE_PATH" == *.py ]]; then
    # Check if black is installed
    if command -v black >/dev/null 2>&1; then
        black "$FILE_PATH" --quiet 2>/dev/null
        if [ $? -eq 0 ]; then
            echo "✓ Formatted: $FILE_PATH"
        fi
    fi
fi

exit 0
```

Make it executable:
```bash
chmod +x .claude/hooks/format-python.sh
```

### Step 2: Register the Hook

Add to `.claude/settings.json` (create if it doesn't exist):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash /absolute/path/to/.claude/hooks/format-python.sh"
          }
        ]
      }
    ]
  }
}
```

Replace `/absolute/path/to/` with your actual project path.

### Step 3: Install black

```bash
pip install black
```

### Step 4: Test the Hook

Ask Claude to make a small Python edit with deliberate formatting issues:

```
In calculator.py (from Lab 1), add a comment above the divide function.
Write the comment with inconsistent spacing so we can test the formatter.
```

After Claude makes the edit, check if the hook ran:
- You should see "✓ Formatted: calculator.py" in the output
- Run `black --check calculator.py` — it should report no changes needed (already formatted)

---

## Part 3: Bonus — Add a Warning Hook for Security (10 minutes, optional)

Add a PreToolUse hook that warns when Claude is about to edit any file containing "password", "secret", or "key" in its path:

```bash
#!/bin/bash
# .claude/hooks/warn-sensitive.sh

FILE_PATH=$(echo "$CLAUDE_TOOL_INPUT" | python3 -c "
import sys, json
try:
    d = json.load(sys.stdin)
    print(d.get('file_path', ''))
except:
    print('')
" 2>/dev/null)

if echo "$FILE_PATH" | grep -iE "(password|secret|key|credential|token)" > /dev/null; then
    echo "⚠️  Editing a file with sensitive name: $FILE_PATH"
    echo "Verify no secrets are being written to this file."
fi

exit 0  # Warning only — don't block
```

Register it as a PreToolUse hook matching "Write".

---

## Reflection

1. What other external systems would be most valuable to connect via MCP for your actual projects?
2. What coding convention at your current company would benefit most from a hook?
3. What's the difference between enforcing a convention via CLAUDE.md (instructional) vs a hook (automated)?

---

## Success Criteria

- [ ] GitHub MCP server is configured and Claude can query GitHub repositories
- [ ] `format-python.sh` hook runs automatically after Python file edits
- [ ] `black --check` on an edited Python file reports no issues
- [ ] Both configurations are committed to the project (excluding the token)
- [ ] You can articulate when a hook is better than a CLAUDE.md instruction
