---
inclusion: fileMatch
fileMatchPattern: "**/*.py"
---

# AI 集成开发指南

## 智谱 GLM API
- 模型: glm-4-flash
- 用途: 代码生成、知识图谱生成、节点对话
- 配置: `backend/.env` 中的 `ZHIPU_API_KEY`

## BibiGPT API
- 用途: 视频字幕提取
- 支持平台: B站、抖音、YouTube
- 配置: `backend/.env` 中的 `BIBIGPT_API_KEY`

## E2B Sandbox
- 用途: 安全执行生成的代码
- 配置: `backend/.env` 中的 `E2B_API_KEY`

## Prompt 优化要点
- 添加 AI 产品/公司对照表避免歧义
- 明确输出格式要求 (JSON)
- 限制代码生成为可独立运行的脚本
