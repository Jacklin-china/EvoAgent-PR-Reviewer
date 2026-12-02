# 安全策略 (Security Policy)

## 生产部署安全检查清单

在将 EvoAgent 暴露至内网共享环境或公网（含通过 `cloudflared` / `ngrok` 转发 Webhook）前，请务必确认以下配置：

1. **开启认证**：设置 `EVOAGENT_AUTH_REQUIRED=true`，切勿在公网环境中保持 `false`。
2. **高强度独立密钥**：
   - `EVOAGENT_AUTH_SECRET` 必须至少包含 **32 字节**随机数据；
   - `EVOAGENT_GITHUB_WEBHOOK_SECRET` 必须使用**独立生成的随机密钥**，严禁与 `EVOAGENT_AUTH_SECRET` 混用。
3. **强管理员密码**：首次启动设置强 `EVOAGENT_BOOTSTRAP_ADMIN_PASSWORD`，不要使用示例占位符。
4. **GitHub PAT 最小权限原则**：
   - 仅读公开仓库且不回写评论：无需配置 `EVOAGENT_GITHUB_TOKEN`；
   - 读私有仓库 PR Diff：`Contents: Read`、`Pull requests: Read`；
   - 评论回写：`Pull requests: Read and write`；
   - 自动修复分支提交：`Contents: Read and write`、`Pull requests: Read and write`。
5. **反向代理收敛暴露面**：长期部署建议仅向公网暴露 `/webhooks/github`（及按需 `/health`），不要直接把管理台和全部管理 API 暴露在公网。
6. **密钥不入库**：所有 API Key、Webhook Secret 与私钥文件路径均通过环境变量或 `.env`（已被 `.gitignore` 忽略）注入。

## 报告安全漏洞

如果你在代码中发现了潜在安全漏洞，**请勿直接在公开 Issue 中披露利用细节**。请通过仓库安全入口（GitHub Security Advisories）或私信维护者提交复现步骤与影响范围说明。
