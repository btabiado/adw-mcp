# AlpineDataWorks extension

Two hosted MCP servers come with this extension. Nothing runs on your machine.

- `alpinedataworks`: scored economic, market and US geo-health intelligence. It lists 13 starter tools. Call `adw.products` first to see what is available, then `adw.product` with the product id for any product. `adw.health_risk` and `adw.community_health_report` take a US ZIP code.
- `alpinedataworks-catalog`: look up data APIs, open-data portals, services and MCP servers. Use `catalog_search`, then `catalog_get` with an id. Check each source's `status` before you recommend it: only `active` means tested and working.

Sign-in:

- The catalog works with no key (5 calls a day). Signing in gives 100 a day.
- The intelligence tools need a free sign-in. If a tool says a key is needed, tell the user to run `/mcp auth alpinedataworks` (or `/mcp auth alpinedataworks-catalog`) and sign in free with Google or email. The free products are marked Free in `adw.products`; the rest are a paid add-on.
- Help: https://alpinedataworks.com/docs or support@alpinedataworks.com
