# Deployment

## 前置条件

- Node **≥22**（源码构建）或 Docker（容器部署）
- 依赖仅 `js-yaml`

## 方式一：源码运行

```bash
cd apps/ai-sre-service
npm install
npm run typecheck
npm run build
npm start        # node dist/main.js → 0.0.0.0:9090
```

## 方式二：Docker Compose

```bash
docker compose -f infra/docker-compose.ai-sre.yml up -d
```

编排清单会本地构建源码镜像并配置健康检查。

## 接入一个系统（intake 启用）

1. 准备一份系统配置 profile（见 [[Configuration]]）。
2. 挂载到容器配置卷。
3. 验证 intake 通道：`POST /api/sre/intake/{channel}`。

## 冒烟自测

```bash
npm run test:intake   # intake 归一化 + triage 三分类
npm run test:query    # 查询 API
```

## 外部访问（测试环境 Coze 代理）

| 端点 | 外部 URL |
|------|---------|
| 健康检查 | `https://aade13aa-91de-4793-9a07-a613f42a5cc4.dev.coze.site/ai-sre/health` |
| 报障 intake | `POST …/ai-sre/api/sre/intake/ops_webhook` |

> 路由：Coze `/ai-sre/*` → nginx(:5000) `location /ai-sre/` → `127.0.0.1:9090`（前缀剥离）。

完整 runbook 见 [`docs/ai-sre/DEPLOY-AI-SRE.md`](https://github.com/jchu-hk/project-aisre/blob/main/docs/ai-sre/DEPLOY-AI-SRE.md)。
