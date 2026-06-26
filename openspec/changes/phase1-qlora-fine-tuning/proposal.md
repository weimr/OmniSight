# Proposal: Phase 1 - QLoRA 行业微调

## Intent（意图）

鞋服全渠道中台涉及大量行业专有术语（款色码SKU、订货分销、库存对账、价保返利等），
通用大语言模型在这些场景下的理解和回答质量不足以直接投入生产使用。

本变更旨在：
1. 构建一套高质量的鞋服行业微调数据集（≥ 2000 条）
2. 使用 QLoRA 技术在单卡消费级 GPU（≤ 24GB 显存）上完成模型微调
3. 导出微调后的 LoRA 权重，并通过业务场景验证微调效果

## Scope（范围）

### 包含（In Scope）
- 微调数据集的采集来源定义与清洗流程
- 数据集的 Alpaca 格式化（instruction/input/output）
- 数据质量校验工具（去重、长度、格式验证）
- QLoRA 训练脚本（基于 Qwen2.5-7B-Instruct）
- 训练参数配置模板（lora_config.json）
- LoRA 权重导出（adapter 单独导出 + 合并导出）
- 效果验证（ROUGE/BLEU 自动指标 + 人工评测）

### 不包含（Out of Scope）
- RAG 知识库搭建（Phase 2）
- Prompt 模板开发（Phase 3）
- Agent 开发（Phase 4）
- FastAPI 服务封装（Phase 5）
- Java 中台对接（Phase 5）

## Approach（方案概要）

```
数据源准备 → 数据清洗 → Alpaca格式化 → 质量校验
    ↓
基座模型加载（4-bit量化） → LoRA配置 → QLoRA训练
    ↓
训练监控（loss曲线） → Early Stopping → Checkpoint保存
    ↓
LoRA权重导出 → 自动指标评测 → 人工场景评测 → 输出验证报告
```

### 基座模型选择
- **首选**：Qwen2.5-7B-Instruct（Apache 2.0 许可，中文能力强）
- **备选**：Llama-3.1-8B-Instruct（需评估中文能力）

### 数据集来源
1. 中台现有操作手册/SOP文档 → 问答对生成
2. 业务规则文档（对账规则、价保政策） → 场景化问答
3. 数据库表结构 + 典型SQL → Text-to-SQL 类数据
4. 手工编写的高质量行业问答（种子数据）
5. 利用 GPT/Qwen 辅助生成 + 人工审核扩充

### 显存预算
| 组件 | 显存占用 |
|------|---------|
| 基座模型（4-bit） | ~4 GB |
| LoRA 参数（r=64） | ~0.5 GB |
| 梯度 + 优化器 | ~6 GB |
| 激活值（batch_size=4, seq_len=2048） | ~8 GB |
| **总计** | **~18.5 GB** |

## Success Criteria（成功标准）

1. 数据集 ≥ 2000 条高质量样本，覆盖 5 大业务场景
2. 训练 loss 收敛，eval_loss 无明显过拟合（差距 < 0.1）
3. ROUGE-L 相比基座模型提升 ≥ 15%
4. 10 个典型业务场景人工评测通过率 ≥ 80%
5. 导出的权重可在纯 CPU 环境加载并推理
