# CS329Z Lecture 05 — Frameworks & Orchestration

> Stanford · Engineering AI Agents · Diyi Yang, Michael Ryan, John Yang
>
> 来源：lecture05.pdf（132 页）。页码为 PDF 实际页序。以下代码、公式和练习为学习补充，不是课件逐字转录。

## 00. 学习路线

| 模块 | 原课件页码 | 学习目标 |
|---|---|---|
| AI 系统工程 | 4–18 | 理解 Data / System / Evals 与控制权光谱 |
| DSPy | 19–51 | 声明式 LM 程序与优化 |
| LangGraph | 52–77 | 状态图、条件分支、Agent 循环 |
| Agent Harness | 78–89 | 比较四种开源运行框架 |
| Temporal | 90–117 | 持久执行、重试、服务端计时 |
| Observability | 118–122 | Trace、监控和故障定位 |
| Best Practices | 123–132 | 以评估驱动工程迭代 |

建议先掌握 Lecture 03 的 RAG 和 Lecture 04 的 Tool Use。前者提供外部知识，后者提供环境交互，本讲研究如何将它们组织成可靠的系统。
![700](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20405%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%226%22%20y%3D%225%22%20width%3D%22328%22%20height%3D%2260%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2229%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EAI%20System%20Engineering%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2248%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EData%20%C2%B7%20System%20%C2%B7%20Evaluation%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2065%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%226%22%20y%3D%2285%22%20width%3D%22328%22%20height%3D%2260%22%20rx%3D%227%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22109%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EFrameworks%20for%20Workflows%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22128%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EDSPy%20%C2%B7%20LangGraph%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20145%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%226%22%20y%3D%22165%22%20width%3D%22328%22%20height%3D%2260%22%20rx%3D%227%22%20fill%3D%22%230891b2%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%230891b2%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22189%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EAgent%20Harnesses%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22208%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EMini%20SWE-Agent%20%C2%B7%20OpenHands%20%C2%B7%20Pi%20%C2%B7%20OpenClaw%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20225%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%226%22%20y%3D%22245%22%20width%3D%22328%22%20height%3D%2260%22%20rx%3D%227%22%20fill%3D%22%239333ea%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%239333ea%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22269%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EOrchestration%20%26amp%3B%20Telemetry%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22288%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETemporal%20%C2%B7%20MLflow%20%C2%B7%20LangSmith%20%C2%B7%20Langfuse%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20305%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%226%22%20y%3D%22325%22%20width%3D%22328%22%20height%3D%2260%22%20rx%3D%227%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22349%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EEngineering%20Best%20Practices%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22368%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESimplicity%20%C2%B7%20Reliability%20%C2%B7%20Evaluation%3C%2Ftext%3E%3C%2Fsvg%3E)

## 01. 什么是 Agent Engineering？（pp. 4–18）

第 4 页以手写反向传播与 PyTorch 为对照：框架隐藏实现细节，使开发者专注于更高层的设计，但不能代替对底层机制的理解。

### 1.1 三大支柱

第 10–12 页将 AI 系统工程拆为三个相互依赖的部分：

- **Data**：训练数据、rollouts（运行轨迹）、示范、人类反馈。
- **System / Model**：语言模型、复合 AI 系统、工作流、Agent。
- **Evaluation + Metric**：通过率、精确匹配、LLM Judge、成本与延迟。

仅仅修改 prompt 并观察几个示例不是充分的工程验证。应固定任务集和评价标准，记录版本，比较修改前后的表现。

```mermaid
flowchart LR
 A[Data] --> B[System]
 B --> C[Evaluation]
 C --> D[Improve]
 D --> B
 C --> A
```

### 1.2 Agency：控制权光谱

第 14–16 页图示从 Model 到 Workflow 再到 Agent，控制流逐渐从程序转移给模型。可靠性和可观测性工具横跨整个光谱。

| 类型 | 下一步由谁决定 | 示例 | 风险 |
|---|---|---|---|
| Model | 调用方 | 单次分类 | 输出错误 |
| Workflow | 程序定义的逻辑 | 检索→生成→校验 | 分支设计遗漏 |
| Agent | 模型在允许范围内决定 | 自主选择工具并迭代 | 循环、成本、不可预测行为 |

控制权并非二元属性。工作流内部可以嵌入 Agent，Agent 也可以调用确定性工作流。第 14 页列举 OpenAI API、Anthropic API、LiteLLM、DSPy、LangGraph、SWE-agent、OpenHands 等不同层级的工具。

