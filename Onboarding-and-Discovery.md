# Onboarding & Discovery

本文记录 AI SRE 的**目标愿景**（deployable → discover → agree → support）与**当前实现**的差距。

## 目标愿景

一个合格的 AI-SRE Agent 应能：

```
可部署（deployable）→ 发现环境（discover）→ 达成约定（agree）→ 支撑环境（support）
```

部署到任意新环境后，**自主发现**该环境的拓扑/组件，与运维方**达成约定**（纳管边界、白名单、策略），然后持续**支撑**。

## 当前实现状态（POC）

| 环节 | 状态 | 说明 |
|------|------|------|
| **Deployable** | ✅ 已实现 | 配置/代码分离、自包含、`待接入/已接入` 态 |
| **Discover** | ⚠️ 部分 | 仅**配置驱动**，非自主发现 |
| **Agree** | ⚠️ 未形式化 | 等于人工手写 profile YAML |
| **Support** | ⚠️ 部分 | 健康探测 + intake + lifecycle + 查询 API 已通；资源/日志/DB/缓存仍占位 |

## Discover 的现状细节

- `SystemAdapter.discover()` → 产出 `ComponentModel[]` / `SystemTopology`。
- `generic-http` 适配器只**枚举注入 YAML 声明的** `health_endpoints` / `log_sources` / `resource_probes`。
- **不**会扫描 Docker / 端口 / 进程来自主发现环境。
- 发现的拓扑结果**不落盘**、**不成 wiki/资产清单**，也没有暴露查询端点。

## 关键差距

1. **自主环境发现**缺失（当前为配置驱动）。
2. **发现结果未持久化**（无资产清单 / 知识库沉淀）。
3. **「达成约定」未形式化**（无握手/契约记录）。

## 建议演进方向

- 新增 F-SRE 条目：**发现结果持久化 / 资产清单 / 知识沉淀**。
- 形式化 **agree** 环节：从「手写 YAML」升级为「发现 → 生成约定 → 人工确认 → 纳管」。
