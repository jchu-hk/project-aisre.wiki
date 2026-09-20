# AI-SRE — Site Reliability Engineering Agent

**project-aisre** 的 AI SRE 运维 Agent：一个**通用、可部署、可学习、可支持新系统**的旁路运维服务。

> 它不是被动告警工具，而是团队里一位「全天候在线的运维同事」——主动巡检、主动发现问题、主动汇报、按授权边界自主处置。

## 核心定位

| 维度 | 说明 |
|------|------|
| **可部署** | 自包含交付（镜像 + 编排 + 接入脚本），任意新环境凭配置即运行 |
| **可学习** | 对每个接入系统做行为学习与基线建模，越用越准 |
| **可支持新系统** | 接入新系统不改核心代码，只加配置/适配器 |
| **多租户隔离** | 单实例纳管多系统，配置/凭证/策略强隔离 |

**检测边界**：AI SRE 检测的是**可用性/可靠性**信号（健康/资源/错误率/日志异常/心跳），不检测功能正确性；功能缺陷由 QA 测试 + 用户报障 intake 兜底。

## 快速导航

- [[Architecture]] — 组件架构与数据流
- [[Deployment]] — 部署（Docker/Compose）
- [[Configuration]] — 配置 profile（L1/L2）
- [[API-Reference]] — HTTP 端点
- [[Onboarding-and-Discovery]] — 接入与发现（愿景 vs 现状）
- [[Data-Model]] — 数据模型（SQLite）
- [[Roadmap]] — 已知边界与待办

## 快速开始

```bash
cd apps/ai-sre-service
npm install && npm run build
npm start          # → 监听 0.0.0.0:9090
```

健康检查：`GET /health`

## 首个参考实例

**School Admin System (SAS)** — POC / 试运行（adapter `generic_http`，intake 通道 `ops_webhook`）。

## 仓库

主仓库：[`jchu-hk/project-aisre`](https://github.com/jchu-hk/project-aisre) · 文档：[`docs/ai-sre/`](https://github.com/jchu-hk/project-aisre/tree/main/docs/ai-sre)
