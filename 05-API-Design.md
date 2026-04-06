# ThinkFlow API 接口文档

> 版本：v2.0 | 最后更新：2026-04-06

## 一、通用规范

### 1.1 基础信息

- Base URL：`https://api.thinkflow.dev/api/v1`
- 协议：HTTPS
- 数据格式：JSON（Content-Type: application/json）
- 认证方式：Bearer Token（教师端 API）
- API 版本：通过 URL 路径管理（`/api/v1/`、`/api/v2/`）

### 1.2 认证

教师端 API 在请求头中携带 JWT：

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

学生端公开 API（`/api/v1/public/`）无需认证，但受限流保护。

### 1.3 统一响应格式

成功响应：

```json
{
  "code": 0,
  "data": { ... },
  "message": "success"
}
```

分页响应：

```json
{
  "code": 0,
  "data": {
    "items": [ ... ],
    "total": 100,
    "page": 1,
    "pageSize": 20
  },
  "message": "success"
}
```

错误响应：

```json
{
  "code": 40001,
  "data": null,
  "message": "参数校验失败",
  "errors": [
    { "field": "email", "message": "邮箱格式不正确" }
  ]
}
```

### 1.4 错误码体系

| 范围 | 模块 | 说明 |
|------|------|------|
| 10000-19999 | Auth | 认证相关错误 |
| 20000-29999 | Content | 内容管理相关错误 |
| 30000-39999 | Question | 提问引擎相关错误 |
| 40000-49999 | 通用 | 参数校验、服务器错误等 |

常用错误码：

| 错误码 | HTTP 状态码 | 说明 |
|--------|------------|------|
| 10001 | 401 | Token 过期 |
| 10002 | 401 | Token 无效 |
| 10003 | 403 | 无权限访问 |
| 10004 | 409 | 邮箱已注册 |
| 20001 | 404 | 课程不存在 |
| 20002 | 400 | 内容格式不合法 |
| 20003 | 400 | 文件类型不支持 |
| 20004 | 400 | 文件超过大小限制 |
| 20005 | 409 | 课程正在发布中，请稍后再试 |
| 30001 | 404 | 提问不存在 |
| 30002 | 400 | 认知层级不合法 |
| 30003 | 503 | AI 服务暂时不可用 |
| 40001 | 400 | 参数校验失败 |
| 40002 | 429 | 请求过于频繁 |
| 40003 | 500 | 服务器内部错误 |

### 1.5 分页与排序

分页参数通过 Query String 传递：

- `page`：页码，从 1 开始，默认 1
- `pageSize`：每页数量，默认 20，最大 100
- `sort`：排序字段，如 `createdAt`
- `order`：排序方向，`asc` 或 `desc`，默认 `desc`

## 二、Auth 模块 API

### POST /auth/register

教师注册。

请求体：

```json
{
  "email": "teacher@example.com",
  "password": "SecureP@ss123",
  "name": "张老师"
}
```

校验规则：email 必须合法格式；password 至少 8 位，包含大小写字母和数字；name 1-100 字符。

响应（200）：

```json
{
  "code": 0,
  "data": {
    "teacherId": "550e8400-e29b-41d4-a716-446655440000",
    "email": "teacher@example.com",
    "name": "张老师",
    "accessToken": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 86400
  }
}
```

### POST /auth/login

教师登录。

请求体：

```json
{
  "email": "teacher@example.com",
  "password": "SecureP@ss123"
}
```

响应（200）：

```json
{
  "code": 0,
  "data": {
    "teacherId": "550e8400-e29b-41d4-a716-446655440000",
    "accessToken": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 86400
  }
}
```

### POST /auth/refresh

刷新 Access Token。

请求体：

```json
{
  "refreshToken": "eyJ..."
}
```

响应（200）：

```json
{
  "code": 0,
  "data": {
    "accessToken": "eyJ...",
    "expiresIn": 86400
  }
}
```

## 三、Content 模块 API

### POST /courses

创建课程。需教师认证。

请求体：