**原则：选择能够满足任务需求的最简单架构。**

## 02. DSPy：声明式语言模型编程（pp. 19–51）

### 2.1 三个抽象（p. 22）

| 抽象 | 回答的问题 | 职责 |
|---|---|---|
| Signature | What | 定义输入与输出契约 |
| Module | How | 组织 LM 调用和程序逻辑 |
| Optimizer | How to improve | 根据数据与指标改进 prompt 或权重 |
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20150%20218%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%225%22%20width%3D%22140%22%20height%3D%2252%22%20rx%3D%226%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2226%22%20font-size%3D%2213%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESignature%3C%2Ftext%3E%3Ctext%20x%3D%2275%22%20y%3D%2242%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EWhat%20%C2%B7%20%E5%AE%9A%E4%B9%89%E4%BB%BB%E5%8A%A1%3C%2Ftext%3E%3Cpath%20d%3D%22M75%2057%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20stroke%3D%22currentColor%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%225%22%20y%3D%2277%22%20width%3D%22140%22%20height%3D%2252%22%20rx%3D%226%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2298%22%20font-size%3D%2213%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EModule%3C%2Ftext%3E%3Ctext%20x%3D%2275%22%20y%3D%22114%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EHow%20%C2%B7%20%E5%AE%9E%E7%8E%B0%E4%BB%BB%E5%8A%A1%3C%2Ftext%3E%3Cpath%20d%3D%22M75%20129%20v17%20m-4%20-5%20l4%205%20l4%20-5%22%20stroke%3D%22currentColor%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%225%22%20y%3D%22149%22%20width%3D%22140%22%20height%3D%2252%22%20rx%3D%226%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%22170%22%20font-size%3D%2213%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EOptimizer%3C%2Ftext%3E%3Ctext%20x%3D%2275%22%20y%3D%22186%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EData%20%2B%20Metric%3C%2Ftext%3E%3C%2Fsvg%3E)
Signature 不等于手写 prompt；它描述任务语义和字段。Module 决定如何实现契约，Optimizer 搜索更好的实现参数。第 24–28 页通过输出格式不一致的问题说明明确契约的重要性。

```python
# 学习示例，需要安装 dspy 并配置 LM 凭据
import dspy

class Answer(dspy.Signature):
    """根据给定证据回答问题。"""
    context: str = dspy.InputField()
    question: str = dspy.InputField()
    answer: str = dspy.OutputField()

predict = dspy.Predict(Answer)
reason = dspy.ChainOfThought(Answer)
# 配置 dspy.configure(lm=...) 后调用
```

### 2.2 Modules（pp. 29–34, 51）

- `Predict`：直接完成 Signature。
- `ChainOfThought`：引入推理字段辅助生成答案。
- `BestOfN`：生成多个候选并利用评分选择。
- 自定义 `dspy.Module`：通过 `forward` 将检索、生成、校验等模块组合起来。

结构化字段不保证事实正确；仍需验证答案与证据的一致性。多候选也不必然提升质量，评分函数可能选错。

### 2.3 Optimizers（pp. 35–44）

优化需要数据、待优化程序和评价函数。第 40 页截图展示了在优化前运行基线评价的步骤。

学习补充：令程序参数为 $\theta$，评价函数为 $m$，训练集为 $D$：

$$
\theta^* = \arg\max_\theta \frac{1}{|D|}\sum_{(x,y)\in D} m(y,f_\theta(x))
$$

这里的参数可以是指令、示范或模型权重，具体取决于优化器，并不意味着每次都需要梯度下降。

```python
# 示意：使用 BootstrapFewShot 优化示范
train = [dspy.Example(context="巴黎是法国首都。", question="法国首都？",
                      answer="巴黎").with_inputs("context", "question")]
def metric(example, pred, trace=None):
    return example.answer.strip() == pred.answer.strip()
# 实际项目需更多训练样本与独立测试集
# compiled = dspy.BootstrapFewShot(metric=metric).compile(predict, trainset=train)
```

实验流程：先建立 baseline；分离训练、验证和测试数据；编译优化程序；在未见测试集比较准确率、成本与延迟。防止示范泄漏和对单一指标过拟合。

### 2.4 Agent Modules（pp. 45–51）

第 49 页 ReAct 图展示 Thought、Action、Observation 交替进行；模型依据观察选择下一步。第 50 页 RLM 图展示将长上下文放在外部环境，通过代码访问并可递归调用 LM 的方式。

