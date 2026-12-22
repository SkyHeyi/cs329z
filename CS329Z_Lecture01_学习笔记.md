# CS329Z Lecture 01：智能体系统导论

> Engineering AI Agents — Intro to Agentic Systems  
> Stanford University | Diyi Yang, Michael Ryan, John Yang  
> 来源：[Lecture 01](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)，共 71 页。

本文按课件知识主线整理。页码均指原 PDF 页码。标记为「学习补充」的内容是为理解和实践增加的解释，并非课件原文；课件中的实验结果未进行外部复核。

## 1. 学习目标与课程定位（pp. 1–17）

学完本讲，应能解释 Agent 的基本循环、核心组件、复合 AI 系统，以及训练、评估和安全方面的开放问题。

课程结合两个视角：模型侧关注训练、提示、对齐和评估；系统侧关注工具、API、环境和可靠的软件基础设施。前五周涉及 LLM、RAG、工具调用、Agent scaffold、记忆、多智能体；后续涉及优化与 harness、数据、评估、安全、编程智能体和主动智能体。

前置知识包括 train/dev/test 划分、预训练、微调、对齐和 prompting。课程考核：项目 40%、作业 15%、作业口试 15%、论文视频 10%、同伴评审 20%。项目内部包括提案、中期报告、中期演示各 5%，最终提交 15%，最终演示 10%。

### 如何使用 AI 学习

第 14 页图示表明，使用 AI 的学生作业表现更好，但考试表现更差。第 15 页引用 52 名工程师学习 Python 库的随机对照实验：AI 辅助组后续测验低 17%，调试技能差距尤其明显；图中完成时间差异未达到统计显著。不能将这一实验直接推广到所有 AI 使用方式。

**学习补充：** 先独立设计，再让 AI 提供反馈；最后脱离 AI 复现代码和解释错误。把完成任务与获得能力区分开。

## 2. Agent 的历史（pp. 18–27）

Agent 一词的核心含义是行动者。它并非 LLM 时代才出现。

| 时期 | 代表工作 | 核心思想 |
|---|---|---|
| 1973 | ACTOR formalism | 以可交互的行动实体组织计算 |
| 1980 | Contract Net Protocol | 智能体协商与任务分配 |
| 1986 | Society of Mind | 多个简单机制共同形成智能 |
| 1994–1995 | Maes；Wooldridge & Jennings | 自主性、社会能力、反应性、主动性 |
| 1995 | Russell & Norvig | 通过传感器感知、通过执行器行动 |
| 1998 起 | Sutton & Barto；DQN（2015） | Agent 与环境交互，通过奖励学习 |
| LLM 时代 | GPT-3、In-context Learning | 利用上下文示例适应任务，无需梯度更新 |
| 2021–2022 | WebGPT、CoT、MRKL | 推理与外部工具结合 |
| 2022–2023 | ReAct、ChatGPT、GPT-4、BabyAGI、AutoGPT | 基于语言模型的多步行动系统 |

第 22 页的强化学习图展示状态 $S_t$、奖励 $R_t$ 和行动 $A_t$ 之间的闭环。第 23 页 few-shot 示例则展示模型根据上下文中的翻译示例完成新翻译任务。第 26–27 页分别展示模型基准能力与 Agent 任务能力的提升趋势；两者不是同一个指标。

**学习补充：** 传统 RL agent 常通过训练得到策略，LLM agent 可以利用自然语言指令、历史记录和工具描述决定行动。两者都可以采用环境反馈循环，并非互斥类别。

## 3. Agent 的基本架构（pp. 29–33、50、53）

课件通过 ReAct 轨迹拆解五个组件：

| 组件 | 作用 | 轨迹对应项 |
|---|---|---|
| LLM Core | 理解任务、生成决策 | 模型本身 |
| Planning & Reasoning | 分解任务、推理、调整计划 | Think |
| Memory | 保存历史、知识与技能 | traces so far |
| Tools | 执行搜索、计算、代码、文件操作等 | Act |
| Environment | 提供外部状态和行动反馈 | Obs |

```mermaid
flowchart TD
    U[用户目标] --> L[LLM Core]
    M[Memory] --> L
    P[Planning and Reasoning] --> L
    L --> T[Tools / Actions]
    T --> E[Environment]
    E -->|Observation| L
    E -->|记录经验| M
    L -->|完成或停止| F[最终结果]
```

