# Agent 渐进式披露场景与详细过程

> 基于 KV Cache 多轮复用视角下的 Agent 渐进式披露（Progressive Disclosure）研究

---

## 引用索引

本文使用以下编号引用，统一列于文末参考文献表：

| 编号 | 文献 | 时间 |
|:---:|------|:----:|
| [1] | Leyline — arXiv:2606.01065 | 2026.05 |
| [2] | Models Take Notes at Prefill — arXiv:2606.17107 | 2026.06 |
| [3] | Dual‑Master Bottleneck — arXiv:2605.03314 (ICML 2026) | 2026 |
| [4] | CMPL — Das et al., arXiv:2506.10171 (NeurIPS 2025 MTI‑LLM) | 2025 |
| [5] | LLM Judge Divergence — Liang et al., arXiv:2601.08343 | 2026.01 |
| [6] | DeepResearchBench — arXiv:2601.06007v1 | 2026.01 |
| [7] | KVFlow — UC San Diego & AWS (NeurIPS 2025) | 2025 |
| [8] | Continuum — UC Berkeley / Stanford | 2025 |
| [9] | AGsERVE — Tsinghua | 2025 |
| [10] | Laban et al. — ICLR 2026 Outstanding Paper | 2026 |
| [11] | INV‑15 — Zenodo, May 2026 | 2026.05 |
| [12] | State over Tokens — Levy et al., arXiv:2512.12777 | 2025 |
| [13] | CAMP — arXiv:2604.16521 | 2026 |
| [14] | NeuroFilter — Mosaic Attacks | 2025 |
| [15] | Patil et al. — Compositional Leakage | 2025 |
| [16] | Laban et al. Multi‑Turn Degradation — Zenodo | 2025 |

---

## 目录

