# Chapter 1.3 — Your First Conversation: Understanding the Interface

## The REPL That Thinks

Priya had used REPLs before — Python's `>>>` prompt, Node's interactive shell. Claude Code's REPL looks similar on the surface. But within the first five minutes she noticed something different: it wasn't just responding to her words. It was *planning*, then *executing*, then *reporting back*.

Understanding how Claude Code's interface works — and why it behaves the way it does — makes every future interaction more effective.

---

## Anatomy of the Claude Code Interface

When you run `claude` from a project directory, you enter an interactive session with several components:

```
╔══════════════════════════════════════════════════════════════════╗
║  Claude Code v1.x.x  |  Model: claude-opus-4-6  |  [ESC] Cancel ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  [Claude's response and tool activity appear here]              ║
║                                                                  ║
╠══════════════════════════════════════════════════════════════════╣
║  > Your prompt goes here                               [Enter]  ║
╚══════════════════════════════════════════════════════════════════╝
```

**Key elements:**
- **Model indicator**: Shows which Claude model is active (you can switch with `/model`)
- **Response area**: Shows Claude's text responses AND its tool use (file reads, bash commands, edits)
- **Prompt input**: Your instructions — can be single sentences or multi-paragraph descriptions
- **ESC / Ctrl+C**: Interrupt Claude mid-task (it will stop after the current tool call completes)

---

## What Claude Code Can See

This is the most important thing to understand before your first real task:

**Claude Code sees your working directory and everything in it** — by default, it can read any file in your project. It does NOT see:

- Files outside your current directory (unless you give it an absolute path)
- Secrets in environment variables (it reads `.env` files if they exist on disk, so be careful)
- Your screen or editor
- Other terminal sessions

When you start Claude Code from `/Users/priya/techstart/api`, it can see all files within that directory tree. This is its "workspace."

---

## How Claude Code Thinks and Executes

Watch what happens when Priya types her first real task:

> *"What files are in this project and what does each one do?"*

Claude Code:
1. **Reads** the directory structure using its Glob tool
2. **Reads** key files (package.json, main entry points, README)
3. **Synthesizes** an overview from what it found
4. **Responds** with a summary

You'll see the tool calls happening in real time — each file read, each command run, appears in the output before Claude's final response. This transparency is intentional: you can always see exactly what Claude is doing.

---

## Essential Commands and Shortcuts

### Slash Commands (type in the prompt)

| Command | What It Does |
|---------|-------------|
| `/help` | Show all available commands |
| `/clear` | Clear the conversation context (start fresh) |
| `/exit` | Exit Claude Code |
| `/model` | Switch the AI model being used |
| `/plan` | Enter Plan Mode (Claude plans before acting) |
| `/memory` | View and edit your memory files |
| `/status` | Show current session status |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Submit your prompt |
| `Shift+Enter` | New line (for multi-line prompts) |
| `↑` / `↓` | Navigate prompt history |
| `ESC` | Interrupt current execution |
| `Ctrl+C` | Exit |

---

## Understanding Permission Prompts

One of the first things new users notice: Claude Code asks for permission before certain actions.

```
Claude wants to run a bash command:
  rm -rf node_modules/
Allow? (y/n/always/never)
```

This is by design. Claude Code has three permission modes:

- **Default mode**: Asks before any action that modifies files or runs commands
- **Auto-approve mode** (`--yes` flag): Automatically approves most actions (use carefully)
- **Manual review**: You approve each action individually

For learning, stay in default mode. You'll build intuition for which actions are safe to auto-approve as you gain experience.

---

## Your First Three Prompts (Practice These)

Try these in order in an empty directory or a test project:

**1. Orientation** — ask Claude to orient you in the codebase:
```
What is this project? Give me a 3-paragraph overview of its structure and purpose.
```

**2. Specific question** — test targeted questions:
```
What does the main entry point do? Walk me through it step by step.
```

**3. First action** — ask Claude to do something:
```
Create a file called hello.md with three interesting facts about this project.
```

After each, notice: did Claude ask for what it needed? Did it show you its tool use? Did the result match what you asked for?

---

## Common Mistakes

- **Submitting with just Enter when you mean Shift+Enter**: Multi-line prompts are powerful — use `Shift+Enter` to write longer, more detailed instructions before submitting.
- **Interrupting Claude mid-file-write**: Pressing ESC during a Write operation can leave a file partially written. Let file operations complete; interrupt between tool calls.
- **Assuming Claude remembers previous sessions**: Each new `claude` invocation starts fresh (unless you use the memory system, covered in Module 5). Context lives in the current session only.

---

## In This Chapter You Learned:

- Claude Code's REPL shows you tool calls in real time — you can always see exactly what it's doing
- Claude sees your working directory and its contents; nothing outside it, nothing invisible
- Permission prompts protect you from accidental destructive actions — learn what triggers them
