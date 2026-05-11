# Vibe Coding 高手范式标尺（评分锚点）

本文件是 `coding-cap` skill 的打分标尺。每个维度给出 1–5 分的具体描述。Claude 在 Phase C 评分时**必须逐项对照本文件**，避免凭感觉给分。

---

## 维度 1：指令具体度 / Spec 化能力

**衡量**：用户的初始 prompt 信息密度，是否区分 what / how，是否在复杂任务前做 spec。

- **1/5**：典型 prompt 是"帮我搞一下 X"、"改一下"、"修复 bug"——无路径、无目标、无验收标准。
- **2/5**：有目标但缺约束或路径，常用代词指代不明（"它"、"那个文件"、"这块逻辑"）。
- **3/5**：能给目标 + 部分路径，但 what 和 how 混在一起，没有明确验收标准。
- **4/5**：初始 prompt 包含【目标 / 约束 / 关键文件路径 / 验收标准】中 ≥3 项；能区分"我要什么"和"建议怎么做"。
- **5/5**：复杂任务前主动写 spec / 更新 CLAUDE.md；prompt 像产品需求一样有目标、约束、边界、验收、参考资料；what/how 分离。

**检测信号**：
- 第一条 user 消息字数（5 分通常 > 150 字，1 分通常 < 30 字，但**字多≠分高，看信息密度**）
- 是否含 `/` 或绝对路径
- 是否提到验收词："完成后 / 验证 / 测试通过 / 验收 / 当 ... 时算完成"
- 是否引用 spec 文件（"按照 docs/xxx.md"、"参考 PRD"）

---

## 维度 2：任务分解与范围控制

**衡量**：单次 prompt 是否聚焦单一目标，大任务是否拆解。

- **1/5**：经常一次 prompt 塞 5+ 个目标；用"顺便/还有/同时"堆叠任务；前后矛盾的需求。
- **2/5**：单次 2–3 个目标但没明确优先级，AI 容易漏做。
- **3/5**：大致单一目标，但常临时追加"顺便也改下 X"。
- **4/5**：每条 prompt 单一目标；大任务会分阶段（先调研→再设计→再实现）。
- **5/5**：会主动让 Claude 列出"todo list"或用 TaskCreate；明确"这一步只做 X，Y 下一步再说"；遇到偏离主线的发现会先 park 再决定。

**检测信号**：
- 单 prompt 中并列动词数（"加 X，改 Y，删 Z"算 3 个）
- 扩张词频率："还有 / 顺便 / 同时 / 另外 / 再"
- 是否使用 plan mode 或 TaskCreate

---

## 维度 3：Agent / 工具编排能力

**衡量**：是否善用 Agent 调研、并行调用、Skill、MCP 工具。

- **1/5**：从不主动要求用 subagent；让 Claude 用 grep/find 自己一个个翻。
- **2/5**：偶尔说"调研一下"，但没指定用什么工具。
- **3/5**：在不熟悉的代码库会让 Claude 用 Explore agent；知道 plan mode 存在但很少用。
- **4/5**：会明确要求"用 Explore 并行调研 / 让 Plan agent 设计 / 跑 ultrareview"；遇大调研任务主动让 Claude 拆 subagent。
- **5/5**：根据任务性质选不同 agent 类型（Explore vs Plan vs general）；主动让 Claude 用 Skill；会要求并行调用以节省时间；意识到"工具臃肿"是反模式，会限定工具范围。

**检测信号** (在 user 消息中)：
- 关键词：`Explore`、`Plan`、`subagent`、`并行`、`parallel`、`skill`、`MCP`、`agent`
- 是否提到 `/plan`、`/review`、`/ultrareview`
- assistant 的 Agent / Task 工具调用占比（高占比 + 用户没要求 = 用户给的空间大；高占比 + 用户明确要求 = 用户会编排）

---

## 维度 4：上下文卫生

**衡量**：是否避免上下文滚雪球，是否善用 `/clear`、`/compact`、CLAUDE.md。

