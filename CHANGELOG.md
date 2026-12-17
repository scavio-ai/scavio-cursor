# Changelog

## 0.2.0

- Connects to https://mcp.scavio.dev/grokbuild and signs in with your Scavio
  account in the browser. No API key, no environment variables.
- Focused on web search and page reading: 11 tools (Google search, page
  reading, site maps, crawls, batch reads, company contacts, usage).
- Skills rewritten for those tools: scavio-web-search, scavio-read-pages,
  scavio-company-contacts, scavio-setup. The 31 platform skills are removed;
  the full platform catalog stays available through the API and the default
  MCP endpoint.
- Commands: /search, /read, /credits. /extract and /setup removed.
- Manifest fixed to the plugin schema (author takes name and email only).

## 0.1.1

- Glassdoor tools now cost 2 credits per call.

## 0.1.0

Initial release. Purpose-built Cursor plugin - 12 skills, 4 commands, 1 rule,
and the hosted Scavio MCP server.

Not a port of the Claude Code package: setup guidance targets Cursor
(`~/.cursor/mcp.json`, `${env:...}` interpolation, Developer: Reload Window),
commands use Cursor's `name`/`description` frontmatter, and the `scavio-live-data`
rule has no Claude Code equivalent.