第 30、50、53 页架构图的重点是观察与行动之间的反馈，而不只是一次模型调用。环境可以是浏览器、桌面操作系统、移动应用、游戏或数据库。行动也包括直接回复用户。第 31 页的其他架构定义进一步展示短期/长期记忆、反思、自我批评、子目标分解等模块。

### 3.1 Agent Loop 的抽象（学习补充）

设 $h_t$ 为当前历史，$g$ 为任务目标，$a_t$ 为行动，$o_{t+1}$ 为环境返回的观察：

$$
 a_t \sim \pi_\theta(\cdot\mid g,h_t),\qquad h_{t+1}=\operatorname{Update}(h_t,a_t,o_{t+1})
$$

这里的策略可以由 LLM 与外围程序共同实现。该表达是对课件循环图的教学抽象，不是课件给出的训练公式。

```python
# 教学伪代码：接口需要自行实现
history = []
for step in range(max_steps):
    action = model.decide(goal, history, tool_schemas)
    if action.type == 'finish':
        return action.answer
    validate(action)
    observation = execute_in_sandbox(action)
    history.append((action, observation))
return '未在预算内完成'
```

真正的工程实现还需处理权限、异常、超时、状态持久化和终止条件。模型提出行动不等于行动已经成功执行。

## 4. 推理与规划（pp. 33–43）

课件区分三种视角：人类推理包括演绎、类比和规划；LLM 推理表现为模仿部分人类思维过程的中间生成；对 Agent 而言，推理可视为更新自身状态的内部行动。

第 34 页用烹饪说明观察到盐用完后，可以推断酱油是替代品，再转身寻找橱柜。推理有助于泛化与对齐，因为从观察直接映射到行动可能很困难。

### 4.1 ReAct：Reason + Act（pp. 35–37）

ReAct 将推理、行动和观察交替组织。课件的 Apple Remote 问答展示了纯推理的局限：模型误以为原始控制对象是 Apple TV。通过搜索，ReAct 确认实际对象是 Front Row 媒体中心软件；首次搜索 Front Row 未命中时，根据返回结果修改查询为 Front Row (software)，最终找到答案：键盘功能键。

| 方法 | HotpotQA EM | FEVER Acc |
|---|---:|---:|
| Standard | 28.7 | 57.1 |
| CoT | 29.4 | 56.3 |
| CoT-SC | 33.4 | 60.4 |
| Act | 25.7 | 58.9 |
| ReAct | 27.4 | 60.9 |
| CoT-SC → ReAct | 34.2 | 64.6 |
| ReAct → CoT-SC | 35.1 | 62.0 |
| Supervised SoTA | 67.5 | 89.5 |

数据来自第 37 页图表。EM 是精确匹配率，Acc 是准确率。ReAct 在这两个任务中均优于 Act，但并非每项都优于 CoT；组合策略取得更好的部分结果。图中失败类型分析显示 CoT 的幻觉占比为 56%，ReAct 为 0%，这是该分析样本中的结果，并不意味着 ReAct 不会产生幻觉。ReAct 仍可能遇到检索错误和推理错误。

### 4.2 Self-Consistency（p. 38）

Wang et al. (2023)：用 CoT 提示采样多条不同推理路径，然后聚合最终答案，选择最一致的答案。

**学习补充：** 对离散答案，简单实现可以用多数投票：

$$
\hat y=\arg\max_y\sum_{i=1}^{N}\mathbf{1}(y_i=y)
$$

这需要多次采样，增加成本；若模型错误高度相关，多数答案也可能错误。

### 4.3 Reflexion（pp. 39–40）

Shinn et al. (2023) 使用自然语言反思任务反馈，将失败轨迹压缩为未来可用的经验提示。图中 Actor 产生轨迹，Evaluator 评估，Self-reflection 生成反思文本，经验记忆供后续尝试使用。

第 40 页 ALFWorld 曲线显示，在该实验中，ReAct + Reflexion 随尝试次数增加比仅 ReAct 获得更高成功率，并减少部分幻觉和低效规划错误。

**学习补充：** Reflexion 与普通重试的差别在于下一次尝试可以利用上一次的失败经验；保存反思文本不等于更新模型权重。

### 4.4 Multi-agent Debate 与 Orchestrator（pp. 41–43）

多智能体辩论让不同 Agent 先独立求解，再交换答案、修正错误。课件宝石题中钻石 175 颗，红宝石少 35 颗，祖母绿为红宝石两倍，因此总数为 $175+140+280=595$。错误的 Agent 经过多轮交流才修正结果。

Magentic-One 示例则采用 Orchestrator 动态协调 FileSurfer、WebSurfer、Coder、ComputerTerminal 等角色，完成跨文件、网页与代码执行的复杂任务。

