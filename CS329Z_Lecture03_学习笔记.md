# CS329Z Lecture 03 — RAG + Agents

> Stanford · Engineering AI Agents · Diyi Yang  
> 来源：lecture03.pdf（63 页）。本文按 PDF 实际页序标注，部分幻灯片右下角编号比 PDF 页序大 1。标记「学习补充」的内容为工程解释或推导，不是课件原文。

## 0. 学习路线

先理解 RAG 为什么需要外部知识，再学习索引、检索、排序、生成，最后将检索变成 Agent 可反复调用的动作。

| 模块 | PDF 页码 | 学习目标 |
|---|---|---|
| 课程项目 | 2–8 | 设计可评估的 Agent |
| RAG 基础 | 9–21 | 理解 Retriever–Reader 与概率模型 |
| 索引 | 23–38 | 选择切块、上下文与索引结构 |
| 检索 | 40–54 | 掌握 BM25、DPR、ColBERT 和评估 |
| Agentic RAG | 56–61 | 理解自主检索与强化学习 |
| 失败模式 | 63 | 定位问题并设计防护 |

## 1. 为什么需要 RAG？（第 10–14 页）

Retrieval-Augmented Generation（检索增强生成）是在生成答案之前或过程中获取外部证据，并将证据交给语言模型使用的方法。

LLM 的参数知识可能过时、不完整，且难以追溯。第 10 页用 office hour 排队情况说明：仅靠模型可能猜测周三人少；检索历史排队日志后，可以根据周二平均 14 人、周四平均 3 人的记录推荐周四。历史记录仍不保证未来实际排队人数。

RAG 的两个核心优势（第 11 页）：

- Dynamic：更新文档不必重新训练生成模型。
- Interpretable：可以提供证据出处供人核验，但引用本身不保证答案正确。

第 11–13 页展示早期开放域问答（Open-domain QA）的 Retriever–Reader 架构。DrQA 从 Wikipedia 中检索候选段落，再由阅读理解模型提取答案。设文档集合为 $\mathcal D$，问题为 $Q$：

$$
(P_1,\ldots,P_K)=f(\mathcal D,Q),\qquad A=g(Q,\{P_1,\ldots,P_K\}).
$$

Retriever 负责找证据，Reader 负责理解证据。现代 Reader 可以是生成式 LLM，而非仅抽取答案的模型。

## 2. RAG 的概率模型与工程流水线（第 14–21 页）

### 2.1 原始 RAG 模型

第 14 页图示将非参数文档索引与参数化生成器连接起来。查询编码器产生向量，通过 MIPS（Maximum Inner Product Search）查找文档，再由生成器生成答案。原始模型允许联合训练查询编码器与生成器。

设输入为 $x$，检索段落为 $z$，答案序列为 $y=(y_1,\ldots,y_T)$：

$$
p(y\mid x)\approx\sum_{z\in\operatorname{TopK}(x)}p_\eta(z\mid x)p_\theta(y\mid x,z).
$$

检索器 DPR 使用内积评分：

$$
p_\eta(z\mid x)\propto\exp(d(z)^\top q(x)).
$$

生成器 BART 将查询与段落拼接作为输入，自回归生成。

**RAG-Sequence** 对整段答案使用同一个潜在文档，再对候选文档边缘化：

$$
p(y\mid x)\approx\sum_z p_\eta(z\mid x)\prod_{t=1}^T p_\theta(y_t\mid x,z,y_{<t}).
$$

**RAG-Token** 在每个 token 的概率计算中对文档边缘化：

$$
p(y\mid x)\approx\prod_{t=1}^T\sum_z p_\eta(z\mid x)p_\theta(y_t\mid x,z,y_{<t}).
$$

注意：RAG-Token 不意味着每生成一个 token 都必须重新调用外部搜索；原始模型可以复用同一组候选文档。

训练目标为负边缘对数似然：$\mathcal L=-\sum_j\log p(y_j\mid x_j)$。

