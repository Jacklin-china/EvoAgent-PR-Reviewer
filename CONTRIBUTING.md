# 贡献指南 (Contributing to EvoAgent)

感谢关注与参与 EvoAgent PR Reviewer 的改进！

## 开发环境搭建

1. 建议使用 **Python 3.11**：
   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   Copy-Item .env.example .env
   ```
2. 运行完整自动化测试套件（使用内置模拟模型，无需真实 API Key）：
   ```powershell
   python -m unittest discover -s tests -v
   ```

## 如何新增一个 Agent Skill

每个 Skill 位于 `skills/<skill-name>/SKILL.md`：

1. 目录名与 YAML frontmatter 中的 `name` 必须完全一致，仅使用小写字母、数字和连字符（例如 `cache-review`）。
2. `description` 应简洁明确地说明“何时启用该 Skill”，供 `Lead` 路由使用。
3. `allowed-tools` 只声明该领域审查确实需要的已有仓库工具名称；运行时会自动与角色权限取交集。
4. Markdown 正文请编写为可执行的审查协议：包含任务边界、适用/不适用范围、逐步调查步骤、误报排除规则以及修复/验证要求。
5. 新增或修改后，可调用 `POST /v1/skills/reload` 或运行 `tests/test_skill_evolution.py` 验证包解析与资源边界安全。

## 提交规范

- 严禁提交 `.env`、真实 API Key、私钥文件（`*.pem`, `*.key`）、`*.db` 或本地可执行文件。
- 建议遵循 Conventional Commits 风格：`feat:`、`fix:`、`docs:`、`refactor:`、`test:`。
- 提交 PR 前请确保 `python -m unittest discover -s tests -v` 全部通过。
