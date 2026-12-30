<div align="center">

# Flux

**Unified Multi-Model AI API Gateway**

One API key for OpenAI, Anthropic, and Gemini native protocols — built for AI coding agents, developer workflows, and engineering teams.  
Transparent pay-as-you-go billing with self-service electronic invoicing for individual and team reimbursement.

[简体中文](https://github.com/flux-gateway) · **English**

[Website](https://tryflux.net) · [Docs](https://docs.tryflux.net) · [Examples](https://github.com/flux-gateway/flux-api-examples) · [Support](mailto:support@tryflux.net)

</div>

---

## Endpoints & Protocols

| Protocol | Primary Endpoint (CN Optimized) | Backup Endpoint | Compatible Tools |
| :--- | :--- | :--- | :--- |
| **OpenAI Chat / Responses** | `https://api.tryflux.net/v1` | `https://api.fluxrt.com/v1` | Codex CLI, Cursor, Cline, Cherry Studio, OpenAI SDK |
| **Anthropic Messages** | `https://api.tryflux.net` | `https://api.fluxrt.com` | Claude Code, Claude Desktop, Anthropic SDK |
| **Gemini Native** | `https://api.tryflux.net/v1beta` | `https://api.fluxrt.com/v1beta` | Google GenAI SDK, Gemini Image Generation |

## Highlights

- **Standard Native Protocols** — Direct compatibility with OpenAI `/v1`, Anthropic `/v1/messages`, and Gemini `/v1beta` with no custom wrapper SDK required.
- **Dual-Line Reliability** — Optimized primary endpoint for low-latency streaming in Mainland China plus an independent backup endpoint.
- **Built for Coding Agents** — Ready-to-use configuration templates for Claude Code, Codex CLI, Cursor, Cline, and Cherry Studio.
- **Transparent Billing & Invoicing** — Pay-as-you-go metering with clear usage logs and self-service electronic invoicing for individual and team reimbursement.

## Team Collaboration & Spend Controls

Built for small engineering teams needing shared billing and per-member cost governance:

- **Shared Balance, Isolated Keys**: The team owner funds one balance and shares group entitlements, while each member creates their own team API keys without viewing other members' usage or the owner's balance.
- **Daily / Weekly / Monthly Limits**: Configure default or per-member spending caps that enforce immediately to prevent runaway agent sessions.
- **Usage Trends & Member Comparisons**: Owners see a per-member breakdown in usage logs alongside **member spending trend** and **member spending comparison** charts for straightforward cost reconciliation.
- **Instant Access Revocation**: Disabling a key, removing a member, or pausing a team takes effect immediately with zero cache delay (10 member seats by default; contact support for more).
- **Quick Links**: [Team Console](https://tryflux.net/team) · [Team Documentation](https://docs.tryflux.net/en/docs/flux/team)

## Billing & Electronic Invoicing

- **Transparent Pay-As-You-Go**: Clear per-request usage logs and cost breakdowns with no hidden lock-in.
- **Self-Service Electronic General Invoices**: Combine eligible paid orders totaling **¥200+** in the console to request electronic general invoices with personal or company title and tax ID, with downloadable PDF invoices for reimbursement.
- **Team & Business Support**: For corporate procurement or custom volume inquiries, reach out via [support@tryflux.net](mailto:support@tryflux.net).

## Quick Links

- Console & Model Marketplace: [https://tryflux.net](https://tryflux.net)
- Full Documentation & Guides: [https://docs.tryflux.net](https://docs.tryflux.net)
- Runnable Quickstart Examples: [`flux-api-examples`](https://github.com/flux-gateway/flux-api-examples)
- Contact & Business Inquiries: [support@tryflux.net](mailto:support@tryflux.net)

---

*Never commit API keys to public repositories. All official examples load credentials via the `FLUX_API_KEY` environment variable.*
