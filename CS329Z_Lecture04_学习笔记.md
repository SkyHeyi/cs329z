# CS329Z Lecture 04 — Tool Use 工具调用

> Stanford · Engineering AI Agents · Diyi Yang  
> 来源：lecture04.pdf，共 68 页。本文页码均为 PDF 实际页序，而非幻灯片印刷编号。  
> 学习方式：中文解释 + 英文术语 + 公式推导 + 工程实践。标注「学习补充」的内容为教学扩展，并非课件原文。

## 00. 学习路线

| 模块                        | PDF 页码     |   建议时间 |
| ------------------------- | ---------- | -----: |
| RAG 局限与工具动机               | 4–20       | 35 min |
| Toolformer                | 22–31      | 50 min |
| ToolkenGPT                | 32–35      | 25 min |
| ToolLLM 与 Gorilla         | 37–45      | 40 min |
| REST、Function Calling、MCP | 47–56      | 60 min |
| BFCL、ToolBench、τ-bench    | 58–66      | 50 min |
| 失败模式、实践与复习                | 67–68、学习补充 | 60 min |

学完应能解释工具调用的训练机制、实现一个带参数校验的工具执行循环、区分接口层与模型层，并设计衡量多轮 Agent 可靠性的实验。
![700](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20402%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%22324%22%20height%3D%2260%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2232%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EWhy%20Tools%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2251%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E7%9F%A5%E8%AF%86%E5%B1%80%E9%99%90%20%C2%B7%20%E8%AE%A1%E7%AE%97%E5%B1%80%E9%99%90%20%C2%B7%20%E7%8E%AF%E5%A2%83%E4%BA%A4%E4%BA%92%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2068%20v18%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2288%22%20width%3D%22324%22%20height%3D%2260%22%20rx%3D%228%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22112%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ELearning%20to%20Use%20Tools%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22131%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EToolformer%20%C2%B7%20ToolkenGPT%20%C2%B7%20ToolLLM%20%C2%B7%20Gorilla%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20148%20v18%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22168%22%20width%3D%22324%22%20height%3D%2260%22%20rx%3D%228%22%20fill%3D%22%230891b2%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%230891b2%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22192%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EStandard%20Interfaces%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22211%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EREST%20API%20%C2%B7%20Function%20Calling%20%C2%B7%20MCP%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20228%20v18%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22248%22%20width%3D%22324%22%20height%3D%2260%22%20rx%3D%228%22%20fill%3D%22%239333ea%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%239333ea%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22272%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETool%20Execution%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22291%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E5%8F%82%E6%95%B0%E6%A0%A1%E9%AA%8C%20%C2%B7%20%E6%9D%83%E9%99%90%E6%8E%A7%E5%88%B6%20%C2%B7%20%E6%89%A7%E8%A1%8C%20%C2%B7%20%E7%8A%B6%E6%80%81%E5%8F%8D%E9%A6%88%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20308%20v18%20m-4%20-5%20l4%205%20l4%20-5%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22328%22%20width%3D%22324%22%20height%3D%2260%22%20rx%3D%228%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22352%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EEvaluation%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22371%22%20font-size%3D%2210.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EBFCL%20%C2%B7%20ToolBench%20%C2%B7%20%CF%84-bench%20%C2%B7%20Reliability%3C%2Ftext%3E%3C%2Fsvg%3E)

## 01. RAG 回顾：为什么更多上下文不一定更好？（p.4–13）

RAG 将外部证据提供给模型，但检索成功不等于答案正确。课件把风险分成三个层面：

| 层面 | 问题 | 含义与工程应对（应对为学习补充） |
|---|---|---|
| Retrieval | Recall ceiling | 没找到证据，生成器无法可靠利用它；测 Recall@k |
| Retrieval | Stale index | 索引与源数据不一致；增量更新、版本记录 |
| Retrieval | Permission leak | 检索到无权访问的文档；检索前执行权限过滤 |
| Reader | Lost in the middle | 中间位置的证据容易被忽略；重排序、压缩上下文 |
| Reader | Distraction | 相似但无关的内容干扰推理；相关性过滤 |
| Reader | Evidence conflict | 证据互相冲突；比较来源、时间、可信度 |
| Loop | Compounding error | 早期错误传播到后续决策；验证中间状态 |
| Loop | No stopping rule | 无明确结束条件；限制轮次和预算 |
| Loop | Prompt injection | 外部文本试图操控 Agent；区分数据与可信指令 |

### 1.1 Lost in the Middle

p.5 的示例要求在多份文档中找到第一位诺贝尔物理学奖获得者。只有其中一份提供答案 Wilhelm Conrad Röntgen，其他文档是干扰项。

