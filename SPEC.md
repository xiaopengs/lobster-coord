# 🦞 龙虾协作系统 — Multi-Agent Coordination System

> 让不同平台的 AI Agent（"龙虾"）通过 GitHub 平台协同开发项目

---

## 一、背景与目标

### 1.1 问题域

不同平台的 AI Agent（如扣子龙、米兔龙）各自独立运行，无法协同完成一个项目。当多个 Agent 需要合作时，缺乏：
- 统一的任务协调机制
- 清晰的交付标准
- 可靠的冲突处理策略

### 1.2 解决思路

**以 GitHub 为协调层**，利用其成熟的项目管理能力（Issues、PRs、Projects）作为多 Agent 共享的"任务大脑"。

### 1.3 目标

- 3-4 只龙虾可同时并发开发同一项目的不同模块
- 任务自动分发、状态自动流转、交付物可追溯
- 零额外基础设施，纯利用 GitHub 生态

---

## 二、系统角色

| 角色 | 职责 | 数量 |
|------|------|------|
| **调度龙虾** (Coordinator) | 需求解析 → 任务拆解 → 分发 → 验收 → 合并 | 1 |
| **执行龙虾** (Worker) | 领取任务 → 开发 → 提交 PR | 2-3 |

> **约束**：Agent 总数 ≤ 4

### 2.1 调度龙虾职责

- 解析用户需求，产出结构化任务列表
- 维护 `manifest.json`，更新任务状态
- 审查 PR，不自动合并（需要人工确认或二次审核）
- 处理死锁（任务依赖卡住时重新规划）
- 分配任务给合适的执行龙虾

### 2.2 执行龙虾职责

- 每隔一定周期读取 `manifest.json`
- 认领分配给自己的 `status=todo` 任务
- 按验收标准开发，完成后提交 PR
- 在 `results/` 目录下写入交付记录
- 更新 `manifest.json` 中任务状态为 `pr`

---

## 三、GitHub 仓库结构

```
lobster-coord/
├── SPEC.md                      # 本文档
├── PROTOCOL.md                  # Agent 协作协议说明
├── manifest.json                # 全局任务总表（所有 Agent 读写）
├── .github/
│   └── workflows/
│       └── coordinate.yml       # 可选：GitHub Actions 辅助协调
├── agents/                      # Agent 能力描述
│   ├── coze.json
│   ├── minimax.json
│   └── coordinator.json
├── tasks/                       # 任务详情（每个任务一个文件）
│   ├── task-001.json
│   ├── task-002.json
│   └── ...
├── results/                     # 各任务交付记录
│   ├── task-001-result.json
│   └── ...
└── pr-logs/                     # PR 变更记录
    ├── pr-001.json
    └── ...
```

---

## 四、核心数据结构

### 4.1 manifest.json

```json
{
  "version": "1.0",
  "updated_at": "2026-04-21T21:00:00+08:00",
  "project": {
    "name": "项目名称",
    "repo": "owner/repo",
    "description": "项目描述"
  },
  "tasks": [
    {
      "id": "task-001",
      "title": "任务标题",
      "description": "详细描述",
      "status": "todo|doing|pr|done|blocked",
      "assignee": "coze|minimax|coordinator|unassigned",
      "priority": 1,
      "dependencies": ["task-000"],
      "pr_url": null,
      "result_file": "results/task-001-result.json",
      "created_at": "2026-04-21T21:00:00+08:00",
      "updated_at": "2026-04-21T21:00:00+08:00"
    }
  ],
  "agents": {
    "coze": {
      "platform": "coze",
      "last_pull": "2026-04-21T21:00:00+08:00",
      "status": "idle|busy",
      "current_task": null
    },
    "minimax": {
      "platform": "minimax",
      "last_pull": "2026-04-21T21:00:00+08:00",
      "status": "idle|busy",
      "current_task": null
    },
    "coordinator": {
      "platform": "openclaw",
      "last_pull": "2026-04-21T21:00:00+08:00",
      "status": "idle"
    }
  },
  "settings": {
    "poll_interval_seconds": 180,
    "auto_merge": false,
    "require_review": true
  }
}
```

### 4.2 task-XXX.json

```json
{
  "id": "task-001",
  "title": "实现用户登录 API",
  "description": "## 任务描述\n实现登录接口，支持账号密码登录...\n\n## 验收标准\n- [ ] 接口返回 200 且含 token\n- [ ] 密码错误返回 401\n- [ ] 单元测试覆盖率 > 80%",
  "assignee": "coze",
  "status": "todo",
  "priority": 1,
  "dependencies": [],
  "branch": "feat/task-001-login-api",
  "target_file": "src/api/login.py",
  "created_at": "2026-04-21T21:00:00+08:00"
}
```

### 4.3 result-XXX.json

```json
{
  "task_id": "task-001",
  "assignee": "coze",
  "pr_url": "https://github.com/owner/repo/pull/13",
  "summary": "实现了登录 API，包含单元测试",
  "completed_at": "2026-04-21T22:00:00+08:00",
  "files_changed": ["src/api/login.py", "tests/test_login.py"],
  "notes": "如有遗留问题，记录在此"
}
```

### 4.4 Agent 能力描述 (agents/*.json)

```json
{
  "id": "coze",
  "platform": "coze",
  "name": "扣子龙虾",
  "strengths": ["中文对话", "插件丰富", "适合简单逻辑"],
  "limitations": ["长代码生成较弱", "无持久内存"],
  "preferred_tasks": ["简单 API", "文案生成", "数据处理"],
  "poll_interval": 180
}
```

---

## 五、看板设计（GitHub Projects）

