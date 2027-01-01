# Cline MCP Marketplace: submission issue

## What to do

**Who:** the founder, on the **laptop**, in the browser, signed in to GitHub.

1. Open https://github.com/cline/mcp-marketplace/issues/new?template=mcp-server-submission.yml
2. Title: after `[Server Submission]: ` type `AlpineDataWorks Master Source Catalog`.
3. **GitHub Repository URL**: paste `https://github.com/btabiado/adw-mcp/tree/main/catalog`
4. **Logo Image**: paste `https://raw.githubusercontent.com/btabiado/adw-mcp/main/catalog/logo-400.png` (works once this pull request is merged).
5. **Installation Testing**: tick both boxes, but only after the test below has worked. **Additional Information**: paste the text below.
6. Click the green button **Create** (or **Submit new issue**).

The test Cline asks for before you tick the first box: in Cline, give it only our `catalog/llms-install.md` (or `catalog/README.md`) and say "set up this MCP server"; it should add the server and `catalog_stats` should answer. If you do not have Cline (a VS Code extension), tell us and leave this placement for later: the box must not be ticked untested.

Two things to know before you start (checked 1 Jan 2027):

- The marketplace is open and the template's fields match the steps above. But Cline's README says nothing about remote (hosted) servers, so acceptance of ours is not assured.
- The test needs Cline set up with an AI provider account first (Cline does not work until it is connected to one). Without that, the test cannot be run and the box must stay unticked.

What Cline's template asks for (read 1 Jan 2027): repository URL, a 400×400 PNG logo, the two confirmations, and optional additional information. Cline reviews on community adoption, developer credibility, project maturity and security; they aim to answer within a couple of days.

Note on the logo: `catalog/logo-400.png` was enlarged from our 256×256 icon. If you have the original logo file in a larger size, send it and we replace it.

---

**Additional Information:**

AlpineDataWorks Master Source Catalog is a hosted, remote MCP server (Streamable HTTP): nothing to clone, build or run, and no key or environment variable is needed to start.

Why it helps Cline users: when a task needs outside data or a tool, Cline can ask the catalog for a working API, dataset or MCP server instead of recommending one from memory. The catalog holds 100,000+ sources, about 80,000 of them MCP servers, each with a dated status from our own checks, so a dead source is not presented as working. `catalog_get` (by id, url or name) returns how to call an API or the settings to connect an MCP server.

- Server URL: `https://catalog.alpinedataworks.com/mcp?from=cline`
- Transport: Streamable HTTP (`"type": "streamableHttp"`)
- Install guide for agents: https://github.com/btabiado/adw-mcp/blob/main/catalog/llms-install.md
- Official MCP Registry name: `com.alpinedataworks/master-source-catalog`
- 9 tools; the read-only ones are marked read-only.
- Free use: 20 calls a day with no key; 100 a day with a free email sign-in.

---
