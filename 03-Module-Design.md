# ThinkFlow 模块设计文档

> 版本：v2.0 | 最后更新：2026-04-06

## 一、模块全景

系统按业务域划分为以下模块，每个模块拥有独立的路由、服务层、数据访问层和事件定义。

```
┌─────────────────────────────────────────────────────────────┐
│                        API 网关层                            │
│              认证 / 限流 / 日志 / 路由分发                    │
├──────────┬──────────┬──────────┬──────────┬─────────────────┤
│  Auth    │ Content  │ Question │ Tracking │  Annotation     │
│  认证模块 │ 内容模块  │ 提问引擎  │ 学习追踪  │  标注模块       │
│          │          │          │          │                 │
│ ·注册登录 │ ·编辑管理 │ ·AI 生成  │ ·阅读进度 │  ·文本标注      │
│ ·JWT管理  │ ·结构解析 │ ·模板管理 │ ·进度统计 │  ·标签管理      │
│ ·权限控制 │ ·版本控制 │ ·审核流程 │ ·断点续读 │  ·汇总导出      │
│          │ ·文件导入 │ ·缓存策略 │          │                 │
│          │ ·发布管理 │          │          │                 │
├──────────┴──────────┴──────────┴──────────┴─────────────────┤
│                       事件总线 (EventBus)                     │
├─────────────────────────────────────────────────────────────┤
│                       基础设施层                              │
│         Database / Cache / Queue / Storage / Logger          │
└─────────────────────────────────────────────────────────────┘
```

模块间依赖规则：

- 所有模块可依赖基础设施层
- 模块间禁止直接 import，只能通过事件总线或共享类型通信
- Auth 模块是唯一被网关层直接调用的模块（用于鉴权中间件）
- 各模块只暴露 routes（路由注册函数）和 events（事件常量）给外部

## 二、Auth 模块（认证鉴权）

### 2.1 职责

管理教师账户的注册、登录、Token 生命周期和权限验证。学生端 MVP 阶段无需认证，此模块仅服务教师端。

### 2.2 对外接口

| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/v1/auth/register` | POST | 教师注册 |
| `/api/v1/auth/login` | POST | 教师登录，返回 JWT |
| `/api/v1/auth/refresh` | POST | 刷新 Token |
| `/api/v1/auth/profile` | GET | 获取当前教师信息 |
| `/api/v1/auth/profile` | PUT | 更新教师信息 |

### 2.3 核心逻辑

认证流程：邮箱 + 密码注册 → bcrypt 哈希存储 → 登录时签发 Access Token（24h）+ Refresh Token（7d）→ Access Token 过期后用 Refresh Token 续期。

权限模型 MVP 阶段极简：只有两个角色——教师（可编辑发布内容）和学生（只能阅读和标注）。后续可扩展为 RBAC。

### 2.4 发出的事件

| 事件名 | 触发时机 | Payload |
|--------|---------|---------|
| `auth.teacher.created` | 教师注册成功 | `{ teacherId, email }` |

### 2.5 扩展预留

- 第三方登录（OAuth2.0：GitHub、Google、微信）
- 多因素认证（MFA）
- 团队/组织管理

## 三、Content 模块（内容管理）

### 3.1 职责

管理教材内容的全生命周期：创建、编辑、自动保存、结构解析、版本控制、文件导入、发布分发。这是系统最核心的模块。

### 3.2 对外接口

| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/v1/courses` | POST | 创建课程 |
| `/api/v1/courses` | GET | 获取教师的课程列表 |
| `/api/v1/courses/:id` | GET | 获取课程详情 |
| `/api/v1/courses/:id` | PUT | 更新课程元信息 |
| `/api/v1/courses/:id` | DELETE | 删除课程 |
| `/api/v1/courses/:id/content` | GET | 获取课程 Markdown 内容 |
| `/api/v1/courses/:id/content` | PUT | 保存课程内容（自动保存调用） |
| `/api/v1/courses/:id/structure` | GET | 获取解析后的知识结构树 |
| `/api/v1/courses/:id/structure/sort` | PUT | 调整同级节点排序 |
| `/api/v1/courses/:id/nodes/:nodeId/tags` | PUT | 为知识点设置标签 |
| `/api/v1/courses/:id/import` | POST | 导入文件 |
| `/api/v1/courses/:id/publish` | POST | 发布课程 |
| `/api/v1/courses/:id/versions` | GET | 获取发布历史 |
| `/api/v1/courses/:id/versions/:versionId/rollback` | POST | 回滚到指定版本 |
| `/api/v1/public/courses/:id` | GET | 学生端：获取已发布的课程内容 |
| `/api/v1/public/courses/:id/structure` | GET | 学生端：获取已发布的知识结构树 |