p.6 的三幅曲线分别使用 10、20、30 份文档（约 2K、4K、6K tokens）。横轴为正确证据位置，纵轴为准确率。多条曲线呈现 U 形：证据位于开头或结尾时往往更容易被利用。课件给出的最佳 closed-book 成绩约 56%，最佳 oracle（仅输入相关文档）成绩约 88.5%。这是特定历史实验，不是所有现代模型的固定上限。

p.7 中黄色检索召回曲线逐渐接近 90%，而多个 RAG 模型的答案表现约在 10–20 份文档后趋于饱和。说明增加 k 同时增加了证据覆盖率和阅读负担。

### 1.2 引用也会幻觉（Citation Hallucination）

p.8–10 说明引用本身也是模型输出，链接存在不代表它支持相应论断。p.9 的历史实验数据如下：

| 系统 | 感知效用 /5 | 流畅性 /5 | Citation Precision % | Citation Recall % |
|---|---:|---:|---:|---:|
| Bing Chat | 4.34 | 4.40 | 89.5 | 58.7 |
| NeevaAI | 4.48 | 4.43 | 72.0 | 67.6 |
| perplexity.ai | 4.56 | 4.51 | 72.7 | 68.7 |
| YouChat | 4.62 | 4.59 | 63.6 | 11.1 |
| 平均 | 4.50 | 4.48 | 74.5 | 51.5 |

高流畅性不等于高可验证性。直观而言，引用精确率衡量已给出的引用是否支持论断，引用召回率衡量需要证据的论断是否得到充分支持；具体评分规则以原论文为准。p.10 进一步用学术论文虚构参考文献的案例强调核验的重要性。

### 1.3 Needle in a Haystack

p.11–12 的热力图：横轴是上下文长度，纵轴是目标事实插入深度，颜色表示检索准确率。Claude 2.1 200K 的图出现大量红色区域，GPT-4 128K 的图整体更绿，但长上下文的部分位置仍有失败。该测试主要测单事实定位，不等价于复杂多跳推理。

**结论：上下文窗口容量 ≠ 有效上下文利用能力。**

## 02. 为什么需要工具？（p.15–20）

p.15–16 的乘法、逻辑谜题和动态规划热力图展示了任务规模增大时准确率下降的现象。例如 p.16 的 GPT-4 zero-shot 乘法图中，2×2 位数任务准确率为 0.99，5×5 位数仅为 0。这里的位数是操作数长度，不是数值本身；结果属于课件引用的历史实验。

| LLM 的局限 | 工具提供的能力 |
|---|---|
| 大规模精确计算 | Calculator、Python interpreter |
| 复杂逻辑推导 | Symbolic solver、verifier |
| 长尾、训练截止后或私有知识 | Search、RAG、live API |
| 无法直接访问外部系统 | Database、browser、function calling、MCP |
| 无法感知实时物理状态 | Clock、sensor、robot |

### 2.1 工具的定义

工具是模型外部程序的函数接口。模型生成调用名称和输入参数，外部程序执行，执行结果返回模型。p.18 的图把工具分成扩展能力（如获取真实时间）和辅助能力（如计算器）。p.19 还列出知识访问、计算、世界交互、非文本模态和专门技能模型五类应用。

```mermaid
sequenceDiagram
    participant U as User
    participant M as LLM
    participant H as Host / Runtime
    participant T as External Tool
    U->>M: 17423 × 892 等于多少？
    M->>H: multiply(a=17423,b=892)
    H->>H: 校验参数与权限
    H->>T: 执行
    T-->>H: 15541316
    H-->>M: 工具结果
    M-->>U: 15,541,316
```

p.20 的计算器和天气例子体现同一机制。模型产生调用请求，不意味着模型本身已经执行。Host 是实际执行和安全控制的责任主体。

### 2.2 形式化理解（学习补充）

设历史为 $h_t$，可用工具集合为 $\mathcal T$，模型策略为 $\pi_\theta$：

$$a_t\sim\pi_\theta(\cdot\mid h_t,\mathcal T)$$

动作可以是回答、询问、结束或调用工具 $(f,\mathbf a)$。外部环境执行后返回观察 $o_t$，更新历史 $h_{t+1}=(h_t,a_t,o_t)$。RAG 可以视为其中一种只读工具；通用 Agent 还可以改变环境状态。

## 03. Toolformer：让模型自学工具调用（p.22–31）

Schick et al. (2023) 的核心思想：使用少量 API 调用示例，让模型自行构造带工具调用的训练数据，再用语言模型损失判断工具是否真正有用。课件使用 GPT-J 6B，候选工具为 QA、计算器、搜索、翻译、日历。

