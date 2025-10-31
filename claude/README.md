# Claude Code Configuration

This directory contains your portable Claude Code configuration, including custom subagents and MCP server settings.

## Directory Structure

```
~/dotfiles/claude/
├── agents/              # Custom subagent configurations
│   ├── quick-helper.md
│   ├── code-reviewer.md
│   └── architect.md
└── README.md           # This file
```

## Subagents

Your setup includes three specialized subagents optimized for different tasks:

### 1. quick-helper (Haiku Model)
- **Purpose**: Fast, lightweight operations
- **Best for**: File searches, simple edits, quick bash commands
- **Usage**: Delegate routine tasks to save resources
- **Tools**: Read, Glob, Grep, Bash, Edit, Write

```bash
# Example: Use in conversation
"Can you use the quick-helper agent to find all TypeScript files?"
```

### 2. code-reviewer (Sonnet Model)
- **Purpose**: Code quality and security review
- **Best for**: Bug detection, security analysis, best practices
- **Usage**: Review PRs, find vulnerabilities, improve code quality
- **Full tool access**: All available tools

```bash
# Example: Use in conversation
"Have the code-reviewer agent analyze this authentication code for security issues"
```

### 3. architect (Opus Model)
- **Purpose**: Complex system design and architecture
- **Best for**: System design, architecture decisions, complex refactoring
- **Usage**: Major architectural decisions, scaling strategies
- **Full tool access**: All available tools

```bash
# Example: Use in conversation
"Use the architect agent to design a scalable microservices architecture for this app"
```

## MCP Servers

Your setup includes these Model Context Protocol servers:

### github
- **Purpose**: GitHub integration (issues, PRs, repositories)
- **Authentication**: Run `/mcp` in Claude Code to authenticate
- **Capabilities**: Create issues, manage PRs, search code

### brave-search
- **Purpose**: Web search capabilities
- **Authentication**: May require API key setup
- **Capabilities**: Search the web for current information

### fetch
- **Purpose**: HTTP requests and web content fetching
- **Capabilities**: Fetch web pages, call APIs, download content

## Setup Instructions

### Initial Setup (Already Done!)

The configuration is symlinked to your home directory:
```bash
~/.claude/agents -> ~/dotfiles/claude/agents
```

### Version Control

To sync this configuration across machines:

```bash
cd ~/dotfiles
git init
git add claude/
git commit -m "Add Claude Code configuration"
git remote add origin <your-git-repo>
git push -u origin main
```

### Setup on New Machine

```bash
# Clone your dotfiles
git clone <your-git-repo> ~/dotfiles

# Create symlink
mkdir -p ~/.claude
ln -s ~/dotfiles/claude/agents ~/.claude/agents

# Install MCP servers
claude mcp add --transport http github https://mcp.run/@modelcontextprotocol/server-github
claude mcp add --transport http brave-search https://mcp.run/@modelcontextprotocol/server-brave-search
claude mcp add --transport http fetch https://mcp.run/@modelcontextprotocol/server-fetch
```

## Using Subagents

### In Conversation
Simply mention the agent by name:
```
"Use the quick-helper to search for all API endpoints"
"Have the code-reviewer check this code"
"Ask the architect to design a caching strategy"
```

### View Available Agents
```bash
# In Claude Code
/agents
```

### Programmatic Use
```bash
# Run Claude with specific agent from CLI
claude --agents quick-helper "search for TODO comments"
```

## MCP Server Management

### List Servers
```bash
claude mcp list
```

### Authenticate
```bash
# In Claude Code interactive mode
/mcp
```

### Add New Server
```bash
claude mcp add --transport http <name> <url>
```

### Remove Server
```bash
claude mcp remove <name>
```

## Resource Optimization Tips

1. **Use Haiku for routine tasks**: The quick-helper agent uses the fastest, most cost-effective model
2. **Reserve Opus for complex problems**: The architect agent is powerful but more resource-intensive
3. **Delegate wisely**: Let subagents handle specialized tasks while you focus on coordination
4. **Batch similar tasks**: Group similar operations together for efficiency

## Advanced: Custom Subagents

To create your own subagent:

```bash
# Create new agent file
nano ~/dotfiles/claude/agents/my-agent.md
```

Add YAML frontmatter and instructions:
```markdown
---
name: my-agent
description: What this agent does
model: haiku  # or sonnet, opus
tools: Read,Grep,Bash  # Optional: specific tools only
---

You are a specialized agent that...
```

## Troubleshooting

### Agents not showing up
```bash
# Verify symlink
ls -la ~/.claude/agents

# Should show symlink to ~/dotfiles/claude/agents
```

### MCP servers failing
```bash
# Check server status
claude mcp list

# Authenticate if needed
# In Claude Code: /mcp
```

### Reset configuration
```bash
# Remove symlink and recreate
rm ~/.claude/agents
ln -s ~/dotfiles/claude/agents ~/.claude/agents
```

## Resources

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [MCP Server Directory](https://mcp.run)
- [Subagent Configuration Guide](https://docs.claude.com/en/docs/claude-code/subagents)

## Multi-Model Strategy

While Claude Code uses Claude models natively, you can extend functionality:

1. **Different Claude Models**: Use Haiku/Sonnet/Opus strategically via subagents
2. **External Services via MCP**: Integrate tools that use other AI services
3. **Custom LLM Gateway**: Route requests through custom infrastructure (advanced)

Your current setup optimizes resource distribution across Claude's model family, which provides excellent performance and cost efficiency.

---

**Setup Date**: October 31, 2025
**Configuration Version**: 1.0
**Last Updated**: October 31, 2025