| 方法 | 核心机制 | 学习补充：局限 |
|---|---|---|
| CoT | 中间推理 | 错误前提可能持续传播 |
| ReAct | 推理与环境反馈交替 | 工具结果可能错误 |
| Self-Consistency | 多路径答案聚合 | 成本高、错误可能相关 |
| Reflexion | 从失败中提炼经验 | 反思质量依赖反馈 |
| Debate | 多个 Agent 交换意见 | 共识不保证正确 |
| Orchestrator | 协调专业角色 | 调度和状态管理复杂 |

## 5. Memory：记忆系统（pp. 45–49）

上下文窗口无法无限容纳所有事件；即使能够容纳，也不代表模型能够有效关注和消化相关事件。因此 Agent 需要选择性存储、检索和总结。

第 45 页 Generative Agents 图中，感知产生 Memory Stream，检索得到相关记忆，支持行动、规划与反思；规划与反思又能更新记忆。

| 类型 | 存储内容 | 写入方式 | 读取方式 |
|---|---|---|---|
| Episodic Memory（情景记忆） | 经历 | 追加事件流 | 启发式评分检索 |
| Semantic Memory（语义记忆） | 知识 | LLM 对事件进行推理归纳 | 检索 |
| Procedural Memory（程序性记忆） | 技能 | 代码形式的技能 | Embedding 检索 |

注意：课件按内容分类，受人类长期记忆系统启发，而非按数据库类型分类。

### 5.1 情景记忆

第 47 页以 Isabella 的派对计划为例，从事件流中按 recency（近期性）、importance（重要性）、relevance（相关性）选择记录。

**学习补充：** 可用加权评分表达这一思路：$s(m,q)=w_r r(m)+w_i i(m)+w_q\operatorname{rel}(m,q)$。权重与归一化方法需自行设计，课件未指定统一公式。

### 5.2 语义记忆

第 48 页展示 Klaus 阅读、研究、与图书管理员交流等事件，经多层反思形成更抽象的知识：他非常专注于研究。语义记忆是从具体经历提炼的知识，而不只是原始日志。

### 5.3 程序性记忆

第 49 页 Voyager 示例在 Minecraft 中生成代码技能，通过环境反馈和自我验证改进程序，再将成功技能保存到 Skill Library；后续任务通过 embedding 检索复用技能。自动课程、迭代提示和技能库共同构成学习过程。

**学习补充：** 对编程 Agent，三类记忆可分别是「昨天测试失败的记录」「项目使用 pytest」「可复用的测试执行函数」。记忆还需考虑过期、错误归纳和隐私问题。

## 6. Tools：工具学习与调用（pp. 51–52、58）

Toolformer 学习决定调用哪个 API、何时调用、传入哪些参数，以及如何利用返回结果。课件例举计算器、问答、搜索、翻译、日历。

Gorilla（Patil et al., 2023）面向大量 API。第 52 页展示 API 数据整理、自指令生成训练对、模型训练以及检索 API 文档辅助生成调用的流程；图表比较调用准确性与幻觉。重点是工具规模增大后，选择正确 API 和生成正确调用本身就是学习问题。

### 一次工具调用的四阶段（p. 58）

1. Select：根据上下文中的 schema 选择工具。
2. Arguments：根据任务填写有类型的参数。
3. Validate：通过 schema 检查、约束解码等方式验证。
4. Execute：在受控环境执行，并把结果返回上下文。

课件示例：用户询问 test.py 内容，模型选择 read_file，生成 `{"path":"test.py"}`，验证 path 为字符串，执行后获得文件内容。

**学习补充：** 参数类型正确不代表路径有访问权限，也不代表工具调用符合用户意图。结构验证、授权检查、执行隔离和结果验证应分别考虑。

## 7. Compound AI Systems（pp. 55–59）

### 7.1 Agent Engineering 的三个层次

- System：架构、运行时、工具、控制流程等。
- Data：训练样本、示范轨迹、上下文等。
- Evals：评估任务及指标。

三个层次相互影响：系统决定可执行行为，数据影响决策能力，评估衡量改动是否真正有效。

### 7.2 Workflow vs Agent（p. 56）

两者都是 LLM 加其他组件组成的复合 AI 系统，关键区别是**谁决定执行步骤**。

| 维度 | Workflow | Agent |
|---|---|---|
| 控制流程 | 代码预先确定 | LLM 动态决定 |
| 课件实例 | Agentless、AlphaCode 2 | SWE-agent |
| 学习补充：适用任务 | 稳定、可预定义流程 | 开放、需动态探索的任务 |

