# ThinkFlow 技术架构文档

> 版本：v2.0 | 最后更新：2026-04-06

## 一、架构总览

### 1.1 架构风格

采用 **模块化单体（Modular Monolith）** 架构。所有业务模块运行在同一个进程中，但每个模块拥有独立的代码目录、数据访问层和对外接口。模块间通过内部事件总线通信，禁止直接调用彼此的内部实现。

选择这种架构的原因：

- 团队早期规模小，微服务的运维成本不合理
- 模块边界清晰，未来任意模块可独立拆分为微服务
- 单体部署简化了开发、测试和调试流程
- 事件驱动的模块间通信为后续拆分奠定了基础

### 1.2 系统分层

```
┌─────────────────────────────────────────────────────┐
│                    客户端层 (Client)                  │
│  ┌──────────────────┐    ┌───────────────────────┐  │
│  │  教师端 SPA       │    │  学生端 SPA            │  │
│  │  (Vue 3 + Milkdown)│   │  (Vue 3 + md-renderer)│  │
│  └──────────────────┘    └───────────────────────┘  │
├─────────────────────────────────────────────────────┤
│                   API 网关层 (Gateway)                │
│         路由分发 / 认证鉴权 / 限流 / 日志             │
├─────────────────────────────────────────────────────┤
│                  业务服务层 (Service)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │ 内容模块  │ │ 提问引擎  │ │ 学习追踪  │ │ 标注   │ │
│  │ content  │ │ question │ │ tracking │ │ annot. │ │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘ │
│              ┌───────────────────┐                   │
│              │   事件总线 (EventBus)│                  │
│              └───────────────────┘                   │
├─────────────────────────────────────────────────────┤
│                   数据层 (Data)                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ PostgreSQL│  │  Redis   │  │  对象存储 (S3/OSS)│  │
│  │ 业务数据   │  │  缓存/队列│  │  文件/图片        │  │
│  └──────────┘  └──────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 1.3 关键设计决策

**为什么不用 VitePress 做学生端？**

VitePress 是构建时静态生成，每次内容变更都需要重新构建并部署。在教师频繁编辑的场景下，这会带来不可控的构建延迟和部署复杂度。更重要的是，学生端需要大量动态交互（标注、进度追踪、提问面板联动），这些功能在静态站点上实现既别扭又难以维护。

独立的 Vue SPA 通过 API 动态获取内容，教师发布后学生立即可见，动态功能自然集成，无需与静态站点生成器对抗。

**为什么需要后端服务？**

原方案追求"纯静态部署"，但以下需求无法纯前端解决：AI 提问生成需要调用大模型 API（密钥不能暴露在前端）、教师内容需要持久化存储和版本管理、多教师多课程的内容隔离、未来的数据分析和同步功能。

后端不意味着重量级——我们选择轻量级方案（Node.js/Fastify 或 Go），MVP 阶段可以部署在单台服务器上。

## 二、技术选型

### 2.1 前端

| 技术 | 用途 | 选型理由 |
|------|------|---------|
| Vue 3 + TypeScript | 前端框架 | 组合式 API 适合复杂交互，生态成熟，团队熟悉度高 |
| Vite | 构建工具 | 极快的 HMR，与 Vue 深度集成 |
| Milkdown | 教师端编辑器 | 基于 ProseMirror 的插件化 Markdown 编辑器，所见即所得体验优秀 |
| markdown-it + 自定义插件 | 学生端 Markdown 渲染 | 轻量、可扩展、渲染速度快 |
| Pinia | 状态管理 | Vue 3 官方推荐，TypeScript 支持好 |
| VueRouter | 路由 | 标准选择 |
| Dexie.js | IndexedDB 封装 | 学生端本地数据存储，API 简洁，支持响应式查询 |
| TailwindCSS | 样式方案 | 工具类优先，开发效率高，样式一致性好 |

### 2.2 后端

| 技术 | 用途 | 选型理由 |
|------|------|---------|
| Node.js + Fastify | HTTP 服务框架 | 高性能、插件化、TypeScript 原生支持 |
| TypeScript | 开发语言 | 前后端语言统一，类型共享，降低心智负担 |
| Prisma | ORM | 类型安全的数据库访问，迁移管理方便 |
| PostgreSQL | 主数据库 | 支持 JSONB、全文检索、成熟稳定 |
| Redis | 缓存 + 消息队列 | AI 任务队列、提问缓存、会话缓存 |
| BullMQ | 任务队列 | 基于 Redis，支持延迟任务、重试、优先级 |
| MinIO / 阿里云 OSS | 对象存储 | 图片和文件存储，本地开发用 MinIO，生产用云服务 |

### 2.3 AI 服务

| 技术 | 用途 | 选型理由 |
|------|------|---------|
| Anthropic Claude API / OpenAI API | 提问生成 | 按需选择，通过适配器模式切换，不绑定单一供应商 |
| LLM 适配器层 | 多供应商兼容 | 统一接口，底层可切换不同大模型 |

### 2.4 基础设施

| 技术 | 用途 | 选型理由 |
|------|------|---------|
| Docker + Docker Compose | 本地开发与部署 | 环境一致性，一键启动全套服务 |
| Nginx | 反向代理 + 静态资源 | 前端静态文件托管、API 反向代理 |
| GitHub Actions | CI/CD | 自动化测试、构建、部署 |
| Vitest | 单元测试 | 与 Vite 深度集成，速度快 |
| Playwright | E2E 测试 | 跨浏览器自动化测试 |

## 三、客户端架构

### 3.1 教师端

```
src/teacher/
├── views/                  # 页面组件
│   ├── EditorView.vue      # 编辑器主页面
│   ├── StructureView.vue   # 知识结构管理
│   ├── QuestionView.vue    # 提问管理
│   └── PublishView.vue     # 发布管理
├── components/
│   ├── editor/             # Milkdown 编辑器组件
│   ├── structure/          # 结构树组件
│   └── question/           # 提问管理组件
├── composables/            # 组合式函数
│   ├── useEditor.ts        # 编辑器逻辑
│   ├── useAutoSave.ts      # 自动保存
│   └── usePublish.ts       # 发布逻辑
├── stores/                 # Pinia 状态
└── api/                    # API 调用层
```

核心交互流程：编辑器内容变更 → 防抖触发自动保存（3s）→ 调用后端保存 API → 结构树自动重新解析标题层级 → 教师点击发布 → 后端创建发布版本 + 触发 AI 提问生成任务。

### 3.2 学生端

```
src/student/
├── views/
│   ├── HomeView.vue        # 首页/进度概览
│   ├── ReaderView.vue      # 阅读主页面（三栏布局）
│   └── AnnotationView.vue  # 标注汇总页面
├── components/
│   ├── navigation/         # 导航树组件
│   ├── content/            # 内容渲染组件
│   ├── question/           # 提问面板组件
│   └── annotation/         # 标注相关组件
├── composables/
│   ├── useReading.ts       # 阅读进度追踪
│   ├── useAnnotation.ts    # 标注管理
│   └── useLocalStorage.ts  # IndexedDB 操作
├── stores/
└── api/
```

学生端三栏布局：左侧导航树（可折叠，宽度 240px）、中间内容区（自适应）、右侧提问面板（可折叠，宽度 320px）。

本地数据策略：标注数据和学习进度使用 Dexie.js 存储在 IndexedDB 中。提供"导出数据"和"导入数据"功能，允许用户手动迁移。未来版本通过 CRDTs 或最后写入优先策略实现云端同步。

### 3.3 共享层

教师端和学生端共享以下代码：

```
src/shared/
├── types/                  # TypeScript 类型定义
├── utils/                  # 工具函数
├── components/             # 通用 UI 组件
└── constants/              # 常量定义
```

前端打包策略：教师端和学生端作为同一个 Vite 项目的两个入口点，分别构建。共享代码通过 tree-shaking 确保不会被无关入口引入。

## 四、后端架构

### 4.1 模块化结构

```
src/
├── app.ts                  # 应用入口，注册所有模块
├── shared/
│   ├── event-bus.ts        # 事件总线
│   ├── errors.ts           # 统一错误定义
│   └── middleware/         # 通用中间件
├── modules/
│   ├── content/            # 内容管理模块
│   │   ├── content.routes.ts
│   │   ├── content.service.ts
│   │   ├── content.repository.ts
│   │   ├── content.events.ts    # 本模块发出的事件定义
│   │   └── content.types.ts
│   ├── question/           # 提问引擎模块
│   │   ├── question.routes.ts
│   │   ├── question.service.ts
│   │   ├── question.repository.ts
│   │   ├── question.generator.ts  # AI 提问生成器
│   │   ├── question.events.ts
│   │   └── llm/
│   │       ├── adapter.ts         # LLM 适配器接口
│   │       ├── claude.adapter.ts
│   │       └── openai.adapter.ts
│   ├── tracking/           # 学习追踪模块（未来）
│   └── auth/               # 认证模块
├── infrastructure/
│   ├── database/           # Prisma 配置与迁移
│   ├── cache/              # Redis 封装
│   ├── queue/              # BullMQ 任务队列
│   └── storage/            # 对象存储封装
└── config/                 # 环境配置
```

### 4.2 模块间通信

模块间禁止直接 import 彼此的 service 或 repository。所有跨模块通信通过事件总线：

```typescript
// content.events.ts
export const ContentEvents = {
  PUBLISHED: 'content.published',       // 内容发布
  UPDATED: 'content.updated',           // 内容更新
  STRUCTURE_CHANGED: 'content.structure.changed',  // 结构变更
} as const;

