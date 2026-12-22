# CS329Z Lecture 02 — LLMs for Builders

> 面向 AI Agent 开发者的大语言模型原理 | Stanford CS329Z: Engineering AI Agents
>
> 教师：Diyi Yang、Michael Ryan、John Yang。依据 lecture02.pdf（176 页）整理。页码为 PDF 页码。公式推导、实践和复习题属于学习补充。

## 0. 学习路线

| 模块 | 原课件页码 | 核心问题 |
|---|---|---|
| 语言模型与采样 | 6–23 | 模型如何生成文本？ |
| Transformer | 24–62 | Token 如何交换信息？ |
| Linear Attention | 63–91 | 长上下文为何昂贵？ |
| Training | 92–118 | 能力与行为如何形成？ |
| Inference | 119–148 | 延迟、成本与推理质量如何权衡？ |
| Structured I/O | 149–159 | 如何让模型可靠地与程序交互？ |
| Context Engineering | 160–173 | 如何管理 Agent 的工作上下文？ |

第 2 页的 LLM Stack 将技术分为 Engineering（架构、GPU、预训练）、Adaptation（微调、反馈学习、ICL）和 Applications（RAG、Agent）。本课程主要关注应用层，但应用的能力上限与成本结构取决于下层。
![700](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20352%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2220%22%20y%3D%228%22%20width%3D%22300%22%20height%3D%2252%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2229%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ELanguage%20Model%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2247%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E6%A6%82%E7%8E%87%E5%88%86%E5%B8%83%20%C2%B7%20Token%20%C2%B7%20Sampling%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2060%20V76%20M166%2071%20L170%2076%20L174%2071%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2220%22%20y%3D%2278%22%20width%3D%22300%22%20height%3D%2252%22%20rx%3D%228%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%232563eb%22%20stroke-opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2299%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EArchitecture%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22117%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETransformer%20%C2%B7%20Linear%20Attention%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20130%20V146%20M166%20141%20L170%20146%20L174%20141%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2220%22%20y%3D%22148%22%20width%3D%22300%22%20height%3D%2252%22%20rx%3D%228%22%20fill%3D%22%239333ea%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%239333ea%22%20stroke-opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22169%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETraining%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22187%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EPretraining%20%C2%B7%20SFT%20%C2%B7%20RLHF%20%C2%B7%20RLVR%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20200%20V216%20M166%20211%20L170%20216%20L174%20211%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2220%22%20y%3D%22218%22%20width%3D%22300%22%20height%3D%2252%22%20rx%3D%228%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%23d97706%22%20stroke-opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22239%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EInference%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22257%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EKV%20Cache%20%C2%B7%20Decode%20%C2%B7%20Reasoning%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20270%20V286%20M166%20281%20L170%20286%20L174%20281%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2220%22%20y%3D%22288%22%20width%3D%22300%22%20height%3D%2252%22%20rx%3D%228%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2316a34a%22%20stroke-opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22309%22%20font-size%3D%2214%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EAgent%20Engineering%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22327%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EStructured%20I%2FO%20%C2%B7%20Context%20Engineering%3C%2Ftext%3E%3C%2Fsvg%3E)

## 1. 语言模型：从概率到生成

### 1.1 自回归概率分解（第 7–9 页）

给定 token 序列 $x_1,\ldots,x_n$，语言模型学习联合概率：

$$P(x_{1:n})=\prod_{t=1}^{n}P(x_t\mid x_{<t})$$

实际计算常使用对数概率之和，避免许多小概率相乘导致数值下溢。

$$\log P(x_{1:n})=\sum_{t=1}^{n}\log P(x_t\mid x_{<t})$$

第 8 页以 `The class was about agents .` 演示逐 token 条件概率的乘积。完整句子概率很小并不意味着句子错误，因为可能序列的数量极大。Token 是分词器产生的单位，不一定等于单词；中文、代码和英文的 token 密度也不同。

### 1.2 生成式与判别式（第 10–13 页）

判别式模型学习分类边界或 $P(y|x)$，例如逻辑回归、SVM。生成式模型学习数据分布，可从中采样。自回归 LM 虽然每一步都在预测条件概率，但整体仍然建模序列分布，因此是生成式模型。

### 1.3 Decoding：从分布选出 token（第 14–22 页）