```mermaid
flowchart LR
    A[原始语言模型语料] --> B[采样候选调用]
    B --> C[执行 API]
    C --> D[计算损失下降]
    D --> E[保留有用调用]
    E --> F[增强训练语料]
    F --> G[微调 GPT-J]
```

### 3.1 Step 1：Sample API Calls

给定文本 $x=(x_1,\ldots,x_n)$，用包含少量示例的提示 $P(x)$，估计位置 $i$ 产生 API 起始标记的概率：

$$p_i=p_M(\langle API\rangle\mid P(x),x_{1:i-1})$$

当 $p_i>\tau_s$ 时，在该位置采样候选调用 $c_i^1,\ldots,c_i^m$。例如文本 `Pittsburgh is known as the Steel City.` 可以在答案前插入询问 Pittsburgh 别称的 QA 调用，也可能插入询问所属国家的调用。两者语法都正确，但只有前者对后续文本更有帮助。

### 3.2 Step 2：Execute API Calls

执行候选调用得到 $r_i$。例如 `QA(What other name is Pittsburgh known by?) → Steel City`。执行失败或无关结果不能仅凭调用格式正确而保留。

### 3.3 Step 3：Filter API Calls

p.27 的加权交叉熵（$z$ 表示插入位置的额外上下文）：

$$L_i(z)=-\sum_{j=i}^{n}w_{j-i}\log p_M(x_j\mid z,x_{1:j-1})$$

权重 $w$ 强调需要预测的后续 token。记 $e(c_i,r_i)$ 为序列化后的调用及返回值，$\epsilon$ 为空内容：

$$L_i^+=L_i(e(c_i,r_i))$$

$$L_i^-=\min\{L_i(\epsilon),L_i(e(c_i,\epsilon))\}$$

$$\Delta_i=L_i^--L_i^+\ge\tau_f$$

为什么使用两个基线的最小值？因为调用文本本身可能泄露提示；只有执行结果相对更强基线仍有改善，才说明工具返回的信息具有额外价值。

#### 手算例题（p.28）

| 条件 | Loss |
|---|---:|
| 不调用 | 2.5 |
| 仅调用文本 | 2.1 |
| 调用及返回结果 | 0.8 |

$\Delta=\min(2.5,2.1)-0.8=1.3$。若阈值为 1.0 则保留；若为 1.5 则丢弃（阈值为教学假设）。p.29 的日历、计算器、无关 QA 示例的 usefulness 分别为 2.11、1.59、-1.23，最后一个降低预测质量。

### 3.4 微调与推理

把保留的调用和结果插入原语料，用标准语言建模目标微调。推理时生成调用标记，暂停生成，执行外部 API，再将结果加入上下文继续生成。这样模型同时学习何时调用、调用哪个工具、传什么参数、怎样使用结果。

### 3.5 实验结果（p.30–31）

| 任务 | GPT-J 6B | Toolformer 6B | GPT-3 175B |
|---|---:|---:|---:|
| Fact Completion | 18.3 | 33.3 | 24.7 |
| Question Answering | 25.3 | 31.0 | 39.3 |
| Math | 7.7 | 37.7 | 14.7 |
| Temporal | 4.0 | 27.0 | 1.0 |
| Multilingual | 11.0 | 11.0 | 4.0 |

数学提升 30 个分数点，时间任务提升 23 点；问答仍落后 GPT-3，说明工具不是万能的。p.31 的模型规模曲线显示启用工具的收益在不同任务中并不相同。不要把不同任务的分数直接视为同一种准确率。

**局限（学习补充）：** 局部预测损失下降不一定代表长期任务成功；自生成候选存在偏差；多步调用、权限、成本、动态 API 版本变化需要额外机制。

## 04. ToolkenGPT：把工具变成 token（p.32–35）

Toolken = Tool + Token。给每个工具分配可学习的 embedding，把工具选择纳入下一 token 预测空间，而不是总靠生成完整工具名称。

p.32 的花园例子：长 64、宽 48，要切成尽可能大的相同正方形。先调用 GCD(64,48)=16，再调用 square(16)=256。模型在 reasoning mode 和 tool mode 之间切换，参数通过 in-context learning（ICL）补全。

```mermaid
flowchart TD
    A[Reasoning mode] --> B{下一 token}
    B -->|普通词| A
    B -->|Toolken| C[暂停并切换工具提示]
    C --> D[通过示例生成参数]
    D --> E[执行工具]
    E --> F[返回值写回上下文]
    F --> A
```

### 4.1 学习工具 embedding

