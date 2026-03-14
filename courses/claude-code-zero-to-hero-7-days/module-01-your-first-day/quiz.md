# Module 1 Quiz — Your First Day with Claude Code

*Instructions: Answer all five questions without referring to your notes. Check the answer key only after completing all questions.*

---

**Question 1**

Which of the following BEST describes Claude Code's core capability compared to tools like GitHub Copilot?

A) Claude Code suggests better code completions in the editor
B) Claude Code reads files, executes commands, and chains multi-step actions autonomously
C) Claude Code generates documentation automatically from code comments
D) Claude Code integrates with more IDEs than other AI tools

---

**Question 2**

Priya runs `claude` from the directory `/Users/priya/techstart/api`. Which files can Claude Code access by default?

A) All files on Priya's machine
B) Only the file she is currently editing in her IDE
C) All files within `/Users/priya/techstart/api` and its subdirectories
D) Only files she explicitly mentions in her prompts

---

**Question 3**

When Claude Code proposes an Edit to a file, what does the developer see before the change is applied?

A) Nothing — edits are applied immediately for speed
B) A diff showing the exact `old_string` being replaced and the `new_string` replacing it
C) A summary description of what will change, but not the actual code
D) A new branch is created automatically so changes can be reviewed later

---

**Question 4**

Which command would you use to start fresh in a Claude Code session — clearing the conversation history and context?

A) `/exit`
B) `/reset`
C) `/clear`
D) `Ctrl+Z`

---

**Question 5**

A developer's `.env` file contains production database credentials. They run Claude Code from the project root. Which statement is TRUE?

A) Claude Code cannot read `.env` files under any circumstances
B) Claude Code can read `.env` if asked or if it decides to explore the project structure — use `.claudeignore` to exclude it
C) Claude Code automatically redacts secrets from `.env` files before reading them
D) `.env` files are only readable if the developer explicitly grants permission in settings

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **B** | Claude Code is an agent — it reads files, runs commands, and executes multi-step tasks. Copilot suggests completions; Claude Code executes tasks. |
| 2 | **C** | Claude Code's workspace is the directory it was launched from and everything within it. It cannot see outside that tree by default. |
| 3 | **B** | Every Edit shows a diff (`-` old line, `+` new line) before applying. The developer approves or rejects each change. |
| 4 | **C** | `/clear` clears the conversation context. `/exit` ends the session entirely. There is no `/reset` command. |
| 5 | **B** | Claude Code can read any file in the working directory including `.env`. Use a `.claudeignore` file to exclude sensitive files. This is covered in Module 5. |

---

**Score:**
- 5/5 — Ready for Module 2
- 3–4/5 — Review the chapters where you missed and try again
- 0–2/5 — Re-read Module 1 before continuing; the foundational concepts matter for everything ahead
