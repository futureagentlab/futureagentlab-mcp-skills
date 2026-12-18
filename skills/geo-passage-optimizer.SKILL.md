---
name: geo-passage-optimizer
title: GEO Direct-Answer Passage Optimizer
publisher: FutureAgent Lab (https://futureagentlab.com/)
version: 2.0.0
---

# GEO Direct-Answer Passage Optimizer

Structure technical pages and guides so Google AI Overviews, ChatGPT Search, and Perplexity can extract clean, accurate answers.

## Execution Checklist

1. Audit every primary `<h2>` and `<h3>` heading; convert vague labels into specific user questions or clear topical statements.
2. Place a self-contained 40–60 word direct answer paragraph immediately beneath each section heading before adding nuance.
3. Use clean semantic HTML `<table>` blocks with explicit `<th>` headers for multi-option comparisons.
4. Keep sentences crisp (under 22 words on average) and remove marketing fluff from introductory paragraphs.
5. Verify every answer block renders directly inside initial raw server HTML (never behind client-only tabs or AJAX fetches).

## Verification
- Inspect raw initial server HTML with `curl -sL <url>` before browser hydration.
- Verify HTTP status codes, canonicals, and Open Graph headers with `npm run verify:seo`.
