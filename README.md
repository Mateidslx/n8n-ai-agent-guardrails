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

## License

MIT
