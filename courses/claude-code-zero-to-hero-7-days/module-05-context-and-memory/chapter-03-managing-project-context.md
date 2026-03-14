# Chapter 5.3 — Managing Project Context Like a Senior Engineer

## The .claudeignore File

Just like `.gitignore` tells git which files to skip, `.claudeignore` tells Claude Code which files and directories to exclude from its context.

Create `.claudeignore` in your project root:

```gitignore
# Dependencies and build artifacts
node_modules/
.venv/
__pycache__/
*.pyc
dist/
build/
.next/

# Sensitive files
.env
.env.*
*.pem
*.key
secrets/
credentials/

# Large generated files
*.lock
package-lock.json
poetry.lock

# IDE and OS files
.idea/
.vscode/
.DS_Store
```

**Why this matters:** Claude Code's context window is finite. Every file Claude reads consumes context. Excluding `node_modules/` (which can be 50,000 files) means Claude's context budget stays focused on your actual code.

**Security note:** Add `.env` and any credentials file to `.claudeignore` as a defense-in-depth measure. Even if Claude doesn't read them proactively, excluding them prevents accidental context loading if Claude explores your project structure.

---

## Context Strategies for Large Codebases

### Strategy 1: Entry-Point Anchoring

For large projects, orient Claude by starting from the entry point:

```
Start from main.py. Trace the request path for a POST to /api/v1/payments.
Only read the files that are actually in that request path.
```

This prevents Claude from reading the entire codebase when you only need to understand one flow.

### Strategy 2: Scope Clamping

Explicitly limit the scope of every task:

```
Stay within the src/auth/ directory for this task.
If you think something outside that directory needs changing, tell me what and why
before making any changes outside auth/.
```

This prevents scope creep during agentic tasks.

### Strategy 3: Session Segmentation

For a large feature that spans multiple areas:

- **Session 1:** Implement the database layer (models, migrations)
- **Session 2:** Implement the service layer (business logic)
- **Session 3:** Implement the API layer (routes, schemas)
- **Session 4:** Write tests

Each session starts fresh with a focused scope. This keeps context lean and each session's output reviewable.

---

## Making Context Explicit

Claude Code is good at inferring context from code. But inference has limits — especially for:
- Business rules that aren't encoded in code
- Architectural decisions that happened before you joined
- Constraints that come from compliance, security, or other teams

Make these explicit in prompts or CLAUDE.md:

```
Context before we start: This service handles PCI-compliant payment data.
No payment card numbers or CVVs should ever be logged or stored unmasked.
Any change to the payment processing flow must preserve this constraint.
```

Claude will apply this constraint to every decision it makes in the session.

---

## The Context Audit

Periodically, ask Claude to audit what it knows about your project:

```
Based on what you've read this session, summarize:
1. What you know about this project's architecture
2. What conventions you've observed
3. What you're uncertain about
```

This surfaces gaps in Claude's understanding — things you might want to add to CLAUDE.md, or things Claude has inferred incorrectly that you need to correct.

---

## Team Consistency Through CLAUDE.md

When multiple developers use Claude Code on the same project, CLAUDE.md is what keeps Claude's behavior consistent across the team. Without it:

- Developer A gets different code style than Developer B
- Claude learns different conventions from different people's sessions
- The codebase accumulates inconsistencies

With a well-maintained CLAUDE.md:
- Every developer gets the same conventions enforced
- New team members get Claude Code configured correctly from day one
- The "what does Claude know about our project?" question has a single authoritative answer

**Team workflow:** Treat CLAUDE.md like any other project file. Review it in PRs when someone proposes changes. Update it when your conventions evolve. It's not a one-time document.

---

## Common Mistakes

- **Not using .claudeignore**: In Node.js projects especially, Claude may accidentally read `node_modules` if it's globbing for patterns. `.claudeignore` prevents this.
- **Starting every session by reading the whole codebase**: "Read all the files and tell me about the project" — this is expensive and imprecise. Use entry-point anchoring instead.
- **Skipping the context audit**: If Claude seems to be making repeated mistakes about your codebase, a context audit often reveals the misunderstanding quickly.

---

## In This Chapter You Learned:

- `.claudeignore` works like `.gitignore` for Claude — exclude dependencies, build artifacts, and sensitive files to keep context lean and secure
- Three strategies for large codebases: entry-point anchoring, scope clamping, and session segmentation
- CLAUDE.md is the team consistency tool — it makes Claude's behavior reproducible across all developers on the project
