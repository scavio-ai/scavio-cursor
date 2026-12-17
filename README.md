# Scavio for Grok Build (Cursor)

Live web search and page reading for the agent in Grok Build (formerly Cursor)
and Grok Bot. Search Google and get the results as structured JSON, read any
public page as clean markdown, list every URL of a docs site, read many pages
at once, and look up a company's published contact details.

You sign in with your Scavio account in the browser. There is no API key to
copy and nothing to export.

## Install

From the marketplace: open **Customize**, search for **Scavio**, click
**Install**, then **Connect** on the `scavio` server and sign in.

One-click MCP install link (server only, no skills):

```
cursor://anysphere.cursor-deeplink/mcp/install?name=scavio&config=eyJ1cmwiOiJodHRwczovL21jcC5zY2F2aW8uZGV2L2dyb2tidWlsZCJ9
```

Manual: add this to `~/.cursor/mcp.json`, then click **Connect** next to
`scavio` in Customize.

```json
{
  "mcpServers": {
    "scavio": { "url": "https://mcp.scavio.dev/grokbuild" }
  }
}
```

To test this repo locally, copy it into `~/.cursor/plugins/local/scavio`
(a copy, not a symlink to a folder outside it) and run **Developer: Reload
Window**.

## Tools

The server at `https://mcp.scavio.dev/grokbuild` serves 11 tools:

| Tool | What it does |
|:-----|:-------------|
| `search_google` | Google results as JSON: organic results, AI Overview, related questions |
| `extract_url` | One public page as markdown, text or HTML |
| `map_website` | Every page URL of a site, filterable by keyword or path |
| `batch_extract` | Read a list of URLs as one job |
| `crawl_website` | Follow links from one URL and read the same site's pages |
| `get_batch_status`, `get_crawl_status` | Check a job and page through its results |
| `cancel_batch`, `cancel_crawl` | Stop a running job |
| `company_enrich` | A company's published emails, phones, social profiles and founder |
| `get_usage` | Plan, remaining credits and credits used this period (free) |

## Skills, commands, rule

| Component | Purpose |
|:----------|:--------|
| `scavio-web-search` skill | When and how to search, then read the result before relying on it |
| `scavio-read-pages` skill | Picking between one page, a site map, a batch and a crawl |
| `scavio-company-contacts` skill | Contact lookup that reports only what the site publishes |
| `scavio-setup` skill | Sign-in, reconnecting, checking credits |
| `/search`, `/read`, `/credits` | Shortcuts for the three common calls |
| `scavio-live-web` rule | Look things up instead of answering from memory when the answer can change |

## Pricing

Every call spends credits from your Scavio plan; `get_usage` shows the
balance. New accounts get 50 free credits, no card. Plans: https://scavio.dev/pricing

## Support

hello@scavio.dev - docs at https://scavio.dev/docs/mcp - privacy at
https://scavio.dev/privacy - terms at https://scavio.dev/terms

## License

MIT
