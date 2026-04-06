# ThinkFlow 数据模型文档

> 版本：v2.0 | 最后更新：2026-04-06

## 一、数据存储策略

系统采用**服务端 + 客户端混合存储**策略：

- 服务端（PostgreSQL）：教师账户、课程内容、知识结构、提问数据、提问模板、发布版本
- 客户端（IndexedDB）：学生标注、标签、学习进度
- 缓存层（Redis）：提问结果缓存、会话缓存、任务队列

这种设计的核心原则是：**生产侧数据（教师创建的内容）存服务端，消费侧数据（学生个人化数据）存客户端**。两侧通过内容 ID 关联，互不影响。

## 二、服务端数据模型（PostgreSQL）

### 2.1 实体关系图

```
┌──────────┐     1:N     ┌──────────┐     1:N     ┌───────────────┐
│ Teacher  │────────────▶│  Course  │────────────▶│ KnowledgeNode │
│          │             │          │             │               │
│ id       │             │ id       │             │ id            │
│ email    │             │ teacherId│             │ courseId       │
│ password │             │ title    │             │ parentId      │
│ name     │             │ draft    │             │ title         │
│          │             │ published│             │ level (h1-h6) │
│          │             │ status   │             │ contentRange  │
│          │             │          │             │ tags[]        │
└──────────┘             └──────────┘             │ sortOrder     │
                              │                   └───────────────┘
                              │ 1:N                      │ 1:N
                              ▼                          ▼
                     ┌──────────────┐           ┌──────────────┐
                     │CourseVersion │           │   Question   │
                     │              │           │              │
                     │ id           │           │ id           │
                     │ courseId     │           │ nodeId       │
                     │ versionNum  │           │ content      │
                     │ content     │           │ reasoning    │
                     │ structure   │           │ promptTpl    │
                     │ publishedAt │           │ cogLevel     │
                     └──────────────┘           │ source       │
                                                │ status       │
                                                │ sortOrder    │
                                                └──────────────┘

┌────────────────┐
│QuestionTemplate│
│                │
│ id             │
│ teacherId      │
│ name           │
│ subject        │
│ knowledgeType  │
│ framework      │
│ cogLevels      │
└────────────────┘
```

### 2.2 表结构定义

#### teachers（教师表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 主键 |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 登录邮箱 |
| password_hash | VARCHAR(255) | NOT NULL | bcrypt 哈希密码 |
| name | VARCHAR(100) | NOT NULL | 显示名称 |
| avatar_url | VARCHAR(500) | NULLABLE | 头像 URL |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | 注册时间 |
| updated_at | TIMESTAMP | NOT NULL | 更新时间 |

索引：`UNIQUE INDEX idx_teachers_email ON teachers(email)`

#### courses（课程表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 主键 |
| teacher_id | UUID | FK → teachers.id, NOT NULL | 所属教师 |
| title | VARCHAR(200) | NOT NULL | 课程标题 |
| description | TEXT | NULLABLE | 课程简介 |
| cover_url | VARCHAR(500) | NULLABLE | 封面图 URL |
| draft_content | TEXT | NOT NULL, DEFAULT '' | 草稿 Markdown 内容 |
| published_content | TEXT | NULLABLE | 已发布的 Markdown 内容 |
| published_structure | JSONB | NULLABLE | 已发布的结构树 JSON |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'draft' | draft / published / archived |
| current_version | INTEGER | NOT NULL, DEFAULT 0 | 当前发布版本号 |
| last_saved_at | TIMESTAMP | NULLABLE | 最后保存时间 |
| last_published_at | TIMESTAMP | NULLABLE | 最后发布时间 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL | 更新时间 |

索引：

- `INDEX idx_courses_teacher ON courses(teacher_id)`
- `INDEX idx_courses_status ON courses(status)`

设计说明：`draft_content` 和 `published_content` 分离存储，确保教师编辑过程中学生端内容不受影响。发布操作就是将 `draft_content` 复制到 `published_content`。

