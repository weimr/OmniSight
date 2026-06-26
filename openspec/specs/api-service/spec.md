# API Service Domain Spec（AI微服务域）

> 本规格定义 Python AI 微服务的 FastAPI 封装、接口设计、部署与运维要求。

## 1. 域职责边界

本域**仅负责**以下能力：
- FastAPI 服务的搭建与路由设计
- 模型推理、RAG 检索、Agent 执行的 HTTP 接口封装
- 异步任务的消息队列集成（RabbitMQ）
- Docker 容器化部署与监控

本域**不涉及**：
- 模型微调训练逻辑（归 fine-tuning 域）
- 知识库内容构建（归 rag 域）
- Java 中台侧的代码改造（归 java-bridge 域）

## 2. 核心需求

### Requirement: API 接口设计
系统 SHALL 提供 RESTful 风格的 AI 服务接口。

#### Scenario: 核心接口定义
- GIVEN AI 服务需要对外提供能力
- WHEN 设计 API 接口时
- THEN MUST 提供以下核心接口：

| 接口 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 智能问答 | POST | `/api/v1/chat` | 通用业务问答（调用 RAG + LLM） |
| Agent 任务 | POST | `/api/v1/agent/task` | 提交 Agent 多步任务 |
| 任务状态 | GET | `/api/v1/agent/task/{task_id}` | 查询异步任务状态 |
| 知识库检索 | POST | `/api/v1/rag/search` | 直接检索 RAG 知识库 |
| 知识库更新 | POST | `/api/v1/rag/ingest` | 文档入库（增量更新） |
| 模型信息 | GET | `/api/v1/health` | 服务健康检查 |

#### Scenario: 请求响应规范
- GIVEN 接口需要标准化
- WHEN 定义请求响应格式时
- THEN 所有响应 MUST 遵循统一结构：
```json
{
  "code": 200,
  "message": "success",
  "data": {},
  "trace_id": "uuid",
  "timestamp": "ISO8601"
}
```
- AND 错误响应 MUST 包含错误码和详细错误信息
- AND 所有接口 MUST 支持请求追踪（trace_id 贯穿日志链路）

#### Scenario: 接口鉴权
- GIVEN AI 服务需要安全控制
- WHEN 调用接口时
- THEN MUST 支持 API Key 鉴权（请求头 `X-API-Key`）
- AND MUST 支持 JWT Token 鉴权（与 Java 中台统一认证对接）
- AND 鉴权失败返回 401 + 明确错误信息

### Requirement: 异步任务支持
系统 SHALL 支持长耗时任务的异步执行。

#### Scenario: 异步任务提交
- GIVEN Agent 任务可能耗时较长
- WHEN 提交异步任务时
- THEN 接口 MUST 立即返回 `task_id`
- AND 任务 MUST 投递到 RabbitMQ 队列
- AND 客户端通过 `task_id` 轮询任务状态

#### Scenario: 消息队列集成
- GIVEN 需要与 Java 中台异步通信
- WHEN 配置消息队列时
- THEN MUST 使用 RabbitMQ 作为消息中间件
- AND 队列命名规范：`omnisight.ai.{domain}.{action}`
- AND 消息格式 MUST 为 JSON，包含 `trace_id` 用于链路追踪

### Requirement: 服务可观测性
系统 SHALL 提供完整的日志、监控和异常兜底。

#### Scenario: 日志规范
- GIVEN 服务运行需要可追溯
- WHEN 记录日志时
- THEN MUST 使用结构化日志（JSON 格式）
- AND 每条日志 MUST 包含 `trace_id`
- AND 日志级别 MUST 可配置（DEBUG/INFO/WARN/ERROR）
- AND 模型推理输入输出 MUST 记录（用于质量审计）

#### Scenario: 健康检查与监控
- GIVEN 服务需要运维监控
- WHEN 暴露监控端点时
- THEN `/api/v1/health` MUST 返回：
  - 服务状态（up/down）
  - 模型加载状态
  - 向量库连接状态
  - GPU/CPU 使用率
  - 队列积压数量

#### Scenario: 异常兜底
- GIVEN 模型推理可能异常
- WHEN 推理出错时
- THEN MUST 返回友好的降级响应（非 500 裸错误）
- AND MUST 触发告警（日志 + 可选 Webhook 通知）
- AND 模型 OOM 时 MUST 自动降级到 CPU 推理（如果配置允许）

## 3. 依赖关系

```
本域输入 ← agent 域（Agent 执行引擎）
本域输入 ← rag 域（RAG 检索服务）
本域输入 ← prompt 域（Prompt 模板加载）
本域输出 → java-bridge 域（HTTP 接口供 Java Feign 调用）
```

## 4. 技术约束

| 约束项 | 要求 |
|--------|------|
| Web 框架 | FastAPI ≥ 0.100.0 |
| 异步引擎 | uvicorn + gunicorn |
| 消息队列 | RabbitMQ（pika 库） |
| 容器化 | Docker + Docker Compose |
| 日志 | structlog / loguru |
| 监控 | Prometheus + Grafana（可选） |
| 部署端口 | 默认 8000 |
