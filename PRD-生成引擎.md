## 8. PRD 生成引擎

### 8.1 生成流程

```typescript
class PRDGenerator {
  async generate(userInput: string, workspaceId: string): Promise<PRDDocument> {
    // 1. RAG 检索相关历史文档
    const retrievedDocs = await this.retriever.retrieve(userInput, {
      workspaceId,
      topK: 5,
      threshold: 0.7,
      mode: 'hybrid'
    })

    // 2. 构建 Prompt 上下文
    const context = buildContext(userInput, retrievedDocs)

    // 3. 选择最优模型
    const model = await modelManager.selectModel('prd_generation')

    // 4. AI 生成 (支持流式)
    const content = await model.generateText(context, {
      systemPrompt: PRD_SYSTEM_PROMPT,
      temperature: 0.7,
      maxTokens: 8000
    })

    // 5. 后处理 (质量验证 + 格式化)
    const validated = await qualityValidator.validate(content)

    // 6. 持久化
    return await prdDAO.create({
      content: validated,
      userInput,
      modelUsed: model.name,
      documentIds: retrievedDocs.map(d => d.id)
    })
  }
}
```

### 8.2 质量验证器

`lib/prd/quality-validator.ts` 检查 PRD 文档质量：

- 章节完整性（必需章节是否存在）
- Mermaid 图表语法有效性
- 内容最小长度
- 术语一致性

### 8.3 迭代优化引擎

`lib/prd/refinement-engine.ts` 支持多轮迭代：

- 用户追加对话时，携带完整历史上下文
- 智能合并修改，保持文档结构
- 版本追踪，支持回退

---