### 3.3 核心逻辑

**结构解析引擎**：

内容模块包含一个 Markdown 结构解析器，负责从 Markdown 文本中提取标题层级并生成结构化的知识树。解析规则：

```
输入：Markdown 文本
处理：
  1. 使用 markdown-it 解析为 AST
  2. 提取所有 heading 节点，记录层级（h1-h6）、标题文本、在文档中的位置（行号）
  3. 按层级关系构建树形结构
  4. 为每个节点生成稳定的 ID（基于路径哈希，确保内容微调不会改变已有节点的 ID）
  5. 计算每个节点关联的内容范围（从当前标题到下一个同级或更高级标题之间的内容）
输出：KnowledgeNode[] 树形结构
```

ID 稳定性至关重要——知识点 ID 是提问、标注、进度数据的关联键。如果教师只是修改了某个知识点的正文内容而没有改标题，该知识点的 ID 不应变化，否则学生端的所有关联数据会失联。

**版本控制机制**：

采用快照式版本控制。每次发布时将当前完整的 Markdown 内容和解析后的结构树作为一个版本快照存入数据库。回滚操作就是将指定版本的快照覆盖为当前内容。

草稿与已发布版本分离：数据库中同时保存 `draft_content`（教师正在编辑的草稿）和 `published_content`（学生端可见的已发布内容）。保存操作更新草稿，发布操作将草稿复制到已发布。

**文件导入流程**：

```
上传文件 → 校验类型和大小
  ├── .md / .txt → 直接读取文本内容
  ├── .docx → 使用 mammoth 库转换为 Markdown
  └── .pdf → 使用 pdf-parse 提取文本，再格式化为 Markdown
转换结果加载到编辑器 → 教师手动调整格式 → 正常保存流程
```

### 3.4 发出的事件

| 事件名 | 触发时机 | Payload |
|--------|---------|---------|
| `content.saved` | 内容保存（含自动保存） | `{ courseId, teacherId }` |
| `content.published` | 内容发布 | `{ courseId, versionId, changedNodeIds[] }` |
| `content.structure.changed` | 知识结构变更 | `{ courseId, addedNodes[], removedNodes[], modifiedNodes[] }` |
| `content.rollback` | 版本回滚 | `{ courseId, targetVersionId }` |

### 3.5 监听的事件

无。Content 模块是事件的源头，不依赖其他模块的事件。

### 3.6 扩展预留

- 多人协同编辑（OT/CRDT）
- 内容模板市场（教师可发布/使用教材模板）
- Markdown 自定义语法扩展（如知识卡片、交互组件嵌入）
- 课程分组/系列管理

## 四、Question 模块（提问引擎）

### 4.1 职责

管理引导性提问的全生命周期：AI 生成、教师审核与编辑、模板管理、学生端提问分发。

### 4.2 对外接口

| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/v1/courses/:id/nodes/:nodeId/questions` | GET | 获取知识点的提问列表 |
| `/api/v1/courses/:id/nodes/:nodeId/questions` | POST | 教师手动添加提问 |
| `/api/v1/questions/:questionId` | PUT | 编辑提问 |
| `/api/v1/questions/:questionId` | DELETE | 删除提问 |
| `/api/v1/questions/:questionId/review` | PUT | 审核 AI 生成的提问 |
| `/api/v1/courses/:id/questions/pending` | GET | 获取待审核的提问列表 |
| `/api/v1/courses/:id/questions/regenerate` | POST | 手动触发重新生成 |
| `/api/v1/templates` | CRUD | 提问模板管理 |
| `/api/v1/templates/import` | POST | 导入模板 |
| `/api/v1/templates/export/:id` | GET | 导出模板 |
| `/api/v1/public/courses/:id/nodes/:nodeId/questions` | GET | 学生端：获取已审核通过的提问 |

### 4.3 核心逻辑

**AI 提问生成器**：

生成器是本模块的核心组件，负责将知识点内容转化为分层的引导性提问。

```
输入：
  - nodeContent: string      // 知识点的 Markdown 内容
  - nodeContext: string       // 上下文（父级知识点内容，用于关联性提问）
  - template?: QuestionTemplate  // 教师配置的提问模板
  - existingQuestions: Question[] // 已有的教师手动提问（避免重复）

