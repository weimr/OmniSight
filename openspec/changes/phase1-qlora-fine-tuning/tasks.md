# Tasks: Phase 1 - QLoRA 行业微调

> 实施清单。每项完成后勾选 `[x]`。

## 1. 项目基础设施搭建
- [ ] 1.1 创建项目目录结构（按 design.md 中的目录规范）
- [ ] 1.2 编写 `requirements.txt`（torch, transformers, peft, bitsandbytes, datasets, accelerate, rouge-score 等）
- [ ] 1.3 编写 `.env.example` 环境变量模板（模型路径、数据路径、GPU 配置）
- [ ] 1.4 实现 `src/common/logger.py` 统一日志模块
- [ ] 1.5 实现 `src/common/config.py` 全局配置加载（支持 YAML + .env 合并）
- [ ] 1.6 配置 `.gitignore`（排除 models/、__pycache__、.env 等）

## 2. 微调数据集构建
- [ ] 2.1 实现 `data_cleaner.py` — 原始数据清洗（去重、去噪、长度过滤）
- [ ] 2.2 实现 `dataset_builder.py` — Alpaca 格式化转换（支持 JSON/CSV 输入）
- [ ] 2.3 实现 `data_validator.py` — 数据质量校验（格式验证、必填字段检查、分布统计）
- [ ] 2.4 编写种子数据集（5 大场景各 20-30 条高质量样本，共 ~120 条）
- [ ] 2.5 运行数据校验工具，输出数据质量报告
- [ ] 2.6 确认数据集覆盖率和格式符合 spec 要求

## 3. 训练配置准备
- [ ] 3.1 编写 `config/training_config.yaml` — 训练超参数
- [ ] 3.2 编写 `config/lora_config.yaml` — LoRA 参数配置
- [ ] 3.3 实现 `model_loader.py` — 4-bit 量化模型加载（含 GPU/CPU 自动检测）
- [ ] 3.4 实现 `callbacks.py` — 训练回调（Loss 日志记录、Early Stopping）
- [ ] 3.5 验证模型加载 + LoRA 注入流程（dry run，不训练）

## 4. QLoRA 训练执行
- [ ] 4.1 实现 `trainer.py` — 训练主脚本（整合数据加载、模型加载、训练循环）
- [ ] 4.2 小规模数据集试跑（100 条数据，1 epoch），验证完整训练流程
- [ ] 4.3 全量数据集训练（≥ 2000 条，3 epochs）
- [ ] 4.4 监控训练过程（training_loss / eval_loss 曲线）
- [ ] 4.5 确认训练收敛，无过拟合（eval_loss - training_loss < 0.1）
- [ ] 4.6 保存最终 Checkpoint

## 5. 权重导出与验证
- [ ] 5.1 实现 `weight_exporter.py` — LoRA adapter 单独导出
- [ ] 5.2 实现 LoRA + 基座模型合并导出
- [ ] 5.3 实现 `auto_eval.py` — 自动评测（ROUGE / BLEU 指标计算）
- [ ] 5.4 编写 `eval_cases.yaml` — 10 个典型业务场景评测用例
- [ ] 5.5 实现 `human_eval.py` — 人工评测辅助工具（并排对比输出）
- [ ] 5.6 运行自动评测，输出指标报告
- [ ] 5.7 运行人工评测，记录通过率
- [ ] 5.8 验证导出权重在 CPU 环境可正常加载推理

## 6. Phase 1 交付确认
- [ ] 6.1 确认所有成功标准达成（proposal.md 中的 Success Criteria）
- [ ] 6.2 整理微调产出物清单（权重文件、配置文件、评测报告）
- [ ] 6.3 归档 Phase 1 change（执行 /opsx:archive）
- [ ] 6.4 确认可以进入 Phase 2（RAG 知识库搭建）
