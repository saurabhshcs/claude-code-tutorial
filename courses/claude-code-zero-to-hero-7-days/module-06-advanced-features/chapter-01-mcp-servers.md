# Chapter 6.1 — MCP Servers: Extending Claude Code's Reach

## Claude Code's Native Tools Are Just the Start

Out of the box, Claude Code can read files, write files, run bash commands, search code, and interact with git. For most development tasks, that's enough.

But what if you want Claude Code to:
- Query your Jira board and reference ticket context in its responses
- Look up records in your production database (read-only)
- Search your internal documentation wiki
- Interact with your CI/CD pipeline
- Call your company's internal APIs

That's what MCP servers enable.

---

## What is MCP?

**MCP (Model Context Protocol)** is an open protocol that defines how external tools connect to Claude Code as "servers" that Claude can call, just like it calls its built-in tools (Read, Edit, Bash).

The mental model: Claude Code's built-in tools are hardcoded. MCP servers are plug-in tools. You configure which MCP servers to connect, and Claude can then use those servers' tools in addition to its built-in set.

Each MCP server exposes:
- **Tools**: Functions Claude can call (e.g., "search Jira tickets", "query database")
- **Resources**: Data sources Claude can read (e.g., documentation pages)
- **Prompts**: Template prompts the server provides

---

## Configuring MCP Servers

MCP servers are configured in `~/.claude/settings.json` (global) or `.claude/settings.json` (project-level):

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_CONNECTION_STRING": "${DATABASE_URL}"
      }
    }
  }
}
```

After restarting Claude Code, these servers' tools become available alongside the built-in tools.

---

## Commonly Used MCP Servers

| Server | What It Does | Install |
|--------|-------------|---------|
| `@modelcontextprotocol/server-github` | Read repos, issues, PRs, commits | `npx @mcp/server-github` |
| `@modelcontextprotocol/server-postgres` | Read-only PostgreSQL queries | `npx @mcp/server-postgres` |
| `@modelcontextprotocol/server-filesystem` | Access files outside working directory | `npx @mcp/server-filesystem` |
| `@modelcontextprotocol/server-slack` | Read Slack channels, send messages | `npx @mcp/server-slack` |
| `@modelcontextprotocol/server-brave-search` | Web search with Brave | `npx @mcp/server-brave-search` |

Many companies build custom MCP servers for their internal tools. The protocol is open — any developer can build one.

---

## Using MCP in Practice

Once configured, using an MCP server is transparent:

```
Look up GitHub issue #234 and summarize what the bug is before I fix it.
```

Claude uses the GitHub MCP server's "get issue" tool, reads the issue content, and includes it in its context — just as naturally as reading a local file.

```
Query the production database for the last 5 failed transactions.
Display them in a table.
```

Claude uses the PostgreSQL MCP server (read-only) to execute the query and format the results. It never needs you to copy-paste the results from another terminal.

---

## Security Considerations for MCP

MCP servers run as separate processes on your machine — they're not sandboxed by default.

**Best practices:**
- Only install MCP servers from trusted sources
- Use read-only database connections for database MCP servers
- Use environment variables (not hardcoded values) for API tokens in settings.json
- Review the source code of any MCP server before using it with sensitive data
- For production databases, use a read-only user with minimal permissions

> **Pro Tip:** Start with one MCP server, validate that it works as expected, and add more incrementally. Don't configure 10 servers at once — troubleshooting becomes much harder.

---

## Common Mistakes

- **Putting API tokens directly in settings.json**: Settings files can end up in git. Always use environment variables: `"${GITHUB_TOKEN}"` not `"ghp_yourtokenhere"`.
- **Using MCP servers with write access to production systems**: Databases, Slack, GitHub — if Claude can write, it can make mistakes. Default to read-only MCP configurations and escalate carefully.
- **Expecting MCP servers to make Claude smarter**: MCP extends Claude's reach to external data, not its reasoning capability. The quality of Claude's analysis still depends on the quality of your prompts.

---

## In This Chapter You Learned:

- MCP servers are plug-in tools that extend Claude Code to external systems — databases, APIs, git platforms, internal tools
- Configuration goes in `settings.json` using environment variables for secrets
- Security principle: start with read-only MCP access; escalate write access carefully and deliberately
