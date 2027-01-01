# Publishing to the Official MCP Registry

This repo holds both listings. Both use the tracked address `?from=registry`, so calls that come from the registry are counted on their own (same server, same sign-in):

- `server.json`: `com.alpinedataworks/adw-intelligence-server` 0.3.17 (api.alpinedataworks.com/mcp). 0.3.15 carries the old "458 data products as 472 MCP tools" text, and 0.3.16 was published on 2026-12-21 at 14:00 UTC from an old template (not this file: it names the retired demo key and marks the header required). 0.3.17 carries the current text (13 starter tools by default, every product via `adw.product`; sign-in optional).
- `catalog/server.json`: `com.alpinedataworks/master-source-catalog` 0.1.5 (catalog.alpinedataworks.com). 0.1.5 is prepared and NOT published yet: it carries the new description ("Find a working API, dataset or MCP server for any task: 100,000+ sources, each with a dated status.") and the `repository` field. Publish it only after the catalog server itself reports 0.1.5 with its new tool texts (see "Before you start"), so the listing and the server agree. 0.1.4 is the published version (1 Jan 2027, 02:39 UTC) and says 100 a day, the free limit since 31 Dec 2026; 0.1.3 said 25.

Published versions can't be changed. Bump the version for every republish.

## Before you start

1. The product server (`server.json`, 0.3.17) is already published and unchanged: skip step 3. For the catalog, first deploy the adw-catalog change that carries the new instructions and tool texts and sets version 0.1.5 (`MCP_SERVER_VERSION` in `src/mcp.ts`).
2. Check both servers report the new versions:
   ```bash
   curl -s https://api.alpinedataworks.com/.well-known/mcp.json | grep -o '"version":"[^"]*"' | head -1
   curl -s https://catalog.alpinedataworks.com/mcp -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' | grep -o '"version":"[^"]*"'
   ```
3. Merge this repo's PR and `git pull` on your laptop.

## Steps (on your laptop)

1. Install the tools (once):
   ```bash
   brew install mcp-publisher   # or the release binary from github.com/modelcontextprotocol/registry if the laptop has no Homebrew
   ```
2. Log in with DNS and your existing private key file (the TXT record on alpinedataworks.com is already live). On the laptop the key is a hidden file in your home folder, not a file called `key.pem`; put its path in `KEY`. This needs nothing installed: the Mac's own `python3` reads the key (an Ed25519 key in PKCS8 PEM form; its last 32 bytes are the private key) and hands it to the login without printing it.
   ```bash
   KEY=/path/to/your/private-key-file
   mcp-publisher login dns --domain alpinedataworks.com \
     --private-key "$(python3 -c 'import sys,base64;b="".join(l.strip() for l in open(sys.argv[1]) if "-----" not in l);print(base64.b64decode(b)[-32:].hex())' "$KEY")"
   ```
   Checked on the laptop on 1 Jan 2027 (catalog 0.1.4). Two things that do NOT work there: the `MCP_PRIVATE_KEY` environment variable (the installed mcp-publisher answers "ed25519 private key (hex) is required"; pass `--private-key`), and GitHub login (`mcp-publisher login github` only allows `io.github.btabiado/...` names and publish then fails with 403). Never commit the key file, and never paste the key or the hex value into a chat.
3. Publish the product server, from the repo root:
   ```bash
   cd adw-mcp
   mcp-publisher validate
   mcp-publisher publish
   ```
4. Publish the catalog:
   ```bash
   cd catalog
   mcp-publisher validate
   mcp-publisher publish
   ```
5. Check both new versions are the latest:
   ```bash
   curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=com.alpinedataworks" | grep -o '"version":"[^"]*"'
   ```

If you have lost the key file, see section 1 of `docs/listings/MCP_LISTING.md` in adw-api: make a new key and add a second TXT record, keeping the old one until the login works.
