# 任务清单

## 任务状态说明

| 状态 | 说明 | 负责人 |
|------|------|--------|
| `pending` | 等待开始 | - |
| `in_progress` | 进行中 | 开发 Agent |
| `blocked` | 被阻塞 | 开发 Agent |
| `review` | 开发完成，等待测试 | 开发 Agent |
| `completed` | 测试通过，已完成 | tester |

---

## 任务列表

<!--
### T-XXX 任务名称

- **状态**: pending
- **分配给**: frontend-dev | backend-dev | tester
- **前置条件**: [无 | T-XXX, T-XXX]
- **描述**:
- **验收标准**:
  - [ ] 标准 1
  - [ ] 标准 2

-->

---

## 任务创建模板

复制以下模板创建新任务：

```markdown
### T-XXX 任务名称

- **状态**: pending
- **分配给**: frontend-dev | backend-dev | tester
- **前置条件**: [无 | T-XXX, T-XXX]
- **描述**:
- **验收标准**:
  - [ ]
```

### 任务分配规则

| 任务类型 | 分配给 |
|----------|--------|
| UI 组件/样式/交互 | frontend-dev |
| API/数据库/Workers | backend-dev |
| 功能验证/E2E 测试 | tester |

### 前置条件规则

- **无**: 任务可以立即开始
- **T-XXX**: 需要等待指定任务完成
- 典型依赖：前端 API 调用 → 后端先完成接口

---

*任务将在与用户沟通后逐步添加*

*最后更新：2026-03-18*
