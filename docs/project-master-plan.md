# OmniSight 项目全局步骤规范（Master Plan）

> **本文档是项目开发的主控纲领**，定义从立项到持续运营的完整生命周期。
> 所有实施按此文档顺序推进，每完成一个大阶段确认达标后再进入下一阶段。
>
> 最后更新：2026-06-25 v2.0（按 7 宏观阶段重构）

---

## 一、宏观阶段总览

```
阶段零       阶段一       阶段二       阶段三           阶段四       阶段五       阶段六
立项启动  →  需求与架构  →  基础设施  →  AI核心开发  →  融合联调  →  部署上线  →  持续运营
  📋          📐          ⚙️          🧠📚📝🤖        🔗          🚀          🔄
```

| 阶段 | 核心目标 | 预计工作量 |
|------|---------|-----------|
| 阶段零：立项启动 | 明确项目愿景、范围边界、成功标准 | 1轮对话 |
| 阶段一：需求与架构 | 业务需求拆解、双系统架构设计、技术选型确认 | 1-2轮对话 |
| 阶段二：基础设施 | 开发环境、目录规范、公共模块、SDD骨架 | 1-2轮对话 |
| 阶段三：AI核心开发 | 微调→RAG→Prompt→Agent（4个子Phase递进） | 核心开发阶段 |
| 阶段四：融合联调 | Java中台对接、Feign/MQ通信、端到端联调 | 2-3轮对话 |
| 阶段五：部署上线 | Docker容器化、编排部署、压测验收 | 1-2轮对话 |
| 阶段六：持续运营 | 监控告警、模型迭代、Prompt优化、数据反馈闭环 | 长期 |

---

## 二、各阶段详细规范

### 阶段零：立项启动 📋
> **目标**：明确"为什么做"和"做到什么程度算成功"。

| 项目 | 内容 |
|------|------|
| **入口条件** | 无（项目第一步） |
| **核心任务** | ① 定义项目愿景与核心价值主张 ② 划定项目边界（做什么/不做什么） ③ 定义成功标准（各阶段验收指标） ④ 确认角色分工（业务方/开发方/AI导师） ⑤ 确认开发方法论（OpenSpec SDD） |
| **交付物** | 项目立项文档 |
| **达标验证** | 项目愿景清晰、边界无歧义、成功标准可量化 |
| **产出文档** | `docs/phase-reports/phase0-project-initiation.md` |

---

### 阶段一：需求与架构 📐
> **目标**：把业务需求翻译成技术架构，明确"怎么做"。

| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段零达标 |
| **核心任务** | ① 业务需求拆解（5大场景：SKU解析/订货分析/库存对账/价保核算/渠道报表） ② 双系统架构设计（Python AI ↔ Java中台） ③ 技术选型确认（模型/框架/中间件） ④ 接口契约定义（API规格/消息格式） ⑤ 数据流设计（同步Feign/异步MQ/数据同步） |
| **交付物** | 架构设计文档、接口契约、数据流图 |
| **达标验证** | 架构覆盖所有业务场景、接口契约双端确认 |
| **产出文档** | `docs/phase-reports/phase1-architecture-design.md` |
| **对应 SDD** | `openspec/specs/` 6大域规格（已有） |

---

### 阶段二：基础设施 ⚙️
> **目标**：搭好开发环境和项目骨架，让后续编码可以立即开始。

| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段一达标 |
| **核心任务** | ① 确认 GPU 环境（型号/显存） ② Python 3.10+ 虚拟环境 ③ 核心依赖安装 ④ 项目目录结构创建 ⑤ 公共模块实现（logger/config） ⑥ SDD 骨架搭建（openspec/） ⑦ .gitignore / .env.example |
| **交付物** | 可运行的项目骨架、requirements.txt、公共模块 |
| **达标验证** | `python main.py` 可运行；logger/config 单测通过 |
| **产出文档** | `docs/phase-reports/phase2-infra-setup.md` |
| **当前进度** | 🟡 **部分完成**（SDD骨架✅ / 目录规范✅ / 环境待确认❌ / 公共模块❌） |

---

