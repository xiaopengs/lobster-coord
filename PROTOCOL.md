# 📜 Agent 协作协议 — PROTOCOL.md

> 所有龙虾必须遵循的协作规范

---

## 一、基础原则

1. **manifest.json 是唯一真相来源** — 所有任务状态以 manifest 为准
2. **不争夺同一任务** — `status=doing` 的任务只能有一个执行者
3. **原子性提交** — 每次更新 manifest 都是完整替换，不做合并
4. **失败重试** — 网络异常时至少重试 3 次，指数退避

---

## 二、Agent 标识

| ID | 平台 | 说明 |
|----|------|------|
| `coordinator` | 调度平台 | 任务分发和审查 |
| `coze` | 扣子 | 执行龙虾 A |
| `minimax` | MiniMax | 执行龙虾 B |
| `reviewer` | 可选 | 质量审查（可选第4只） |

---

## 三、文件读写规范

### 3.1 读取 manifest.json

**URL**: `https://raw.githubusercontent.com/{owner}/{repo}/main/manifest.json`

**频率**:
- 执行龙虾：每 180 秒（可配置）
- 调度龙虾：Webhook 触发 + 60 秒回退轮询

### 3.2 更新 manifest.json

**方式**: 完整文件替换（PUT / overwrite）

**流程**:
```
1. 读取最新 manifest.json
2. 本地修改内存中的 JSON
3. 提交更新（commit message 需含 task ID）
```

**⚠️ 禁止行为**:
- 不要基于旧版本修改后强制覆盖（会丢失他人更新）
- 不要在 JSON 中存储超过 10MB 的数据

---

## 四、任务认领规范

### 4.1 认领条件（同时满足）

- `status === "todo"`
- `assignee === "自己的agent_id"` 或 `assignee === "unassigned"`
- 所有 `dependencies` 中的任务状态均为 `done`
- 任务未被其他 Agent 锁定

### 4.2 认领步骤

```json
// 1. 将任务 status 更新为 "doing"
// 2. 在任务的 agent_id 下标记 current_task
// 3. 提交 manifest.json
```

### 4.3 认领失败

- 不满足依赖条件 → 跳过，继续轮询
- 已被其他 Agent 领取 → 跳过，继续轮询
- 无可用任务 → 空闲等待

---

## 五、PR 提交流程

### 5.1 分支命名

```
feat/task-{id}-{简短描述}
fix/task-{id}-{简短描述}
refactor/task-{id}-{简短描述}
```

**示例**: `feat/task-001-login-api`

### 5.2 PR 内容模板

```markdown
## 关联任务
- Task ID: task-001
- Manifest: [link](#)

## 变更内容
<!-- 简要说明改了什么 -->

## 验收标准检查
- [ ] 标准1
- [ ] 标准2

## 测试结果
<!-- 单元测试 / 集成测试输出 -->

## 遗留问题
<!-- 如有 -->
```

### 5.3 PR 提交后

1. 在 `results/task-XXX-result.json` 写入交付记录
2. 更新 `manifest.json` 中对应任务的 `status: "pr"` 和 `pr_url`

---

## 六、审查规范（调度龙虾）

### 6.1 审查检查项

- [ ] PR 内容与 task description 一致
- [ ] 验收标准全部满足
- [ ] 无合并冲突
- [ ] 代码不包含明显安全隐患
- [ ] 如有测试，测试通过

### 6.2 审查结果

| 结果 | manifest 更新 | 动作 |
|------|-------------|------|
| 通过 | `status: "done"` | 自动合并 PR |
| 需修改 | `status: "doing"` | 评论具体修改意见 |
| 拒绝 | `status: "todo"` | 重置任务，注明原因 |

---

## 七、日志规范

### 7.1 PR 日志 (pr-logs/)

```json
{
  "pr_url": "https://github.com/owner/repo/pull/13",
  "task_id": "task-001",
  "agent_id": "coze",
  "action": "opened|merged|closed|review_requested",
  "timestamp": "2026-04-21T22:00:00+08:00",
  "notes": "optional"
}
```

---

## 八、冲突处理

### 8.1 文件冲突

当两个 Agent 同时修改同一文件时：
1. 先提交 PR 的 Agent 优先
2. 后提交的 Agent 需要 rebase 后重新提交
3. 调度龙虾介入协调

### 8.2 任务依赖冲突

当任务 A 依赖任务 B，但 B 被错误标记为 done 时：
- 调度龙虾检测并纠正
- 可人工干预解除

---

## 九、Agent 上下线

### 9.1 上线

在 `manifest.json` 的 `agents` 中更新：
```json
{
  "last_pull": "<当前时间>",
  "status": "idle"
}
```

### 9.2 离线

- 超过 10 分钟无 `last_pull` 更新 → 视为离线
- 调度龙虾将离线 Agent 的 `doing` 任务重置为 `todo`

---

## 十、版本约定

| 版本 | 日期 | 说明 |
|------|------|------|
| 1.0 | 2026-04-21 | 初始协议 |

---

*所有 Agent 必须严格遵循此协议，违反者将被调度龙虾标记为「失序」并暂停任务分配。*
