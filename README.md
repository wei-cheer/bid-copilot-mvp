# bid-copilot-mvp

公司内部建筑工程 AI 投标辅助平台（MVP）。

## 技术栈
- 前端：Vue 3 + TypeScript + Vite
- 后端：Python + FastAPI + LangGraph
- 数据库：PostgreSQL + pgvector
- 文档与编辑：python-docx + ONLYOFFICE Docs 10.0（社区版）

## 本地启动
1. 启动基础设施：docker compose -f infra/docker-compose.yml up -d
2. 后续前后端启动说明随模块迭代补充。