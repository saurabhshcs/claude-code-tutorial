# Chapter 2.3 — Understanding Context Windows and What Claude Sees

## The Invisible Budget

Every conversation with Claude Code has a hidden constraint: the context window. Think of it as working memory — Claude can only "hold in mind" a certain amount of text at once. This includes your conversation history, every file it has read, every tool call result, and every response it has written.

When the context fills up, one of two things happens: old content drops out of context, or Claude starts to lose coherence on long tasks. Understanding this constraint helps you use Claude Code more effectively on large codebases.

---

## What Goes Into the Context Window

When you start a Claude Code session, the context starts loading:

1. **System prompt** — Claude Code's instructions (not visible to you, but consumes tokens)
2. **CLAUDE.md** — Your project's configuration file (covered in Module 5)
3. **Conversation history** — Every exchange in the current session
4. **File reads** — Every file Claude reads during the session
5. **Tool call results** — Output from bash commands, grep results, git diffs
6. **Claude's responses** — Including all the reasoning and planning text

A 1,000-line Python file uses roughly 25,000–30,000 tokens. The context window for Claude Opus is 200,000 tokens — large, but not infinite. If you're asking Claude to work across 10 large files in a single session, you'll feel the limit.

---

## How Claude Reads Your Project

Claude Code does NOT load your entire codebase at the start of a session. It reads files on demand, when they're relevant. This is deliberate — it keeps context lean and focused.

The reading strategy Claude uses:
1. **Directory scanning** (Glob): Gets a map of your project structure without loading file contents
2. **Selective reading** (Read): Opens specific files when it needs their content
3. **Targeted search** (Grep): Searches for specific patterns across files without reading everything

This means Claude can work in a 10,000-file repository without loading all 10,000 files. It navigates like a human developer would — following the thread of the task.

---

## Helping Claude Focus

The larger your codebase, the more important it is to direct Claude's attention explicitly:

**Tell it where to look:**
```
The authentication bug is in src/auth/middleware.js and src/auth/validators.js.
Start there — you don't need to read anything else.
```

**Tell it what's irrelevant:**
```
Ignore the tests/ directory for this task — we're only changing production code.
```

**Use .claudeignore (Module 5 preview):** Just like `.gitignore`, `.claudeignore` tells Claude which files and directories to exclude from its context automatically. Put build artifacts, dependencies, and sensitive files there.

---

## Context and Session Strategy

For long, complex tasks, plan your sessions:

**Single session — good for:**
- Tasks that touch 3–5 related files
- Debugging a single bug end-to-end
- Implementing a single feature in one module

**Multi-session — better for:**
- Large refactors (session per module/component)
- Course-length development work
- Anything requiring more than ~10 large file reads

Between sessions, use `/clear` to reset context and start fresh. Use CLAUDE.md (Module 5) to persist the project knowledge that would otherwise be lost.

---

## The Context Window Is Your Friend

A full context window is not always a problem. Sometimes having Claude read many files produces better results because it has more context to reason about.

The skill is knowing when to:
- **Load more context** (complex architectural questions, cross-cutting refactors)
- **Stay focused** (bug fixes, single-feature additions, targeted edits)

> **Pro Tip:** When you notice Claude's responses getting less precise or it starts forgetting things it knew earlier, that's a signal the context is getting crowded. Use `/clear` and restart with a more focused prompt.

---

## Common Mistakes

- **Long sessions on complex tasks**: The longer a session runs with many file reads, the more the context fills up. Break complex work into sessions.
- **Asking "what does this whole codebase do?"**: This forces Claude to read dozens of files, burning context on a question Google + README could answer. Reserve Claude Code's context for tasks, not orientation.
- **Forgetting that `/clear` loses everything**: When you `/clear`, Claude forgets all file reads from that session. If you've discovered important facts, note them before clearing.

---

## In This Chapter You Learned:

- Claude Code's context window is a finite resource — it fills with conversation history, file reads, tool results, and responses over a session
- Claude reads files on demand (not all at once), so you can guide it to focus on what matters
- Long sessions on large codebases benefit from a multi-session strategy with targeted prompts per session