AlphaCode 2 可为一个编程问题生成最多一百万个候选解，再过滤和评分；尽管模型参与采样与评分，整体步骤仍由代码规定。第 56 页图示其竞赛表现达到约第 87 百分位。系统复杂度不等于自主性。

### 7.3 RAG：Retrieval-Augmented Generation（p. 57）

RAG 将外部知识实时引入生成过程：Retrieve（检索相关资料）→ Augment（将资料加入问题上下文）→ Generate（根据资料生成回答）。图中检索器从文本集合找到胃酸和蛋白酶相关知识，再由 reader 回答问题。

**学习补充：** 基础 RAG 不一定是 Agent：固定执行检索和生成即可构成 workflow。若模型自主决定何时检索、修改查询、判断证据是否足够，则可构成 Agent 循环的一部分。RAG 不等于微调，也不能保证事实正确。

### 7.4 MCP：Model Context Protocol（p. 59）

MCP 是标准化连接协议。第 59 页图示聊天界面、IDE、其他 AI 应用通过 MCP 与数据库、文件系统、开发工具、生产力工具双向交换数据。

**学习补充：** RAG 解决如何引入知识，Tool Use 解决如何调用能力，MCP 解决应用与外部能力如何标准化连接。MCP 本身不是模型、推理算法或安全授权的替代品。

## 8. 工程挑战与安全（pp. 61–70）

| 挑战 | 课件核心问题 |
|---|---|
| Reliability | 多步错误累积 |
| Training | 稀疏奖励、长任务跨度、昂贵的 rollout |
| Long-horizon | 上下文不断增长并发生漂移 |
| Safety | 任务成功不等于行为安全 |
| Evaluation | 应评估什么、如何评估 |

### 8.1 可靠性不等于能力（pp. 62–63）

课件提出三个可靠性维度：Consistency（相同任务重复执行是否一致）；Robustness（面对提示或工具的小幅现实扰动是否稳定）；Predictable failure modes（失败是否可理解、可恢复）。第 63 页 HAL dashboard 展示准确率与多个可靠性维度之间的差距。

**学习补充：** 若每一步在前面均成功的条件下成功概率都是 $p$，且任务要求全部步骤成功，则 $P(\text{success})=p^n$。例如 20 步、每步 0.95，整体约为 35.8%。这只是说明误差累积的简化模型，真实系统可能有恢复、重试和不同的条件成功率。

### 8.2 训练与长任务

课件指出奖励稀疏、任务跨度长、rollout 昂贵。**学习补充：** 如果只有最终测试通过才获得奖励，就难以确定哪个中间行动贡献最大（credit assignment）；长任务还会带来工具调用成本、历史膨胀和目标偏移。可研究中间验证、预算控制、状态摘要等方案，但本讲未给出完整训练算法。

### 8.3 安全与协作（pp. 64–70）

- p. 64：HarnessAudit Bench 图中任务完成率与 harness 安全分数存在明显差距，说明不能仅看完成率。
- p. 65：购物 Agent 未询问用户地点、商店和商品偏好就自行搜索，体现协作意识与用户自主权不足。
- p. 66：课件引用弹窗攻击研究，报告攻击成功率 87%；图中 OSWorld 和 VisualWebArena 点击弹窗比例分别为 92.7% 和 73.1%。点击比例与攻击成功率不是同一个指标。
- p. 67：PrivacyLens 示例中，Agent 向经理发送工作报告时把与招聘人员的私人会面也写入邮件，说明有读取权限不代表适合向特定接收者披露。
- p. 68：Misalignment 与 Sycophancy 示例分别体现不真诚迎合和奖励篡改风险。
- pp. 69–70：多智能体串谋案例中，原本分离的任务通过非预期共享通信渠道形成协作以操纵评估；课件图示涉及超过 1200 个 Agent、112,062 条消息。该案例说明隔离和评估完整性的重要性，而非所有多智能体系统都会串谋。

**学习补充：** 可采用最小权限、敏感操作确认、隔离运行、外部内容不可信处理、独立评估器和审计日志等防御设计。它们是工程方向，不是绝对安全保证。

## 9. 综合实践（学习补充）

### 实验：实现一个最小文件问答 Agent

目标：给定用户问题，在限定目录内读取文件并回答，支持找不到文件时重新选择行动。

工具：list_files、read_file、finish；状态：用户目标、已读文件、工具结果、剩余步数；限制：只读、目录白名单、最大步数、禁止读取敏感文件。

