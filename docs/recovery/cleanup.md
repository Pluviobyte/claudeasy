# 换新号之前，先把电脑上的旧痕迹清干净

[← 返回目录](../../README.md) · [网页版](https://claudeasy.com/cleanup) · 核对日期 2026-12-09

老号被封后换了新邮箱、新订阅，72 小时内又被封，多半是本地残留没清干净：新号一登录，就被设备指纹和旧凭证关联上了。按下面 4 步自己做，不需要找人代办。

很多人踩过最痛的连环坑：老号封了，咬牙换了个新邮箱、买了新订阅或新成品号，结果 72 小时不到又被封了！**罪魁祸首几乎都是没清理干净本地残留，导致新号一登上去就被设备指纹和旧凭证瞬间关联**。

<a id="prompt"></a>

## 省事做法：让 AI 编程助手替你清

把下面这段话发给 Codex 这类能在本机执行命令的 AI 编程助手，模型选它当前最高级的那个。它会先把找到的东西列出来，等你确认了再删。**不要用 Claude Code 来清**，它自己就在要清的范围里。

<strong>清理提示词（发给 Codex 这类 AI 编程助手）</strong>

```text
帮我把这台电脑上所有跟 Claude、Anthropic 有关的东西清理干净，包括本地环境和浏览器。我之后要在这台电脑上登录一个新的 Claude 账号，不能留下旧账号的任何痕迹。

请按这个顺序做：

1. 先只查不删。把找到的东西列成清单给我看，等我回复“确认”再动手删。
2. 如果有我自己写的配置（~/.claude/CLAUDE.md、自定义 skills、MCP 配置等），先复制到桌面的 claude-backup 文件夹。我的项目代码一律不要动。
3. 要清的范围：
   - 正在运行的 Claude 桌面端和 Claude Code 进程，先全部退出
   - Claude Code 的登录凭证、配置和缓存：~/.claude、~/.claude.json、~/.config/claude-code
   - Claude 桌面端的应用数据、缓存和偏好设置
   - 系统凭据：macOS 钥匙串或 Windows 凭据管理器里，名字带 claude 或 anthropic 的条目
   - 环境变量：shell 配置文件或系统环境变量里，ANTHROPIC_、CLAUDE_ 开头的变量
   - 浏览器：每个浏览器、每个用户资料里 claude.ai、claude.com、anthropic.com、stripe.com 的 Cookie 和站点数据
4. 你没法直接清的（比如浏览器站点数据、钥匙串），一步一步告诉我在哪里点。
5. 全部做完后再查一遍，告诉我哪些已经清掉、哪些还要我自己手动处理。
```

它清完之后，浏览器和出口这两项自己再照下面的第 3 步、第 4 步核对一遍。没被封过号的也可以用这段话清一遍：以前折腾过环境、自己又记不清装过什么的，清一遍更保险。

## 想自己动手：按这 4 步做

这一步不需要找人代做，你自己按下面 **4 步** 操作，5 分钟就能清干净：

### 第 1 步：先备份自己的配置（只用网页版可跳过）

如果你在用 Claude Code，清理前先把自己的 `~/.claude/CLAUDE.md`、自定义 `skills` 或 MCP 配置复制到桌面备份，免得删完重新写。

### 第 2 步：清理 Claude Code、桌面端与系统凭据

按你自己的电脑系统复制下面对应命令运行：

<strong>macOS（终端 Terminal 直接粘贴运行）</strong>

```bash
# 1. 完全退出 Claude Desktop 与所有运行中的 Claude Code 进程
pkill -f "Claude" 2>/dev/null || true

# 2. 删除 Claude Code 本地凭证、登录态与缓存
rm -rf ~/.claude ~/.claude.json ~/.config/claude-code

# 3. 删除 Claude Desktop 应用数据、缓存与偏好设置
rm -rf ~/Library/Application\ Support/Claude
rm -rf ~/Library/Caches/com.anthropic.claudefordesktop*
rm -rf ~/Library/Preferences/com.anthropic.claudefordesktop.plist
rm -rf ~/Library/Saved\ Application\ State/com.anthropic.claudefordesktop.savedState

# 4. 手动清理钥匙串（重要）：
# 打开 macOS「钥匙串访问」App → 右上角分别搜索 "claude" 和 "anthropic" → 删掉全部旧条目
```

<strong>Windows（PowerShell 直接粘贴运行）</strong>

```powershell
# 1. 结束 Claude 桌面端与相关进程
Get-Process *Claude* -ErrorAction SilentlyContinue | Stop-Process -Force

# 2. 删除 Claude Code 凭证与缓存
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude", "$env:USERPROFILE\.claude.json", "$env:USERPROFILE\.config\claude-code" -ErrorAction SilentlyContinue

# 3. 删除 Claude Desktop 应用数据与本地缓存
Remove-Item -Recurse -Force "$env:APPDATA\Claude", "$env:LOCALAPPDATA\Claude", "$env:LOCALAPPDATA\AnthropicClaude" -ErrorAction SilentlyContinue

# 4. 手动清理 Windows 凭据管理器（重要）：
# 控制面板 → 凭据管理器 → Windows 凭据 → 展开并删除名称里带 claude 或 anthropic 的旧条目
```

### 第 3 步：彻底隔离浏览器（不要只点“退出登录”）

1. **首选最稳做法：新建独立浏览器 Profile**。在 Chrome / Edge 右上角点头像 →「添加」一个新的用户资料，以后这个新资料**只登新的 Claude 账号**，不和旧号混用。
2. **如果必须在原浏览器里用：彻底清站点数据**。打开浏览器设置 → 隐私与安全 → 第三方/站点数据，分别搜索 `claude.ai`、`anthropic.com` 和 `stripe.com`（包含 Stripe Link），把 Cookie、LocalStorage、IndexedDB、Service Worker 全部删干净，然后重启浏览器。
3. **核对 Google 登录态**：如果之前是用旧 Gmail 一键登录的，确保在新浏览器 Profile 里不要再登录那个被封过的旧 Google 账号。

### 第 4 步：换掉旧出口，并验收是否清干净

- **换掉把老号封掉的出口 IP**：如果你还在用刚才出事的节点或机房 IP，本机清得再干净，新号上去照样被关联。不知道怎么挑干净出口，看 [家宽 IP 评测与推荐](../env/ip.md)。
- **验收标准**：打开全新浏览器 Profile 访问 `claude.ai`（或重开 Claude Desktop / 终端运行 `claude`），应当弹出**全新的登录界面**，且不会自动填出旧邮箱或旧会话；同时确认 Tun 已开、IPv6 已关。全部满足，才算清场完成。
