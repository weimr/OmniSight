# Fine-Tuning Domain Spec（模型微调域）

> 本规格定义鞋服行业专属模型的微调训练要求，涵盖数据集构建、QLoRA训练、权重导出全流程。

## 1. 域职责边界

本域**仅负责**以下能力：
- 鞋服行业微调数据集的采集、清洗、格式化
- 基于开源基座模型的 QLoRA 微调训练
- LoRA 权重的导出、合并与效果验证

本域**不涉及**：
- 模型推理服务的部署（归 api-service 域）
- RAG 知识库的构建（归 rag 域）
- Agent 的规划与执行逻辑（归 agent 域）

## 2. 核心需求

### Requirement: 基座模型选型
系统 SHALL 选用开源大语言模型作为基座，优先选择 Qwen2.5-7B-Instruct。

#### Scenario: 显存约束下的模型选择
- GIVEN 单卡消费级GPU显存 ≤ 24GB
- WHEN 选择基座模型时
- THEN 优先选择 7B 参数量级模型
- AND 采用 4-bit 量化加载（QLoRA）
- AND 提供纯 CPU 推理的备选配置

#### Scenario: 模型许可证合规
- GIVEN 项目需要私有有化部署
- WHEN 选择基座模型时
- THEN 模型许可证 MUST 允许商用（Apache 2.0 / MIT / Qwen License）

### Requirement: 微调数据集构建
系统 SHALL 构建覆盖鞋服行业核心业务场景的微调数据集。

#### Scenario: 数据集覆盖范围
- GIVEN 鞋服中台涉及 OMS/ERP/WMS 等系统
- WHEN 构建微调数据集时
- THEN 数据集 MUST 覆盖以下场景：
  - 款色码SKU查询与解析
  - 订货单/分销单的智能分析
  - 库存对账异常诊断
  - 价保返利核算
  - 渠道报表数据问答

#### Scenario: 数据集格式规范
- GIVEN 微调框架要求标准化输入
- WHEN 格式化数据集时
- THEN MUST 采用 Alpaca 格式（instruction/input/output）
- AND 每条数据 MUST 包含系统角色提示（system prompt）
- AND 数据量目标 ≥ 2000 条高质量样本

#### Scenario: 数据质量校验
- GIVEN 原始数据可能包含噪声
- WHEN 数据集构建完成时
- THEN MUST 执行去重、长度校验、格式验证
- AND 提供数据质量报告（覆盖率、平均长度、分布统计）

### Requirement: QLoRA 训练配置
系统 SHALL 使用 QLoRA 技术进行低成本微调训练。

#### Scenario: 训练参数配置
- GIVEN 单卡 GPU 显存 ≤ 24GB
- WHEN 配置训练参数时
- THEN 量化精度 MUST 为 4-bit（NF4）
- AND LoRA rank (r) 默认设为 64
- AND LoRA alpha 默认设为 128
- AND 批量大小根据显存动态调整（gradient_accumulation_steps）
- AND 学习率范围 1e-4 ~ 3e-4

#### Scenario: 训练过程监控
- GIVEN 训练过程可能过拟合
- WHEN 训练执行时
- THEN MUST 记录 training_loss 和 eval_loss 曲线
- AND 支持 early_stopping（patience=3）
- AND 每个 epoch 保存 checkpoint

### Requirement: LoRA 权重导出与验证
系统 SHALL 支持 LoRA 权重的导出、合并和效果验证。

#### Scenario: 权重导出
- GIVEN 训练完成
- WHEN 导出模型权重时
- THEN MUST 支持 LoRA adapter 单独导出
- AND MUST 支持 LoRA 与基座模型合并导出
- AND 导出格式 MUST 兼容 vLLM / HuggingFace 推理

#### Scenario: 效果验证
- GIVEN 微调后的模型
- WHEN 进行效果验证时
- THEN MUST 在测试集上计算 ROUGE / BLEU 指标
- AND MUST 提供 5-10 个典型业务场景的人工评测用例
- AND 对比基座模型 vs 微调模型的输出质量

## 3. 依赖关系

```
本域输出 → rag 域（微调后的模型作为 RAG 生成器）
本域输入 ← 业务领域知识（鞋服行业术语、中台表结构、业务规则）
```

## 4. 技术约束

| 约束项 | 要求 |
|--------|------|
| Python 版本 | ≥ 3.10 |
| torch | ≥ 2.0.0 |
| transformers | ≥ 4.36.0 |
| peft | ≥ 0.7.0 |
| bitsandbytes | ≥ 0.41.0 |
| 显存上限 | ≤ 24GB（单卡） |
| 训练框架 | HuggingFace Transformers + PEFT |