处理：
  1. 选择模板：优先使用教师配置的学科模板，否则使用系统默认模板
  2. 构造 Prompt：
     - System Prompt：定义角色（教育提问设计师）、输出格式（JSON）、认知层级体系
     - User Prompt：注入知识点内容、上下文、模板要求、已有提问（用于去重）
  3. 调用 LLM 适配器
  4. 解析 JSON 响应为 Question[] 结构
  5. 对生成的提问去重（与已有提问语义去重，使用编辑距离 + 关键词重叠度）
  6. 每条提问状态设为 pending（待审核）

输出：Question[]（每条包含 content, reasoning, promptTemplate, cognitiveLevel）
```

**认知层级体系**：

| 层级 | 名称 | 提问目标 | 示例模板 |
|------|------|---------|---------|
| L1 | 定义澄清 | 确认学生理解基本概念 | "这个概念的核心定义是什么？它和 X 有什么区别？" |
| L2 | 原理推导 | 引导学生理解背后的逻辑 | "为什么要这样设计？如果不这样做会怎样？" |
| L3 | 边界探究 | 帮助学生理解适用范围 | "这个方法在什么条件下会失效？有哪些局限性？" |
| L4 | 关联拓展 | 建立知识之间的联系 | "这个概念和之前学的 X 有什么关系？能否用于 Y 场景？" |

**LLM 适配器**：

```typescript
// 适配器接口定义
interface LLMAdapter {
  readonly provider: string;
  generate(params: {
    systemPrompt: string;
    userPrompt: string;
    maxTokens: number;
    temperature: number;
  }): Promise<LLMResponse>;
}

// 使用工厂模式根据配置创建适配器
const adapter = LLMAdapterFactory.create(config.llm.provider);
```

支持的适配器：ClaudeAdapter（Anthropic）、OpenAIAdapter、OllamaAdapter（本地模型，用于开发调试）。通过环境变量 `LLM_PROVIDER` 切换。

**缓存策略**：

AI 生成的提问结果缓存在 Redis 中，key 为 `questions:{courseId}:{nodeId}:{contentHash}`。当知识点内容未变化时，学生端直接从缓存读取。内容变化（contentHash 改变）时缓存自动失效，触发重新生成。

### 4.4 发出的事件

| 事件名 | 触发时机 | Payload |
|--------|---------|---------|
| `question.generated` | AI 生成完成 | `{ courseId, nodeId, questionCount }` |
| `question.reviewed` | 教师审核提问 | `{ questionId, status }` |
| `question.generation.failed` | 生成失败 | `{ courseId, nodeId, error }` |

### 4.5 监听的事件

| 事件名 | 来源模块 | 处理逻辑 |
|--------|---------|---------|
| `content.published` | Content | 为新增/修改的知识点创建提问生成任务 |
| `content.structure.changed` | Content | 清理已删除知识点的提问数据，为新增节点创建生成任务 |

### 4.6 扩展预留

- 提问质量评分（基于学生使用数据反馈）
- 多语言提问生成
- 自定义认知层级体系（教师可定义自己的层级）
- 提问推荐算法（根据学生水平推荐合适层级的提问）

## 五、Tracking 模块（学习追踪）

### 5.1 职责

追踪学生的阅读进度，提供进度统计。MVP 阶段此模块主要运行在客户端（IndexedDB），后端仅提供数据同步接口预留。

### 5.2 客户端实现

学习追踪在 MVP 阶段是纯客户端模块，数据存储在 IndexedDB 中：

```typescript
// Dexie.js Schema
interface ReadingProgress {
  id: string;              // courseId:nodeId
  courseId: string;
  nodeId: string;
  status: 'unread' | 'reading' | 'completed';
  scrollPosition: number;  // 阅读位置百分比
  firstReadAt?: Date;
  lastReadAt: Date;
  totalReadingTime: number; // 累计阅读秒数
}
```

阅读状态判定逻辑：用户滚动到知识点内容区域 → 状态从 `unread` 变为 `reading`；内容区域 80% 以上被滚动过 → 状态变为 `completed`。用户可手动覆盖状态。

### 5.3 后端接口（预留）

| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/v1/sync/progress` | POST | 上传本地进度数据 |
| `/api/v1/sync/progress` | GET | 下载云端进度数据 |

### 5.4 扩展预留