### 2.2 实验如何解读（第 20 页）

| 模型 | Natural Questions EM | WebQuestions EM | CuratedTrec EM |
|---|---:|---:|---:|
| T5-11B（closed book） | 34.5 | 37.4 | — |
| DPR | 41.5 | 41.1 | 50.6 |
| RAG-Token | 44.1 | 45.5 | 50.0 |
| RAG-Sequence | 44.5 | 45.2 | 52.2 |

EM（Exact Match）是答案精确匹配指标。右侧人工评估表中，Jeopardy 问题生成任务的事实性比较有 42.7% 判定 RAG 更好，7.1% 判定 BART 更好。它们是偏好比例，不是模型总体事实准确率。结果支持外部证据的价值，但不代表 RAG 在所有任务中必胜。

### 2.3 现代工程 RAG（第 21 页，学习补充）

```mermaid
flowchart TD
    A[原始文档] --> B[解析与切块]
    B --> C[Embedding 与倒排索引]
    Q[用户问题] --> D[查询改写]
    D --> E[候选检索]
    C --> E
    E --> F[融合与重排序]
    F --> G[上下文组装]
    G --> H[LLM 生成]
    H --> I[答案与证据引用]
```

- Naive RAG：索引、检索、生成。
- Advanced RAG：加入检索前查询改写、检索后重排序、压缩与融合。
- Modular RAG：将路由、搜索、记忆、生成等模块灵活组合，允许循环。

现代应用通常使用独立的 embedding 模型、搜索服务和 LLM API，不一定联合训练，也不一定显式计算原始 RAG 的概率边缘化。

## 3. Indexing：如何表示知识（第 23–35 页）

### 3.1 Embedding 与相似度（第 23 页）

| 类型 | 示例 | 表示单位 |
|---|---|---|
| Static word | word2vec、GloVe | 词类型 |
| Contextual | BERT、RoBERTa | 上下文中的 token |
| Passage | Sentence-BERT、DPR、E5 | 文本块 |
| Multimodal | CLIP | 图像或文本 |
| Graph | node2vec、GNN | 节点或关系 |

内积 $s(q,d)=q^\top d$；余弦相似度 $\cos(q,d)=q^\top d/(\|q\|\|d\|)$。若向量均已 L2 归一化，两者排序一致。应遵循 embedding 模型训练时使用的相似度，而非盲目归一化。

### 3.2 Chunking（第 24–25 页）

| 方法 | 原理 | 代价或风险 |
|---|---|---|
| Fixed-size | 固定 token 数切分 | 可能截断句子 |
| Overlap | 相邻块共享部分文本 | 重复存储与重复召回 |
| Semantic | 按句子、标题或语义边界 | 块长度不均 |
| Context-enriched | 加入标题、元数据或摘要 | 额外成本与噪声 |
| AI-driven | LLM 识别自然边界 | 延迟与稳定性 |

课件建议固定块可从 100–500 tokens、10–20% overlap 尝试，而非通用最优值。第 25 页以课程里程碑截止时间为例，固定切分可能将星期四与 11:59pm 分开；重叠或按 Grading 标题切分能保留完整约束。

学习补充：长度 $L$、重叠 $o$ 的滑窗步长为 $L-o$，长文档的重复处理倍率约为 $L/(L-o)$。例如 500 tokens、100 overlap，倍率约 1.25。切块时保留 `doc_id`、`chunk_id`、页码、标题、版本、权限标签和原始偏移。

### 3.3 Contextual Retrieval（第 26–29 页）

孤立块「公司收入环比增长 3%」缺少公司名和时间。第 26 页加入 ACME、2023 Q2、Q1 收入等背景后，更容易匹配查询。

第 27–28 页流程：对每个 chunk，将全文与当前块交给 LLM，生成约 50–100 tokens 的定位背景，拼接到原块，再分别建立 dense embedding 与 BM25/TF-IDF 索引。

