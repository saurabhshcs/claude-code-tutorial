# Chapter 7.1 — Security, Permissions & Safe Autonomy

## The Trust Model

Claude Code operates on a graduated trust model. You start with maximum safety (approve everything) and selectively expand autonomy as you build confidence. This is not a limitation — it's a design that matches how you'd onboard any new team member.

On day one, you'd watch a new junior developer's commits before approving them. Over time, as they demonstrate good judgment, you extend more autonomy. Claude Code works the same way.

---

## Permission Modes

### Default Mode (Prompt for Everything)

Claude asks for permission before:
- Writing or editing any file
- Running any bash command
- Pushing to any remote branch
- Making any git commit

This is the correct mode for:
- Your first week with Claude Code
- Working in production codebases
- High-risk changes (auth, payments, data migrations)
- Situations where you want full auditability

### Permission Allowlists

Configure specific actions that can proceed without prompting:

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff*)",
      "Bash(pytest*)",
      "Bash(python -m black*)",
      "Read(*)",
      "Edit(tests/*)"
    ],
    "deny": [
      "Bash(git push --force*)",
      "Bash(rm -rf*)",
      "Bash(sudo*)"
    ]
  }
}
```

The allow/deny lists support glob patterns. Allowlisted actions run without prompting; denylisted actions are blocked entirely.

### Auto-Approve Mode (--yes)

The `--yes` flag auto-approves all prompts. Use this only:
- In CI/CD pipelines (covered in Chapter 7.3)
- In isolated test environments
- For well-defined, scoped tasks you've already validated

**Never** use `--yes` in a production codebase interactively. The time saved is not worth the risk.

---

## What Claude Code Never Does By Default

Claude Code has hard-coded safety limits that are not configurable:
- Never pushes to `main` or `master` without explicit confirmation
- Never runs `git reset --hard` without confirmation
- Never deletes files without confirmation (even with `--yes`)
- Never exposes API keys or secrets in responses

These are not prompt-configurable. They're in the tool itself.

---

## Enterprise Security Considerations

### Data Privacy

Claude Code sends your prompts and file contents to Anthropic's API. For most enterprise use cases, review:
- Your company's data classification policy: which code is confidential vs. internal?
- Anthropic's enterprise data agreements for your subscription tier
- Whether any code contains regulated data (PII, PHI, payment card data)

Best practice: `.claudeignore` any files containing regulated or classified data.

### Audit Logging

Claude Code sessions are not logged by default. For enterprise environments requiring audit trails:
- Use PostToolUse hooks to log all file modifications
- Capture git history (Claude Code's file changes all show up in git)
- Consider Anthropic's enterprise tier, which may offer additional audit capabilities

### Credential Management

Every engineer using Claude Code needs an Anthropic API key. Centralize this through:
- A secrets manager (HashiCorp Vault, AWS Secrets Manager) that distributes keys
- Enforce API key rotation policy
- Monitor API usage through the Anthropic console for unexpected patterns

---

## The Security Review Checklist for New Installations

Before rolling out Claude Code to a team:

- [ ] `.claudeignore` excludes all `.env` files and secrets directories
- [ ] Permission `deny` list includes `rm -rf`, `sudo`, and force pushes to protected branches
- [ ] API keys are stored in a secrets manager, not in shell profiles
- [ ] CLAUDE.md includes explicit "do not log or output" rules for any data types that are regulated
- [ ] Developers understand: Claude reads files it's given access to — classified code requires classified sessions

---

## Common Mistakes

- **Using `--yes` interactively on production codebases**: This is the most common enterprise security mistake. Reserve auto-approve for CI pipelines with scoped, validated tasks.
- **Not setting up deny rules for destructive commands**: Without a deny rule, `rm -rf` is just a confirmation prompt — a developer might approve it accidentally under time pressure.
- **Sharing API keys across the team**: Each developer should have their own API key. Shared keys make it impossible to audit who made which AI-assisted changes.

---

## In This Chapter You Learned:

- Permission modes range from fully manual (default) to auto-approve (CI only) — match the mode to the risk level of the task and environment
- Hard-coded safety limits (no force push to main, no unconfirmed deletes) are not configurable — they're the last line of defense
- Enterprise security requires: `.claudeignore` for sensitive files, deny lists for destructive commands, individual API keys, and awareness of data classification requirements
