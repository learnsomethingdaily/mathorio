# Mathorio MCP server

Math lessons with clear examples and a daily math challenge, from first steps to algebra.

Mathorio (https://mathorio.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://mathorio.com/mcp` (Streamable HTTP)

## Tools

- `find_math_lesson`: Find a free math lesson with explanation and practice
- `daily_math_challenge`: Today's daily math problem

Every answer is a short summary with a link to the full page on Mathorio.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://mathorio.com/mcp`.
- **Claude Code:** `claude mcp add --transport http mathorio https://mathorio.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://mathorio.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/mathorio`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "mathorio": { "url": "https://mathorio.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "mathorio": { "type": "http", "url": "https://mathorio.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://mathorio.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.mathorio/mathorio`.

## Privacy

The server is read only and keeps no conversation data. See https://mathorio.com/privacy.

## Support

https://mathorio.com/contact
