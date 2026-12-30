<div align="center">

# Flux

**多模型统一 AI API 网关**

一个 API Key 统一接入 OpenAI、Anthropic 与 Gemini 原生协议，专为 AI 编程 Agent、开发者工作流与研发团队打造。  
支持按量透明计费与自助开具正规电子普通发票，便于个人与团队报销对账。

**简体中文** · [English](https://github.com/flux-gateway/.github/blob/main/profile/README.en.md)

[官网与控制台](https://tryflux.net) · [接入文档](https://docs.tryflux.net) · [代码示例](https://github.com/flux-gateway/flux-api-examples) · [联系邮箱](mailto:support@tryflux.net)

</div>

---

## 接入端点与协议

| 协议类型 | 主端点（国内优化） | 备用端点 | 适用工具 |
| :--- | :--- | :--- | :--- |
| **OpenAI Chat / Responses** | `https://api.tryflux.net/v1` | `https://api.fluxrt.com/v1` | Codex CLI、Cursor、Cline、Cherry Studio、OpenAI SDK |
| **Anthropic Messages** | `https://api.tryflux.net` | `https://api.fluxrt.com` | Claude Code、Claude Desktop、Anthropic SDK |
| **Gemini 原生** | `https://api.tryflux.net/v1beta` | `https://api.fluxrt.com/v1beta` | Google GenAI SDK、Gemini 生图 |

## 核心特性

- **原生协议直连** — 直接兼容 OpenAI `/v1`、Anthropic `/v1/messages` 与 Gemini `/v1beta`，无需额外封装 SDK。
- **主备双线稳定** — 主端点针对中国大陆网络环境优化流式低延迟响应，另设独立备用端点保障连通性。
- **面向编程 Agent 开箱即用** — 提供 Claude Code、Codex CLI、Cursor、Cline 与 Cherry Studio 等主流工具的配置模板。
- **透明计费与自助开票** — 按量精确计量、请求明细清晰可查，支持自助开具电子普通发票，满足个人及团队报销对账。

## 团队协作与用量管控

面向小型研发团队，提供开箱即用的多人共享与成本控制能力：

- **统一余额、独立密钥**：所有者统一充值并共享分组权益，成员各自创建独立团队 API Key，互相隔离且看不到所有者余额。
- **日 / 周 / 月消费限额**：支持配置默认成员限额或针对单人单独调整，超限自动拦截，避免单个 Agent 会话异常消耗。
- **成员用量趋势与对比**：所有者可在控制台按「成员」维度查看调用明细，并通过**成员消费趋势**与**成员消费对比**图表直观核算团队成本。
- **即时权限回收**：禁用单把团队密钥、移除成员或暂停团队均立即生效（默认支持 10 名成员，可联系扩容）。
- **快速入口**：[团队管理页](https://tryflux.net/team) · [团队功能完整文档](https://docs.tryflux.net/docs/flux/team)

## 计费与自助开票

- **按量透明计费**：按实际用量扣费，控制台提供清晰的调用日志与费用明细，无隐性捆绑。
- **自助开具电子普通发票**：历史已支付订单累计满 **¥200** 即可在控制台合并申请个人或企业抬头的**电子普通发票**（含税号信息），开具后直接下载 PDF 发票用于报销。
- **企业与团队支持**：如需企业采购或大额接入定制，请联系 [support@tryflux.net](mailto:support@tryflux.net)。

## 常用入口

- 控制台与模型广场：[https://tryflux.net](https://tryflux.net)
- 完整接入文档与指南：[https://docs.tryflux.net](https://docs.tryflux.net)
- 可运行代码示例与客户端配置：[`flux-api-examples`](https://github.com/flux-gateway/flux-api-examples)
- 商务与技术支持：[support@tryflux.net](mailto:support@tryflux.net)

---

*请勿将真实 API Key 提交至公开仓库。所有官方示例均通过环境变量（`FLUX_API_KEY`）读取密钥。*
