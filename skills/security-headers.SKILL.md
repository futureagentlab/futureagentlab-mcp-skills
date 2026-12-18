---
name: security-headers
title: Baseline HTTP Security & API Hardening Playbook
publisher: FutureAgent Lab (https://futureagentlab.com/)
version: 2.0.0
---

# Baseline HTTP Security & API Hardening Playbook

Deploy baseline security headers and SSRF/anti-spam defenses across Next.js and Node web apps.

## Execution Checklist

1. Set `poweredByHeader: false` and emit `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, and `Permissions-Policy`.
2. Protect any server-side URL fetcher (`/api/scan/`) with DNS A/AAAA resolution checks blocking private/loopback/link-local/CGNAT IPv4 & IPv6 ranges.
3. Disable automatic redirect following (`redirect: 'manual'`) and revalidate every redirect hop up to a hard cap (e.g., 5 hops) with a 1.5 MB response limit.
4. Protect public forms (`/api/contact/`) with sliding-window IP rate limiting, hidden honeypot fields, and minimum human fill-time checks.
5. Return honest HTTP 503 responses with fallback contact instructions whenever upstream email/webhook providers are unconfigured.

## Verification
- Inspect raw initial server HTML with `curl -sL <url>` before browser hydration.
- Verify HTTP status codes, canonicals, and Open Graph headers with `npm run verify:seo`.
