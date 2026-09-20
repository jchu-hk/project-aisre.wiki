# Configuration

AI SRE 的配置分**两层**：

| 层 | 谁设 | 内容 |
|----|------|------|
| **L1（DNA）** | 产品方 | 安全红线、核心方法论、白名单边界 |
| **L2（环境）** | 部署者（DEVOPS/OPS） | 接入哪个系统、哪些通道、阈值/路由 |

## profile 结构（`SreConfig`）

```yaml
identity:
  instance_id: ai-sre-test-01
systems:
  - system_id: school-admin-system
    adapter: generic_http
    health_endpoints: [...]
    log_sources: [...]
    resource_probes: [...]
```

## 关键概念

- **`systems[]` 为空** → `待接入` 态（`isOnboarding(config) == true`）。
- **有 systems** → `已接入` 态。
- **`intake` 通道** → `ops_webhook` 等，控制报障收报。

## 参考 profile

| 文件 | 说明 |
|------|------|
| `config/default.yaml` | 缺省最小配置（空 systems） |
| `config/examples/school-admin-system.yaml` | SAS 参考实例（可删除/替换，无硬编码特权） |
| `infra/ai-sre/profiles/{minimal,sas}.yaml` | 编排 profile |
| `infra/ai-sre/active/school-admin-system.test.yaml` | 测试环境激活配置 |

## 安全

- 凭证走 `vault://` 引用 / Secret 注入，**不落盘明文**。
- 接入期仅允许只读探测 + 白名单接口。
