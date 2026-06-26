# MCP Servers — canonical list (all tools)

> Single source for MCP. Each tool loads the SAME servers its own way. To add/change a server,
> edit here first, then update the adapter files below.

## Servers

| Name | Type | Purpose | Command / URL |
|------|------|---------|---------------|
| `figma` | HTTP (local) | Fetch components/layout/tokens from Figma Dev Mode | `http://127.0.0.1:3845/mcp` (Figma Desktop → enable Dev Mode MCP Server) |
| `opendesign` | stdio | Create/convert designs, export assets | `npx -y <opendesign-mcp-package>` |
| `filesystem` | stdio | Read/write artifacts in `docs/`, `src/`, `tests/` | `npx -y @modelcontextprotocol/server-filesystem <project-root>` |

## Loading per tool

| Tool | MCP config file | HTTP server (figma) |
|------|-----------------|---------------------|
| GitHub Copilot (VSCode) | `.vscode/mcp.json` | direct `url` |
| OpenAI Codex | `~/.codex/config.toml` (sample: `.codex/config.toml`) | bridge `npx mcp-remote <url>` |
| Claude Code | `.mcp.json` (project root, committed) | direct `url` (`"type":"http"`) |
| opencode | `opencode.json` → `mcp` block | `"type":"remote"` with `url` |

All four read the same three servers; only declaration syntax differs. stdio servers
(`command`/`args`) are identical across tools.
