---
name: search
description: Search Google through Scavio and answer with sources
---

Search the web through Scavio for: $ARGUMENTS

If no query was given, ask for one before calling anything.

Call `search_google` with the whole string as `query`. Add `time_period` when
the request is about something recent, and `gl`/`hl` when it names a country
or language.

Then answer:

- List the top results as title, link and a one-line takeaway. No raw JSON.
- Fold in `ai_overview` or `related_questions` when they help.
- Read the best result with `extract_url` before stating anything the snippet
  does not show.
- Close with a short direct answer and the URLs it relies on.
