# LobeHub MCP Marketplace: listing

## What to do

**Who:** the founder, on the **laptop**: steps 1 and 2 in the browser, steps 3 to 6 in the Terminal (LobeHub publishes through its own command-line tool and a browser sign-in; there is no plain web form for an owner). Needs Node.js 22 or newer on the laptop. This command-line route was verified on 1 Jan 2027: `@lobehub/market-cli` version 0.4.6, published 27 Dec 2026.

Do this only after registry version 0.1.5 is published and the catalog server shows its new tool texts, so LobeHub reads the final tool list.

1. In the browser, open https://market.lobehub.com and sign up or sign in.
2. Check that this pull request is merged, then in the Terminal: `cd adw-mcp && git pull`
3. Run `npx -y @lobehub/market-cli login` : a browser page opens; approve it.
4. Run `npx -y @lobehub/market-cli github connect` : a browser page opens; approve it with the GitHub account that owns `btabiado/adw-mcp`.
5. Run `npx -y @lobehub/market-cli plugin publish https://github.com/btabiado/adw-mcp --dir "$PWD/catalog"`
6. Run `npx -y @lobehub/market-cli plugin list --output json` and send us the output.

The fields LobeHub reads are in [`../catalog/lhm.plugin.json`](../catalog/lhm.plugin.json):

| Field | Value |
|---|---|
| identifier | `alpinedataworks-master-source-catalog` (cannot be changed after the first publish) |
| name | AlpineDataWorks Master Source Catalog |
| version | 0.1.5 |
| description | Find a working API, dataset or MCP server for any task: 100,000+ sources, about 80,000 of them MCP servers, each with a dated status from our own checks. Works with no key. |
| cloudEndpoint | `https://catalog.alpinedataworks.com/mcp?from=lobehub` |
| homepage | https://github.com/btabiado/adw-mcp/tree/main/catalog |
| category | `developer` |
| tags | api-discovery, mcp-servers, open-data, datasets, search |
| author | AlpineDataWorks, https://alpinedataworks.com |

Open points:

- LobeHub shows the README from the root of the repository's default branch. The root README of adw-mcp leads with the Intelligence server; it now has a short catalog section at the top that links to `catalog/README.md`. A repository of its own for the catalog would give a cleaner page (your decision).
- The `category` value must be one of LobeHub's own categories. `developer` is one they name in their guide; if the tool refuses it, send us the message.
- The tool list is left out of the file on purpose. To add it once the new tool texts are live, run `npx -y @lobehub/market-cli plugin init --url https://catalog.alpinedataworks.com/mcp --dir /tmp/lhm-draft` and send us the file it writes.
- **Unverified:** an earlier version of this file named a **Submit MCP** web button on https://lobehub.com/mcp for people who would rather not use the Terminal. That button was NOT found when the page was loaded on 1 Jan 2027. Do not count on it; the Terminal steps above are the only verified route.
