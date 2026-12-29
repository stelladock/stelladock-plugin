<h1 align="center">
  <img src=".github/readme/icon.png" width="72" height="72" alt=""><br>
  StellaDock plugin
</h1>

<p align="center">
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.stelladock"><img alt="MCP Registry: com.stelladock/stelladock" src="https://img.shields.io/badge/MCP_Registry-com.stelladock%2Fstelladock-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <img alt="auth: OAuth 2.1 + PKCE" src="https://img.shields.io/badge/auth-OAuth_2.1_%2B_PKCE-2A2A2E?style=flat-square&labelColor=0F0F10">
  <a href="#install"><img alt="Gemini CLI: extension" src="https://img.shields.io/badge/Gemini_CLI-extension-DCF43C?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://agent-plugins.org/"><img alt="Agent Plugins: plugin.json" src="https://img.shields.io/badge/Agent_Plugins-plugin.json-FF8A5B?style=flat-square&labelColor=0F0F10"></a>
</p>

<p align="center"><b>Plug your AI into StellaDock.</b></p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/demo-oscuro.gif">
  <img src=".github/readme/demo-claro.gif" width="900" alt="Animated demo with fictitious data: the user asks their AI what is pending today, StellaDock answers with the items waiting for review, then the AI moves the Cocina Doña Lupe deal to Negotiation and the pipeline board updates">
</picture>
<br><sub>Demo with fictitious data</sub>
</p>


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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-plugin-oscuro.webp">
  <img src=".github/readme/hero-plugin-claro.webp" alt="Your AI moves the Cocina Doña Lupe deal to Negotiation through the StellaDock MCP server (move_deal), shown over the pipeline board">
</picture>

- URL: `https://app.stelladock.com/api/mcp/full` (Streamable HTTP)
- Auth: OAuth 2.1 with PKCE and Dynamic Client Registration. On first use you sign in to StellaDock and choose what the assistant may do: read, create and edit, and only if you allow it, sensitive actions. It never gets more access than your role in the workspace.

## Install

- **Gemini CLI:** `gemini extensions install https://github.com/stelladock/stelladock-plugin`, then `/mcp auth stelladock`.
- **Cursor:** install StellaDock from the Marketplace, or add the server URL above under MCP settings.
- **Grok:** grok.com/connectors → New Connector → Custom → paste the server URL above.
- **Cline:** `cline mcp add stelladock https://app.stelladock.com/api/mcp/full --transport http --yes`, then `cline mcp` → Authorize OAuth. For the editor, see [llms-install.md](llms-install.md).
- **Other MCP clients:** add the server URL above as a remote MCP server.

More: [stelladock.com/en/mcp](https://stelladock.com/en/mcp) · Support: support@stelladock.com · [Privacy](https://stelladock.com/en/privacidad) · [Terms](https://stelladock.com/en/terminos)

## License

MIT for the files in this repository. The StellaDock service has its own terms.
