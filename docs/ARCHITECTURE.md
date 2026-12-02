# EvoAgent 系统深度架构设计

本文档说明 EvoAgent PR Reviewer 的核心工程设计思想、模块边界与关键状态流转。

---

## 1. 设计原则

1. **零第三方重型编排框架**：不引入 LangChain / LangGraph，全栈依赖控制在 `requirements.txt` 中的 6 个轻量基础包内，确保 Checkpoint、预算、重试和取消的 100% 控制权。
2. **确定性边界 + 概率性推理**：Diff 行号解析、工具参数 Schema 校验、Token 预扣计量、状态机合法转换和 `FindingGate` 硬门禁全部由确定性 Python 代码把守；大模型仅在受控协议内完成推理、取证与总结。
3. **存储与队列双模解耦**：本地零配置即可运行于 `SQLite + 进程内线程池队列`；生产环境通过 `EVOAGENT_DATABASE_URL` 与 `EVOAGENT_REDIS_URL` 无缝切换至 `PostgreSQL + Redis Streams`。

---

## 2. 两层状态机与可恢复运行时 (`ReviewHarness` + `AgentRuntime`)

- **`evoagent/runtime.py` (`AgentRuntime`)**：完全业务无关的有界节点图执行器，提供：
  - 基于 `time.monotonic()` 的协作式步数 (`max_steps`) 与耗时 (`timeout_seconds`) 守门；
  - 每次节点尝试前的 `cancel_check` 协作式取消检查；
  - 按节点覆盖的失败重试策略与 `non_retryable`（`ValueError`, `RuntimeCancelled`, `RuntimeBudgetExceeded`）快速失败分流；
  - `ToolRegistry` 显式工具目录与轻量化参数契约校验（防止未知字段、缺失必填项及 Python `bool` 继承 `int` 的类型误判）。
- **`evoagent/harness.py` (`ReviewHarness`)**：将 PR 审查映射为 `planning -> executing -> reviewing` 三个持久化节点：
  - 使用 `ALLOWED` 白名单严控业务状态转换，并用 `threading.local()` 隔离并发 Worker 线程上下文；
  - 恢复时依据已完成的节点 Checkpoint 反推起始业务状态并跳过已完成节点，避免重跑昂贵的模型调用。

---

## 3. 层级式四角色协作与硬门禁 (`agentic_core.py` + `gates.py`)

```mermaid
sequenceDiagram
    participant S as 确定性 Scanner & AST
    participant L as Lead Agent
    participant W as Security / Reliability Workers
    participant C as Critic Agent (盲审)
    participant G as FindingGate

    S->>L: 提供新增行定位与强证据预筛候选
    L->>W: 生成带目标、文件范围与 Skill 的 Assignment
    par 线程池并发取证
        W->>W: BoundedRole 循环调用仓库工具并绑定 evidence_id
    end
    W-->>L: 上报候选 Finding 与工具观测账本
    opt 高风险任务且证据不足 (最多1轮)
        L->>W: 按 assignment_id 下发返工指导
        W-->>L: 返回补充证据后的修正结果
    end
    L->>C: 剥离来源标识 (source/sources) 进行盲审
    C-->>L: 返回接受/拒绝意见、反例与置信度调整
    L->>G: 提交最终裁决的候选列表
    G->>G: 校验新增行位置 / 证据链 / 置信度>=0.55 / 修复与测试建议
    G-->>S: 输出正式 Findings 与 rejected_findings 审计记录
```

- **两级 Checkpoint**：外层节点存档在 `checkpoints` 表；内层 `AgenticReviewer` 会话同时将委派计划、Worker 结果、返工状态、Critic 意见与 `ExecutionLedger` 账本一并持久化，恢复时不丢失崩溃前的真实 Token 消耗。

---

## 4. 无损分批审查与上下文管理 (`batch_review.py` + `context_manager.py`)

- **语义上下文压缩 (`context_manager.py`)**：结合 `agent_context_window_tokens` 与各子预算，按风险对 Hunk 排序，并对历史工具 Observation 执行保留近期详情 + 压缩早期输出的预算裁剪。
- **无损分批计量 (`review_batches.py` + `batch_review.py`)**：
  - 将大 Diff 按文件、Hunk 和变更行确定性拆批并保留原文与行号（二进制与文件元信息单独列出）；
  - `MeteredClient` 在调用模型前估算并预扣预算；额度耗尽时将任务优雅切换至 `PAUSED_BUDGET`，等待通过 `POST /v1/tasks/{id}/resume` 传 `additional_tokens` 后复用已完成批次断点续跑；
  - 对外通过 `execution.coverage` 如实汇报已审/未审批次。

---

## 5. 记忆管理、Skill 插件与自进化闭环

- **三层隔离记忆 (`memory.py`)**：支持 Working（TTL 自动过期）、Episodic 与 Semantic 记忆，严格按 `(tenant_id, repository)` 隔离召回，写入前经过基于当前变更的证据校验。
- **Agent Skill 规范 (`skills.py`)**：动态扫描 `skills/<name>/SKILL.md` 的 YAML frontmatter 与 Markdown 指令正文；`read_skill_resource` 通过路径规范化阻止目录穿越与符号链接逃逸；Worker 实际可用工具集为 `角色权限 ∩ Skill allowed-tools`。
- **回放门禁自进化 (`evolution.py` + `skill_evolution.py` + `rollout.py`)**：
  - 人工反馈或执行故障流入 `failure_cases`；
  - `RootCauseEvolutionGenerator` 基于失败案例生成候选 Prompt 或 `SKILL.md` 工件；
  - 候选版本必须在离线验证集 + 独立 Holdout 集上回放评测，满足最小提升阈值且受保护指标零退步才能进入 `ready`；
  - `ReleaseManager` 支持按百分比灰度（Canary）与影子流量对比（Shadow）及异常自动回滚。

---

## 6. 生产持久化与异步可靠投递

- **双存储实现 (`store.py` / `postgres_store.py`)**：通过 `create_store()` 自动切换 SQLite 与 PostgreSQL；提供任务租约锁 (`review_leases`) 与后台心跳续期防止并发重跑或崩溃死锁。
- **可靠任务队列 (`task_queue.py`)**：生产启用 `EVOAGENT_REDIS_URL` 后使用 Redis Streams 消费者组，支持 `XACK`、Worker 租约认领（Lease）、指数退避重试及超过 `queue_max_attempts` 后自动落入死信队列（DLQ）并支持 API 重放。