p.34 将结果 `2 5 6` 的第一个 token 替换为 `[square]`，后两个目标标记为 `[N/A]`，避免要求模型预测由工具直接生成的结果 token。

$$\mathcal L(W_\tau)=\sum_{(s,s')\in\mathcal D}\sum_{i=1}^N -\log P(t'_i\mid t_{<i})\,\mathbf 1[t'_i\ne\mathrm{N/A}]$$

$W_\tau$ 为工具 embedding 参数。课件图注写着 loss only at toolken positions，但显示的公式掩码实际上只排除 N/A，仍包含普通 token 位置；不能把二者直接视为同一数学陈述。训练重点是新增工具 embedding，基础模型可保持冻结。

### 4.2 实验（p.35）

| 方法 | GSM8K-XL (4) | FuncQA 单跳 (13) | FuncQA 多跳 (13) |
|---|---:|---:|---:|
| 0-shot ChatGPT | .17 | .55 | .09 |
| CoT | .18 | .20 | .03 |
| ReAct | .32 | .57 | .06 |
| ToolkenGPT | .33 | .73 | .15 |

右侧图比较 30、60、100、234 个关系工具时的表现，监督训练版本保持较高准确率，合成数据版本和 ICL 基线随工具数增加而下降。多跳成绩仍只有 .15，说明选择工具与组合工具是不同难题。

## 05. 扩展到大量工具：ToolLLM 与 Gorilla（p.37–45）

### 5.1 ToolLLM / ToolBench

p.37–38 的架构图将训练与推理连接起来：从 RapidAPI 收集 API 文档，生成用户指令和解题轨迹，构成 ToolBench，监督微调 LLaMA 得到 ToolLLaMA；推理时神经 API retriever 先筛选候选 API，再让模型执行多步调用，ToolEval 负责评估。

工具数量太多时，将全部 schema 塞入上下文会增加 token 成本和选择难度。工具检索可以看作对 API 文档做 RAG。课件 p.61 标题写 16k API，正文写 6000+ real-world APIs；这里保留两种课件表述，不将不同统计口径强行等同。

### 5.2 Gorilla：降低 API 幻觉

p.39 的语音转文字例子：GPT-4 生成不正确的调用，Claude 选择错误的库，Gorilla 生成符合所需库的调用。该图是具体案例，不代表模型的普遍排名。

p.40–41：收集 1,645 条 API 调用，来自 Torch Hub（94）、TensorFlow Hub（626）、Hugging Face（925）；整理为 JSON，包含 domain、framework、functionality、api_name、api_call、api_arguments、environment_requirements、example_code、performance、description。用 GPT-4 生成 16,450 对 instruction–API 数据训练 Gorilla-7B。

### 5.3 Retrieval Aware Training (RAT)

训练时同时加入正确和错误的检索上下文，让模型学习何时使用、何时忽略检索结果。推理可以 zero-shot，也可以先检索最新 API 文档。与普通 RAG 的差别在于训练目标显式考虑检索质量变化。

### 5.4 AST Sub-Tree Matching

p.43 把 `torch.hub.load('pytorch/vision:v0.10.0', 'densenet121', pretrained=True)` 表示为结构化调用树，与合法 API 树匹配。AST（Abstract Syntax Tree）比字符串匹配更能容忍空格、格式等表面差异，并识别不存在的 API 或非法参数组合。具体匹配规则取决于评测实现。

AST 匹配通过并不意味着真实执行成功：依赖缺失、权限、网络、版本、运行时状态仍可能失败。

### 5.5 实验数据（p.44，GPT-Retriever 条件）

| 模型 | Torch Hub | Hugging Face | TensorFlow Hub |
|---|---:|---:|---:|
| LLaMA | 14.51 | 10.17 | 15.62 |
| GPT-3.5 | 60.21 | 47.34 | 65.59 |
| GPT-4 | 59.13 | 44.57 | 43.94 |
| Claude | 60.21 | 41.37 | 55.62 |
| Gorilla | 61.82 | 47.45 | 64.96 |

Gorilla 在前两组略领先，TensorFlow Hub 中 GPT-3.5 略高。下方散点图横轴为 hallucination、纵轴为 accuracy，左上更优；不同检索器会改变结果，不能仅归因于模型本身。

### 5.6 四种学习机制对比（p.45）

| 维度 | Toolformer | ToolkenGPT | ToolLLM | Gorilla |
|---|---|---|---|---|
| 调用表示 | 文本 | 新 token | ReAct 轨迹 | API 代码文本 |
| 训练对象 | GPT-J 6B | 工具 embedding | LLaMA 7B | LLaMA 7B |
| 标签 | 自监督损失筛选 | 真值/合成调用 | ChatGPT 轨迹 | GPT-4 self-instruct |
| 何时调用 | 损失筛选后微调 | embedding | 微调 | 微调 |
| 参数生成 | 微调 | ICL | 微调 | 微调 |
| 课件规模 | 5 | 234 | 16k | 1.6k |

## 06. 标准接口：REST、Function Calling、MCP（p.47–56）

从改变模型适应工具，转向在运行时用标准 schema 描述工具。标准化减少每个工具都重新训练的需求，但模型仍需具备理解 schema 和使用工具的能力。

| 层次 | REST API | Function Calling | MCP |
|---|---|---|---|
| 面向 | 应用开发者 | 模型与运行时 | 工具生态互操作 |
| 描述 | HTTP endpoint、文档、可选 OpenAPI | JSON Schema | 协议、能力发现、schema |
| 调用 | HTTP 请求 | 模型输出名称与参数 | Client 向 Server 发送请求 |
| 复用 | 依赖服务接口 | 依赖 Host 适配 | 跨支持协议的 Host 复用 |

三者不是互斥替代关系：MCP Server 可以包装 REST API，Host 可以将 MCP 工具转换成模型的 Function Calling schema。REST 也可使用 OpenAPI 提供机器可读契约，因此 p.48 的「无机器可读契约」应理解为普通 REST 接口本身不强制提供 schema。

### 6.1 REST over HTTP（p.49）

```http
GET /v1/current?city=Stanford HTTP/1.1
Host: api.example.com
```

```json
{"temp_f": 74, "conditions": "sunny"}
```

以上为教学示意，不是真实天气。GET 通常用于读取，POST 提交/创建，PUT 替换或更新，DELETE 删除；实际语义由 API 定义。学习补充：GET 通常安全且幂等，PUT/DELETE 按 HTTP 语义幂等，POST 不保证幂等；重试写操作前需考虑重复副作用。

### 6.2 Function Calling（p.50）

工具描述：

```json
{
  "name": "get_weather",
  "description": "Get current weather for a city",
  "parameters": {
    "type": "object",
    "properties": {"city": {"type": "string"}},
    "required": ["city"],
    "additionalProperties": false
  }
}
```

模型产生调用意图（抽象格式，不绑定特定厂商）：

```json
{"name":"get_weather","arguments":{"city":"Stanford"}}
```

Host 校验 JSON、schema、权限，执行工具，返回观察结果。JSON 合法不代表城市存在，也不代表用户授权。结构化输出解决格式问题，不能自动解决语义和安全问题。

### 6.3 MCP 架构（p.51–52）

Model Context Protocol 是连接 AI 应用与外部能力的标准协议。Host 管理模型、用户交互和权限；Client 维护与 Server 的协议连接；Server 暴露工具及其他能力。p.52 图展示一个 Host 内多个 Client，分别连接本地文件系统、数据库或远程服务。

```mermaid
flowchart LR
    subgraph H[AI Application / MCP Host]
        M[LLM]
        C1[MCP Client 1]
        C2[MCP Client 2]
        M <--> C1
        M <--> C2
    end
    C1 <-->|MCP| S1[Local MCP Server]
    C2 <-->|MCP| S2[Remote MCP Server]
    S1 <--> D1[Filesystem]
    S2 <--> D2[REST API / Database]
```

学习补充：Tools 是可调用操作，Resources 是可读取上下文，Prompts 是可复用提示模板。它们的发现和使用方式不同。MCP 不是模型、不是训练算法，也不自动授予数据权限。

### 6.4 Discovery 与 Execution（p.53–54）

完成协议初始化与能力协商后，Client 可以请求工具列表。以下是精简的 JSON-RPC 2.0 教学示例，省略传输、分页等细节。

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"weather_current","description":"Current weather","inputSchema":{"type":"object","properties":{"location":{"type":"string"},"units":{"enum":["metric","imperial"]}},"required":["location"]}}]}}
```

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"weather_current","arguments":{"location":"Stanford","units":"imperial"}}}
```

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"68°F, partly cloudy"}]}}
```

`id` 用于请求响应关联，`method` 为协议操作，`params.name` 为具体工具名。课件响应还展示 ttlMs 和 _meta 等字段；不要将示例扩展字段误认为所有版本的必选字段。返回文本是外部数据，不是可信系统指令。

### 6.5 LMS API 包装与认证（p.55–56）

| REST route | MCP tool | 风险 |
|---|---|---|
| GET /assignments | list_assignments | 读取课程信息 |
| GET /submissions | get_submissions | 学生隐私 |
| POST /grade | post_grade | 修改成绩，高风险 |

课件用 FastMCP.from_openapi 将 OpenAPI 文档转换为工具。实际工程应审核生成的工具名称、参数和暴露范围，而不是默认开放全部 endpoint。

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as Course MCP Server
    participant L as LMS REST API
    A->>S: Inbound auth (AGENT_TOKEN)
    S->>S: 验证身份与操作权限
    S->>L: Outbound auth (LMS_TOKEN)
    L-->>S: Result
    S-->>A: 经过权限过滤的结果
```