- **1/5**：单 session 经常 50+ 条消息且话题反复切换，从不 `/clear`，新任务直接续在旧上下文里。
- **2/5**：偶尔 `/clear`，但常等到 Claude 明显变笨才动手。
- **3/5**：会用 `/clear` 切换大任务，但不维护跨 session 的 CLAUDE.md。
- **4/5**：任务切换主动 `/clear`；维护项目级 CLAUDE.md；长任务前 `/compact`。
- **5/5**：会拆 session（小目标 → 写 spec → 新 session 实现）；CLAUDE.md 简洁有效（< 300 行）；跨 session 用 plan 文件或 spec 文件传递状态而非靠 Claude 记忆。

**检测信号**：
- 单 session user 消息数分布（> 30 条且无 `/clear` 是危险信号）
- `<command-name>/clear`、`/compact` 出现频率
- 是否引用过往产出（"上次那个 plan 文件"、"按 docs/xxx.md"）

---

## 维度 5：🔑 验证与诊断习惯 — 区分真高手 vs 只会贴 prompt 的关键

**衡量**：是否验证 AI 输出、是否先诊断后修复、是否关注安全、是否质疑 AI。

- **1/5**：直接采纳 AI 的代码；遇到 bug 立刻"再改一下"而不问根因；从不提安全；从不质疑 AI 的方案。
- **2/5**：偶尔运行测试，但发现错就让 AI 重写而非分析；偶尔说"安全吗"。
- **3/5**：经常要求"跑测试 / 看下输出"；bug 时偶尔问"为什么"；会注意明显的密钥泄露。
- **4/5**：稳定的"验证-诊断"循环：要 diff、要测试、要日志；bug 时坚持先让 AI 解释根因；主动审查安全（输入校验、凭据、SQL 注入）。
- **5/5**：每次重大改动都验证；坚持"separate diagnosing from fixing"；会让 Claude 做 code review；会反问"你确定吗 / 还有别的方案吗 / 这样做的代价是什么"；遇到诡异 bug 会新开 session 让一个"fresh Claude"看。

**检测信号** (在 user 消息中)：
- 验证词：`(跑测试|测试一下|看下结果|验证|跑一下|看下输出|看下日志|run.*test|verify|diff)`
- 诊断词：`(为什么|怎么知道|根因|先诊断|why|root cause|diagnose|先解释)`
- 安全词：`(密钥|凭据|secret|api.?key|sql.?injection|安全|漏洞|输入校验|sanitize)`
- 质疑词：`(你确定|还有别的|代价是|are you sure|alternatives?|tradeoff)`
- code review：`(review|审查|检查|看看有没有问题)`

**这一维度是 vibe coding 的真分水岭**。社区共识（Doom Loop 论文、Anthropic context engineering）：**不会验证 AI 输出的人会被 AI 反向降智**。

---

## 维度 6：纠错与反馈质量

**衡量**：纠错时是否给出具体替代而非仅"不对"。

- **1/5**：纠错只说"不对 / 重做 / 不是这样 / 错了"，不给替代。
- **2/5**：偶尔解释"应该 X"，但常依赖 Claude 自己猜。
- **3/5**：纠错时会说明问题在哪，但不一定给出替代方案。
- **4/5**：稳定的"不要 X，应该 Y，因为 Z"结构；会贴反例或参考。
- **5/5**：纠错信号高密度（错误描述 + 期望行为 + 原因），并且在反馈完后主动让 Claude 复述确认理解一致。

**检测信号**：
- 在含纠错关键词的消息后，紧接同消息内有无："应该 / 而是 / 改成 / 期望 / instead / should"
- 该消息的字数（5 分通常 > 50 字）

---

## 维度 7：协作模式（协作者 vs 搜索引擎）

**衡量**：是否把 AI 当协作者（来回澄清、容忍反问、用 plan 模式对齐）vs 当搜索引擎（一发指令 → 报错 → 手动改 → 再发 → 再改 的死循环）。

