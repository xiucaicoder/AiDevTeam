<p align="center">
  <img src="https://img.shields.io/badge/status-pre--alpha-red" alt="状态：开发中">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="协议：MIT">
  <img src="https://img.shields.io/badge/python-3.10+-green" alt="Python 3.10+">
</p>

# AiDevTeam

> 一人 + 多 Agent = 一个虚拟软件公司。

**AiDevTeam** 模拟真实的软件开发团队——产品经理、架构师、工程师、QA——协作把你的想法变成可交付、经过测试的代码。你在每个阶段审查把关，Agent 军团负责干活。

```bash
$ aidevteam "做一个 FastAPI 库存管理系统，支持商品 CRUD、入库出库、库存预警"

🧠 Orchestrator 拆解任务中...
📋 PM Agent 分析需求中...
🏗️ Architect Agent 设计方案中...
💻 Developer Agent 编写代码中...
🧪 QA Agent 测试验证中...
  ❌ 3/15 未通过 → Developer 修复中... (第 1/3 轮)
  ✅ 15/15 通过
🎉 交付完成 → workspace/
```

## 工作流程

```
   你的需求
      │
      ▼
🧠 Orchestrator ── 拆解为任务链
      │
      ├── 📋 PM Agent ──── 输出 PRD.md ────────── 你审查
      │
      ├── 🏗️ Architect ─── 输出 architecture.md ── 你审查
      │
      ├── 💻 Developer ─── 输出 src/ 代码 ──────── 你审查
      │
      ├── 🧪 QA Agent ──── 输出 test-report.md
      │    │
      │    ├── ❌ 发现 Bug → Dev 自动修复 (最多 3 轮)
      │    └── ✅ 全部通过
      │
      ▼
   📦 交付 → 完整 Git 工作区
```

## 核心特性

- **4 Agent 流水线** — PM、Architect、Developer、QA 串行协作
- **QA → Dev 反馈闭环** — 测试不通过自动修复（区别于 MetaGPT 的单向流水线）
- **Git 工作区** — 每个 Agent 产出自动 commit，可追溯、可回滚
- **交互式审查** — 每个阶段暂停等你审查，像真实 CTO 审阅团队产出
- **SOP 模板库** — 标准化角色 Prompt，项目间可复用

## 与现有项目对比

| | MetaGPT | CrewAI | AiDevTeam |
|---|---|---|---|
| 多 Agent 编排 | SOP 驱动 | Task 依赖链 | Task 链 + 审查关卡 |
| 反馈循环 | 单向 | 单向 | QA → Dev 自动修复 |
| Git 工作区 | 基础 | — | 每步自动 commit |
| 用户交互 | 全自动 | 全自动 | 交互式审查 |
| SOP 模板 | — | 自定义 | 内置，可插拔 |

## 技术栈

| 组件 | 选型 |
|---|---|
| 语言 | Python 3.10+ |
| LLM | Claude / GPT-4o (通过 litellm) |
| CLI 框架 | Rich |
| 代码执行 | 本地 venv + subprocess |
| 工作区 | Git 自动 commit |

## Agent 角色

| 角色 | 输入 | 产出 |
|---|---|---|
| 📋 PM Agent（产品经理） | 用户需求 | PRD.md（用户故事、验收标准） |
| 🏗️ Architect Agent（架构师） | PRD.md | architecture.md（技术选型、DB Schema、API 设计） |
| 💻 Developer Agent（工程师） | PRD + 架构 | src/ 可运行代码 |
| 🧪 QA Agent（测试工程师） | PRD + 架构 + 代码 | test-report.md（通过率、Bug 清单） |

## 快速开始

> 🚧 正在开发中，CLI 即将上线。

```bash
pip install aidevteam
aidevteam "做一个 FastAPI Todo API"
```

## 里程碑

| 阶段 | 内容 | 状态 |
|---|---|---|
| M1 | 项目骨架 + 4 Agent 定义 | 🔨 进行中 |
| M2 | PM + Architect Agent 联调（需求 → 架构） | ⏳ |
| M3 | Developer Agent 接入（需求 + 架构 → 代码） | ⏳ |
| M4 | QA Agent + 反馈闭环（生成 → 测试 → 修复 → 再测） | ⏳ |
| M5 | Git Workspace + MCP 工具链 | ⏳ |
| M6 | 端到端打通 + 示例项目演示 | ⏳ |
| M7 | 开源发布 + 文档完善 | ⏳ |

## License

MIT — 详见 [LICENSE](LICENSE)