第 15–19 页用 `The class was about` 演示下一 token 的候选分布，再逐步生成 `to begin .`。生成的 token 会加入下一步的输入，错误也可能随序列累积。

| 策略 | 原理 | 权衡 |
|---|---|---|
| Greedy | 每步取最大概率 token | 快，但局部最优不等于全局最优 |
| Top-k | 仅保留概率最高的 k 个候选并采样 | 控制候选数量 |
| Top-p / Nucleus | 保留累计概率达到 p 的最小候选集合 | 随分布动态调整候选数量 |
| Temperature | 调节分布尖锐程度 | 控制随机性 |
| Beam Search | 保留多个高分前缀并扩展 | 增加计算和内存，未必提升开放式生成质量 |

设 logits 为 $z_i$，温度为 $T>0$：

$$p_i(T)=\frac{\exp(z_i/T)}{\sum_j\exp(z_j/T)}$$

等价地，对原概率做 $p_i^{1/T}$ 后归一化。第 20 页的文字描述容易误解：直接将所有概率除以同一个 T 再归一化不会改变分布；正确操作对象是 logits，或对概率做幂变换。

T 越小越集中，T 越大越平坦。T 趋近 0 对应贪心极限。低温不保证事实正确，也不保证服务端完全可复现。Agent 工具选择通常希望稳定，创意任务则可适当提高多样性。

## 2. Transformer 架构

### 2.1 历史与总体结构（第 24–32 页）

N-gram 依赖固定长度历史；RNN 通过递归隐藏状态传递信息；LSTM 引入门控改善长期依赖；2017 年 Transformer 使用 Attention 实现 token 间直接交互。原始 Transformer 有 Encoder 和 Decoder，而现代生成式 LLM 常使用 Decoder-only 架构。

```mermaid
flowchart TD
 A[Token IDs] --> B[Embedding + Position information]
 B --> C[Causal Multi-head Attention]
 C --> D[Residual / Normalization]
 D --> E[Feed Forward Network]
 E --> F[Residual / Normalization]
 F --> G[重复多个 Transformer Block]
 G --> H[LM Head]
 H --> I[Logits / Softmax]
 I --> J[Decoding]
```

图为概念结构；不同模型的归一化位置、位置编码和 FFN 设计可能不同。

### 2.2 Attention 的数学原理（第 33–43 页）

输入矩阵 $X\in\mathbb R^{n\times d}$，通过可学习投影得到 Query、Key、Value：

$$Q=XW_Q,\quad K=XW_K,\quad V=XW_V$$

$$A=\operatorname{softmax}(QK^\top/\sqrt{d_k}+M),\quad Y=AV$$

Q 表示当前 token 想找什么，K 表示每个 token 可被匹配的特征，V 表示实际传递的信息。点积产生相关性，缩放防止维度增大导致 softmax 过度饱和。因果 mask $M_{ij}$ 在 j>i 时为负无穷，禁止看到未来 token。

第 37 页的 Causal Attention 图体现了这一约束。训练时虽然可以并行处理整段文本，但每个位置仍只能使用此前及当前位置的信息预测下一个 token。

### 2.3 Multi-head Attention（第 44–49 页）

$$\mathrm{MHA}(X)=\mathrm{Concat}(head_1,\ldots,head_h)W_O$$

每个 head 有独立投影，可学习不同关系。多头不意味着每个头必然对应可解释的语法功能。Attention 负责跨 token 信息混合，FFN 则对每个位置独立进行非线性变换。

### 2.4 从隐藏状态到输出（第 50–62 页）

残差连接帮助深层网络优化，归一化改善数值稳定性，位置编码提供顺序信息。LM Head 将最终隐藏状态映射到词表大小的 logits，softmax 将其转为概率。第 57–60 页展示从 LM Head 到各位置输出分布的过程。

Transformer 相比传统递归网络可并行训练，并直接访问远处 token；但标准全注意力计算随序列长度平方增长。

## 3. Linear Attention 与长上下文（第 63–91 页）

标准 attention 的 softmax 使计算依赖全部历史 key。线性注意力的一类典型方法用特征映射 $\phi$ 替代 softmax kernel，利用矩阵乘法结合律形成递归状态：

$$S_t=S_{t-1}+\phi(k_t)v_t^\top,\quad z_t=z_{t-1}+\phi(k_t)$$

