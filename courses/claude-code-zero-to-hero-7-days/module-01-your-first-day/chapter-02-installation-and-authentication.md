# Chapter 1.2 — Installation & Authentication in 5 Minutes

## Priya's Setup Call

Priya scheduled a 30-minute onboarding call with each developer. By the second call she realized: setup took 4 minutes. The other 26 minutes were spent on "wait, this actually works like that?" conversations. The technical barrier to getting started is tiny. The conceptual one is where the real work begins.

Let's eliminate the technical barrier right now.

---

## Prerequisites Checklist

Before you install, confirm:

- [ ] **Node.js 18+** — run `node --version` in your terminal. If missing, install from [nodejs.org](https://nodejs.org)
- [ ] **An Anthropic account** — sign up at [console.anthropic.com](https://console.anthropic.com)
- [ ] **An API key** — in your Anthropic console, go to API Keys → Create Key. Copy it somewhere safe. You will only see it once.
- [ ] **Terminal access** — macOS Terminal, Linux shell, or Windows Terminal with WSL2

---

## Installation

Claude Code is distributed as an npm package. One command:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify the installation:

```bash
claude --version
```

You should see a version number like `1.x.x`. If you see `command not found`, your npm global bin directory may not be in your PATH. Fix with:

```bash
# macOS / Linux
export PATH="$PATH:$(npm config get prefix)/bin"

# Then add that line to your ~/.zshrc or ~/.bashrc for persistence
```

---

## Authentication

Claude Code needs your Anthropic API key. You have two options:

### Option A: Environment Variable (Recommended for most developers)

```bash
export ANTHROPIC_API_KEY="sk-ant-your-key-here"
```

For persistence, add this to your shell profile (`~/.zshrc`, `~/.bashrc`, or `~/.profile`):

```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

### Option B: Interactive Login

When you first run `claude`, it will prompt you to enter your API key interactively and store it securely in your system keychain.

```bash
claude
# First-run wizard will appear and ask for your API key
```

> **Pro Tip:** Never hardcode your API key in files or commit it to git. Use environment variables or a secrets manager. Claude Code will remind you of this too.

---

## Your First Run

Navigate to any project directory (or create an empty one to experiment):

```bash
mkdir my-first-claude-session
cd my-first-claude-session
claude
```

You'll see the Claude Code REPL prompt:

```
Claude Code v1.x.x
Working directory: /Users/you/my-first-claude-session
>
```

Type `hello` and press Enter. Claude will respond. You're in.

To exit at any time: type `/exit` or press `Ctrl+C`.

---

## Platform-Specific Notes

### macOS
- Works out of the box with the standard Terminal or iTerm2
- If you use Homebrew's Node, ensure the global bin is in PATH

### Linux
- Same as macOS. If using `nvm`, install Claude Code with your active Node version:
  ```bash
  nvm use 20
  npm install -g @anthropic-ai/claude-code
  ```

### Windows
- Requires WSL2 (Windows Subsystem for Linux). Install WSL2 first, then follow the Linux instructions inside WSL2.
- Native Windows PowerShell support is limited — WSL2 is the recommended path.

---

## What Priya Noticed

When Priya ran Claude Code for the first time in TechStart's main repository, Claude immediately said something like:

> "I can see this is a Node.js project using Express. The `src/` directory has your routes, `tests/` has Jest tests, and there's a `CLAUDE.md` file I'll load for project-specific instructions..."

She hadn't told it any of that. Claude Code scanned the directory automatically. That moment — realizing the tool *already understands your project* — is when most developers go from skeptical to converted.

---

## Common Mistakes

- **Using an expired or invalid API key**: Double-check your key in the Anthropic console. Keys can be revoked if you accidentally commit them to a public repo.
- **Installing in the wrong Node version**: Claude Code requires Node 18+. If you manage multiple Node versions with `nvm`, make sure you've installed globally on the right version.
- **Running Claude Code outside a project directory**: It works anywhere, but it's most powerful when run from your project root where it can read your codebase.

---

## In This Chapter You Learned:

- Claude Code installs with a single `npm install -g` command and requires Node.js 18+
- Authentication uses your Anthropic API key — store it as an environment variable, never in code
- The first-run experience shows Claude Code automatically scanning and understanding your project structure
