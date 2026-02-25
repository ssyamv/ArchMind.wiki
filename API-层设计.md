## 9. API 层设计

### 9.1 API 设计规范

所有 API 遵循 RESTful 风格：

- **URL 规范**：`/api/{resource}/{id}/{sub-resource}`
- **HTTP 方法**：GET（查询）、POST（创建）、PUT（全量更新）、PATCH（部分更新）、DELETE（删除）
- **响应格式**：`{ success: true, data: ... }` 或 `{ success: false, error: ... }`
- **认证**：Bearer Token (JWT)，通过 `Authorization` Header 传递
- **分页**：`?page=1&limit=20`

### 9.2 完整 API 端点目录

#### 认证 API (`/api/auth/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| POST | `/api/auth/register` | 用户注册 |
| POST | `/api/auth/login` | 用户登录（返回 JWT） |
| POST | `/api/auth/logout` | 退出登录 |
| GET | `/api/auth/me` | 获取当前用户信息 |
| POST | `/api/auth/forgot-password` | 发送密码重置邮件 |
| POST | `/api/auth/reset-password` | 重置密码（Token 验证） |

#### 用户 API (`/api/user/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| PUT | `/api/user` | 更新用户资料 |
| PUT | `/api/user/password` | 修改密码 |
| POST | `/api/user/avatar` | 上传头像 |
| GET | `/api/user/avatar/:userId` | 获取用户头像 |

#### 文档 API (`/api/documents/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/documents` | 获取文档列表（支持分页、筛选） |
| POST | `/api/documents` | 创建文档记录 |
| POST | `/api/documents/upload` | 上传文档文件 |
| POST | `/api/documents/batch-upload` | 批量上传文档 |
| POST | `/api/documents/search` | 混合搜索 |
| GET | `/api/documents/duplicates` | 查找重复文档 |
| POST | `/api/documents/duplicates/cleanup` | 清理重复文档 |
| POST | `/api/documents/export` | 批量导出文档 |
| GET | `/api/documents/:id` | 获取文档详情 |
| PUT | `/api/documents/:id` | 更新文档元数据 |
| DELETE | `/api/documents/:id` | 删除文档 |
| GET | `/api/documents/:id/download` | 下载文档文件 |
| POST | `/api/documents/:id/share` | 创建分享链接 |
| GET | `/api/documents/:id/status` | 获取处理状态 |
| GET | `/api/documents/:id/logs` | 获取处理日志 |
| GET | `/api/documents/:id/chunks` | 获取文档块列表 |
| GET | `/api/documents/:id/usage` | 获取使用统计 |
| GET/POST/PUT | `/api/documents/:id/tags` | 标签管理 |
| PUT | `/api/documents/:id/category` | 更新文档分类 |

#### PRD API (`/api/prd/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/prd` | 获取 PRD 列表 |
| POST | `/api/prd` | 创建 PRD |
| POST | `/api/prd/stream` | 流式生成 PRD (SSE) |
| GET | `/api/prd/:id` | 获取 PRD 详情 |
| PATCH | `/api/prd/:id` | 更新 PRD |
| DELETE | `/api/prd/:id` | 删除 PRD |
| GET | `/api/prd/:id/logic-coverage` | 获取逻辑覆盖率 |
| GET | `/api/prd/:id/references` | 获取引用文档 |

#### 对话 API (`/api/chat/` & `/api/conversations/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| POST | `/api/chat/stream` | 流式对话 (SSE) |
| GET | `/api/conversations/:prdId` | 获取对话历史 |
| PUT | `/api/conversations/:prdId` | 更新对话 |
| POST | `/api/conversations/save` | 保存对话 |

#### 原型 API (`/api/prototypes/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/prototypes` | 获取原型列表 |
| POST | `/api/prototypes` | 创建原型 |
| POST | `/api/prototypes/stream` | 流式生成原型 (SSE) |
| POST | `/api/prototypes/generate-from-prd` | 从 PRD 生成原型 |
| GET | `/api/prototypes/:id` | 获取原型详情 |
| PUT | `/api/prototypes/:id` | 更新原型 |
| DELETE | `/api/prototypes/:id` | 删除原型 |
| GET | `/api/prototypes/:id/pages` | 获取原型页面列表 |
| PUT | `/api/prototypes/:id/pages/:pageId` | 更新原型页面 |

#### 图像资产 API (`/api/assets/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/assets` | 获取资产列表 |
| POST | `/api/assets/upload` | 上传图像 |
| POST | `/api/assets/generate` | AI 生成图像 |
| POST | `/api/assets/edit` | AI 编辑图像 |
| GET | `/api/assets/models` | 获取可用图像模型 |
| GET | `/api/assets/prd/:prdId` | 获取 PRD 关联图像 |
| DELETE | `/api/assets/:id` | 删除资产 |

#### 工作区 API (`/api/workspaces/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/workspaces` | 获取工作区列表 |
| POST | `/api/workspaces` | 创建工作区 |
| GET | `/api/workspaces/:id` | 获取工作区详情 |
| PATCH | `/api/workspaces/:id` | 更新工作区 |
| DELETE | `/api/workspaces/:id` | 删除工作区 |
| POST | `/api/workspaces/:id/set-default` | 设为默认工作区 |

#### AI 配置 API (`/api/ai/`)

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/ai/models` | 获取可用模型列表 |
| GET | `/api/ai/providers` | 获取提供商列表 |
| GET | `/api/ai/configs` | 获取用户 API 配置 |
| POST | `/api/ai/configs` | 创建 API 配置 |
| DELETE | `/api/ai/configs/:provider` | 删除 API 配置 |
| PATCH | `/api/ai/configs/:provider/toggle` | 启用/禁用配置 |
| POST | `/api/ai/configs/validate` | 验证 API Key 有效性 |

#### 其他 API

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/health` | 健康检查 |
| GET | `/api/stats` | 系统统计数据 |
| GET | `/api/share/:token` | 公开分享访问 |
| GET | `/api/logic-maps/:id` | 获取逻辑图 |
| POST | `/api/logic-maps/generate-from-prd` | 从 PRD 生成逻辑图 |
| GET | `/api/logic-coverage/batch` | 批量获取覆盖率 |
| GET/POST/PATCH/DELETE | `/api/tags/*` | 标签管理 |
| GET/POST/PATCH/DELETE | `/api/categories/*` | 分类管理 |

### 9.3 流式 API 规范 (SSE)

流式 API 使用 Server-Sent Events：

```
POST /api/prd/stream
Content-Type: application/json

{
  "userInput": "设计用户登录功能",
  "workspaceId": "uuid",
  "modelId": "glm-4.7",  // 可选，默认自动选择
  "documentIds": ["uuid1", "uuid2"]  // 可选，指定参考文档
}

Response: text/event-stream
data: {"type":"chunk","content":"# 用户登录"}
data: {"type":"chunk","content":"\n\n## 功能概述"}
data: {"type":"done","prdId":"uuid","metadata":{...}}
```

### 9.4 错误响应格式

```typescript
// HTTP 400 Bad Request
{
  "statusCode": 400,
  "message": "工作区 ID 不能为空",
  "data": null
}

// HTTP 401 Unauthorized
{
  "statusCode": 401,
  "message": "未授权，请先登录"
}

// HTTP 404 Not Found
{
  "statusCode": 404,
  "message": "文档不存在"
}

// HTTP 500 Internal Server Error
{
  "statusCode": 500,
  "message": "服务器内部错误"
}
```

---