$$y_t=\frac{\phi(q_t)^\top S_t}{\phi(q_t)^\top z_t}$$

这是用于理解机制的简化公式，不代表所有线性注意力架构。现代变体还可能采用门控、衰减或状态更新规则。

| 特征 | Full Softmax Attention | Linear Attention |
|---|---|---|
| 全序列 attention 计算 | O(n²) | 固定特征维度下 O(n) |
| 自回归历史存储 | KV Cache 随 n 增长 | 固定大小递归状态（典型实现） |
| 历史访问 | 可直接访问过去 token 的 KV | 压缩到状态 |
| 长距离精确检索 | 通常更有优势 | 可能因压缩损失信息 |

第 83–84 页分别引用效率研究和 RULER 长上下文评估，说明效率提升并不自动带来更强的长上下文能力。第 87 页总结两种机制，第 88–90 页展示混合全局与线性注意力的架构思路。上述复杂度仅针对注意力部分，不是整模型延迟保证。

### Context Length 不等于有效记忆

第 85 页强调位置表示和训练长度对上下文能力的影响。模型支持的最大长度、训练见过的长度、实际能可靠检索和推理的长度是三个不同概念。即使输入未超过窗口，也可能漏掉关键事实。

**Agent 工程启示（第 91 页）：** 长任务需要同时考虑模型架构、上下文质量、延迟和显存；应针对实际任务评估，而非只看窗口标称大小。

## 4. LLM Training（第 92–118 页）

### 4.1 Cross Entropy Loss（第 93–100 页）

对于真实下一个 token 的 one-hot 标签 $y$：

$$\mathcal L=-\sum_i y_i\ln p_i=-\ln p_{\mathrm{target}}$$

序列训练通常对有效预测位置取平均。Perplexity 为自然对数平均损失的指数：$\mathrm{PPL}=e^{\bar{\mathcal L}}$。

第 99 页使用目标概率 0.0124 得到 1.907，这是以 10 为底的对数结果；常见深度学习交叉熵使用自然对数，结果约为 4.390。比较损失时需统一对数底数。

### 4.2 Pretraining 与数据工程（第 101–107 页）

预训练通过海量文本的下一 token 预测学习语言、知识与模式。第 102 页的数据流程图包括 HTML 文本提取、语言识别、规则过滤、质量过滤和去重。第 103–107 页引用 DCLM、Nemotron-CC-Math、The Pile、Olmix 等数据研究，强调数据质量和领域混合的重要性。

数据混合不是简单堆叠：代码、数学、网页、书籍等比例会影响模型能力。还需注意评估集污染、隐私、版权和偏差。

### 4.3 Midtraining（第 108–111 页）

在基础预训练之后改变数据分布，加强目标领域（如数学、代码），为后续任务适配搭桥。它不是所有模型都必须独立命名的阶段。课件引用的研究说明较早引入目标领域数据可能有益，但不代表所有任务的最佳配比相同。

### 4.4 Posttraining（第 112–116 页）

| 方法 | 训练信号 | 目标 |
|---|---|---|
| SFT / Instruction Finetuning | 指令与示范答案 | 学会遵循指令、输出格式 |
| RLHF | 人类偏好或奖励模型 | 优化用户偏好的行为 |
| DPO（补充） | 成对偏好数据 | 直接优化偏好目标 |
| RLVR | 可验证奖励 | 优化可自动判定的任务结果 |

第 115 页指出人类反馈可能不可靠、偏好不一致、诱发迎合或过度自信，数据来源也可能存在伦理问题。RLVR 可以使用单元测试、形式化证明、精确匹配、系统状态等信号，但验证器必须可靠，否则模型可能通过钻规则漏洞获得奖励。

### 4.5 Agent-specific Training（第 117–118 页）

SWE-smith 是课件给出的软件工程 Agent 训练数据构造案例。通过构造可执行的软件任务及验证环境，让模型学习真实交互中的操作与修复，而不仅是生成看起来正确的答案。

应用层选择模型时应评估工具调用、错误恢复、任务完成率，而不是只比较语言模型的通用知识成绩。

## 5. LLM Inference：Prefill、Decode 与 KV Cache

### 5.1 两阶段推理（第 119–133 页）

