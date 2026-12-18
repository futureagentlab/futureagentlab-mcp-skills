---
name: technical-seo-audit
title: Technical SEO Audit Playbook
publisher: FutureAgent Lab (https://futureagentlab.com/)
version: 2.0.0
---

# Technical SEO Audit Playbook

Execute a deterministic technical SEO audit covering HTTP status codes, canonicals, robots.txt, XML sitemaps, and indexability.

## Execution Checklist

1. Fetch the target URL with `curl -sIL` and verify a single direct HTTP 200 (or at most one 301 redirect hop to the canonical URL).
2. Inspect `<link rel="canonical">` in raw server HTML; confirm exactly one absolute HTTPS tag matching the final URL and trailing-slash policy.
3. Verify `<meta name="robots">` and HTTP `X-Robots-Tag` headers contain no accidental `noindex` or `nosnippet` directives.
4. Lint `/robots.txt` using RFC 9309 stanza rules to confirm `Googlebot`, `OAI-SearchBot`, and static CSS/JS assets are allowed.
5. Inspect `/sitemap.xml` for valid XML, canonical HTTP 200 URLs only, and accurate varied `<lastmod>` dates (no build-timestamp cloning).

## Verification
- Inspect raw initial server HTML with `curl -sL <url>` before browser hydration.
- Verify HTTP status codes, canonicals, and Open Graph headers with `npm run verify:seo`.
