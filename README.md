# Hi, I'm 李卓霖 👋

> **用 Agent 协作体系把 AI 编程从"更快地写代码"变成"更少地犯错误"。**
> *Building an Agent collaboration system — not just coding faster, but making fewer mistakes.*

[English](#english)

---

## 🧠 Agent 协作体系

```
        ┌─────────────────────────────────┐
        │         🧠 Reflection            │  独立项目
        │  桌面复盘应用 · 观察自己的内心     │  Standalone
        └─────────────────────────────────┘
        ┌─────────────────────────────────┐
        │       🔀 weaver-evolve           │  编排层
        │  跨项目知识整理 · 全局同步· 自进化 │  Orchestration
        └─────────────────────────────────┘
   ┌──────────┬──────────┬──────────┬──────────┐
   │ 🏗️      │ 🔍      │ 🩺      │ 🧹      │
   │ boot-   │ skill-  │ debug-  │ file-   │  核心 Skill 层
   │ strapper│optimizer│architect│ tidy    │  Core Skills
   │ 创建     │ 优化     │ 复盘     │ 整理     │
   ├──────────┴──────────┴──────────┴──────────┤
   │              🧠 memory-keeper              │
   │          记忆管理 · 跨会话底座              │
   └───────────────────────────────────────────┘
        ┌─────────────────────────────────┐
        │       🌐 web-search-mcp          │  基础设施层
        │   多后端搜索 MCP · AI 的联网能力   │  Infrastructure
        └─────────────────────────────────┘
```

**每一层解决一个问题：**

- **基础设施层** — AI 不能联网等于闭眼编程。`web-search-mcp` 给所有 skill 提供联网搜索能力，自动检测最优后端。
- **核心 Skill 层** — 一个 Skill 的完整生命周期：创建(bootstrapper) → 持续优化(optimizer) → 事后复盘(debug-architect) → 整理归位(file-tidy)。底座 `memory-keeper` 保证跨会话记忆不丢失。*每个 Skill 都在帮助其他 Skill 变得更好。*
- **编排层** — 当 Skill 多了之后，需要"整理 Skill 的 Skill"。`weaver-evolve` 定期做全局知识整理，让体系自我迭代。
- **独立项目** — `Reflection` 跳出 coding，回到人本身：我们在想什么、我们为什么这样想。

## 🏗️ 设计哲学

**1. 长期复利 > 短期便利**

每次决策问自己：三个月后回头看，是会庆幸还是会后悔？
建一套规则让未来 100 次对话受益，而不是为今天的一次对话打补丁。

**2. 系统化思考，而非脚本堆砌**

不是"报错了修一下"，而是"为什么报错 → 如何不再报错 → 如何让其他 Skill 也不报这个错"。
每个工具是体系中的一个节点，互相调用、互相强化。

**3. 工具为人服务，不是反过来**

AI 编程的终点不是"少写几行代码"。
是"更少地犯错误"、"更清晰地思考"、"把时间留给真正重要的决策"。

## 📦 核心项目

### 🏗️ [skill-bootstrapper](https://github.com/2021291696/skill-bootstrapper)
> Skill 创建编排器 — 从需求到 GitHub 发布全流程。

**解决什么：** 想建一个新 Skill，但不知道从哪开始？bootstrapper 自动判断复杂度、选最优路径——简单走快速通道，复杂调 eval 迭代验证。

**关键取舍：** 先查市场有没有现成的 → 避免重复造轮子。这是长期复利的第一道防线。

### 🩺 [debug-architect](https://github.com/2021291696/debug-architect)
> 调试建筑师 — 项目完成后扫描报错、分析根因、归档教训、生成预防规则。

**解决什么：** 项目做到最后，各种报错散落在对话历史里没人总结。同一个坑反复踩。debug-architect 把碎片变成预防体系。

**关键取舍：** 频率不等于重要。一个发生 10 次的拼写错误和一个发生 1 次的架构缺陷——后者优先级更高。所以用"诊断把握 × 长期复利"四象限分级，而不是按频率排序。

### 🔍 [skill-optimizer](https://github.com/2021291696/skill-optimizer)
> Skill 优化器 — 对话驱动的元技能，按置信度识别改进点。

**解决什么：** Skill 用久了会腐烂：触发词不准、流程冗余、内容过时。optimizer 分析对话上下文，告诉你"这几个 Skill 应该改"，但必须通过长期复利滤网——改了三个月后不后悔。

**关键取舍：** 不确定的不动。中等置信度的发现必须经过对抗验证——让另一个 Agent 从反面论证"这个修改真的必要吗？"确认后才推荐。

### 🔀 [weaver-evolve](https://github.com/2021291696/weaver-evolve)
> 编织者·自我迭代 — 跨项目记忆分层归位、全局配置审查、经验模式识别。

**解决什么：** 当多个项目并行时，记忆会分散、配置会冲突、该沉淀的经验没沉淀。weaver 定期全局整理，把信息路由到正确的层级。

**关键取舍：** 不做高频操作。定时使用而非每次对话触发——全局整理的价值在于"拉开距离看"。

## 🛠️ 技术栈

| 类别 | 技术 |
|------|------|
| **Agent 框架** | Claude Code, Agentica SDK |
| **LLM** | Claude Opus 4.6, DeepSeek V4 |
| **后端语言** | Python (FastAPI, LangChain), Node.js |
| **工具链** | uv, npm, gh CLI, Git |
| **数据** | PostgreSQL, SQLite, Obsidian |
| **MCP** | 自建 MCP Server ×2 (web-search, excel) |

## 📫 连接

- **GitHub:** [@2021291696](https://github.com/2021291696)
- **Email:** 2021291696@qq.com

---

## English

# Hi, I'm Zhuolin Li 👋

> **Building an Agent collaboration system that turns AI coding from "write faster" into "make fewer mistakes."**

### 🧠 The System

My 8 repositories form a layered architecture:

- **Infrastructure:** `web-search-mcp` — multi-backend search so AI agents can reach the web
- **Core Skills:** `skill-bootstrapper` (create) → `skill-optimizer` (improve) → `debug-architect` (learn from errors) → `file-tidy` (organize), all resting on `memory-keeper` (cross-session persistence)
- **Orchestration:** `weaver-evolve` — the skill that tidies all skills, enabling self-evolution
- **Standalone:** `Reflection` — a desktop app for introspection, because tools should serve the person, not the other way around

### 🏗️ Design Philosophy

1. **Long-term compounding over short-term convenience** — every decision passes the "will I regret this in 3 months?" test
2. **Systems thinking over script piling** — build frameworks that prevent entire categories of problems
3. **Tools serve humans** — the end goal of AI coding isn't fewer keystrokes, it's clearer thinking

### 🛠️ Stack

Claude Code · Agentica SDK · Claude Opus · DeepSeek · Python · FastAPI · LangChain · Node.js · PostgreSQL · Obsidian

### 📫 Contact

- **GitHub:** [@2021291696](https://github.com/2021291696)
- **Email:** 2021291696@qq.com
