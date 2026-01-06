---
inclusion: always
---

# Mora 项目开发规范

## 项目概述
Mora 是一款 AI 驱动的视频学习工具，包含 Video to Code 和 Deep Research 两大功能。

## 技术栈
- 前端: React + TypeScript + Vite + Tailwind CSS + AntV G6
- 后端: Python + FastAPI + Uvicorn
- AI: 智谱 GLM-4-flash, BibiGPT
- 数据库: Supabase (PostgreSQL)

## 代码规范

### Python 后端
- 使用 FastAPI 框架
- 异步函数优先
- 详细的日志输出格式: `HH:MM:SS [LEVEL] [session_id] message`
- API 端点统一前缀 `/api/`

### React 前端
- 函数组件 + Hooks
- TypeScript 严格模式
- Tailwind CSS 样式
- 组件文件使用 PascalCase

## 文档规范
- 所有模块需要对应的技术文档在 `docs/modules/`
- 开发进度记录在 `docs/PROGRESS.md`
- PRD 文档使用中文编写

## API 设计
- RESTful 风格
- 实时更新使用 SSE (Server-Sent Events)
- 错误响应包含 `error` 字段
