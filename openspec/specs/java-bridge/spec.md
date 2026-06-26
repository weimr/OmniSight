# Java Bridge Domain Spec（Java中台对接域）

> 本规格定义 Java 中台与 Python AI 微服务的双向对接方案，遵循最小改动原则，不修改中台核心业务逻辑。

## 1. 域职责边界

本域**仅负责**以下能力：
- Java 中台侧的 Feign Client / HTTP 调用封装
- RabbitMQ 消息通信的生产者/消费者实现
- 业务数据同步机制（定时任务 + 事件监听）
- 统一认证与权限对接

本域**不涉及**：
- 中台核心业务逻辑的修改（严禁）
- Python AI 服务的内部实现（归 api-service 域）
- 模型训练或知识库构建（归 fine-tuning / rag 域）

## 2. 核心需求

### Requirement: 同步调用（HTTP/Feign）
系统 SHALL 通过 HTTP/Feign 实现同步场景的跨系统调用。

#### Scenario: Feign Client 封装
- GIVEN Java 中台需要同步调用 AI 服务
- WHEN 封装 Feign Client 时
- THEN MUST 提供独立的 Feign Client 接口类：`AiServiceFeignClient`
- AND MUST 配置超时（连接 5s，读取 30s）
- AND MUST 配置熔断降级（Hystrix/Sentinel fallback）
- AND 请求头 MUST 传递 `trace_id` 和 JWT Token

#### Scenario: 调用场景
- GIVEN 以下场景需要实时响应
- WHEN 触发同步调用时
- THEN 覆盖以下场景：
  - 用户在前端发起智能问答 → 调用 `/api/v1/chat`
  - 单据校验请求 → 调用 `/api/v1/agent/task`
  - 知识库即时检索 → 调用 `/api/v1/rag/search`

#### Scenario: 熔断与降级
- GIVEN AI 服务可能不可用
- WHEN Feign 调用失败时
- THEN MUST 触发熔断（连续失败 ≥ 5 次）
- AND 降级响应 MUST 返回预设的兜底文案
- AND MUST 记录熔断事件日志
- AND 熔断恢复 MUST 采用半开策略（定期探测）

### Requirement: 异步通信（RabbitMQ）
系统 SHALL 通过 RabbitMQ 实现异步场景的跨系统通信。

#### Scenario: 消息生产者（Java → Python）
- GIVEN 中台业务数据变更需要通知 AI 服务
- WHEN 发送消息时
- THEN MUST 使用以下队列：
  - `omnisight.ai.data.inventory_sync` — 库存数据同步
  - `omnisight.ai.data.order_sync` — 订货单数据同步
  - `omnisight.ai.data.dealer_sync` — 经销商档案同步
  - `omnisight.ai.task.submit` — 提交异步 Agent 任务
- AND 消息格式 MUST 为 JSON，包含 `trace_id` + `timestamp` + `data`

#### Scenario: 消息消费者（Python → Java）
- GIVEN AI 服务处理完成需要回调中台
- WHEN 接收 AI 结果时
- THEN MUST 使用以下队列：
  - `omnisight.java.result.agent_task` — Agent 任务结果回调
  - `omnisight.java.result.report` — 报表生成结果回调
- AND 消费者 MUST 支持幂等处理（通过 message_id 去重）

#### Scenario: 消息可靠性
- GIVEN 消息不能丢失
- WHEN 配置 RabbitMQ 时
- THEN MUST 启用消息持久化
- AND 消费者 MUST 使用手动 ACK
- AND 消费失败 MUST 进入死信队列（DLQ）
- AND DLQ 消息 MUST 支持人工重试

### Requirement: 数据同步机制
系统 SHALL 提供业务数据从中台到 AI 服务的同步能力。

#### Scenario: 定时全量同步
- GIVEN AI 服务需要完整业务数据
- WHEN 执行定时同步时
- THEN MUST 支持以下数据的全量同步：
  - 商品 SKU 档案（款色码、品类、季节属性）
  - 经销商档案（编码、名称、渠道类型、信用等级）
  - 价保政策（政策编号、适用范围、计算公式）
- AND 同步频率 MUST 可配置（默认每日凌晨）
- AND 同步 MUST 通过 RabbitMQ 消息发送（非直连数据库）

#### Scenario: 事件驱动增量同步
- GIVEN 业务数据实时变更
- WHEN 中台数据变更时
- THEN MUST 通过事件监听器捕获变更：
  - 订货单创建/审核/取消 → 发送 order_sync 消息
  - 库存变动（入库/出库/调拨） → 发送 inventory_sync 消息
  - 经销商信息变更 → 发送 dealer_sync 消息
- AND 增量同步 MUST 包含变更类型（CREATE/UPDATE/DELETE）

#### Scenario: 数据脱敏
- GIVEN 同步数据可能包含敏感信息
- WHEN 数据离开中台时
- THEN 手机号、身份证号等 MUST 脱敏处理
- AND 经销商结算价格 MUST 按权限控制可见范围

### Requirement: 认证与权限对接
系统 SHALL 实现双系统的统一认证。

#### Scenario: JWT Token 传递
- GIVEN Java 中台已有 JWT 认证体系
- WHEN AI 服务需要鉴权时
- THEN Java 侧 Feign 调用 MUST 在请求头传递 JWT Token
- AND Python 侧 MUST 验证 JWT 签名（共享密钥或公钥）
- AND Token 过期时 MUST 返回 401，由前端刷新后重试

## 3. 依赖关系

```
本域调用 → api-service 域（HTTP 调用 Python AI 服务接口）
本域输出 → rag 域（业务数据同步供知识库更新）
本域输入 ← agent 域（Agent 工具调用中台数据接口）
```

## 4. Java 中台改造点（最小改动清单）

| 改造点 | 改动范围 | 风险等级 |
|--------|---------|---------|
| 新增 `AiServiceFeignClient` | 新增文件，不改现有代码 | 低 |
| 新增 RabbitMQ 生产者配置 | 新增配置类 | 低 |
| 新增事件监听器（订单/库存变更） | 新增监听器，不改 Service 层 | 中 |
| 新增定时同步任务 | 新增 ScheduledTask | 低 |
| AI 服务 API Key 配置 | application.yml 新增配置项 | 低 |

## 5. 技术约束

| 约束项 | 要求 |
|--------|------|
| Spring Boot | 3.x |
| Spring Cloud | 2022.x+ |
| Feign 超时 | 连接 5s，读取 30s |
| RabbitMQ | 3.12+（Erlang 25+） |
| 消息格式 | JSON（Jackson 序列化） |
| 认证方式 | JWT（共享密钥验证） |
| 铁律 | **不修改中台核心业务逻辑** |
