# Module 5 Quiz — Context, Memory & Project Configuration

*Answer all five questions before checking the answer key.*

---

**Question 1**

A team of 5 developers all use Claude Code on the same project. Without a CLAUDE.md, what is the most likely outcome?

A) Each developer's Claude Code session is isolated — no behavioral differences will emerge
B) Claude Code will automatically discover conventions from git history and apply them consistently
C) Different developers will get different code style, conventions, and quality from Claude Code, leading to codebase inconsistency
D) Claude Code will refuse to work without a CLAUDE.md

---

**Question 2**

A developer wants to store their personal preference "always use concise responses — skip explanations unless I ask." Where should this go?

A) Project CLAUDE.md (project root)
B) User CLAUDE.md (`~/.claude/CLAUDE.md`)
C) Agent memory (`.claude/agent-memory-local/`)
D) Auto memory (managed by Claude automatically)

---

**Question 3**

A Python project's `.claudeignore` does NOT include `__pycache__/` or `.venv/`. What is the most likely consequence?

A) Claude Code will fail to start in this project
B) Claude may read compiled bytecode and virtual environment packages, wasting context budget and potentially confusing its understanding of the project's actual dependencies
C) Claude Code will automatically exclude these directories regardless of `.claudeignore`
D) The `.claudeignore` file is optional — Claude never reads system directories

---

**Question 4**

During a context audit, Claude reports: "I'm uncertain whether this project uses synchronous or asynchronous database calls." A developer sees this and realizes it's because the codebase has a mix of both (some old sync code, most new async code). What is the BEST response?

A) Ignore it — Claude will figure it out from each file as it reads them
B) Add a clear rule to CLAUDE.md: "This is an async application. All new database calls must use async/await. Legacy sync calls exist in src/legacy/ only."
C) Create a separate CLAUDE.md in the legacy directory explaining the sync code
D) Ask Claude to convert all sync code to async before continuing

---

**Question 5**

Which of the following is the MOST appropriate content for a project's CLAUDE.md?

A) A complete list of all Python packages installed in the virtual environment
B) The full system architecture diagram in ASCII art (50 lines)
C) "Do not use `requests` library — use `httpx` which is already installed and supports async"
D) The API documentation for every endpoint in the project

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **C** | Without CLAUDE.md, each developer's session trains Claude on that developer's prompts and corrections. Over time, different styles emerge. CLAUDE.md provides a shared, consistent baseline. |
| 2 | **B** | Personal preferences belong in user memory (`~/.claude/CLAUDE.md`). Project CLAUDE.md is committed to git and applies to everyone — it's not the right place for personal style preferences. |
| 3 | **B** | Without proper `.claudeignore`, Claude may glob into `__pycache__` and `.venv`. These can contain thousands of files that consume context without contributing useful knowledge about the project. |
| 4 | **B** | The correct response is to codify the rule in CLAUDE.md so Claude always knows the standard for new code. Option C addresses legacy separately (valid but incomplete). Option D is excessive and out of scope. |
| 5 | **C** | This is the ideal CLAUDE.md content: a non-obvious convention (use httpx, not requests) that Claude would have to guess at otherwise, and a reason why (already installed, supports async). The other options are too long, too detailed, or derivable from code. |

---

**Score:**
- 5/5 — You've mastered the context and memory system — move to Module 6
- 3–4/5 — Review CLAUDE.md content guidelines and the memory type distinctions
- 0–2/5 — Re-read this module before continuing — context configuration has a compounding effect on all subsequent work