### 阶段三：AI核心开发 🧠📚📝🤖
> **目标**：按"微调→RAG→Prompt→Agent"四个子阶段递进，构建 AI 智能体核心能力。

本阶段是项目的技术核心，内部分 4 个严格递进的子阶段：

#### 3A. QLoRA 微调训练 🧠
| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段二达标 |
| **核心任务** | 数据集构建（≥2000条）→ 清洗+校验 → QLoRA训练 → 权重导出 → 效果评测 |
| **达标验证** | ROUGE-L提升≥15%；10场景人工评测通过率≥80%；CPU可推理 |
| **产出文档** | `docs/phase-reports/phase3a-finetune-report.md` |
| **对应 SDD** | `openspec/changes/phase1-qlora-fine-tuning/`（proposal/design/tasks已创建） |

#### 3B. RAG 知识库搭建 📚
| 项目 | 内容 |
|------|------|
| **入口条件** | 3A 达标 |
| **核心任务** | 业务文档收集 → 解析+分块 → BGE向量化入库 → 检索链构建 → 检索效果评测 |
| **达标验证** | Top-5检索命中率≥85%；检索延迟<500ms |
| **产出文档** | `docs/phase-reports/phase3b-rag-report.md` |
| **对应 SDD** | 需创建 `openspec/changes/phase2-rag-knowledge-base/` |

#### 3C. Prompt 模板开发 📝
| 项目 | 内容 |
|------|------|
| **入口条件** | 3B 达标 |
| **核心任务** | 三层架构设计 → 5场景模板编写 → 变量注入机制 → A/B效果测试 → 版本管理 |
| **达标验证** | 5场景回答质量评分≥4/5；幻觉率<10% |
| **产出文档** | `docs/phase-reports/phase3c-prompt-report.md` |
| **对应 SDD** | 需创建 `openspec/changes/phase3-prompt-templates/` |

#### 3D. 业务 Agent 开发 🤖
| 项目 | 内容 |
|------|------|
| **入口条件** | 3C 达标 |
| **核心任务** | 7个业务工具定义 → ReAct推理引擎 → 工具调用+校验 → 错误恢复 → 端到端测试 |
| **达标验证** | 单工具成功率≥95%；多步任务完成率≥80% |
| **产出文档** | `docs/phase-reports/phase3d-agent-report.md` |
| **对应 SDD** | 需创建 `openspec/changes/phase4-business-agent/` |

---

### 阶段四：融合联调 🔗
> **目标**：Python AI 服务封装为 HTTP 接口，与 Java 中台双向打通。

| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段三（3D）达标 |
| **核心任务** | ① FastAPI 路由设计+接口封装 ② 统一响应格式+鉴权 ③ Feign Client 封装（Java侧） ④ 熔断降级配置 ⑤ RabbitMQ 生产者/消费者 ⑥ 数据同步（定时+事件驱动） ⑦ 端到端联调测试 |
| **交付物** | FastAPI 服务 / FeignClient / MQ 配置 / 联调测试报告 |
| **达标验证** | 6个核心接口可调通；同步调用成功率≥99%；消息不丢失；熔断正常 |
| **产出文档** | `docs/phase-reports/phase4-integration-report.md` |
| **对应 SDD** | 需创建 `openspec/changes/phase5-microservice-deploy/` |

---

### 阶段五：部署上线 🚀
> **目标**：双系统容器化部署，可稳定运行在生产环境。

| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段四达标 |
| **核心任务** | ① Dockerfile 编写（AI服务+模型镜像） ② docker-compose 编排 ③ 环境变量管理 ④ 日志收集+链路追踪 ⑤ 压力测试 ⑥ 上线 Checklist 确认 |
| **交付物** | Dockerfile / docker-compose.yml / 部署手册 / 压测报告 |
| **达标验证** | `docker-compose up` 一键启动成功；10并发无报错；健康检查全绿 |
| **产出文档** | `docs/phase-reports/phase5-deployment-report.md` |

---

### 阶段六：持续运营 🔄
> **目标**：上线后的长期运营、优化与迭代。

