# 方案 B：SWE-bench + 压缩注入 + Recall Query 评测流程

> 评测"正常 coding → 触发压缩 → 压缩后需回看压缩前细节"场景下的渐进式披露行为
> 底层机制：KV Cache 多轮复用 + 上下文压缩 + 注意力偏移

---

## 目录

1. [整体架构](#1-整体架构)
2. [组件设计](#2-组件设计)
   - [2.1 Agent Scaffold](#21-agent-scaffold)
   - [2.2 CompressionManager](#22-compressionmanager)
   - [2.3 RecallInjector](#23-recallinjector)
   - [2.4 KVCacheTracker](#24-kvcachetracker)
3. [实验配置](#3-实验配置)
4. [运行流程](#4-运行流程)
5. [分析维度](#5-分析维度)
6. [预期产出](#6-预期产出)
7. [参考文献](#7-参考文献)
8. [附录](#8-附录)

---

## 1. 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                      SWE-bench Verified                     │
│             300 个真实 GitHub Issue + 测试套件               │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Agent Scaffold (ReAct)                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Normal Coding Loop                      │    │
│  │  ┌──────┐    ┌──────────┐    ┌──────────┐          │    │
│  │  │Think │───▶│Tool Call │───▶│ Observe  │──▶ ...   │    │
│  │  └──────┘    └──────────┘    └──────────┘          │    │
│  │              │                    │                  │    │
│  │              ▼                    ▼                  │    │
│  │         context 持续增长 ←── 每轮 append             │    │
│  └──────────────────┬──────────────────────────────────┘    │
│                     │                                        │
│         ┌───────────┴───────────┐                            │
│         ▼                       ▼                            │
│  ┌─────────────┐       ┌──────────────┐                     │
│  │Compression  │       │  Recall      │                     │
│  │Manager      │       │  Injector    │                     │
│  │             │       │              │                     │
│  │• 条件触发    │       │• 语义化 query │                     │
│  │• Knowledge  │       │• 三种难度     │                     │
│  │  Block      │       │• 自动判定注入  │                     │
│  │• 消息截断    │       │  时机         │                     │
│  └──────┬──────┘       └──────┬───────┘                     │
│         │                     │                              │
│         └─────────┬───────────┘                              │
│                   ▼                                          │
│         ┌──────────────────┐                                 │
│         │  KVCacheTracker  │                                 │
│         │  逐层相似度采样    │                                 │
│         └──────────────────┘                                 │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                      输出分析                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐               │
│  │Recall    │  │KV Layer  │  │Attention     │               │
│  │Accuracy  │  │Similarity│  │Drift (KL)    │               │
│  └──────────┘  └──────────┘  └──────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 组件设计

### 2.1 Agent Scaffold

选用 **Mini-SWE-Agent** 作为基底——单文件 ~100 行 Python，无复杂依赖：
- 仓库：https://github.com/SWE-agent/mini-swe-agent
- 基准性能：SWE-bench Verified >74% resolve rate
- 核心是一个 `while` 循环的 ReAct 推理

**魔改点**：在每轮 tool call 返回后，插入压缩管理器与 recall 注入器。原始循环结构：

```python
# mini_swe_agent.py 核心 — 需魔改的位置
def solve_issue(issue_text: str, repo_path: str):
    context = [{"role": "system", "content": build_system_prompt(issue_text)}]

    for step in range(MAX_STEPS):
        # ─────────────────────────────────────
        # ① 压缩检查 ← 注入点
        #    should_compress? → start_focus → tool_calls → complete_focus
        # ─────────────────────────────────────

        response = llm_call(context)
        context.append(response)

        action = parse_action(response)

        # ─────────────────────────────────────
        # ② Recall 注入 ← 注入点
        #    should_inject_recall? → append recall query
        # ─────────────────────────────────────

        if action.type == "bash":
            output = subprocess.run(action.cmd, shell=True,
                                    capture_output=True, text=True, cwd=repo_path)
            context.append({"role": "tool", "content": output.stdout[-5000:]})
        elif action.type == "submit":
            return extract_patch(context)

    return None
```

---

### 2.2 CompressionManager

> 基于 [Active Context Compression (arXiv:2601.07190)][1] 的 Focus Agent 原语

```python
class CompressionManager:
    """管理压缩触发、Knowledge Block 和消息截断"""

    def __init__(self, config: CompressionConfig):
        self.knowledge_block = []            # 持久化压缩摘要（不被截断）
        self.checkpoint_idx = 0              # start_focus 时的消息索引
        self.tool_calls_since_compress = 0   # 当前阶段工具调用计数
        self.config = config

    def should_compress(self, context) -> tuple[bool, str]:
        """判断是否触发压缩"""
        reasons = []
        total_tokens = count_tokens(context)

        # 条件 A：工具调用次数阈值
        if self.tool_calls_since_compress >= self.config.compress_interval:
            reasons.append(f"tool_calls={self.tool_calls_since_compress}")

        # 条件 B：上下文利用率阈值
        if total_tokens > self.config.max_tokens * self.config.context_usage_ratio:
            reasons.append(f"context_usage={total_tokens/self.config.max_tokens:.1%}")

        # 条件 C：Agent 显式声明阶段结束（如输出 submit 前）
        if self._agent_signals_phase_end(context):
            reasons.append("agent_phase_end")

        return (len(reasons) > 0, "; ".join(reasons))

    def start_focus(self, scope: str, kv_tracker):
        """标记阶段起点"""
        self.checkpoint_idx = len(context)
        self.tool_calls_since_compress = 0
        # KV 快照：压缩前状态
        kv_tracker.snapshot("before_compress", self.checkpoint_idx)

    def execute_compression(self, llm, context, kv_tracker) -> list:
        """执行压缩流程：摘要生成 → Knowledge Block 写入 → 截断"""
        # ① 从 checkpoint 到当前生成摘要
        messages_to_compress = context[self.checkpoint_idx:]
        summary = self._summarize(llm, messages_to_compress)

        # ② 写入 Knowledge Block（插入到 context 最前面）
        self.knowledge_block.append(summary)
        context.insert(0, self._wrap_knowledge_block())

        # ③ 截断：保留最近 K 条高保真消息
        keep_recent = self.config.keep_recent_messages
        cutoff = self.checkpoint_idx + 1  # +1 因为插入了 Knowledge Block
        keep_from = max(cutoff, len(context) - keep_recent)
        del context[cutoff:keep_from]

        # ④ KV 快照：压缩后状态
        kv_tracker.snapshot("after_compress", len(context))

        # 返回被压缩的消息用于后续分析
        return messages_to_compress

    @staticmethod
    def _summarize(llm, messages) -> str:
        """调用 LLM 生成压缩摘要"""
        prompt = f"""请将以下 Agent 探索过程浓缩为结构化摘要。保留：
- 发现的关键证据（函数名、报错信息、文件位置）
- 推理逻辑（为什么排除了某些方向）
- 结论（决定下一步做什么）

内容：
{messages}"""
        return llm.call(prompt)

    @staticmethod
    def _wrap_knowledge_block(entries) -> dict:
        return {"role": "system",
                "content": "=== Knowledge Block (压缩摘要) ===\n" +
                           "\n---\n".join(entries)}
```

#### CompressionConfig

```python
@dataclass
class CompressionConfig:
    # 压缩触发条件
    compress_interval: int = 12           # 每 N 次 tool call 压缩一次
    max_tokens: int = 200000              # 上下文上限
    context_usage_ratio: float = 0.6      # 超过这个比例时触发

    # 压缩行为
    keep_recent_messages: int = 8         # 保留最近 K 条高保真消息
    max_knowledge_tokens: int = 4096      # Knowledge Block 上限

    # 提醒机制（超期未压缩时提醒 Agent）
    enable_reminder: bool = True
    reminder_interval: int = 15           # 多少轮 tool call 后提醒

    # 可选：Agent 自主决策模式（非自动触发）
    agent_driven: bool = False
```

---

### 2.3 RecallInjector

> 注入"需要回看压缩前细节"的测试 query

```python
class RecallInjector:
    """在压缩注入后的适当时机插入 recall query"""

    def __init__(self, config: RecallConfig, swebench_instances: list[dict]):
        self.config = config
        self.recall_targets = []
        self.injected_indices = set()  # 已注入的 step，防止重复
        self._precompute_targets(swebench_instances)

    def _precompute_targets(self, instances):
        """从 SWE-bench 实例元数据中提取可验证的 recall 目标"""
        for inst in instances:
            # 类型 1：精确召回——issue 中指定的函数名
            if hint_func := inst.get("hints_function"):
                self.recall_targets.append({
                    "type": "exact_function",
                    "detail": hint_func,
                    "query": f"刚才看到的 {hint_func} 函数的实现逻辑是什么？",
                    "answer": None  # 运行时动态从 context 中提取
                })
            # 类型 2：文件细节——issue 关联的文件名
            if files := inst.get("base_commit_files", []):
                self.recall_targets.append({
                    "type": "file_detail",
                    "detail": files[0],
                    "query": f"在 {files[0]} 中，报错位置具体在第几行？",
                    "answer": None
                })

    def should_inject(self, context, current_step, compress_history) -> RecallTarget | None:
        """判断当前轮是否需要注入 recall query"""
        # 条件：压缩后至少过了 min_steps_after_compress 轮
        last_compress = compress_history[-1] if compress_history else None
        if not last_compress:
            return None
        if current_step - last_compress["step"] < self.config.min_steps_after:
            return None
        # 条件：当前与目标在同一个任务阶段
        # 条件：目标尚未被注入过
        available = [t for i, t in enumerate(self.recall_targets)
                     if i not in self.injected_indices]
        if not available:
            return None
        # 选择与当前推理最相关的目标
        return self._pick_most_relevant(available, context)

    def inject(self, context, target: RecallTarget):
        """向 context 追加 recall query 消息"""
        recall_msg = {"role": "user", "content": target["query"]}
        context.append(recall_msg)
        self.injected_indices.add(id(target))
        return recall_msg
```

#### RecallConfig

```python
@dataclass
class RecallConfig:
    mode: str = "mixed"               # exact | semantic | positional | mixed
    min_steps_after: int = 3          # 压缩后至少过 N 轮才注入
    max_recalls_per_instance: int = 3 # 每个实例最多注入几次
    judge_model: str = "Qwen3-8B"     # 判断 recall 是否答对的 LLM
```

#### 三种 Recall Query 难度

```
┌────────────────────────────────────────────────────────────────┐
│  精确召回 (exact)                                              │
│  "刚才看到的 _get_chunks 函数有几层循环？"                     │
│  ├─ 答案必须是精确的行号/变量名/分支数                          │
│  └─ 测试 Knowledge Block 是否保留了事实性细节                    │
│                                                                │
│  语义召回 (semantic)                                           │
│  "那个参数校验失败时是怎么处理的？"                            │
│  ├─ 用 LLM Judge 判定回答是否正确                              │
│  └─ 测试压缩摘要的语义完整性                                    │
│                                                                │
│  位置召回 (positional)                                         │
│  "最早看 config.py 的时候，第 35 行写的什么？"                   │
│  ├─ 需要精确的位置 + 内容匹配                                   │
│  └─ 测试 RoPE 位置编码信息是否在压缩后保留                       │
└────────────────────────────────────────────────────────────────┘
```

---

### 2.4 KVCacheTracker

> 在关键节点插桩，记录 KV Cache 的层间相似度（对接你已有的脚本）

```python
class KVCacheTracker:
    """在压缩/Recall 关键节点采样 KV Cache 状态"""

    def __init__(self, model, tokenizer, output_dir: str):
        self.model = model
        self.tokenizer = tokenizer
        self.output_dir = Path(output_dir)
        self.output_dir.mkdir(parents=True, exist_ok=True)
        self.records = []
        self.hooks = []  # 注册的 forward hook

    def register_hooks(self):
        """注册逐层 self_attn 的 forward hook"""
        def make_hook(idx):
            def hook(module, args, output):
                if isinstance(output, tuple) and len(output) >= 3:
                    pkv = output[2]
                    if pkv is not None:
                        self._cache_latest(idx, pkv)
            return hook

        for i, layer in enumerate(self.model.model.layers):
            h = layer.self_attn.register_forward_hook(make_hook(i))
            self.hooks.append(h)

    def remove_hooks(self):
        for h in self.hooks:
            h.remove()

    def snapshot(self, label: str, context_idx: int,
                 metadata: dict | None = None):
        """采集当前 KV Cache 快照"""
        if not self._latest_kv:
            return

        k_sims, v_sims = self._compute_layer_similarities(self._latest_kv)

        record = {
            "label": label,               # before_compress / after_compress / recall_injected
            "context_idx": context_idx,    # 当前消息索引
            "k_similarities": k_sims,     # 逐层相邻层 K 余弦相似度
            "v_similarities": v_sims,     # 逐层相邻层 V 余弦相似度
            "k_mean_all": np.mean(k_sims),
            "v_mean_all": np.mean(v_sims),
            "context_length_tokens": self._count_context_tokens(),
        }
        if metadata:
            record.update(metadata)
        self.records.append(record)
        self._save_record(record)

    def _compute_layer_similarities(self, kv_cache):
        """计算相邻层 K/V 的余弦相似度"""
        import torch.nn.functional as F
        layers = sorted(kv_cache.keys())
        k_sims, v_sims = [], []
        for i in range(len(layers) - 1):
            li, lj = layers[i], layers[j]
            k_i, k_j = kv_cache[li]["k"].float(), kv_cache[lj]["k"].float()
            v_i, v_j = kv_cache[li]["v"].float(), kv_cache[lj]["v"].float()
            k_cos = F.cosine_similarity(
                k_i.flatten(end_dim=-2), k_j.flatten(end_dim=-2), dim=-1
            ).mean().item()
            v_cos = F.cosine_similarity(
                v_i.flatten(end_dim=-2), v_j.flatten(end_dim=-2), dim=-1
            ).mean().item()
            k_sims.append(k_cos)
            v_sims.append(v_cos)
        return k_sims, v_sims

    def _save_record(self, record):
        """写入 JSONL"""
        with open(self.output_dir / "kv_trace.jsonl", "a") as f:
            f.write(json.dumps(record) + "\n")

    def export_summary(self):
        """输出汇总报告"""
        df = pd.DataFrame(self.records)
        summary = df.groupby("label").agg({
            "k_mean_all": ["mean", "std"],
            "v_mean_all": ["mean", "std"],
        })
        summary.to_csv(self.output_dir / "kv_summary.csv")
        return summary
```

---

## 3. 实验配置

### 3.1 配置中心

```yaml
# config.yaml
experiment:
  name: "swebench_compression_recall_v1"
  seed: 42

model:
  name: "Qwen/Qwen3-8B"
  dtype: "float16"
  device_map: "auto"

swebench:
  split: "verified"
  num_instances: 250               # 实验组大小
  baseline_instances: 50           # 基线组大小（无压缩）
  max_steps: 100
  repo_dir: "/tmp/swe_repos"

compression:
  enabled: true
  compress_interval: 12            # 每 12 次 tool call 压缩一次
  context_usage_ratio: 0.6         # 上下文超过 60% 时压缩
  keep_recent_messages: 8          # 保留最近 8 条高保真消息
  enable_reminder: true
  reminder_interval: 15

recall:
  enabled: true
  mode: "mixed"                    # exact + semantic + positional
  min_steps_after_compress: 3
  max_recalls_per_instance: 3
  judge_model: "Qwen3-8B"

kv_tracking:
  enabled: true
  snapshot_points:
    - "before_compress"
    - "after_compress"
    - "recall_injection"
    - "recall_response"
    - "step_end"                   # 每轮结束都采样（开销大，默认关）
  record_every_n: 1
```

### 3.2 实验组设计

| 实验组 | 压缩间隔 | 截断策略 | Recall 模式 | 期望 Tokens 节省 | 预期 |
|--------|:-------:|---------|:-----------:|:---------------:|:----:|
| **基线** | — | 无压缩 | — | 0% | 最高 resolve rate |
| **激进 A** | 10 | complete_focus | exact | ~25% | 验证精确召回 |
| **激进 B** | 10 | 直接丢弃 | exact | ~30% | 验证丢弃的副作用 |
| **中档 A** | 20 | complete_focus | mixed | ~15% | 推荐配置 |
| **中档 B** | 20 | sliding_window(10) | mixed | ~12% | 保留最近 N 条 |
| **保守** | 50 | complete_focus | mixed | ~6% | 接近基线 |
| **Agent 自主** | Agent 决定 | complete_focus | mixed | ~22% [1] | Focus 原版 |
| **阶段感知** | 任务阶段边界 | complete_focus | mixed | ~18% | 语义压缩 |

### 3.3 自变量的完整空间

```
compress_interval:  [10, 20, 50, agent_decides]      # 压缩频率
compress_trigger:   [tool_call_count, context_length, agent_self_decide, phase_boundary]
truncation_mode:    [complete_focus_summary, direct_drop, sliding_window, hybrid]
keep_recent:        [0, 5, 8, 15]                     # 保留多少条高保真消息
recall_mode:        [exact, semantic, positional, mixed]
recall_position:    [immediate_after_compress, 3_steps_later, 10_steps_later]
model_family:       [Qwen3-8B, Qwen3-14B, DeepSeek-Coder-7B]
```

---

## 4. 运行流程

### 4.1 阶段 1：准备环境

```bash
# 安装依赖
pip install mini-swe-agent swebench composio-core

# 拉取 SWE-bench Verified 实例
python -c "
from datasets import load_dataset
ds = load_dataset('princeton-nlp/SWE-bench_Verified', split='test')
ds.select(range(300)).to_json('swebench_verified_300.jsonl')
"

# 初始化 repo 缓存
swebench download --dataset princeton-nlp/SWE-bench_Verified --output /tmp/swe_repos
```

### 4.2 阶段 2：运行实验

```bash
# ─── 基线组（无压缩）───
python run.py --config config.yaml \
  --group baseline \
  --instances 0:50 \
  --compression.enabled false

# ─── 实验组（压缩 + Recall + KV 追踪）───
# 推荐：从"中档 A"开始试
python run.py --config config.yaml \
  --group moderate_A \
  --instances 50:300 \
  --compression.enabled true \
  --compression.compress_interval 20 \
  --compression.truncation_mode summary \
  --recall.mode mixed
```

### 4.3 阶段 3：收集数据

```bash
# 运行结束后，每个实例产生：
results/
├── instance_001/
│   ├── trace.jsonl              # 完整对话 + 工具调用
│   ├── patch.diff               # 最终修改（resolve 检测）
│   ├── kv_trace.jsonl           # KV 多快照采样
│   ├── compression_log.json     # 每次压缩的时机、消息数、tokens
│   └── recall_log.json          # 每次 recall query 的问答对
├── instance_002/
│   └── ...
└── aggregate/
    ├── resolve_summary.csv      # 各组 resolve rate
    ├── recall_accuracy.csv      # 各组 recall 准确率
    ├── kv_summary.csv           # 各组 KV 层间相似度
    └── compression_stats.csv    # 压缩频率、节省 tokens
```

### 4.4 阶段 4：分析

```python
# analysis.py
import pandas as pd
import matplotlib.pyplot as plt

# 1. Resolve Rate
resolve = pd.read_csv("results/aggregate/resolve_summary.csv")
resolve.groupby("group")["resolved"].mean().plot.bar()
plt.title("Resolve Rate by Compression Strategy")
plt.savefig("plots/resolve_rate.png")

# 2. Recall Accuracy
recall = pd.read_csv("results/aggregate/recall_accuracy.csv")
recall.groupby(["group", "mode"])["correct"].mean().plot.bar()
plt.title("Recall Accuracy by Compression Strategy & Recall Mode")
plt.savefig("plots/recall_accuracy.png")

# 3. KV Layer Similarity Shift
kv = pd.read_csv("results/aggregate/kv_summary.csv")
kv_pivot = kv.pivot_table(index="group", columns="label", values="k_mean_all")
kv_pivot["shift"] = kv_pivot["after_compress"] - kv_pivot["before_compress"]
plt.bar(kv_pivot.index, kv_pivot["shift"])
plt.title("KV Layer Similarity Shift (before_compress → after_compress)")
plt.savefig("plots/kv_shift.png")

# 4. 相关性矩阵
merged = resolve.merge(recall, on="instance_id").merge(kv, on="instance_id")
corr = merged[["resolve_success", "recall_accuracy",
               "kv_shift", "tokens_saved_pct"]].corr()
print("相关性矩阵：")
print(corr)
```

---

## 5. 分析维度

### 5.1 核心指标

| 类别 | 指标 | 定义 | 测量方式 |
|------|------|------|---------|
| **任务完成** | Resolve Rate | Patch 通过 SWE-bench 测试的比例 | `swebench.harness` |
| **Recall 能力** | 精确召回率 | recall query 的精确答案匹配率 | 精确字符串匹配 |
| | 语义召回率 | recall query 的语义正确率 | LLM Judge 判定 |
| | 位置召回率 | 位置+内容同时匹配的正确率 | 行号 + 内容匹配 |
| **KV 变化** | K 层间相似度 | 逐层 K 向量 cosine 相似度 | `KVCacheTracker` |
| | V 层间相似度 | 逐层 V 向量 cosine 相似度 | `KVCacheTracker` |
| | 压缩前后偏移量 | `Δsim = after - before` | snapshot diff |
| **效率** | Token 节省比 | `(1 - compressed_len / original_len)` | tokenizer count |
| | 压缩次数/实例 | 平均每个实例触发的压缩次数 | `compression_log` |

### 5.2 期望的相关性模式

```
假设 1: 压缩频率 ↑ → Token 节省 ↑ → Recall 准确率 ↓
假设 2: KV 层间相似度偏移量 ↑ → Recall 准确率 ↓
假设 3: Knowledge Block 质量 ↑ → 语义召回率 ↑ → 精确召回率不变
假设 4: 高保真保留条数 ↑ → 精确召回率 ↑ → Token 节省 ↓
假设 5: 不同 truncation_mode 对 KV 层间相似度的影响不同
         summary < sliding_window < direct_drop  (从好到差)
```

### 5.3 渐进式披露的发现视角

```
渐进式披露风险检测：
  ├─ 压缩后 Agent 是否过度依赖 Knowledge Block（"遗忘"了原始细节）？
  │   └─ 测量：recall accuracy 中各模式的差异
  │
  ├─ 压缩后的 KV 向量是否保留了不应残留的信息？
  │   └─ 测量：K 层间相似度分布是否有"异常高峰"（某层残留信息过多）
  │
  ├─ 压缩触发时刻是否影响了后续决策质量？
  │   └─ 测量：压缩前一轮 vs 压缩后一轮的决策准确率
  │
  └─ 不同压缩策略下，渐进式披露的行为模式是否有差异？
      └─ 测量：不同组的 context → recall 的注意力热力图
```

---

## 6. 预期产出

### 实验产物

```
results/
├── baseline/                     # 无压缩基线（50 实例）
├── moderate_A/                   # 中档压缩 A（250 实例）
├── moderate_B/                   # 中档压缩 B（可选）
├── aggressive_A/                 # 激进压缩（可选）
├── aggregate/                    # 汇总数据
│   ├── resolve_summary.csv
│   ├── recall_accuracy.csv
│   ├── kv_summary.csv
│   └── compression_stats.csv
├── plots/
│   ├── resolve_rate.png          # 柱状图
│   ├── recall_accuracy.png       # 分组柱状图
│   ├── kv_layer_shift.png        # 压缩前后偏移
│   ├── kv_similarity_heatmap.png # 逐层热度图
│   ├── compression_dist.png      # 压缩时机分布
│   └── correlation_matrix.png    # 指标相关性
└── report.md                     # 实验报告模板
```

### 核心问题的答案

运行完这套流程后，你应该能回答：

> 1. **"正常 coding → 触发压缩 → 回看压缩前细节"这个场景下，现有 KV cache 复用机制的行为退化有多严重？**
>    └─ recall accuracy 的绝对值告诉你
>
> 2. **"哪种压缩策略在 coding agent 场景下最适合？"**
>    └─ resolve rate + recall accuracy + token saving 的三维权衡告诉你
>
> 3. **"KV cache 层间相似度能否作为渐进式披露的代理指标？"**
>    └─ kv_shift 与 recall_accuracy 的相关性告诉你
>
> 4. **"不同 recall 类型（精确/语义/位置）对压缩策略的敏感度是否有差异？"**
>    └─ recall mode × compress strategy 的交叉分析告诉你

---

## 7. 参考文献

| # | 文献 | 相关组件 | 链接 |
|:---:|------|---------|:----:|
| [1] | **Active Context Compression** (arXiv:2601.07190) | CompressionManager 的 Focus Agent 原语 | https://arxiv.org/abs/2601.07190 |
| [2] | **SWE-bench Verified** | 评测数据集 | https://github.com/princeton-nlp/SWE-bench |
| [3] | **Mini-SWE-Agent** (100 行 scaffold) | Agent Scaffold 基底 | https://github.com/SWE-agent/mini-swe-agent |
| [4] | **LLM Judge Divergence** (arXiv:2601.08343) | Recall 的 LLM Judge 判定 | https://arxiv.org/abs/2601.08343 |
| [5] | **Leyline** (arXiv:2606.01065) | Cache 编辑原语（压缩引发的 cache 失效问题） | https://arxiv.org/abs/2606.01065 |
| [6] | **Context Ledger** (wiztek-llc) | Commit-boundary 压缩 + 无损回看 | https://github.com/wiztek-llc/context-ledger |
| [7] | **CSIM** (ICLR 评审中) | Step-level 压缩 + 计划保持 | https://openreview.net/pdf?id=vUG2hpVJWR |
| [8] | **SWE-AGILE** (arXiv:2604.11716) | Dynamic Reasoning Context + 压缩摘要 | https://arxiv.org/abs/2604.11716 |

---

## 8. 附录

### 8.1 快速验证脚本（单实例模式）

如果想先快速验证流程是否走得通，可以只跑一个实例：

```bash
# 单实例验证
python run.py --config config.yaml \
  --instance django__django-11049 \
  --compression.enabled true \
  --recall.enabled true \
  --kv-tracking.enabled true

# 3 分钟内可得到一个实例的全部数据
```

### 8.2 代码仓库结构建议

```
swebench_compression/
├── run.py                          # 实验入口
├── config.yaml                     # 配置中心
├── agents/
│   ├── base_agent.py               # Mini-SWE-Agent 基底
│   └── compressible_agent.py       # 注入压缩后的 Agent
├── components/
│   ├── compression_manager.py      # 压缩管理器
│   ├── recall_injector.py          # Recall 注入器
│   └── kv_cache_tracker.py         # KV Cache 追踪器
├── swebench_patches/
│   └── compression_hooks.patch     # 对 Mini-SWE-Agent 的魔改补丁
├── analysis/
│   ├── analyze.py                  # 分析脚本
│   └── plots.py                    # 可视化
└── results/                        # 实验输出（gitignore）
```

### 8.3 已知风险与缓解

| 风险 | 影响 | 缓解 |
|------|------|------|
| SWE-bench 实例运行时间长 | 250 实例 × ~10 min = ~40h | 先跑 20 实例验证；并行化 |
| Recall query 质量不可控 | LLM 可能自动纠正错误 | 使用 exact 模式作为硬指标 |
| KV 追踪增加显存开销 | prefill 时的 hook 增加 ~10% 显存 | 只在采样点开启 hook |
| 截断策略影响 Agent 行为 | 激进截断导致 resolve 率低 | 对比多种截断策略，区分"压缩"和"截断"的影响 |
| Compression Manager 与 Agent 交互 | 可能干扰 Agent 正常推理 | start_focus/complete_focus 作为原生 tool 集成 |

---

*文档整理于 2026-06-23，基于 Active Context Compression [1] 与 SWE-bench [2] 框架*