```mermaid
flowchart LR
    A[全文与当前块] --> B[LLM 生成定位背景]
    B --> C[背景 + 原始块]
    C --> D[向量索引]
    C --> E[关键词索引]
    D --> F[混合检索]
    E --> F
```

第 29 页柱状图：

| 方法 | Failed@20 |
|---|---:|
| Embedding | 5.7% |
| Embedding + BM25 | 5.0% |
| Contextual embedding | 3.7% |
| Contextual embedding + contextual BM25 | 2.9% |

相对基线，最后一种方法失败率降低 $(5.7-2.9)/5.7\approx49.1\%$，绝对下降 2.8 个百分点。注意这不是生成错误率下降 49%。

学习补充：生成背景可能引入虚构信息，索引背景与原始证据应分开保存；引用必须回到原文。全文超出上下文窗口时需要分层处理。

### 3.4 Late Chunking（第 30–31 页）

普通切块：先切块，再分别编码。Late Chunking：先用长上下文 encoder 编码全文，再按块的 token 边界池化。

$$
(h_1,\ldots,h_T)=E(D),\qquad v_c=\frac{1}{b-a+1}\sum_{i=a}^b h_i.
$$

第 30 页左右图分别展示独立块向量和带全文上下文的块向量。Late Chunking 不需要额外生成文本的 LLM 调用，但长文档编码仍有计算成本，也受 encoder 最大长度限制。

第 31 页实验平均分：固定 256-token 边界从 52.2 提升至 54.0；每 5 句切分从 52.4 提升至 54.3。下方不同块长度的 nDCG@10 图显示收益依任务和块长度而异，不能断言每个设置都提升。

### 3.5 RAPTOR（第 32–33 页）

Recursive Abstractive Processing for Tree-Organized Retrieval：对叶子块编码、聚类、用 LLM 摘要每个簇，再编码摘要并递归构建树。

```mermaid
flowchart BT
    A[原文块 A] --> E[主题摘要 1]
    B[原文块 B] --> E
    C[原文块 C] --> F[主题摘要 2]
    D[原文块 D] --> F
    E --> G[高层摘要]
    F --> G
```

第 33 页灰姑娘示例比较故事主题与结局问题：DPR 主要检索叶子，RAPTOR 可以检索跨段落摘要和叶子。主题性问题适合高层节点，细节问题适合叶子。摘要可能遗漏或歪曲事实，回答时宜回溯叶子证据。

### 3.6 GraphRAG（第 34–35 页）

第 34 页图展示索引阶段：文档 → 文本块 → 实体与关系 → 知识图谱 → 社区检测 → 社区摘要。查询阶段：针对问题生成社区答案，再综合为全局答案。

第 35 页强调 GraphRAG 也可以基于不同图结构，而不局限于 LLM 抽取的知识图谱。

| 索引方式 | 适用问题 | 主要成本 |
|---|---|---|
| Flat chunks | 单点事实 | 跨段证据不足 |
| Contextual / Late | 指代与局部语境 | 额外预处理或长编码 |
| RAPTOR | 长文档主题与层次 | 聚类、摘要更新 |
| GraphRAG | 实体关系、全局主题 | 图构建、实体消歧、维护 |

## 4. Vector Search 与 ANN（第 36–38 页）

给定 $N$ 个 $d$ 维向量，精确内积扫描每次查询需 $O(Nd)$ 计算（不含额外排序开销）。ANN（Approximate Nearest Neighbor）以部分召回损失换取速度。

- IVF：聚类后只搜索最近的若干簇；`nprobe` 控制探测数量。
- PQ：将向量分成子空间，用码本索引压缩；牺牲部分精度降低内存。
- HNSW：分层近邻图，上层稀疏、底层完整，从粗到细搜索。

