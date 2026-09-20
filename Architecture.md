# Architecture

AI SRE 是一个**旁路（out-of-band）**运维 Agent，独立于被纳管系统运行，通过配置驱动的适配器接入目标系统。

## 组件拓扑

```
                    ┌───────────────────────────────────────────┐
 用户报障 intake ──▶│           ai-sre-service (:9090)            │
 (webhook/webform)  │                                             │
                    │  adapters（generic_http / 可插拔专用）        │
 被纳管系统 ◀───────┤    ├ discover / model（组件发现建模）          │
 (SAS 等, 只读探测)  │    ├ collectHealth / Resources / Logs        │
                    │  incidents（triage: dup / known / new）      │
 Issue 真相源 ◀────▶│  lifecycle 状态机 + 查询 API + 审计           │
 (GitHub, 可选集成) └───────────────────────────────────────────┘
```

## 分层

| 层 | 说明 |
|----|------|
| **适配器层** (`adapters/`) | `SystemAdapter` 接口：`discover()` → `ComponentModel[]`；`generic-http` 为通用降级实现 |
| **配置层** (`config/`) | YAML profile 注入（`identity` + `systems[]`），环境差异全配置化 |
| **生命周期层** (`lifecycle/`) | incident 状态机 + driver + ledger（持久化账本） |
| **incident 层** (`incidents/`) | 归一化、指纹去重、Issue 网关、回执联系人 |
| **intake 层** (`intake/`) | 用户报障接入（归一化 → triage → Issue → 回执） |
| **query 层** (`query/`) | 查询 API（列表 / 详情，含审计） |

## 关键设计原则

1. **配置与代码分离**：核心代码/镜像不含任何被纳管系统硬编码。
2. **记录层自包含**：SQLite 存 incident / lifecycle / 审计，零运维可独立交付。
3. **真相源可选集成**：Issue（GitHub）作为对外协作真相源，非 AI-SRE 自有存储。
4. **审计全覆盖**：凡可观察动作均产生审计记录，无「只做不记」静默路径。

## 生命周期状态机

`reported → triage → accepted_in_progress → investigating → closed`（含 `suppressed` / `reopen` 等 trigger）。
