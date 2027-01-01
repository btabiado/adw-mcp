# AlpineDataWorks Intelligence — MCP Server

Intelligence server: [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/btabiado/adw-mcp) · Master Source Catalog: [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/catalog-alpinedataworks-com)

**Economic, market and geo-health intelligence for AI agents, as Model Context Protocol tools.**

AlpineDataWorks gives any MCP client (Claude Code, Cursor, VS Code, Windsurf, ChatGPT and others) **13 starter tools** that reach every one of its scored intelligence products (`adw.product` looks up any product by id), plus a worldwide API catalog lookup. The full list, one tool per product, is at `https://api.alpinedataworks.com/mcp?tools=full`. Each answer is a 0–100 score with its drivers, confidence, freshness and source lineage, computed from public, authoritative data (FRED, Census, BLS, BEA, EIA, USGS, NOAA, openFDA, CDC PLACES, EPA and more).

It is a **hosted, remote server**: there is nothing to install or run.

> **Looking for an API, a dataset or an MCP server?** This repository also holds the listing files of the **AlpineDataWorks Master Source Catalog** MCP server: `https://catalog.alpinedataworks.com/mcp`, no key needed to start. It finds a working source for a task in a catalog of 100,000+ sources, nearly 80,000 of them MCP servers, each with a status from our own dated checks. Install blocks for Claude, Claude Code, Cursor, VS Code, Cline and ChatGPT, example prompts and the tool list: [`catalog/README.md`](./catalog/README.md).

| | |
|---|---|
| **Endpoint** | `https://api.alpinedataworks.com/mcp` (Streamable HTTP; 13 starter tools) |
| **Full tool list** | `https://api.alpinedataworks.com/mcp?tools=full` (one tool per product; same key, sign-in and limits) |
| **Auth** | Free sign-in (OAuth, Google or email) in Claude and other MCP apps, or `Authorization: Bearer <api key>` |
| **Free key** | https://api.alpinedataworks.com/signup: your email is all it takes, no card |
| **No key** | 5 free calls a day, and `tools/list`; for more, sign in or add a free key |
| **Registry name** | `com.alpinedataworks/adw-intelligence-server` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.alpinedataworks)) |
| **Docs** | https://alpinedataworks.com/docs |

---

## Quick start

**Claude (claude.ai and Claude Desktop)**: add `https://api.alpinedataworks.com/mcp` as a custom connector and sign in free with Google or your email. Nothing else to set up.

Every other client: get a free key with your email at https://api.alpinedataworks.com/signup and send it as `Authorization: Bearer <your key>`. Clients that can't set a header can put it in the URL instead: `https://api.alpinedataworks.com/mcp?key=<your key>`.

**Claude Code**

```bash
claude mcp add --transport http alpine-dataworks https://api.alpinedataworks.com/mcp \
  --header "Authorization: Bearer $ADW_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json`) and other clients that use the `mcpServers` format

```json
{
  "mcpServers": {
    "alpine-dataworks": {
      "url": "https://api.alpinedataworks.com/mcp",
      "headers": { "Authorization": "Bearer <your key>" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "alpine-dataworks": {
      "type": "http",
      "url": "https://api.alpinedataworks.com/mcp",
      "headers": { "Authorization": "Bearer <your key>" }
    }
  }
}
```

**Gemini CLI** (extension in this repo: both servers, with the 13 starter tools)

```bash
gemini extensions install https://github.com/btabiado/adw-mcp
```

Then run `/mcp auth alpinedataworks` inside Gemini CLI to sign in free with Google or email. The catalog works without signing in (20 calls a day).

**Check it from a terminal**

```bash
curl -s https://api.alpinedataworks.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ADW_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"adw.health_risk","arguments":{"zip":"10001"}}}'
```

Then, from your agent:

1. **Discover**: call `adw.products` to list every product with its id, name, domain, grain and access.
2. **Query**: call `adw.product` with the product id, for example `ADW-001` (Crypto Market Sentiment & Volatility Index), or `adw.health_risk` with a ZIP.
3. **Go further**: the free products, catalog lookups and GeoHealth calls work on a free key; the rest of the Data Intelligence products are a paid add-on, turned on in your user hub.

---

## What you get

**13 starter tools** by default at `/mcp`: `adw.products`, `adw.product` (any product by id), `adw.health_risk`, `adw.community_health_report`, `adw.real_estate`, `adw.real_estate_report`, `adw.debt_board`, `adw.debt_kpi`, `adw.catalog_search`, `adw.catalog_get`, the free, keyless `adw.catalog_stats`, `adw.vendor_search` and `adw.vendor_get`. Every product is reachable through `adw.product`. `/mcp?tools=full` lists every tool, one per product (`adw.adw_NNN`) plus the geo-health, debt, real-estate, catalog-alert and utility tools; every tool name in it is callable from `/mcp` too. The catalog tools work over the worldwide master catalog of 100,000+ APIs, data portals, services and MCP servers.

| Domain | Examples |
|---|---|
| **Economic** | Inflation pressure, labor-market slack, consumer wallet-share, category pricing power, recession-risk composites |
| **Market** | Flow and positioning signals, ETF share-count drift, momentum and reversal composites, crypto market indices |
| **Geo-health** | Health-risk index for any US ZIP (CDC PLACES, 40 measures); county cancer, drinking water, mortality, social determinants, obesity and air quality, across 32,520 ZCTAs, 29,923 cities and 3,143 counties |

Utilities and dedicated tools (all callable from `/mcp`; the starter list shows the 13 above):

