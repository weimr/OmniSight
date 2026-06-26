# Prompt Domain Spec（Prompt模板域）

> 本规格定义鞋服中台各业务场景的标准化 Prompt 模板，作为 AI 交互的统一规范层。

## 1. 域职责边界

本域**仅负责**以下能力：
- 各业务场景的 Prompt 模板设计与维护
- Prompt 变量的定义与注入机制
- Prompt 版本管理与效果评估

本域**不涉及**：
- 模型训练或微调（归 fine-tuning 域）
- 知识检索的实现（归 rag 域）
- Agent 的任务编排（归 agent 域）

## 2. 核心需求

### Requirement: Prompt 模板架构
系统 SHALL 采用统一的三层 Prompt 架构。

#### Scenario: 三层结构定义
- GIVEN 不同业务场景需要标准化 Prompt
- WHEN 设计 Prompt 模板时
- THEN MUST 包含以下三层：
  - **System Layer**：角色定义 + 行业背景 + 输出约束
  - **Context Layer**：RAG 检索结果 + 业务数据上下文（动态注入）
  - **User Layer**：用户问题 + 业务参数（动态填充）
- AND 每层 MUST 用明确的分隔符区分

#### Scenario: 模板变量机制
- GIVEN Prompt 需要动态填充
- WHEN 定义模板变量时
- THEN MUST 使用 `{variable_name}` 占位符格式
- AND 变量分为必填（`{required}`）和可选（`{optional}`）
- AND MUST 提供变量校验（缺失必填变量时报明确错误）

### Requirement: 业务场景 Prompt 集
系统 SHALL 为每个核心业务场景提供专用 Prompt 模板。

#### Scenario: 库存对账 Prompt
- GIVEN 用户查询库存对账问题
- WHEN 使用库存对账 Prompt 时
- THEN System Layer MUST 定义"鞋服库存对账专家"角色
- AND Context Layer MUST 注入 RAG 检索的对账规则
- AND User Layer MUST 支持以下变量：
  - `{warehouse_code}` — 仓库编码
  - `{sku_code}` — 款色码
  - `{date_range}` — 对账时间范围
  - `{question}` — 具体问题描述
- AND 输出格式 MUST 为结构化（差异汇总 → 原因分析 → 建议操作）

#### Scenario: 订货分析 Prompt
- GIVEN 用户分析订货单数据
- WHEN 使用订货分析 Prompt 时
- THEN System Layer MUST 定义"鞋服订货分析师"角色
- AND User Layer MUST 支持以下变量：
  - `{order_no}` — 订货单号
  - `{dealer_name}` — 经销商名称
  - `{season}` — 订货季节（如"2026春季"）
  - `{order_data}` — 订货明细（JSON 格式）
- AND 输出 MUST 包含订货结构分析 + 补货建议 + 风险提示

#### Scenario: 价保核算 Prompt
- GIVEN 用户查询价保返利计算
- WHEN 使用价保核算 Prompt 时
- THEN System Layer MUST 定义"鞋服价保核算专家"角色
- AND User Layer MUST 支持以下变量：
  - `{policy_id}` — 价保政策编号
  - `{sku_code}` — 款色码
  - `{original_price}` — 原订货价格
  - `{current_price}` — 当前价格
  - `{order_quantity}` — 订货数量
- AND 输出 MUST 为：价保差额 → 返利金额 → 核算依据引用

#### Scenario: 单据校验 Prompt
- GIVEN 用户需要校验业务单据的合规性
- WHEN 使用单据校验 Prompt 时
- THEN System Layer MUST 定义"中台单据校验专家"角色
- AND User Layer MUST 支持以下变量：
  - `{doc_type}` — 单据类型（订货单/退货单/调拨单）
  - `{doc_data}` — 单据内容（JSON 格式）
  - `{validation_rules}` — 校验规则（从 RAG 注入）
- AND 输出 MUST 为：校验结果（通过/异常）→ 异常项明细 → 修正建议

#### Scenario: 数据问答 Prompt
- GIVEN 用户进行渠道报表数据问答
- WHEN 使用数据问答 Prompt 时
- THEN System Layer MUST 定义"鞋服数据分析顾问"角色
- AND User Layer MUST 支持以下变量：
  - `{channel}` — 渠道（线上/线下/全渠道）
  - `{metric}` — 指标（销售额/动销率/库存周转等）
  - `{time_period}` — 时间范围
  - `{dimension}` — 分析维度（款/色/码/经销商）
- AND 输出 MUST 为：数据摘要 → 趋势分析 → 关键洞察 → 建议行动

### Requirement: Prompt 版本管理
系统 SHALL 支持 Prompt 模板的版本化管理。

#### Scenario: 版本控制
- GIVEN Prompt 模板需要持续迭代优化
- WHEN 修改 Prompt 模板时
- THEN MUST 记录版本号（语义化版本：v1.0.0）
- AND MUST 保留历史版本（支持回滚）
- AND 每个版本 MUST 标注变更原因

#### Scenario: 效果评估
- GIVEN Prompt 模板的效果需要量化评估
- WHEN 评估 Prompt 质量时
- THEN MUST 支持 A/B 测试（同一问题不同版本 Prompt 对比）
- AND MUST 记录评估指标：回答准确率、完整性、幻觉率

## 3. 依赖关系

```
本域输入 ← rag 域（检索结果注入 Context Layer）
本域输出 → agent 域（Prompt 模板作为 Agent 交互规范）
```

## 4. 模板文件规范

```yaml
# Prompt 模板文件格式示例
template_id: "inventory_reconciliation_v1"
version: "1.0.0"
domain: "库存对账"
system_prompt: |
  你是鞋服全渠道中台的库存对账专家...
context_template: |
  以下是相关的对账规则：
  {rag_results}
user_template: |
  请分析以下库存对账情况：
  仓库：{warehouse_code}
  款色码：{sku_code}
  时间范围：{date_range}
  具体问题：{question}
output_format: "structured"  # structured / freeform / json
required_variables:
  - warehouse_code
  - sku_code
  - question
optional_variables:
  - date_range
```
