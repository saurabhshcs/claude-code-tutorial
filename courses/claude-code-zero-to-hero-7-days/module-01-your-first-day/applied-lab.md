# Applied Lab 1 — Set Up and Ship

## Overview

You've read about Claude Code. Now you'll use it. This lab takes you through a complete first-day workflow: install, authenticate, explore a codebase, and make your first real code change.

**What you'll build:** A simple Python script with a bug, which you'll fix and extend using Claude Code.

**Estimated time:** 45–60 minutes

**What you'll produce:** A working Python script committed to a git repository — your first artifact shipped with Claude Code.

---

## Part 1: Installation and Setup (10 minutes)

### Step 1: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

Expected output: `claude-code/1.x.x` (version number will vary)

### Step 2: Configure your API key

```bash
export ANTHROPIC_API_KEY="your-key-here"
# Add to ~/.zshrc or ~/.bashrc for persistence
```

### Step 3: Create a practice project

```bash
mkdir claude-lab-1
cd claude-lab-1
git init
```

---

## Part 2: Create the Starting Files (5 minutes)

Create these two files manually (not with Claude Code — you need something to work with):

**`calculator.py`:**
```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    # BUG: This will crash on division by zero
    return a / b

def calculate(operation, a, b):
    if operation == "add":
        return add(a, b)
    elif operation == "subtract":
        return subtract(a, b)
    elif operation == "multiply":
        return multiply(a, b)
    elif operation == "divide":
        return divide(a, b)
    # BUG: No handling for unknown operations

if __name__ == "__main__":
    print(calculate("add", 10, 5))
    print(calculate("divide", 10, 0))  # This will crash
```

**`README.md`:**
```markdown
# Calculator

A simple calculator module.
```

---

## Part 3: Explore with Claude Code (10 minutes)

Start Claude Code:

```bash
claude
```

Try these prompts in order and observe what Claude does:

**Prompt 1 — Orient:**
```
What is in this project? Give me a brief overview.
```
*What to notice: Does Claude read the files automatically? Does it spot the bugs?*

**Prompt 2 — Ask a specific question:**
```
What will happen when I run calculator.py as written?
```
*What to notice: Does Claude trace through the logic and identify both bugs?*

---

## Part 4: Fix the Bugs with Claude Code (15 minutes)

**Prompt 3 — Fix the bugs:**
```
Fix both bugs in calculator.py:
1. Division by zero should raise a ValueError with a clear message
2. Unknown operations should raise a ValueError listing the valid operations
Keep the changes minimal — don't refactor anything else.
```

*Review each proposed edit carefully before approving. Check that the fix matches your expectation.*

**Verify your understanding:** After approving, ask:
```
Walk me through the changes you made and why each one is correct.
```

---

## Part 5: Extend the Calculator (10 minutes)

**Prompt 4 — Add a feature:**
```
Add a power() function to calculator.py that raises a number to an exponent,
and wire it into the calculate() function with the operation name "power".
Follow the same pattern as the existing functions.
```

Review the changes. Run the script manually to verify:

```bash
python3 calculator.py
```

---

## Part 6: Add a Test File (10 minutes)

**Prompt 5 — Generate tests:**
```
Write a pytest test file called test_calculator.py that tests all five operations
in the calculate() function, including the error cases (division by zero,
unknown operation, and power with a zero exponent).
```

Run the tests:

```bash
pip install pytest  # if needed
pytest test_calculator.py -v
```

All tests should pass. If any fail, ask Claude:
```
Test X is failing with error: [paste the error here]. Fix it.
```

---

## Part 7: Commit Your Work (5 minutes)

**Prompt 6 — Use Claude for a commit:**
```
Create a git commit for the changes we made. Stage all modified files and
write a clear commit message following conventional commits format.
```

Review the commit message before approving.

---

## Reflection Questions

After completing the lab, think through these:

1. At which step did Claude Code surprise you? What did it do that you didn't expect?
2. Did you reject any of Claude's proposed changes? If so, why?
3. How is this workflow different from using ChatGPT or Copilot?
4. What would have taken the most time if you'd done this manually?

---

## Success Criteria

You've completed this lab successfully if:

- [ ] Claude Code is installed and running
- [ ] Both bugs in `calculator.py` are fixed
- [ ] The `power()` function is added and wired up
- [ ] `test_calculator.py` exists and all tests pass
- [ ] At least one git commit was created through Claude Code
- [ ] You reviewed and understood every change Claude proposed