- 云端进度同步
- 学习时长统计和可视化
- 教师端学情仪表盘（查看学生整体进度分布）
- 学习路径推荐

## 六、Annotation 模块（标注系统）

### 6.1 职责

管理学生的文本标注和自定义标签体系。与 Tracking 模块类似，MVP 阶段为纯客户端实现。

### 6.2 客户端实现

```typescript
// Dexie.js Schema
interface Annotation {
  id: string;               // 自动生成的 UUID
  courseId: string;
  nodeId: string;
  selectedText: string;     // 被选中的文本内容
  startOffset: number;      // 选区起始偏移
  endOffset: number;        // 选区结束偏移
  anchorSelector: string;   // CSS 选择器，用于定位到 DOM 节点
  tagIds: string[];         // 关联的标签 ID 列表
  createdAt: Date;
  updatedAt: Date;
}

interface Tag {
  id: string;
  name: string;
  color: string;            // 十六进制颜色值
  isSystem: boolean;        // 是否为系统预置标签
  sortOrder: number;
  createdAt: Date;
}
```

标注定位策略：使用 CSS 选择器 + 文本偏移量的组合定位标注位置。当内容更新导致 DOM 结构变化时，通过文本内容模糊匹配重新定位。定位失败的标注标记为"待修复"，用户在标注汇总页可以看到并手动重新定位。

### 6.3 后端接口（预留）

| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/v1/sync/annotations` | POST | 上传本地标注数据 |
| `/api/v1/sync/annotations` | GET | 下载云端标注数据 |
| `/api/v1/sync/tags` | POST | 上传标签配置 |
| `/api/v1/sync/tags` | GET | 下载标签配置 |

### 6.4 扩展预留

- 云端标注同步
- 标注共享（学生间共享标注，需教师授权）
- 标注统计（教师查看哪些内容被标注最多）
- AI 辅助标注推荐（自动建议可能需要标注的重点内容）

## 七、事件总线设计

### 7.1 接口定义

```typescript
interface EventBus {
  // 发布事件
  emit<T>(event: string, payload: T): void;

  // 订阅事件
  on<T>(event: string, handler: (payload: T) => Promise<void> | void): void;

  // 取消订阅
  off(event: string, handler: Function): void;
}
```

### 7.2 事件流全景

```
[Auth]                    [Content]                [Question]
  │                          │                        │
  │ auth.teacher.created     │                        │
  │─────────────────────────▶│ (可选：初始化示例课程)   │
  │                          │                        │
  │                          │ content.published      │
  │                          │───────────────────────▶│
  │                          │                        │ 触发 AI 生成
  │                          │                        │
  │                          │ content.structure      │
  │                          │   .changed             │
  │                          │───────────────────────▶│
  │                          │                        │ 清理/新增提问
  │                          │                        │
  │                          │                        │ question.generated
  │                          │◁───────────────────────│
  │                          │ (可选：通知教师审核)     │
```

### 7.3 实现策略

MVP 阶段使用 Node.js 内置的 EventEmitter，封装为统一的 EventBus 接口。所有事件处理器运行在同一进程中，是同步触发但异步执行（handler 返回 Promise）。

当系统需要拆分为微服务时，将 EventBus 实现替换为基于 Redis Pub/Sub 的版本。由于所有模块都通过 EventBus 接口通信，业务代码零修改。

## 八、模块扩展指南

### 8.1 添加新模块的标准流程

1. 在 `src/modules/` 下创建新目录，包含 `routes.ts`、`service.ts`、`repository.ts`、`events.ts`、`types.ts`
2. 在 `events.ts` 中定义模块发出的事件常量
3. 在 `service.ts` 中通过 `eventBus.on()` 订阅需要监听的事件
4. 在 `routes.ts` 中定义 API 路由并在 `app.ts` 注册
5. 编写单元测试和集成测试
6. 在本文档中添加模块设计说明

### 8.2 未来可能的模块

| 模块名 | 用途 | 触发条件 |
|--------|------|---------|
| Analytics | 学情分析与数据看板 | 用户量增长，教师需要了解学生学习情况 |
| Collaboration | 多教师协同编辑 | 多人团队共同维护同一课程 |
| Notification | 消息通知 | 需要通知教师审核提问、课程更新等 |
| Export | 内容导出 | 教师需要将课程导出为 PDF/ePub |
| Integration | 第三方集成 | 对接 LMS 系统（Moodle/Canvas）|
