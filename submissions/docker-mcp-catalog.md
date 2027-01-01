# Docker MCP Catalog: pull request to docker/mcp-registry

> **CLOSED by Docker on 16 Dec 2026: do not follow these steps.**
> The repository github.com/docker/mcp-registry was archived on 16 Dec 2026 and is read-only: it takes no fork-and-pull-request submissions. Docker's own documentation and hub.docker.com/mcp still point at it, and no replacement route was found (checked 1 Jan 2027).

## What to do

**Nothing.** This placement is closed by Docker. Leave it until Docker publishes a new route; we re-check and rewrite this file then. The steps and texts below are kept for the record only.

## For the record: the steps as written before the closure (do not follow)

**Who:** the founder, on the **laptop**, in the browser, signed in to GitHub. No Docker, Go or Terminal needed: the three files are ready in [`../docker-mcp/servers/alpinedataworks-catalog/`](../docker-mcp/servers/alpinedataworks-catalog/).

1. Open https://github.com/docker/mcp-registry and click **Fork** (top right), then the green button **Create fork**.
2. In your fork, click **Add file** > **Create new file**. In the name box type `servers/alpinedataworks-catalog/server.yaml` (typing the `/` makes the folders). Paste the content of our `server.yaml`. Click **Commit changes...**, choose **Create a new branch for this commit**, name it `add-alpinedataworks-catalog`, click **Propose changes** (do not open the pull request yet).
3. On that same branch, add the two other files the same way, each with **Commit directly to the `add-alpinedataworks-catalog` branch**: `servers/alpinedataworks-catalog/tools.json` (content: `[]`) and `servers/alpinedataworks-catalog/readme.md` (content of our `readme.md`).
4. Open https://github.com/docker/mcp-registry/pulls and click **New pull request**, then **compare across forks**; choose your fork and the branch `add-alpinedataworks-catalog`; click **Create pull request**.
5. Title and description: copy them from below. Click **Create pull request**.
6. Tell us the pull request number. If a check fails, send us the message: we change the files here.

What Docker's contributing guide asks of a remote server (read 1 Jan 2027): a public endpoint, the transport, a documentation URL; a folder under `servers/` with `server.yaml` (`type: remote`), `tools.json` that is always `[]` for remote servers, and `readme.md` with the documentation link. Our server needs no OAuth to start, so the entry has no `oauth` block. After approval the entry is live within 24 hours.

---

**Title:** Add AlpineDataWorks Master Source Catalog (remote server)

**Description:**

Adds a remote MCP server entry: `servers/alpinedataworks-catalog`.

- What it does: finds a working API, dataset or MCP server for a task, in a catalog of 100,000+ sources (about 80,000 of them MCP servers), each with a dated status from our own checks.
- Endpoint: `https://catalog.alpinedataworks.com/mcp?from=docker` (Streamable HTTP). The `from` tag only counts where calls come from.
- Authentication: none needed. The server answers with no key (20 calls a day); no test credentials are needed for review.
- Files: `server.yaml` (`type: remote`), `tools.json` (`[]`, tools are discovered from the server), `readme.md` (documentation link).
- Docs: https://github.com/btabiado/adw-mcp/tree/main/catalog
- Official MCP Registry name: `com.alpinedataworks/master-source-catalog`

---