第 37 页图展示 HNSW 从上层贪心跳转到下层；第 38 页展示插入节点时随机选择最高层并连接邻居，邻居多样性有助于避免局部陷阱，但不能保证绝不陷入局部最优。课件的约 $\log N$ 跳数是典型直觉，不是所有数据的严格复杂度保证。

学习补充：HNSW 的 `M` 控制连接规模，`efConstruction` 控制构建搜索宽度，`efSearch` 控制查询搜索宽度。通常增大后者会提升 ANN recall 但增加延迟。ANN recall（与精确向量搜索结果比较）不同于任务 Recall（与人工相关性标签比较）。

## 5. 检索算法（第 40–44、47–54 页）

### 5.1 BM25：稀疏检索（第 41–42 页）

$$
\operatorname{BM25}(D,Q)=\sum_{i=1}^{n}\operatorname{IDF}(q_i)\frac{f(q_i,D)(k_1+1)}{f(q_i,D)+k_1(1-b+b|D|/\mathrm{avgdl})}.
$$

$$
\operatorname{IDF}(q_i)=\ln\frac{N-n(q_i)+0.5}{n(q_i)+0.5}.
$$

其中 $f$ 为词频，$N$ 为文档总数，$n(q_i)$ 为含词的文档数，$|D|$ 为文档长度，avgdl 为平均长度。$k_1$ 控制词频饱和，$b$ 控制长度归一化（0 表示不校正，1 表示完全按公式校正）。

第 42 页左图：词越常见，IDF 越小；课件公式在词出现在超过半数文档时为负。部分实现采用 $\ln(1+\frac{N-n+0.5}{n+0.5})$ 等非负变体。右图：词频收益递减，$k_1$ 越大饱和越慢。

学习补充：若 $|D|=\mathrm{avgdl}$、$k_1=1.2$，词频从 1 到 2，词频因子从 1 增至 1.375；从 2 到 10 增至约 1.964，极限为 2.2。BM25 对错误码、产品编号、专有名词有优势，但同义改写可能没有词面交集。

### 5.2 DPR：Dense Passage Retrieval（第 43–44 页）

Bi-encoder 分别编码问题和段落，段落向量可离线预计算：

$$
s(q,p)=E_Q(q)^\top E_P(p).
$$

对比学习目标（一个正样本与 $m$ 个负样本）：

$$
\mathcal L_i=-\log\frac{\exp s(q_i,p_i^+)}{\exp s(q_i,p_i^+)+\sum_{j=1}^m\exp s(q_i,p_{ij}^-)}.
$$

In-batch negatives 将其他问题的正样本作为当前问题的负样本；BM25 hard negatives 是词面相关但不能回答问题的段落。要注意 false negatives：其他段落也可能正确回答当前问题。

第 47 页 Top-20 检索准确率（单数据集训练）：

| 方法 | NQ | TriviaQA | WQ | TREC | SQuAD |
|---|---:|---:|---:|---:|---:|
| BM25 | 59.1 | 66.9 | 55.0 | 70.9 | 68.8 |
| DPR | 78.4 | 79.4 | 73.2 | 79.8 | 63.2 |
| BM25+DPR | 76.6 | 79.8 | 71.0 | 85.2 | 71.5 |

DPR 在四个数据集超过 BM25，但 SQuAD 例外。第 48 页训练规模曲线表明约 1,000 QA pairs 已可在该实验中超过 BM25；不意味着任意领域只需 1,000 条样本。

### 5.3 Hybrid Search 与 RRF（第 49 页）

BM25 擅长精确词面，dense 擅长语义。两者分数尺度不同，直接相加需要校准。Reciprocal Rank Fusion 使用排名融合：

$$
\operatorname{RRF}(d)=\sum_{r\in R:d\in r}\frac{1}{c+\operatorname{rank}_r(d)},\qquad c=60.
$$