#### knowledge_nodes（知识点表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(64) | PK | 稳定 ID（基于标题路径哈希） |
| course_id | UUID | FK → courses.id, NOT NULL | 所属课程 |
| parent_id | VARCHAR(64) | FK → knowledge_nodes.id, NULLABLE | 父节点 ID |
| title | VARCHAR(500) | NOT NULL | 节点标题 |
| heading_level | SMALLINT | NOT NULL | 标题层级（1-6） |
| content_start_line | INTEGER | NOT NULL | 内容起始行号 |
| content_end_line | INTEGER | NOT NULL | 内容结束行号 |
| tags | JSONB | NOT NULL, DEFAULT '[]' | 教师标签（重点/难点等） |
| sort_order | INTEGER | NOT NULL, DEFAULT 0 | 同级排序 |
| version | INTEGER | NOT NULL | 所属发布版本号 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | |
| updated_at | TIMESTAMP | NOT NULL | |

索引：

- `INDEX idx_nodes_course ON knowledge_nodes(course_id)`
- `INDEX idx_nodes_parent ON knowledge_nodes(parent_id)`
- `INDEX idx_nodes_course_version ON knowledge_nodes(course_id, version)`

设计说明：ID 的稳定性是关键设计点。ID 生成算法：对知识点的"根路径"（从根节点到当前节点的标题序列）做 SHA-256 哈希取前 16 位。这样只要标题不变，ID 就不变，即使内容正文修改也不会影响 ID。

#### course_versions（课程版本表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 主键 |
| course_id | UUID | FK → courses.id, NOT NULL | 所属课程 |
| version_number | INTEGER | NOT NULL | 版本号（递增） |
| content_snapshot | TEXT | NOT NULL | Markdown 内容快照 |
| structure_snapshot | JSONB | NOT NULL | 结构树快照 |
| change_summary | TEXT | NULLABLE | 变更摘要（教师填写） |
| published_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | 发布时间 |

索引：

- `UNIQUE INDEX idx_versions_course_num ON course_versions(course_id, version_number)`

#### questions（提问表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 主键 |
| course_id | UUID | FK → courses.id, NOT NULL | 所属课程 |
| node_id | VARCHAR(64) | FK → knowledge_nodes.id, NOT NULL | 关联知识点 |
| content | TEXT | NOT NULL | 提问内容 |
| reasoning | TEXT | NOT NULL | 逻辑说明（为什么要问这个） |
| prompt_template | TEXT | NOT NULL | 标准化 AI 提示词 |
| cognitive_level | VARCHAR(20) | NOT NULL | 认知层级：L1/L2/L3/L4 |
| source | VARCHAR(20) | NOT NULL | 来源：manual（教师手动）/ ai（AI 生成） |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'pending' | pending / approved / rejected |
| sort_order | INTEGER | NOT NULL, DEFAULT 0 | 展示排序（教师手动提问排前面） |
| generated_by | VARCHAR(50) | NULLABLE | AI 生成时的模型标识 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | |
| updated_at | TIMESTAMP | NOT NULL | |

索引：

- `INDEX idx_questions_node ON questions(course_id, node_id)`
- `INDEX idx_questions_status ON questions(status)`
- `INDEX idx_questions_node_status ON questions(node_id, status)` — 学生端查询用

#### question_templates（提问模板表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 主键 |
| teacher_id | UUID | FK → teachers.id, NOT NULL | 所属教师 |
| name | VARCHAR(200) | NOT NULL | 模板名称 |
| subject | VARCHAR(100) | NOT NULL | 适用学科 |
| knowledge_type | VARCHAR(50) | NOT NULL | 适用知识类型：concept/principle/method/case |
| framework | JSONB | NOT NULL | 提问框架定义 |
| cognitive_levels | JSONB | NOT NULL | 各层级的提问角度模板 |
| is_shared | BOOLEAN | NOT NULL, DEFAULT FALSE | 是否公开共享 |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | |
| updated_at | TIMESTAMP | NOT NULL | |

索引：

- `INDEX idx_templates_teacher ON question_templates(teacher_id)`
- `INDEX idx_templates_subject ON question_templates(subject)`

`framework` 字段 JSONB 示例：

```json
{
  "description": "适用于计算机科学中的算法概念类知识",
  "contextRequirement": "需要包含算法的定义、复杂度、应用场景",
  "questionAngles": {
    "L1": ["定义的精确表述", "与相似概念的区分"],
    "L2": ["时间复杂度的推导过程", "为什么选择这种数据结构"],
    "L3": ["最坏情况分析", "输入规模的实际限制"],
    "L4": ["与其他算法的对比", "在工程中的实际应用"]
  }
}
```

## 三、客户端数据模型（IndexedDB via Dexie.js）

### 3.1 Schema 定义

