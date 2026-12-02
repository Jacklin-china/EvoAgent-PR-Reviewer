<div align="center">

# 🛡️ EvoAgent PR Reviewer

**Zero-Framework, Self-Evolving Multi-Agent PR Code Review & Automated Repair System**  
不依赖重型 Agent 框架、具备自研持久化运行时、无损分批计量与自进化评测闭环的企业级代码审查智能体

[![CI](https://github.com/Jacklin-china/EvoAgent-PR-Reviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/Jacklin-china/EvoAgent-PR-Reviewer/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Architecture](https://img.shields.io/badge/Architecture-Zero--Framework%20Multi--Agent-6f42c1)](#-系统架构)
[![Docker](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?logo=docker&logoColor=white)](docker-compose.yml)
[![Release](https://img.shields.io/github/v/release/Jacklin-china/EvoAgent-PR-Reviewer?color=6f42c1&label=release)](https://github.com/Jacklin-china/EvoAgent-PR-Reviewer/releases)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)

[核心特性](#-核心特性-why-evoagent) •
[系统架构](#-系统架构) •
[目录结构](#-项目结构) •
[快速开始](#-快速开始) •
[GitHub 接入](#-github-webhook-接入) •
[API 速查](#-api-速查) •
[Skill 插件](#-agent-skills-体系) •
[评测与自进化](#-评测与自进化) •
[常见问题](#-常见问题-faq)

</div>

---

## 📖 Overview (English)

EvoAgent PR Reviewer is a self-hosted, self-evolving multi-agent pull-request review and repair service written in Python 3.11. It runs without any third-party agent orchestration framework: a hand-written runtime manages step and time budgets, node-level retries, checkpoints, and cooperative cancellation.

Every finding must pass a four-part deterministic gate — changed-line anchoring, exact evidence with call chains, a confidence threshold, and an actionable fix or test suggestion — so hallucinated or out-of-diff comments are rejected before they reach the report. A feedback loop turns false positives, missed issues, and rejected patches into candidate prompt or `SKILL.md` revisions, which are only promoted after replaying an offline validation set plus a holdout set without metric regression.

It ships with SQLite plus an in-process worker pool for a zero-dependency local start, and switches to PostgreSQL plus Redis Streams (ACK, leases, exponential backoff, dead-letter queue) through environment variables for production. Deployment options cover local Python, Docker Compose, and GitHub Webhook integration.

> 中文读者可直接阅读下方章节；文档主体为中文，关键接口与配置项保留英文原名。

---

## ✨ 核心特性 (Why EvoAgent?)

EvoAgent 并非简单的“把 Diff 丢给大模型提问”，而是一套围绕**确定性工程边界 + 概率性模型推理**打造的完整工程系统：

- **🧠 层级式四角色多 Agent 协作**：`Lead` 拆解风险与动态路由 Skill → `Security` 与 `Correctness/Reliability` 线程池并发使用仓库/AST/Git/Scanner 工具取证 → `Critic` 去来源盲审寻找反例 → `Lead` 最终裁决（普通任务固定单轮 5 次调用；高风险任务最多允许 1 轮返工）。
- **🛡️ 四重机器硬门禁 (`FindingGate`)**：强制校验新增行位置、精确证据/`evidence_id`/调用链、置信度阈值（默认 `>= 0.55`）及修复/测试建议，拒绝大模型幻觉与越界刷屏。
- **⚙️ 零第三方编排框架的自研 Runtime & Harness**：手写 `AgentRuntime` + `ReviewHarness` + `ToolRegistry` 参数契约校验，原生管理步数/耗时预算、节点级重试、协作式取消与两级 Checkpoint 断点续跑。
- **📦 无损分批审查与可计量暂停 (`PAUSED_BUDGET`)**：大 PR 按文件/hunk/变更行确定性拆批并保留原文；`MeteredClient` 预扣 Token 预算，额度耗尽后优雅暂停并支持追加额度从已完成批次续跑。
- **🧩 标准化 `SKILL.md` 插件与权限收窄**：磁盘动态发现 9 大审查领域 Skill，只暴露名称/描述给 `Lead` 路由，选中后注入完整协议并将工具权限与角色权限取交集，支持隔离校验与热重载。
- **🔄 反馈驱动 Prompt & Skill 自进化闭环**：收集误报/漏报与坏修复 → 根因分析生成候选版本 → 离线验证集 + Holdout 双重回放门禁（指标无退步方可 `ready`）→ 支持灰度/影子发布（Canary / Shadow）与一键回滚。
- **🔧 本地零依赖 ↔ 生产分布式一键切换**：本地默认 `SQLite + 进程内线程池队列` 开箱即用；生产通过环境变量一键切换 `PostgreSQL + Redis Streams`（ACK / 租约 / 指数退避 / 死信队列 DLQ），内置 RBAC 多租户隔离、不可变审计、Prometheus `/metrics` 与 OpenTelemetry 追踪。

---

## 🏗️ 系统架构

### 整体分层架构

```mermaid
flowchart TD
    IN["HTTP API / Web 工作台 / GitHub PR Webhook"] --> SVC["ReviewService 应用总装层\n(认证 RBAC · 多租户隔离 · 任务创建)"]
    SVC --> Q{"同步 / 异步队列"}
    Q -->|同步直调| ORCH
    Q -->|异步投递| TQ["TaskQueue\n(进程内线程池 / Redis Streams + ACK/Lease/DLQ)"] --> ORCH

    subgraph ORCH ["执行编排与持久化运行时"]
        BR["BatchReview 无损分批计量引擎\n(MeteredClient 预扣 · PAUSED_BUDGET 断点续跑)"]
        RH["ReviewHarness 三阶段状态机\n(planning -> executing -> reviewing)"]
        RT["AgentRuntime 有界节点调度器\n(两级 Checkpoint · 重试 · 协作式取消)"]
        BR --> RT
        RH --> RT
    end

    ORCH --> CORE["多 Agent 协作内核 (agentic_core.py)"]
    CORE --> GATE["FindingGate 四重硬门禁 (gates.py)"]
    GATE --> STORE["TaskStore (SQLite / PostgreSQL)"]
    STORE --> OUT["Markdown/JSON 报告 · PR 评论 Upsert · 反馈回流自进化 · Draft PR 自动修复"]
```

### 多 Agent 协作与硬门禁链路

```mermaid
flowchart LR
    D["统一 Diff + 确定性 Scanner"] --> L1["Lead 委派\n选择 Skill · 评估风险"]
    L1 --> W1["Security Worker\n(BoundedRole + 工具取证)"]
    L1 --> W2["Correctness/Reliability Worker\n(BoundedRole + 工具取证)"]
    W1 --> L2["Lead 评估结果"]
    W2 --> L2
    L2 -->|高风险且缺证据: 最多1轮| RW["原 Worker 返工补充取证"] --> L2
    L2 -->|评估完成| CR["Critic 去来源盲审\n寻找反例与证据缺口 (不新建问题)"]
    CR --> L3["Lead 最终裁决发布索引"]
    L3 --> FG["FindingGate 硬门禁\n新增行 / 强证据 / 置信度>=0.55 / 修复与测试"]
    FG --> RPT["ReviewReport"]
```

> 更多架构细节（两级 Checkpoint 恢复、上下文压缩、三层记忆、自进化回放门禁等）请参阅 [架构设计文档](docs/ARCHITECTURE.md)。

---

## 📁 项目结构

```text
EvoAgent-PR-Reviewer/
├── evoagent/                  # 核心后端服务与智能体引擎（Python 3.11）
│   ├── api.py                 # 零框架 HTTP 服务、静态工作台与 REST 路由
│   ├── auth.py                # 登录鉴权、Session Token、RBAC 与租户校验
│   ├── service.py             # ReviewService 依赖装配与业务入口
│   ├── harness.py             # ReviewHarness 三阶段状态机与外层 Checkpoint
│   ├── runtime.py             # AgentRuntime 节点执行器与 ToolRegistry Schema 校验
│   ├── agentic_core.py        # Lead / Security / Reliability / Critic 协作引擎
│   ├── repository_tools.py    # 仓库源码、AST、Symbol、Git、Scanner 取证工具集
│   ├── context_manager.py     # Token 预算感知的语义上下文压缩与 Hunk 排序
│   ├── batch_review.py        # 无损分批编排与 MeteredClient 计量暂停/续跑
│   ├── review_batches.py      # Diff 无损拆批、覆盖率与元信息保留
│   ├── gates.py               # FindingGate 四重机器硬门禁
│   ├── memory.py              # 租户/仓库隔离的 Working / Episodic / Semantic 记忆
│   ├── skills.py              # SKILL.md 动态扫描、权限交集与安全资源读取
│   ├── evolution.py           # Prompt 反馈回流、回放评测与版本发布门禁
│   ├── skill_evolution.py     # Skill SKILL.md 工件进化、SHA-256 校验与回放门禁
│   ├── patching.py & verifier.py # LLM Unified Patch 生成与编译/测试门禁修复闭环
│   ├── store.py & postgres_store.py # SQLite 与 PostgreSQL 双后端持久化存储
│   └── task_queue.py          # 内存队列 & Redis Streams（ACK / 租约 / 重试 / DLQ）
├── skills/                    # 内置 9 个标准 Agent Skill 包（SKILL.md）
├── web/                       # 内置 Web 管理台与审查工作台前端（HTML/CSS/JS）
├── scripts/                   # 离线对比实验、数据集导入与自进化验证脚本
├── evaluation_data/           # 评测数据集（pr_diff_100.jsonl, prompt_evolution_130.jsonl）
├── tests/                     # 19 套单元与集成测试（含 fake 模型隔离测试）
├── docs/                      # 深度架构文档
├── .github/                   # GitHub Actions CI 工作流与 Issue/PR 模板
├── Dockerfile & docker-compose.yml # 生产级容器编排（App + PostgreSQL 16 + Redis 7）
├── .env.example               # 完整环境变量说明模板
├── RUN-LOCAL.md               # Windows / macOS / Linux 本地运行极简指南
├── CHANGELOG.md               # 版本更新日志（Keep a Changelog 格式）
├── CODE_OF_CONDUCT.md         # 社区行为准则
└── requirements.txt           # 极简运行时依赖（仅 6 个核心包）
```

---

## 🚀 快速开始

### 方式一：本地极简运行（SQLite，无需安装数据库与 Redis）

推荐使用 **Python 3.11**（更详细系统命令见 [RUN-LOCAL.md](RUN-LOCAL.md)）：

```powershell
# 1. 创建虚拟环境并安装依赖
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. 复制环境变量模板并配置模型（如 DeepSeek）
Copy-Item .env.example .env
```

编辑根目录 `.env`，填入你的模型配置（支持 `deepseek`、`openrouter-deepseek-free`、`openrouter-free` 或任意 OpenAI 兼容端点 `custom`）：

```dotenv
EVOAGENT_LLM_PROVIDER=deepseek
EVOAGENT_DEEPSEEK_API_KEY=<填你自己的真实APIKey>

# 若需暴露到公网或开启登录鉴权，请务必启用认证与随机 32+ 字节密钥
EVOAGENT_AUTH_REQUIRED=true
EVOAGENT_AUTH_SECRET=<至少32字节随机密钥>
EVOAGENT_BOOTSTRAP_ADMIN_USERNAME=admin
EVOAGENT_BOOTSTRAP_ADMIN_PASSWORD=<至少10位强密码>
```

```powershell
# 3. 启动服务（默认监听 http://127.0.0.1:8080）
.\.venv\Scripts\python.exe -m evoagent
```

启动后访问 `http://127.0.0.1:8080/` 打开 Web 管理台与审查工作台，或通过 API 提交 Diff：

```powershell
$session = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/v1/auth/login `
  -ContentType 'application/json' `
  -Body (@{username='admin'; password='<你的密码>'} | ConvertTo-Json)
$headers = @{Authorization="Bearer $($session.access_token)"}

Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/v1/reviews `
  -Headers $headers -ContentType 'application/json' `
  -Body (@{
    repository = 'demo/api'
    pull_request = 12
    mode = 'agentic'
    diff = "diff --git a/app.py b/app.py`n--- a/app.py`n+++ b/app.py`n@@ -1 +1,2 @@`n+password = 'secret'`n+eval(user_input)"
  } | ConvertTo-Json)
```

### 方式二：Docker Compose 生产模式（PostgreSQL 16 + Redis 7）

```bash
# 先按需修改 .env 中的模型密钥与认证密码
docker compose up -d --build
```

`docker-compose.yml` 会自动拉起 `postgres:16-alpine`、`redis:7-alpine`（开启 AOF 持久化）和 `evoagent` 服务，等待健康检查通过后监听 `8080` 端口。

---

## 🔗 GitHub Webhook 接入

EvoAgent 支持通过 **GitHub 仓库 Webhook + 公网 HTTPS 转发 + Fine-grained PAT** 接收 `pull_request` 事件（`opened`、`reopened`、`synchronize`），无需创建 GitHub App 也能完成自动审查与评论回写：

1. **环境变量配置**：设置独立的 `EVOAGENT_GITHUB_WEBHOOK_SECRET`（与 `EVOAGENT_AUTH_SECRET` 隔离）和按最小权限授权的 `EVOAGENT_GITHUB_TOKEN`（只审公开仓库且不回写时可不设）；如需自动评论回写，设置 `EVOAGENT_AUTO_POST_REVIEW=true`。
2. **建立本地公网转发**：使用 `cloudflared tunnel --url http://127.0.0.1:8080` 或 `ngrok http 8080` 获取 HTTPS 公网地址（暴露公网时务必保持 `EVOAGENT_AUTH_REQUIRED=true`）。
3. **在 GitHub 仓库配置 Webhook**：`Settings → Webhooks → Add webhook`，Payload URL 填 `https://<公网域名>/webhooks/github`，Content type 选 `application/json`，Secret 与环境变量保持一致，事件勾选 **Pull requests**。
4. **验证连接**：`GET /health` 返回 `200`，PR 触发后 Webhook Deliveries 应收到 `202 Accepted`。

---

## 📡 API 速查

> 单份 `diff` 默认上限 `1 MiB`，`agentic` 任务默认单次上限 `8` 步 / `120` 秒（均可在 `.env` 中配置）。

<details>
<summary><b>点击展开完整 REST API 列表（鉴权 / 审查 / 修复 / 自进化 / 可观测）</b></summary>

| 分组 | 方法 | 路径 | 说明 |
| :--- | :--- | :--- | :--- |
| **系统与鉴权** | `GET` | `/health` | 服务健康检查、当前模型与队列后端状态 |
| | `POST` | `/v1/auth/login` | 登录并签发租户绑定的短期 Bearer Token |
| **审查与工作台** | `POST` | `/v1/reviews` / `?async=true` | 创建同步或异步代码审查任务 |
| | `GET` | `/v1/tasks/{id}` | 获取任务状态、执行轨迹、协作记录与报告 |
| | `GET` | `/v1/tasks/{id}/report` | 获取渲染后的 Markdown 报告 |
| | `POST` | `/v1/tasks/{id}/cancel` | 请求协作式取消未完成任务 |
| | `POST` | `/v1/tasks/{id}/resume` | 从最近 Checkpoint 续跑或传 `additional_tokens` 恢复 `PAUSED_BUDGET` 任务 |
| | `POST` | `/v1/tasks/{id}/accept` | 提交 `report_revision` 确认站内文本报告 |
| **修复与反馈** | `POST` | `/v1/tasks/{id}/fix` | 生成经验证的修复补丁并提交到新分支 `evoagent/fix-pr-*` |
| | `GET/POST` | `/v1/tasks/{id}/feedback` | 查询或回流误报/漏报/坏修复（`skill_name` 默认 `llm-review`） |
| | `POST` | `/webhooks/github` | 接收 GitHub PR Webhook（HMAC-SHA256 签名 + 幂等去重） |
| **Prompt 与 Skill 自进化** | `POST` | `/v1/skills/reload` | 动态热重载磁盘中的 `SKILL.md` 包 |
| | `POST` | `/v1/evolution/auto` / `/propose` | 基于失败案例自动生成或指定评测 Prompt 候选版本 |
| | `GET/POST` | `/v1/evaluation/cases` | 查询或新增版本化评测样本 |
| | `GET` | `/v1/evolution/status` / `/runs` | 查询进化门禁就绪状态与历史回放对比记录 |
| | `POST` | `/v1/skill-evolution/auto` / `/propose` | 针对指定 `skill_name` 的 `SKILL.md` 工件生成与回放门禁 |
| | `POST` | `/v1/versions/{prompt\|skill}/{name}/{version}/publish` | 激活或灰度发布已通过门禁的版本（支持 `canary_percent` 与回滚） |
| **可观测与运维** | `GET` | `/metrics` | Prometheus 文本格式指标 |
| | `GET` | `/api/alerts` | 查询租户运行告警 |
| | `GET` | `/api/audit` | 查询不可变管理审计日志 |
| | `GET/POST` | `/api/queue/dead-letters` / `/v1/queue/dead-letters/replay` | 查看并重放死信队列任务 |
| | `GET/POST` | `/v1/deployments/llm-review` | 查询或配置灰度 / 影子流量发布策略 |

</details>

---

## 🧩 Agent Skills 体系

`skills/` 目录遵循标准的 `SKILL.md` 包规范（YAML frontmatter + 可执行审查协议正文）。运行时扫描目录后仅向 `Lead` 暴露 `name` 和 `description`；`Lead` 按任务选择 Skill 后，再将指令注入对应 Worker 上下文并将 `allowed-tools` 与角色权限取交集：

| Skill 名称 | 专注审查领域 |
| :--- | :--- |
| [`security-review`](skills/security-review/SKILL.md) | 越权、注入、敏感凭据泄露、不安全反序列化与危险调用链 |
| [`correctness-review`](skills/correctness-review/SKILL.md) | 状态机转换、边界条件、错误处理、数据丢失与不变量破坏 |
| [`reliability-review`](skills/reliability-review/SKILL.md) | 超时、重试风暴、并发竞态、资源生命周期、幂等性与故障恢复 |
| [`database-review`](skills/database-review/SKILL.md) | SQL 查询、事务边界、锁安全、迁移兼容性与数据一致性 |
| [`api-compatibility`](skills/api-compatibility/SKILL.md) | 公共 API、CLI 参数、配置、事件及序列化契约的向后兼容性 |
| [`performance-review`](skills/performance-review/SKILL.md) | 延迟瓶颈、无界循环、高内存开销、阻塞 I/O 与重复计算 |
| [`observability-review`](skills/observability-review/SKILL.md) | 关键外部 I/O、异步任务、重试与认证路径上的日志/指标/追踪缺失 |
| [`test-quality`](skills/test-quality/SKILL.md) | 变更行为测试覆盖、无效断言、脆弱夹具与未测失败路径 |
| [`code-quality`](skills/code-quality/SKILL.md) | 生产代码中遗留的未完成 `TODO` / `FIXME` 占位符 |

---

## 📊 评测与自进化

运行全量本地单元与集成测试（内置模拟模型，无需真实 API Key）：

```powershell
python -m unittest discover -s tests -v
```

对照新旧引擎（分批无损引擎 vs 存量引擎）在同一样本与模型上的效果与覆盖率：

```powershell
python scripts/compare_review_engines.py evaluation_data/pr_diff_100.jsonl --limit 10
```

`scripts/` 下还提供了受控准确率实验（`run_accuracy_experiment.py`）、Skill 进化实验（`run_skill_evolution_experiment.py`）、Prompt 进化验证（`run_prompt_evolution_proof.py`）与真实 PR 基准测试（`run_real_pr_benchmark.py`）。

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>本项目与「把 Diff 直接丢给大模型」的区别是什么？</b></summary>

模型输出不直接成为结论。所有候选问题必须经过 `FindingGate` 四重校验（新增行锚定、证据与调用链、置信度阈值、修复或测试建议），未通过的候选会被丢弃；同时 `Critic` 在不告知问题来源的前提下盲审，用于发现反例和证据缺口。审查还受步数、时间与 Token 预算约束，超额即暂停而非无限循环。
</details>

<details>
<summary><b>需要 GitHub App 吗？支持哪些模型提供方？</b></summary>

不需要 GitHub App。使用仓库 Webhook + Fine-grained PAT 即可接收 `pull_request` 事件并回写评论。模型侧支持 `deepseek`、`openrouter-deepseek-free`、`openrouter-free`，以及任意 OpenAI 兼容端点（`custom`）；切换仅需修改 `.env`。审查过程必须调用模型 API，完全离线场景仅适用于运行内置模拟模型的单元测试。
</details>

<details>
<summary><b>如何控制调用成本与超时风险？</b></summary>

`MeteredClient` 在每批请求前预扣 Token 预算，额度耗尽后任务进入 `PAUSED_BUDGET` 并保留已完成批次，追加额度可从中断处续跑；单份 Diff 默认上限 `1 MiB`，`agentic` 模式默认单次 `8` 步 / `120` 秒。上述阈值均可在 `.env` 中调整。
</details>

<details>
<summary><b>支持非 Python 仓库吗？</b></summary>

支持。审查链路以统一 Diff、行号锚定、Git 历史与确定性 Scanner 规则为基础，语言无关。需要说明的是，`ast_analyze` / `symbol` 等深度取证工具当前基于 Python 标准库 `ast` 实现，因此 Python 仓库的符号级定位最精确；其他语言更多依赖文本级取证与模型推理。
</details>

<details>
<summary><b>代码与数据会被发送到哪里？</b></summary>

仅发送到你在 `.env` 中自行配置的模型端点。服务本身无外部遥测上报，记忆按租户与仓库隔离存储（SQLite 或自建 PostgreSQL），审计日志不可变。若暴露公网，请务必开启 `EVOAGENT_AUTH_REQUIRED=true` 并配置独立强密钥，详见 [SECURITY.md](SECURITY.md)。
</details>

<details>
<summary><b>项目当前处于什么阶段？</b></summary>

`v1.0.0` 为可运行的公开版本，核心审查链路、自进化门禁与双后端部署均已具备并有自动化测试覆盖（84 个用例）。接口与 Skill 协议仍可能演进，升级前请关注 [CHANGELOG.md](CHANGELOG.md)。
</details>

---

## 📚 延伸阅读 & 开源协议

- 🏗️ [系统深度架构设计](docs/ARCHITECTURE.md)
- 💻 [本地快速运行指南](RUN-LOCAL.md)
- 📋 [版本更新日志](CHANGELOG.md)
- 🤝 [贡献与扩展 Skill 指南](CONTRIBUTING.md)
- 🌱 [社区行为准则](CODE_OF_CONDUCT.md)
- 🔐 [安全配置与漏洞上报策略](SECURITY.md)
- 📄 本项目基于 [MIT License](LICENSE) 开源。

---

<div align="center">

如果这个项目对你的代码审查流程有帮助，欢迎点一个 ⭐ Star 关注后续更新。

</div>
