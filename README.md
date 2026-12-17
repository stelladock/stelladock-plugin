# StellaDock plugin

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-plugin-oscuro.webp">
  <img src=".github/readme/hero-plugin-claro.webp" alt="StellaDock plugin: an AI assistant moves a deal to Negotiation through the StellaDock MCP server, shown over the pipeline board">
</picture>

Connect your AI assistant to [StellaDock](https://stelladock.com), the operations hub where your AI agents and your team work together: leads, contacts and companies, deals and pipeline, tasks and calendar, content, contracts, client portals and finances.

## Screenshots

What your assistant reads and changes, from a demo workspace with fictitious data.

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pipeline-oscuro.webp">
  <img src=".github/readme/pipeline-claro.webp" alt="Sales pipeline board with deals by stage, open and weighted value">
</picture>

<sub><b>Pipeline</b> · deals by stage</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/leads-oscuro.webp">
  <img src=".github/readme/leads-claro.webp" alt="Leads list with status, source and value">
</picture>

<sub><b>Leads</b> · first contact until they qualify</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/bandeja-oscuro.webp">
  <img src=".github/readme/bandeja-claro.webp" alt="Approvals screen: content ideas proposed by the team waiting for approve or reject">
</picture>

<sub><b>Approvals</b> · nothing goes out without a person's OK</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/calendario-oscuro.webp">
  <img src=".github/readme/calendario-claro.webp" alt="Weekly calendar with tasks and meetings">
</picture>

<sub><b>Calendar</b> · tasks, meetings and blocked time</sub>

</td>
</tr>
</table>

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