```mermaid
flowchart LR
 A[输入 Prompt] --> B[Prefill: 并行处理输入]
 B --> C[建立 KV Cache]
 C --> D[Decode: 生成下一 token]
 D --> E[追加新 KV]
 E --> D
 D --> F[EOS 或停止条件]
```

Prefill 处理输入序列并建立缓存，通常具有较高计算密度。Decode 每次生成一个 token，复用过去 token 的 K、V，仅计算新增 token 的表示和对历史的注意力。KV Cache 避免重复计算历史投影，但并没有消除对历史 KV 的读取。

学习补充：若 L 层、批量 B、序列长度 n、KV heads 数 h、head dimension d、每元素 b 字节，则标准 KV Cache 大小近似：

$$M_{KV}=2LBnhdb$$

例如 L=32、B=1、n=8192、h=8、d=128、b=2，缓存约 1 GiB，不包括权重和其他运行时开销。GQA、量化、分页缓存等可以降低开销。

### 5.2 GPU 与 Roofline（第 121–123、134 页）

GPU 擅长并行矩阵运算，但计算速度与显存带宽都是瓶颈。Roofline 模型的概念上限为：

$$P\leq\min(P_{peak},BW\times AI)$$

其中 AI 是每字节数据搬运对应的计算量（Arithmetic Intensity）。第 134 页将 Decode 和 Prefill 放在 Roofline 图上比较：典型情况下 prefill 更容易受计算限制，逐 token decode 更容易受带宽限制。批量、硬件和序列长度会改变这一判断。

### 5.3 性能指标（第 135 页，术语补充）

| 指标 | 含义 |
|---|---|
| TTFT | Time to First Token，首 token 延迟 |
| TPOT / ITL | 输出 token 间隔或平均每输出 token 时间 |
| Throughput | 单位时间处理的请求或 token 数 |
| End-to-end latency | 从请求开始到完整结果的时间 |

Agent 总延迟还包含检索、工具执行、网络、重试等。多轮任务即使每次模型调用很快，也可能因调用次数过多而缓慢。

### 5.4 Speculative Decoding（第 136–137 页）

小型 draft model 提议多个 token，target model 并行验证并接受合适前缀。正确实现的接受与拒绝机制可保持目标模型采样分布。第 136 页的示意图用 `Once upon a time` 展示提议与验证；第 137 页强调不同领域的可预测性不同。加速取决于接受率和额外验证开销，不是无条件加速。

## 6. Inference-time Scaling（第 138–148 页）

增加推理阶段的计算预算，而不是更新模型参数。

- Chain of Thought：通过中间步骤组织复杂问题。
- Reasoning LLM：使用更多推理 token 进行检查和修正；第 140 页的涨价再打折示例答案为 $80\times1.25\times0.75=75$，说明百分比基数不同。
- Reasoning Effort：第 142–144 页展示不同推理预算及训练思路，包括长度相关奖励和多教师蒸馏。更高预算不保证每题更正确。
- Repeated Sampling：多次生成候选，再用验证器筛选。
- Self-Consistency：没有可靠验证器时，对多个候选的最终答案投票。

若独立采样每次成功概率为 p，且有完美验证器，则至少一次成功的概率为：

$$P(\text{至少一次成功})=1-(1-p)^k$$

例如 p=0.3、k=5 时约 83.2%。这是理想化 pass@k 概念，不等于系统实际选出正确答案的概率；候选可能高度相关，验证器也可能出错。

第 145–146 页引用 Large Language Monkeys，第 147–148 页引用 Self-Consistency 研究。实际 Agent 应按任务难度动态分配预算：简单分类低预算，复杂规划高预算，可验证代码任务考虑多候选和测试筛选。

## 7. Structured I/O（第 149–159 页）

### 7.1 为什么需要结构化输出？

第 152 页的复合 AI 系统示意图强调组件之间需要共享通信契约。自然语言回答便于人阅读，却难以让程序稳定解析。结构化 I/O 将模型输出约束为 JSON、枚举、类型化字段或工具调用参数。

```json
{"name":"Sarah","email":"sarah@acme.co","intent":"meeting"}
```

### 7.2 Constrained Decoding（第 153–154 页）

在每一步生成时，根据当前语法状态屏蔽非法 token，再对合法候选采样。SGLang 的有限状态机示例体现了这一思想。更复杂的嵌套结构可能需要文法解析器而非简单 FSM。

