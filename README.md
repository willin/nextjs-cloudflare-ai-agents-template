# Project Name

> A Next.js 16 application deployed to Cloudflare Workers.

[English](#english) | [中文](#中文)

---

## English {#english}

### Introduction

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app), deployed to Cloudflare Workers using [@opennextjs/cloudflare](https://opennext.js.org/cloudflare).

### Tech Stack

- **Framework**: Next.js 16.1.7 (App Router)
- **React**: 19.2.4
- **Styling**: Tailwind CSS v4
- **Deployment**: Cloudflare Workers
- **Package Manager**: pnpm

### Quick Start

#### Prerequisites

- Node.js 18+
- pnpm
- Cloudflare account (for deployment)

#### Installation

```bash
pnpm install
```

#### Development

Start the Next.js development server:

```bash
pnpm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

#### Preview

Preview the application locally using Cloudflare runtime:

```bash
pnpm run preview
```

#### Deploy

Deploy to Cloudflare Workers:

```bash
pnpm run deploy
```

#### Lint

Run ESLint:

```bash
pnpm run lint
```

### Project Structure

```
├── src/
│   ├── app/              # App Router pages and layouts
│   ├── components/       # Reusable components
│   └── lib/              # Utility functions
├── docs/
│   ├── openapi.json      # OpenAPI Specification v3.1.1
│   └── README.md         # API documentation
├── tasks/                # Task management files
├── .claude/
│   ├── agents/           # Agent configurations
│   └── settings.json     # MCP server configurations
├── open-next.config.ts   # OpenNext Cloudflare config
├── wrangler.jsonc        # Cloudflare Workers config
└── next.config.ts        # Next.js config
```

### Agent Workflow

This project uses a multi-agent development workflow:

| Agent | Responsibility |
|-------|----------------|
| 🟢 `frontend-dev` | Frontend development (UI, components, styling) |
| 🔵 `backend-dev` | Backend development (API, Workers, storage) |
| 🩷 `tester` | Testing and verification |

### MCP Servers

The project is configured with the following MCP servers:

- `next-devtools` - Next.js debugging
- `context7` - Live documentation lookup
- `playwright` - Browser automation and E2E testing

### Documentation

- [OpenNext Cloudflare Docs](https://opennext.js.org/cloudflare)
- [Next.js Documentation](https://nextjs.org/docs)
- [API Documentation](./docs/openapi.json)

---

## 中文 {#中文}

### 项目简介

本项目是一个使用 [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) 创建的 [Next.js](https://nextjs.org) 项目，通过 [@opennextjs/cloudflare](https://opennext.js.org/cloudflare) 部署到 Cloudflare Workers。

### 技术栈

- **框架**: Next.js 16.1.7 (App Router)
- **React**: 19.2.4
- **样式**: Tailwind CSS v4
- **部署**: Cloudflare Workers
- **包管理器**: pnpm

### 快速开始

#### 前置要求

- Node.js 18+
- pnpm
- Cloudflare 账户（用于部署）

#### 安装

```bash
pnpm install
```

#### 开发

启动 Next.js 开发服务器：

```bash
pnpm run dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000)。

#### 预览

使用 Cloudflare 运行时在本地预览：

```bash
pnpm run preview
```

#### 部署

部署到 Cloudflare Workers：

```bash
pnpm run deploy
```

#### 代码检查

运行 ESLint：

```bash
pnpm run lint
```

### 项目结构

```
├── src/
│   ├── app/              # App Router 页面和布局
│   ├── components/       # 可复用组件
│   └── lib/              # 工具函数
├── docs/
│   ├── openapi.json      # OpenAPI 规范 v3.1.1
│   └── README.md         # API 文档说明
├── tasks/                # 任务管理文件
├── .claude/
│   ├── agents/           # Agent 配置
│   └── settings.json     # MCP 服务器配置
├── open-next.config.ts   # OpenNext Cloudflare 配置
├── wrangler.jsonc        # Cloudflare Workers 配置
└── next.config.ts        # Next.js 配置
```

### Agent 工作流

本项目使用多 Agent 开发工作流：

| Agent | 职责 |
|-------|------|
| 🟢 `frontend-dev` | 前端开发（UI、组件、样式） |
| 🔵 `backend-dev` | 后端开发（API、Workers、存储） |
| 🩷 `tester` | 测试和验证 |

### MCP 服务器

项目配置了以下 MCP 服务器：

- `next-devtools` - Next.js 调试
- `context7` - 实时文档查询
- `playwright` - 浏览器自动化和 E2E 测试

### 文档资源

- [OpenNext Cloudflare 文档](https://opennext.js.org/cloudflare)
- [Next.js 文档](https://nextjs.org/docs)
- [API 文档](./docs/openapi.json)

---

## License

MIT