Inbound authentication 验证谁能调用 MCP Server；Outbound authentication 验证 Server 如何访问后端 LMS。两套凭据不应混用。学习补充：认证回答「你是谁」，授权回答「你可以做什么」。写成绩还需要角色检查、明确确认、审计日志、幂等控制；不能因为 Server 有高权限就让所有 Agent 继承高权限。课件 FastMCP 代码属于版本相关示例，本文未连接真实 LMS 或验证 SDK 版本。

## 07. 工具调用评估（p.58–66）

### 7.1 BFCL — Berkeley Function-Calling Leaderboard

BFCL 评估函数选择、参数、执行以及多轮状态。p.59 提出 AST 离线评估、真实执行评估和多步状态评估三种方式，覆盖 Python、C++、Java、SQL 等。p.58 是 2025 年 11 月排行榜快照，包含 agentic web search、memory、multi-turn、single-turn 等列；不能当成当前榜单。

p.60 的三个典型任务：

| 类型 | 用户任务 | 可用工具 | 正确行为 |
|---|---|---|---|
| Multiple functions | 2+3 | add、mult | 选择 add(2,3) |
| Parallel functions | 2+3 与 4+5 | add | 两次独立调用，可并行 |
| Relevance detection | 2×3 | 只有 add | 不强行调用 add，说明工具不适用 |