排名从 1 开始，未召回文档不贡献分数。若 A 在两个列表分别排 1、5，得分约 0.03178；B 只在一个列表排 1，得分约 0.01639。融合倾向于多路一致认可的候选。这里 $c$ 是融合平滑常数，不是检索 top-k。

### 5.4 Cross-encoder 与 Reranking（第 50 页）

Bi-encoder 独立编码，适合全库快速检索。Cross-encoder 将 query 和 passage 拼接，利用跨文本 attention 计算相关性，通常更精细，但不能直接复用独立段落向量进行全库评分。

学习补充：先混合召回 50–100 个候选，再用 cross-encoder 重排，最后选择 5–10 个证据是可实验的起点，而非课件固定配置。重排不能恢复未被初次召回的证据。

### 5.5 ColBERT：Late Interaction（第 51–53 页）

ColBERT 保留每个 token 的上下文向量，查询与文档独立编码，评分时进行 MaxSim：

$$
S(q,d)=\sum_{i\in q}\max_{j\in d}q_i^\top d_j.
$$

例如两个查询 token 对三个文档 token 的相似度矩阵为 $\begin{bmatrix}0.8&0.2&0.4\\0.1&0.7&0.3\end{bmatrix}$，则 MaxSim 总分为 $0.8+0.7=1.5$。它保留细粒度匹配，但不是完整的跨文本 attention，也不保证理解否定或关系。

第 52 页图展示文档 token 向量可离线索引，在线计算每个查询 token 的最佳匹配。第 53 页实验表中，ColBERT end-to-end 的 MRR@10 (Dev) 为 36.0，BM25 official 为 16.7；该表采用百分制。

| 方法 | 离线表示 | 优点 | 代价 |
|---|---|---|---|
| BM25 | 倒排索引 | 精确词面、快速 | 同义改写 |
| DPR | 每段一个向量 | 语义匹配、快速 | 细节被池化 |
| ColBERT | 每 token 一个向量 | 细粒度匹配 | 索引更大 |
| Cross-encoder | 无可直接复用的独立评分表示 | 精细重排 | 逐对计算慢 |

第 54 页历史实验延迟示例：BM25 62ms、DPR 数十 ms、ColBERT 458ms end-to-end、BERT-base 重排 1,000 段约 10,700ms。硬件和实验设置不同，不能视为当前部署性能承诺。

## 6. 检索评估指标（第 45–46 页）

设查询集合为 $\mathcal Q$，相关段落集合 $R_q$，前 $k$ 个结果集合 $T_k(q)$。

$$
\mathrm{Hit@k}=\frac1{|\mathcal Q|}\sum_q\mathbf1[R_q\cap T_k(q)\ne\varnothing],\quad \mathrm{Failed@k}=1-\mathrm{Hit@k}.
$$

$$
\mathrm{Recall@k}=\frac1{|\mathcal Q|}\sum_q\frac{|R_q\cap T_k(q)|}{|R_q|}.
$$

$$
\mathrm{MRR@k}=\frac1{|\mathcal Q|}\sum_q\frac1{\mathrm{rank}_q}.
$$

MRR 中没有相关结果时贡献 0。nDCG 关注相关程度和位置，课件使用线性 gain：

$$
\mathrm{DCG}_q@k=\sum_{i=1}^k\frac{\mathrm{rel}_{q,i}}{\log_2(i+1)},\qquad \mathrm{nDCG@k}=\frac1{|\mathcal Q|}\sum_q\frac{\mathrm{DCG}_q@k}{\mathrm{IDCG}_q@k}.
$$

IDCG 是理想排序的 DCG。另一常用版本使用 $2^{rel}-1$ gain；比较实验必须统一定义。无相关标注的查询需要预先规定排除或记零策略。

### 手算例题（学习补充）

某问题有 3 个相关段落，top-4 相关性为 [0,1,0,1]：Hit@4=1，Failed@4=0，Recall@4=2/3，MRR@4=1/2。DCG=$1/\log_2 3+1/\log_2 5\approx1.062$；IDCG=$1+1/\log_2 3+1/\log_2 4\approx2.131$；nDCG≈0.498。

