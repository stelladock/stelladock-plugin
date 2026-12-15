# StellaDock plugin

Connect your AI assistant to [StellaDock](https://stelladock.com), the operations hub where your AI agents and your team work together: leads, contacts and companies, deals and pipeline, tasks and calendar, content, contracts, client portals and finances.

This repository packages the remote StellaDock MCP server for several clients:

| File | Used by |
|---|---|
| `plugin.json` + `mcp.json` | [Agent Plugins](https://agent-plugins.org/) clients: ChatGPT and Codex plugin directory, Cursor / Grok Build Marketplace |
| `gemini-extension.json` + `GEMINI.md` | Gemini CLI extensions |
| `server.json` | Official MCP Registry |

## Server

- URL: `https://app.stelladock.com/api/mcp/full` (Streamable HTTP)
- Auth: OAuth 2.1 with PKCE and Dynamic Client Registration. On first use you sign in to StellaDock and choose what the assistant may do: read, create and edit, and only if you allow it, sensitive actions. It never gets more access than your role in the workspace.

## Install

- **Gemini CLI:** `gemini extensions install https://github.com/stelladock/stelladock-plugin`, then `/mcp auth stelladock`.
- **Cursor:** install StellaDock from the Marketplace, or add the server URL above under MCP settings.
- **Grok:** grok.com/connectors → New Connector → Custom → paste the server URL above.
- **Other MCP clients:** add the server URL above as a remote MCP server.

More: [stelladock.com/en/mcp](https://stelladock.com/en/mcp) · Support: support@stelladock.com · [Privacy](https://stelladock.com/en/privacidad) · [Terms](https://stelladock.com/en/terminos)

## License

MIT for the files in this repository. The StellaDock service has its own terms.
