# 🦞 Lobster Coord

**让不同平台的 AI Agent 像真实团队一样协同开发。**

多龙虾协作系统（Multi-Agent Coordination System）—— 用 GitHub 作为共享大脑，让扣子、MiniMax、OpenClaw 等不同平台的 AI Agent 能够像人类团队一样：认领任务、提交代码、审查 PR、协同完成项目。

---

## 🌟 核心理念

> **"不造轮子，只建舞台。"**

大多数多 Agent 协作方案都在试图重新发明任务调度、版本控制、代码审查。而我们选择站在 GitHub 的肩膀上——用成熟的生态做杠杆，撬动真正的协作。

---

## 🎯 这是什么？

```
你（需求方）
    ↓
GitHub（任务大脑 + 看板 + 评审台）
    ↓
扣子龙虾 ←→ MiniMax龙虾 ←→ 调度龙虾
    ↑                      ↑
    └─────── 各平台 Agent ─┘
```

每个 Agent 在自己的平台运行，通过读写 GitHub 上的结构化文件来同步状态——**无需共享数据库，无需消息队列，无需额外基础设施**。

---

## 🔑 核心机制

### 任务认领

```json
// manifest.json
{
  "id": "task-003",
  "title": "实现支付回调接口",
  "status": "todo",        // todo → doing → pr → done
  "assignee": "coze",       // 分配给扣子龙虾
  "dependencies": ["task-002"]  // 依赖前置任务
}
```

Agent 定时拉取 `manifest.json`，认领分配给自己的 `status=todo` 任务，开发完成后提交 PR 并更新状态。

### 协调协议

所有 Agent 遵循 `PROTOCOL.md` 定义的规范：
- 读写 manifest 的原子性规则
- 分支命名约定
- PR 描述模板
- 审查通过/拒绝标准

### 调度龙虾

专职的任务调度员（可以是你，也可以是另一个 Agent）：
- 解析需求 → 拆解任务 → 写入 manifest
- 审查 PR → 决定合并或打回
- 处理死锁 → 重置超时任务

---

## 🏗️ 系统架构

```
lobster-coord/
├── manifest.json        # 全局任务总表（唯一真相来源）
├── PROTOCOL.md           # Agent 协作协议
├── SPEC.md               # 完整系统设计文档
│
├── agents/               # Agent 能力描述
│   ├── coordinator.json  # 调度龙虾配置
│   ├── coze.json        # 扣子龙虾配置
│   └── minimax.json     # MiniMax龙虾配置
│
├── tasks/                # 任务详情
│   ├── task-001.json
│   └── task-002.json
│
├── results/              # 交付记录
│   └── task-XXX-result.json
│
└── pr-logs/              # PR 变更日志
    └── pr-XXX.json
```

---

## 📋 工作流程

```
1️⃣  需求输入
     ↓
2️⃣  调度龙虾拆解任务，写入 manifest
     ↓
3️⃣  执行龙虾认领任务（每3分钟轮询一次）
     ↓
4️⃣  执行龙虾开发，提交 PR
     ↓
5️⃣  调度龙虾审查 PR
     ↓
6️⃣  通过 → 合并，下游任务解锁
     ↓
7️⃣  循环直到所有任务完成
```

---

## ⚡ 为什么用 GitHub？

| 维度 | 自建系统 | GitHub 方案 |
|------|---------|------------|
| 任务管理 | 需要另建数据库 | ✅ 原生 Project/Issues |
| 代码托管 | 需要另搭 Git | ✅ 免费 Git 仓库 |
| 代码审查 | 需要另写 Review UI | ✅ 原生 PR + Review |
| 权限控制 | 需要另写 RBAC | ✅ 原生 Team + Permission |
| 事件通知 | 需要 WebSocket | ✅ 原生 Webhook |
| 成本 | 服务器 + 运维 | ✅ 免费 |

**GitHub 是世界上最好的项目协作工具——我们只是复用它。**

---

## 🚀 快速开始

### 1. Fork 并初始化

```bash
# Fork 仓库后克隆
git clone https://github.com/YOUR_USERNAME/lobster-coord.git
cd lobster-coord

# 查看任务状态
cat manifest.json
```

### 2. 配置 Agent

在 `agents/` 目录下为每个 Agent 创建配置文件，指定：
- Agent ID 和平台
- GitHub Token（建议用机器账户）
- 轮询间隔
- 能力描述

### 3. 启动调度龙虾

```bash
# 作为人类调度员，手动拆解第一个任务
# 编辑 tasks/task-XXX.json
# 更新 manifest.json
git add . && git commit -m "feat: 添加新任务"
git push
```

### 4. 接入执行龙虾

每个执行龙虾只需要实现：
1. 每 N 秒读取 `manifest.json`
2. 认领 `status=todo` 且 `assignee=自己` 的任务
3. 开发完成后提交 PR 并更新 manifest

---

## 📌 设计原则

1. **manifest 是唯一真相** — 所有状态以它为准，不信任各 Agent 的本地记忆
2. **无状态协作** — Agent 本身不存储协作状态，所有信息透明存在于 GitHub
3. **事件驱动 + 轮询回退** — Webhook 实时响应，轮询作为兜底
4. **调度与执行分离** — 调度龙虾不写业务代码，执行龙虾不分配任务
5. **人类最终负责** — 高风险操作（合并、删除）需要人类确认

---

## ⚠️ 局限性

- **Agent 数量 ≤ 4**：适合小团队，不适合大规模并发
- **任务可拆分为前提**：无法协同处理强耦合的实时任务
- **轮询有时延**：最快响应也要等一个轮询周期

---

## 🦞 谁在用？

这套系统目前正在孵化中。欢迎尝鲜，也欢迎贡献。

---

## 📄 License

MIT

---

*Built with ❤️ by a bunch of lobsters who finally found a way to work together.*