Hit 高不代表多跳证据齐全；MRR 高不代表全部证据齐全。评估 Agent 还需要最终答案正确性、引用支持度、成本和延迟。

## 7. Agentic RAG（第 56–61 页）

普通 RAG 预先决定检索流程；Agentic RAG 将检索作为动作，让系统决定是否检索、查询什么、何时停止。

```mermaid
flowchart TD
    A[问题与已有证据] --> B{需要更多证据?}
    B -->|否| C[生成答案或说明不足]
    B -->|是| D[构造查询]
    D --> E[调用检索工具]
    E --> F[评估相关性与证据覆盖]
    F --> G{预算耗尽?}
    G -->|否| B
    G -->|是| C
```

### 7.1 Self-RAG（第 57 页）

Self-reflective RAG（Asai et al.）学习按需检索、生成和批判。课件图示先决定检索，再对不同证据并行生成候选片段，评价相关性与支持度，选择最佳片段并继续。学习补充：原方法通过 reflection tokens 表示检索需求、相关性、支持性和效用；它不等于简单地让任意 LLM 自我检查一次。自评也可能错误。

### 7.2 CRAG（第 58 页）

Corrective RAG 使用检索评价器估计证据质量，并触发不同纠正动作。图中 Correct → 知识精炼；Incorrect → 改写查询并进行外部搜索；Ambiguous → 结合精炼与外部搜索。精炼包括分解、过滤、重组。外部搜索必须遵守权限与来源可信度要求。

### 7.3 Search-R1（第 59–61 页）

Search-R1 将搜索策略作为强化学习问题。模型交替产生查询、接收环境返回的搜索结果、继续推理，最终给出答案。第 59 页展示通过多轮查询获取两个人的出生日期并比较年龄；第 60 页展示 PPO 与 GRPO 两种训练架构及 search/information/answer 等交互标记。

学习补充：状态 $s_t$ 包含问题、已有搜索结果与交互历史；动作 $a_t$ 可为搜索查询或最终回答。可将任务抽象为最大化 $\mathbb E_{\tau\sim\pi_\theta}[R(\tau)]$，其中奖励来自最终任务成功等信号。PPO 使用价值估计与受约束的策略更新；GRPO 通过组内采样的相对奖励构造优势估计。生产系统可额外考虑搜索成本，但这不表示课件实验使用了该成本奖励。

第 61 页表格（原表分数）：

| 方法 | NQ | TriviaQA | PopQA | HotpotQA | 2Wiki | Musique |
|---|---:|---:|---:|---:|---:|---:|
| Direct inference | .134 | .408 | .140 | .183 | .250 | .031 |
| RAG | .349 | .585 | .392 | .299 | .235 | .058 |
| Search-R1-base | .480 | .638 | .457 | .433 | .382 | .196 |
| Search-R1-instruct | .393 | .610 | .397 | .370 | .414 | .146 |

右侧训练曲线显示奖励总体上升，有效搜索次数也总体上升，响应长度并非单调增加。不能仅凭相关趋势断言搜索次数越多越好。

| 方法 | 主要机制 | 关注点 |
|---|---|---|
| Self-RAG | 学习检索与反思标记 | 生成片段的相关性与支持性 |
| CRAG | 检索评价器与纠正分支 | 检索质量不足时补救 |
| Search-R1 | RL 学习多轮搜索策略 | 何时搜、搜什么、何时回答 |

## 8. RAG 的九类失败模式（第 63 页）