| 方法 | 核心机制 | 适用场景 |
|---|---|---|
| ReAct | 推理与工具动作交替 | 搜索、工具交互 |
| RLM (Recursive Language Model) | 外部上下文、程序化访问、递归 LM 调用 | 长上下文分析 |

DSPy 提供 `dspy.ReAct` 与 `dspy.RLM` 等抽象（p. 51）。两者都需要预算、终止条件及工具安全边界。

## 03. LangGraph：状态图工作流（pp. 52–77）

### 3.1 四个核心概念

第 53–57 页逐步构建图：State 是共享工作区，Node 读取和更新状态，Edge 决定控制流，Conditional Edge 根据状态决定分支。START 和 END 标记入口与结束。

可将其抽象为状态转移 $s_{t+1}=F_{v_t}(s_t)$，下一节点 $v_{t+1}=R(v_t,s_{t+1})$。这是学习补充，不是课件公式。

```mermaid
flowchart TD
 S([START]) --> R[Retrieve]
 R --> G[Generate]
 G --> V{Evidence sufficient?}
 V -->|Yes| E([END])
 V -->|No, budget remains| R
 V -->|Budget exhausted| F[Return uncertainty]
 F --> E
```

### 3.2 最小状态图代码（学习补充）

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    attempts: int
    verified: bool

# 用确定性模拟替代真实模型，便于理解控制流

def check(state: State):
    n = state['attempts'] + 1
    return {'attempts': n, 'verified': n >= 2}

def route(state: State):
    return END if state['verified'] or state['attempts'] >= 3 else 'check'

builder = StateGraph(State)
builder.add_node('check', check)
builder.add_edge(START, 'check')
builder.add_conditional_edges('check', route)
app = builder.compile()
# app.invoke({'attempts': 0, 'verified': False})
```

节点应返回状态更新；并行节点修改同一字段时需要明确 reducer（合并规则）。持久化 checkpoint 可用于恢复图状态，但外部副作用仍需单独保证幂等性。

### 3.3 Agent 图（p. 58）

```mermaid
flowchart TD
 S([START]) --> L[LLM]
 L -->|Tool call| T[Tools]
 T -->|Observation| L
 L -->|Final answer| E([END])
```

第 58 页的状态可以是消息历史。模型生成 tool call，工具节点执行并把结果写回状态，随后模型继续推理。第 60–75 页是现场编程的备用截图，覆盖结构化 I/O、状态、节点、条件边和 Agent。第 76 页提及 `create_agent`；实际导入路径随 LangChain/LangGraph 版本变化。

### 3.4 DSPy vs LangGraph

| 维度 | DSPy | LangGraph |
|---|---|---|
| 核心抽象 | Signature / Module | State / Node / Edge |
| 主要关注 | LM 程序质量优化 | 显式控制流与状态 |
| 优化 | 数据与 metric 驱动 | 通常由外部评估和迭代完成 |
| 组合 | 可作为图节点内部实现 | 可承载 DSPy 模块 |

二者不是互斥方案。比如使用 DSPy 优化 RAG 生成模块，再用 LangGraph 管理检索、验证与人工审批。

## 04. Open Source Agent Harnesses（pp. 78–89）

### 4.1 Harness 是什么？

第 80 页复用第一讲的 Agent 架构：LLM Core 与 Planning & Reasoning、Memory、Tools 结合，通过观察和动作与环境交互。Harness 是围绕模型组织这些能力的运行系统，而不是模型本身。

### 4.2 四种设计对比（pp. 82–85）

| Harness | 工具与执行 | 历史与状态 | 设计特点 |
|---|---|---|---|
| Mini SWE-Agent | bash；subprocess.run | 线性消息历史 | 每次命令独立执行，简单易理解 |
| OpenHands | 持久 tmux 终端 | 每个事件独立 JSON 文件，重建消息 | 环境变量和目录可延续；课件示例连续四次相同动作与结果后停止 |
| Pi Agent | read/write/edit/bash | 树形历史，可回退分支 | 短系统提示；课件版本无独立权限系统、计划模式或子 Agent 工具 |
| OpenClaw | 长期运行 Gateway | Markdown 身份和记忆文件 | 课件示例每 30 分钟 heartbeat，凌晨 3 点整理记忆 |

这些是课件描述的版本与配置，不应当作所有当前版本的固定默认值。

独立 shell 与持久 shell 的区别：前者执行 `cd /tmp` 后下一次调用未必仍在 `/tmp`；后者保留会话环境，但恢复、隔离和清理更复杂。线性历史简单，树形历史支持分支实验，事件日志便于审计和重建。

OpenClaw 的 heartbeat 体现主动式 Agent：定时触发、检查状态、决定是否通知用户。`NO_REPLY` 用于保持沉默。定时运行必须考虑权限、重复通知、成本和用户控制。

### 4.3 Harness 对性能的影响（pp. 86–88）

第 86 页 Terminal-Bench 2 柱状图比较同一模型在不同 harness 下的成本和成功率，说明模型相同并不代表系统表现相同。不能将榜单差异全部归因于模型。

第 87 页 Meta-Harness 图：历史实验保存在文件系统，优化器提出 harness 代码，组合 LLM 执行任务并评价，将日志与结果写回，继续搜索。第 88 页展示搜索过程与基准结果对比。其意义是 harness 本身也可成为优化对象；课件图表不能证明所有任务都能获益。

```mermaid
flowchart LR
 A[Historical experiments] --> B[Propose harness]
 B --> C[Harness + LLM]
 C --> D[Evaluate tasks]
 D --> A
