# Placement kit: AlpineDataWorks Master Source Catalog MCP server

Ready-to-send texts for the shelves where people pick MCP servers. Nothing here has been sent. Every file starts with a "What to do" box: who does it, the exact site, where to click and the exact text to paste.

Do them in this order:

| # | Placement | File | Can go now? |
|---|---|---|---|
| 1 | awesome-remote-mcp-servers request #7971 (comment) | [`awesome-remote-mcp-servers-7971-comment.md`](./awesome-remote-mcp-servers-7971-comment.md) | Yes |
| 2 | GitHub MCP Registry (email) | [`github-mcp-registry-email.md`](./github-mcp-registry-email.md) | Yes |
| 3 | Docker MCP Catalog (pull request) | [`docker-mcp-catalog.md`](./docker-mcp-catalog.md), files in [`../docker-mcp/`](../docker-mcp/) | Yes |
| 4 | Cline marketplace (issue) | [`cline-marketplace-issue.md`](./cline-marketplace-issue.md) | Yes |
| 5 | Official MCP Registry 0.1.5 | [`../PUBLISH.md`](../PUBLISH.md) | Only after the catalog server reports version 0.1.5 |
| 6 | LobeHub | [`lobehub.md`](./lobehub.md) | After step 5 (it reads the live tool list) |
| 7 | Postman | [`postman.md`](./postman.md) | Needs a Postman account first |
| 8 | ChatGPT directory | [`chatgpt-directory.md`](./chatgpt-directory.md) | On hold: needs your yes, and the gaps in the file closed |

The install texts for users (Claude, Claude Code, Cursor, VS Code, Cline, ChatGPT) are in [`../catalog/README.md`](../catalog/README.md).

`llms.txt`: the catalog already serves one at https://catalog.alpinedataworks.com/llms.txt . It is built by the catalog server (`src/discovery.ts` in the private adw-catalog repository), so its text changes there, not here. This repository carries the agent install guide [`../catalog/llms-install.md`](../catalog/llms-install.md) instead.

Each listing has its own address tag (`?from=docker`, `?from=cline`, `?from=cursor`, `?from=vscode`, `?from=claude-code`, `?from=chatgpt`, `?from=lobehub`, `?from=postman`), so calls from each shelf are counted apart.
