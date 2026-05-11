---
name: coding-cap
description: This skill should be used when the user asks to "review my vibe coding", "analyze my Claude Code history", "评估我的 coding 习惯", "分析我用 claude 的水平", "/coding-cap", or any variant requesting a personalized critique of how they use Claude Code. It analyzes the user's actual transcripts under ~/.claude/projects/, scores their prompting and AI-collaboration skills across 7 dimensions grounded in industry references (Anthropic context engineering, Red Hat four-pillars, vibe coding doom-loop literature), cites verbatim evidence from their own sessions, prescribes concrete improvement templates, and diffs against the previous report to track progress over time.
version: 0.1.0
---

# coding-cap — Vibe Coding 能力诊断

## 目标

基于用户**真实的 Claude Code 历史 transcript** 输出一份个性化的能力评估报告 + 改进建议。报告必须引用用户原文作证据——这是它比泛泛"如何写好 prompt"建议更有用的核心理由。

## 何时触发

当用户：
- 输入 `/coding-cap` 或 `/coding-cap <args>`
- 说"分析/评估我的 coding 习惯/水平"、"review my vibe coding"、"analyze my Claude Code history" 等

## 参数解析

支持的参数（写在 `/coding-cap` 后面，空格分隔）：

| 参数 | 含义 | 例子 |
|---|---|---|
| `<N>d` | 时间窗口（最近 N 天） | `/coding-cap 7d` |
| `all` | 不限时间 | `/coding-cap all` |
| `project=<name>` | 只看某个项目（子串匹配） | `/coding-cap project=cosoul` |

**默认**：最近 30 天，全部项目。

如果用户没传参，**不要追问**，直接用默认值开跑，在报告顶部声明。

## 执行流程

### Phase A — 收集 candidates

1. 读取上一次报告（用于 Phase D 的对比段）：
   ```bash
   ls -t ~/.claude/vibe-reviews/coding-cap-*.md 2>/dev/null | head -1
   ```
   如有，读出其"维度评分卡"section 留作 diff baseline。**没有也不要报错**。

2. 列候选 jsonl，按时间窗口过滤、按大小排序（先看数据量大的 session 才能拿到有效信号）：
   ```bash
   # 默认 30 天窗口：
   find ~/.claude/projects -name '*.jsonl' -mtime -30 -size +5k -print0 \
     | xargs -0 ls -lS \
     | head -40
   ```
   `-mtime -7` 用于 7d 窗口；`all` 模式去掉 `-mtime` 但增加 `-size +20k` 过滤掉空壳 session。

3. **采样上限**：最多 30 个 session。如果候选 > 30，优先保留：(a) 数据量大的 (b) 跨多个不同 cwd 的（保证多样性）。

### Phase B — 解析（用 jq + grep）

为每个候选 jsonl 文件执行下面这组命令，把结果存到临时文件 `/tmp/coding-cap-<unix-ts>/`：

**B1. 提取用户真实消息**（过滤掉 meta、command 包装、tool_result）：
```bash
jq -c '
  select(.type=="user")
  | select(.isMeta != true)
  | select((.message.content | type) == "string")
  | select(.message.content | test("^<(local-command-|command-name|command-message|command-args)") | not)
  | select(.message.content | test("<tool_use_error>") | not)
  | {ts:.timestamp, sid:.sessionId, cwd:.cwd, branch:.gitBranch, len:(.message.content|length), text:.message.content}
' "$FILE"
```

**B2. 提取 assistant tool_use 名称频次**：
```bash
jq -r '
  select(.type=="assistant")
  | .message.content[]?
  | select(.type=="tool_use")
  | .name
' "$FILE" | sort | uniq -c | sort -rn
```

**B3. 检测纠错关键词**（per-user-message 是否含纠错）：
```bash
# 在 B1 的输出上 grep
grep -Ei '(不对|不是这样|不行|重做|重来|不要|撤销|改回|错了|undo|wrong|redo|revert|stop)' B1_output.jsonl
```

**B4. 检测"高手信号"关键词**（出现在 user 消息中）：
- 验证：`(跑测试|测试一下|看下结果|验证|跑一下|看下输出|run.*test|verify)`
- 诊断：`(为什么|怎么知道|根因|先诊断|why|root cause|diagnose)`
- 安全：`(密钥|凭据|secret|api.?key|sql.?injection|安全|漏洞)`
- 质疑：`(你确定|还有别的|代价是|are you sure|alternatives?)`
- Agent 编排：`(用.*Explore|并行|subagent|skill|plan mode|让你.*调研)`
- 上下文卫生：`/clear`、`/compact`、`<command-name>/clear`

**B5. 元统计**（每 session 汇总）：
- user 消息数 / assistant 消息数
- 平均 user 消息字数、最长 / 最短
- session 持续时间（首末 timestamp 差）
- 主要 cwd / gitBranch

**B6. 全局聚合**：
- 总 session 数、总 user 消息数、覆盖多少不同项目
- 工具使用 Top-10（合并所有 session 的 B2）
- 各"高手信号"关键词的总命中数
- 纠错率 = (B3 命中数) / (总 user 消息数)