约束解码能保证支持范围内的语法结构，但不能保证事实正确、参数安全或操作符合用户意图。

### 7.3 DSPy Signatures（第 155–156 页）

用声明式输入输出描述任务，而不是手工拼接全部 prompt。第 156 页以联系人抽取为例，输入 message，输出 name、可空 email 和限定 intent。

```python
import dspy
from typing import Literal

class ExtractContact(dspy.Signature):
    """Extract contact information."""
    message: str = dspy.InputField()
    name: str = dspy.OutputField()
    email: str | None = dspy.OutputField()
    intent: Literal['meeting', 'intro', 'follow-up'] = dspy.OutputField()
```

示例用于说明接口，实际运行需安装 DSPy 并配置模型；类型声明本身不保证后端使用约束解码。

### 7.4 Classifier、System One 与 Tool Calling（第 157–159 页）

固定分类任务可以在 embedding 上训练分类头，减少开放式生成的开销。课件中的 System One Models 泛指快速决策、可适配选项的模型思路，并非统一架构标准。Toolformer 则是模型学习工具使用的研究案例。

工具调用应经过 schema 校验、权限检查、业务规则验证、必要的人类确认，再执行；不能把合法 JSON 等同于安全操作。

## 8. Context Engineering（第 160–173 页）

### 8.1 Context 是 Agent 的工作空间

第 162 页列出 System Prompt、Message History、Memories、Tool Call Results、Attached Files。Context Engineering 是在有限预算下决定模型每一步看到哪些信息、以什么顺序看到、何时更新。

### 8.2 Context Rot 与信息筛选

第 163–165 页引用 OOLONG 长上下文推理与聚合评估，说明更长的输入可能带来性能退化。第 166 页以 Pi 的 read、write、edit、bash 四个工具为例说明避免工具膨胀；第 167 页建议检索相关记忆和文件，而不是把全部内容塞入 prompt。

| 策略 | 优点 | 风险 |
|---|---|---|
| 全量历史 | 不主动丢信息 | 成本高、干扰多 |
| 滑动窗口 | 简单 | 早期关键约束可能丢失 |
| 检索 RAG | 按需提供相关证据 | 召回遗漏 |
| 摘要压缩 | 降低长度 | 摘要失真 |
| 外部状态 | 可精确保存任务进度 | 需要额外状态管理 |

### 8.3 Prefix Cache 与追加式上下文（第 168–169 页）

课件图示在 `The class was about` 前插入 `Actually` 后，位置及因果历史发生变化，原有 KV 不能直接复用。稳定前缀有利于缓存命中。

```text
稳定系统指令 | 稳定工具定义 | 历史消息 | 新工具结果 | 新消息
                                      └──── 按需追加 ────┘
```

实际前缀缓存还取决于服务实现、token 序列、模型及缓存策略。不要为了缓存命中保留无用或危险信息。

### 8.4 Compaction（第 171 页）

上下文增长到阈值后，构造较短的新上下文。保留太多会频繁压缩，保留太少会丢失关键事实。建议把目标、约束、已完成事项、未解决问题、证据引用、重要工具结果作为结构化检查点，原始材料留在外部存储以便回查。

### 8.5 Recursive Language Models（第 172–173 页）

RLM 提供另一种思路：将长输入作为外部环境中的数据，让模型通过程序查看、分割、检索并递归调用模型处理子问题，而非一次性放进窗口。它可以扩展有效处理范围，但引入调用成本、递归终止、错误传播和执行环境安全问题。

### 8.6 实证评估（第 170 页）

固定任务集和模型，比较不同上下文策略的成功率、输入 token 数、缓存命中率、延迟、成本与失败类型。不能仅凭某个 prompt 的一次成功判断设计更好。

## 9. 综合实践：构建一个文档问答 Agent

> 学习补充，以下是框架无关伪代码，不是可直接运行的完整程序。

```python
state = load_checkpoint()
for step in range(MAX_STEPS):
    evidence = retrieve(state.goal, state.open_questions)
    context = build_context(stable_prefix, state, evidence)
    action = model.generate(context, schema=ActionSchema)
    validate_schema(action)
    authorize(action)
    if action.kind == 'finish':
        if verify_answer(action.answer, evidence):
            return action.answer
        state.record('verification failed')
    else:
        result = execute_with_timeout(action)
        state.record(result)
    if context_budget_exceeded(state):
        state = compact_and_preserve_references(state)
    save_checkpoint(state)
return report_incomplete(state)
```

