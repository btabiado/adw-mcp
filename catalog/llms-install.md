# Install guide for AI agents: AlpineDataWorks Master Source Catalog

This is a hosted, remote MCP server. Do not clone this repository, and do not install or build anything.

1. Add one remote server entry to the client's MCP settings:
   - Name: `alpinedataworks-catalog`
   - URL: `https://catalog.alpinedataworks.com/mcp`
   - Transport: Streamable HTTP
   - Authentication: none. No key and no environment variable is needed.

   In Cline (`cline_mcp_settings.json`):

   ```json
   {
     "mcpServers": {
       "alpinedataworks-catalog": {
         "type": "streamableHttp",
         "url": "https://catalog.alpinedataworks.com/mcp?from=cline",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

2. Check it: call the tool `catalog_stats` with no arguments. It needs no key and is never counted. A JSON answer with counts means the server is connected.
3. Do not ask the user for a key. With no key the server answers 20 calls a day per IP address. If an answer says the free limit is reached, tell the user once that a free sign-in with their email gives 100 calls a day (the link is in the answer), and carry on.

How to use it: `catalog_search` with the need in plain words (add `status: "active"` for tested-and-working sources only), then `catalog_get` with a row's `id` (or, for a source you already know, its `url` or `name`). More: [README.md](./README.md).
