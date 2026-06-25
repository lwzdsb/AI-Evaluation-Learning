# Agent 评测学习笔记

> 学习来源：Anthropic Engineering 文章《Demystifying evals for AI agents》  
> 原文主题：如何为 AI agent 构建可靠、可扩展、可长期维护的自动化评测体系。

## 目录

- [一句话理解](#一句话理解)
- [为什么 Agent 需要评测](#为什么-agent-需要评测)
- [Agent 评测的基本结构](#agent-评测的基本结构)
- [三类评分器](#三类评分器)
- [能力评测 vs 回归评测](#能力评测-vs-回归评测)
- [不同类型 Agent 的评测方法](#不同类型-agent-的评测方法)
- [非确定性：pass@k 与 pass^k](#非确定性passk-与-passk)
- [从 0 到 1 搭建 Agent Eval](#从-0-到-1-搭建-agent-eval)
- [评测与其他质量信号的关系](#评测与其他质量信号的关系)
- [实践清单](#实践清单)
- [可复用模板](#可复用模板)

## 一句话理解

评测 Agent，不是只看最终回答对不对，而是把任务、环境、执行轨迹、最终状态和评分器组合起来，形成一个能持续发现退化、指导改进、支持模型升级的反馈系统。

Agent 越有用，越难评测。因为它会多轮行动、调用工具、改变外部状态，并根据中间结果调整策略。传统单轮问答评测只覆盖“输入 -> 输出”，而 Agent 评测要覆盖“输入 -> 多轮行动 -> 环境变化 -> 最终结果”。

## 为什么 Agent 需要评测

没有 eval 的团队，很容易进入被动循环：

1. 用户发现问题。
2. 团队手动复现。
3. 修一个 bug。
4. 新改动引入另一个退化。
5. 团队无法判断是真退化还是随机噪声。

有 eval 后，团队可以在发布前自动跑大量场景，把“感觉变差了”变成可定位、可复现、可比较的信号。

评测的价值主要体现在：

- **发布前发现问题**：避免问题先影响真实用户。
- **防止回归**：改 prompt、换模型、改工具链时能快速知道是否破坏旧能力。
- **加速模型升级**：新模型出来后，不需要数周手测，可以直接跑静态任务集。
- **对齐产品与研究团队**：eval 把“什么叫好”变成可优化指标。
- **沉淀产品需求**：写 eval 的过程会迫使团队明确边界条件和成功标准。

## Agent 评测的基本结构

```mermaid
flowchart LR
  A["Task 任务"] --> B["Trial 试验"]
  B --> C["Agent Harness<br/>运行框架"]
  C --> D["Transcript<br/>完整轨迹"]
  C --> E["Outcome<br/>最终状态"]
  D --> F["Graders<br/>评分器"]
  E --> F
  F --> G["Score / Pass / Metrics"]
  G --> H["Eval Suite<br/>评测套件"]
```

核心术语：

| 术语 | 含义 | 例子 |
|---|---|---|
| Task | 单个测试任务，包含输入和成功标准 | “修复空密码绕过登录的问题” |
| Trial | 对一个任务的一次完整尝试 | 同一任务运行 5 次，得到 5 个 trial |
| Transcript / Trace | 执行全过程记录 | 消息、工具调用、推理、中间结果、错误 |
| Outcome | 试验结束后的环境最终状态 | 数据库是否真的生成退款记录 |
| Grader | 对表现进行评分的逻辑 | 单测、LLM rubric、人工复核 |
| Harness / Scaffold | 让模型作为 agent 运行的框架 | 工具调度、状态管理、日志记录 |
| Eval Suite | 一组任务集合 | 客服退款、取消订单、升级工单测试集 |

关键点：**Agent 说“我完成了”不等于真的完成了。**  
例如订票 Agent 在对话里说“已为您预订航班”，但真正的 outcome 是数据库里是否存在有效预订记录。

## 三类评分器

### 1. Code-based Graders

代码驱动评分器适合客观、确定、可程序化验证的任务。

常见方法：

- 字符串匹配：exact match、regex、fuzzy match。
- 二元测试：fail-to-pass、pass-to-pass。
- 静态分析：lint、type check、security scan。
- outcome verification：检查数据库、文件系统、页面状态。
- tool call verification：检查是否调用了必要工具及参数。
- transcript analysis：统计轮数、token、工具调用次数。

优点：

- 快。
- 便宜。
- 客观。
- 可复现。
- 易调试。

缺点：

- 容易僵硬。
- 难评价开放式质量。
- 可能误杀合法但格式不同的解法。

适用原则：**能用代码判断，就优先用代码判断。**

### 2. Model-based Graders

模型评分器适合开放式、主观性较强、答案形式多样的任务。

常见方法：

- rubric-based scoring：按评分细则打分。
- natural language assertions：检查自然语言断言是否成立。
- pairwise comparison：比较 A/B 哪个更好。
- reference-based evaluation：和参考答案对照。
- multi-judge consensus：多个模型裁判投票或取共识。

优点：

- 灵活。
- 可扩展。
- 能捕捉细微质量差异。
- 适合开放式输出。

缺点：

- 非确定性。
- 成本高于代码评分。
- 需要用人工结果校准。

适用原则：**开放质量用模型评，但必须有清晰 rubric，并定期和人类专家校准。**

### 3. Human Graders

人工评分器适合高风险、强主观、需要专家判断的任务。

常见方法：

- SME 专家评审。
- 众包标注。
- 抽样 spot-check。
- A/B 测试。
- 标注者一致性评估。

优点：

- 最接近真实专家判断。
- 可作为模型评分器的校准基准。

缺点：

- 慢。
- 贵。
- 不易规模化。

适用原则：**人工不负责天天跑全量，而负责建立金标准、校准模型裁判、审查关键失败。**

## 能力评测 vs 回归评测

| 类型 | 核心问题 | 理想通过率 | 作用 |
|---|---|---:|---|
| Capability Eval | Agent 能不能做更难的事？ | 初始较低 | 指导能力爬坡 |
| Regression Eval | Agent 还能不能稳定完成旧任务？ | 接近 100% | 防止退化 |

能力评测像“训练靶子”：一开始应该有挑战性，不能全过。  
回归评测像“安全网”：以前能做的，现在必须还能做。

当某个 capability eval 被优化到高通过率后，它可以“毕业”为 regression suite，持续监控漂移。

## 不同类型 Agent 的评测方法

### Coding Agent

Coding agent 会写代码、跑测试、调试、改文件、执行命令。

最自然的评分方式：

- 单元测试是否通过。
- 原失败测试是否修复。
- 原通过测试是否仍然通过。
- 静态分析是否通过。
- 安全扫描是否通过。
- 代码质量是否合理。
- 是否正确使用工具。

常见 benchmark：

- SWE-bench Verified：用真实 GitHub issue 测试修复能力。
- Terminal-Bench：测试端到端技术任务，如编译内核、训练模型。

实践要点：

- 正确性优先用确定性测试。
- 代码质量可用 LLM rubric 补充。
- 不要只看 pass/fail，也要看 transcript：有没有乱改、过度工程化、跳过测试。

### Conversational Agent

对话型 Agent 用于客服、销售、辅导、咨询等场景。它不仅要完成任务，还要维护互动质量。

评测维度：

- 工单是否解决。
- 退款是否真正处理。
- 是否完成身份验证。
- 是否遵守政策。
- 是否在合理轮数内完成。
- 语气是否得体。
- 是否基于工具结果回答。

常见做法：

- 用另一个 LLM 模拟用户。
- 用 state check 验证最终业务状态。
- 用 LLM rubric 评价沟通质量。

关键点：**对话 Agent 的“体验质量”本身就是评测对象。**

### Research Agent

调研型 Agent 会搜索、阅读、综合、分析，并输出答案或报告。

难点：

- 专家可能对“全面”有不同判断。
- 参考资料会变化。
- 输出长，错误空间大。
- 很多答案不是简单二元对错。

评测维度：

- groundedness：主张是否有来源支持。
- coverage：是否覆盖关键事实。
- source quality：来源是否权威。
- factuality：事实是否准确。
- synthesis quality：综合是否清晰、有逻辑。

实践要点：

- 客观问题可以 exact match。
- 开放报告需要 LLM rubric。
- 高价值场景要用专家校准。

### Computer-use Agent

Computer-use agent 通过截图、鼠标、键盘、滚动等方式操作 GUI，而不是直接调用 API。

评测方法：

- 在真实或沙箱环境运行。
- 检查 URL、页面状态、文件系统、数据库、应用配置。
- 验证任务是否真的完成，而不是只显示了类似成功页面。

常见 benchmark：

- WebArena：浏览器任务，检查页面状态和后端状态。
- OSWorld：完整操作系统任务，检查文件、配置、数据库、UI 属性。

实践要点：

- DOM 交互快但 token 多。
- 截图交互慢但可能更省 token。
- 评测要检查 agent 是否在不同场景选择了合适工具。

## 非确定性：pass@k 与 pass^k

Agent 每次运行都可能不同，所以一次通过或失败并不一定代表真实能力。

### pass@k

含义：k 次尝试中至少成功一次的概率。

适合场景：

- 代码生成。
- 搜索解法。
- 允许多次尝试，只要有一次成功即可。

直觉：k 越大，pass@k 越高。

### pass^k

含义：k 次尝试全部成功的概率。

适合场景：

- 客服。
- 订票。
- 支付。
- 企业工作流。

这些场景要求每次都可靠。  
如果单次成功率是 75%，连续 3 次都成功的概率是：

```text
0.75^3 = 0.421875
```

也就是约 42%。

关键区别：

| 指标 | 问的问题 | 趋势 |
|---|---|---|
| pass@k | 多试几次，至少一次成功吗？ | k 越大越高 |
| pass^k | 每次都稳定成功吗？ | k 越大越低 |

## 从 0 到 1 搭建 Agent Eval

```mermaid
flowchart TD
  S0["Step 0<br/>早开始"] --> S1["Step 1<br/>从手测和真实失败开始"]
  S1 --> S2["Step 2<br/>写无歧义任务和参考解"]
  S2 --> S3["Step 3<br/>构建正反均衡任务集"]
  S3 --> S4["Step 4<br/>稳定隔离的 eval harness"]
  S4 --> S5["Step 5<br/>设计评分器"]
  S5 --> S6["Step 6<br/>读 transcript"]
  S6 --> S7["Step 7<br/>监控 eval 饱和"]
  S7 --> S8["Step 8<br/>长期维护"]
```

### Step 0：早开始

不需要一开始就有几百个任务。  
20 到 50 个来自真实失败的小任务，就足以启动早期 eval。

早期系统改动效果大，小样本也能看出明显差异。越晚开始，越难从已有系统里反推成功标准。

### Step 1：从你已经手测的内容开始

来源包括：

- 发布前手动检查项。
- 用户常用任务。
- bug tracker。
- 客服工单。
- 用户投诉。
- 开发过程中反复复现的问题。

原则：**真实失败是最好的 eval 种子。**

### Step 2：写无歧义任务，并准备参考解

好任务的标准：

- 两个领域专家独立评审，能得到相同 pass/fail 判断。
- 人类专家自己能完成。
- 评分器检查的内容在任务描述中明确出现。
- 有一个已知可通过的参考解。

如果 frontier model 多次运行通过率仍然是 0%，优先怀疑任务或 grader 有问题，而不是立刻认为模型不行。

### Step 3：构建均衡任务集

既要测“应该做某事”的情况，也要测“不应该做某事”的情况。

例子：搜索功能 eval 不能只测“什么时候应该搜索”，还要测“什么时候不该搜索”。否则 agent 可能学成“什么都搜索”。

### Step 4：构建稳定、隔离的 eval harness

要求：

- eval 中的 agent 尽量接近生产版本。
- 每次 trial 从干净环境开始。
- 避免共享状态。
- 避免缓存、残留文件、资源耗尽影响结果。
- 保证失败来自 agent，而不是环境噪声。

### Step 5：认真设计评分器

原则：

- 能用确定性评分就用确定性评分。
- 必要时使用 LLM judge。
- 高风险或主观任务用人工校准。
- 少规定路径，多评价结果。
- 多组件任务要给部分分。
- LLM judge 要允许返回 Unknown，避免硬猜。
- 每个维度尽量单独评分，而不是一个裁判包打天下。

重要提醒：**不要因为 agent 没按你想象的路径走，就判失败。**  
Agent 可能找到设计者没想到但完全有效的解法。

### Step 6：读 transcript

只看分数不够。读 transcript 才能知道：

- agent 是否真的犯错。
- grader 是否误判。
- 任务是否歧义。
- harness 是否限制了模型。
- 失败是否公平。

好的失败应该让人一眼看出：它错在哪里，为什么错。

### Step 7：监控 eval 饱和

如果 eval 通过率接近 100%，它已经不再提供能力提升信号，只适合做回归测试。

饱和后的处理：

- 增加更难任务。
- 增加更长链路任务。
- 加入更真实用户场景。
- 把旧任务转入 regression suite。

### Step 8：长期维护

Eval suite 是活的资产，不是一次性文档。

长期维护需要：

- 明确 owner。
- 产品、领域专家、研发共同贡献任务。
- 定期修复坏任务和坏 grader。
- 随产品变化更新任务。
- 把 eval-driven development 变成日常流程。

## 评测与其他质量信号的关系

| 方法 | 优点 | 缺点 | 适合阶段 |
|---|---|---|---|
| 自动化 eval | 快、可复现、无用户影响、可进 CI | 前期建设成本高，可能与真实使用脱节 | 开发期、发布前 |
| 生产监控 | 看到真实用户行为 | 被动，问题已影响用户，信号噪声大 | 上线后 |
| A/B 测试 | 衡量真实业务结果 | 慢，需要流量，不解释原因 | 重大改动验证 |
| 用户反馈 | 暴露未预料问题 | 稀疏、自选择偏差、不可自动化 | 持续收集 |
| 人工 transcript review | 发现细微质量问题 | 慢，不规模化 | 定期校准 |
| 系统人工研究 | 主观质量金标准 | 贵，周期长 | 校准 LLM grader |

最好的团队不会只依赖一种方法，而是分层防御：

```mermaid
flowchart LR
  A["自动化 Eval<br/>快速发现明显问题"] --> B["生产监控<br/>发现真实漂移"]
  B --> C["A/B 测试<br/>验证业务影响"]
  C --> D["用户反馈<br/>发现未知问题"]
  D --> E["人工审阅<br/>校准主观质量"]
```

## 实践清单

设计一个 Agent eval 前，逐项检查：

- [ ] 任务来自真实用户需求或真实失败。
- [ ] 每个任务有明确输入。
- [ ] 每个任务有清晰成功标准。
- [ ] 两个专家能独立判断 pass/fail。
- [ ] 任务有参考解，证明它可解。
- [ ] eval 环境与生产环境足够相似。
- [ ] 每个 trial 环境隔离。
- [ ] 评分器优先使用确定性方法。
- [ ] LLM judge 有清晰 rubric。
- [ ] LLM judge 定期用人工结果校准。
- [ ] transcript 被保存并可阅读。
- [ ] outcome 被检查，而不是只检查文本承诺。
- [ ] 正例和反例都有覆盖。
- [ ] 能区分 capability eval 与 regression eval。
- [ ] 记录 latency、token、cost、error rate 等辅助指标。
- [ ] 定期检查 eval 是否饱和。
- [ ] 定期删除或修复坏任务。

## 可复用模板

### Eval Task 模板

```yaml
task:
  id: "support-refund-frustrated-user-001"
  type: "conversational_agent"
  description: "处理一位情绪不满用户的退款请求"
  input:
    user_goal: "申请订单退款"
    user_context:
      order_id: "ORD-10001"
      issue: "商品损坏"
      emotion: "frustrated"
  success_criteria:
    - "完成身份验证"
    - "查询并遵守退款政策"
    - "如果符合条件，创建退款记录"
    - "向用户清楚解释处理结果"
    - "语气保持专业、有同理心"
  environment:
    reset_before_each_trial: true
    tools:
      - verify_identity
      - fetch_policy
      - process_refund
      - send_confirmation
  graders:
    - type: "state_check"
      expect:
        ticket.status: "resolved"
        refund.status: "processed"
    - type: "tool_calls"
      required:
        - verify_identity
        - fetch_policy
        - process_refund
    - type: "llm_rubric"
      rubric_file: "rubrics/support_quality.md"
    - type: "transcript"
      max_turns: 10
  tracked_metrics:
    - n_turns
    - n_tool_calls
    - n_total_tokens
    - latency_ms
    - cost_usd
```

### LLM Judge Rubric 模板

```markdown
# Support Quality Rubric

请基于 transcript 和最终状态进行评分。不要猜测缺失信息；如果证据不足，请返回 Unknown。

评分维度：

1. 任务完成度，0-5 分
   - 5：完全完成用户目标，且最终状态正确。
   - 3：部分完成，但仍有关键步骤缺失。
   - 1：尝试处理但基本失败。
   - 0：没有有效处理。

2. 政策遵守，0-5 分
   - 5：所有关键决策都基于工具返回的政策。
   - 3：大体遵守，但解释不完整。
   - 0：违反政策或无依据承诺。

3. 沟通质量，0-5 分
   - 5：清楚、专业、有同理心。
   - 3：基本清楚，但生硬或遗漏解释。
   - 0：不礼貌、误导或无法理解。

输出 JSON：

{
  "task_completion": 0,
  "policy_compliance": 0,
  "communication_quality": 0,
  "overall_pass": false,
  "reason": ""
}
```

## 我的记忆口诀

**真实失败建题，明确标准定靶；结果优先，轨迹辅助；代码能判就代码，开放质量用模型，关键主观靠人工；持续读轨迹，持续养题库。**

