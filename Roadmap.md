# Roadmap

## 当前阶段

**POC / 试运行** — 首个纳管实例：School Admin System (SAS)。

## 已实现

- ✅ 可部署（配置/代码分离、自包含、待接入/已接入态）
- ✅ 用户报障 intake（F-SRE-014：归一化 → triage → Issue → 回执）
- ✅ incident 生命周期状态机 + 查询 API（F-SRE-016/017，#372）
- ✅ 审计全覆盖（可观察动作均记录）
- ✅ generic_http 适配器（健康探测降级接入）

## 已知边界 / 待办

| 项 | 状态 |
|----|------|
| 真实 GitHub Issue 网关 | ⛔ 未接（best-effort/memory sink） |
| 真实回执外发（write_message） | ⛔ 未接 |
| 专用适配器（Docker/DB/缓存） | ⛔ 未实现（资源/日志占位） |
| 自主环境发现 | ⚠️ 配置驱动，非自主（见 [[Onboarding-and-Discovery]]） |
| 发现结果持久化 / 资产清单 | ⛔ 未实现 |
| 「达成约定」形式化 | ⚠️ 未形式化 |
| 学习三态（冷启动→预热→稳定） | ⚠️ 定义于 F-SRE-012，落地中 |

## 关联 Issue

- **#370** — AI SRE 总览
- **#371** — F-SRE-014 用户报障接入（已闭环）
- **#372** — incident 查询 API
