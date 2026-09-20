# Data Model

记录层采用**自包含嵌入式 SQLite**（对齐 #372 定案 D），零运维、单文件、随产品独立交付。

## 核心表

| 表 | 说明 |
|----|------|
| `sre_incidents` | 归一化后的报障 / 检测事件（incident） |
| `sre_lifecycle_*` | 生命周期状态机账本（observability） |

## incident 生命周期状态

`reported → triage → accepted_in_progress → investigating → closed`

含 `suppressed`（抑制）/ `explicit_reopen`（重开）等 trigger。

## lifecycle trigger

`intake_normalize` · `intake_received` · `detector` · `triage_new` · `triage_merge` · `triage_known_issue` · `investigation_start` · `investigation_pause` · `fix_verify` · `manual_close` · `suppressed` · `explicit_reopen` · `issue_state_sync`

## incident 字段（要点）

`id` · `system_id` · `summary` · `severity` · `status` · `fingerprint`（去重） · `issue_ref`（真相源关联） · `reporter_contact` · `created_at` / `updated_at`

## 迁移

- `db/migrations/0001_sre_incidents.sql`
- `db/migrations/0002_sre_lifecycle_observability.sql`

完整 schema / 字段字典见：
- [`docs/ai-sre/DB-SCHEMA.md`](https://github.com/jchu-hk/project-aisre/blob/main/docs/ai-sre/DB-SCHEMA.md)
- [`docs/ai-sre/DATA-DICTIONARY.md`](https://github.com/jchu-hk/project-aisre/blob/main/docs/ai-sre/DATA-DICTIONARY.md)
