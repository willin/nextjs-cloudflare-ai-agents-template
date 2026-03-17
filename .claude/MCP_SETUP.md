# MCP Server 配置说明

## next-devtools - Next.js 开发调试工具

本项目配置了 Next.js DevTools MCP 服务器，用于前端开发和调试。

### 功能

- 页面性能分析
- 组件树查看
- 路由调试
- 构建优化建议

### 安装步骤

团队成员需要在本地安装此 MCP 服务器：

**方式一：使用 claude 命令（推荐）**

```bash
cd /PATH/TO/PROJECT
claude mcp add next-devtools npx next-devtools-mcp@latest
```

**方式二：手动添加到全局配置**

编辑 `~/.claude/settings.json`，添加：

```json
{
  "mcpServers": {
    "next-devtools": {
      "command": "npx",
      "args": ["next-devtools-mcp@latest"]
    }
  }
}
```

---

## context7 - 实时文档查询工具

本项目配置了 Context7 MCP 服务器，用于获取最新的库文档和代码示例。

### 功能

- 查询任何编程库的最新文档
- 获取 API 参考和代码示例
- 支持 React、Vue、Next.js、Prisma 等主流框架
- 版本特定的文档查询

### 安装步骤

**方式一：使用 claude 命令（推荐）**

```bash
cd /PATH/TO/PROJECT
claude mcp add context7 'npx -y @context7/mcp@latest'
```

**方式二：手动添加到全局配置**

编辑 `~/.claude/settings.json`，添加：

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp@latest"]
    }
  }
}
```

---

## playwright - 浏览器自动化测试工具

本项目配置了 Playwright MCP 服务器，用于浏览器自动化和端到端测试。

### 功能

- 浏览器自动化操作
- 端到端测试执行
- 页面截图和验证
- 跨浏览器测试（Chromium、Firefox、WebKit）

### 安装步骤

**方式一：使用 claude 命令（推荐）**

```bash
cd /PATH/TO/PROJECT
claude mcp add playwright 'npx -y @playwright/mcp@latest'
```

**方式二：手动添加到全局配置**

编辑 `~/.claude/settings.json`，添加：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

---

## 验证配置

配置完成后，重启 Claude Code，然后询问：

- Next.js DevTools：> "Next.js DevTools 有哪些功能？"
- Context7：> "查询 React useEffect 的用法"
- Playwright：> "Playwright 能做什么？"

如果能看到相关功能说明，表示配置成功。

## 注意事项

- 需要 Node.js 和 npm 已安装
- 首次使用会自动下载 MCP 服务器
- 确保网络连接正常
- Playwright 首次使用需要安装浏览器：`npx playwright install`
