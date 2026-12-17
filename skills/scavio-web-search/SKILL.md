---
name: scavio-web-search
description: Use when the task needs current information from the web - a library's latest version or API, a changelog, release notes, an error message, an announcement, or any fact that may have changed since training. Searches Google through Scavio and returns the results page as structured JSON.
---

# Web search with Scavio

`search_google` returns the Google results page as structured data: organic
results with title, link and snippet, the AI Overview, related questions,
videos and local results. No HTML to parse.

## When to use

- Look up a current fact, version, release date or announcement
- Find the docs page, GitHub issue or forum thread for an error message
- Check whether an API, flag or package still exists
- Anything the user calls "latest", "current", "new" or "today"

Search first instead of answering from memory when the answer can change.

## How to call it

| Input | Use |
|---|---|
| `query` | The search, as a person would type it. Quote an exact error message. |
| `time_period` | `last_hour`, `last_day`, `last_week`, `last_month`, `last_year` for recent results |
| `gl`, `hl` | Country and language codes, e.g. `gl: "de"`, `hl: "de"` |
| `start` | Next page: 10 for page 2, 20 for page 3 |
| `device` | `desktop` (default) or `mobile` |

## Workflow

1. Search with the user's question or the exact error text.
2. Read `organic_results` in `position` order; use `ai_overview` and
   `related_questions` when present.
3. Open the most relevant result with `extract_url` before relying on it: a
   snippet is not the page.
4. Answer with the URLs you used. Never invent a result or a link.

If nothing useful comes back, rephrase once (fewer words, the exact error, the
library name plus the version), then tell the user what you tried.
