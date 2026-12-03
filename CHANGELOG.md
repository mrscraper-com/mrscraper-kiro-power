# Changelog

All notable changes to the MrScraper power for Kiro are documented here. The
project follows [Semantic Versioning](https://semver.org/); the version is in
`plugin.json`.

## 0.2.0 - 2026-12-03

- Updated for MrScraper MCP server 0.7.0, which follows the MrScraper
  Standard Service Reference v1.3. The server's seven tools (`status`,
  `scrapeHtml`, `scrapeMarkdown`, `getScreenshot`, `scrapeBrand`,
  `scrapeJson`, `webSearch`) replace `scraperAPI`, `webSearch`, and `status`.
- Skills: copied unchanged from the canonical MrScraper MCP skills, identical
  to the MrScraper Claude 0.6.0 and Cursor 0.7.0 plugins. They list each
  tool's inputs with the v1.3 descriptions and defaults, add `tokenCap` and
  the user's own `cookies`, and describe web search instead of Google search.
  The legacy steering files match them.
- `plugin.json` and `legacy/POWER.md`: description of the seven services, and
  the keywords `web search` and `extract data` instead of `google search`.
  `POWER.md` lists the seven tools, which only read data, and which save
  every result to the MrScraper dashboard.
- README and PUBLISHING.md: the seven tools, the `scrape:read` scope for all
  six scraping and search tools, Kiro's **Import power from a repository
  URL** label, `autoApprove` for the read-only tools, and new smoke-test
  prompts.

## 0.1.0 - 2026-10-16

- First release of the MrScraper power for Kiro, in the Agent Plugins 1.0.0
  format (`plugin.json`, `mcp.json`, `skills/`).
- Hosted MCP server `https://mcp.mrscraper.com/mcp` (Streamable HTTP, OAuth 2.1
  with dynamic client registration) exposing `scraperAPI`, `webSearch`, and
  `status`. Kiro installs it as `power-mrscraper-mrscraper`.
- Skills: `mrscraper`, `mrscraper-fetch`, and `mrscraper-serp`, identical to
  the canonical MrScraper MCP skills.
- `legacy/`: the same power in the `POWER.md` format with steering files, for
  Kiro versions before 1.0.288.
- Validation workflow: Agent Plugins schemas, the Agent Skills reference
  validator, and structural checks.
