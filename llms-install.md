# Installing McpSend (for AI installers)

McpSend is a hosted MCP server. There is nothing to build or run locally.

- Server address: `https://mcp.mcpsend.ai/v1`
- Transport: streamable HTTP
- Auth: `Authorization: Bearer <connection key>`

## Steps

1. Ask the user for a McpSend connection key. If they have none, send them to https://accounts.mcpsend.ai/sign-up (free plan), then to the console at https://app.mcpsend.ai to connect a tool. The console shows the key once. Never invent a key and never print it back.
2. Add this server entry to the client's MCP settings, with the user's key in place of `YOUR_CONNECTION_KEY`:

```json
{
  "mcpServers": {
    "mcpsend": {
      "type": "streamableHttp",
      "url": "https://mcp.mcpsend.ai/v1",
      "headers": { "Authorization": "Bearer YOUR_CONNECTION_KEY" }
    }
  }
}
```

3. Verify: call the `whoami` tool with no arguments. It should return the user's workspace. A 401 means the key is missing or wrong.

Setup for each supported tool: https://mcpsend.ai/docs/connect/