```typescript
import Dexie, { Table } from 'dexie';

interface Annotation {
  id: string;               // UUID
  courseId: string;
  nodeId: string;
  selectedText: string;
  startOffset: number;
  endOffset: number;
  anchorSelector: string;   // 用于 DOM 定位的 CSS 选择器
  tagIds: string[];
  createdAt: Date;
  updatedAt: Date;
}

interface Tag {
  id: string;               // UUID
  name: string;
  color: string;            // 如 '#FF6B6B'
  icon?: string;            // 可选的 emoji 图标
  isSystem: boolean;        // 预置标签不可删除
  sortOrder: number;
  createdAt: Date;
}

interface ReadingProgress {
  id: string;               // courseId:nodeId
  courseId: string;
  nodeId: string;
  status: 'unread' | 'reading' | 'completed';
  scrollPercent: number;    // 0-100
  firstReadAt?: Date;
  lastReadAt: Date;
  totalSeconds: number;     // 累计阅读时长
}

interface UserPreference {
  key: string;              // 如 'lastCourse', 'lastNode', 'fontSize'
  value: string;
}

class ThinkFlowDB extends Dexie {
  annotations!: Table<Annotation>;
  tags!: Table<Tag>;
  readingProgress!: Table<ReadingProgress>;
  preferences!: Table<UserPreference>;

  constructor() {
    super('thinkflow');
    this.version(1).stores({
      annotations: 'id, courseId, nodeId, *tagIds, createdAt',
      tags: 'id, name, sortOrder',
      readingProgress: 'id, courseId, [courseId+status]',
      preferences: 'key',
    });
  }
}
```

### 3.2 预置数据

系统首次加载时自动创建预置标签：

```json
[
  { "id": "sys-important", "name": "重要", "color": "#FF6B6B", "isSystem": true, "sortOrder": 0 },
  { "id": "sys-question", "name": "疑问", "color": "#4ECDC4", "isSystem": true, "sortOrder": 1 },
  { "id": "sys-review", "name": "待复习", "color": "#FFE66D", "isSystem": true, "sortOrder": 2 },
  { "id": "sys-mastered", "name": "已掌握", "color": "#95E1D3", "isSystem": true, "sortOrder": 3 }
]
```

### 3.3 数据导入导出格式

导出为 JSON 文件，包含所有客户端数据：

```json
{
  "version": "1.0",
  "exportedAt": "2026-04-06T12:00:00Z",
  "data": {
    "annotations": [...],
    "tags": [...],
    "readingProgress": [...],
    "preferences": [...]
  }
}
```

导入时执行合并策略：以 `id` 为键，已存在的记录取 `updatedAt` 更新的版本，不存在的直接插入。

## 四、Redis 缓存设计

### 4.1 Key 命名规范

统一前缀 `tf:`，模块名缩写作为第二段，冒号分隔层级：

| Key 模式 | 用途 | TTL |
|----------|------|-----|
| `tf:q:{courseId}:{nodeId}:{contentHash}` | 提问结果缓存 | 7 天 |
| `tf:pub:{courseId}` | 已发布内容缓存 | 1 天（发布时主动失效） |
| `tf:struct:{courseId}` | 已发布结构树缓存 | 1 天（发布时主动失效） |
| `tf:auth:{refreshToken}` | Refresh Token | 7 天 |
| `tf:rate:{ip}` | API 限流计数器 | 1 分钟 |

### 4.2 缓存失效策略

- 内容发布时：主动删除 `tf:pub:{courseId}` 和 `tf:struct:{courseId}`
- 提问审核时：主动删除 `tf:q:{courseId}:{nodeId}:*`
- 所有缓存设置 TTL 兜底，避免缓存不一致

## 五、数据迁移策略

### 5.1 服务端迁移

使用 Prisma Migrate 管理数据库 schema 变更。所有变更通过迁移脚本执行，禁止手动修改数据库结构。

```bash
# 创建迁移
npx prisma migrate dev --name add_question_template

# 应用迁移（生产）
npx prisma migrate deploy
```

### 5.2 客户端迁移

Dexie.js 支持版本化的 schema 升级。当客户端数据结构需要变更时，递增版本号并提供升级函数：

```typescript
this.version(2).stores({
  annotations: 'id, courseId, nodeId, *tagIds, createdAt, updatedAt',
}).upgrade(tx => {
  // 为已有记录补充 updatedAt 字段
  return tx.table('annotations').toCollection().modify(ann => {
    ann.updatedAt = ann.updatedAt || ann.createdAt;
  });
});
```
