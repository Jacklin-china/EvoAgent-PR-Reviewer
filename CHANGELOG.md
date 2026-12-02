# 更新日志 (Changelog)

本项目的所有重要变更都记录在此文件中。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本 (SemVer)](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 计划中

- 扩充真实 PR 基准评测样本，并公布可复现的准确率与成本对比数据
- 补齐 Web 工作台的操作截图与交互文档
- 提供 `pre-commit` 配置与更细粒度的静态检查

## [1.0.0] - 2026-12-02

首个公开版本，包含完整的代码审查闭环能力。

### 新增 (Added)

- **多 Agent 协作内核**：`Lead` 风险拆解与 Skill 路由，`Security` 与 `Correctness/Reliability` Worker 并发取证，`Critic` 去来源盲审，`Lead` 最终裁决。
- **`FindingGate` 四重机器硬门禁**：新增行位置校验、强证据与 `evidence_id` 调用链校验、置信度阈值（默认 `>= 0.55`）、修复与测试建议校验。
- **零框架自研运行时**：`AgentRuntime` 有界节点调度、`ReviewHarness` 三阶段状态机、`ToolRegistry` 参数契约校验、两级 Checkpoint 断点续跑与协作式取消。
- **无损分批审查引擎**：按文件 / hunk / 变更行确定性拆批，`MeteredClient` 预扣 Token 预算，额度耗尽后 `PAUSED_BUDGET` 暂停并支持追加额度续跑。
- **`SKILL.md` 插件体系**：内置 9 个审查领域 Skill，磁盘动态发现、工具与角色权限取交集、隔离校验与热重载。
- **Prompt 与 Skill 自进化闭环**：误报 / 漏报 / 坏修复回流，根因分析生成候选版本，离线验证集 + Holdout 双重回放门禁，灰度 / 影子发布与一键回滚。
- **双后端持久化与队列**：本地 `SQLite` + 进程内线程池；生产 `PostgreSQL` + `Redis Streams`（ACK / 租约 / 指数退避 / 死信队列）。
- **运维与可观测能力**：RBAC 多租户隔离、不可变审计日志、Prometheus `/metrics`、OpenTelemetry 追踪与告警查询。
- **自动修复链路**：`patching` 生成 Unified Patch，`verifier` 执行编译与测试门禁，通过后提交到 `evoagent/fix-pr-*` 分支。
- **GitHub 集成**：Webhook（HMAC-SHA256 签名 + 幂等去重）接收 PR 事件，支持 PR 评论 Upsert 回写。
- **工程化配套**：Docker Compose 编排（应用 + PostgreSQL 16 + Redis 7）、GitHub Actions CI、Issue / PR 模板与 19 套自动化测试。

### 修复 (Fixed)

- 小上下文窗口下输出预留过高会挤占输入预算：输出预留现限制为上下文窗口的一半，避免可发送输入上限被压到分批 Diff 预算之下（`evoagent/context_manager.py`）。

[Unreleased]: https://github.com/Jacklin-china/EvoAgent-PR-Reviewer/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Jacklin-china/EvoAgent-PR-Reviewer/releases/tag/v1.0.0