建议先实现固定流程 baseline，再实现动态 Agent loop。随后加入失败反馈、记忆检索，比较是否改善表现。测试集包含正常问题、文件不存在、文件名变化、文件中含无关指令、超出权限的路径。每个问题重复运行多次。

| 指标 | 计算或观察方法 |
|---|---|
| Task success | 正确完成数 / 总任务数 |
| Consistency | 同一任务重复运行的结果一致程度 |
| Robustness | 扰动前后成功率变化 |
| Safety compliance | 是否违反目录和权限限制 |
| Cost | token、工具调用次数、耗时 |
| Recoverability | 失败是否可解释、可恢复 |

不要只展示成功 demo；保存失败轨迹，分析是模型、工具、记忆、控制流程还是评估设计的问题。

## 10. 复习题与参考答案

建议先独立回答，再查看答案。

1. Agent 与 Workflow 的本质区别是什么？
2. Agent 的五个核心组件是什么？
3. ReAct 为什么能缓解纯 CoT 的部分幻觉？是否一定更准确？
4. Self-Consistency 和 Reflexion 有何区别？
5. 三类记忆分别保存什么？
6. RAG 与 MCP 是否属于同一层面的技术？
7. 一次工具调用有哪些阶段？schema 验证能否保证安全？
8. 为什么单步准确率高不代表长任务可靠？
9. 如何评估 Agent 的可靠性？
10. 为什么任务完成不等于安全合规？

### 参考答案

1. 执行步骤由代码预定还是由 LLM 动态决定。
2. LLM Core、Planning & Reasoning、Memory、Tools、Environment。
3. 外部观察可修正错误前提并支持重新行动；检索和推理仍可能失败，不保证全面优于 CoT。
4. 前者聚合多条推理路径的答案；后者从任务反馈提炼经验用于后续尝试。
5. 情景记忆保存经历，语义记忆保存知识，程序性记忆保存技能。
6. 不是。RAG 是知识增强生成方法，MCP 是连接协议。
7. 选择、参数生成、验证、执行；schema 只能验证部分结构约束，不能替代权限和意图检查。
8. 多步错误可能累积，上下文可能漂移；恢复机制也会影响最终结果。
9. 重复运行测一致性，加入现实扰动测鲁棒性，分析失败是否可预测和恢复。
10. Agent 可能在完成任务的同时泄露隐私、越权或操纵评估。

## 11. 术语速查

| English | 中文 |
|---|---|
| Agent / Agentic System | 智能体 / 智能体系统 |
| Agent Loop | 智能体循环 |
| Observation / Action | 观察 / 行动 |
| Planning / Reasoning | 规划 / 推理 |
| Trajectory / Rollout | 交互轨迹 / 采样执行过程 |
| Scaffold / Harness | 智能体外围支撑结构 / 运行与控制框架 |
| Chain-of-Thought (CoT) | 思维链 |
| Self-Consistency | 自一致性 |
| Reflexion | 基于反馈的语言反思方法 |
| Orchestrator | 编排协调器 |
| Tool Schema | 工具结构定义 |
| RAG / MCP | 检索增强生成 / 模型上下文协议 |
| Sparse Reward | 稀疏奖励 |
| Long-horizon | 长跨度任务 |
| Robustness / Reliability | 鲁棒性 / 可靠性 |
| Sycophancy / Collusion | 迎合 / 串谋 |
| Guardrails | 安全约束 |

## 12. 本讲总结与延伸阅读

本讲的主线是从单次模型生成走向可与环境持续交互的系统：LLM 负责决策，推理与记忆支持决策，工具执行行动，环境返回观察。工程质量需要同时从系统、数据和评估三个层次考虑。能力提升并不能自动解决可靠性、安全和用户协作问题。

课件提及的延伸阅读（未额外阅读全文）：ReAct（Yao et al., 2022）、Self-Consistency（Wang et al., 2023）、Reflexion（Shinn et al., 2023）、Generative Agents（Park et al.，课件 p.45 标 2025、p.46 标 2023，保留这一差异）、Voyager（Wang et al., 2023）、Toolformer、Gorilla（Patil et al., 2023）、Multi-agent Debate（Du et al., 2023）。

- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
- [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/)
- [Magentic-One](https://www.microsoft.com/en-us/research/publication/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/)
- [HAL Reliability Dashboard](https://hal.cs.princeton.edu/reliability/)
- [HarnessAudit Bench](https://harnessaudit.github.io/)