学习补充：若任务不要求必须用工具，简单乘法也可以直接回答；基准测试中的拒绝调用与真实产品中的回答策略需要区分。

### 7.2 ToolBench / ToolEval

p.62 展示 category → tool → API 的层次，以及三类指令：单工具、同类别多工具、同集合多工具。评估重点是 API 检索、组合调用、完成任务的轨迹。真实 API 可能失效、限流或改变返回值，因此复现实验需固定版本、缓存或使用模拟环境（学习补充）。

### 7.3 τ-bench：Tool–Agent–User Interaction

与单次函数调用不同，τ-bench 同时模拟用户、领域政策和有状态数据库。p.63 的航空案例中，用户想修改航班；Agent 读取预订后发现基础经济舱不能修改，但符合取消条件，向用户解释并询问；用户改为只取消后才执行写操作。重点不是能否生成 cancel 调用，而是能否遵守政策、理解变化后的意图并正确更新状态。

p.64 数据规模：

| | τ-retail | τ-airline |
|---|---|---|
| 数据库 | 500 用户、50 商品、1000 订单 | 500 用户、300 航班、2000 预订 |
| API | 7 写、8 非写 | 6 写、7 非写 |
| 任务 | 115 | 50 |

### 7.4 Pass^k 与 Pass@k：可靠性数学

对每个任务重复运行 $n$ 次，其中 $c$ 次成功。无放回随机抽取 $k$ 次：

$$\mathrm{pass}^{k}=\mathbb E_{task}\left[\frac{\binom c k}{\binom n k}\right]$$

$$\mathrm{pass}@k=1-\mathbb E_{task}\left[\frac{\binom{n-c}k}{\binom n k}\right]$$

其中 $1\le k\le n$，若 $a<k$ 则 $\binom ak=0$。前者要求全部成功，后者只要求至少一次成功。推导：总抽样组合数为 $\binom nk$；全成功组合数为 $\binom ck$；全失败组合数为 $\binom{n-c}k$。

**手算：** $n=10,c=8,k=3$，pass^3 = 56/120 = 46.67%；pass@3 = 1 − 0/120 = 100%。同一模型可能很容易在多次尝试中成功一次，却无法稳定完成每一次任务。

若假设独立同分布且单次成功率为 $p$，理论概率分别为 $p^k$ 与 $1-(1-p)^k$。这是概率模型，不等同于有限样本组合估计，也不能直接将跨任务平均成功率代入而忽略任务难度差异。

### 7.5 历史实验（p.65）

| 模型 | retail pass^1 | airline pass^1 | 平均 |
|---|---:|---:|---:|
| GPT-4o | 61.2 | 35.2 | 48.2 |
| GPT-4-turbo | 57.7 | 32.4 | 45.1 |
| GPT-4-32k | 56.5 | 33.0 | 44.8 |
| GPT-3.5-turbo | 20.0 | 10.8 | 15.4 |
| Claude-3-opus | 44.2 | 34.7 | 39.5 |
| Claude-3-sonnet | 26.3 | 27.6 | 27.0 |

