<div align="center">

<img src="assets/icon.svg" width="112" alt="Claudeasy">

# Claudeasy

### 让用上 Claude 更简单

**从开号、环境到 IP，把 Claude 防封讲清楚。**<br>
这里是 [claudeasy.com](https://claudeasy.com) 的攻略、实测案例和封号记录，整理成了 18 篇 Markdown。<br>
可以自己从头看，也可以把仓库地址发给你的 Agent，让它查了再回答你。

[![Stars](https://img.shields.io/github/stars/Pluviobyte/claudeasy?style=flat&color=111111&cacheSeconds=3600)](https://github.com/Pluviobyte/claudeasy/stargazers) [![License](https://img.shields.io/badge/license-CC_BY--NC--SA_4.0-111111)](LICENSE) [![Docs](https://img.shields.io/badge/文档-18_篇-111111)](#全部文档) [![Website](https://img.shields.io/badge/网站-claudeasy.com-D97757)](https://claudeasy.com) [![Telegram](https://img.shields.io/badge/Telegram-交流群-111111?logo=telegram&logoColor=white)](https://t.me/+F_CYdumWZ5M4OWU0)

**[小白照抄版](docs/start/beginner.md)** &nbsp;·&nbsp; **[全部文档](#全部文档)** &nbsp;·&nbsp; **[号被封了](docs/recovery/ban-recovery.md)** &nbsp;·&nbsp; **[最近变化](docs/data/changes.md)** &nbsp;·&nbsp; **[AGENTS.md](AGENTS.md)**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img alt="用上 Claude 的顺序。先把环境弄好：清理电脑、准备网络出口、打开 Tun 模式并关闭 IPv6、检查环境。再碰账号：注册和订阅、登录使用。号被封了，先判断状态，再申诉或退款；重新开始之前，清理设备，出口和付款方式一起换掉。" src="assets/flow-light.svg" width="900">
</picture>

</div>

<br>

这些内容来自我们自己账号的实测、一线合作伙伴的经验，以及 X 上当事人的公开记录。

**只记三条，也能避开大部分坑：**

1. **先环境，后账号**。环境没弄好就去注册、登录，是新手最常见的出事原因。
2. **号的质量第一，使用环境第二，对话内容最后**。排查封号也按这个顺序，见[风控程度的三档](docs/env/risk-control.md#weight)。
3. **出口固定，不换来换去**。Claude 看到的应该一直是同一条家宽 IP，见[乱切 IP 会怎么样](docs/data/cases.md#ip-switch)。

## 从哪里开始

| 你的情况 | 先看这篇 |
| --- | --- |
| 第一次用，不想研究原理 | [小白照抄版](docs/start/beginner.md) |
| 不知道选 Pro、Max 还是 Ultra | [套餐与中转站选型](docs/start/start.md) |
| 准备自己开号、订阅 | [开号与订阅总览](docs/account/open-account.md) |
| 注册或付款时弹了身份核验（KYC） | [弹了 KYC 怎么办](docs/account/signup-risk.md#kyc) |
| 号被封了 | [封号自救总览](docs/recovery/ban-recovery.md) |
| 被封过，准备换新号 | [换号前清理本地残留](docs/recovery/cleanup.md) |
| 用 Claude Code 写代码 | [Claude Code 开发者手册](docs/start/claude-code.md) |

## 全部文档

### 入门

| 文档 | 讲什么 |
| --- | --- |
| [小白照抄版](docs/start/beginner.md) | 从环境、账号到订阅，一步一步照着做 |
| [套餐与中转站选型](docs/start/start.md) | 四个官方入口、Pro / Max / Ultra / Team 的区别、中转站怎么验真 |
| [Claude Code 开发者手册](docs/start/claude-code.md) | 安装、终端代理一致、CLAUDE.md 模板、省额度、报错速查 |

### 开号与订阅

| 文档 | 讲什么 |
| --- | --- |
| [开号与订阅总览](docs/account/open-account.md) | 先后顺序、两条付款路线、头 48 小时、怎么判断教程过期 |
| [注册要过的 5 道风控](docs/account/signup-risk.md) | 邮箱、IP、手机号、设备指纹、首付通道，弹了 KYC 怎么办 |
| [iPhone 内购订阅步骤](docs/account/ios-subscribe.md) | 开号前的准备、美区 Apple ID、付款方式、72 小时冷静期 |
| [美区礼品卡怎么买](docs/account/gift-card.md) | 还能用的渠道和来源帖子 |

### 环境与防封

| 文档 | 讲什么 |
| --- | --- |
| [家宽 IP 评测与配置](docs/env/ip.md) | 我们一直在用的整套配置、家宽分三档、买到手怎么验 |
| [Tun 必开、IPv6 必关](docs/env/tun-ipv6.md) | 两项必做设置的原因、方法和验证 |
| [风控原理与 7 步自检](docs/env/risk-control.md) | 三档权重、常见误区、泄漏、断网保护、多账号连坐 |

### 封号自救

| 文档 | 讲什么 |
| --- | --- |
| [封号自救总览](docs/recovery/ban-recovery.md) | 先判断状态，再决定申诉、退款还是重开 |
| [官方申诉与英文模板](docs/recovery/appeal.md) | 什么情况值得申诉，信怎么写 |
| [Apple 订阅退款](docs/recovery/apple-refund.md) | iPhone 内购订阅的退款步骤，钱会退到哪里 |
| [换号前清理本地残留](docs/recovery/cleanup.md) | Claude Code、桌面端、浏览器和出口，附清理提示词 |

### 数据与案例

| 文档 | 讲什么 |
| --- | --- |
| [封号潮记录](docs/data/ban-waves.md) | 2024 年到 2026 年的 25 条记录，每条都附来源 |
| [18 条真实申诉案例](docs/data/appeal-cases.md) | 13 条恢复、5 条没恢复，他们是怎么申诉的 |
| [4 组实测案例](docs/data/cases.md) | 稳定配置、机房 IP 复订、乱切 IP、号池连坐 |
| [最近变化](docs/data/changes.md) | 渠道、规则和做法的每一次变化 |

## 让 Agent 帮你查

把下面这段话发给能联网的 Agent，最后一行换成你自己的问题：

```text
读 https://github.com/Pluviobyte/claudeasy 里的 AGENTS.md，按它的说明查资料，再回答我的问题。
我的问题：注册的时候要求验证手机号，怎么办？
```

### 装成 Skill（免登录）

装好之后，问到开号、KYC、封号、申诉这类问题，Agent 会自己来查这里的资料，回答附 claudeasy.com 的出处和核对日期。

**Claude Code**：在会话里输入

```text
/plugin marketplace add Pluviobyte/claudeasy
/plugin install claudeasy@claudeasy
```

也可以直接输入 `/claudeasy:claudeasy 你的问题`。资料更新后，用 `/plugin marketplace update claudeasy` 拉最新的。

**Codex、Cursor 等其他 Agent**：只需要一个文件 [skills/claudeasy/SKILL.md](skills/claudeasy/SKILL.md)，放进对应的 skills 目录：

```bash
# Codex
mkdir -p ~/.agents/skills/claudeasy && curl -sL https://raw.githubusercontent.com/Pluviobyte/claudeasy/main/skills/claudeasy/SKILL.md -o ~/.agents/skills/claudeasy/SKILL.md

# Cursor（放在项目里）
mkdir -p .cursor/skills/claudeasy && curl -sL https://raw.githubusercontent.com/Pluviobyte/claudeasy/main/skills/claudeasy/SKILL.md -o .cursor/skills/claudeasy/SKILL.md

# Claude Code 不用插件也行
mkdir -p ~/.claude/skills/claudeasy && curl -sL https://raw.githubusercontent.com/Pluviobyte/claudeasy/main/skills/claudeasy/SKILL.md -o ~/.claude/skills/claudeasy/SKILL.md
```

Skill 每次都在线读这个仓库里的文档，不用登录，也不会把你的问题发给 Claudeasy。

### 接入 MCP 知识库（要登录）

经常要查的，也可以在网站上[接入 MCP 知识库](https://claudeasy.com/mcp)，登录后生成一把个人密钥就能用。它和网站实时同步，按小节检索，比 Skill 读整篇文档省上下文。

## 资料从哪来

- **自己账号的实测**：数量不多，但每一步都是亲手做的，见[实测案例](docs/data/cases.md)。
- **一线合作伙伴**：开号、做防封环境的团队，见[信息来源](https://claudeasy.com/sources)。
- **当事人的公开记录**：X 上当事人自己发的帖子，逐条核对过作者、日期和原文。这里只放原帖链接和我们整理的要点。

案例里先写发生了什么，再单独写我们的判断。

## 仓库结构

```text
claudeasy/
├── AGENTS.md        给 Agent 看的：怎么查、怎么答、哪些事不能替你做
├── skills/claudeasy/ 免登录的 Skill，装进 Claude Code、Codex、Cursor
├── .claude-plugin/  Claude Code 插件市场的配置
├── docs/
│   ├── start/       入门
│   ├── account/     开号与订阅
│   ├── env/         环境与防封
│   ├── recovery/    封号自救
│   └── data/        数据与案例
├── assets/          图标和流程图
├── NOTICE.md        推广链接、引用和商标说明
└── LICENSE          CC BY-NC-SA 4.0
```

## 边界

- **不保证不封号**。能做的是把可控的风险压低，并且留好退路。
- **会过期**。风控和渠道一直在变，动手之前先看文章开头的核对日期，再看一眼[最近变化](docs/data/changes.md)。
- **不是官方资料**。Claudeasy 和 Anthropic 没有关系，样本来自我们和合作伙伴接触到的账号，不是官方数据。
- **中国大陆和香港不在 Claude 的支持地区里**。使用之前请自己看一遍[官方的支持地区政策](https://www.anthropic.com/legal/supported-regions)，风险自己判断。
- **部分链接是推广链接**。涉及哪几家，写在 [NOTICE.md](NOTICE.md) 里。

## 写错了，或者你遇到的不一样

[提一个 Issue](https://github.com/Pluviobyte/claudeasy/issues)，或者[进交流群](https://t.me/+F_CYdumWZ5M4OWU0)告诉我们。`docs/` 里的文章和网站同步更新，核对之后两边一起改。

发 Issue 时不要贴邮箱、组织 ID、Cookie、sessionKey 或者自己的出口 IP。

## 许可

文档采用 [CC BY-NC-SA 4.0](LICENSE)：可以转载和改写，要注明出处 [claudeasy.com](https://claudeasy.com)，不能商用，改写后用同样的许可发布。第三方内容的说明见 [NOTICE.md](NOTICE.md)。
