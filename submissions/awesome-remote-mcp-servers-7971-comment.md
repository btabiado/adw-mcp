# Request #7971 on punkpeye/awesome-remote-mcp-servers: re-run the endpoint check

## What to do

**Who:** the founder, on the **laptop**, in the browser, signed in to GitHub (the account that opened the request).

1. Open https://github.com/punkpeye/awesome-remote-mcp-servers/pull/7971
2. At the top of the page, in the first box (the request's description), click the **...** menu at its top right, then **Edit** (the pencil).
3. Click at the very end of the text and press Enter once, so there is one blank line at the end. Change nothing else.
4. Click the green button **Update comment**. This re-runs the list's check.
5. Wait a minute, reload the page, and confirm that the label on the request reads **endpoint-ok**. If it still reads endpoint-unreachable, tell us and change nothing more.

No new comment is needed: you already posted one on 1 Jan 2027.

## Why (checked 1 Jan 2027)

- The list's check sends an MCP `initialize` request to the endpoint written in backticks on the README lines the request adds. It marks the request endpoint-unreachable unless it gets a JSON result, or a 401 or 403 answer.
- It failed on 1 Jan 2027 because our catalog's `initialize` answer contained the letters `data:`, which the check's reader takes for an event stream. That is fixed on our server (deployed 1 Jan 2027, 21:07 UTC).
- Any edit to the request's description re-runs the check, which is why one blank line is enough.

The list's other conditions, both already done:

- The submitting account has starred the repository punkpeye/awesome-remote-mcp-servers.
- Our website links back to the Glama listing, and the request's description carries that Glama page's address.

The two endpoints on the lines the request adds:

- AlpineDataWorks Master Source Catalog: `https://catalog.alpinedataworks.com/mcp`
- AlpineDataWorks Intelligence Server: `https://api.alpinedataworks.com/mcp`
