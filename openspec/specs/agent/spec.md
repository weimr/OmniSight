# Agent Domain Spec（业务Agent域）

> 本规格定义鞋服中台多工具业务 Agent 的规划推理与执行框架，作为任务执行的统一入口层。

## 1. 域职责边界

本域**仅负责**以下能力：
- 业务工具的定义与注册
- Agent 的规划推理（任务分解与策略选择）
- 工具调用与执行反馈
- 多步任务的编排与错误恢复

本域**不涉及**：
- 模型微调训练（归 fine-tuning 域）
- 知识库的构建与检索（归 rag 域）
- Prompt 模板的设计（归 prompt 域）
- API 层的 HTTP 封装（归 api-service 域）

## 2. 核心需求

### Requirement: 业务工具定义
系统 SHALL 定义覆盖核心业务场景的工具集。

#### Scenario: 工具注册机制
- GIVEN Agent 需要调用外部工具完成任务
- WHEN 注册业务工具时
- THEN 每个工具 MUST 包含以下元数据：
  - `tool_name` — 工具唯一标识（英文命名）
  - `description` — 工具功能描述（中文）
  - `parameters` — 输入参数 Schema（JSON Schema 格式）
  - `return_type` — 返回值类型
  - `error_handler` — 异常处理策略
- AND 工具注册 MUST 支持热加载（不重启 Agent 新增工具）

#### Scenario: 核心工具集
- GIVEN 鞋服中台的核心业务场景
- WHEN 定义工具集时
- THEN MUST 包含以下工具：
  - `query_inventory` — 查询库存数据（按仓库/款色码/时间范围）
  - `query_order` — 查询订货单信息（按单号/经销商/季节）
  - `check_reconciliation` — 执行库存对账检查
  - `calculate_price_protection` — 计算价保返利金额
  - `validate_document` — 校验业务单据合规性
  - `search_knowledge` — 检索 RAG 知识库
  - `generate_report` — 生成渠道报表摘要

#### Scenario: 工具参数校验
- GIVEN 工具调用前需要参数校验
- WHEN Agent 传递参数给工具时
- THEN MUST 按 JSON Schema 校验参数类型和必填项
- AND 校验失败时 MUST 返回明确错误信息（哪个参数不合规）
- AND MUST 不执行工具，直接返回校验错误

### Requirement: 规划推理引擎
系统 SHALL 具备任务规划与推理能力。

#### Scenario: 任务分解
- GIVEN 用户提出复杂业务问题
- WHEN Agent 接收任务时
- THEN MUST 将任务分解为可执行的子步骤
- AND 每个子步骤 MUST 关联一个已注册的工具或 Prompt 模板
- AND 子步骤之间的依赖关系 MUST 明确（串行/并行）

#### Scenario: 推理策略选择
- GIVEN 不同复杂度的任务
- WHEN 选择推理策略时
- THEN MUST 支持以下策略：
  - **direct** — 简单问题直接调用单工具（如查库存）
  - **chain** — 链式调用多工具（如：查订货单 → 对账 → 生成报告）
  - **react** — ReAct 模式（推理 → 行动 → 观察 → 再推理）
- AND 策略选择 MUST 根据任务复杂度自动判断

#### Scenario: 规划结果可解释
- GIVEN 用户需要了解 Agent 的决策过程
- WHEN Agent 完成规划时
- THEN MUST 输出规划链路（思考过程 + 工具选择原因）
- AND 规划链路 MUST 以结构化格式返回（JSON）

### Requirement: 执行反馈与错误恢复
系统 SHALL 提供工具执行反馈和错误恢复机制。

#### Scenario: 执行反馈
- GIVEN 工具调用返回结果
- WHEN Agent 处理执行结果时
- THEN MUST 判断执行是否成功
- AND 成功时提取关键信息传递给下一步
- AND 失败时触发错误恢复策略

#### Scenario: 错误恢复
- GIVEN 工具调用可能失败（超时、参数错误、数据不存在等）
- WHEN 执行出错时
- THEN MUST 支持以下恢复策略：
  - `retry` — 重试（最多 3 次，指数退避）
  - `fallback` — 降级（使用备选工具或返回默认值）
  - `ask_user` — 向用户确认（信息不足时）
  - `abort` — 终止并返回已执行结果 + 错误信息
- AND 恢复策略 MUST 在工具注册时配置

#### Scenario: 执行超时保护
- GIVEN 工具调用可能耗时过长
- WHEN 工具执行超时时
- THEN 单工具超时 MUST 可配置（默认 30 秒）
- AND 整体任务超时 MUST 可配置（默认 120 秒）
- AND 超时后 MUST 返回已完成的步骤结果 + 超时提示

## 3. 依赖关系

```
本域输入 ← prompt 域（Prompt 模板作为交互规范）
本域输入 ← rag 域（search_knowledge 工具调用 RAG 检索）
本域输出 → api-service 域（Agent 作为任务执行入口，通过 API 暴露）
本域调用 → java-bridge 域（通过 API 调用 Java 中台数据接口）
```

## 4. Agent 配置规范

```yaml
# Agent 配置文件格式示例
agent_id: "omnisight_business_agent"
model: "qwen2.5-7b-instruct-finetuned"  # 微调后的模型
reasoning_strategy: "react"  # direct / chain / react
max_iterations: 10
tool_timeout_seconds: 30
task_timeout_seconds: 120

tools:
  - name: query_inventory
    endpoint: "http://java-platform:8080/api/inventory/query"
    method: POST
    retry: 3
  - name: search_knowledge
    type: internal  # 内部 RAG 调用
    top_k: 5
```

## 5. 技术约束

| 约束项 | 要求 |
|--------|------|
| Agent 框架 | LangGraph（推荐）/ LangChain Agent |
| 推理策略 | ReAct / Chain / Direct |
| 最大迭代次数 | 默认 10，可配置 |
| 单工具超时 | 30 秒（可配置） |
| 总任务超时 | 120 秒（可配置） |
| 错误恢复 | retry / fallback / ask_user / abort |