| 项目 | 内容 |
|------|------|
| **入口条件** | 阶段五达标 |
| **核心任务** | ① 监控告警体系（Prometheus+Grafana） ② 模型效果持续监控 ③ Prompt 模板迭代优化 ④ RAG 知识库增量更新 ⑤ 用户反馈收集→数据闭环→模型迭代 ⑥ 新业务场景扩展 |
| **交付物** | 监控 Dashboard / 迭代优化记录 / 新场景 Proposal |
| **达标验证** | 告警响应<5min；模型月度迭代；用户满意度≥85% |
| **产出文档** | `docs/phase-reports/phase6-operations-log.md`（持续更新） |

---

## 三、项目目录总规范

```
OmniSight/
├── docs/                                # 项目文档（人读）
│   ├── project-prompt.md                #   系统提示词（AI角色定义）
│   ├── project-master-plan.md           #   本文档（全局步骤规范）
│   ├── conversation-log.md              #   对话日志（每轮追加）
│   └── phase-reports/                   #   各阶段产出报告
│       ├── phase0-project-initiation.md
│       ├── phase1-architecture-design.md
│       ├── phase2-infra-setup.md
│       ├── phase3a-finetune-report.md
│       ├── phase3b-rag-report.md
│       ├── phase3c-prompt-report.md
│       ├── phase3d-agent-report.md
│       ├── phase4-integration-report.md
│       ├── phase5-deployment-report.md
│       └── phase6-operations-log.md
│
├── openspec/                            # SDD 规格层（AI+人共读）
│   ├── config.yaml
│   ├── specs/                           #   6大域 Source of Truth
│   │   ├── fine-tuning/spec.md
│   │   ├── rag/spec.md
│   │   ├── prompt/spec.md
│   │   ├── agent/spec.md
│   │   ├── api-service/spec.md
│   │   └── java-bridge/spec.md
│   └── changes/                         #   变更提案
│       ├── phase1-qlora-fine-tuning/    #     ✅ 已创建
│       ├── phase2-rag-knowledge-base/   #     ⏳ 阶段三(3B)时创建
│       ├── phase3-prompt-templates/     #     ⏳ 阶段三(3C)时创建
│       ├── phase4-business-agent/       #     ⏳ 阶段三(3D)时创建
│       └── phase5-microservice-deploy/  #     ⏳ 阶段四时创建
│
├── src/                                 # Python AI 服务源码
│   ├── common/                          #   公共模块（日志/配置/工具）
│   ├── fine_tuning/                     #   阶段三(3A): 微调模块
│   ├── rag/                             #   阶段三(3B): RAG模块
│   ├── prompt/                          #   阶段三(3C): Prompt模板模块
│   ├── agent/                           #   阶段三(3D): Agent模块
│   └── api/                             #   阶段四: FastAPI服务层
│
├── models/                              # 模型权重（.gitignore 排除）
├── data/                                # 业务数据
├── configs/                             # 配置文件
├── tests/                               # 测试代码
├── main.py                              # 项目入口
├── requirements.txt                     # Python依赖
└── .gitignore
```

---

## 四、每阶段工作流（SDD 驱动）

```
确认入口条件 → 创建 Change Proposal → 编写 Design + Tasks → 逐项编码实施 → 验证达标 → 写阶段报告 → 归档进入下一阶段
```

---

## 五、当前进度

| 阶段 | 状态 | 备注 |
|------|------|------|
| 阶段零：立项启动 | ✅ 已完成 | 项目愿景/角色/方法论已在对话#001确认 |
| 阶段一：需求与架构 | ✅ 已完成 | 6域规格+双系统铁律已在config.yaml和specs/中定义 |
| 阶段二：基础设施 | 🟡 进行中 | SDD骨架✅ 目录规范✅ 环境确认❌ 公共模块❌ |
| 阶段三：AI核心开发 | 🔲 待阶段二 | 3A~3D 四个子阶段 |
| 阶段四：融合联调 | 🔲 待阶段三 | — |
| 阶段五：部署上线 | 🔲 待阶段四 | — |
| 阶段六：持续运营 | 🔲 待阶段五 | — |
