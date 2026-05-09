# 什么是 OpenClaw？

## 一句话定义

OpenClaw 是一个**开源的个人 AI 助手框架**——它不只回答问题，还能主动操作系统、访问网页、处理邮件、整理文件、发起提醒、自动编写代码，运行在你自己的设备上，数据完全归你所有。

---

## 发展历史

| 时间 | 事件 |
|------|------|
| 2025年11月 | Peter Steinberger 发布 **Clawdbot**，开源个人 AI 助手 |
| 2025年12月 | 更名为 **Moltbot** |
| 2026年1月 | 再次更名为 **OpenClaw**，官网上线 openclaw.ai |
| 2026年1月29日 | 发布当天 GitHub Star 数量突破 10 万，创 GitHub 史上最快纪录（710 stars/小时峰值） |
| 2026年3月 | Star 数突破 247,000，Fork 超过 47,700 |

---

## 核心特点

### 1. 数据私有
所有对话、记忆存储在本地 `~/.openclaw/` 目录，不经过任何第三方服务器。

### 2. 跨平台通信
支持 20+ 消息渠道接入，包括：
- 即时通讯：WhatsApp、Telegram、Signal、iMessage、Discord、Slack
- 办公协作：Microsoft Teams、Google Chat、钉钉
- 开发平台：GitHub、Linear

### 3. Skills 扩展系统
内置 53 个官方 Skill，无需编程，用自然语言描述即可创建自定义 Skill。

### 4. 多模型支持
- Anthropic Claude（默认）
- OpenAI GPT 系列
- Gemini
- 本地模型（Ollama）

### 5. 自主运行
通过 `--install-daemon` 参数开机自启，24 小时在线不间断。

---

## 与 Claude Code 的区别

| 对比维度 | OpenClaw | Claude Code |
|----------|----------|-------------|
| 定位 | 个人 AI 助手（生活 + 工作全能） | 代码开发专用 CLI |
| 接入方式 | 消息平台（WhatsApp 等）+ Control UI | 终端命令行 |
| Skills | 53+ 官方 + 社区无限扩展 | 内置编码相关工具 |
| 记忆系统 | SOUL.md + AGENTS.md 持久化 | CLAUDE.md 项目配置 |
| 运行方式 | 常驻守护进程 | 按需调用 |

> 参考：[OpenClaw vs Claude Code 详细对比](https://claudefa.st/blog/tools/extensions/openclaw-vs-claude-code)

---

## 设计哲学：The Lobster Way 🦞

OpenClaw 的 Logo 是一只龙虾，象征着：
- **坚硬的外壳**：可靠的本地私有化存储
- **灵活的螯**：可扩展的 Skills 系统
- **在黑暗中导航**：即使在复杂任务中也能自主决策

---

## 参考资料

- [OpenClaw 官方文档](https://docs.openclaw.ai)
- [OpenClaw - Wikipedia](https://en.wikipedia.org/wiki/OpenClaw)
- [菜鸟教程 · OpenClaw 介绍](https://www.runoob.com/ai-agent/openclaw-clawdbot-tutorial.html)
- [Claw Code vs OpenClaw - Verdent Guides](https://www.verdent.ai/guides/claw-code-claude-code-vs-openclaw)
