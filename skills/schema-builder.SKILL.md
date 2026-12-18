---
name: schema-builder
title: JSON-LD Entity Schema Playbook
publisher: FutureAgent Lab (https://futureagentlab.com/)
version: 2.0.0
---

# JSON-LD Entity Schema Playbook

Generate a unified `@graph` JSON-LD architecture connecting Organization, WebSite, ProfessionalService, SoftwareApplication, FAQPage, and BreadcrumbList.

## Execution Checklist

1. Emit JSON-LD directly inside Server Component HTML using `JSON.stringify()`—never inject core schema solely via client-side JavaScript.
2. Anchor your core brand entity with a stable `@id` URI (e.g., `https://yourdomain.com/#organization`) referenced across all pages.
3. Keep `FAQPage` and `BreadcrumbList` JSON-LD synchronized 1-to-1 with visible server-rendered HTML on the same page.
4. Validate zero duplicate or conflicting schema blocks from overlapping plugins or theme templates.
5. Verify clean JSON syntax and eligibility using Google Rich Results Test and live raw HTML inspection.

## Verification
- Inspect raw initial server HTML with `curl -sL <url>` before browser hydration.
- Verify HTTP status codes, canonicals, and Open Graph headers with `npm run verify:seo`.
