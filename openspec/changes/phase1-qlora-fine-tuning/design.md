# Design: Phase 1 - QLoRA 行业微调

## 1. 技术架构

```mermaid
graph TB
    A[数据源] --> B[数据清洗模块]
    B --> C[Alpaca格式化]
    C --> D[质量校验工具]
    D --> E[训练数据集]
    E --> F[QLoRA训练引擎]
    F --> G[训练监控]
    G --> H[Checkpoint管理]
    H --> I[LoRA权重导出]
    I --> J[效果评测]
```

## 2. 项目目录结构

```
OmniSight/
├── openspec/                          # SDD 规格文件
├── src/
│   ├── fine_tuning/                   # Phase 1 微调模块
│   │   ├── __init__.py
│   │   ├── config/
│   │   │   ├── training_config.yaml   # 训练超参数配置
│   │   │   └── lora_config.yaml       # LoRA 参数配置
│   │   ├── data/
│   │   │   ├── raw/                   # 原始数据存放
│   │   │   ├── processed/             # 清洗后数据
│   │   │   ├── dataset_builder.py     # 数据集构建脚本
│   │   │   ├── data_cleaner.py        # 数据清洗工具
│   │   │   └── data_validator.py      # 数据质量校验
│   │   ├── training/
│   │   │   ├── trainer.py             # QLoRA 训练主脚本
│   │   │   ├── model_loader.py        # 模型加载（4-bit量化）
│   │   │   └── callbacks.py           # 训练回调（日志/早停）
│   │   ├── evaluation/
│   │   │   ├── auto_eval.py           # 自动指标评测
│   │   │   ├── human_eval.py          # 人工评测工具
│   │   │   └── eval_cases.yaml        # 评测用例
│   │   └── export/
│   │       └── weight_exporter.py     # 权重导出工具
│   └── common/
│       ├── __init__.py
│       ├── logger.py                  # 统一日志
│       └── config.py                  # 全局配置加载
├── models/                            # 模型权重存放（.gitignore）
│   ├── base/                          # 基座模型
│   ├── lora_adapter/                  # LoRA adapter
│   └── merged/                        # 合并后模型
├── configs/
│   └── .env.example                   # 环境变量模板
├── requirements.txt                   # Python 依赖
├── main.py                            # 项目入口
└── README.md                          # 项目说明
```

## 3. 关键模块设计

### 3.1 数据集构建流程

```python
# 数据格式：Alpaca 标准格式
{
    "instruction": "请解释鞋服行业中'款色码'的含义及其在SKU管理中的作用。",
    "input": "",  # 可选的上下文输入
    "output": "款色码是鞋服行业SKU管理的核心编码体系...",
    "system": "你是鞋服全渠道中台的业务专家..."
}
```

**数据集分布目标**（≥ 2000 条）：

| 业务场景 | 数据量 | 占比 |
|----------|--------|------|
| 款色码SKU查询与解析 | 400 | 20% |
| 订货单/分销单分析 | 500 | 25% |
| 库存对账异常诊断 | 400 | 20% |
| 价保返利核算 | 400 | 20% |
| 渠道报表数据问答 | 300 | 15% |

### 3.2 QLoRA 训练配置

```yaml
# lora_config.yaml
model:
  base_model: "Qwen/Qwen2.5-7B-Instruct"
  quantization: "4bit"          # NF4 量化
  quant_type: "nf4"
  compute_dtype: "bfloat16"

lora:
  r: 64                         # LoRA rank
  lora_alpha: 128               # 缩放因子 = 2 * r
  target_modules:               # 目标模块
    - "q_proj"
    - "k_proj"
    - "v_proj"
    - "o_proj"
    - "gate_proj"
    - "up_proj"
    - "down_proj"
  lora_dropout: 0.05
  bias: "none"
  task_type: "CAUSAL_LM"

training:
  output_dir: "./models/lora_adapter"
  num_train_epochs: 3
  per_device_train_batch_size: 4
  gradient_accumulation_steps: 4  # 有效batch_size = 16
  learning_rate: 2.0e-4
  weight_decay: 0.01
  warmup_ratio: 0.03
  lr_scheduler_type: "cosine"
  max_seq_length: 2048
  fp16: false
  bf16: true
  logging_steps: 10
  save_strategy: "epoch"
  eval_strategy: "epoch"
  save_total_limit: 3
  early_stopping_patience: 3
```

### 3.3 模型加载策略

```python
# 4-bit 量化加载（QLoRA 核心）
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",           # NF4 量化
    bnb_4bit_compute_dtype=bfloat16,      # 计算精度
    bnb_4bit_use_double_quant=True,       # 双重量化节省显存
)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto",
    trust_remote_code=True,
)
```

### 3.4 权重导出策略

| 导出模式 | 用途 | 文件大小 |
|----------|------|---------|
| LoRA Adapter 单独导出 | 灵活加载，节省存储 | ~200MB |
| LoRA + Base 合并导出 | 直接推理，部署简单 | ~14GB (FP16) |
| 量化合并导出（GPTQ/AWQ） | 低显存推理 | ~4GB |

### 3.5 评测方案

**自动评测指标**：
- ROUGE-1 / ROUGE-2 / ROUGE-L（文本生成质量）
- BLEU-4（翻译/生成准确度）
- 推理速度（tokens/second）

**人工评测维度**（10 个场景）：
1. 款色码解析准确性
2. 订货单数据理解能力
3. 库存对账规则引用正确性
4. 价保返利计算准确性
5. 渠道报表数据解读能力
6. 行业术语使用规范性
7. 回答的结构化程度
8. 幻觉率（是否编造数据）
9. 多轮对话连贯性
10. 边界问题处理能力

## 4. 风险与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 显存不足 | 训练中断 | 减小 batch_size / 启用 gradient checkpointing |
| 过拟合 | 泛化差 | Early Stopping + 数据增强 + Dropout |
| 数据质量差 | 模型输出差 | 严格的质量校验 + 人工抽检 |
| 训练时间过长 | 迭代慢 | 先用小数据集验证流程，再全量训练 |