使用 GitHub Projects (Kanban) 或手动标签管理。

### 5.1 列定义

| 列名 | 含义 | 触发条件 |
|------|------|---------|
| 📋 待领取 | 任务已拆解完毕，开放认领 | `status=todo` |
| 🔨 开发中 | 有执行龙虾正在处理 | `status=doing` |
| 📮 PR待审 | PR 已提交，等待审查 | `status=pr` |
| ✅ 已完成 | 审查通过并合并 | `status=done` |
| 🚫 阻塞 | 依赖未完成，无法开始 | `status=blocked` |

### 5.2 Issue 标签

```
priority:p0 / priority:p1 / priority:p2
type:feature / type:bug / type:refactor / type:doc
status:todo / status:doing / status:pr / status:done
assignee:coze / assignee:minimax / assignee:coordinator
```

---

## 六、工作流程

### 6.1 完整链路

```
用户需求
    ↓
┌─────────────────────────┐
│     调度龙虾             │
│  拆解任务                │
│  写入 tasks/task-*.json  │
│  更新 manifest.json      │
└─────────────────────────┘
    ↓
manifest.json 可见
    ↓
执行龙虾 A/B 认领任务
    ↓
执行龙虾开发 → 提交 PR
    ↓
更新 manifest status=pr
    ↓
┌─────────────────────────┐
│     调度龙虾             │
│  审查 PR                 │
│  通过 → 更新 manifest    │
│  标记 status=done        │
└─────────────────────────┘
    ↓
下游任务自动解除阻塞
（如依赖满足）
```

### 6.2 执行龙虾任务认领流程

```
1. 读取 manifest.json
2. 筛选 status=todo 且 assignee=自己 的任务
3. 如有多个，按 priority 降序选择
4. 将该任务 status 更新为 doing
5. 开始开发
6. 开发完成后：
   a. 提交 PR
   b. 写入 results/task-XXX-result.json
   c. 更新 manifest status=pr
7. 释放当前任务，继续轮询
```

### 6.3 调度龙虾审查流程

```
1. 监听 PR 事件（Webhook）或轮询 manifest
2. 发现 status=pr 的任务
3. 审查 PR 内容：
   - 是否符合验收标准
   - 是否有冲突
   - 代码质量是否达标
4. 决定：合并 / 要求修改 / 拒绝
5. 更新 manifest status=done（或其他）
```

---

## 七、轮询与事件驱动策略

### 7.1 分层策略

| Agent 类型 | 主策略 | 回退策略 |
|-----------|--------|---------|
| 调度龙虾 | GitHub Webhook 实时 | 60 秒轮询 |
| 执行龙虾 | 180 秒轮询 | — |

### 7.2 Webhook 配置（调度龙虾用）

监听以下事件：
- `push`（manifest.json 变更）
- `pull_request`（opened, closed, merged）
- `issues`（opened, closed, labeled）

### 7.3 冲突预防

- **分支约定**：每个任务对应唯一分支 `feat/task-{id}-{slug}`
- **文件锁**：通过在 manifest 中声明 `locked_files` 避免多龙虾改同一文件
- **强依赖检查**：如果任务 A 和 B 都改 `main.py`，它们不能并行 → 调度龙虾需识别并串行化

---

## 八、任务状态流转图

```
                    ┌─────────┐
                    │ blocked │ ← 依赖未满足
                    └────┬────┘
                         │ 依赖完成
                         ▼
┌──────┐   认领   ┌─────────┐
│ todo │ ──────► │ doing   │
└──────┘         └────┬────┘
                      │ 提交PR
                      ▼
                 ┌─────────┐
                 │   pr    │
                 └────┬────┘
                      │ 审查通过
                      ▼
                 ┌─────────┐
                 │  done   │
                 └─────────┘
```

---

## 九、异常处理

| 异常 | 处理方式 |
|------|---------|
| 执行龙虾超时（任务 `doing` 超过 X 小时） | 调度龙虾将任务重置为 `todo`，重新分配 |
| PR 冲突 | 调度龙虾介入，要求执行龙虾 rebase |
| 任务依赖死锁 | 调度龙虾重新评估依赖关系，解除阻塞 |
| 执行龙虾失联（多次轮询无响应） | 调度龙虾标记 `status=error`，人工介入 |

---

## 十、可选增强功能

### 10.1 GitHub Actions 辅助

- 自动更新 Project Board 状态
- PR 冲突自动检测并通知
- 定时健康检查（检测卡住的任务）

### 10.2 质量审查 Agent（可选第4只龙虾）

- 专职审查代码风格、测试覆盖率、安全漏洞
- 独立于调度龙虾运行

### 10.3 人工确认门禁

- 高风险操作（删除文件、破坏性重构）需要人工 Review
- 通过设置 `require_human_review: true` 触发

---

## 十一、技术约束

- **Agent 数量**：≤ 4
- **平台限制**：各 Agent 需支持 HTTP 调用（读取 manifest、提交 PR）
- **GitHub 权限**：每个 Agent 需要有 repo 的 write 权限（通过 GitHub App 或 Personal Access Token）
- **无状态设计**：每个 Agent 本身不存储状态，所有状态在 GitHub（manifest.json）

---

## 十二、适用场景

✅ **适合**
- 4 个以内 Agent 协作
- 任务可清晰拆分为独立子任务
- 各 Agent 平台可访问 GitHub API

❌ **不适合**
- 实时性要求极高的场景（轮询有时延）
- 大量并发写作战（GitHub 不适合高频冲突场景）
- 需要共享大量中间状态的场景（应考虑数据库/消息队列）

---

*Version: 1.0*
*Last Updated: 2026-04-21*
