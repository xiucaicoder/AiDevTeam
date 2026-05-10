<p align="center">
  <img src="https://img.shields.io/badge/status-pre--alpha-red" alt="Status: Pre-Alpha">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT">
  <img src="https://img.shields.io/badge/python-3.10+-green" alt="Python 3.10+">
</p>

# AiDevTeam

> One person + multiple AI agents = a virtual software company.

**AiDevTeam** simulates a real software development team — PM, Architect, Developer, QA — that collaboratively turns your ideas into deliverable, tested code. You review at each stage; the agents do the heavy lifting.

```bash
$ aidevteam "Build an inventory management API with FastAPI"

🧠 Orchestrator analyzing...
📋 PM Agent analyzing requirements...
🏗️ Architect Agent designing architecture...
💻 Developer Agent writing code...
🧪 QA Agent running tests...
  ❌ 3/15 failed → Developer fixing... (round 1/3)
  ✅ 15/15 passed
🎉 Delivery complete → workspace/
```

## How It Works

```
   Your Idea
      │
      ▼
🧠 Orchestrator ── splits into tasks
      │
      ├── 📋 PM Agent ──── PRD.md ────────── you review
      │
      ├── 🏗️ Architect ─── architecture.md ── you review
      │
      ├── 💻 Developer ─── src/ code ──────── you review
      │
      ├── 🧪 QA Agent ──── test-report.md
      │    │
      │    ├── ❌ bugs found → Dev fixes (auto, max 3 rounds)
      │    └── ✅ all clear
      │
      ▼
   📦 Delivery → full git-tracked workspace
```

## Features

- **4-Agent pipeline** — PM, Architect, Developer, QA working in sequence
- **QA → Dev feedback loop** — failed tests trigger automatic fixes (unlike MetaGPT's one-shot pipeline)
- **Git workspace** — every agent's output is auto-committed, traceable and reviewable
- **Interactive review** — you approve at each checkpoint like a real CTO
- **SOP templates** — standardized role prompts, reusable across projects

## vs. Existing Projects

| | MetaGPT | CrewAI | AiDevTeam |
|---|---|---|---|
| Multi-Agent | SOP-driven | Task chains | Task chain + review gates |
| Feedback loop | One-shot | One-shot | QA → Dev auto-fix |
| Git workspace | Basic | — | Per-step auto-commit |
| Interaction | Autonomous | Autonomous | Interactive review |
| SOP templates | — | Custom | Built-in, pluggable |

## Quick Start

> 🚧 Under active development. CLI will be available soon.

```bash
pip install aidevteam
aidevteam "Build a todo API with FastAPI"
```

## Milestones

| Phase | Content | Status |
|---|---|---|
| M1 | Project scaffolding + 4 Agent definitions | 🔨 In progress |
| M2 | PM + Architect agents (requirements → architecture) | ⏳ |
| M3 | Developer agent (requirements + architecture → code) | ⏳ |
| M4 | QA agent + feedback loop (test → fix → retest) | ⏳ |
| M5 | Git workspace + MCP toolchain | ⏳ |
| M6 | End-to-end integration + demo | ⏳ |
| M7 | Open-source release + documentation | ⏳ |

## Tech Stack

| Component | Choice |
|---|---|
| Language | Python 3.10+ |
| LLM | Claude / GPT-4o (via litellm) |
| CLI Framework | Rich |
| Code Execution | Local venv + subprocess |
| Workspace | Git auto-commit |

## License

MIT — see [LICENSE](LICENSE)
