<h1 align="center">
  <img src=".github/readme/icon.png" width="72" height="72" alt=""><br>
  Plugin de StellaDock
</h1>

<p align="center">
  <a href="LICENSE"><img alt="licencia: MIT" src="https://img.shields.io/badge/licencia-MIT-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.stelladock"><img alt="MCP Registry: com.stelladock/stelladock" src="https://img.shields.io/badge/MCP_Registry-com.stelladock%2Fstelladock-2A2A2E?style=flat-square&labelColor=0F0F10"></a>
  <img alt="acceso: OAuth 2.1 + PKCE" src="https://img.shields.io/badge/acceso-OAuth_2.1_%2B_PKCE-2A2A2E?style=flat-square&labelColor=0F0F10">
  <a href="#instalar"><img alt="Gemini CLI: extensión" src="https://img.shields.io/badge/Gemini_CLI-extensi%C3%B3n-DCF43C?style=flat-square&labelColor=0F0F10"></a>
  <a href="https://agent-plugins.org/"><img alt="Agent Plugins: plugin.json" src="https://img.shields.io/badge/Agent_Plugins-plugin.json-FF8A5B?style=flat-square&labelColor=0F0F10"></a>
</p>

<p align="center"><b>Conecta tu IA a StellaDock.</b></p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/demo-oscuro.gif">
  <img src=".github/readme/demo-claro.gif" width="900" alt="Demo animada con datos ficticios: el usuario le pregunta a su IA qué tiene pendiente hoy, StellaDock responde con lo que espera revisión y después la IA mueve el trato de Cocina Doña Lupe a Negociación y el tablero del pipeline se actualiza">
</picture>
<br><sub>Demo con datos ficticios</sub>
</p>

Conecta tu asistente de IA a [StellaDock](https://stelladock.com), el centro de operaciones donde trabajan juntos tus agentes de IA y tu equipo: leads, contactos y empresas, tratos y pipeline, tareas y calendario, contenido, contratos, portales de clientes y finanzas.

## Capturas

Lo que tu asistente lee y cambia, en un espacio de demostración con datos ficticios.

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pipeline-oscuro.webp">
  <img src=".github/readme/pipeline-claro.webp" alt="Tablero del pipeline de ventas con tratos por etapa, valor abierto y ponderado">
</picture>

<sub><b>Pipeline</b> · tratos por etapa</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/leads-oscuro.webp">
  <img src=".github/readme/leads-claro.webp" alt="Lista de leads con estado, origen y valor">
</picture>

<sub><b>Leads</b> · del primer contacto hasta que califican</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/bandeja-oscuro.webp">
  <img src=".github/readme/bandeja-claro.webp" alt="Pantalla de aprobaciones: ideas de contenido que propone el equipo esperando que alguien las apruebe o las rechace">
</picture>

<sub><b>Aprobaciones</b> · nada sale sin el OK de una persona</sub>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/calendario-oscuro.webp">
  <img src=".github/readme/calendario-claro.webp" alt="Calendario semanal con tareas y reuniones">
</picture>

<sub><b>Calendario</b> · tareas, reuniones y horas bloqueadas</sub>

</td>
</tr>
</table>

Este repositorio empaqueta el servidor MCP remoto de StellaDock para varios clientes:

| Fichero | Lo usa |
|---|---|
| `plugin.json` + `mcp.json` | Clientes de [Agent Plugins](https://agent-plugins.org/): directorio de plugins de ChatGPT y Codex, Marketplace de Cursor / Grok Build |
| `gemini-extension.json` + `GEMINI.md` | Extensiones de Gemini CLI |
| `server.json` | MCP Registry oficial |

## Servidor

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-plugin-oscuro.webp">
  <img src=".github/readme/hero-plugin-claro.webp" alt="Tu IA mueve el trato de Cocina Doña Lupe a Negociación a través del servidor MCP de StellaDock (move_deal), sobre el tablero del pipeline">
</picture>

- URL: `https://app.stelladock.com/api/mcp/full` (Streamable HTTP)
- Acceso: OAuth 2.1 con PKCE y registro dinámico de clientes. La primera vez entras en StellaDock y eliges qué puede hacer el asistente: leer, crear y editar y, solo si lo permites, acciones sensibles. Nunca tiene más acceso que tu rol en el espacio.

## Instalar

- **Gemini CLI:** `gemini extensions install https://github.com/stelladock/stelladock-plugin` y después `/mcp auth stelladock`.
- **Cursor:** instala StellaDock desde el Marketplace o añade la URL del servidor en los ajustes de MCP.
- **Grok:** grok.com/connectors → New Connector → Custom → pega la URL del servidor.
- **Cline:** `cline mcp add stelladock https://app.stelladock.com/api/mcp/full --transport http --yes` y después `cline mcp` → Authorize OAuth. Para el editor, mira [llms-install.md](llms-install.md) (en inglés).
- **Otros clientes MCP:** añade la URL del servidor como servidor MCP remoto.

Más: [stelladock.com/mcp](https://stelladock.com/mcp) · Soporte: support@stelladock.com · [Privacidad](https://stelladock.com/privacidad) · [Términos](https://stelladock.com/terminos)

## Licencia

MIT para los ficheros de este repositorio. El servicio de StellaDock tiene sus propios términos.