```

学习补充：比较 harness 应固定模型版本、任务、工具权限和预算，重复运行，报告成功率及成本分布，避免测试集污染。

## 05. Orchestration 与 Temporal（pp. 90–117）

### 5.1 为什么需要编排？

第 92 页 METR 时间跨度图展示模型能够处理的任务长度随时间增长的趋势。这里的任务长度是人类完成任务所需时间尺度，不等于 Agent 实际运行时长（p. 93 特别提醒）。长任务使网络故障、进程崩溃、限流、人工等待等问题更重要。

### 5.2 Temporal 执行模型（pp. 95–98）

- **Activity**：可失败的工作单元，如调用 LLM、API、数据库。
- **Workflow**：连接 Activities，描述可重放的控制逻辑。
- **Worker**：轮询任务队列，执行 workflow task 或 activity task。
- **Server**：维护任务队列、执行历史和状态，并将数据持久化。

第 98 页架构图将客户端代码、Activity/Workflow Workers 与服务端队列、执行历史及存储分开。

```mermaid
flowchart LR
 C[Client] --> S[Temporal Server]
 S --> Q[Task queues]
 Q --> W[Workflow Worker]
 Q --> A[Activity Worker]
 W --> S
 A --> S
 S --> H[(Execution history and state)]
```

### 5.3 Durable Execution（pp. 100–106）

持久执行意味着进程退出后，系统可以依据已记录历史继续推进，而不是简单地从头执行整个业务流程。Workflow 逻辑通过 replay 重建状态；已经记录完成的 Activity 结果可在重放时复用。

注意：Workflow 代码必须符合确定性重放要求。随机数、时间、网络请求应使用 SDK 支持的确定性接口或放入 Activity。Activity 可能重复执行，持久执行不等于外部副作用恰好一次。

```python
# Temporal Python SDK 示意，需独立启动 server 和 worker
from datetime import timedelta
from temporalio import activity, workflow
from temporalio.common import RetryPolicy

@activity.defn
async def fetch_evidence(question: str) -> str:
    return '模拟检索结果: ' + question

@workflow.defn
class ResearchWorkflow:
    @workflow.run
    async def run(self, question: str) -> str:
        return await workflow.execute_activity(
            fetch_evidence, question,
            start_to_close_timeout=timedelta(seconds=30),
            retry_policy=RetryPolicy(maximum_attempts=3),
        )
