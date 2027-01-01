# Publishing to the Official MCP Registry

This repo holds both listings. Both use the tracked address `?from=registry`, so calls that come from the registry are counted on their own (same server, same sign-in):

- `server.json`: `com.alpinedataworks/adw-intelligence-server` 0.3.17 (api.alpinedataworks.com/mcp). 0.3.15 carries the old "458 data products as 472 MCP tools" text, and 0.3.16 was published on 2026-12-21 at 14:00 UTC from an old template (not this file: it names the retired demo key and marks the header required). 0.3.17 carries the current text (13 starter tools by default, every product via `adw.product`; sign-in optional).
- `catalog/server.json`: `com.alpinedataworks/master-source-catalog` 0.1.4 (catalog.alpinedataworks.com). 0.1.3 is published and says a free key gets 25 calls a day; 0.1.4 says 100 a day (the free limit since 31 Dec 2026): do step 4 once the catalog is deployed with the new limit.

Published versions can't be changed. Bump the version for every republish.

## Before you start

1. The product server (`server.json`, 0.3.17) is already published and unchanged: skip step 3. For the catalog, deploy the adw-catalog change that sets the free limit to 100 calls a day and version 0.1.4 (`MCP_SERVER_VERSION` in `src/mcp.ts`).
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
   brew install mcp-publisher openssl@3
   ```
2. Log in with DNS and your existing `key.pem` (the TXT record on alpinedataworks.com is already live). Use Homebrew's OpenSSL 3: the Mac's built-in LibreSSL can't read Ed25519 keys.
   ```bash
   OPENSSL=/opt/homebrew/opt/openssl@3/bin/openssl   # Intel Mac: /usr/local/opt/openssl@3/bin/openssl
   MCP_PRIVATE_KEY="$($OPENSSL pkey -in key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n')" \
     mcp-publisher login dns --domain alpinedataworks.com
   ```
   Don't use GitHub login: it only allows `io.github.btabiado/...` names. Never commit `key.pem`.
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

If you have lost `key.pem`, see section 1 of `docs/listings/MCP_LISTING.md` in adw-api: make a new key and add a second TXT record, keeping the old one until the login works.
