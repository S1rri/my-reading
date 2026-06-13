# 我的书房（Lecture & Rêverie）— Claude Code 项目指引

## 项目简介

一个运行在 macOS 上的读书辅助单页 Web 应用。用户可以记录已读书籍和想读书籍、撰写读后感、按标签获得智能推荐。

- **目标用户**：不懂代码的 macOS 用户
- **交付物**：单个 HTML 文件（`我的书房.html`），双击在浏览器打开
- **技术栈**：纯前端 — HTML + CSS + 原生 JavaScript + localStorage

---

## 文件导航

### 标准文档（docs/）

| 文件 | 路径 | 说明 |
|------|------|------|
| 📋 需求文档 | [`docs/requirements.md`](docs/requirements.md) | 功能需求、非功能需求、用户故事 |
| 🔧 技术规范 | [`docs/technical-spec.md`](docs/technical-spec.md) | 技术选型、数据模型、架构设计、函数清单 |
| 🎨 设计规范 | [`docs/design-spec.md`](docs/design-spec.md) | 12 色色板、字体系统、圆角/间距/阴影、组件规范 |
| 📅 执行计划 | [`docs/execution-plan.md`](docs/execution-plan.md) | 7 阶段分步实施计划（含验证标准） |

### 开发日志（dev-logs/）

| 文件 | 说明 |
|------|------|
| [`dev-logs/2026-06-13.md`](dev-logs/2026-06-13.md) | 2026-06-13 开发日志 |

每天结束后自动/手动创建 `dev-logs/YYYY-MM-DD.md`，记录当日完成事项和待办。

### 主应用

| 文件 | 说明 |
|------|------|
| `我的书房.html` | **主应用文件**（尚未创建） |

---

## 工作约定

### 开发节奏
1. **分阶段执行**，严格遵循 [`docs/execution-plan.md`](docs/execution-plan.md)
2. **每阶段独立验证**，确认功能正常后再进入下一阶段
3. **不一口气做太多**，保证项目稳定安全推进
4. **每步操作前先更新 TodoWrite**

### 代码风格
- 所有代码写在单个 `我的书房.html` 中（内嵌 CSS + JS）
- CSS 使用 `:root` 变量统一管理色值
- JavaScript 使用 `'use strict'` 隐含模式，函数命名清晰
- 中文注释，匹配目标用户语言

### 每次对话后的收尾
1. 更新当日 `dev-logs/YYYY-MM-DD.md`（记录完成和待办）
2. 更新 TodoWrite 状态
3. 如完成一个阶段，在日志中标注 ✅

### 测试要求
- 每个阶段完成后，在 Chrome 和 Safari 中验证
- 重点验证：数据持久化（刷新不丢失）、模态框开关、CRUD 完整流程

---

## 关键约束

- ⚠️ **不引入框架**（无 React/Vue/jQuery）
- ⚠️ **不引入构建工具**（无 webpack/vite/npm）
- ⚠️ **不依赖服务端**（纯离线可用，首次 Google Font 加载除外）
- ⚠️ **localStorage 上限约 5MB**，封面图片需 Canvas 压缩至 300px 宽
- ⚠️ 清除浏览器数据会导致所有书籍数据丢失

---

## 当前状态

- **阶段 0**：已完成（docs/、dev-logs/、CLAUDE.md）
- **阶段 1**：待开始（HTML 骨架 + CSS 样式系统）
- **主应用文件**：尚未创建

---

> 最后更新：2026-06-13
