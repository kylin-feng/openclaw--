# Channels 配置指南

> Channel 是 OpenClaw 接收和发送消息的渠道，支持 20+ 平台

---

## 支持的 Channel 列表

### 即时通讯
| 平台 | 支持功能 |
|------|----------|
| Telegram | 文字、图片、文件、语音（推荐首选） |
| WhatsApp | 文字、图片、语音 |
| Signal | 文字、图片（隐私最强） |
| iMessage | 文字（仅 macOS） |
| Discord | 文字、文件、Bot 集成 |

### 办公协作
| 平台 | 支持功能 |
|------|----------|
| Slack | 文字、文件、Channel 消息 |
| Microsoft Teams | 文字、文件 |
| 钉钉 | 文字、机器人 Webhook |
| 飞书 | 文字、机器人 |
| 企业微信 | 文字、机器人 |

### 开发平台
| 平台 | 支持功能 |
|------|----------|
| GitHub | Issue 评论、PR 评论、Webhook |
| Linear | 任务操作、状态更新 |

---

## 配置 Telegram（推荐）

```bash
# 1. 在 Telegram 中找 @BotFather，创建 Bot，获取 Token
# 2. 获取你的 Chat ID：找 @userinfobot，发 /start

# 3. 配置 config.json
```

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz",
      "allowedChatIds": ["你的Chat ID"]
    }
  }
}
```

```bash
openclaw restart
```

在 Telegram 给你的 Bot 发消息，即可对话。

---

## 配置钉钉

```bash
# 1. 在钉钉群中添加机器人，获取 Webhook URL 和 Secret
# 2. 配置
```

```json
{
  "channels": {
    "dingtalk": {
      "enabled": true,
      "webhook": "https://oapi.dingtalk.com/robot/send?access_token=YOUR_TOKEN",
      "secret": "YOUR_SECRET"
    }
  }
}
```

> 详细配置参考：[社区实践技巧（钉钉）- OpenClaw 中文文档](https://openclaw-docs.dx3n.cn/tutorials/help/community-tips)

---

## 配置飞书

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxxxx",
      "appSecret": "YOUR_SECRET",
      "webhookUrl": "https://open.feishu.cn/open-apis/bot/v2/hook/YOUR_TOKEN"
    }
  }
}
```

---

## Control UI（无需 Channel）

OpenClaw 内置 Web 界面，无需配置任何外部 Channel：

```
http://localhost:4000
```

支持：
- 多轮对话
- 文件上传
- 实时 Canvas 渲染
- 任务进度可视化

---

## 多 Channel 同时开启

可以同时配置多个 Channel，OpenClaw 会统一处理：

```json
{
  "channels": {
    "telegram": { "enabled": true, ... },
    "slack": { "enabled": true, ... },
    "dingtalk": { "enabled": true, ... }
  }
}
```

不同 Channel 可以配置不同权限，比如 Telegram 允许执行命令，钉钉只允许查询。

---

## 参考资料

- [OpenClaw 进阶指南：5 大进阶模块 - 腾讯云](https://cloud.tencent.com/developer/article/2649077)
- [社区实践技巧 - OpenClaw 中文文档](https://openclaw-docs.dx3n.cn/tutorials/help/community-tips)
