---
name: mcp
description: Explore, document, or troubleshoot MCP (Model Context Protocol) servers in this project. Use when asked about MCP tools, servers, or configuration.
argument-hint: [explore | list | add | troubleshoot]
allowed-tools: Read, Glob, Grep, Bash
---

MCP task: $ARGUMENTS

## What is MCP?

MCP (Model Context Protocol) is the plugin system for Claude Code. MCP servers expose tools, resources, and prompts to Claude via a standardized protocol. Servers are configured in `settings.json` under the `mcpServers` key.

## Actions

Based on $ARGUMENTS, perform the appropriate action:

### `explore` or no argument — Survey MCP in this project
1. Read `.claude/settings.json` and `~/.claude/settings.json` for `mcpServers` entries
2. List all configured servers with their transport (`stdio` vs `sse`), command, and any args
3. For each server, describe what tools/resources it likely exposes based on its name and config
4. Note any servers that look misconfigured (missing command, wrong path, etc.)

### `list` — List all active MCP tools
Run:
```bash
# Check active MCP tools in current session via settings
cat ~/.claude/settings.json | jq '.mcpServers'
cat .claude/settings.json 2>/dev/null | jq '.mcpServers'
```
Then summarize every tool name and its purpose.

### `add` — Add a new MCP server
Ask the user for:
- Server name (used as the key in config)
- Transport type: `stdio` (local process) or `sse` (remote HTTP)
- For stdio: the command and args to launch the server
- For sse: the URL

Then use the `update-config` skill to add the server to settings.

### `troubleshoot` — Debug an MCP server issue
1. Check if the server is listed in settings.json
2. Verify the command/binary exists and is executable
3. Check for common issues:
   - Missing `npx`/`uvx` in PATH
   - Wrong working directory
   - Missing environment variables
   - Port conflicts (for SSE servers)
4. Suggest fixes for any issues found

## MCP Server Config Format (reference)

```json
{
  "mcpServers": {
    "server-name": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@some/mcp-server"],
      "env": {
        "API_KEY": "..."
      }
    }
  }
}
```
