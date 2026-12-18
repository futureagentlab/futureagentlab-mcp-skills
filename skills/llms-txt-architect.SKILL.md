---
name: llms-txt-architect
title: llms.txt Architecture Playbook
publisher: FutureAgent Lab (https://futureagentlab.com/)
version: 2.0.0
---

# llms.txt Architecture Playbook

Build and maintain a standards-aligned `/llms.txt` root Markdown index for LLM retrieval crawlers.

## Execution Checklist

1. Host the file at `https://yourdomain.com/llms.txt` returning HTTP 200 with `text/plain` or `text/markdown` MIME type.
2. Start with a single `# Brand Name` H1 followed by a `> one-line summary` blockquote describing exact offerings and location.
3. Group 15–50 curated canonical HTTPS URLs under clear `##` headings (`Core Pages`, `Documentation`, `Utilities`, `Machine Endpoints`).
4. Exclude redirected URLs, thin placeholder pages, noindex pages, and parameterized URLs.
5. Verify Cloudflare or hosting WAF rules never serve JS bot challenges on `/llms.txt`.

## Verification
- Inspect raw initial server HTML with `curl -sL <url>` before browser hydration.
- Verify HTTP status codes, canonicals, and Open Graph headers with `npm run verify:seo`.
