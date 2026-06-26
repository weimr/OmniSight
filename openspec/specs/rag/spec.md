# RAG Domain Spec（RAG知识库域）

> 本规格定义鞋服中台业务知识库的 RAG（检索增强生成）系统要求，覆盖文档加载、分块、向量化、检索链全流程。

## 1. 域职责边界

本域**仅负责**以下能力：
- 中台业务文档的加载与解析（操作手册、业务规则、表结构说明等）
- 文档的智能分块策略
- 向量化存储与检索链构建
- 检索结果与生成模型的集成

本域**不涉及**：
- 模型微调训练（归 fine-tuning 域）
- Prompt 模板的编写（归 prompt 域）
- Agent 的任务规划（归 agent 域）

## 2. 核心需求

### Requirement: 文档加载与解析
系统 SHALL 支持多种格式的业务文档加载。

#### Scenario: 多格式文档支持
- GIVEN 中台业务文档存在多种格式
- WHEN 加载文档时
- THEN MUST 支持 PDF / Word / Markdown / TXT / Excel 格式
- AND MUST 支持从指定目录批量加载
- AND 对表格数据（Excel/CSV）MUST 保留结构化信息

#### Scenario: 文档来源分类
- GIVEN 业务文档按用途分类
- WHEN 文档入库时
- THEN MUST 支持以下文档类别标签：
  - `business_rule` — 业务规则文档（对账规则、价保政策等）
  - `table_schema` — 数据库表结构说明
  - `operation_manual` — 操作手册/SOP
  - `faq` — 常见问题集
  - `api_doc` — 接口文档

### Requirement: 智能分块策略
系统 SHALL 根据文档类型采用适配的分块策略。

#### Scenario: 业务规则文档分块
- GIVEN 业务规则文档包含层级结构（章节→条款→细则）
- WHEN 执行分块时
- THEN MUST 按语义段落分块（非简单字符切割）
- AND 每个 chunk 大小控制在 500-1000 tokens
- AND 相邻 chunk 保留 10-20% 重叠
- AND MUST 保留文档层级元数据（章节标题、文档来源）

#### Scenario: 表结构文档分块
- GIVEN 表结构文档包含字段定义和关联关系
- WHEN 执行分块时
- THEN 每张表的完整定义作为独立 chunk
- AND MUST 保留表名、字段名、字段类型、注释等元数据

### Requirement: 向量化与存储
系统 SHALL 使用开源 Embedding 模型将文档块向量化并存储。

#### Scenario: Embedding 模型选型
- GIVEN 需要中文语义理解能力
- WHEN 选择 Embedding 模型时
- THEN MUST 使用 BAAI/bge-large-zh-v1.5 或同级开源模型
- AND 向量维度 MUST 与模型输出一致（bge-large: 1024维）
- AND MUST 支持批量向量化（batch_size 可配置）

#### Scenario: 向量库存储
- GIVEN 向量数据需要持久化存储
- WHEN 选择向量数据库时
- THEN 开发环境使用 Chroma（轻量级）
- AND 生产环境使用 Milvus（高可用）
- AND 每个 Collection MUST 包含以下元数据字段：
  - `doc_id` — 文档唯一标识
  - `chunk_id` — 分块唯一标识
  - `doc_category` — 文档类别标签
  - `source_file` — 来源文件名
  - `created_at` — 入库时间

### Requirement: 检索链构建
系统 SHALL 构建高效的语义检索链。

#### Scenario: 检索策略
- GIVEN 用户提出业务相关问题
- WHEN 执行检索时
- THEN MUST 支持语义相似度检索（余弦相似度）
- AND 默认返回 Top-K = 5 个相关 chunk
- AND MUST 支持按 doc_category 过滤检索范围
- AND 检索结果 MUST 按相关性分数降序排列

#### Scenario: 检索质量优化
- GIVEN 检索结果可能存在噪声
- WHEN 检索返回结果时
- THEN MUST 设置相关性阈值（score ≥ 0.6）
- AND 低于阈值的结果 MUST 被过滤
- AND MUST 支持 Rerank 二次排序（可选，使用 bge-reranker）

#### Scenario: 检索结果注入
- GIVEN 检索到相关知识片段
- WHEN 注入到生成模型时
- THEN MUST 按相关性顺序拼接上下文
- AND 每个知识片段 MUST 标注来源（便于溯源）
- AND 总上下文长度 MUST 不超过模型最大输入限制

## 3. 依赖关系

```
本域输入 ← fine-tuning 域（微调后的模型作为 RAG 生成器）
本域输出 → prompt 域（检索结果注入 Prompt 上下文）
本域输入 ← java-bridge 域（业务数据同步：表结构、规则变更等）
```

## 4. 技术约束

| 约束项 | 要求 |
|--------|------|
| Embedding 模型 | BAAI/bge-large-zh-v1.5 |
| 向量维度 | 1024（bge-large） |
| 开发向量库 | Chroma（本地持久化） |
| 生产向量库 | Milvus（集群部署） |
| 分块策略 | 语义分块，500-1000 tokens/chunk |
| 检索 Top-K | 默认 5，可配置 |
| 相关性阈值 | ≥ 0.6（可调整） |
