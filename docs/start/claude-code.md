# Claude Code 从安装、代理隔离到高阶提效：开发者完整实战手册

[← 返回目录](../../README.md) · [网页版](https://claudeasy.com/claude-code)

Claude Code 是目前工程能力最强的终端 AI 编程代理，但国内开发者最常踩的两个坑——一是终端出口 IP 与浏览器不一致导致「登录即风控」，二是不会控上下文把 5 小时额度半小时烧空。这篇把工程最佳实践一次配齐。

<a id="install"></a>

## 一、安装与首次登录：先准备环境，再跑命令

在运行安装命令之前，请先确保你的机器满足两个前置条件：<strong>Node.js 18+（推荐 20 LTS）</strong>，以及**整机接管或终端与浏览器一致的纯净海外网络出口**。

**macOS / Linux / WSL 推荐安装命令**

```bash
# 方式一：官方原生安装脚本（推荐，自动处理更新）
curl -fsSL https://claude.ai/install.sh | bash

# 方式二：通过 npm 全局安装
npm install -g @anthropic-ai/claude-code

# 验证安装成功
claude --version
```

进入你的项目目录后输入 `claude`，首次启动会唤起默认浏览器进行 Anthropic OAuth 授权登录。**关键细节**：不要用装满乱七八糟代理插件的日常浏览器打开这个 OAuth 链接，建议使用已经通过 WebRTC / DNS 检测的专用干净浏览器（或专用 Profile）完成登录。

<a id="proxy"></a>

## 二、最隐蔽的封号雷区：终端与浏览器出口不一致

大量用户踩过这个坑：浏览器里开着系统代理走美国节点，以为万事大吉，结果在终端里启动 `claude` 时，Node.js 进程默认**不会读取 macOS/Windows 的系统 PAC 代理**，导致终端请求要么超时失败，要么走了另一条国内直连或备用分流节点。

每次开始写代码前，花 5 秒钟在终端里验证出口 IP 是否与浏览器完全一致：

**终端出口 IP 与归属地自检命令**

```bash
# 检查终端实际出口 IP、国家、ASN 与运营商
curl -s https://ipinfo.io/json

# 同时核对是否意外泄露了 IPv6 出口
curl -6 -s --max-time 4 https://ifconfig.co/json || echo "IPv6 已禁用或未直连（安全）"
```

> [!CAUTION]
> **致命排查点：把输出和浏览器对比**
>
> 在浏览器里打开 [ip.net.coffee/claude](https://ip.net.coffee/claude/)。如果终端输出的 `ip`、`org`（ASN 归属）和页面上显示的出口 IP、运营商**不是同一个地址**，请立刻停止登录 Claude Code！这说明你的 TUN 接管没有覆盖终端，或者 shell 里残留了旧的 `HTTP_PROXY` / `ALL_PROXY` 环境变量。

## 三、CLAUDE.md 黄金模板：让 Claude 少走弯路、少烧 Token

每次新开会话，Claude Code 都会自动读取项目根目录下的 `CLAUDE.md`。一份写得克制而精准的 `CLAUDE.md`，能让模型第一轮就按你的项目规范改代码，减少大量来回返工。

原则是<strong>只写「模型自己猜不到的硬约束」</strong>（构建命令、目录边界、禁改区、代码风格），不要把整本手册塞进去撑爆上下文：

**推荐的项目根目录 CLAUDE.md 模板**

```text
# Project Quick Rules

## Commands
- Dev: `pnpm dev`
- Typecheck: `pnpm typecheck`
- Test (single file): `pnpm vitest run path/to/file.test.ts`

## Architecture & Boundaries
- Business logic lives in `src/domain/`; UI components in `src/ui/` must not import DB clients directly.
- Never modify files under `prisma/migrations/` after commit; create a new migration instead.

## Working Style
- Before editing more than 3 files, outline a brief plan and list affected files.
- Always run typecheck and relevant unit tests after code changes.
- Keep diffs minimal; do not reformat unrelated code.
```

## 四、5 小时额度省流法则：把 Max 额度用出 2 倍效率

Claude 订阅制按 **5 小时滚动窗口** 计算用量，消耗的大头往往不是你打的字，而是不断滚雪球变长的历史上下文 + 动辄读取几千行无关文件的工具输出。记住这 5 条习惯：

1. <strong>一件事一个会话，做完立刻 `/clear`</strong>：修完 Bug A 准备做需求 B 时，千万别在同一个长会话里接着聊。新开会话把历史上下文归零，单轮 Token 消耗立刻降回初始水平。
2. **长任务中途用 `/compact` 主动压缩**：感觉对话超过 20 轮、Claude 开始反复读文件时，执行 `/compact 保留当前接口设计与待修改文件清单`，保留精华、甩掉冗长日志。
3. <strong>分级切模型（`/model`）</strong>：方案设计、复杂疑难 Debug 用 Opus；日常 CRUD、写单测、调 CSS、补文档切回 Sonnet，速度和额度余量会宽裕非常多。
4. **提问带精确路径，别让它满仓库乱翻**：把「帮我看看登录为什么报错」改成「看 `src/auth/session.ts` 第 40–90 行，刷新 token 时出现 401」，直接省掉 5 轮盲目搜索。
5. **把重复跑的脚本交给本地命令，别贴几千行构建日志**：在终端把报错用 `tail -n 60` 截出核心堆栈再喂给模型。

## 五、Claude Code 高频报错排查速查表

| 报错现象 | 最常见根因 | 正确处理动作 |
| --- | --- | --- |
| `403 Forbidden` / `Request not allowed` | 当前出口 IP 已被 Cloudflare 或 Anthropic 列入高危/不支持地区黑名单 | 立刻停用该节点，检查终端实际出口 IP，勿反复重试。 |
| `Organization has been disabled` | 账号或所属组织已被 Anthropic 风控停用 | 立刻停止登录尝试，前往 [封号自救与退款指南](../recovery/ban-recovery.md) 处理。 |
| OAuth 浏览器回调卡在 `localhost` 无法回传 | 系统代理把 `127.0.0.1 / localhost` 也劫持进了海外节点 | 把 `localhost, 127.0.0.1, ::1` 加入代理客户端的直连白名单（Bypass）。 |
| `ECONNRESET` / TLS 握手超时 | 代理链条不稳定、存在旧的 `NODE_TLS_REJECT_UNAUTHORIZED` 或残留环境变量 | 执行 `env \| grep -i proxy` 清理冲突变量，改用稳定的全局 TUN 模式。 |

## 六、让 Claude Code 直接查 Claudeasy

报错、限额、KYC 这类问题，可以让 Claude Code 自己来查 Claudeasy，再附上来源链接回答你。[登录后接入 MCP 知识库](https://claudeasy.com/mcp)，生成一把个人密钥，在终端里运行一行命令就接好了。不想登录的话，也可以[装 Claudeasy 的 Skill](https://claudeasy.com/mcp#skill)，它读的是 GitHub 上的公开资料。