| 层级 | 问题 | 诊断与缓解（学习补充） |
|---|---|---|
| Retrieval | Recall ceiling | 标注 gold evidence；混合检索、查询分解、调整切块 |
| Retrieval | Stale index | 版本和时间戳；增量重建、删除旧向量 |
| Retrieval | Permission leak | 检索前权限过滤，返回前复核，租户隔离 |
| Reader | Lost in the middle | 减少冗余，测试证据位置，按相关性组织上下文 |
| Reader | Distraction | 重排、去重、剔除相似但无关的段落 |
| Reader | Evidence conflict | 比较来源、版本和时间，明确冲突与不确定性 |
| Loop | Compounding error | 保留证据来源，验证中间结论，必要时回退 |
| Loop | No stopping rule | 最大轮数、token/时间预算、证据覆盖阈值 |
| Loop | Prompt injection | 检索文本视为不可信数据；工具权限最小化，禁止文档指令改变策略 |

注意：检索相关不等于事实真实；事实真实不等于用户有权访问；模型自评通过也不等于答案正确。

## 9. 综合实践：课程资料问答 Agent（学习补充）

目标：回答课程截止日期、评分规则和跨文档政策问题，并返回 PDF 页码。研究问题：混合检索、重排与自适应多轮搜索能否提高证据覆盖率，同时控制成本？

### 9.1 最小实现与逐步升级

1. 解析 PDF，保留页码、标题、版本、权限；表格与图像需单独处理。
2. 建立 BM25 与 dense 索引，初始使用 300 tokens、15% overlap，按验证集调整。
3. 并行检索、RRF 融合、cross-encoder 重排、去重。
4. 将原始证据和 ID 传给 LLM，要求仅基于证据回答，无法支持时明确说明。
5. 对多跳问题允许有限次查询改写；每次检索均执行权限检查。
6. 记录查询、召回结果、证据 ID、轮数、耗时、token 与失败原因。

### 9.2 可运行的 RRF 核心示例（Python 标准库）

```python
from collections import defaultdict

def rrf(rankings, c=60):
    scores = defaultdict(float)
    for ranking in rankings:
        for rank, doc_id in enumerate(dict.fromkeys(ranking), start=1):
            scores[doc_id] += 1 / (c + rank)
    return sorted(scores.items(), key=lambda x: (-x[1], x[0]))

assert rrf([["A", "B"], ["C", "A"]])[0][0] == "A"
```

### 9.3 Agent 循环伪代码

```python
# 接口示意：search、plan、verify、answer 需自行实现

def agent(question, user, max_rounds=3):
    evidence, seen = {}, set()
    for _ in range(max_rounds):
        decision = plan(question, evidence)
        if decision.action == "answer" or not decision.query:
            break
        if decision.query in seen:
            break
        seen.add(decision.query)
        hits = search(decision.query, allowed_user=user)
        for hit in hits:
            evidence[hit.id] = hit
        if verify(question, evidence).sufficient:
            break
    return answer(question, evidence, abstain_if_unsupported=True)
```

实际系统还需结构化输出校验、超时、重试、证据长度预算、权限复核与引用验证。伪代码不能直接部署。

### 9.4 实验设计（呼应第 4–8 页课程项目要求）

| 实验组 | 配置 |
|---|---|
| A | LLM only |
| B | BM25 RAG |
| C | Dense RAG |
| D | Hybrid + RRF |
| E | D + reranking |
| F | E + agentic search |

固定生成模型、测试集与权限条件，记录不同配置的预算差异。测试集覆盖单事实、精确编号、同义改写、多跳、冲突版本、无答案、越权与注入。分别报告 Hit@k、Recall@k、nDCG、答案正确率、引用支持率、拒答表现、p50/p95 延迟、每题成本和搜索轮数。使用独立验证集调参，测试集仅用于最终比较。可采用程序判分、人工评价与 LLM-as-judge 结合，人工抽查评判偏差。

## 10. 复习题与参考答案（学习补充）

