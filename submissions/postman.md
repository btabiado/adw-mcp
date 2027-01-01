# Postman: listing fields

## What to do

**Who:** the founder, on the **laptop**, in the browser.

Postman has **no submit form** for MCP servers (checked 1 Jan 2027). The route in Postman's own documentation is: a Postman team with a complete public profile, a public workspace, and in it a public collection that contains an MCP request to our URL. Servers of teams that Postman has marked as verified publishers appear in its MCP listing automatically; for other teams Postman's documentation promises no listing, so this placement may show nothing until the team is verified.

1. Open https://www.postman.com and click **Sign Up**; make an account in your name with your AlpineDataWorks email.
2. When asked, create a team named `AlpineDataWorks`.
3. Make the team's profile public and complete: open the team settings, then the team profile; switch the profile to public and fill in every field (name, logo, description, website, support contact) from the table below.
4. Create a workspace named `AlpineDataWorks Master Source Catalog` and set its visibility to **Public**. Paste the short description into the workspace summary and the long description into its description.
5. In that workspace click **New**, choose **MCP**, and paste the Server URL from the table below. Click **Connect**: the 9 tools should appear. No key is needed.
6. Save the request into a new collection named `AlpineDataWorks Master Source Catalog` in the same public workspace.
7. Send us the address of the public workspace. If a screen does not match a step (Postman's button names were not all read), stop and send a screenshot: we correct the step.
8. Optional, later: apply for verified-publisher status from the team profile page, so the server appears in Postman's listing automatically.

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
