# Postman: listing fields

## What to do

**Who:** the founder, on the **laptop**, in the browser.

Not verified: Postman's public pages read on 1 Jan 2027 describe promoting an MCP server on the Postman API Network, but not the exact form for a hosted (remote) server. The steps below stop at the point where the form starts; send us a screenshot of it and we fill in every field.

1. Open https://www.postman.com and click **Sign Up**; make an account in your name with your AlpineDataWorks email.
2. When asked, create a team named `AlpineDataWorks`.
3. Open https://www.postman.com/explore , find the MCP servers section, and look for a button to add or submit a server (address and button name not verified).
4. Take a screenshot of the form and send it to us. Do not submit yet.
5. We send back the exact text for each field; paste and submit.

Fields, ready to paste:

| Field | Value |
|---|---|
| Name | AlpineDataWorks Master Source Catalog |
| Publisher | AlpineDataWorks |
| Short description | Find a working API, dataset or MCP server for any task: 100,000+ sources, each with a dated status. |
| Long description | A hosted MCP server that finds a working API, dataset or MCP server for a task. The catalog holds 100,000+ sources, about 80,000 of them MCP servers, each with a dated status from our own checks. `catalog_search` finds sources; `catalog_get` (by id, url or name) returns the endpoint, whether a key is needed and how to send it, the licence, and the result and date of our last check. Works with no key: 20 calls a day; a free email sign-in gives 100 a day. |
| Server URL | `https://catalog.alpinedataworks.com/mcp?from=postman` |
| Transport | Streamable HTTP |
| Authentication | None needed (optional: `Authorization: Bearer <key>`) |
| Tools | catalog_search, catalog_get, catalog_index, catalog_stats, catalog_changes, catalog_follow, catalog_unfollow, catalog_follows, catalog_webhook |
| Categories / tags | API discovery, MCP servers, open data, search |
| Website | https://alpinedataworks.com/catalog |
| Documentation | https://github.com/btabiado/adw-mcp/tree/main/catalog |
| Logo | https://alpinedataworks.com/favicon.png (256×256) or `catalog/logo-400.png` in this repository (400×400) |
| Support | support@alpinedataworks.com |
| Privacy policy | https://alpinedataworks.com/legal/privacy |
