# Chapter 4.3 — Working with Git and GitHub Through Claude

## Claude as Your Git Operator

Claude Code understands git deeply — not just the commands, but the conventions: feature branches, conventional commit messages, PR descriptions that reviewers actually read, and commit granularity that makes git history useful.

When you ask Claude Code to "commit this work," you get a commit with a meaningful message, correctly staged files, and an appropriate scope. When you ask it to "open a PR," you get a PR description that covers what changed, why, and how to test it.

This section covers the git patterns that make Claude Code genuinely useful for team workflows, not just solo work.

---

## Creating and Managing Branches

Ask Claude to create branches the same way you'd ask a human:

```
Create a feature branch for adding email verification to the registration flow.
Use our convention: feat/short-description
```

Claude will:
1. Check the current branch
2. Pull the latest main (if you ask it to)
3. Create and switch to the new branch
4. Confirm the branch name and current state

**Useful context to provide:**
```
We branch off main. Our convention is feat/, fix/, chore/, refactor/.
Create a branch for the rate limiting feature.
```

---

## Committing Work Incrementally

The most common mistake with Claude Code and git: letting Claude commit everything in one giant commit at the end. Better pattern: commit as you go, one logical unit at a time.

**Pattern — commit per feature unit:**
```
We've finished the rate limiter middleware. Stage and commit just those files
before we move to the route decorators. Use conventional commits format.
```

Claude's conventional commit messages follow the pattern:
- `feat(auth): add JWT refresh token endpoint`
- `fix(payments): prevent division by zero in amount calculation`
- `test(users): add integration tests for registration flow`
- `chore(deps): upgrade pydantic from v1 to v2`

**Reviewing before committing:**
```
Before committing, show me what's staged and what the commit message will be.
```

Always review the staged files — Claude is usually right, but occasionally stages files you didn't intend to include.

---

## Reading Git History and Diffs

Claude Code can read git history, blame, and diffs to help with debugging and code review:

```
Show me what changed in the payments module in the last 3 commits.
```

```
Who last modified the rate_limit middleware and what did they change?
```

```
What's the diff between main and this branch for the auth module only?
```

This is particularly valuable when debugging regressions: "What changed between last Tuesday's deploy and today's?" Claude can read `git log` output and correlate changes with bug reports.

---

## Creating Pull Requests with gh CLI

Claude Code uses the `gh` CLI to create pull requests. Make sure `gh` is authenticated:

```bash
gh auth login
```

Then ask Claude to create the PR:

```
Create a pull request for this branch. Title: "Add rate limiting to all API endpoints".
The description should cover: what was added, why (security requirement), how to test it,
and any breaking changes (none in this case).
```

Claude generates a structured PR description:

```markdown
## Summary
- Added token-bucket rate limiting (100 req/min per user) to all authenticated endpoints
- Rate limit headers included in all responses (X-RateLimit-Remaining, X-RateLimit-Reset)
- 429 responses include Retry-After header

## Why
Per security review SR-2026-03, all API endpoints must implement rate limiting
to prevent credential stuffing and API abuse.

## Testing
1. Run `pytest tests/test_rate_limiting.py`
2. Manual: send 101 requests to any endpoint within 60 seconds — should receive 429 on the 101st

## Breaking Changes
None — rate limits only apply to requests exceeding the threshold.
```

---

## The Safe Git Operations List

Claude Code will execute these without hesitation:
- `git status`, `git log`, `git diff` (read-only)
- `git checkout -b` (create branch)
- `git add`, `git commit` (local changes)
- `git push` to a feature branch

Claude Code will **ask for confirmation** before:
- `git push` to main or master
- `git reset --hard`
- `git rebase`
- `git branch -D` (force-delete)

This matches the risk profile: local, reversible operations are fast-tracked; potentially destructive or shared-state operations need your explicit approval.

---

## Common Mistakes

- **Committing everything at once at the end**: Results in one giant commit that's impossible to read in git log. Commit incrementally — it makes code review and git bisect dramatically easier.
- **Not reviewing staged files before committing**: `git add .` (or its equivalent) can accidentally include build artifacts, `.env` files, or unrelated changes. Ask Claude to show you what will be staged.
- **Creating PRs before tests pass**: Ask Claude to run the test suite before creating the PR.

---

## In This Chapter You Learned:

- Claude Code understands git conventions — conventional commits, feature branches, PR descriptions — not just raw git commands
- The safe-operations model: Claude fast-tracks reversible local operations and asks for confirmation before anything touching shared branches
- Commit incrementally as you work — one logical unit per commit — rather than one giant commit at the end
