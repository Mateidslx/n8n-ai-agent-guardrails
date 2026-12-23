# n8n AI Agent Guardrails & Edge Utilities

Ready-to-import **n8n** workflow templates that harden production AI agents and backend automations with **deterministic, sub-100ms guardrails** via RapidAPI (free tier included on every endpoint).

**Developer Portal**: https://kai-docs.kai-apis.workers.dev

## Included Workflows (`workflows/`)

| Workflow File | Guardrail / Capability | RapidAPI Endpoint (`*.p.rapidapi.com`) | RapidAPI Listing (Free Tier) |
| :--- | :--- | :--- | :--- |
| `prompt-injection-firewall.json` | Scan & strip jailbreak / system-prompt leak attacks before calling an LLM | `POST /v2/tokens/prompt-injection-scan` | [LLM Prompt Injection Firewall](https://rapidapi.com/MateiDeSaintLeger/api/llm-prompt-injection-firewall-token-cost-optimizer) |
| `text-to-sql-guardrail.json` | Static AST SQL safety check (`DROP`/`DELETE`/unbounded writes) before DB execution | `POST /v2/sql/safety-audit` | [SQL Security Guard](https://rapidapi.com/MateiDeSaintLeger/api/sql-security-guard-dialect-transpiler) |
| `webhook-hmac-verify.json` | Constant-time HMAC-SHA256 verification + replay protection (Stripe/GitHub/Shopify/Slack) | `POST /v1/webhook/verify-hmac` | [Webhook HMAC Verifier](https://rapidapi.com/MateiDeSaintLeger/api/webhook-signature-hmac-verifier-api) |
| `web-to-markdown-rag.json` | Strip boilerplate/ads/nav and output clean LLM-ready Markdown with SSRF guard | `POST /v2/rag/web-to-markdown` | [AI Web Scraper & Markdown RAG](https://rapidapi.com/MateiDeSaintLeger/api/ai-web-scraper-markdown-rag) |
| `svg-kpi-digest.json` | Generate crisp zero-JS SVG KPI cards for Slack, Discord, and executive email digests | `POST /v1/svg/kpi-card` | [Edge SVG Charts & KPI Badges](https://rapidapi.com/MateiDeSaintLeger/api/edge-svg-charts-sparklines-kpi-badges-api) |

## Quick Setup (60 Seconds)

1. Subscribe to the **Basic (Free)** plan on any RapidAPI listing above to get your `X-RapidAPI-Key`.
2. In n8n, open **Workflows -> Import from File** and select any `.json` file from `workflows/`.
3. Open the **HTTP Request** node and replace `YOUR_RAPIDAPI_KEY` in the `X-RapidAPI-Key` header (or map an n8n Header Auth Credential).
4. Click **Test Step** to run immediately.

## Make.com & Zapier Compatible

Every workflow calls a single stateless HTTPS `POST` endpoint with `X-RapidAPI-Key` and `X-RapidAPI-Host` headers, making them trivial to copy into **Make HTTP modules** or **Zapier Webhooks**.

## Ecosystem & Benchmarks

- **Official MCP Registry**: `io.github.Mateidslx/mcp-ai-guardrails-server` ([Registry API](https://registry.modelcontextprotocol.io/v0/servers?search=mcp-ai-guardrails-server))
- **Glama Listing (rated B)**: [Inspect & test tools online](https://glama.ai/mcp/servers/Mateidslx/mcp-ai-guardrails-server)
- **Live Benchmarks (111 ms Zero-Chromium OG + 9 MCP Guardrails)**: [Read on DEV.to](https://dev.to/mateidslx/how-i-built-a-zero-chromium-dynamic-og-image-api-111-ms-9-deterministic-mcp-guardrails-for-ai-3o05)
- **All 18 APIs (Free Tiers on RapidAPI)**: [Developer Portal](https://kai-docs.kai-apis.workers.dev) · [Interactive Catalog](https://mateidslx.github.io/kai-apis-starters/)

## License

MIT

---

## Related Production Tools (Free Tiers Included)

- **MCP Server on PyPI (`uvx mcp-ai-guardrails` v0.4.0):** 10 deterministic guardrails for Claude Desktop, Cursor & Windsurf — [PyPI](https://pypi.org/project/mcp-ai-guardrails/) · [GitHub](https://github.com/Mateidslx/mcp-ai-guardrails-server) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=mcp-ai-guardrails)
- **Sub-60ms Disposable Email & Trial-Abuse Blocker:** 12,729+ burner domains + live DoH MX/SPF/DMARC — [Starters](https://github.com/Mateidslx/disposable-email-blocker-starter) · [Writeup](https://dev.to/mateidslx/how-i-built-a-sub-60ms-disposable-email-trial-abuse-blocker-on-cloudflare-workers-12729-domains-22l6)
- **Zero-Chromium A4 Invoice PDF & SEPA QR API:** ~35ms exact Decimal math, EU VAT — [Starters](https://github.com/Mateidslx/zero-chromium-invoice-pdf-starter)
- **Zero-Key Browser Sandbox (7 live tools, no signup):** [kai-docs.kai-apis.workers.dev](https://kai-docs.kai-apis.workers.dev/)