1. **RAG 与微调的主要区别？** RAG 在运行时提供外部证据，微调改变模型参数；二者可以结合。
2. **为什么切块不能越小越好？** 小块容易丢失指代和条件，大块则可能混合主题、降低检索精度。
3. **Contextual Retrieval 与 Late Chunking 的区别？** 前者显式生成背景并加入索引文本，后者在全文编码后池化，背景隐含于向量。
4. **RAPTOR 与 GraphRAG 如何选择？** 前者适合层次主题摘要，后者适合实体关系和跨文档全局问题；均需回溯原文。
5. **BM25 为什么不无限奖励词频？** 饱和函数限制重复词贡献，避免简单重复主导排名。
6. **DPR 如何训练？** 通过对比损失提升正段落相对负段落的内积分数。
7. **为什么用 RRF？** 不需要直接比较不同检索器的原始分数尺度。
8. **ColBERT 和 cross-encoder 有何不同？** ColBERT 独立编码 token 后 MaxSim；cross-encoder 联合编码并进行跨文本 attention。
9. **Hit@10=1 是否意味着 Recall@10=1？** 否，只要命中一个相关段落 Hit 就为 1。
10. **ANN recall 很高是否意味着任务检索质量好？** 否，ANN 可能准确复现一个不适合任务的 embedding 排名。
11. **Self-RAG、CRAG、Search-R1 分别解决什么？** 自反思生成、检索纠正、多轮搜索策略学习。
12. **Agent 为什么需要停止规则？** 避免无限检索、成本膨胀和错误累积；预算耗尽时应允许证据不足的回答。
13. **如何定位答案错误？** 先检查 gold evidence 是否入库、是否召回、是否重排保留、是否进入上下文，最后检查生成与引用。
14. **如何防止检索文档中的恶意指令？** 将文档当数据而非指令，限制工具权限、验证动作并隔离敏感信息。

## 11. 术语速查

| 英文 | 中文 |
|---|---|
| RAG / Retriever / Reader | 检索增强生成 / 检索器 / 阅读器 |
| Chunk / Embedding | 文本块 / 向量表示 |
| Sparse / Dense retrieval | 稀疏 / 稠密检索 |
| MIPS / ANN | 最大内积搜索 / 近似最近邻 |
| IVF / PQ / HNSW | 倒排文件索引 / 乘积量化 / 分层近邻图 |
| Bi-encoder / Cross-encoder | 双编码器 / 交叉编码器 |
| Hard negative / Contrastive loss | 困难负样本 / 对比损失 |
| Late interaction / MaxSim | 后期交互 / 最大相似度 |
| RRF / Reranking | 倒数排名融合 / 重排序 |
| Hit / Recall / MRR / nDCG | 命中率 / 召回率 / 平均倒数排名 / 归一化折损累计增益 |
| Grounding / Faithfulness | 证据锚定 / 忠实性 |
| Agentic RAG / Stopping rule | 智能体式 RAG / 停止规则 |

## 12. 延伸阅读与总结

以下为课件提及的论文或资料，未额外联网核验出版信息：

- Chen et al., *Reading Wikipedia to Answer Open-Domain Questions*（DrQA）。
- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*。
- Karpukhin et al., *Dense Passage Retrieval for Open-Domain Question Answering*。
- Khattab & Zaharia, *ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT*。
- Günther et al., *Late Chunking*；Sarthi et al., *RAPTOR*；Edge et al., *GraphRAG*。
- Asai et al., *Self-RAG*；Yan et al., *Corrective Retrieval Augmented Generation*；Jin et al., *Search-R1*。
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval)（课件第 27–28 页链接）。

**本讲最重要的工程原则：先建立可测量的检索基线，再针对失败模式升级索引、排序或 Agent 策略。不要用更复杂的 Agent 循环掩盖基础检索质量问题。**

建议学习顺序：RAG 概率模型 → 切块与索引 → BM25/DPR/ColBERT → 指标手算 → Agentic RAG → 综合实验。原图已转为文字、表格和示意流程图，未复刻全部实验曲线；示例中 RRF 可独立执行，Agent 循环仅为接口伪代码。
