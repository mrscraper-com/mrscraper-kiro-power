---
name: "mrscraper"
displayName: "MrScraper Web Scraping"
description: "Retrieve public web pages as HTML, Markdown, screenshots, brand data, or structured JSON, search the web, and check account usage with MrScraper's hosted MCP server."
keywords: ["mrscraper", "scrape", "scraping", "scraper", "web scraping", "crawl", "serp", "web search", "extract data", "page to markdown", "website screenshot"]
author: "MrScraper"
---

# MrScraper

## Overview

MrScraper gives Kiro agents live web data through a hosted MCP server. The
agent can retrieve a known public page as HTML, Markdown, or a screenshot,
extract structured JSON or brand data from it, search the web, and check the
account's token usage.

**Key capabilities:**

- **Page retrieval**: fetch a public URL as raw HTML or clean Markdown, with
  optional browser rendering, selector waits, country targeting, cached
  results, retry limits, and token caps.
- **Screenshots**: capture a base64 PNG of the full page, the first viewport,
  or a custom viewport size.
- **Structured data**: extract JSON from a page with a natural-language
  prompt, or a site's colors, typography, logos, and social links.
- **Web search**: ranked results with titles, URLs, descriptions, and
  sources, optionally from one country.
- **Account usage**: the raw account status, including token usage.
- **Retrieve first, extract locally**: the raw page response stays the source
  of truth, and summaries, tables, and JSON are derived from it locally.
- **OAuth 2.1**: Kiro signs in through the browser with dynamic client
  registration. No API key is stored in this power.

## When to Use This Power

Activate this power when the user:

- Gives a public URL and wants it read, summarized, archived, compared, or
  turned into structured data.
- Wants a page as Markdown, raw HTML, a screenshot, or JSON fields.
- Wants a website's brand colors, typography, logos, or social links.
- Needs a page that renders with JavaScript or depends on the visitor's
  country.
- Asks to search the web, inspect search results, or find sources before
  reading them.
- Asks how many MrScraper tokens are left or what plan is active.

Do not use it for clicking through pages, filling in forms, signing in to a
site, parsing local files, or scheduled monitoring.

## Onboarding

### Step 1: Connect the MrScraper MCP server

Kiro installs the server as `power-mrscraper-mrscraper`:

- **Connection:** Streamable HTTP at `https://mcp.mrscraper.com/mcp`
- **Authorization:** OAuth 2.1 with PKCE and dynamic client registration. No
  client ID, client secret, or API key is needed.

When Kiro first connects, it opens the MrScraper consent page in the browser.
The user signs in to MrScraper and approves access. Kiro stores and refreshes
the tokens. Never ask the user to paste an authorization code, access token,
or API key into the chat.

### Step 2: Confirm the tools

Check that the server exposes these seven tools: `status`, `scrapeHtml`,
`scrapeMarkdown`, `getScreenshot`, `scrapeBrand`, `scrapeJson`, and
`webSearch`. If they are missing or different, ask the user to open the MCP
servers tab in the Kiro panel and reconnect `power-mrscraper-mrscraper`.
Connection errors appear under Output > "Kiro - MCP Logs".

### Step 3: Verify access

Call `status` with an empty object (`{}`). A successful response means the
connection is authorized. If it fails, report the error and do not claim that
setup is complete.

## Available Steering Files

| File | Purpose |
| --- | --- |
| [`steering/mrscraper.md`](./steering/mrscraper.md) | Connection, authentication, routing, response handling, account status, and troubleshooting |
| [`steering/mrscraper-fetch.md`](./steering/mrscraper-fetch.md) | Retrieving a known URL with `scrapeHtml`, `scrapeMarkdown`, `getScreenshot`, `scrapeBrand`, or `scrapeJson`: each tool's inputs and defaults, cookies, and retries |
| [`steering/mrscraper-serp.md`](./steering/mrscraper-serp.md) | Web search with `webSearch`: queries, country, result count, and ranked results |

## When to Load Steering Files

Load files with the `kiroPowers` tool, action `readSteering`, power name
`mrscraper`. Most tasks need one file.

