# Chapter 6.4 — IDE Integration and Keyboard Shortcuts

## Terminal vs IDE: Not Either/Or

Claude Code is a terminal tool — but most developers spend most of their time in an IDE. The good news: Claude Code's VS Code and JetBrains integrations bring the terminal experience into your editor without replacing it.

The key insight: the terminal version and the IDE extension share the same session, context, and capabilities. You can start a task in the terminal and continue it in the IDE — the context follows you.

---

## VS Code Integration

### Installation

Install the Claude Code extension from the VS Code marketplace:

```
Name: Claude Code
Publisher: Anthropic
```

Or from the terminal:
```bash
code --install-extension anthropic.claude-code
```

### What You Get

**Status bar indicator:** A Claude Code status icon appears in the VS Code status bar. It shows:
- Whether Claude Code is active
- The current model
- Whether an operation is running

**Side panel:** A chat interface embedded in VS Code's sidebar — same as the terminal REPL but inside the editor.

**Inline suggestions:** When Claude makes an edit, VS Code shows it as a diff in the editor itself — the same diff highlighting you're used to for git changes.

**Diagnostics integration:** Claude Code reads VS Code's diagnostic panel (errors, warnings from linters) and can include them in context automatically.

---

## JetBrains Integration

Claude Code integrates with IntelliJ IDEA, PyCharm, WebStorm, GoLand, and all other JetBrains IDEs.

### Installation

Install from the JetBrains Marketplace:
- Open your IDE → Settings → Plugins → Marketplace → Search "Claude Code"

### Features

**Tool window:** A dedicated Claude Code panel accessible from the right sidebar or `View → Tool Windows → Claude Code`.

**Code selection context:** Select any code in the editor and ask Claude Code about it — the selection is automatically included in context without you having to copy-paste.

**Problem integration:** JetBrains problem panels (errors, warnings) are readable by Claude Code directly.

---

## Keyboard Shortcuts

Both integrations support customizable keyboard shortcuts. Default shortcuts (vary by platform):

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Open Claude Code panel | `Cmd+Shift+C` | `Ctrl+Shift+C` |
| Submit prompt | `Enter` | `Enter` |
| New line in prompt | `Shift+Enter` | `Shift+Enter` |
| Cancel operation | `ESC` | `ESC` |
| Navigate prompt history | `↑` / `↓` | `↑` / `↓` |

To customize shortcuts:
- **VS Code**: `Cmd+K Cmd+S` → search "Claude Code"
- **JetBrains**: Settings → Keymap → search "Claude"

---

## When to Use Terminal vs IDE Extension

| Scenario | Recommended |
|----------|-------------|
| Quick file edits and generation | IDE extension (stay in context) |
| Multi-file refactors with many tool calls | Terminal (easier to monitor scroll) |
| Debugging with many terminal outputs | Terminal |
| Code review while reading a file | IDE extension (file is right there) |
| Long agentic tasks you're monitoring | Terminal (better visibility) |
| Pair programming / sharing screen | Terminal (clearer output for observers) |

The integrations are complementary. Experienced users switch between terminal and IDE based on the task.

---

## The Status Line

In both integrations, Claude Code shows a status line that indicates:
- Current model (e.g., `claude-opus-4-6`)
- Token count for the current session
- Whether Claude is thinking, executing a tool, or idle

Watching the token count tells you when your context is filling up — a practical signal to consider `/clear`-ing and starting a new focused session.

---

## Common Mistakes

- **Ignoring the IDE integration entirely**: Many developers install Claude Code in the terminal and never try the IDE extension. The selection context feature alone (select code → ask a question about it) saves significant time.
- **Running two Claude Code sessions simultaneously (terminal + IDE)**: Each session has separate context. Switching between them without realizing they're different contexts causes confusion. Pick one per task.
- **Not customizing shortcuts**: The defaults conflict with some IDE shortcuts. Take 5 minutes to set your preferred bindings on day one.

---

## In This Chapter You Learned:

- VS Code and JetBrains integrations bring Claude Code's full capabilities inside your IDE — sharing the same session model as the terminal version
- Code selection context (select → ask) is one of the highest-ROI IDE integration features
- Use terminal for long agentic tasks with heavy output monitoring; use IDE extension for in-editor code conversations