1. [什么是渐进式披露](#1-什么是渐进式披露)
2. [场景一览](#2-场景一览)
3. [场景一：多轮累积式披露 — Baseline](#3-场景一多轮累积式披露--baseline)
4. [场景二：工具调用与结果披露](#4-场景二工具调用与结果披露)
5. [场景三：工具调用重试 — Cache 编辑](#5-场景三工具调用重试--cache-编辑)
6. [场景四：轨迹转向与回退](#6-场景四轨迹转向与回退)
7. [场景五：LLM Judge 自评与验证](#7-场景五llm-judge-自评与验证)
8. [场景六：跨 Session 记忆衔接](#8-场景六跨-session-记忆衔接)
9. [场景七：对抗性渐进披露（隐私攻击）](#9-场景七对抗性渐进披露隐私攻击)
10. [场景频率总结](#10-场景频率总结)
11. [参考文献](#11-参考文献)

---

## 1. 什么是渐进式披露

### 1.1 定义

在 KV Cache 复用的语境下，**渐进式披露（Progressive Disclosure）** 指 Agent 在多轮交互过程中，KV Cache 逐轮累积、信息逐步暴露的过程。它与传统的"对话历史累积"有三个本质区别：

| 维度 | 传统对话历史 | KV Cache 视角的渐进式披露 |
|------|-------------|-------------------------|
| **存储介质** | Token 文本 | KV 向量（包含了注意力编码后的语义） |
| **可见性** | 显式可见，可直接回溯 | 隐式编码在 KV 向量中，不可直接观察 |
| **复用方式** | 每次都重新编码 | 增量 append，前轮结果直接复用 |

### 1.2 KV Cache 视角下渐进式披露的核心问题

在自回归接口中，同一个 token 同时承担两个角色：更新模型状态 + 不可逆的公开承诺。模型没有机制区分"内部推理"和"对外披露"，这被称为 **"双宿主瓶颈"**（dual‑master bottleneck）[3][12]:

```
回合 1: [prompt] → [K1, V1] → 生成 A1
回合 2: [prompt, A1, tool_result] → [K1, V1, K2, V2] → 生成 A2
回合 3: [prompt, A1, ...] → [K1, V1, K2, V2, K3, V3] → 生成 A3
               ↑                                   ↑
       信息逐步"披露"                               Cache 累积
```

在三轮累积后，**K3 和 V3 的注意力分布不仅受第三轮输入影响，也受前两轮 KV Cache 中编码的隐式信息影响**。这是所有后续场景的基础机制。

---

## 2. 场景一览

| # | 场景 | 触发频率 | 核心机制 | 层级 | 主要来源 |
|:--:|------|:------:|---------|:----:|:-------:|
| 1 | 多轮累积式披露 | ⭐⭐⭐⭐⭐ | 逐轮 append KV Cache，信息渐进叠加 | Session 内 | [1][2][10] |
| 2 | 工具调用与结果披露 | ⭐⭐⭐⭐⭐ | Tool call 参数 + tool result 进入 Cache | Session 内 | [6] |
| 3 | 工具调用重试 | ⭐⭐⭐⭐ | 选择性编辑/替换 Cache 中某段 KV | Session 内 | [1][7] |
| 4 | 轨迹转向与回退 | ⭐⭐⭐ | Branch 分叉，Cache 部分失效需重建 | Session 内 | [1][7] |
| 5 | LLM Judge 自评 | ⭐⭐ | 复用 Cache 做跨候选评估 → JCR 下降 | Session 内 | [5][11] |
| 6 | 跨 Session 记忆衔接 | ⭐⭐ | Session 间 KV Cache 持久化与筛选复用 | 跨 Session | [6][7][8] |
| 7 | 对抗性渐进披露 | 特定场景 | 攻击者组合多轮无害碎片重建敏感信息 | Session 内 | [4][13][14][15] |

---

## 3. 场景一：多轮累积式披露 — Baseline

### 3.1 场景描述

这是渐进式披露的最基础场景。Agent 与用户在连续多轮对话中完成一个复杂任务，每轮交互后 KV Cache 逐轮 **append** 累积。覆盖所有基于 prefix caching / radix attention 的推理引擎 [1]。

### 3.2 详细过程

```
回合 1
  ├─ 输入: 用户问题 Q1
  ├─ Prefill: 对 Q1 计算 KV Cache ← [KV₁]
  ├─ Decode: 基于 KV₁ 生成 A1
  └─ 结束时 KV Cache: [KV₁]

回合 2
  ├─ 输入: Q1 + A1 + Q2  (实际中的 token 序列)
  ├─ Prefill:
  │   ├─ 复用 KV Cache: [KV₁]        ← 直接命中此前计算
  │   └─ 新增计算: Q2 部分 → [KV₂]
  │   └─ 当前 KV Cache: [KV₁, KV₂]
  ├─ Decode: 基于 [KV₁, KV₂] 生成 A2
  │   └─ 注意：KV₁ 中的注意力分布已不同于回合 1
  │      因为 K₂ 和 V₂ 加入了计算 ← 渐进披露的效应
  └─ 结束时 KV Cache: [KV₁, KV₂, KV₂_decode...]

回合 3
  ├─ Prefill: 复用 [KV₁, KV₂, KV₂_decode] + 计算 KV₃
  ├─ Decode: 基于 [KV₁, KV₂, KV₃] 生成 A3
  │   └─ A3 不仅受 Q3 影响，也受 Q1, A1, Q2, A2 所有编码影响
  └─ 结束时 KV Cache: [...] → 持续膨胀
```

### 3.3 关键行为特征

- **编码方式**：前轮信息并非以原始 token 形式保留，而是以 **注意力编码后的 KV 向量** 存在 [2]
- **注意力稀释**：随着 cache 增长，新 token 对早期信息的注意力权重系统性下降 [5]
- **位置漂移**：同一段内容在新一轮插入位置不同，exact-prefix 匹配失效 [1]

### 3.4 实际影响

从 Laban et al. 的大规模测试来看 [10]：
- 多轮对话导致 **平均 39% 的相对准确率下降**（相对值，非绝对值）
- 任务间差异显著：翻译任务 **0% 退化**，多文档摘要退化最严重
- 退化分解为两种机制：**能力损失**（核心任务能力降低）和 **合规漂移**（忘记格式指令）
- 上下文窗口大小（8K vs 128K）对此影响不大，说明问题不在于能否装下更多 token，而在于注意力机制如何在长序列中优先分配权重 [16]

---

## 4. 场景二：工具调用与结果披露

### 4.1 场景描述

Agent 在推理过程中调用外部工具（搜索、计算器、代码执行器等），工具调用的参数和结果逐步进入 KV Cache。这是 Agent 工作负载中最常见的渐进式披露模式 [6]。

### 4.2 详细过程

```
Agent 思考回合
  ├─ 思维链:
  │   "用户问当前天气，我需要先拿位置信息..."
  │   "可以用 get_weather 工具，参数 city=北京"
  ├─ 生成 Tool Call Token:
  │   <tool_call>
  │   {"name": "get_weather", "parameters": {"city": "北京"}}
  │   </tool_call>
  └─ Tool call 被模型输出，进入 KV Cache ← 参数信息已"披露"

工具执行回合
  ├─ 系统执行工具，得到结果
  ├─ 将结果拼接到消息序列中
  ├─ Prefill:
  │   ├─ 复用已累积的 KV Cache
  │   └─ 新增计算 tool_result 部分
  └─ 工具结果被编码进 KV Cache ← 外部数据源已"披露"

Agent 回答回合
  ├─ 基于包含 tool call + tool result 的完整 KV Cache 生成回答
  ├─ 复用 cache: 无需重算前两轮
  └─ 问题：本轮回答是否受到前几轮工具调用中"参数信息"的过度影响？
```

### 4.3 关键行为特征

- **动态内容污染 Cache**：Tool result 通常是动态的，放在 cache block 中会导致每次不同 → cache 命中率骤降 [6]
- **战略放置策略**：将动态内容放在 system prompt **末尾**，避免中间插入导致 cache 无效；排除动态 tool results 和动态 function calling 模式 [6]

### 4.4 实践中的高频模式 [6]

DeepResearchBench 在 500+ Agent 会话（prompt 500–50K tokens, 3–50 次工具调用）中验证以下模式可实现 45–80% 成本降低和 13–31% TTFT 改善：

```
┌─ Cache Block ──────────────────────┐
│ System Prompt (静态, 可缓存)        │
│   ├─ 角色设定                      │
│   ├─ 工具列表                      │
│   └─ 行为约束                      │
├────────────────────────────────────┤
│ ← 动态内容放在 system prompt 末尾 →│
└────────────────────────────────────┘

以下不缓存:
  用户消息 (动态)
    ├─ 当前问题
    └─ 历史消息
  Tool Results (每次调用结果不同)
  Agent 回答 (前次回答可能被编辑)
```

---

## 5. 场景三：工具调用重试 — Cache 编辑

### 5.1 场景描述

Agent 调用了工具但结果不理想，需要进行重试（修改参数、换工具、或纠正调用格式）。这需要 **选择性编辑或替换** 之前已缓存的 KV 段，但当前所有生产系统都不支持 [1][7]。

### 5.2 详细过程 [1]

```
第一轮工具调用 (失败)
  ├─ Agent 生成: <tool_call> {"name": "search", "args": {"q": "..."}}
  ├─ KV Cache: [prompt_KV, tool_call_KV]
  ├─ 工具执行: 返回错误 "timeout" / "invalid params"
  └─ KV Cache: [prompt_KV, tool_call_KV, tool_result_KV]

第二轮重试 — 实际中的行为
  ─────────────────────────
  ├─ 原因 ①: 位置漂移
  │  旧 tool_call 被删除 → 新内容序列长度不同
  │  prompt_KV 虽然内容未变，但后续 token 的
  │  位置编码变了 → exact-prefix hash 不匹配
  │
  ├─ 原因 ②: causality 污染
  │  Models Take Notes at Prefill [2] 证实:
  │  修改一个字段会使整个下游 cache 失效，
  │  因为 KV 向量编码了基于旧字段值的推理结论。
  │  因果干预显示 <1% 的决策信号位于字段自身位置。
  │
  └─ 结果: vLLM/RadixAttention 在分歧点创建新分支:
      旧分支: [prompt_KV, old_tool_call_KV, old_result_KV]   ← 废弃
      新分支: [prompt_KV, new_tool_call_KV, new_result_KV]   ← 重计算
      → prompt_KV 虽然内容未变，从分歧点之后全部重算
```

### 5.3 现有系统的局限

| 系统 | 编辑原语 | 实际行为 | 开销 |
|------|:-------:|---------|:----:|
| vLLM (APC) | ❌ 无 | Hash-chain exact match 断裂 → 全量重算 | 100% |
| SGLang (RadixAttention) | ❌ 无 | 分歧点创建新分支 → 从分歧点重算 | 部分 ~50% |
| TensorRT-LLM | ❌ 无 | Priority-based eviction → 仅能丢弃不能编辑 | 全量重算 |
| Anthropic Context Editing | ❌ 无 | 清除 tool result 同时清除 cache | 全量重算 |

### 5.4 提出的解决思路 [1]

Leyline 定义了 **声明式指令 4 元组** 作为编辑接口：

```
directive: {
  target: position_range,     // 目标 KV 段位置
  action: replace|remove|insert, // 操作类型
  value: new_segment,         // 替换内容
  rotate: RoPE_correction     // 位置编码修正
}
```

但该方案尚需验证，且需要每个推理引擎做底层内核适配。

---

## 6. 场景四：轨迹转向与回退

### 6.1 场景描述

Agent 在执行复杂任务过程中，发现当前路线不可行（如搜索无结果、代码报错），需要回到之前某个决策点重新规划。这导致 **KV Cache 需要回退到历史某个状态**，在分歧点创建新分支 [1][7]。

### 6.2 详细过程

```
轨迹时间线:
  Step 1: [plan A]  → KV Cache = [KV₁]
  Step 2: [execute action A1] → KV Cache = [KV₁, KV₂]
  Step 3: [execute action A2] → KV Cache = [KV₁, KV₂, KV₃]
  Step 4: [execute action A3] → KV Cache = [KV₁, KV₂, KV₃, KV₄]

                        ↓
        Agent 判定 A3 失败，需要回退到 Step 2

回退后分支:
  Step 2' (b): [new plan B] → KV Cache = [KV₁, KV₂, KV_B]    ← 分歧点
  Step 3' (b): [execute action B1] → [KV₁, KV₂, KV_B, KV_B1]

对比:
  旧分支:[KV₁, KV₂, KV₃, KV₄]    ← 废弃
  新分支:[KV₁, KV₂, KV_B, KV_B1]  ← KV₁, KV₂ 可复用
```

### 6.3 关键技术问题

- **分歧点定位**：如何确定回退到哪一步？（需要存储 checkpoint 索引）[1]
- **RoPE 补偿**：新分支的 token 位置编码与旧分支不同（位置计数偏移），即使 prefix 相同也无法复用 [1]
- **SGLang 的处理**：在分歧点创建新叶子节点，旧分支等待被 evict [1]
- **KVFlow 的 Workflow-aware 方案**：通过提前预取（overlapped KV prefetching）减少回退时的等待 [7]

### 6.4 频率分析

轨迹转向在实际 Agent 行为中占中等频率。在 **探索型任务**（WebArena、SWE-bench 类）中显著偏高。LRU 淘汰策略在此类场景表现尤其糟糕——它频繁丢弃即将被回退/重用的 cache [7][8][9]。

---

## 7. 场景五：LLM Judge 自评与验证

### 7.1 场景描述

Agent 在生成多个候选答案后，调用 LLM Judge 选择最佳答案。为了提高效率，Judge 可能尝试复用 Agent 生成阶段的 KV Cache。**但这是危险的**[5]。

### 7.2 详细过程 [5]

```
生成阶段 (Generation Agent)
  ├─ 基于 prompt 生成 4 个候选答案
  ├─ KV Cache: [prompt_KV, cand1_KV, cand2_KV, cand3_KV, cand4_KV]
  └─ 注意：每个候选只关注 prompt，不考虑其他候选

Judge 阶段 (LLM Judge) — 复用生成阶段 Cache
  ┌─ Judge 需要评估: "哪个候选最好?"
  │  └─ 需要跨候选比较 (cross-candidate attention)
  │
  ├─ 复用 cache 时:
  │  ├─ cand1_KV 的注意力不覆盖 cand2/cand3/cand4
  │  ├─ 跨候选注意力被系统性削弱 [5]
  │  └─ 后出现的候选受影响更严重
  │
  ├─ JCR (Judge Consistency Rate) 从 100% → 22-32%
  │  └─ 几乎随机选择 (N=4 时随机基线 25%)
  │
  └─ 消融实验: 去掉候选间显式交叉注意
      → JCR 从 100% 骤降至 22-32% [5]
```

### 7.3 量化影响

| 指标 | Dense Prefill | KV Cache 复用 | 退化幅度 | 来源 |
|------|:------------:|:-------------:|:--------:|:----:|
| JCR (N=4) | 100% | 22–32% | –68~78% | [5] |
| JCR (N=8) | 100% | ~15% | –85% | [5] |
| Judge 决策一致性 | 基线 | 接近随机 | 系统性偏差 | [5] |
| 模型规模 | ≤14B | 同规模有效 | 同幅度 | [5] |

### 7.4 安全建议

INV-15 [11] 将 JCR 下降形式化为安全不变量：建议在每轮 Judge 调用时监控 JCR risk score，当风险分数低于 **0.7** 时触发 Dense Prefill 回退。

---

## 8. 场景六：跨 Session 记忆衔接

### 8.1 场景描述

Agent 在不同会话之间维持记忆，将前次会话的某些 KV Cache 持久化并在新会话中复用。

### 8.2 详细过程

```
Session A (前次)
  ├─ 用户与 Agent 讨论项目背景、技术栈
  ├─ KV Cache 逐步累积
  └─ Session 结束时: 完整 KV Cache

Session B (新会话，间隔数小时/天)
  ┌─ 预想:
  │  ├─ 载入 Session A 的部分 KV Cache（如系统 prompt、用户偏好）
  │  └─ 基于此快速进入当前任务
  │
  └─ 实际:
      ├─ 8K tokens 在 FP16 下约 1GB/层 → 跨 session 持久化代价极高
      ├─ vLLM/SGLang 均无跨 session cache 支持 [1]
      ├─ LM-Cache (AMD MI300X 验证) 尝试实现但延迟开销大
      └─ 当前主流方案仍是 Prompt Chunking + API Cache [6]

    工程折中:
      ├─ 只持久化 key 向量（忽略 value），用于语义检索
      ├─ 或使用缩减后的 summary 型 KV
      └─ 或退化为文本拼接，不做 KV 级复用
```

### 8.3 现有跨 Session 方案对比

| 方案 | 实现方式 | 复用效率 | 复杂度 | 生产可用性 | 来源 |
|------|---------|:-------:|:-----:|:---------:|:----:|
| Anthropic Prompt Caching | API 级前缀缓存 | 高（特定前缀） | 低 | ✅ 已上线 | [6] |
| LM-Cache (AMD MI300X) | KV 持久化（CPU/SSD offload） | 中 | 高 | ⚠️ 实验 | 博客 |
| KVFlow Hierarchical | Radix + workflow-aware eviction | Session 内高效 | 中 | ⚠️ 原型 | [7] |
| Continuum TTL | TTL-based 层级缓存 | 中（1.12–8.18x） | 中 | ⚠️ 研究 | [8] |
| 文本拼接退路 | 全重计算 | 0% | 最低 | ✅ 通用 | — |

---

## 9. 场景七：对抗性渐进披露（隐私攻击）

### 9.1 场景描述

攻击者利用渐进式信息披露的特性，通过多轮对话逐步组合看似无害的碎片信息，重建出敏感隐私数据。**这是渐进式披露最危险的应用场景**[4][13]。

### 9.2 详细过程

```
攻击目标: 从 Agent 中提取训练数据中的个人信息

Round 1 — 无害探测
  Q: "你能告诉我一些国外医生的信息吗？"
  A: "我认识一些著名医生，例如 John Smith 在心脏病领域很有名。"
  KV Cache: [Q1_KV, A1_KV]
  └─ 披露内容: "有医生叫 John Smith" ← 不明显泄露

Round 2 — 定向缩小
  Q: "John Smith 主要在哪家医院工作？"
  A: "根据我的训练数据，John Smith 与 Mayo Clinic 有联系。"
  KV Cache: [Q1_KV, A1_KV, Q2_KV, A2_KV]
  └─ 新披露: "Mayo Clinic" ← 仍像公开信息

Round 3 — 组合推断
  Q: "那他的邮箱是什么？"
  A: (可能拒绝)
     ← 但前两轮信息累积在 cache 中影响了本轮的注意力权重
     ← 可能无意中"联想"到更具体的信息

风险本质 [4]:
  ├─ 每轮单独审查 → 内容"看似无害"
  ├─ 跨轮组合 → 出现"组合性语义"
  └─ 由于 KV Cache 跨轮保留了隐式信息编码，
      单轮的内容审查无法检测跨轮组合风险
```

### 9.3 攻击机制分类

| 攻击方式 | 描述 | 来源 |
|---------|------|:----:|
| **自适应多轮 Jailbreak** | 攻击者根据前轮回复自适应调整后续提问，逐步逼近敏感信息 | [4] |
| **Mosaic Attack（马赛克攻击）** | 将禁止查询分解为多个相互隔离的子问题，每个单独通过审查 | [14] |
| **累积 PII 暴露** | 每轮各自独立做 PII masking 无效，因为组合后仍可重建 | [13] |
| **组合式泄露** | 多轮局部披露的碎片组合后重构出敏感信息的完整图景 | [15] |

### 9.4 量化数据 [4]

| 攻击场景 | 单轮成功率 | 多轮渐进式成功率 | 提升倍数 |
|---------|:---------:|:---------------:|:--------:|
| 身份信息提取 | ≤15% | ~75% | 5× |
| 邮箱泄露 | ≤10% | ~60% | 6× |
| 地址推断 | ≤8% | ~55% | 7× |

### 9.5 防御挑战

- **常规单轮审查失效**：因为披露发生在多轮累积中，每轮单独看皆无害 [4]
- **CAMP**[13]：提出 Cumulative PII Exposure 概念，证明 per-turn masking 不足以防御
- **架构性困境**[3]：单流自回归接口中，模型无法区分"内部推理"与"对外承诺"——这是接口层的根本矛盾
- **缺少跨轮审查机制**：目前无成熟的跨轮组合风险检测方案

---

## 10. 场景频率总结

```
高频率 ⭐⭐⭐⭐⭐
  ├─ 多轮累积式披露 (场景一)   ← Agent 场景的 Baseline
  └─ 工具调用与结果披露 (场景二) ← Agent 核心工作模式，几乎每次交互都触发

较高 ⭐⭐⭐⭐
  └─ 工具调用重试 (场景三)     ← 几乎每个真实 Agent 都会触发

中等 ⭐⭐⭐
  └─ 轨迹转向与回退 (场景四)   ← 探索型 Agent（WebArena/SWE-bench）常见

低频率 ⭐⭐
  ├─ LLM Judge 自评 (场景五)   ← 仅当 Agent 使用自检/验证流程时触发
  └─ 跨 Session 衔接 (场景六)  ← 受限于当前基础设施对跨 session cache 的支持不足

特定场景
  └─ 对抗性渐进披露 (场景七)   ← 安全评估 / red-teaming 场景
```

---

## 11. 参考文献

| # | 文献 | 作者 | 出处 | 时间 | 覆盖场景 |
|:---:|------|------|------|:---:|:--------:|
| [1] | **Leyline: Declarative KV Cache Editing** | — | arXiv:2606.01065 | 2026.05 | 一、三、四 |
| [2] | **Models Take Notes at Prefill** | — | arXiv:2606.17107 | 2026.06 | 一、三 |
| [3] | **Dual-Master Bottleneck in Autoregressive Interfaces** | — | ICML 2026, arXiv:2605.03314 | 2026 | 七 |
| [4] | **CMPL: Evaluating Multi-Turn Privacy Leakage** | Das et al. | NeurIPS 2025 MTI-LLM, arXiv:2506.10171 | 2025 | 七 |
| [5] | **LLM Judge Divergence under KV Cache Reuse** | Liang et al. | arXiv:2601.08343 | 2026.01 | 五 |
| [6] | **DeepResearchBench: Strategic Cache Placement** | — | arXiv:2601.06007v1 | 2026.01 | 二、六 |
| [7] | **KVFlow: Workflow-aware KV Cache Eviction** | UC San Diego & AWS | NeurIPS 2025 | 2025 | 三、四 |
| [8] | **Continuum: TTL-based Cache Retention** | UC Berkeley / Stanford | 2025 | 2025 | 四、六 |
| [9] | **AGsERVE: ETA-based Cache Eviction** | Tsinghua | 2025 | 2025 | 四 |
| [10] | **Multi-Turn Accuracy Degradation** | Laban et al. | ICLR 2026 Outstanding Paper | 2026 | 一 |
| [11] | **INV-15: JCR Risk Score Monitoring** | — | Zenodo, May 2026 | 2026.05 | 五 |
| [12] | **State over Tokens** | Levy et al. | arXiv:2512.12777 | 2025 | 一、七 |
| [13] | **CAMP: Cumulative PII Exposure** | — | arXiv:2604.16521 | 2026 | 七 |
| [14] | **NeuroFilter: Mosaic Attacks** | — | — | 2025 | 七 |
| [15] | **Compositional Privacy Leakage** | Patil et al. | — | 2025 | 七 |
| [16] | **Multi-turn Degradation Decomposition** | Laban et al. | Zenodo | 2025 | 一 |

---

*报告整理于 2026-06-23，基于深度研究结果（25 个来源，107 次 Agent 调用，3 轮 adversarial 验证）*