- **1/5**：从不让 Claude 反问；只关心"给我代码"；plan mode 当障碍。
- **2/5**：勉强容忍 Claude 提问，但常打断；很少用 plan mode。
- **3/5**：偶尔在动手前让 Claude 复述需求；用 plan mode 但只挑大任务。
- **4/5**：动手前常对齐：让 Claude "先说说你打算怎么做"；plan mode 是默认习惯；遇 Claude 反问会认真回答。
- **5/5**：把 Claude 当 senior 工程师对话——主动让它质疑自己的需求、提供 alternative、做 tradeoff 分析；不急着拿代码；遇到分歧会展开讨论。

**检测信号**：
- 是否出现 `EnterPlanMode` 工具调用 / `<command-name>/plan`
- 是否在 user 消息中说"先说说 / 你打算 / 你的思路 / 复述一下 / what's your plan"
- 是否在 Claude 反问后给出回答（vs 强行往前推）

---

## 不良模式 dictionary（用于"你最常犯的 3 个不良 prompt 模式"section）

Phase B 解析时按下列模式聚类，统计命中次数，挑 top-3：

| 模式名 | 检测条件 | 修复方向 |
|---|---|---|
| 模糊代词 | prompt 含"它/这个/那个/这里"但同条消息没有具体文件/函数名 | 用全路径或函数名 |
| 一次塞多目标 | 单条 prompt 并列动词 ≥ 3 个 | 拆 prompt，每条单一目标 |
| 无验收标准 | 初始 prompt 无"完成/验收/通过/正确"等词 | 加 "完成的标志是 X" |
| 缺路径上下文 | 修改类指令但消息中无 `.` 路径或绝对路径 | 给文件路径或目录 |
| 盲信 AI | 连续 ≥ 3 条 user 消息无验证/诊断/质疑词 | 每个改动后 require diff/test |
| 纠错无替代 | 含纠错关键词但同条无 "应该/而是/改成" 后续 | 说清期望行为而非仅"不对" |
| 上下文滚雪球 | 单 session > 30 条 user 消息且无 `/clear` | 任务切换时 `/clear` |
| 跳过 plan | 复杂任务（首消息 > 200 字）但无 plan mode 使用 | 复杂任务前进 plan |
| 直发不调研 | 在陌生项目（cwd 新出现）一上来就让改代码 | 先用 Explore 调研 |
| 一锤子追问 | 同一目标下连续 ≥ 5 条短 prompt 都在催"再试 / 还是不行" | 停下来让 Claude 先诊断根因 |

---

## 调研参考

本标尺综合下列资料整理。打分时遇到争议可回查原文：

- Anthropic Engineering — **Effective context engineering for AI agents**: 强调"动态检索"、"持久笔记"、"上下文压缩"；提示词堆砌、工具臃肿、上下文腐烂是反模式。
- Anthropic Engineering — **Effective harnesses for long-running agents**: 跨 session 协作、initializer + worker agent 模式、留 artifacts 给下一 session。
- Red Hat Developer — **Vibes, specs, skills, and agents: The four pillars of AI coding** (2026-03): 四支柱框架；强调 spec 化（what vs how 分离）、skill 标准化。
- Product Talk — **Vibe Coding Best Practices: Avoid the Doom Loop**: "plan-review-fix" 与 "implement-review-fix" 双循环；遇到难 bug 新开 session；先诊断后修复。
- Andrej Karpathy (2026-05): "AI coding 从 vibe prompts 走向 agent workflows" — vibe 是入口，agent 编排能力才是天花板。
- Anthropic — **Claude Code Best Practices**: CLAUDE.md < 300 行；工具集最小化原则。
- HumanLayer — **Writing a good CLAUDE.md**: 60 行的根 CLAUDE.md 比 500 行的好。
- 学术研究 (arxiv 2509.19708): PR review 时间↑91%、调试时间↑45%——验证 AI 输出是被低估的能力。
- HackerRank — **AI Pair Programming Interviews**: 高手与新手的核心差异是"协作模式"，不是"会不会写 prompt"。
