# API Reference

服务监听 `0.0.0.0:9090`。

| 端点 | 方法 | 说明 |
|------|------|------|
| `/` | GET | 概览（实例 / 接入态 / intake 通道 / 适配器） |
| `/health` | GET | 健康检查（instance / intake / systems） |
| `/api/sre/intake/{channel}` | POST | 用户报障收报（归一化 → triage → Issue → 回执） |
| `/api/sre/intake/status` | GET | intake 状态 |
| `/api/sre/incidents` | GET | incident 列表（过滤 + 游标分页 + per-system ACL） |
| `/api/sre/incidents/{id}` | GET | incident 详情（`scope=full\|trace\|audit`） |

## 报障 intake 示例

```bash
curl -X POST http://localhost:9090/api/sre/intake/ops_webhook \
  -H 'Content-Type: application/json' \
  -d '{"system_id":"school-admin-system","summary":"...","severity":"P1"}'
```

## 查询示例

```bash
curl 'http://localhost:9090/api/sre/incidents?system_id=school-admin-system'
curl 'http://localhost:9090/api/sre/incidents/{id}?scope=full'
```

## 响应结构

incident 字段：`id`、`system_id`、`summary`、`severity`、`status`、`fingerprint`、`issue_ref`、`created_at` 等（详见 [[Data-Model]]）。