```json
{
  "title": "数据结构与算法",
  "description": "计算机科学核心课程"
}
```

响应（201）：

```json
{
  "code": 0,
  "data": {
    "id": "course-uuid",
    "title": "数据结构与算法",
    "description": "计算机科学核心课程",
    "status": "draft",
    "createdAt": "2026-04-06T10:00:00Z"
  }
}
```

### GET /courses

获取当前教师的课程列表。需教师认证。

Query 参数：`page`, `pageSize`, `status`（可选筛选）

响应（200）：

```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": "course-uuid",
        "title": "数据结构与算法",
        "status": "published",
        "currentVersion": 3,
        "lastPublishedAt": "2026-04-05T18:00:00Z",
        "nodeCount": 45
      }
    ],
    "total": 5,
    "page": 1,
    "pageSize": 20
  }
}
```

### PUT /courses/:id/content

保存课程内容（草稿）。教师端编辑器自动保存时调用。需教师认证。

请求体：

```json
{
  "content": "# 第一章 绑定分析\n\n## 1.1 概述\n\n..."
}
```

响应（200）：

```json
{
  "code": 0,
  "data": {
    "savedAt": "2026-04-06T10:05:30Z",
    "contentHash": "a1b2c3d4"
  }
}
```

### GET /courses/:id/structure

获取课程的知识结构树。需教师认证。

响应（200）：

```json
{
  "code": 0,
  "data": {
    "nodes": [
      {
        "id": "node-hash-001",
        "title": "第一章 绑定分析",
        "level": 2,
        "tags": ["重点"],
        "sortOrder": 0,
        "children": [
          {
            "id": "node-hash-002",
            "title": "1.1 概述",
            "level": 3,
            "tags": [],
            "sortOrder": 0,
            "children": []
          }
        ]
      }
    ]
  }
}
```

### POST /courses/:id/import

导入文件。需教师认证。使用 `multipart/form-data`。

请求参数：

- `file`：上传的文件（支持 .md, .txt, .docx, .pdf）

响应（200）：

```json
{
  "code": 0,
  "data": {
    "content": "# 导入的内容\n\n这是从文件中解析出的 Markdown 内容...",
    "originalFormat": "docx",
    "warnings": ["部分图片无法导入，请手动添加"]
  }
}
```

### POST /courses/:id/publish

发布课程。需教师认证。

请求体：

```json
{
  "changeSummary": "更新了第三章的内容，新增排序算法章节"
}
```

响应（200）：

```json
{
  "code": 0,
  "data": {
    "versionNumber": 4,
    "publishedAt": "2026-04-06T10:30:00Z",
    "changedNodes": {
      "added": ["node-hash-new1"],
      "modified": ["node-hash-003", "node-hash-005"],
      "removed": []
    },
    "questionGenerationTaskId": "task-uuid"
  }
}
```

### GET /public/courses/:id

学生端：获取已发布的课程信息和内容。无需认证。

响应（200）：

```json
{
  "code": 0,
  "data": {
    "id": "course-uuid",
    "title": "数据结构与算法",
    "description": "计算机科学核心课程",
    "teacherName": "张老师",
    "content": "# 第一章...",
    "version": 4,
    "publishedAt": "2026-04-06T10:30:00Z"
  }
}
```

### GET /public/courses/:id/structure

学生端：获取已发布的知识结构树。无需认证。

响应格式同教师端 `/courses/:id/structure`，但只返回已发布版本的结构。

## 四、Question 模块 API

### GET /courses/:id/nodes/:nodeId/questions

获取知识点的提问列表。教师端返回所有状态的提问；学生端（public）只返回 approved 的。

教师端响应（200）：