| Tool | What it does | Annotation |
|---|---|---|
| `adw.catalog` | Lists every index and the tool to call | read-only |
| `adw.products` | Lists every intelligence product (id, name, domain, grain, access, tool name); names only, no scores. Start here. | read-only |
| `adw.product` | Any product by its id, e.g. `ADW-001` | read-only |
| `adw.sample` | A free sample intelligence object, no key needed | read-only |
| `adw.adw_NNN` | One tool per index, e.g. `adw.adw_001` (listed at `/mcp?tools=full`) | read-only |
| `adw.health_risk`, `adw.county_*`, `adw.obesity_risk`, `adw.air_quality_risk` | Geo-health lookups by ZIP, city or county | read-only |
| `adw.vendor_search`, `adw.vendor_get` | Search the AI & data vendor list (about 1,300 vendors) and get one vendor's details. Free with any key | read-only |
| `adw.community_health_report` | Community Health Report data for a US ZIP, city or state (paid add-on); writes only when you ask for a share link | write (additive) |
| `adw.feedback` | Lets an agent send feedback about the data | write (additive) |
| `adw.alerts` | List, follow or unfollow score alerts on your own account | write (unfollow deletes a follow) |
| `adw.catalog_search` | Search the worldwide master catalog (100,000+ APIs, data portals, services and MCP servers) by words and filters. Free key or sign-in: 100 catalog calls a day |  read-only |
| `adw.catalog_get` | The full record for one catalog id. Counts toward the same 100 a day |  read-only |
| `adw.catalog_stats` | Catalog counts by kind, access class and status. Free, no key needed | read-only |
| `adw.catalog_follow`, `adw.catalog_follows` | Follow a catalog source for the daily alerts email, and list what you follow (paid catalog plans) | write (additive) / read-only |
| `adw.catalog_unfollow` | Stop following a catalog source (paid catalog plans) | write (deletes a follow) |

Every tool has a `title` and MCP safety annotations (`readOnlyHint`, plus `destructiveHint` on the write tools), so clients can auto-approve the read-only ones.

---

## Access and limits

No credits and no card. Everything starts with your email.

- **No key**: 5 free calls a day, plus `tools/list`, `adw.sample` and `adw.catalog_stats`.
- **For more, a free key or free sign-in** (your email, GitHub or Google): 100 Master Source Catalog calls a day (`adw.catalog_search`, `adw.catalog_get` and index pages together, up to 20 rows a page), the 23 free Data Intelligence products in full, and 10 GeoHealth calls a day.
- **Paid**: catalog Monthly and Yearly plans give more catalog calls; the Data Intelligence products (and GeoHealth beyond the free calls) are a paid add-on to a catalog Yearly plan. Plans and prices are in your user hub: https://api.alpinedataworks.com/hub

When a limit is reached the answer says so and says how to get more.

---

## Privacy, terms and security

- **Privacy policy**: https://alpinedataworks.com/legal/privacy
- **Terms of service**: https://alpinedataworks.com/legal/terms
- **Data processing addendum**: https://alpinedataworks.com/legal/dpa
- **Security contact**: `security@alpinedataworks.com` ([security.txt](https://alpinedataworks.com/.well-known/security.txt))

The server receives only the tool name and arguments your client sends. It does not receive or store your conversation. API keys are stored hashed. Intelligence objects are informational only and are not financial, legal, medical or investment advice.

---

## How it's built

Every index is computed from free, publicly reachable data sources and must beat a naive baseline before it is listed. The server runs on Cloudflare's edge and refreshes on scheduled compute cycles.

- **Transport**: Streamable HTTP, JSON-RPC 2.0
- **Manifest**: [`server.json`](./server.json), live at [`/.well-known/mcp.json`](https://api.alpinedataworks.com/.well-known/mcp.json)
- **OpenAPI** (REST API): https://api.alpinedataworks.com/openapi.json
- **Status**: https://alpinedataworks.com/status

This repository holds the public listing manifest and docs. The server itself is hosted by AlpineDataWorks.

---

## Related MCP servers

Other remote MCP servers for air quality data that were listed as keyless and tested working in the
AlpineDataWorks Master Source Catalog (checks 22 Nov – 6 Dec 2026). They are run by third parties, not by
AlpineDataWorks; we do not vouch for them. Check a server's current status in the catalog
(https://alpinedataworks.com/catalog) before you add it to your client.

```text
epa-air-quality-olyport      https://mcp.olyport.com/epa/mcp
epa-aqs-pipeworx             https://gateway.pipeworx.io/epa-aqs/mcp
airnow-pipeworx              https://gateway.pipeworx.io/airnow/mcp
airquality-pipeworx          https://gateway.pipeworx.io/airquality/mcp
waqi-pipeworx                https://gateway.pipeworx.io/waqi/mcp
china-air-quality-pipeworx   https://gateway.pipeworx.io/china-air-quality/mcp
luchtmeetnet-pipeworx        https://gateway.pipeworx.io/luchtmeetnet/mcp
open-meteo-pipeworx          https://gateway.pipeworx.io/open-meteo/mcp
uk-defra-air-quality         https://ukdata.reliness.co.uk/mcp/air-quality
canada-aqhi                  https://ca-air-quality-mcp.donniertf.workers.dev/mcp
nsw-air-quality              https://au-air-quality-nsw-mcp.donniertf.workers.dev/mcp
atmy-air-quality             https://api.atmy.ai/mcp
hermes-air-quality           https://hermes.southlondonscientific.com/mcp
ambee                        https://api-mcp-server.ambeedata.com/mcp
```

---

## Links and support

- **Home**: https://alpinedataworks.com
- **Catalog**: https://alpinedataworks.com/catalog
- **Sign up (free key)**: https://api.alpinedataworks.com/signup
- **User hub** (keys, plans, add-ons): https://api.alpinedataworks.com/hub
- **Support**: support@alpinedataworks.com

_Maintained by AlpineDataWorks._
