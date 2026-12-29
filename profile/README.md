<div align="center">

# Flux

**Unified Multi-Model AI API Gateway · 多模型统一 AI API 网关**

One API key for OpenAI, Anthropic, and Gemini native protocols — built for AI coding agents, developer workflows, and teams.
支持自助开具正规电子普通发票，便于开发者与团队报销对账。

[Website / 官网](https://tryflux.net) · [Docs / 文档](https://docs.tryflux.net) · [Examples / 代码示例](https://github.com/flux-gateway/flux-api-examples) · [Support / 联系邮箱](mailto:support@tryflux.net)

</div>

---

## Endpoints & Protocols / 接入端点与协议

| Protocol | Primary Endpoint (CN Optimized) | Backup Endpoint | Compatible Tools |
| :--- | :--- | :--- | :--- |
| **OpenAI Chat / Responses** | `https://api.tryflux.net/v1` | `https://api.fluxrt.com/v1` | Codex CLI, Cursor, Cline, Cherry Studio, OpenAI SDK |
| **Anthropic Messages** | `https://api.tryflux.net` | `https://api.fluxrt.com` | Claude Code, Claude Desktop, Anthropic SDK |
| **Gemini Native** | `https://api.tryflux.net/v1beta` | `https://api.fluxrt.com/v1beta` | Google GenAI SDK, Gemini Image Generation |

## Highlights / 核心特性

- **Standard Native Protocols** — Direct compatibility with OpenAI `/v1`, Anthropic `/v1/messages`, and Gemini `/v1beta` (no custom wrapper SDK required).
- **Dual-Line Reliability** — Optimized primary endpoint for low-latency streaming in Mainland China plus an independent backup endpoint.
- **Built for Coding Agents** — Ready-to-use configurations for Claude Code, Codex CLI, Cursor, Cline, and Cherry Studio.
- **Transparent Billing & Invoicing** — Pay-as-you-go metering with clear usage logs and self-service electronic invoicing for individual and team reimbursement.

## Billing & Electronic Invoicing / 计费与自助开票

- **Transparent Pay-As-You-Go / 按量透明计费**：Clear usage logs per request with no hidden lock-in.
- **Self-Service E-Invoicing / 自助开具电子发票**：Combine eligible paid orders totaling **¥200+** in the console to apply for electronic general invoices (`电子普通发票`) with personal or company title and tax ID, with downloadable PDF invoices for reimbursement.
- **Team & Business Support / 企业与团队支持**：For corporate procurement or custom volume inquiries, reach out via [support@tryflux.net](mailto:support@tryflux.net).

## Quick Links / 常用入口

- Console & Model Marketplace: [https://tryflux.net](https://tryflux.net)
- Full Documentation & Guides: [https://docs.tryflux.net](https://docs.tryflux.net)
- Runnable Quickstart Examples: [`flux-api-examples`](https://github.com/flux-gateway/flux-api-examples)
- Contact & Business Inquiries: [support@tryflux.net](mailto:support@tryflux.net)

---

*Never commit API keys to public repositories. All official examples use environment variables (`FLUX_API_KEY`).*
