# Claude Memory / Lossless 插件 / OpenCode 渐进式披露机制调研报告

> 研究周期：2026 年 6 月 | 审查来源：21 个 | 提取声明：99 条 | 验证通过：17 条

---

## 目录

1. [概述：三种系统的设计哲学差异](#1-概述三种系统的设计哲学差异)
2. [Claude Memory](#2-claude-memory)
   - [2.1 系统架构](#21-系统架构)
   - [2.2 CLAUDE.md 与 Auto Memory](#22-claudemd-与-auto-memory)
   - [2.3 渐进式披露机制](#23-渐进式披露机制)
   - [2.4 KV Cache 影响与局限性](#24-kv-cache-影响与局限性)
3. [Lossless Context Manager (LCM)](#3-lossless-context-manager-lcm)
   - [3.1 系统架构：DAG 摘要层次](#31-系统架构dag-摘要层次)
   - [3.2 Session 内披露：子 Agent 扩展](#32-session-内披露子-agent-扩展)
   - [3.3 跨 Session 披露：六阶段流水线](#33-跨-session-披露六阶段流水线)
   - [3.4 KV Cache 影响与局限性](#34-kv-cache-影响与局限性)
4. [OpenCode 生态](#4-opencode-生态)
   - [4.1 memsearch：三层渐进式召回](#41-memsearch三层渐进式召回)
   - [4.2 lodmem：三层 LOD 摘要 + 缓存感知设计](#42-lodmem三层-lod-摘要--缓存感知设计)
   - [4.3 OpenCode 核心的渐进式披露](#43-opencode-核心的渐进式披露)
5. [三系统对比](#5-三系统对比)
   - [5.1 核心架构对比](#51-核心架构对比)
   - [5.2 Session 内渐进式披露对比](#52-session-内渐进式披露对比)
   - [5.3 跨 Session 渐进式披露对比](#53-跨-session-渐进式披露对比)
   - [5.4 KV Cache 复用影响对比](#54-kv-cache-复用影响对比)
   - [5.5 安全风险对比](#55-安全风险对比)
6. [跨系统攻击面：MINJA 攻击](#6-跨系统攻击面minja-攻击)
7. [开放问题](#7-开放问题)
8. [参考文献](#8-参考文献)

---

## 1. 概述：三种系统的设计哲学差异

三种系统对渐进式披露采取了 **根本不同的设计哲学**：

| 维度 | Claude Memory | Lossless (LCM) | OpenCode 生态 |
|------|-------------|----------------|--------------|
| **核心思路** | 用户/Claude 手写的结构化笔记 | DAG 自动摘要 + 无损存储 | 插件生态，多样化的上下文管理 |
| **谁写记忆** | 用户写 CLAUDE.md + Claude 写 MEMORY.md | Agent 自动生成摘要 DAG | 第三方插件（memsearch/lodmem） |
| **披露方向** | 用户主动告知 → Agent 被动接收 | Agent 自动压缩 → 按需解压 | 插件决定披露时机和粒度 |
| **压缩策略** | 硬截断（200 行/25KB） | 三级压缩（Normal→Aggressive→Deterministic） | LOD 选择性注入 |
| **原始数据保留** | ❌ 截断后丢失 | ✅ SQLite 永久保留 | 取决于插件实现 |
| **扩展方式** | 用户修改文件 | 子 Agent 展开工具（lcm_expand） | 插件提供的 recall 机制 |

---

## 2. Claude Memory

> 来源：Anthropic 官方文档、Sfeir Institute 深度分析、Vectorize 报告

### 2.1 系统架构

Claude Memory 由 **两个互补系统** 组成：

```
Claude Memory
├── 用户书写层: CLAUDE.md
│   ├── managed policy (企业管理策略)
│   ├── user (~/.claude/ 全局)
│   ├── project (仓库根目录)
│   ├── local (.claude/rules/ 子目录分级)
│   └── nested (.claude/ 子目录，按需加载)
│
└── Claude 书写层: Auto Memory
    └── ~/.claude/projects/<project>/memory/
        ├── MEMORY.md (索引，200 行/25KB 截断)
        ├── topic_1.md (主题文件，按需读取)
        └── topic_2.md
```

**加载顺序**（后加载覆盖先加载的冲突规则）：

```
User CLAUDE.md → Project CLAUDE.md → .claude/rules/ → Auto Memory (MEMORY.md)
```

### 2.2 CLAUDE.md 与 Auto Memory

#### CLAUDE.md

- **祖先目录遍历**：启动时从 CWD 向祖先目录爬升，加载沿途所有 CLAUDE.md
- **子目录按需加载**：`.claude/` 子目录内的 CLAUDE.md 只在访问该目录下的文件时加载
- **编译后存活**：只有 **项目根目录** 的 CLAUDE.md 在 `/compact` 编译后自动重读并注入；嵌套 CLAUDE.md **不重新注入**

#### Auto Memory (MEMORY.md)

- **加载截断**：session 启动时只加载 MEMORY.md 的前 200 行或前 25KB（两者先到者）
- **按需扩展**：超出截断限制的内容不加载；主题文件（topic_*.md）不会在启动时自动加载，需通过标准文件工具读取
- **Claude 自动写入**：Claude 会在 session 中自动记录构建命令、发现的模式、需要避免的错误
- **格式要求**：每个记忆文件以 YAML frontmatter 开头（name, description, metadata），正文自由格式

**"编译后什么存活"**[Claude Code 官方文档]:

| 内容 | 编译后是否存活 |
|------|:-----------:|
| 项目根目录 CLAUDE.md | ✅ 自动重读并注入 |
| 嵌套 CLAUDE.md（子目录） | ❌ 不重新注入 |
| System prompt | ✅ |
| 用户消息后续轮次 | ❌ 被压缩 |
| Auto memory (MEMORY.md) | ✅ 重新注入（截断后） |

### 2.3 渐进式披露机制

Claude Memory 的渐进式披露是一种 **"被动渐进式"模式**：

```
Session N
  ├─ 启动: 加载 CLAUDE.md + MEMORY.md (前 200 行)
  ├─ 工作中: 按需访问的主题文件 → 更多信息披露
  ├─ CLAUDE.md 中的信息始终对 Claude 可见
  └─ 编译时: MEMORY.md 被截断为 200 行 → 早期信息丢失

Session N+1
  ├─ 启动: 重新加载 CLAUDE.md + 更新后的 MEMORY.md
  ├─ 丢失: 上一轮 MEMORY.md 中被截断超 200 行的条目
  └─ 新增: 上一轮 Claude 新写的记忆
```

**三阶段披露过程**：

```
阶段 1 — 冷启动 (Session 开始)
  ├─ 注入: project CLAUDE.md + user CLAUDE.md + auto MEMORY.md 前 200 行
  └─ Agent 可见: 项目规则、构建命令、过去的发现

阶段 2 — 按需加载 (工作中)
  ├─ 当访问子目录时 → 加载该目录的 CLAUDE.md
  ├─ 当调用文件读取时 → 可读取 MEMORY.md 中引用的主题文件
  └─ 渐进式: "只有需要时才显示更多"

阶段 3 — 编译与截断 (Session 结束时)
  ├─ Claude 评估哪些记忆值得保留
  ├─ 写入新的 MEMORY.md 条目
  └─ MEMORY.md 被截断 → 不常用的记忆被丢弃
```

### 2.4 KV Cache 影响与局限性

| 方面 | 情况 |
|------|------|
| **KV Cache 命中** | CLAUDE.md 和 MEMORY.md 在 session 间变化 → 不同 session 的 KV cache 不能复用 |
| **编译时 Cache 失效** | `/compact` 会清除上下文 → 所有 KV cache 失效，全量重计算 |
| **每次启动时** | 重新加载文件 → KV cache 从零开始 |
| **嵌套加载** | 按需读取子目录 CLAUDE.md 时触发新的 prefill |

**主要局限**：
- **硬截断而非压缩**：200 行/25KB 的限制意味着超出部分的信息永久丢失
- **无结构化的"展开"机制**：无法从摘要展开回看原始 detail（不是无损的）
- **跨 session 记忆衰减**：不常用的记忆在每次编译后可能被淘汰

---

## 3. Lossless Context Manager (LCM)

> 来源：arXiv:2605.04050 (Feb 2026)、lossless-claw GitHub 仓库、@donadiosolutions/lcm npm 包

### 3.1 系统架构：DAG 摘要层次

LCM 的核心是用 **DAG（有向无环图）** 替换 sliding-window 上下文丢弃：

```
 原始消息 (SQLite 永久保留)
      │
      ▼
 ┌─────────────┐   约 20,000 tokens → 约 1,200 tokens
 │ Leaf Node   │   (Level 0 摘要)
 └──────┬──────┘
        │ 至少 4 个 leaf 才能合并
        ▼
 ┌─────────────┐   约 2,000 tokens
 │ Condensed   │   (Level 1+ 摘要)
 │ Node        │
 └──────┬──────┘
        │ 递归合并 → 更高级别的总结
        ▼
 ┌─────────────┐
 │ Root Node   │   最终摘要
 └─────────────┘
```

**三种压缩级别**：

| 级别 | 名称 | 方式 | 目标大小 | 适用场景 |
|:----:|------|------|:-------:|---------|
| **L1** | Normal | LLM 摘要（temperature 0.2） | ~1,200 tokens | 日常压缩 |
| **L2** | Aggressive | LLM 要点提炼（temperature 0.1） | ~2,000 tokens (condensed) | 空间不足时 |
| **L3** | Deterministic | 确定性截断到 512 tokens | ~512 tokens | 保证收敛，永不失败 |

**关键设计**：
- **SQLite 持久化**：每条原始消息保存在 SQLite 中，**永不删除**
- **摘要回链**：每个摘要节点维护指向原始消息的指针 `message_id`
- **最小 fanout = 4**：至少合并 4 个子节点，防止过早合并丢失细节
- **每次启动时重建 DAG**：但对特定会话的 DAG 只计算一次，之后复用

### 3.2 Session 内披露：子 Agent 扩展

LCM 给 Agent 提供 **3 个工具** 用于渐进式披露：

```
main agent context (只看到压缩后的摘要)
  │
  ├─ lcm_grep(query)          → 在摘要中搜索关键字
  ├─ lcm_describe(node_id)    → 查看特定摘要节点的详情
  │
  └─ lcm_expand(node_id)      → ⚠️ 仅子 Agent 可用
       │
       ▼
  sub-agent (独立上下文窗口)
       ├─ 从 SQLite 读取原始消息
       ├─ 在独立 context 中分析
       └─ 返回结论给 main agent
```

**关键设计决策：lcm_expand 限制为子 Agent 专用**
- 主 Agent **不能直接调用** lcm_expand
- 必须通过 Task tool 启动子 Agent 来展开细节
- 目的：**防止主上下文窗口失控增长**
- 主 Agent 的上下文中始终只有 **压缩后的摘要行**

```
[主 Agent 上下文]
─────────────────────────────────────────
System Prompt | Knowledge | 压缩摘要摘要摘要
─────────────────────────────────────────
                                       ← 体积受控

当需要看细节时:
  主 Agent → Task "看代码实现" 
                  ↓
           子 Agent (独立窗口)
           lcm_expand → SQLite → 读取原始消息
                                   ↓
           返回分析结果给主 Agent

[主 Agent 上下文] ← 不受影响
```

### 3.3 跨 Session 披露：六阶段流水线

LCM 的跨 session 记忆通过 **六阶段流水线** 实现（@donadiosolutions/lcm fork）：

```
Persist → Summarize → Condense → Promote → Restore → Recall

 阶段 1: Persist     — 每条消息写入 SQLite
 阶段 2: Summarize   — 生成 Leaf Node 摘要
 阶段 3: Condense    — 合并为 Condensed Node
 阶段 4: Promote     — ↑ 将持久化的洞察复制到跨 session 长期记忆
 阶段 5: Restore     — 新 session 启动时从 SQLite 恢复 DAG
 阶段 6: Recall      — 通过 lcm_expand 等工具按需召回到 agent
```

**通过 Claude Code Hook 生命周期映射**：

| Hook 事件 | LCM 操作 | 时机 |
|----------|---------|------|
| `SessionStart` | 恢复之前的摘要 DAG + 注入 promoted 记忆 | 每次 session 开始 |
| `UserPromptSubmit` | 注入记忆搜索 hint | 每次用户输入 |
| `PreCompact` | 写入 DAG 摘要 | 编译前保存当前进展 |
| `SessionEnd` | 接入 transcript 并更新长期记忆 | session 结束 |

**Promote 步骤是跨 session 的关键**：
- 不是所有摘要都值得跨 session 保留
- Promote 筛选"持久化的洞察"（durable insights）复制到长期记忆
- 不 promote 的摘要只在本 session 的 DAG 中存在

### 3.4 KV Cache 影响与局限性

| 方面 | 情况 |
|------|------|
| **KV Cache 命中** | 每 session 的压缩摘要不同 → 跨 session cache 不命中 |
| **子 Agent 上下文** | 独立上下文窗口，不影响主 KV cache |
| **DAG 重建计算成本** | 每次 session 启动需从 SQLite 重建 DAG，消耗 prefill token |
| **Hook 注入** | SessionStart/UserPromptSubmit 注入额外内容 → 增加 prefill 量 |

**主要局限**：
- 跨 session Promote 功能仅在 @donadiosolutions/lcm fork 中实现，原始 lossless-claw 无此功能
- 存在已知实现缺陷（Issue #32: 工具未暴露, Issue #89: schema 时序问题）
- DAG 重建的计算成本在长 session 中可能显著

---

## 4. OpenCode 生态

OpenCode 核心没有内置记忆系统，渐进式披露由**第三方插件**实现。

### 4.1 memsearch：三层渐进式召回

> 来源：zilliztech/memsearch 官方文档及源代码

```
memsearch 三层渐进式召回
  Layer 1: Search     — 搜索会话索引（紧凑，~50-100 tokens/结果）
  Layer 2: Expand     — 查看搜索结果的时序上下文
  Layer 3: Transcript — 获取完整对话原文
```

**关键特性**：

- **冷启动注入**：通过 `experimental.chat.system.transform` hook 将先前的记忆注入新 session 的 system prompt
- **三层 vs 单层**：memsearch 明确对比了"典型系统只有单层"（直接搜出全文），而自己的三层设计实现了渐进式披露

```
[新 Session 启动]
     │
     ▼
system.transform hook
     │
     ▼
将最近的记忆注入 system prompt ← 冷启动上下文
     │
     ▼
Agent 工作过程中 → 调用 memsearch 的搜索工具
     │
     ▼
  Search (紧凑索引) → Expand (时序上下文) → Transcript (完整记录)
  渐进式: tokens 从 50 → 500 → 5000 逐步暴露
```

### 4.2 lodmem：三层 LOD 摘要 + 缓存感知设计

> 来源：github.com/agenteractai/lodmem

```
lodmem Level-of-Detail 摘要
  LOD-1: 一句话摘要          → 每轮自动注入 agent 上下文
  LOD-2: 结构化详情          → 按需取用
  LOD-max: 机器可读的检索指令  → 让 agent 知道如何获取完整内容
```

**KV Cache 感知设计 — lodmem 最独特的贡献**：

```
┌────────────────────────────────────────────────────┐
│  lodmem-context.ts                                 │
│                                                    │
│  system.transform:                                  │
│    └─ injectStableDirective()                      │
│       └─ 输出每次 byte-identical                    │
│       └─ 注释: "never changes → system prompt      │
│            is identical every turn → full           │
│            Claude cache hit every turn"             │
│                                                    │
│  messages.transform:                                │
│    └─ 每轮更新索引（无额外 KV cache 开销）            │
└────────────────────────────────────────────────────┘
```

**设计原则**：
- `system.transform` 输出**每轮完全一致** → 触发 KV cache 全命中
- `messages.transform` 输出变化的索引 → 不增加 cache 负担
- 明确将"稳定 directive"与"变化索引"分离，最大化 cache 效率

### 4.3 OpenCode 核心的渐进式披露

OpenCode 本身没有复杂的记忆系统。其上下文管理的核心机制：

- **Session 本质是短暂的（ephemeral）**：默认没有跨 session 记忆
- **2015 年提出的 AGENTS.md 系统**（Feature Request #9511）：
  - 受 Claude Code 的嵌套 CLAUDE.md 启发
  - 计划实现分级 AGENTS.md，根据项目上下文渐进式披露
  - 截至本研究时仍在讨论中，未实现

---

## 5. 三系统对比

### 5.1 核心架构对比

| 维度 | Claude Memory | Lossless (LCM) | OpenCode 生态 |
|------|-------------|----------------|--------------|
| **存储** | 文件系统（.md） | SQLite | 插件自身存储 |
| **压缩方式** | 硬截断（200 行/25KB） | DAG 三级摘要 | LOD 选择注入 |
| **原始消息保留** | ❌ 丢失 | ✅ SQLite 永久 | 取决于插件 |
| **摘要粒度** | 无摘要，只有限制 | Leaf (~1.2K) → Condensed (~2K) | LOD-1 一句话 → LOD-2 详情 |
| **扩展工具** | 标准文件读取 | lcm_grep / lcm_describe / lcm_expand | memsearch 搜索工具 |
| **子 Agent 隔离** | ❌ 无 | ✅ lcm_expand 子 Agent 专用 | 取决于插件 |

### 5.2 Session 内渐进式披露对比

```
Session 进行中 → 上下文增长 → 需要压缩

Claude Memory:
  上下文达到限制 → /compact → 前 200 行的 MEMORY.md 被保留
                                     ↓
  早期 detail 永久丢失，无法回看                                   

LCM:
  上下文达到阈值 (75%) → 触发 DAG 压缩
       │
       ├─ 原始消息 → SQLite (保留)
       ├─ 摘要 → 注入主上下文
       └─ lcm_expand → 子 Agent 展开 → 可回看原始 detail

OpenCode + memsearch:
  搜索索引 → 渐进展开 → 可回看
```

### 5.3 跨 Session 渐进式披露对比

```
Claude Memory:
  Session A → CLAUDE.md + MEMORY.md → 编译后截断 → Session B
                                                         │
               ├─ CLAUDE.md (用户主动写入) → ✅ 保留
               ├─ MEMORY.md 前 200 行 → ✅ 保留
               └─ MEMORY.md 超出 200 行 → ❌ 丢失

LCM:
  Session A → SQLite → DAG → Promote (筛选) → Session B
                                                   │
               ├─ Promoted 长期记忆 → ✅ 保留
               ├─ 其余 DAG 节点 → 在 SQLite 中 → ✅ 可按需恢复
               └─ 原始消息 → SQLite 永久 → ✅ 可按需恢复

OpenCode:
  memsearch: 通过 system.transform 注入 → Session B 冷启动有记忆
  lodmem: LOD-1 → 每轮注入 → 跨 session 取决于配置
  OpenCode 核心: ❌ 默认无跨 session 记忆
```

### 5.4 KV Cache 复用影响对比

| 策略 | KV Cache 命中率 | 原因 |
|------|:--------------:|------|
| **Claude Memory** | 低 | 每次 session 文件可能变化 + 编译后全量重置 |
| **LCM** | 中 | session 内 DAG 摘要不变 → 可命中；跨 session 不可命中 |
| **lodmem** | **高** | 明确的 stable directive 设计，byte-identical system prompt 每轮命中 |
| **memsearch** | 中 | system.transform 注入内容每 session 不同 |
| **OpenCode 原生** | 高但无记忆 | session 间不复用，但 session 内上下文稳定 |

### 5.5 安全风险对比

| 风险 | Claude Memory | LCM | OpenCode 插件 |
|------|:------------:|:----:|:------------:|
| **跨 session 注入** (MINJA) | ⚠️ MEMORY.md 可被恶意写入 | ⚠️ SQLite 可被篡改 | ⚠️ 取决于插件存储 |
| **信息过度披露** | ⚠️ 用户写入的 CLAUDE.md 无自动审核 | ⚠️ 子 Agent 展开不受限 | ⚠️ 取决于插件实现 |
| **截断后信息消失** | ❌ MEMORY.md 截断后丢失 | ✅ 原始消息永存在 SQLite | 取决于插件 |
| **跨用户/跨租户泄露** | ⚠️ 单一文件系统 | ⚠️ 单一 SQLite | 无内置隔离 |

---

## 6. 跨系统攻击面：MINJA 攻击

> 来源：arXiv:2503.03704 (Dong et al., NeurIPS 2025)

MINJA 攻击证明了跨 session 记忆系统存在 **实际的攻击面**：

```
攻击流程:
  Session A (攻击者)
    ├─ 注入含恶意指令的内容
    ├─ 内容进入长期记忆（任何系统）
    └─ 结束 session

  Session B (受害者，同一环境)
    ├─ 启动时从长期记忆恢复上下文
    ├─ 被恢复的记忆中包含恶意指令 ← 渐进式披露的副作用
    └─ Agent 行为被来自 Session A 的内容影响

  攻击成功率:
    ├─ 注入成功率: >95%
    ├─ 攻击成功率: ~70% (跨多种模型)
    └─ 无需直接访问记忆存储
```

**对三个系统的含义**：

| 系统 | 受影响程度 | 防护措施 |
|------|:--------:|---------|
| **Claude Memory** | ⚠️ 中 | MEMORY.md 为 Claude 自写，用户可审核；但恶意用户可写 CLAUDE.md |
| **LCM** | ⚠️ 中 | Promote 过程有筛选；但 SQLite 中的原始消息可能被污染 |
| **OpenCode 生态** | ⚠️ 取决于插件 | memsearch/lodmem 无内置防护 |

后续防御论文（CAMS、MemAudit、A-MemGuard）显示，在预存在记忆检测措施的情况下攻击成功率可降至 0–6.67%。

---

## 7. 开放问题

1. **三个系统的组合行为**：当 LCM 和 Claude Memory 同时启用时，两者会如何交互？目前无研究覆盖

2. **量化 KV Cache 比较**：lodmem 声称其 stable directive 策略能实现完全 KV cache 命中，但无独立评测验证；LCM 的 DAG 重建成本也未被量化

3. **MINJA 防护差异**：三个系统各自对跨 session 注入的具体防护能力尚未被系统对比

4. **渐进式披露的"最优解"是否存在**：Claude Memory 的简洁性、LCM 的无损精确性、lodmem 的 cache 感知设计，三者各有所长——但尚无统一框架来衡量"最好的渐进式披露"是什么样的

---

## 8. 参考文献

| # | 文献 | 来源 | 时间 | 覆盖 |
|:---:|------|------|:---:|:----:|
| [1] | **Lossless Context Manager** | arXiv:2605.04050 | 2026.02 | LCM 核心 DAG 算法 |
| [2] | **lossless-claw** | GitHub (sliding-dingo/lossless-claw) | 2025–2026 | LCM 开源实现 |
| [3] | **@donadiosolutions/lcm** | npm | 2026 | LCM 跨 session Promote |
| [4] | **Claude Code Memory 文档** | code.claude.com/docs | 2026 | Claude Memory 官方 |
| [5] | **Claude Code Context Window** | code.claude.com/docs/context-window | 2026 | 编译存活性 |
| [6] | **Claude Code Hooks** | code.claude.com/docs/hooks | 2026 | Hook 生命周期 |
| [7] | **memsearch for OpenCode** | zilliztech.github.io/memsearch | 2025–2026 | OpenCode 三层召回 |
| [8] | **lodmem** | GitHub (agenteractai/lodmem) | 2025–2026 | OpenCode LOD+cache 设计 |
| [9] | **MINJA: Multi-Turn Injection** | arXiv:2503.03704 (NeurIPS 2025) | 2025.03 | 跨 session 注入攻击 |
| [10] | **Claude Code Memory Deep Dive** | Sfeir Institute | 2026 | Claude Memory 详细分析 |
| [11] | **Vectorize: Claude Code Memory** | vectorize.io | 2026 | Claude Memory 第三方分析 |
| [12] | **Claude-Mem: MCP Memory** | GitHub (thedotmack/claude-mem) | 2026 | 三层 MCP 工作流 |

---

*报告整理于 2026-06-29，基于 21 个来源、99 条 claim、3 轮 adversarial 验证后确认的 17 条结论*
