# Module 7 Quiz — Enterprise SDLC Integration

*Answer all five questions before checking the answer key.*

---

**Question 1**

A CTO approves company-wide Claude Code rollout for 80 developers. What is the MOST important step before enabling Claude Code across the entire organization?

A) Install Claude Code on every developer machine simultaneously to ensure consistency
B) Run a 30-day pilot with 2–3 developers, measure results, refine CLAUDE.md and training, then expand incrementally
C) Write a comprehensive CLAUDE.md that covers all possible conventions before anyone uses it
D) Get every developer trained through a formal course before allowing any Claude Code usage

---

**Question 2**

In a GitHub Actions workflow, a job runs `claude --yes --print "Fix all failing tests"` on every push to main. What is the PRIMARY risk?

A) The ANTHROPIC_API_KEY will be exposed in the workflow logs
B) Claude may fix tests by weakening assertions rather than fixing the underlying code, and changes go to main without human review
C) The `--yes` flag is not supported in non-interactive environments
D) Claude Code CI jobs cost too much per push

---

**Question 3**

An engineering team's CLAUDE.md is only updated by the team lead and hasn't been changed in 4 months, despite the team adopting a new testing framework. What is the MOST likely consequence?

A) Claude Code will automatically detect the new framework and update its behavior without a CLAUDE.md change
B) Claude Code will refuse to generate tests until CLAUDE.md is updated
C) Claude Code will consistently use the old testing framework conventions, generating code that doesn't match the team's current standards
D) New developers will see an error when they start Claude Code indicating an outdated CLAUDE.md

---

**Question 4**

A developer wants to use Claude Code in CI to automatically generate PR descriptions. Which configuration correctly protects the Anthropic API key?

A) Hardcode the key in the workflow YAML file with a comment saying "do not share"
B) Store the key in a GitHub secret and reference it as `${{ secrets.ANTHROPIC_API_KEY }}` in the workflow
C) Generate a new key for each CI run and rotate it daily
D) Use the same key as the development environment, stored in `.env` in the repository

---

**Question 5**

Priya is reporting Claude Code's impact to the board at 30 days. Velocity has improved 15% (below the expected 30–50%). What is the MOST likely explanation and appropriate response?

A) Claude Code is not working — abandon the rollout immediately
B) 30 days is too early for full velocity effects; continue measurement at 60 and 90 days, and check if the team has adopted effective prompting patterns
C) The team needs a more advanced model — upgrade to a more expensive tier
D) The CLAUDE.md is wrong — rewrite it from scratch

---

## Answer Key

| Question | Answer | Explanation |
|----------|--------|-------------|
| 1 | **B** | Incremental pilots are the correct rollout strategy. They allow measurement, refinement of CLAUDE.md, and iterative training before scaling. Full simultaneous rollout to 80 developers without a pilot is risky and hard to course-correct. |
| 2 | **B** | The critical risk is unreviewed changes to main (or any branch). Claude may pass tests by weakening them, not by fixing the real issue. Auto-fix in CI without human review is the most dangerous pattern in enterprise Claude Code usage. |
| 3 | **C** | CLAUDE.md must be maintained as the project evolves. A stale CLAUDE.md encoding old conventions means Claude Code generates code using those old conventions — actively working against the team's current standards. |
| 4 | **B** | GitHub Secrets is the correct mechanism. Never hardcode API keys; never commit `.env` files with secrets; key rotation-per-run is impractical and expensive. |
| 5 | **B** | Velocity improvements compound over time as developers become fluent. 30 days is early for full effect. Before drawing conclusions, verify adoption quality (prompting patterns, CLAUDE.md usefulness) and plan to measure at 60 and 90 days. |

---

**Score:**
- 5/5 — You're ready to lead a Claude Code adoption at your company — congratulations on completing the course!
- 3–4/5 — Review the chapters on CI/CD safety and the pilot program design
- 0–2/5 — Re-read Module 7 — the enterprise considerations are critical for safe, scalable adoption

---

*Proceed to the Final Assessment to complete the course.*
