---
name: scavio-company-contacts
description: Use when the user needs a company's published contact details - emails, phone numbers, social profiles, the contact page, or the owner or founder named on the site - from the company's own website.
---

# Company contact details with Scavio

`company_enrich` reads a company's own website and returns what it publishes:
emails, phone numbers, social profiles and the contact page, plus the owner or
founder's name and title when a page on the site names them, with the page
that names them.

## How to call it

- `url`: the company's own website. A bare domain works (`example.com`). Not a
  social profile.
- It takes 10 to 45 seconds. Tell the user it is running.

## Rules

- Report only what the response contains, with the page each detail came from.
  Do not guess an email pattern or fill in a missing field.
- If the site publishes nothing, say so.
- If the user has only a company name, find its website with `search_google`
  first and confirm it is the right company.