设计实验：使用相同的 30 个文档问答任务，对比 A 全量上下文、B 检索上下文、C 检索加结构化状态。记录正确率、引用准确率、输入输出 token、模型调用次数、端到端延迟和失败原因。重复运行以区分随机波动。若任务需要副作用操作，加入授权、幂等和审计机制。

## 10. 复习题与参考答案

1. **为什么 LM 是生成式模型？** 因为它建模完整序列的联合分布并可采样生成。
2. **为什么直接把概率除以温度再归一化无效？** 公共因子会抵消；应缩放 logits 或对概率做幂变换。
3. **Causal mask 有什么作用？** 阻止当前位置读取未来 token，避免训练中的信息泄漏。
4. **全注意力与线性注意力的主要权衡？** 前者保留直接历史访问，后者通过压缩状态降低长度相关计算与存储。
5. **Midtraining 与 SFT 有什么不同？** 前者常调整语言建模数据分布，后者使用指令示范学习目标行为。
6. **RLVR 为什么也可能失败？** 验证器不完整或有漏洞时，高奖励不等于真实目标达成。
7. **KV Cache 为什么不能消除 decode 的全部开销？** 新 token 仍需计算且通常需要读取历史 KV。
8. **Speculative Decoding 与 Beam Search 的区别？** 前者用草稿和验证加速目标模型生成；后者搜索多个高分序列。
9. **为什么 pass@k 不是实际成功率？** 至少一个候选正确不代表系统能识别并选择它。
10. **结构化输出为何仍需业务校验？** 格式正确不代表内容、权限和意图正确。
11. **为何在 prompt 开头插入内容可能破坏缓存？** 后续 token 的因果历史和位置表示改变。
12. **如何判断 compaction 是否有效？** 在相同任务上测量成功率、信息保留、成本、延迟及重复压缩次数。

## 11. 术语速查

| English | 中文 |
|---|---|
| Autoregressive | 自回归 |
| Logits | 未归一化分数 |
| Nucleus Sampling | 核采样 |
| Causal Attention | 因果注意力 |
| Linear Attention | 线性注意力 |
| Cross Entropy | 交叉熵 |
| Midtraining | 中期训练 |
| RLVR | 可验证奖励强化学习 |
| Prefill / Decode | 预填充 / 解码 |
| KV Cache | 键值缓存 |
| Roofline | 性能上限模型 |
| Speculative Decoding | 推测解码 |
| Inference-time Scaling | 推理时扩展 |
| Constrained Decoding | 约束解码 |
| Context Rot | 上下文退化 |
| Compaction | 上下文压缩 |
| RLM | 递归语言模型 |

## 12. 延伸阅读（课件所列资料，未额外联网核验）

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention](https://arxiv.org/abs/2006.16236)
- [RULER](https://arxiv.org/abs/2404.06654)
- [DataComp-LM](https://arxiv.org/abs/2406.11794)
- [SWE-smith](https://arxiv.org/abs/2504.21798)
- [Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318)
- [Large Language Monkeys](https://arxiv.org/abs/2407.21787)
- [Self-Consistency](https://arxiv.org/abs/2203.11171)
- [SGLang](https://arxiv.org/abs/2312.07104)
- [Toolformer](https://arxiv.org/abs/2302.04761)
- [OOLONG](https://arxiv.org/abs/2511.02817)
- [Recursive Language Models](https://arxiv.org/abs/2512.24601)

## 13. 本讲总结

Agent 是建立在概率模型上的软件系统。模型架构决定信息交互方式和推理资源需求；训练决定模型的能力与行为倾向；解码和推理预算决定如何使用这些能力；结构化接口与上下文工程则将概率输出转化为可验证、可维护的应用流程。下一讲将进一步讨论 RAG。

建议学习顺序：先掌握概率与 attention，再学习训练与推理成本，最后完成上下文策略对照实验。原课件的图表主要以机制和定性结论整理，未复刻实验曲线或未经核验的数值。示例代码未执行验证。
