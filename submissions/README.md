Every destination in this table was loaded and checked on 1 Jan 2027; re-check the destination is open before following any step.

# Placement kit: AlpineDataWorks Master Source Catalog MCP server

Ready-to-send texts for the shelves where people pick MCP servers. Sent so far: the comment on request #7971 and the GitHub MCP Registry email (both 1 Jan 2027); nothing else has been sent. Every file starts with a "What to do" box: who does it, the exact site, where to click and the exact text to paste.

Do them in this order:

| # | Placement | File | Can go now? |
|---|---|---|---|
| 1 | awesome-remote-mcp-servers request #7971 | [`awesome-remote-mcp-servers-7971-comment.md`](./awesome-remote-mcp-servers-7971-comment.md) | Comment: done 1 Jan 2027. Now re-run the check (one blank line added to the description) and confirm the label reads endpoint-ok |
| 2 | GitHub MCP Registry (email) | [`github-mcp-registry-email.md`](./github-mcp-registry-email.md) | SENT 1 Jan 2027 (GitHub request 186407); waiting for the reply |
| 3 | Docker MCP Catalog | [`docker-mcp-catalog.md`](./docker-mcp-catalog.md), files in [`../docker-mcp/`](../docker-mcp/) | CLOSED. Closed by Docker (repository archived 16 Dec 2026); no open route |
| 4 | mcpservers.org (web form) | [`mcpservers-org.md`](./mcpservers-org.md) | Yes |
| 5 | Cline marketplace (issue) | [`cline-marketplace-issue.md`](./cline-marketplace-issue.md) | Yes, once Cline is set up with an AI provider account for the test; acceptance of a remote server is not assured |
| 6 | Official MCP Registry 0.1.5 | [`../PUBLISH.md`](../PUBLISH.md) | Only after the catalog server reports version 0.1.5 |
| 7 | LobeHub | [`lobehub.md`](./lobehub.md) | After step 6 (it reads the live tool list); Terminal route only |
| 8 | Postman | [`postman.md`](./postman.md) | Needs a Postman team with a public profile, workspace and collection; there is no submit form |
| 9 | ChatGPT directory | [`chatgpt-directory.md`](./chatgpt-directory.md) | On hold: needs your yes, and the gaps in the file closed |

Looked at on 1 Jan 2027 and not in the table:

- mcp.so: takes a remote server, but a submission costs $69. Your decision; no file written.
- PulseMCP: needs a file `/.well-known/ai-catalog.json` on our domain first. We do not serve it today, so nothing can be submitted yet.
- Smithery: its publish pages return 404 ("now part of Arcade"). No open route found.

The install texts for users (Claude, Claude Code, Cursor, VS Code, Cline, ChatGPT) are in [`../catalog/README.md`](../catalog/README.md).

`llms.txt`: the catalog already serves one at https://catalog.alpinedataworks.com/llms.txt . It is built by the catalog server (`src/discovery.ts` in the private adw-catalog repository), so its text changes there, not here. This repository carries the agent install guide [`../catalog/llms-install.md`](../catalog/llms-install.md) instead.

Each listing has its own address tag (`?from=docker`, `?from=cline`, `?from=cursor`, `?from=vscode`, `?from=claude-code`, `?from=chatgpt`, `?from=lobehub`, `?from=postman`), so calls from each shelf are counted apart.
