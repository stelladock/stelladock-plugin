# Install StellaDock in Cline

StellaDock is a remote MCP server. There is nothing to clone, build or run locally, and no API key to copy.

1. Add this entry under `mcpServers` in Cline's MCP settings file (`cline_mcp_settings.json`). Keep any servers that are already there.

   ```json
   {
     "mcpServers": {
       "stelladock": {
         "type": "streamableHttp",
         "url": "https://app.stelladock.com/api/mcp/full"
       }
     }
   }
   ```

   With the Cline CLI, this command does the same:

   ```bash
   cline mcp add stelladock https://app.stelladock.com/api/mcp/full --transport http --yes
   ```

2. Ask the user to authorize the server: in the editor, from the StellaDock entry in Cline's MCP servers list; in the CLI, run `cline mcp` and choose "Authorize OAuth". The browser opens, the user signs in to StellaDock and chooses what the assistant may do. Never ask the user for a password or a key.

3. Check that it works by asking: "Show me my StellaDock tasks for today."

The user needs a StellaDock account. Sign-up is open at https://app.stelladock.com/registro and is free during the beta.

Help: support@stelladock.com
