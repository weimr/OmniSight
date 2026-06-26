# Delta for Fine-Tuning（Phase 1 微调域变更）

> 本 Delta Spec 描述 Phase 1 变更对 fine-tuning 域规格的增量更新。

## ADDED Requirements

### Requirement: 项目基础设施
系统 SHALL 提供微调模块所需的基础设施（日志、配置、目录规范）。

#### Scenario: 统一日志
- GIVEN 微调模块需要结构化日志
- WHEN 记录训练过程时
- THEN MUST 使用 loguru 输出 JSON 格式日志
- AND 日志 MUST 包含 timestamp / level / module / message 字段

#### Scenario: 全局配置加载
- GIVEN 配置分散在多个文件中
- WHEN 加载配置时
- THEN MUST 支持 YAML 文件 + .env 环境变量合并
- AND 环境变量优先级高于 YAML 配置

### Requirement: 数据清洗管道
系统 SHALL 提供端到端的数据清洗管道。

#### Scenario: 清洗流程
- GIVEN 原始数据可能包含重复、噪声、格式不一致
- WHEN 执行数据清洗时
- THEN MUST 支持以下清洗步骤：
  - 精确去重（基于 instruction + output 的 MD5）
  - 长度过滤（instruction < 10 字符 或 output < 20 字符的样本排除）
  - 特殊字符清理（移除控制字符，保留中文标点）
  - 空值过滤（instruction 或 output 为空的排除）
- AND 清洗结果 MUST 输出统计报告（原始数量 → 清洗后数量 → 各步骤过滤数量）

#### Scenario: 格式转换
- GIVEN 数据源格式可能为 JSON / CSV / Excel
- WHEN 转换为 Alpaca 格式时
- THEN MUST 自动检测输入格式
- AND 输出文件 MUST 为 JSON Lines 格式（每行一个 JSON 对象）
- AND 输出文件 MUST 通过 JSON Schema 校验

### Requirement: 数据集质量门禁
系统 SHALL 在数据集构建完成后执行质量门禁检查。

#### Scenario: 质量门禁条件
- GIVEN 数据集构建完成
- WHEN 执行质量门禁时
- THEN MUST 检查以下条件：
  - 总样本数 ≥ 2000
  - 5 大业务场景均有覆盖（每个场景 ≥ 200 条）
  - 重复率 < 1%
  - 平均 output 长度 ≥ 50 字符
  - JSON Schema 校验通过率 = 100%
- AND 任一条件不满足 MUST 阻断并报错

### Requirement: 训练流程验证
系统 SHALL 在正式训练前提供 dry-run 验证能力。

#### Scenario: Dry-Run 验证
- GIVEN 正式训练前需要验证流程完整性
- WHEN 执行 dry-run 时
- THEN MUST 使用小批量数据（100 条）
- AND 仅训练 1 个 step（非完整 epoch）
- AND MUST 验证：模型加载成功、LoRA 注入成功、前向传播正常、反向传播正常
- AND 验证结果 MUST 输出通过/失败报告

### Requirement: 评测报告生成
系统 SHALL 在评测完成后自动生成结构化报告。

#### Scenario: 评测报告格式
- GIVEN 自动评测和人工评测完成
- WHEN 生成评测报告时
- THEN 报告 MUST 包含：
  - 基座模型 vs 微调模型的 ROUGE/BLEU 对比表
  - 10 个人工评测场景的逐项评分（1-5 分）
  - 总体通过/不通过判定
  - 改进建议
- AND 报告格式 MUST 为 Markdown，可人工审阅
