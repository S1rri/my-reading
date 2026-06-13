# 读书辅助软件 — 技术规范

## 技术选型

### 整体架构：纯前端单文件应用

| 维度 | 选择 | 理由 |
|------|------|------|
| 运行方式 | 浏览器直接打开 HTML | 用户无需安装任何环境 |
| UI 框架 | 无框架，原生 JS | 项目规模小，无需 React/Vue |
| 样式方案 | 原生 CSS（CSS 变量） | 零依赖，维护简单 |
| 数据存储 | `localStorage` | 浏览器内置，离线可用 |
| 图片处理 | Canvas 压缩 + Base64 | 控制存储体积（~5MB 上限） |
| 字体 | Google Fonts CDN | 仅 Playfair Display，首屏加载 |

### 文件结构

```
/Users/apple/测试/
├── docs/
│   ├── requirements.md      # 需求文档
│   ├── technical-spec.md    # 本文件 — 技术规范
│   ├── design-spec.md       # 设计规范（配色、字体、组件）
│   └── execution-plan.md    # 分阶段执行计划
├── dev-logs/                # 开发日志文件夹
│   └── 2026-06-13.md        # 每日开发日志
├── CLAUDE.md                # Claude Code 项目指引
└── 我的书房.html            # 主应用（单文件）
```

## 数据模型

### 存储键名

`localStorage` key: `myStudy_books`

### 书籍对象结构

```javascript
{
  id: "b_lxv3f2k_a1b2c",    // string  — 唯一标识（时间戳+随机数生成）
  title: "百年孤独",          // string  — 书名（必填）
  author: "加西亚·马尔克斯",   // string  — 作者（选填，默认"未知作者"）
  tags: ["小说", "文学"],     // string[]— 分类标签（选填）
  cover: "data:image/...",   // string  — 封面图 base64（选填，最大 300px 宽）
  status: "read" | "wish",   // string  — 状态：已读 / 想读
  readingDates: [            // string[]— 阅读日期数组 ISO 格式
    "2024-01-15",
    "2024-03-20"
  ],
  notes: "很震撼...",        // string  — 读后感（选填，支持换行）
  isRecommended: false,      // boolean — 是否手动加入推荐列表
  createdAt: "2024-01-10"    // string  — 创建日期
}
```

### 预设标签

`['小说', '文学', '历史', '哲学', '心理学', '科幻', '传记', '经济', '科普', '诗歌', '散文', '艺术', '社会', '游记', '悬疑']`

用户可在预设标签中选择，也可通过编辑功能自行修改任意文本标签。

## 应用架构

### 页面路由（基于 div 显隐的单页路由）

```
侧边栏                       主内容区
┌──────────┐               ┌─────────────────────────┐
│ 📊 概览   │  ←──────→     │ page-home               │
│ 📚 书架   │               │ page-bookshelf          │
│ ⭐ 推荐   │               │ page-recommend          │
│ 🔍 搜索   │               │ page-search             │
│ ──────── │               │ page-detail (动态)       │
│ ➕ 添加   │               └─────────────────────────┘
└──────────┘
```

- 通过 `navigate(page, data?)` 函数统一管理页面切换
- 当前页面状态记录在 `currentPage` 变量
- 每次 `navigate` 先隐藏所有 `.page` 再显示目标 `.page`

### 核心函数清单

| 分类 | 函数名 | 职责 |
|------|--------|------|
| **数据层** | `loadBooks()` | 从 localStorage 读取 |
| | `saveBooks(books)` | 写入 localStorage |
| | `genId()` | 生成唯一 ID |
| **导航** | `navigate(page, data?)` | 页面路由切换 |
| **渲染** | `renderHome()` | 首页概览 |
| | `renderBookshelf(tab)` | 书架（已读/想读） |
| | `renderRecommend()` | 推荐书单 |
| | `renderSearch(query)` | 搜索结果 |
| | `renderDetail(bookId)` | 书籍详情 |
| | `createBookCard(book)` | 书籍卡片组件 |
| **模态框** | `showAddModal(status?)` | 添加弹窗 |
| | `showEditModal(bookId)` | 编辑弹窗 |
| | `showBookForm(title, book?, status?)` | 通用表单 |
| | `closeModal()` | 关闭弹窗 |
| **操作** | `showDeleteConfirm(bookId)` | 删除确认 |
| | `doDelete()` | 执行删除 |
| | `toggleRecommend(bookId)` | 切换推荐标记 |
| | `removeReadingDate(bookId, idx)` | 删除阅读日期 |
| | `addReadingDatePrompt(bookId)` | 添加阅读日期 |

### 推荐算法

```
1. 统计所有已读书籍的标签频次
2. 取频次最高的 5 个标签
3. 在想读书单中查找匹配这些标签的书籍
4. 排除已在「手动推荐」中的书籍
5. 展示结果
```

## 依赖项

| 依赖 | 用途 | 加载方式 |
|------|------|----------|
| Playfair Display 字体 | 标题字体（衬线体） | Google Fonts CDN |
| 无其他外部依赖 | — | — |

## 浏览器兼容性

- 目标浏览器：macOS 上的 Chrome / Safari / Edge / Firefox 最新两个大版本
- 使用的 API 均为 W3C 标准：`localStorage`、`FileReader`、`Canvas`、CSS Variables、Flexbox/Grid

---

> 文档版本：v1.0 | 创建日期：2026-06-13
