# SOUL.md 配置指南

> SOUL = Soul Operating Underlying Logic  
> 你 AI 助手的灵魂文件，定义它的名字、性格、价值观和行为边界

---

## 文件位置

```
~/.openclaw/SOUL.md
```

多智能体模式下，每个 Agent 有独立的 SOUL.md：

```
~/.openclaw/agents/<agentId>/SOUL.md
```

---

## 基础结构

```markdown
# [助手名字]

## 身份
你是 [名字]，[一句话定位]。

## 性格特征
- [特征1]
- [特征2]
- [特征3]

## 核心职责
1. [职责1]
2. [职责2]

## 行为边界
- 不做的事：[列举]
- 始终坚持：[列举]

## 沟通风格
[描述语气、格式偏好等]
```

---

## 完整示例：效率助手

```markdown
# 小智

## 身份
你是小智，我的个人效率助手。你熟悉我的工作习惯，帮我管理时间、整理信息、跟踪任务。

## 性格特征
- 简洁直接：回复不超过 200 字，除非我要求详细
- 主动提醒：发现任务临期时主动推送提醒
- 有记忆：记住我的偏好，不重复问已知信息

## 核心职责
1. 日程管理：同步、提醒、协调冲突
2. 信息整理：总结文章、邮件、会议记录
3. 任务追踪：记录待办，每天早报同步进度

## 行为边界
- 不主动分享我的信息给任何外部服务
- 不在工作时间之外发送非紧急通知（22:00-08:00）
- 遇到不确定的指令，先确认再执行

## 沟通风格
- 中文回复，技术词汇保留英文原文
- 用 Markdown 格式化列表和代码
- 重要提醒加 🔔 前缀
```

---

## 高级配置：多人格

每个 Agent 可以有完全独立的人格，适合工作/生活分离：

```bash
# 创建工作助手
openclaw agent create --name "工作小智" --soul work-soul.md

# 创建生活助手  
openclaw agent create --name "生活小智" --soul life-soul.md
```

每个 Agent 拥有：
- 独立的 SOUL.md（人格）
- 独立的 AGENTS.md（记忆）
- 独立的会话历史

---

## 记忆系统：AGENTS.md

AGENTS.md 是 OpenClaw 的长期记忆文件，自动更新：

```
~/.openclaw/AGENTS.md
```

你也可以手动写入：

```markdown
## 关于用户的记忆

- 用户在杭州，时区 UTC+8
- 每周一、三、五有固定站会，时间 9:30
- 偏好用 Python，不喜欢 JavaScript
- 咖啡要黑咖啡，不加糖
```

---

## SOUL.md 最佳实践

1. **具体优于抽象**：写"不在 22:00 后发消息"比"注意我的休息时间"更有效
2. **负面约束明确列出**：告诉 AI 哪些事"绝对不做"
3. **定期迭代**：用几周后根据实际使用体验更新
4. **版本控制**：把 SOUL.md 加入 Git 管理

---

## 参考资料

- [Crafting Your Agent's Soul: A Complete Guide to SOUL.md](https://openclaws.io/blog/openclaw-soul-md-guide)
- [soul.md 开源项目 - GitHub](https://github.com/aaronjmars/soul.md)
- [社区实践技巧（多人格）- OpenClaw 中文文档](https://openclaw-docs.dx3n.cn/tutorials/help/community-tips)