// question 模块监听 content 模块的事件
eventBus.on(ContentEvents.PUBLISHED, async (payload) => {
  // 为新发布的知识点生成提问
  await questionService.generateForNodes(payload.changedNodeIds);
});
```

事件总线在单体架段使用内存实现（EventEmitter），未来拆分微服务时替换为 Redis Pub/Sub 或消息队列，业务代码不需要修改。

### 4.3 AI 提问生成流程

```
教师点击发布
    │
    ▼
内容模块保存发布版本
    │
    ▼
发出 content.published 事件
    │
    ▼
提问模块监听到事件
    │
    ▼
将生成任务推入 BullMQ 队列
    │
    ▼
Worker 从队列取出任务
    │
    ├─→ 检查知识点是否已有教师手动提问（有则跳过或补充）
    │
    ├─→ 加载教师配置的提问模板（无则用系统默认模板）
    │
    ├─→ 构造 Prompt = 知识点内容 + 模板 + 认知层级要求
    │
    ├─→ 调用 LLM 适配器生成提问
    │
    ├─→ 解析响应，入库，状态设为"待审核"
    │
    └─→ 生成完成，结果缓存到 Redis
```

失败重试策略：最多重试 3 次，指数退避（5s, 25s, 125s）。超过重试次数后标记为"生成失败"，教师可在管理面板手动触发重试。

## 五、部署架构

### 5.1 开发环境

使用 Docker Compose 一键启动全套服务：

```yaml
services:
  postgres:    # PostgreSQL 数据库
  redis:       # Redis 缓存/队列
  minio:       # MinIO 对象存储
  api:         # 后端服务（热重载）
  teacher-web: # 教师端前端（Vite dev server）
  student-web: # 学生端前端（Vite dev server）