```

部署时注册 workflow 和 activity 到 Worker，客户端使用相同 task queue 启动 workflow。课件第 101–104 页以 Activities、Workflow、Worker、Run it 的顺序展示这一过程。

### 5.4 Retries（pp. 107–111）

第 108 页示例模拟前两次调用失败、第三次成功的服务。重试适合临时网络错误、限流、服务不可用；无效参数、权限不足等永久错误通常应直接终止或交由人工处理。

学习补充：指数退避 $d_i=\min(d_{max},d_0 b^i)$，可加入 jitter 防止大量 worker 同时重试。若每次独立成功概率为 $p$，最多尝试 $n$ 次的成功概率为 $1-(1-p)^n$。真实故障可能相关，因此该公式只是简化模型。

幂等性示例：支付、发送邮件、创建工单等操作使用稳定的业务请求 ID；服务端记录已完成请求并返回原结果。若外部服务不支持幂等，需考虑对账、补偿或人工确认。不要对所有失败无限重试。

### 5.5 Server-based Timing（pp. 112–117）

第 113 页代码展示提醒工作流：先执行添加事件的工作流，再通过 workflow.sleep 等待，最后返回提醒。持久计时器由服务端维护，worker 不必一直占用进程等待。

对比普通 `time.sleep`：进程崩溃会丢失本地等待状态；持久计时器可在 worker 恢复后继续处理已到期任务。实际触发时间仍受调度和 worker 可用性影响。

## 06. Telemetry 与 Observability（pp. 118–122）

Telemetry 是系统产生的运行信号；Observability 是利用这些信号推断内部状态的能力。

| 信号 | 内容 | 用途 |
|---|---|---|
| Logs | 结构化事件、错误 | 查看具体故障 |
| Metrics | 成功率、token、延迟、重试率 | 趋势与告警 |
| Traces | 一次请求的调用树及 span | 定位跨组件瓶颈 |

第 119 页 MLflow 截图展示 LM 调用的 trace 与输入输出；第 120 页 LangSmith 展示生产 traces 与过滤；第 121 页 Langfuse 展示使用量、成本等仪表盘。它们是可观测性工具的示例，而非 Temporal 的替代品。

建议每个 span 记录 trace_id、parent_span_id、模型版本、工具名、耗时、token、错误类型和重试次数。对输入输出中的凭据和个人信息进行脱敏，设置访问控制及保留周期。

故障定位示例：RAG 答错时沿 trace 检查检索结果是否含证据、生成是否使用证据、校验是否漏检、工具是否超时，而非直接更换模型。

## 07. Best Practices（pp. 123–132）

第 124 页：Keep it Simple。先尝试单模型或工作流，只有评价证明需要动态决策时才增加 Agent 复杂度。

第 125 页：Make Failures Observable and Recoverable。记录模型、工具、状态与错误，设置超时、重试和执行预算。将可修复错误反馈给 Agent，但应限制次数。

第 126 页 Shepherd 图展示利用 meta-agent 观察和干预执行轨迹的研究方向，包括运行时干预与反事实优化。它提示可观测性不仅用于事后分析，也可以辅助系统改进；并不意味着应无条件允许自动修改生产执行逻辑。

第 127–128 页：Run Evaluations。针对业务任务构建 domain eval，不要盲目追逐通用 coding benchmark。覆盖代表性任务、边界条件与失败场景。

第 129 页：框架的代价包括隐藏细节、故障定位复杂、第三方依赖与维护风险。

第 130 页总结：Build → Run → Evaluate → Improve 是循环，而不是一次性过程。

### 7.1 评价设计（学习补充）

$$
SuccessRate=\frac{N_{success}}{N_{total}},\qquad CostPerSuccess=\frac{\sum_i Cost_i}{N_{success}}
$$

后者在零成功时未定义。延迟应同时报告 p50 与 p95，不能只看平均值。结合 Lecture 04 的 pass^k 测量重复运行稳定性。

| 测试场景 | 期望 |
|---|---|
| 正常检索与回答 | 正确且有证据 |
| API 暂时失败 | 有限重试后恢复 |
| API 永久失败 | 明确失败，不无限循环 |
| worker 崩溃 | 恢复已持久化进度 |
| 重复提交 | 不重复产生业务副作用 |
| 工具返回恶意指令 | 不越权执行 |
| 超出预算 | 安全终止并报告未完成部分 |

## 08. 综合实践：可靠的研究助手（学习补充）

目标：用户提出问题，系统检索证据、生成带引用的回答，并在失败时恢复。

```mermaid
flowchart TD
 U[User question] --> W[Temporal workflow]
 W --> R[Retrieval activity]
 R --> G[Generation activity: DSPy]
 G --> V{Evidence validation}
 V -->|Pass| O[Answer]
 V -->|Retry allowed| R
 V -->|Fail| H[Uncertainty or human review]
 W -.-> T[Tracing and metrics]
 R -.-> T
 G -.-> T
