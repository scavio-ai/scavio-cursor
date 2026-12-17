---
name: scavio-read-pages
description: Use when the user pastes a link, asks what a page says, or needs the content of a docs site, changelog, README or article in the conversation. Reads public pages as clean markdown or text through Scavio, lists every URL of a site, and reads many pages at once as a crawl or batch job.
---

# Read web pages with Scavio

## Tools

| Tool | What it does |
|---|---|
| `extract_url` | Reads one public page and returns it as `markdown` (default), `text` or `html` |
| `map_website` | Lists a site's page URLs from its sitemaps and start page, filterable by `search`, `include_paths`, `exclude_paths` |
| `batch_extract` | Reads a list of URLs as one job and returns each page in input order |
| `crawl_website` | Follows links from one URL and returns the same site's pages |
| `get_batch_status`, `get_crawl_status` | Check a job and page through its results |
| `cancel_batch`, `cancel_crawl` | Stop a running job; pages already read stay available |

## Picking one

- One URL: `extract_url`.
- A docs site, when you know which pages you need: `map_website` with a
  `search` or `include_paths` filter, then `batch_extract` on the matches.
- A whole section of a site: `crawl_website` with `include_paths` and a
  `max_pages` cap.

Batch and crawl wait up to `wait_seconds`; a job still running returns an id.
Check it with the matching status tool instead of starting it again. Results
are kept for 3 days.

## Modes

`mode: "normal"` is the default. Use `mode: "advanced"` only when a normal read
comes back empty or as a bare shell, because the page builds its content with
JavaScript.

## Rules

- Use `markdown` or `text` for anything going into the conversation; `html`
  is for parsing and costs context.
- Keep the source URL next to anything you quote.
- If a page cannot be read, say so. Do not answer from memory about what the
  URL probably says.
- Public pages only: no logins, no forms, no paywalls. Private and local
  network addresses are rejected.