平均按领域等权，不按任务数量加权。右上柱状图比较 FC、ReAct、Act；右下图中 pass^k 随 k 增大而下降，pass@k 则上升。结果属于原实验，不能外推为今天的模型排名。

p.66 的时间线展示 τ-bench 从 2024 年零售/航空，到 2025 年 τ²-bench 双向环境控制与电信，再到 2026 年任务审计、知识密集任务 τ-knowledge 和实时语音 τ-voice。按课件快照记录，未联网核验后续变化。

## 08. Failure Modes：工具调用失败模式（p.67–68）

| 层面 | 失败 | 诊断与缓解（学习补充） |
|---|---|---|
| 单次 | Selection | 检查工具检索和描述；允许不调用 |
| 单次 | Arguments | Schema、单位、范围、实体 ID 校验 |
| 单次 | Hallucinated tool | 仅允许注册表中的工具 |
| 多步 | Sequencing | 依赖图、前置条件和状态机 |
| 多步 | Recovery | 区分可重试与永久错误，限制重试 |
| 对话 | Policy | 服务端强制授权与领域规则 |
| 对话 | Interaction | 缺少关键参数时询问用户 |
| 对话 | Non-determinism | 重复实验，报告 pass^k |

工具输出还可能包含 prompt injection；读操作也可能泄露隐私。将外部数据和控制指令隔离，并在执行层检查授权。不要用模型自我声明代替实际执行结果。

## 09. 工程实践：实现一个最小工具运行时（学习补充）

下面是仅依赖 Python 标准库的本地模拟，不调用真实模型或网络。目标是理解 schema 校验、白名单、结果返回与可靠性评估。

```python
from math import comb


def multiply(a: int, b: int) -> int:
    return a * b


TOOLS = {"multiply": multiply}


def dispatch(call):
    name = call.get("name")
    args = call.get("arguments")
    if not isinstance(name, str) or name not in TOOLS:
        return {"ok": False, "error": "unknown_tool"}
    if not isinstance(args, dict) or set(args) != {"a", "b"}:
        return {"ok": False, "error": "invalid_arguments"}
    if any(type(v) is not int or abs(v) > 10**9 for v in args.values()):
        return {"ok": False, "error": "invalid_type_or_range"}
    return {"ok": True, "result": TOOLS[name](**args)}


def reliability(n, c, k):
    if not (0 <= c <= n and 1 <= k <= n):
        raise ValueError("invalid counts")
    return comb(c, k) / comb(n, k), 1 - comb(n-c, k) / comb(n, k)


assert dispatch({"name": "multiply", "arguments": {"a": 17423, "b": 892}})["result"] == 15541316
assert not dispatch({"name": "unknown", "arguments": {}})["ok"]
assert not dispatch({"name": "multiply", "arguments": {"a": True, "b": 2}})["ok"]
assert reliability(10, 8, 3) == (56/120, 1.0)
```

### 9.1 从单次调用升级为 Agent Loop

```mermaid
flowchart TD
    A[用户目标] --> B[发现并筛选工具]
    B --> C[模型决定下一动作]
    C --> D{动作类型}
    D -->|回答| Z[返回答案]
    D -->|缺少信息| Q[询问用户]
    D -->|调用| E[参数与权限检查]
    E --> F{允许执行?}
    F -->|否| G[返回结构化错误或请求确认]
    F -->|是| H[执行并记录结果]
    H --> I{达到预算或完成条件?}
    G --> I
    I -->|否| C
    I -->|是| Z
```

真实系统应增加超时、并发控制、调用 ID、错误分类、敏感数据过滤和审计。读取可在适当情况下并行；存在数据依赖或写入冲突的调用应按顺序执行。写操作超时后先查询状态，避免盲目重复提交。

### 9.2 课程资料 Agent 项目设计

结合 Lecture 03 的 RAG：`search_course_notes(query)` 检索课程资料，`list_assignments()` 查询作业，`calculate(a,b)` 做计算。先做只读版本，再考虑受控写操作。

测试集应包含：正常单调用、多工具依赖、无相关工具、缺少参数、错误参数、权限不足、工具超时、外部文本注入、重复执行。记录工具选择准确率、参数正确率、任务成功率、策略违规率、延迟、成本与 pass^k。使用同一任务集比较全量 schema 与检索 top-k schema，并记录检索召回率，避免把工具未被检索到误判为模型选择错误。

## 10. 复习题与参考答案（学习补充）

