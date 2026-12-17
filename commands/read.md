---
name: read
description: Read a web page as clean markdown through Scavio
---

Read this page through Scavio: $ARGUMENTS

The first token is the URL. If none was given, ask for one.

Call `extract_url` with the URL and `format: "markdown"`. If the content comes
back empty or as a bare page shell, retry once with `mode: "advanced"` and say
so.

Show the markdown, or a faithful summary when it is long (say that it is a
summary), with the source URL.
