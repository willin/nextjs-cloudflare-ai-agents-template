# Agents 协作指南

本项目配置了三个专用 Agent，各自负责不同领域的工作。

## Agent 概览

| Agent | 职责 | 颜色 |
|-------|------|------|
| `frontend-dev` | 前端开发（Next.js、React、Tailwind） | 🟢 绿色 |
| `backend-dev` | 后端开发（Cloudflare Workers、API） | 🔵 蓝色 |
| `tester` | 测试验证（Playwright、功能确认） | 🩷 粉色 |

## 协作流程

### 开发流程

```
┌─────────────┐
│   用户任务   │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│ 创建任务清单     │
│ tasks/tasks.md  │
└──────┬──────────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│ frontend-   │────▶│  backend-   │
│ dev         │◀────│  dev        │
│ 界面/交互    │     │  API/存储   │
└──────┬──────┘     └─────────────┘
       │
       ▼
┌─────────────┐
│   tester    │
│  测试验证   │
└──────┬──────┘
       │
   ┌───┴───┐
   │ 通过？ │
   └───┬───┘
       │
   ┌───┴───┐
   │是     │否
   ▼       ▼
 completed  blocked
```

### 任务状态流转

```
pending → in_progress → review → completed
              ↑            │
              └── blocked ─┘
```

## 各 Agent 详细说明

### frontend-dev

**触发场景**:
- 创建新页面或组件
- 修改 UI/样式
- 前端性能优化
- 修复前端 bug

**MCPServers**: `next-devtools`, `context7`

**关键命令**:
```bash
npm run dev    # 开发服务器
npm run lint   # 代码检查
```

### backend-dev

**触发场景**:
- API 开发
- Cloudflare Workers 配置
- 数据库/存储操作
- 服务端逻辑实现

**MCP Servers**: `next-devtools`, `context7`

**关键命令**:
```bash
npm run preview     # 本地预览（Cloudflare 运行时）
npm run deploy      # 部署到 Cloudflare
npm run cf-typegen  # 生成类型定义
```

### tester

**触发场景**:
- 开发完成后验证
- Bug 修复确认
- 功能回归测试

**MCP Servers**: `next-devtools`,`playwright`

**测试要点**:
- 功能是否正常工作
- 页面加载是否成功
- 控制台是否有错误
- 用户交互是否流畅

## 最佳实践

1. **任务分配**: 根据任务类型选择合适的 Agent
2. **协作开发**: 前后端需要配合时，两个 Agent 会自行协调
3. **测试先行**: 开发完成后必须经过 `tester` 验证
4. **记忆积累**: 每个 Agent 会将项目特定知识保存到 `.claude/agent-memory/`
5. **文档更新**: backend-dev 完成 API 后需更新 `docs/openapi.json`
6. **状态管理**: tester 负责更新任务状态为 `completed`

## 任务管理系统

### 文件位置

| 文件 | 用途 |
|------|------|
| `tasks/plan.md` | 当前迭代计划 |
| `tasks/roadmap.md` | 未来功能路线图 |
| `tasks/tasks.md` | 任务清单和状态追踪 |
| `tasks/workflow.md` | 工作流程详细说明 |
| `docs/openapi.json` | OpenAPI Specification v3.1.1 |
| `docs/README.md` | API 文档说明 |
| `docs/requirements.md` | 需求沟通记录 |

### 任务创建格式

```markdown
### T-XXX 任务名称

- **状态**: pending
- **分配给**: frontend-dev | backend-dev | tester
- **前置条件**: [无 | T-XXX, T-XXX]
- **描述**:
- **验收标准**:
  - [ ]
```

## 配置文件位置

- **frontend-dev**: `.claude/agents/frontend-dev.md`
- **backend-dev**: `.claude/agents/backend-dev.md`
- **tester**: `.claude/agents/tester.md`
- **MCP 配置**: `.claude/settings.json`