- The user has a URL to read, convert, archive, or extract from →
  `mrscraper-fetch.md`
- The task starts with a question or query and no URL → `mrscraper-serp.md`,
  then `mrscraper-fetch.md` for the pages worth reading
- Setup, sign-in, missing tools, errors, or token usage → `mrscraper.md`

## Available MCP Servers

### mrscraper

- **Connection:** `https://mcp.mrscraper.com/mcp` (Streamable HTTP)
- **Authorization:** OAuth 2.1. Scopes: `scrape:read` for the six scraping
  and search tools, `account:read` for `status`.

| Tool | Description |
| --- | --- |
| `status` | Return the raw account status API response without summarizing, redacting body fields, or adding calculated fields. |
| `scrapeHtml` | Retrieve the raw HTML of a page. Browser rendering is optional. |
| `scrapeMarkdown` | Retrieve a page as clean Markdown. Browser rendering is optional. |
| `getScreenshot` | Capture a base64 PNG screenshot of the full page, the first viewport, or a custom viewport. Browser rendering is always enabled. |
| `scrapeBrand` | Extract a website's colors, typography, logos, and social links as JSON. |
| `scrapeJson` | Extract structured JSON from a page using a natural-language prompt. |
| `webSearch` | Search the web and return ranked results with titles, URLs, descriptions, and sources. |

Every tool returns `{status_code, data, headers}`, plus `error` on failure.
For page tools, `headers["x-status-code"]` is the target page's own HTTP
status. Check `isError`, `error`, and both status codes before using `data`.

`status`, `scrapeBrand`, and `webSearch` only read data. `scrapeHtml`,
`scrapeMarkdown`, `getScreenshot`, and `scrapeJson` also save every result to
the user's MrScraper dashboard. All six scraping and search tools use tokens
from the user's plan.

## MCP Configuration

```json
{
  "mcpServers": {
    "mrscraper": {
      "type": "http",
      "url": "https://mcp.mrscraper.com/mcp",
      "oauthScopes": ["scrape:read", "account:read", "offline_access"]
    }
  }
}
```

## Best Practices

- Start a page retrieval with the URL alone, then add `browserRendering`,
  `waitForSelector`, `warmStart`, or `geoCode` one at a time when the
  response shows they are needed.
- Request Markdown for readable text and HTML when an extractor needs the
  page structure. Use `scrapeJson` when the user wants MrScraper to extract
  the fields. Request screenshots only when an image is needed, and save them
  to a file.
- For many pages with the same layout, retrieve a few samples, write one local
  extractor, then apply it to every saved response.
- Check `status` before a large batch. Use `maxRetries` and `tokenCap` to
  bound the cost of a single retrieval, and `maxAge` to reuse a recent result.
- Send `cookies` only when the user supplies their own for a site they may
  access. Never sign in to a site or ask for a password.
- Save large intermediate results under the project's `.mrscraper/` directory
  and keep it out of version control.
- Only retrieve content the user is allowed to access, and follow the target
  site's terms.

## Troubleshooting

- **Tools missing or outdated:** reconnect `power-mrscraper-mrscraper` in the
  MCP servers tab, then check "Kiro - MCP Logs".
- **401 or expired sign-in:** reconnect the server so Kiro runs the OAuth
  flow again.
- **403 insufficient_scope:** reauthorize so Kiro requests the missing scope.
- **Page incomplete or blocked:** load `mrscraper-fetch.md` and change one
  page-loading input at a time.
- **Weak search results:** load `mrscraper-serp.md` and set `country` or
  `numResults`, or rewrite the query.

## License and support

This power is MIT-licensed and connects to the hosted
[MrScraper MCP server](https://docs.mrscraper.com/docs/getting-started/mcp-server).

- [Privacy Policy](https://mrscraper.com/privacy-policy)
- [Terms of Use](https://mrscraper.com/terms-of-use)
- [Acceptable Use Policy](https://mrscraper.com/acceptable-use-policy)
- Support: [support@mrscraper.com](mailto:support@mrscraper.com)