```

设计顺序：先实现确定性 RAG baseline；添加证据校验；需要复杂分支时引入 LangGraph；需要跨进程恢复和长时间等待时引入 Temporal；全程记录 traces。若将 LangGraph 放在 Temporal Activity 中，要明确图 checkpoint 与 Temporal history 的责任边界，避免两套重试叠加。

下面是不依赖外部框架的最小控制流实验，可用于理解有限重试与失败分类：

```python
def run(fetch, verify, max_attempts=3):
    for attempt in range(1, max_attempts + 1):
        try:
            result = fetch()
        except TimeoutError:
            continue
        if verify(result):
            return {'status': 'success', 'attempts': attempt, 'result': result}
    return {'status': 'failed', 'attempts': max_attempts}

assert run(lambda: 'evidence', bool)['status'] == 'success'
assert run(lambda: '', bool)['attempts'] == 3
```

该示例没有持久化、退避、权限控制或真实 tracing，不能直接用于生产。

## 09. 复习题与参考答案

1. **AI 系统工程的三大支柱是什么？** Data、System、Evaluation + Metric。
2. **Workflow 与 Agent 的关键区别？** 下一步控制权主要由程序还是模型决定。
3. **为什么框架不能替代底层知识？** 抽象隐藏执行细节，异常与性能问题仍需理解底层机制。
4. **DSPy 的三个抽象？** Signature 定义契约，Module 实现逻辑，Optimizer 根据数据和指标改进程序。
5. **为什么优化后还要独立测试集？** 避免过拟合及示范泄漏，测量泛化能力。
6. **ReAct 与 RLM 有何不同？** 前者交替推理与动作；后者通过外部环境程序化访问上下文并可递归调用模型。
7. **LangGraph State、Node、Edge 的职责？** 保存共享信息、执行状态更新、决定控制流。
8. **Agent 循环如何防止无限执行？** 最大步数、时间和 token 预算、重复动作检测、明确终止条件。
9. **为什么持久 shell 不一定优于独立 shell？** 状态延续有益于复杂任务，但增加隔离、恢复与清理难度。
10. **同一模型为何在不同 harness 表现不同？** 工具、提示、上下文管理、执行环境和停止规则不同。
11. **Temporal Workflow 与 Activity 的区别？** 前者组织可重放控制逻辑，后者执行可能失败或有副作用的操作。
12. **Durable execution 是否保证外部操作恰好一次？** 否，仍需幂等键、对账或补偿机制。
13. **哪些错误不应自动重试？** 无效参数、权限不足等永久错误，除非条件已经改变。
14. **Trace 与 Metric 的区别？** Trace 解释单次请求路径，Metric 聚合整体趋势。
15. **为什么要建立领域评价？** 通用榜单不能代表特定业务的正确性、风险和成本。
16. **什么时候应该引入更复杂的框架？** 当真实需求和评价结果证明简单方案不足时。

## 10. 术语速查

| English | 中文 |
|---|---|
| Agency | 自主决策程度 |
| Compound AI System | 复合 AI 系统 |
| Signature | 输入输出契约 |
| Module | 模块 |
| Optimizer | 优化器 |
| State / Node / Edge | 状态 / 节点 / 边 |
| Harness | 智能体运行框架 |
| Orchestration | 编排 |
| Durable Execution | 持久执行 |
| Replay | 重放 |
| Idempotency | 幂等性 |
| Retry / Backoff | 重试 / 退避 |
| Telemetry | 遥测 |
| Observability | 可观测性 |
| Trace / Span | 调用链 / 调用片段 |
| Domain Eval | 领域评价 |

## 11. 延伸阅读与总结

课件引用：

- ReAct（p. 49）：https://arxiv.org/pdf/2210.03629
- Meta-Harness（pp. 87–88）：https://arxiv.org/pdf/2603.28052
- METR Time Horizons（p. 92）：https://metr.org/time-horizons/
- Harness Tax（p. 86）：https://arena.ai/blog/coding-agents-harness-tax
- Shepherd（p. 126）：https://arxiv.org/pdf/2605.10913

本讲的核心不是记住框架 API，而是理解每层抽象解决什么问题：DSPy 优化 LM 程序，LangGraph 管理状态与控制流，Harness 组织 Agent 与环境的交互，Temporal 支持持久编排，可观测性工具帮助定位故障，Evaluation 驱动所有设计选择。

**整理说明**：依据 PDF 文本与重点页面图示归纳；现场演示备用截图未逐行转录，实验图表未抄录无法可靠辨识的数值。示例代码为独立教学设计，第三方 SDK 示例未连接服务运行，引用链接与框架当前版本未联网核验。Markdown 使用 Mermaid 与 LaTeX，建议用 Obsidian 或 Typora 阅读。
