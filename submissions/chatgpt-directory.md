# ChatGPT directory: submission (on hold, needs the founder's yes)

## What to do

**Who:** the founder, on the **laptop**, in the browser, signed in to the OpenAI Platform. Do not start before the gaps in the checklist below are closed.

1. Open https://platform.openai.com/plugins (the submission portal). Finish **individual or business verification** for the name AlpineDataWorks in the OpenAI Platform dashboard first: an unverified name is rejected.
2. Create a new draft (the name of that button was not on the page we read: not verified; their page also speaks of an MCP manifest uploaded as a ZIP, which we prepare when you say yes); enter the server URL `https://catalog.alpinedataworks.com/oauth/mcp?from=chatgpt` and the authentication settings, then click **Scan Tools**.
3. Fill in name, logo, description, company URL and privacy policy URL from the table below.
4. Paste the test prompts and expected answers from below, and the demo account we give you.
5. Check each tool's read-only / destructive / open-world value on the page against the table below, then click **Submit for review**.
6. When the email says approved, open the portal again and click **Publish** (nothing appears in the directory before that).

## What OpenAI requires today (their review page, read 1 Jan 2027)

- Verification of the individual or business name you publish under.
- The server on a public domain, not a local or test address.
- A demo account the reviewers can log in to with no further set-up, with **no MFA, no SMS and no email verification**, tested from outside our own network, not expired.
- Test prompts and expected responses; every test must pass before you submit; expected behaviour precise for each tool.
- Company URL and privacy policy URL; answers return only what the request needs; every kind of user data returned must be in the privacy policy.
- Tool annotations that match what each tool does (`readOnlyHint`, `destructiveHint`, `openWorldHint`). A wrong one is fixed on the server, then **Scan Tools** again.
- One version in review at a time (**Cancel Review** to change it). A project with EU data residency cannot submit.
- Do not ask support for a faster review; contact press@openai.com before any public announcement.
- Our own reading of their plugin guidelines (already built into the ChatGPT address): no prices, plans, upgrade prompts or sign-up links in answers.

## Gaps on our side (checklist)

- [ ] Founder's yes: the ChatGPT directory is on hold by your decision.
- [ ] OpenAI verification for AlpineDataWorks (founder, in the dashboard).
- [ ] The OpenAI organization needs the `api.apps.write` permission, and the project must not be on EU data residency (founder checks in the dashboard).
- [ ] Tools named `search` and `fetch`: we do not have them. OpenAI's MCP guide says a server "should implement" these two read-only tools for ChatGPT deep research and company knowledge (`search`: one query string in, `results` with `id`, `title`, `url` out; `fetch`: one id in, `id`, `title`, `text`, `url`, optional `metadata` out). They are not required to add a custom server or for tool calls in chat. To build: aliases of `catalog_search` and `catalog_get` in adw-catalog.
- [ ] Demo account with no MFA and no email step: our sign-in is by email link, Google or GitHub, which a reviewer cannot pass. To build: one reviewer account with a fixed login, or written confirmation from OpenAI that a no-sign-in server is accepted.
- [ ] The new tool texts live on the server before **Scan Tools** (the portal copies names, titles, descriptions and the server instructions at that moment).
- [ ] Test prompts re-run on the ChatGPT address on the day of submission; expected answers below adjusted to what the server returns that day.
- [ ] Privacy policy covers what the tools return (catalog records; for the follow tools, the list of sources the account follows).
- [ ] Logo in the size the form asks for (we have 256×256 and 400×400).

## Form fields

| Field | Value |
|---|---|
| Name | AlpineDataWorks Master Source Catalog |
| Description | Find a working API, dataset or MCP server for any task. A catalog of 100,000+ sources, about 80,000 of them MCP servers, each with a dated status from our own checks. |
| Server URL | `https://catalog.alpinedataworks.com/oauth/mcp?from=chatgpt` |
| Company URL | https://alpinedataworks.com |
| Privacy policy URL | https://alpinedataworks.com/legal/privacy |
| Terms | https://alpinedataworks.com/legal/terms |
| Support | support@alpinedataworks.com |

## Tool annotations as the server sends them today

| Tool | Read-only | Destructive | Open world | Why |
|---|---|---|---|---|
| catalog_search, catalog_get, catalog_index, catalog_stats, catalog_changes, catalog_follows | yes | no | no | They only read our own catalog |
| catalog_follow | no | no | no | Adds a source to the account's own follow list; doing it twice changes nothing |
| catalog_unfollow | no | yes | no | Removes a source from the account's own follow list; can be followed again |
| catalog_webhook | no | yes | yes | Can replace or delete the account's webhook URL, and sends alerts to a URL the user names |

## Test prompts and expected answers

| # | Prompt | Expected |
|---|---|---|
| 1 | "What is in the Master Source Catalog? How many MCP servers does it list?" | Calls `catalog_stats`. Answers with total sources (100,000+) and the MCP server count (about 80,000), with the date of the last update. |
| 2 | "Find a working API for air quality data that needs no key." | Calls `catalog_search` (query "air quality", status active, keyless). Lists sources with name, provider, status active and the date of the last check. |
| 3 | "Find an MCP server for Postgres that I can connect to by URL. Only ones that are tested and working." | Calls `catalog_search` (kind MCP server, status active, remote). Lists MCP servers with their status and check date. |
| 4 | "Show me the details of the first one: how do I connect it, and when was it last tested?" | Calls `catalog_get` with that row's id. Gives the endpoint or connection settings, whether a key is needed, and status with `checked_at`. |
| 5 | "Is the OpenAQ API still working, and what is its licence?" | Calls `catalog_get` with the name (or `catalog_search` first, then `catalog_get` with the id). States the status and the date of the last check, and the licence as recorded; says so plainly if the status is not active. |
| 6 | "List health data sources from France." | Calls `catalog_index` or `catalog_search` with country FR. Lists sources with status. |
| 7 | "Which sources am I following?" | Calls `catalog_follows`. With the demo account: the list (or an empty list). |

To try the server in ChatGPT before any submission (no review needed), use the steps under "ChatGPT" in [`../catalog/README.md`](../catalog/README.md).