### Phase C — 评分

读取 `~/.claude/skills/coding-cap/reference.md`，按其中 7 个维度的评分锚点逐项打分（1–5）。每个维度必须：

1. 给出 1–5 分（整数）。
2. 引用 **至少 1 条用户原文片段**作证据（截取真实 transcript 中的句子，可裁切到 ≤ 120 字，但**不改写**）。
3. 写一段"下次这样做"的改写示范（基于这条原文的改进版）。

允许的总分范围：7（最低，全 1）— 35（最高，全 5）。

定性描述映射（基于总分）：
- 7–13：还在新手期
- 14–20：已是熟练用户
- 21–27：接近高手
- 28–35：顶级 vibe coder

### Phase D — 输出报告

报告路径：`~/.claude/vibe-reviews/coding-cap-<YYYY-MM-DD-HHMM>.md`（确保父目录存在：`mkdir -p ~/.claude/vibe-reviews`）。

**严格按以下模板生成**（不要省略任何 section，即使某 section 为空也保留并写"无"）：

```markdown
# Claude Code 能力诊断报告 — <YYYY-MM-DD HH:MM>

## 数据概览

- 时间窗口：<根据参数>
- 分析 session：<数量>，跨 <数量> 个项目
- 用户消息总数：<N>
- 主要项目：<top-3 项目名>

## 总体水平

**总分：X / 35** — <定性描述>

<一句话总评，70 字以内，要"刺中要害"，不要只夸>

## 7 维度评分卡

### 1. 指令具体度 / Spec 化能力 — X/5
**你的表现**：<2-3 句>
**证据**：
> <用户原文>
**下次这样做**：<改写示范>

### 2. 任务分解与范围控制 — X/5
... （同上结构）

### 3. Agent / 工具编排能力 — X/5
...

### 4. 上下文卫生 — X/5
...

### 5. 验证与诊断习惯 — X/5
...

### 6. 纠错与反馈质量 — X/5
...

### 7. 协作模式 — X/5
...

## 元指标

- 平均每 session 用户消息数：<N>
- 纠错率：<X>%（业界经验：< 15% 是高手）
- 工具使用 Top-5：<列表>
- 上下文滚雪球的 session 数（> 30 条消息且 <2 次 /clear）：<N>

## 你最常犯的 3 个不良 prompt 模式

1. **<模式名>** — 出现 <N> 次
   - 代表案例：> <原文>
   - 修复建议：<具体怎么改>
2. ...
3. ...

## Top 5 可操作改进（按 ROI 排序）

1. **<结论 ≤ 40 字>**
   - 示范 prompt：
     ```
     <可直接复制的替代 prompt>
     ```
2. ...

## 专属 prompt 模板

基于你最常做的工作类型（<推测：如"Python 后端 + React 前端"或"算法实验"等>），给你 2-3 段可复用模板：

### 模板 A：调研型任务
```
<填好的模板，体现 spec 化、Agent 编排等>
```

### 模板 B：实现型任务
```
<...>
```

### 模板 C：调试型任务
```
<体现"先诊断后修复">
```

## 下一周练习建议

- [ ] <具体动作 1>
- [ ] <具体动作 2>
- [ ] <具体动作 3>

## 📈 与上次对比

<如果有 baseline 报告：>
| 维度 | 上次 | 本次 | Δ |
|---|---|---|---|
| 1. 指令具体度 | X | Y | ↑/↓/— |
| ... |

- **新养成的好习惯**：<...>
- **仍未改掉的旧问题**：<...>

<如果无 baseline：> 这是首次评估，下次运行 `/coding-cap` 即可看到进步对比。
```

### Phase E — 收尾

1. 把报告内容打印到对话里（让用户立刻看到）。
2. 在末尾追加一行："报告已存档：`~/.claude/vibe-reviews/coding-cap-<...>.md`，再次运行 `/coding-cap` 可查看进步对比。"
3. **不要**询问用户是否满意——直接交付。

## 关键执行注意事项

- **不脱敏**：用户原文片段保留真实文件名/项目名/业务术语，因为本地存储且用户已确认。
- **不要造假证据**：每条"证据"必须来自实际 transcript。如果某维度找不到证据，就说"本窗口内未见相关行为"并扣分。
- **保持诚实严厉**：用户要"成为高手"的反馈，不是夸赞。如果某维度 1/5 就给 1/5，写清为什么。
- **优先 7d 干跑**：如果用户首次触发且数据量看起来很大（> 20 个 session），可以建议"建议先用 `/coding-cap 7d` 跑一次更快"，但仍然按用户给的参数执行。
- **临时文件清理**：完成后 `rm -rf /tmp/coding-cap-<ts>/`。
- **失败容忍**：如果某个 jsonl 解析失败（jq 报错），跳过它继续，不要中断整个流程。
- **不要并发读 30 个文件**：用 shell pipeline 流式处理，避免一次性把 19MB 文件全 cat 进 context。
