# AK Switch 🔑

**API Key rotation proxy for single-provider AI endpoints — no more 429s.**

AK Switch 是一个专注于单 provider 内 API Key 轮转的轻量级反向代理。当你的 AI 服务调用遭遇 429 限流时，AK Switch 自动在多个 Key 之间轮转，确保请求平滑通过。

## 项目

| 项目 | 说明 |
|------|------|
| [ak-switch](https://github.com/AK-Switch/ak-switch) | 核心代理 — 多 Key 轮转、冷却、健康检查、Prometheus 指标 |
| 更多项目即将到来... | |

## 定位

- **AK Switch** — 单 provider 内 API key 轮转（细粒度）
- **ccswitch** — provider 级路由（粗粒度）

两者互补，不重复造轮子。

## 快速开始

\`\`\`bash
go install github.com/AK-Switch/ak-switch/cmd/akswitch@latest
akswitch --config config.yaml
\`\`\`

## 许可证

Apache 2.0