```

### 5.2 生产环境（MVP 阶段）

MVP 阶段采用最简单的单服务器部署：

```
单台服务器（2核4G 起步）
├── Nginx（反向代理 + 静态文件托管）
│   ├── /teacher/* → 教师端静态文件
│   ├── /student/* → 学生端静态文件
│   └── /api/*     → 后端服务
├── Node.js 后端（PM2 管理进程）
├── PostgreSQL
├── Redis
└── MinIO（或直接用阿里云 OSS）
```

### 5.3 扩展阶段

当用户量增长后，可按需拆分：

- 前端静态资源迁移到 CDN
- 后端服务水平扩展（多实例 + 负载均衡）
- 数据库读写分离
- AI 生成任务的 Worker 独立部署，独立扩缩容
- 热门内容的提问结果缓存到 Redis，减少数据库压力

## 六、安全设计

### 6.1 认证与鉴权

- 教师端：基于 JWT 的认证，Token 过期时间 24h，支持 Refresh Token 续期
- 学生端 MVP 阶段：无需登录，通过分享链接直接访问教材内容。学生个人数据存本地
- 后续版本：学生端可选注册登录，启用云端同步

### 6.2 API 安全

- 所有 API 强制 HTTPS
- 教师端 API 需携带有效 JWT
- 学生端公开 API 限流：单 IP 100 次/分钟
- 文件上传：校验文件类型和大小，病毒扫描（生产环境）
- LLM API Key 仅存储在服务端环境变量中，绝不暴露给客户端
