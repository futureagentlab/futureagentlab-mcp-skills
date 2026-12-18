# FutureAgent Lab: Public WebMCP & Technical SEO Skills

Public MIT-licensed companion repository for the [FutureAgent Lab](https://futureagentlab.com/) WebMCP endpoint (`/.well-known/mcp.json`), `SKILL.md` agent blueprints, and zero-login technical SEO / GEO browser diagnostics.

## Live Public Endpoints

- **WebMCP Discovery Manifest:** `https://futureagentlab.com/.well-known/mcp.json`
- **Server Card:** `https://futureagentlab.com/.well-known/mcp/server-card.json`
- **Agent Skills Index (RFC v0.2.0):** `https://futureagentlab.com/.well-known/agent-skills/index.json`
- **Full MCP & Skill Vault (40 Blueprints):** [https://futureagentlab.com/mcp/](https://futureagentlab.com/mcp/)
- **LLM Site Index:** `https://futureagentlab.com/llms.txt`

## Quick API Usage (`streamable-http`)

FutureAgent Lab exposes a public endpoint with CORS enabled (`Access-Control-Allow-Origin: *`) and no authentication required for public URL diagnostics:

```bash
# Fetch the live WebMCP manifest
curl -s https://futureagentlab.com/.well-known/mcp.json

# Run a live HTTP Security Headers check
curl -s -X POST https://futureagentlab.com/api/scan/ \
  -H "Content-Type: application/json" \
  -d '{"toolSlug":"security-headers","target":"https://futureagentlab.com/"}'

# Run a live 24-bot AI crawler access check
curl -s -X POST https://futureagentlab.com/api/scan/ \
  -H "Content-Type: application/json" \
  -d '{"toolSlug":"ai-bot-tester","target":"https://futureagentlab.com/"}'
```

## Included Sample `SKILL.md` Playbooks

This repository includes five sample `SKILL.md` blueprints from the 40-file vault at [futureagentlab.com/mcp/](https://futureagentlab.com/mcp/):

- [`skills/security-headers.SKILL.md`](./skills/security-headers.SKILL.md): HTTP Security Headers audit (HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`)
- [`skills/technical-seo-audit.SKILL.md`](./skills/technical-seo-audit.SKILL.md): End-to-end technical SEO and crawlability audit
- [`skills/llms-txt-architect.SKILL.md`](./skills/llms-txt-architect.SKILL.md): `llms.txt` structure and validation workflow
- [`skills/schema-builder.SKILL.md`](./skills/schema-builder.SKILL.md): Unified `@graph` JSON-LD schema design and validation
- [`skills/geo-passage-optimizer.SKILL.md`](./skills/geo-passage-optimizer.SKILL.md): Answer-first passage grading for AI search extraction

## Featured Free Browser Diagnostics (No Login Required)

| Tool | What It Checks | Live URL |
| :--- | :--- | :--- |
| **HTTP Security Headers Checker** | HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` + Apache/Nginx/Next.js fixes | [Open Tool](https://futureagentlab.com/tools/security-headers/) |
| **AI Bot & Crawler Access Tester** | `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, and `Google-Extended` across `robots.txt` and HTTP headers | [Open Tool](https://futureagentlab.com/tools/ai-bot-tester/) |
| **Robots.txt Tester & AI Validator** | RFC 9309 syntax, 500 KiB limit, longest-path precedence, sitemap checks, and Googlebot + AI crawler rules | [Open Tool](https://futureagentlab.com/tools/robots-txt-tool/) |
| **Canonical Tag & HTTP Header Checker** | HTML `rel="canonical"` vs. HTTP `Link` headers, 301/404 chains, and `noindex` conflicts | [Open Tool](https://futureagentlab.com/tools/canonical-checker/) |

Browse all 31 utilities at [https://futureagentlab.com/tools/](https://futureagentlab.com/tools/).

## Technical Guides

- [HTTP Security Headers Checklist (Apache, Nginx & Next.js)](https://futureagentlab.com/guides/http-security-headers-checklist/)
- [How to Let ChatGPT and Claude Crawl Your Site](https://futureagentlab.com/guides/how-to-let-chatgpt-and-claude-crawl-your-site/)
- [Robots.txt for AI Crawlers](https://futureagentlab.com/guides/robots-txt-for-ai-crawlers/)
- [Canonical and X-Robots-Tag Fixes](https://futureagentlab.com/guides/canonical-and-x-robots-tag-fixes/)

## License

MIT License. See [LICENSE](./LICENSE) for details.
