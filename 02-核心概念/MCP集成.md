# MCP 集成指南

> MCP（Model Context Protocol）是 Anthropic 推出的开放协议，让 AI 连接外部工具和数据源

---

## MCP 是什么

MCP 让 OpenClaw 能接入外部能力，就像给 AI 装插件：

```
OpenClaw ──MCP──> 数据库
               > 网络搜索
               > 代码执行
               > 第三方 API
```

---

## 安装 MCP Skill

### 通过 ClawHub 安装

```bash
# 网页搜索能力
openclaw skills install @openclaw/mcp-web-search

# 数据库查询
openclaw skills install @openclaw/mcp-sqlite

# 代码执行沙箱
openclaw skills install @openclaw/mcp-code-sandbox
```

### 手动配置 MCP

编辑 `~/.openclaw/config.json`：

```json
{
  "mcp": {
    "servers": [
      {
        "name": "web-search",
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-brave-search"],
        "env": {
          "BRAVE_API_KEY": "your-brave-api-key"
        }
      },
      {
        "name": "filesystem",
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/Documents"]
      }
    ]
  }
}
```

---

## 常用 MCP 服务器

| 名称 | 功能 | 安装命令 |
|------|------|----------|
| Brave Search | 网络搜索 | `@modelcontextprotocol/server-brave-search` |
| Filesystem | 文件系统访问 | `@modelcontextprotocol/server-filesystem` |
| GitHub | GitHub 操作 | `@modelcontextprotocol/server-github` |
| Postgres | 数据库查询 | `@modelcontextprotocol/server-postgres` |
| SQLite | 本地数据库 | `@modelcontextprotocol/server-sqlite` |
| Puppeteer | 浏览器自动化 | `@modelcontextprotocol/server-puppeteer` |
| Slack | Slack 消息 | `@modelcontextprotocol/server-slack` |

---

## 实战：给 OpenClaw 加上网络搜索

```bash
# 1. 申请 Brave Search API Key（免费额度够用）
# https://brave.com/search/api/

# 2. 安装 MCP 服务器
npm install -g @modelcontextprotocol/server-brave-search

# 3. 配置
cat >> ~/.openclaw/config.json << 'EOF'
{
  "mcp": {
    "servers": [{
      "name": "brave-search",
      "command": "mcp-server-brave-search",
      "env": {"BRAVE_API_KEY": "YOUR_KEY"}
    }]
  }
}
EOF

# 4. 重启
openclaw restart
```

现在可以对话：`搜索一下 OpenClaw 最新版本的更新内容`

---

## 注意事项

- MCP 服务器以子进程方式运行，会占用额外内存
- 部分 MCP 服务器需要 API Key，注意保管密钥
- 安装前检查 MCP 服务器的权限范围（filesystem 服务器可以访问你指定的目录）

---

## 参考资料

- [MCP/Skills/Agent/OpenClaw 原理+操作指南 - 博客园](https://www.cnblogs.com/aifrontiers/p/19692571)
- [社区实践技巧（MCP 集成）- OpenClaw 中文文档](https://openclaw-docs.dx3n.cn/tutorials/help/community-tips)
- [MCP 官方协议文档](https://modelcontextprotocol.io)
