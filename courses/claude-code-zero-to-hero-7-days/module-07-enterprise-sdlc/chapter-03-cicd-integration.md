# Chapter 7.3 — CI/CD Integration Patterns

## Claude Code Without a Human in the Loop

Every pattern covered so far assumes a human is watching, reviewing, and approving Claude's actions. In CI/CD pipelines, there is no human. Claude Code must run autonomously, with scoped, well-defined tasks and strict safety boundaries.

This requires a different configuration and a different mental model.

---

## Non-Interactive Mode

Claude Code's `--print` flag runs a single prompt non-interactively and exits:

```bash
claude --print "Review the test coverage for the changes in this PR and report any missing tests"
```

The `--yes` flag auto-approves all actions (use only in CI with scoped permissions):

```bash
claude --yes --print "Run the test suite and fix any failing tests that are caused by the changes in this PR"
```

Combining both:
```bash
result=$(claude --print "Generate a PR description for the changes in git diff HEAD~1")
echo "$result"
```

---

## CI/CD Use Cases (Safe)

These are the use cases where Claude Code in CI provides clear value with manageable risk:

### 1. Automated PR Description Generation

```yaml
# .github/workflows/pr-description.yml
name: Generate PR Description
on:
  pull_request:
    types: [opened]
jobs:
  generate-description:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0
      - run: npm install -g @anthropic-ai/claude-code
      - name: Generate PR description
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          description=$(claude --print "Analyze the git diff and write a comprehensive PR description covering: what changed, why, and how to test it")
          gh pr edit ${{ github.event.number }} --body "$description"
```

### 2. Test Coverage Verification

```yaml
- name: Verify test coverage for changed files
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  run: |
    result=$(claude --print "
    Check if every new function added in this PR has a corresponding test.
    Output a list of untested functions, or 'ALL_COVERED' if coverage is complete.
    " 2>&1)
    echo "$result"
    if echo "$result" | grep -v "ALL_COVERED" | grep -q "def \|function "; then
      echo "::error::Some new functions are missing tests"
      exit 1
    fi
```

### 3. Automated Code Review Comment

Use Claude to post a first-pass review comment with specific findings before the human review.

---

## CI/CD Use Cases (High Risk — Avoid)

These patterns are tempting but dangerous:

| Pattern | Why It's Risky |
|---------|----------------|
| Auto-fix all test failures in CI | Claude may "fix" tests by weakening assertions rather than fixing the code |
| Auto-merge PRs that Claude generates | No human review gate = no quality guarantee |
| Auto-deploy based on Claude's assessment | Claude cannot evaluate production readiness as well as a human |
| Auto-generate and commit code in CI | Unreviewed AI code committed to main without any human gate |

The pattern: Claude Code in CI is best for **analysis and reporting**, not for **taking actions that affect production**.

---

## Security for CI Claude Code

```yaml
env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}  # GitHub secret, not hardcoded

# Restrict Claude Code to read-only operations in CI by not passing --yes
# and ensuring the workflow only calls --print (no file modification)
```

**CI-specific security rules:**
- Store API keys in your CI secret manager (GitHub Secrets, GitLab CI Variables, etc.)
- Never pass `--yes` for tasks that could modify the repository unless you've explicitly scoped and tested the task
- Limit Claude Code CI jobs to analysis tasks (read, report) — keep write tasks (fix, commit) for human-supervised contexts
- Set a cost budget alert in the Anthropic console for CI usage — runaway CI jobs can generate unexpected costs

---

## Common Mistakes

- **Running Claude Code CI jobs on every commit**: This can generate significant API costs for busy repositories. Trigger Claude Code CI steps only on PR events, not on every push.
- **No timeout on Claude Code CI steps**: Add a step-level timeout (5–10 minutes) to prevent runaway Claude Code sessions from blocking your pipeline indefinitely.
- **Trusting Claude's CI output without validation**: Always parse and validate Claude's output before using it to make CI pass/fail decisions. A free-form text response is not a reliable structured output.

---

## In This Chapter You Learned:

- Non-interactive mode (`--print`, `--yes`) is how Claude Code runs in CI without human prompting
- Safe CI use cases are analysis and reporting (PR descriptions, coverage checks, code review); risky use cases are unreviewed auto-commits and auto-deploys
- API key security in CI follows the same pattern as any other secret — use your CI platform's secrets manager, never hardcode
