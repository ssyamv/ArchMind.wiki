## 6. AI 服务层设计

### 6.1 统一适配器接口

所有 AI 模型通过统一接口抽象：

```typescript
interface AIModelAdapter {
  readonly name: string       // 模型显示名称
  readonly provider: string   // 提供商名称
  readonly maxTokens: number  // 最大 Token 数

  // 核心方法
  generateText(prompt: string, options?: GenerateOptions): Promise<string>
  generateStream(prompt: string, options?: GenerateOptions): AsyncIterator<string>
  generateStructured<T>(prompt: string, schema: JSONSchema): Promise<T>

  // 辅助方法
  estimateCost(inputTokens: number, outputTokens: number): number
  isAvailable?(): Promise<boolean>
}

interface GenerateOptions {
  temperature?: number         // 0-2, 默认 0.7
  maxTokens?: number           // 最大输出 Token
  topP?: number
  stopSequences?: string[]
  systemPrompt?: string
}
```

### 6.2 已实现的模型适配器

所有适配器均支持 `baseUrl` 参数，可配置 API 中转站或自建代理：

| 适配器 | 文件 | 支持模型 | 上下文长度 | 特点 |
|--------|------|----------|------------|------|
| ClaudeAdapter | `adapters/claude.ts` | claude-opus-4, claude-sonnet-4, 等 | 200K tokens | 最优 PRD 生成，支持自定义 baseUrl |
| OpenAIAdapter | `adapters/openai.ts` | gpt-4o, gpt-4-turbo | 128K tokens | 通用任务，支持 API 中转站 |
| GeminiAdapter | `adapters/gemini.ts` | gemini-1.5-pro, gemini-1.5-flash | 1M tokens | 超大上下文 |
| GLMAdapter | `adapters/glm.ts` | glm-4, glm-4-air, glm-4.7 | 128K tokens | 中文优化，支持自定义 baseUrl |
| QwenAdapter | `adapters/qwen.ts` | qwen-max, qwen-plus, qwen-turbo | 30K tokens | 中文优化 |
| WenxinAdapter | `adapters/wenxin.ts` | ernie-4.0, ernie-speed | 8K tokens | 中文优化 |
| DeepSeekAdapter | `adapters/deepseek.ts` | deepseek-chat, deepseek-coder | 64K tokens | 代码任务，支持自定义 baseUrl |
| OllamaAdapter | `adapters/ollama.ts` | llama3, qwen2, 等本地模型 | 可配置 | 完全离线 |

### 6.3 模型管理器 (ModelManager)

**核心功能**：

1. **模型注册与缓存**：运行时注册并缓存所有可用适配器
2. **智能路由**：根据任务类型自动选择最佳模型
3. **降级策略**：首选模型不可用时自动切换到备用模型
4. **用户配置集成**：读取用户在 UI 配置的 API Key 和自选模型列表，动态重新初始化适配器
5. **三层模型来源**：系统环境变量 → 用户配置 → 动态获取（验证时）

**任务类型与模型偏好**（来自 `config/ai-models.yaml`）：

```yaml
preferences:
  prd_generation:   [claude-3.5-sonnet, gpt-4o, glm-4.7]
  chinese_content:  [glm-4.7, qwen-max, wenxin-4.0]
  code_tasks:       [gpt-4o, deepseek-chat]
  large_context:    [gemini-1.5-pro, claude-3.5-sonnet]
  cost_sensitive:   [glm-4.5-air, qwen-plus]
  privacy_mode:     [ollama-llama3, ollama-qwen]
```

### 6.4 图像生成

独立的图像管理器（`lib/ai/image-manager.ts`）支持：

- **通义万象 (Wanx)**：阿里云图像生成模型
- 支持：文生图、图生图、图像编辑
- 存储：生成的图像保存到资产系统

### 6.5 Prompt 工程

所有 Prompt 模板集中在 `lib/ai/prompts/` 目录：

| 文件 | 用途 |
|------|------|
| `prd-system.ts` | PRD 生成系统 Prompt（专业产品经理角色） |
| `prd-examples.ts` | Few-shot 示例（提升生成质量） |
| `conversation-system.ts` | 对话模式系统 Prompt |
| `prototype-system.ts` | 原型生成系统 Prompt |
| `logic-map-system.ts` | 逻辑图生成 Prompt |

---

