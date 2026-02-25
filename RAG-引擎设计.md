## 7. RAG 引擎设计

### 7.1 处理管道

```
文档上传
    │
    ▼
RAG Pipeline (lib/rag/pipeline.ts)
    │
    ├─ 1. 格式检测 (PDF/DOCX/Markdown)
    │
    ├─ 2. 文本提取
    │     PDF   → pdf-parse
    │     DOCX  → mammoth
    │     MD    → 原生读取
    │
    ├─ 3. 文本分块 (TextSplitter)
    │     chunk_size = 1000 字符
    │     overlap   = 200 字符
    │     策略: 按段落优先，再按字符
    │
    ├─ 4. 向量化 (EmbeddingService)
    │     模型: text-embedding-3-small (OpenAI)
    │     维度: 1536
    │     批量处理: 每批 100 个 chunks
    │
    └─ 5. 持久化
          向量 → pgvector (document_chunks.embedding)
          全文 → tsvector (documents.search_vector)
```

### 7.2 文本分块策略

```typescript
class TextSplitter {
  constructor(
    private chunkSize: number = 1000,
    private overlap: number = 200
  ) {}

  // 优先按段落分割，保持语义完整性
  // 段落 > 句子 > 字符
  split(text: string): string[] { ... }
}
```

### 7.3 检索系统

#### 向量检索

```sql
-- 余弦相似度检索 (pgvector)
SELECT
  dc.content,
  dc.document_id,
  1 - (dc.embedding <=> $1) AS similarity  -- $1 = query embedding
FROM document_chunks dc
JOIN documents d ON d.id = dc.document_id
WHERE d.workspace_id = $2
  AND 1 - (dc.embedding <=> $1) > 0.7     -- similarity_threshold
ORDER BY dc.embedding <=> $1
LIMIT 5;                                    -- top_k
```

#### 混合检索 (RRF 融合)

```typescript
async hybridSearch(query: string, options: SearchOptions) {
  // 1. 关键词检索
  const keywordResults = await this.keywordSearch(query, options)

  // 2. 向量检索
  const vectorResults = await this.vectorSearch(query, options)

  // 3. RRF 融合
  const k = 60
  const scores = new Map<string, number>()

  keywordResults.forEach((doc, rank) => {
    const score = scores.get(doc.id) || 0
    scores.set(doc.id, score + 1 / (k + rank + 1))
  })

  vectorResults.forEach((doc, rank) => {
    const score = scores.get(doc.id) || 0
    scores.set(doc.id, score + 1 / (k + rank + 1))
  })

  // 4. 按融合分数排序
  return [...scores.entries()]
    .sort((a, b) => b[1] - a[1])
    .slice(0, options.topK)
    .map(([id]) => /* 获取完整文档 */)
}
```

### 7.4 Embedding 适配器

支持多种 Embedding 提供商：

| 提供商 | 模型 | 维度 |
|--------|------|------|
| OpenAI | text-embedding-3-small | 1536 |
| OpenAI | text-embedding-3-large | 3072 |
| GLM (智谱) | embedding-2 | 1024 |

注意：pgvector 对向量维度有 2000 的限制（IVFFlat 索引）。

---

