## Review setup
- **Input scope** 全文（含摘要、方法、验证、应用、讨论、结论）
- **Assessment boundary** 仅基于提供的稿件文本进行评估，不涉及外部数据或代码验证
- **Shared manuscript claim summary** 作者提出 DeHierTAD，一种基于双层迭代策略的层次化 TAD 识别算法，声称其能检测深达 14 级的嵌套 TAD 结构，并通过表观遗传信号富集、多细胞系应用及与四种现有方法的比较，证明其生物学有效性和竞争性能
- **Visible evidence base** 摘要、方法描述（2.1–2.5 节）、参数选择与鲁棒性分析（3.1 节）、表观遗传富集分析（3.2–3.3 节）、与 TADShop 及四种方法的比较（3.4 节）、跨细胞系应用（4.1 节）、功能分析（4.2 节）、讨论与结论
- **Missing materials affecting confidence** 图 1–8 及 S1–S12 图的具体内容未提供；S1–S9 表数据未提供；代码与软件可用性未说明；TADShop 基准测试的具体统计方法和显著性阈值未详细描述；Pastis-PM2 3D 重建的参数和验证未提供

## Reviewer
- **Overall assessment** 该稿件提出了一种针对层次化 TAD 检测的新算法，在方法设计上有一定新意，尤其是双层迭代策略和动态配对机制。然而，核心结论的支撑证据在多个关键环节存在不足：算法与 OnTAD 的实质性差异未充分量化；生物学验证主要依赖描述性分析，缺乏统计检验；与现有方法的比较在指标选择和公平性上存在疑问；高度嵌套 TAD 的功能解释缺乏直接实验证据。稿件目前处于"方法可行但结论未充分确立"的状态。
- **Who would be interested in the results, and why** 计算基因组学与 3D 基因组领域的研究者会对该方法感兴趣，特别是关注 TAD 层次结构检测和比较的研究组。开发新 TAD caller 的工具类论文在领域内有持续需求，PLoS Genetics 的读者群中也有部分从事染色质结构功能研究的小组可能关注其生物学发现。
- **Major strengths** 1. 算法设计有明确动机，针对深层嵌套 TAD 检测这一真实痛点；2. 双层迭代策略在计算效率上有潜在优势，初步数据支持这一点；3. 跨六个细胞系的应用显示了方法的泛化能力；4. 高度嵌套 TAD 与低表达、低可及性的关联是一个有趣的观察，尽管因果性未确立。
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** 方法新颖性与实质性差异
- **Claim pointer** "DeHierTAD employs a two-layer iteration process instead of a series of sliding windows, and utilizes hierarchical assembly rather than a recursive algorithm"（2.1 节）
- **Evidence pointer** 2.1 节；图 1
- **Concern** 作者承认 DeHierTAD 架构与 OnTAD 相似，但声称的改进（双层迭代 vs 滑动窗口、层次化组装 vs 递归算法）缺乏定量比较来证明这些改动带来了实质性优势。文中未提供 DeHierTAD 与 OnTAD 在相同数据集上的检测结果差异分析，也未说明这些架构改动如何具体改善了深层嵌套 TAD 的检测能力。
- **Why it matters** 如果核心算法改进不能转化为可量化的性能提升，那么"novel algorithm"的定位就缺乏依据。审稿人和读者需要看到并排比较，而不仅仅是描述性声明。
- **Resolution test** 在相同数据集和分辨率下，提供 DeHierTAD 与 OnTAD 的检测结果对比，包括 TAD 数量、边界一致性、层次深度分布及计算效率的定量差异，并说明这些差异的生物学意义。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** 生物学验证的统计严谨性
- **Claim pointer** "The biological fidelity of these boundaries was rigorously validated by distinct epigenetic signal enrichment"（摘要）
- **Evidence pointer** 3.2 节；图 3
- **Concern** 表观遗传富集分析的方法描述不完整。作者定义了 enrichment score，但未说明该评分的统计显著性如何评估。文中提到"one-tailed tests with a significance level of 5%"，但未说明多重检验校正方法，也未提供效应量或置信区间。此外，富集分析仅针对 K562 的 level 1 TAD 进行了详细展示，其他细胞系和层次的分析结果仅在补充材料中提及。
- **Why it matters** "Rigorous validation"需要明确的统计框架。如果富集分析缺乏适当的统计控制，生物学有效性的结论就不可靠。
- **Resolution test** 提供完整的统计检验描述，包括零假设、多重检验校正方法、效应量及置信区间。对至少两个细胞系的主要层次进行同样的分析，以证明结论的普适性。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** 基准比较的公平性与指标选择
- **Claim pointer** "benchmarking against 33 TAD callers via TADShop confirms DeHierTAD's stable performance across multiple metrics"（摘要）
- **Evidence pointer** 3.4 节；图 5
- **Concern** TADShop 比较的具体结果呈现不充分。文中提到 DeHierTAD 在 insulation score 上表现优异，但在结构蛋白富集和组蛋白修饰指标上仅达到平均水平。作者未解释这种差异的原因，也未讨论不同指标之间的权衡。此外，与四种具体方法的比较中，GRINCH 和 deDOC2 在 5 kb 分辨率下未能完成分析，这限制了比较的完整性。
- **Why it matters** 基准测试的目的是展示方法的综合性能。选择性报告有利指标而回避不利指标会削弱结论的可信度。
- **Resolution test** 提供所有评估指标的完整结果，包括 DeHierTAD 排名靠后的指标。讨论不同指标间的权衡及其对方法适用场景的影响。对于未能完成分析的方法，说明原因并讨论这种缺失对比较结论的影响。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 高度嵌套 TAD 的生物学解释
- **Claim pointer** "highly nested TADs may have reduced chromatin accessibility" 及 "These highly nested TADs with reduced chromatin accessibility and reduced transcriptional activity reminded us of heterochromatin and previously reported PcG-mediated repressive domains"（4.2 节）
- **Evidence pointer** 4.2 节；图 8
- **Concern** 高度嵌套 TAD 与低表达、低可及性的关联是描述性观察，缺乏因果证据。作者提到 PcG 介导的抑制域，但在代表性 TAD 中未检测到 EZH2 或 RING1B 富集，这一矛盾未被充分讨论。此外，高度嵌套 TAD 在 A/B 区室中分布相似，这与"抑制性结构单元"的解释存在张力。
- **Why it matters** 如果高度嵌套 TAD 的生物学意义是论文的核心发现之一，那么需要更严谨的证据来支持功能解释，而非仅凭关联性推测。
- **Resolution test** 提供扰动实验（如 CRISPR 编辑边界或敲除候选因子）或至少提供更深入的多组学整合分析，以区分"结构导致功能"与"功能反映结构"的可能性。

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** 参数敏感性与可重复性
- **Claim pointer** "The prominence (P) metric... is determined based on specific dataset characteristics"（2.1 节）
- **Evidence pointer** 2.1 节；3.1 节
- **Concern** P 值的选择被描述为"基于特定数据集特征"，但未提供系统的参数敏感性分析。作者测试了 P 从 0.15 到 0.35 的范围，但未说明不同 P 值对最终 TAD 层次结构的影响程度。此外，Amain 的默认值设定为 1 Mb 的依据是"prior knowledge"，但未提供不同 Amain 下结果稳定性的定量评估。
- **Why it matters** 参数敏感性直接影响方法的可重复性和推广性。如果结果对参数选择高度敏感，那么用户在不同数据集上的应用将面临不确定性。
- **Resolution test** 提供参数敏感性分析，展示 P 和 Amain 在合理范围内变化时，TAD 数量、边界位置和层次深度的变化幅度。建议提供自动参数选择策略或更明确的指导原则。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 方法描述完整性
- **Affected element** 2.3 节 Scorer 模块
- **Evidence pointer** 2.3 节
- **Issue** 公式 (1)–(10) 在文本中以文字描述形式出现，但未以编号公式形式呈现。读者难以准确理解标准化和归一化的具体步骤。
- **Required correction** 以标准数学公式格式呈现所有方程，并明确每个符号的定义和维度。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 结果呈现
- **Affected element** 3.4 节 TADShop 比较
- **Evidence pointer** 图 5
- **Concern** 图 5 的具体内容未提供，无法评估 DeHierTAD 在各项指标上的具体表现。文中提到的"mean"值缺乏具体数值。
- **Required correction** 在正文或补充材料中提供所有比较指标的具体数值和统计检验结果。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 生物学解释
- **Affected element** 4.2 节 功能富集分析
- **Evidence pointer** 图 8a
- **Concern** 功能富集分析仅报告了 top 20 条目，且未提供富集分析的完整统计结果（如 adjusted p-value、基因列表）。
- **Required correction** 提供完整的富集分析结果表，包括所有显著条目、统计显著性和涉及的基因列表。

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** 讨论深度
- **Affected element** 5. Discussion
- **Evidence pointer** 5 节
- **Concern** 讨论部分对高度嵌套 TAD 与异染色质关联的推测缺乏对替代解释的讨论，例如测序深度、比对偏差等技术因素可能造成的影响。
- **Required correction** 增加对技术伪影和替代解释的讨论，增强结论的平衡性。

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** 文献引用
- **Affected element** 全文
- **Evidence pointer** 多处
- **Issue** 部分关键声明缺乏引用支撑，例如"TAD sizes range from 30 kb to 2 Mb"（2.4.1 节）和"PcG proteins can mediate chromatin looping"（4.2 节）。
- **Required correction** 为所有非原创性声明补充适当的文献引用。

## Risk / unsupported claims
- "Rigorous validation" 的表述与当前统计方法描述不匹配，富集分析的显著性检验缺乏多重比较校正
- 高度嵌套 TAD 与低表达、低可及性的关联被赋予功能解释，但缺乏因果证据
- DeHierTAD 与 OnAD 的架构差异被描述为"enhancement"，但未提供定量比较
- TADShop 基准测试中"stable performance"的结论基于选择性呈现的指标
- 跨细胞系的一致性和保守性结论缺乏正式的统计检验
- 3D 重建（Pastis-PM2）的生物学有效性未经验证，仅作为可视化工具使用
- 参数 P 和 Amain 的默认值设定缺乏系统的敏感性分析支撑