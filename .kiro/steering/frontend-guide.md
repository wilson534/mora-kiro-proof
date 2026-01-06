---
inclusion: fileMatch
fileMatchPattern: "**/*.tsx"
---

# 前端开发指南

## 页面结构
- `Home.tsx` - 首页，功能选择入口
- `Workspace.tsx` - Video to Code 工作区
- `Research.tsx` - Deep Research 知识图谱

## UI 设计规范
- 配色: 黑色主色 + 白色背景 + 蓝色强调色 (#2D8CFF)
- 圆角: 卡片 24px, 按钮 full/lg
- 阴影: shadow-sm / shadow-lg

## 组件库
- UI 基础组件: shadcn/ui
- 图表可视化: AntV G6
- 可调整大小: re-resizable

## SSE 事件处理
```typescript
// 事件类型
type SSEEvent = 'thought' | 'video' | 'code' | 'execution' | 'done' | 'error';
```

## 状态管理
- 使用 React useState/useEffect
- sessionStorage 缓存知识图谱数据