```json
{
  "code": 0,
  "data": {
    "items": [
      {
        "id": "question-uuid-1",
        "content": "快速排序的核心思想是什么？它与归并排序的分治策略有什么本质区别？",
        "reasoning": "这个问题帮助学生区分两种分治策略的不同：快排是先分区再递归（划分驱动），归并是先递归再合并（合并驱动）。理解这个区别是掌握分治思想的关键。",
        "promptTemplate": "我正在学习排序算法。请引导我思考：快速排序的核心思想是什么？它与归并排序的分治策略有什么本质区别？请不要直接给我答案，而是通过追问帮助我自己推导出结论。",
        "cognitiveLevel": "L2",
        "source": "manual",
        "status": "approved",
        "sortOrder": 0
      },
      {
        "id": "question-uuid-2",
        "content": "在什么情况下快速排序会退化到 O(n²)？能否设计一种策略避免这种退化？",
        "reasoning": "引导学生思考算法的边界条件，理解最坏情况的成因（有序数组 + 固定 pivot 选取），并自主探索优化策略（随机化、三数取中）。",
        "promptTemplate": "...",
        "cognitiveLevel": "L3",
        "source": "ai",
        "status": "pending",
        "sortOrder": 1
      }
    ]
  }
}
```

### POST /courses/:id/nodes/:nodeId/questions

教师手动添加提问。需教师认证。

请求体：

```json
{
  "content": "如果数组中有大量重复元素，快速排序的表现会怎样？如何优化？",
  "reasoning": "引导学生思考三路快排的应用场景",
  "promptTemplate": "我正在学习快速排序。请引导我思考...",
  "cognitiveLevel": "L3"
}
```

响应（201）：

```json
{
  "code": 0,
  "data": {
    "id": "question-uuid-new",
    "source": "manual",
    "status": "approved",
    "createdAt": "2026-04-06T11:00:00Z"
  }
}
```

### PUT /questions/:questionId/review

教师审核 AI 生成的提问。需教师认证。

请求体：

```json
{
  "action": "approve",
  "content": "修改后的提问内容（可选，action 为 modify 时必填）",
  "reasoning": "修改后的逻辑说明（可选）"
}
```

`action` 可选值：`approve`（通过）、`modify`（修改后通过）、`reject`（拒绝）。

响应（200）：

```json
{
  "code": 0,
  "data": {
    "id": "question-uuid",
    "status": "approved",
    "reviewedAt": "2026-04-06T11:05:00Z"
  }
}
```

### GET /public/courses/:id/nodes/:nodeId/questions

学生端：获取已审核通过的提问。无需认证。

只返回 `status = approved` 的提问，按 `sortOrder` 排序。教师手动提问标记 `isTeacherRecommended: true`。每个知识点最多返回 10 条。

响应格式同教师端，但省略 `status` 字段，新增 `isTeacherRecommended` 字段。

### CRUD /templates

提问模板的增删改查，标准 RESTful 接口，此处不再展开。

## 五、文件上传 API

### POST /upload/image

上传图片（用于教材内容中的图片插入）。需教师认证。使用 `multipart/form-data`。

请求参数：

- `file`：图片文件（支持 jpg, png, gif, webp，最大 5MB）

响应（200）：

```json
{
  "code": 0,
  "data": {
    "url": "https://storage.thinkflow.dev/images/abc123.png",
    "width": 800,
    "height": 600,
    "size": 125000
  }
}
```

## 六、数据同步 API（预留）

以下接口为未来学生端云端同步功能预留，MVP 阶段不实现。

### POST /sync/progress

上传学习进度。

### GET /sync/progress?courseId=xxx

下载学习进度。

### POST /sync/annotations

上传标注数据。

### GET /sync/annotations?courseId=xxx

下载标注数据。

同步策略采用"最后写入优先"（Last-Write-Wins），以 `updatedAt` 时间戳为准。客户端和服务端各自维护数据，同步时以更新时间较新的版本为准。

## 七、限流策略

| 接口类别 | 限流规则 |
|----------|---------|
| 教师端认证 API | 同一 IP，5 次/分钟（防暴力破解） |
| 教师端业务 API | 同一用户，60 次/分钟 |
| 学生端公开 API | 同一 IP，100 次/分钟 |
| 文件上传 | 同一用户，10 次/分钟 |

超过限制返回 HTTP 429，响应头包含 `Retry-After` 字段。
