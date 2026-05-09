# Skills 系统详解

> Skills = 给 AI 的任务剧本，无需编程，用自然语言描述即可创建

---

## Skills vs Tools 的区别

| 维度 | Tools（工具） | Skills（技能） |
|------|--------------|---------------|
| 性质 | 基础能力（HTTP 请求、文件读写） | 组合任务（如何完成某件事） |
| 来源 | 内置 26 个，不可增减 | 内置 53 个 + 无限自定义 |
| 创建方式 | 需要编程 | Markdown 自然语言描述 |
| 类比 | 手、眼、嘴 | 工作手册、SOP |

---

## 官方内置 53 个 Skills 分类

### 生产力类
- `daily-briefing`：每日简报（天气 + 日历 + 通知）
- `email-digest`：邮件摘要，按重要性排序
- `meeting-notes`：会议记录整理 + 行动项提取
- `weekly-review`：周报自动生成

### 开发类
- `git-commit`：智能生成 commit message
- `code-review`：代码审查，指出问题和改进建议
- `bug-report`：格式化 Bug 报告
- `pr-description`：自动生成 PR 描述

### 信息处理类
- `summarize`：长文总结
- `translate`：多语言翻译（支持术语表）
- `research`：深度调研，生成结构化报告
- `fact-check`：事实核查

### 生活助手类
- `reminder`：智能提醒，支持自然语言时间
- `shopping-list`：购物清单管理
- `travel-plan`：行程规划
- `recipe`：食谱推荐 + 购物清单

---

## 安装社区 Skills

```bash
# 从官方 ClawHub 安装
openclaw skills install @openclaw/summarize
openclaw skills install @openclaw/code-review

# 从 GitHub 安装
openclaw skills install github:username/my-skill

# 查看已安装
openclaw skills list

# 卸载
openclaw skills uninstall summarize
```

---

## 创建自定义 Skill（零代码）

### 1. 创建 Skill 文件

```bash
mkdir -p ~/.openclaw/skills
nano ~/.openclaw/skills/my-daily-report.md
```

### 2. 编写 Skill 内容

```markdown
# 每日工作简报

## 触发方式
每天早上 8:30 自动执行，或当我说"生成今日简报"时执行

## 执行步骤
1. 获取今日天气（城市：杭州）
2. 读取我 Google Calendar 的今日事项
3. 检查我 GitHub 的未读通知
4. 检查我邮箱中未读的重要邮件（发件人包含 boss、hr、finance）
5. 将以上信息整理成如下格式：

---
## 今日简报 [日期]

**天气**：[天气信息]

**今日日程**：
- [时间] [事项]

**待处理**：
- [GitHub 通知摘要]
- [重要邮件摘要]
---

6. 通过 Telegram 发送给我
```

### 3. 启用 Skill

```bash
openclaw skills reload
```

---

## Skill 进阶：条件与分支

```markdown
# 智能提醒助手

## 逻辑
- 如果当前时间是工作日 9:00-18:00：发送到钉钉工作群
- 如果是周末或 18:00 后：发送到我的个人 Telegram
- 如果消息标记为"紧急"：同时发送短信

## 优先级判断
当收到任务时，根据以下规则评估优先级：
- 包含"紧急"、"ASAP"、"今天必须"→ P0，立即执行
- 包含具体截止日期 → P1，倒计时提醒
- 其他 → P2，记录到待办列表
```

---

## 推荐社区 Skills 资源

| 资源 | 地址 |
|------|------|
| 官方 ClawHub | [openclaw.ai/hub](https://openclaw.ai/hub) |
| awesome-openclaw-skills | [github.com/VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) |
| awesome-openclaw-tutorial | [github.com/xianyu110/awesome-openclaw-tutorial](https://github.com/xianyu110/awesome-openclaw-tutorial) |

---

## 安全提示

- 安装第三方 Skill 前，**务必阅读源码**，Skills 可以调用所有 Tools
- 优先使用 ClawHub 官方注册表中的 Skill（已审核）
- 不要在 Skill 中硬编码 API Key，使用环境变量

---

## 参考资料

- [深入解析 OpenClaw Skills 扩展系统 - 知乎](https://zhuanlan.zhihu.com/p/2006196534333694047)
- [OpenClaw Setup Guide: 26 Tools + 53 Skills](https://yu-wenhao.com/en/blog/openclaw-tools-skills-tutorial/)
- [What are OpenClaw Skills - DigitalOcean](https://www.digitalocean.com/resources/articles/what-are-openclaw-skills)