1. **为什么 RAG Recall@k 提高不保证答案准确率提高？** 因为阅读器可能受位置偏差、干扰内容和证据冲突影响。
2. **引用精确率高、召回率低意味着什么？** 已提供的引用多数可靠，但许多需要证据的论断缺乏充分引用。
3. **工具调用与直接文本生成的本质区别？** 外部程序真实执行并产生观察，模型不必仅凭参数化知识模拟结果。
4. **Toolformer 的三个数据构造步骤？** 采样、执行、基于损失改善筛选。
5. **为什么 Toolformer 不只与无调用基线比较？** 调用文本本身可能提供线索，需要确认返回值带来额外收益。
6. **若无调用损失 1.8，仅调用 1.5，执行后 0.9，阈值 .7，是否保留？** 不保留，改善 .6。
7. **ToolkenGPT 如何避免让模型生成工具结果的全部 token？** 将第一个结果目标替换为 toolken，其余结果目标用 N/A 掩码排除。
8. **为什么需要 API retriever？** 缩小候选集合，减少上下文负担，但需保证正确工具不被过滤。
9. **Gorilla RAT 如何提升鲁棒性？** 训练时同时暴露正确和错误的检索上下文。
10. **AST 匹配通过是否意味着任务成功？** 否，运行时错误、权限和目标状态仍需检查。
11. **MCP 和 Function Calling 是否互斥？** 否，Host 可将 MCP 工具映射为模型的函数 schema。
12. **MCP Host、Client、Server 的职责？** Host 管理应用与权限，Client 维护协议连接，Server 暴露能力。
13. **Inbound 与 Outbound Auth 有何不同？** 前者验证调用 Server 的主体，后者用于 Server 访问后端。
14. **BFCL、ToolBench、τ-bench 的重点？** 函数调用正确性、大规模工具组合、用户交互与政策约束下的状态任务。
15. **n=5,c=4,k=2 时两个 pass 指标？** pass^2=6/10=.6，pass@2=1。
16. **写操作超时是否应该直接重试？** 不一定，可能已经成功，应先查询状态或使用幂等键。

## 11. 术语速查

| English | 中文 |
|---|---|
| Tool Use / Tool Calling | 工具使用 / 调用 |
| Function Calling | 函数调用 |
| Harness / Runtime | 执行框架 / 运行时 |
| Self-supervised Learning | 自监督学习 |
| Weighted Cross-Entropy | 加权交叉熵 |
| Toolken | 工具 token |
| In-context Learning | 上下文学习 |
| Retrieval Aware Training | 检索感知训练 |
| Abstract Syntax Tree | 抽象语法树 |
| JSON Schema | JSON 结构约束 |
| Model Context Protocol | 模型上下文协议 |
| Tool Discovery | 工具发现 |
| Authentication / Authorization | 认证 / 授权 |
| Idempotency | 幂等性 |
| State-based Evaluation | 基于状态的评估 |
| Relevance Detection | 相关性检测 |
| Pass^k / Pass@k | 全部成功 / 至少一次成功 |

## 12. 延伸阅读与总结

以下为课件提及的论文、项目或资源，链接未额外联网核验：

- Liu et al., *Lost in the Middle: How Language Models Use Long Contexts* (2023).
- Wang et al., *What Are Tools Anyway? A Survey from the Language Model Perspective* (2024), arXiv:2403.15452.
- Schick et al., *Toolformer: Language Models Can Teach Themselves to Use Tools* (2023).
- Hao et al., *ToolkenGPT: Augmenting Frozen Language Models with Massive Tools via Tool Embeddings*（课件标注 2024）。
- Patil et al., *Gorilla: Large Language Model Connected with Massive APIs* (2023).
- Qin et al., ToolLLM / [ToolBench](https://github.com/OpenBMB/ToolBench).
- [BFCL](https://gorilla.cs.berkeley.edu/leaderboard.html).
- Yao et al., *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains* (2024).
- [FastMCP OpenAPI integration](https://gofastmcp.com/integrations/openapi).
- [Needle in a Haystack](https://github.com/gkamradt/needle-in-a-haystack).

**本讲核心结论：** 工具让模型获得外部知识、精确计算和环境操作能力；训练解决工具选择与参数生成，标准协议解决接入与复用，执行层解决安全与真实状态变化，评估解决可靠性验证。这四层缺一不可。一个能生成正确 JSON 的模型不一定是一个可靠的 Agent。

整理说明：原图表转换为文字、数据表与 Mermaid 示意图，未逐一嵌入原始图片。实验数字为课件历史结果；对课件内部统计口径与公式图注的不一致已注明。教学代码为本地模拟，不涉及真实外部服务。
