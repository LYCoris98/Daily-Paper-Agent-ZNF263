## 01 基本信息
- **标题**：WLoops: appropriate background model in scale-space representation of Hi-C maps improves detection of chromatin loops
- **作者**：Soibam, Benjamin
- **单位**：未提供
- **期刊/平台**：Frontiers in Bioinformatics
- **年份**：2026
- **论文类型**：方法学改进论文（算法改进 + 实证验证）
- **领域**：三维基因组学 / Hi-C 数据分析 / 染色质环检测
- **关键词**：Hi-C、染色质环、尺度空间、背景模型、Weibull 分布、Mustache
- **DOI**：10.3389/fbinf.2026.1986674
- **代码**：https://github.com/lncRNAAddict/WLoops
- **数据**：GM12878、K562 Hi-C（Rao et al., 2014）；HUVEC Hi-C；小鼠 ESC micro-C；CTCF ChIP-seq（GSE30263）；RAD3/SMC3 ChIP-seq（GSM803416, GSM935376）；CHIA-PET（GSM1872886）；HiChIP（GSE80820）
- **阅读日期**：未提供
- **在 cpdch 基因家族方向中的位置**：该文与 cpdch 基因家族无直接关联，属于染色质环检测算法改进方向。对本课题的可借鉴之处在于：Hi-C 数据分析中背景模型选择对检测结果的影响逻辑，可迁移至 cpdch 基因相关染色质互作分析中。

## 02 一句话总结
本文发现 Mustache 工具在尺度空间表示 Hi-C 图谱时使用的指数分布并非最优背景模型，通过改用 Weibull 分布作为背景模型，在不改变环检测算法的情况下，在 GM12878 和 K562 细胞系中额外检测到数千个此前遗漏的染色质环，并通过 APA 富集、CTCF/黏连蛋白结合及 CHIA-PET/HiChIP 数据交叉验证了这些新环的生物学可信度。

## 03 研究问题
- **具体问题**：在基于尺度空间（scale-space）的 Hi-C 染色质环检测方法中，背景模型的选择是否影响检测结果？Mustache 使用的指数分布是否为最优背景模型？
- **为什么重要**：染色质环的准确检测是理解基因组功能（如增强子-启动子互作、基因调控）的基础。如果背景模型不恰当，会导致大量真实环被遗漏或假阳性环被保留，影响下游生物学结论。
- **现有方法为何不足**：Mustache 是当前主流的基于尺度空间的环检测工具，但其论文中缺乏对背景分布选择的实证依据——即为何选择指数分布而非其他分布，没有系统比较。
- **精确研究问题**：Can replacing the exponential background model with a Weibull distribution in the scale-space representation of Hi-C maps improve the detection of chromatin loops?

## 04 背景与发展脉络
*（标注：以下脉络为「经外部核验」——基于本文引用及领域常识）*

1. **第一代：固定分辨率局部富集方法**（HICCUPS, Rao et al., 2014；SIP, Rowley et al., 2020；cLoops, Cao et al., 2020）
   - 优点：无需标记数据，无监督检测
   - 局限：使用固定分辨率表示 Hi-C 图谱，不同大小/尺度的环无法被统一正确评估

2. **第二代：尺度空间方法**（Mustache, Roayaei Ardakany et al., 2020）
   - 优点：引入 Difference-of-Gaussians (DoG) 多尺度响应，可检测不同尺度的环；将环视为图像特征而非计数离群值
   - 局限：背景模型（指数分布）缺乏实证支持，可能影响显著性评估

3. **本文位置**：在 Mustache 框架内，不改动环检测算法，仅替换背景模型为 Weibull 分布，验证背景模型选择的重要性，并发布改进工具 WLoops。

## 05 核心痛点

| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| 背景模型选择缺乏实证 | Mustache 论文未提供选择指数分布作为背景模型的实验依据 | 作者推测可能是默认选择或未系统比较多种分布 | Results 节 "the Mustache paper lacks empirical evidence on the choice of background distribution" |
| 指数分布拟合不佳 | 在 GM12878 和 K562 的 Hi-C 数据中，指数分布对 DoG 响应的拟合劣于 Weibull 分布 | Weibull 分布具有额外形状参数，能更灵活地适配数据 | Results 节 图 1：Weibull 分布平均 RSS 最低；Supplementary Table S1：AIC 和 Anderson-Darling 统计量均支持 Weibull |
| 真实环被遗漏 | 使用指数分布时，部分真实环因显著性被低估而被过滤 | 不合适的背景模型导致 p 值计算偏差 | Results 节 图 2：Weibull 分布额外检测到 7,405（GM12878）和 2,770（K562）个环 |
| 新检测环的可信度存疑 | 新检测到的环需要独立证据支持 | 需要 APA 富集、蛋白结合、其他互作实验数据验证 | Results 节 图 3、CTCF/Cohesin 重叠分析、CHIA-PET/HiChIP 比较 |

## 06 核心思想

**1) 表面方法**：
保持 Mustache 的尺度空间环检测算法不变，仅将背景模型从指数分布替换为 Weibull 分布，重新计算每个候选环（blob）的 p 值，然后应用相同的 FDR 阈值筛选环。

**2) 核心洞察**：
在尺度空间表示中，DoG 响应的背景分布并非天然服从指数分布。Weibull 分布因具有形状参数（shape parameter）和尺度参数，能更灵活地拟合不同局部区域的背景 DoG 响应分布。当背景模型更准确时，p 值计算更精确，从而能保留此前被错误低估显著性的真实环。

**3) 可能的普适教训** [Analysis]：
- 在计算生物学中，统计模型的"默认选择"（如指数分布、正态分布）往往缺乏实证检验。当算法性能受限时，检查基础统计假设是否成立，可能比更换整个算法更有效。
- 背景模型的选择对下游检测结果的影响可能被低估——本文仅替换背景模型就发现了数千个新环，说明统计建模细节在生物信息学工具中的重要性。
- 对 cpdch 基因家族研究而言，若涉及 Hi-C 互作分析，背景模型的选择同样可能影响 cpdch 相关互作位点的检测灵敏度。

## 07 方法总览

- **输入**：Hi-C 接触矩阵（5 kb 或 10 kb 分辨率），来自 Rao et al. (2014) 的 GM12878、K562 数据，以及 HUVEC Hi-C 和小鼠 ESC micro-C 数据
- **输出**：检测到的染色质环列表（含坐标、p 值、FDR）
- **核心模块**：
  1. 尺度空间表示：对 Hi-C 图谱应用 DoG 变换，检测多尺度 blob
  2. 背景模型拟合：在局部区域拟合 Weibull 分布（替代指数分布）到 DoG 响应绝对值
  3. 显著性计算：基于 Weibull 分布计算每个 blob 的 p 值
  4. 多重检验校正：Benjamini-Hochberg 过程控制 FDR
- **训练**：无监督方法，无训练阶段
- **工具**：Python（distfit 包用于分布拟合）；blob 检测算法直接取自 Mustache
- **反馈回路**：无（静态分析流程）
- **文字流程**：Hi-C 图谱 → 分块 → 每块应用 DoG 多尺度变换 → 检测局部极大值作为候选环 → 在候选环邻域拟合 Weibull 分布到 DoG 响应绝对值 → 计算 p 值 → BH 校正 → FDR < 0.1 的候选环作为最终输出

## 08 核心模块拆解

| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| 尺度空间 blob 检测（继承自 Mustache） | 在多尺度 DoG 响应中检测局部极大值作为候选环 | 环在不同尺度下呈现不同大小的 blob，多尺度检测可捕获不同尺寸的环 | 输入：Hi-C 图谱；输出：候选环坐标 | 原文引用 Mustache 论文 | 移除后无法检测环（整个方法失效） |
| 背景模型拟合（Weibull 分布） | 对候选环邻域的 DoG 响应绝对值拟合 Weibull 分布 | 需要精确的背景分布来计算 p 值 | 输入：候选环邻域 DoG 响应值；输出：Weibull 分布参数（形状、尺度） | Results 图 1：Weibull 拟合 RSS 最低；Supplementary Table S1：AIC 和 Anderson-Darling 统计量支持 | 替换回指数分布后，检测到的环数量减少（GM12878 少 7,405 个，K562 少 2,770 个）——实测效应 |
| p 值计算与 FDR 校正 | 基于背景分布计算每个候选环的显著性，并用 BH 过程控制 FDR | 需要统计阈值来区分真实环与噪声 | 输入：Weibull 分布参数 + 候选环 DoG 值；输出：校正后 p 值、FDR < 0.1 的环集 | Results 图 2 | 移除 FDR 校正会导致大量假阳性；移除 Weibull 背景则回到 Mustache 结果——实测效应 |
| APA 验证 | 聚合所有检测环的 Hi-C 信号，评估中心富集程度 | 独立验证检测环是否真实富集互作信号 | 输入：检测环列表 + Hi-C 图谱；输出：APA 分数、热图 | Results 图 2、图 3 | 无此模块则无法评估检测环质量——预期效应 |
| 生物学特征重叠分析 | 与 CTCF/Cohesin 结合位点、CHIA-PET/HiChIP 互作比较 | 建立检测环的生物学可信度 | 输入：环列表 + ChIP-seq/CHIA-PET/HiChIP 数据；输出：重叠百分比 | Results 节 "Chromatin loops show significant overlap..." | 无此模块则缺乏生物学验证——预期效应 |

## 09 关键公式符号

本文核心公式为 p 值计算框架（继承自 Mustache 并替换背景分布）：

1. **p 值定义**（Mustache 原始框架）：
   P_σk(x,y) = Pr(X > D(x,y))
   其中 D(x,y) 为位置 (x,y) 的 DoG 响应值，X 为背景分布随机变量

2. **指数分布**（Mustache 原始背景模型）：
   f(x; λ) = λe^(-λx)，x ≥ 0
   其中 λ 为速率参数

3. **Weibull 分布**（本文替换的背景模型）：
   f(x; k, λ) = (k/λ)(x/λ)^(k-1) e^(-(x/λ)^k)，x ≥ 0
   其中 k 为形状参数，λ 为尺度参数
   - 当 k = 1 时，Weibull 分布退化为指数分布，说明指数分布是 Weibull 分布的特例

4. **RSS（残差平方和）**：用于比较不同分布对 DoC 响应数据的拟合优度
   RSS = Σ(y_i - f(x_i))²

5. **AIC（赤池信息准则）**：考虑模型复杂度的拟合比较
   AIC = 2k - 2ln(L)，其中 k 为参数数量，L 为似然函数值

6. **Anderson-Darling 统计量**：加权尾部差异的拟合优度检验

7. **BH 校正**（Benjamini-Hochberg）：控制 FDR 的多重检验校正
   FDR = E[V/R]，其中 V 为假阳性数，R 为拒绝数

## 10 实验设计与证据链

**数据集与群体**：
- GM12878 人淋巴母细胞系 Hi-C（5 kb 和 10 kb 分辨率）
- K562 人红白血病细胞系 Hi-C（5 kb 和 10 kb 分辨率）
- HUVEC 人脐静脉内皮细胞 Hi-C（分辨率未明确）
- 小鼠 ESC micro-C 数据
- CTCF ChIP-seq（GM12878、K562，GSE30263）
- RAD21/SMC3 ChIP-seq（GM12878、K562）
- CHIA-PET CTCF 互作数据（GM12878，GSM1872886）
- HiChIP Cohesin 互作数据（GM12878，GSE80820）

**指标**：RSS、AIC、Anderson-Darling 统计量（分布拟合比较）；APA 分数（环富集强度）；与 CTCF/Cohesin 结合位点重叠百分比；与 CHIA-PET/HiChIP 互作重叠百分比

**基线**：Mustache（指数分布背景模型）、HICCUPS 检测结果

**预算/资源**：未提供

**骨干/仪器**：未提供（计算平台未说明）

**oracle 输入**：无（无监督方法）

**评测协议**：将 WLoops 检测的环与 Mustache 检测的环进行比较，统计重叠与差异；对差异环进行 APA 分析和生物学特征重叠验证

| 实验 | 检验的 claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|-------------|------------|------|-------------|-------------------|------|
| 分布拟合比较 | Weibull 分布比指数分布更适合作为背景模型 | 在 GM12878、K562 的局部区域拟合 4 种分布（指数、Weibull、Pareto、对数正态），比较 RSS/AIC/AD | Weibull 分布平均 RSS 最低，AIC 和 AD 统计量均支持 Weibull | Weibull 是更优的背景模型 | 未说明所有局部区域是否一致支持 Weibull | Results 图 1、Supplementary Table S1 |
| 环检测数量比较 | Weibull 背景模型能检测到更多环 | WLoops vs Mustache，FDR < 0.1，GM12878 和 K562 | GM12878：WLoops 检测 23,159 个环，其中 7,405 个为 Weibull 独有；K562：WLoops 检测 12,859 个环，其中 2,770 个为 Weibull 独有 | 背景模型替换能发现新环 | 新环的生物学功能未深入验证 | Results 图 2 |
| APA 分析 | WLoops 独有环具有 Hi-C 信号富集 | 对 Weibull 独有环 vs 指数独有环进行 APA | Weibull 独有环 APA 分数略高，富集更尖锐 | 新检测环受 Hi-C 数据支持 | 差异幅度未给出统计显著性检验 | Results 图 3 |
| CTCF/Cohesin 重叠 | WLoops 独有环具有生物学意义 | 与 CTCF ChIP-seq、RAD21/SMC3 ChIP-seq 重叠分析 | GM12878：Weibull 独有环 88% 重叠 CTCF；K562：85% 重叠 CTCF；Cohesin 重叠率也较高 | 新环与环形成相关蛋白结合位点高度重叠 | 与 Mustache 独有环的重叠率差异未做统计检验 | Results 节 "Chromatin loops show significant overlap..." |
| CHIA-PET/HiChIP 交叉验证 | WLoops 独有环与其他互作实验一致 | GM12878 中与 CHIA-PET CTCF、HiChIP Cohesin 数据比较 | 34% 和 24% 的 Weibull 独有环分别与 CHIA-PET 和 HiChIP 重叠 | 部分新环有独立实验支持 | 重叠率不高，可能反映不同实验方法的差异 | Results 节 "Chromatin loops show significant overlap..." |
| 额外数据验证 | 观察不限于特定细胞系 | HUVEC Hi-C、小鼠 ESC micro-C | Weibull 恢复 93%–96% 的指数分布环，同时检测到 1,219 和 1,156 个独有环 | 结论具有跨细胞系/跨物种普适性 | 未在更多细胞系/条件下验证 | Results 节 "Analysis of additional Hi-C data and micro-C data" |
| 分辨率影响 | 结论在较低分辨率下仍成立 | GM12878、K562 的 10 kb 分辨率数据 | Weibull 恢复 94%–95% 的指数分布环，独有环数量减少（1,175 和 1,864） | 低分辨率下仍有改进 | 独有环数量随分辨率降低而减少 | Results 节 "Analysis of additional Hi-C data and micro-C data" |

## 11 结论正确解读

- **任务范围**：本文仅针对基于尺度空间（DoG blob 检测）的 Hi-C 环检测方法，不涉及其他类型的环检测算法（如基于隐马尔可夫模型、基于随机森林等）。
- **oracle/真值输入**：无。本文没有使用模拟数据或人工标注的 gold standard 环集合，所有验证均基于统计富集和生物学特征重叠。
- **端到端状态**：WLoops 是端到端可用的环检测工具，但仅修改了背景模型，未改动 blob 检测核心算法。
- **算力成本**：未提供具体计算时间或资源消耗数据。
- **历史数据依赖**：依赖 Rao et al. (2014) 的 Hi-C 数据，未测试其他 Hi-C 数据生成协议。
- **模型依赖**：依赖 Mustache 的 blob 检测算法，若该算法存在其他缺陷，WLoops 无法弥补。
- **最难情形**：低分辨率（10 kb）下独有环数量显著减少，说明 Weibull 背景模型的优势在高分辨率数据中更明显。
- **群体/领域边界**：仅在人类细胞系（GM12878、K562、HUVEC）和小鼠 ESC 中验证，未测试其他物种或病理样本。
- **不确定性**：Weibull 独有环与 CHIA-PET/HiChIP 的重叠率仅 24%–34%，说明这些新环中仍有大量未获独立实验验证。
- **有边界的复述**：在 Mustache 的尺度空间框架内，将背景模型从指数分布替换为 Weibull 分布，可以在保持相同 FDR 阈值的情况下检测到更多受 Hi-C 数据富集支持的染色质环，这些环与 CTCF/Cohesin 结合位点有较高重叠，但与 CHIA-PET/HiChIP 的交叉验证率有限。

## 12 作者自认局限

| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|---------------------|------|
| 背景模型可能因区域而异 | 作者指出不同局部区域可能遵循不同分布，统一使用 Weibull 分布可能不是最优 | 为每个区域找到最佳背景模型 | Discussion 节 |
| 计算时间可能增加 | 为每个区域拟合 Weibull 分布（含参数估计）比固定指数分布更耗时 | 未提供具体方案 | Discussion 节 |
| 未测试所有可能的分布 | 仅比较了 4 种分布（指数、Weibull、Pareto、对数正态） | 可探索其他分布族 | Results 节 |
| 新环的独立验证有限 | CHIA-PET/HiChIP 重叠率不高 | 需要更多独立实验验证 | Results 节 |

## 13 批判性分析

| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|-----------------|---------------------|----------|----------|------|
| 仅比较 4 种分布 | 可能存在比 Weibull 更好的分布（如 Gamma、广义极值分布等） | 若存在更优分布，WLoops 的改进可能不是最优解 | 扩展分布候选集，系统比较拟合优度 | Results 节仅列出 4 种分布 |
| 无模拟数据验证 | 没有使用已知 ground truth 的模拟 Hi-C 数据来评估检测精度（precision/recall） | 无法区分"多检测到真实环"与"多检测到假阳性" | 使用模拟 Hi-C 数据（如 Sim3C、HiCsim）进行基准测试 | 全文未提及模拟数据 |
| APA 分数差异未做统计检验 | Weibull 独有环 APA 分数"略高"，但未给出置信区间或 p 值 | 无法判断差异是否显著 | 对 APA 分数进行 bootstrap 或置换检验 | Results 图 3 描述为 "slightly higher" |
| CTCF 重叠率差异未做统计检验 | Weibull 独有环 88% vs 指数独有环 95%（GM12878），差异方向不一致 | 需要判断 Weibull 独有环是否真的更具生物学意义 | 进行 Fisher 精确检验或超几何检验 | Results 节数据 |
| 未报告 FDR 校正后的独有环数量 | 7,405 个独有环是 FDR < 0.1 的结果，但未报告这些环的 p 值分布 | 部分独有环可能处于 FDR 阈值边缘 | 报告独有环的 p 值分布和 FDR 值 | Results 图 2 仅给出总数 |
| 未与其他非尺度空间方法比较 | 未与 HICCUPS、peakachu 等非尺度空间方法进行系统比较 | 无法判断 WLoops 相对其他方法族的优劣 | 在相同数据集上运行多种方法并比较 | 全文仅与 Mustache 和 HICCUPS 部分比较 |
| 作者仅一人 | 缺乏独立复现和交叉验证 | 方法可能存在实现细节偏差 | 独立团队复现 | 作者贡献声明 |

## 14 学到什么
*（Agent 提炼的知识候选）*

1. **背景模型选择的重要性**：在基于图像处理框架（如尺度空间）的生物数据检测中，背景分布的选择可能比算法本身更影响结果。对 cpdch 基因家族研究：若涉及 ChIP-seq 峰检测、Hi-C 互作分析等，应检验默认统计分布假设是否适合数据。

2. **"小改动、大收益"的方法学策略**：本文未发明新算法，仅替换统计分布就带来数千个新检测结果。对 cpdch 研究：当现有工具检测结果不理想时，优先检查统计假设而非重写算法。

3. **多维度验证框架**：本文的验证策略（APA 富集 → 蛋白结合位点重叠 → 独立实验交叉验证）是染色质互作研究的标准验证流程，可直接迁移至 cpdch 基因相关互作验证。

4. **Weibull 分布的适用性**：Weibull 分布因形状参数可退化为指数分布，适合作为"更灵活"的默认选择。在 cpdch 相关数据分析中，若数据呈重尾分布，可考虑 Weibull 替代指数或正态分布。

5. **分辨率对检测灵敏度的影响**：高分辨率数据下背景模型差异更明显。对 cpdch 研究：若关注特定基因座的精细互作，应优先使用高分辨率 Hi-C 数据。

6. **交叉实验验证的必要性**：即使统计富集显著，也需要独立实验（如 CHIA-PET、HiChIP）验证。对 cpdch 研究：预测的互作应尽量用多种方法验证。

## 15 与已有知识连接

- **Mustache 原始方法**：Roayaei Ardakany et al. (2020) 提出尺度空间环检测框架，本文直接在其基础上改进。若读者熟悉 Mustache，可快速理解 WLoops 的增量贡献。
- **Hi-C 环检测方法谱系**：HICCUPS（Rao et al., 2014）、SIP（Rowley et al., 2020）、cLoops（Cao et al., 2020）等局部富集方法，本文属于该谱系的改进分支。
- **CTCF/Cohesin 与环形成**：Sanborn et al. (2016)、Fudenberg et al. (2016)、Banigan and Mirny (2020) 的 loop extrusion 模型，本文用 CTCF/Cohesin 结合验证环的生物学意义。
- **分布拟合方法**：distfit 包（Erdogan Taskesen, 2020）用于分布比较；AIC、Anderson-Darling 统计量为标准模型选择工具。
- **与 cpdch 基因家族的潜在连接** [Analysis]：cpdch 基因若涉及染色质互作调控，本文的环检测改进可直接用于分析 cpdch 所在位点的染色质环；若 cpdch 研究涉及 ChIP-seq 峰检测，本文"检验背景分布假设"的思路同样适用。

## 16 研究想法
*（Agent 生成的研究候选）*

**候选 1：cpdch 基因座染色质环精细图谱构建**
- **来源局限/观察**：WLoops 在 5 kb 分辨率下检测到更多环，但未在特定基因座深入分析
- **核心假设**：cpdch 基因座存在 WLoops 可检测但 Mustache 遗漏的染色质环，且这些环与 cpdch 表达调控相关
- **增量**：将 WLoops 应用于 cpdch 相关细胞系的 Hi-C 数据，构建 cpdch 基因座的高分辨率环图谱
- **初步方法**：使用 WLoops 检测 cpdch 基因座 ±2 Mb 范围内的环，与 Mustache/HICCUPS 结果比较，用 CTCF/Cohesin ChIP-seq 验证
- **验证方式**：APA 富集、CTCF motif 方向性分析、与 eQTL 或 GWAS 位点共定位
- **创新状态**：unverified

**候选 2：cpdch 相关细胞类型中背景模型的自适应选择**
- **来源局限/观察**：本文用统一 Weibull 分布，但作者承认不同区域可能适合不同分布
- **核心假设**：cpdch 高表达与低表达细胞类型中，Hi-C 背景 DoC 响应分布不同，自适应背景模型可提高环检测准确性
- **增量**：开发"按区域选择最优背景分布"的扩展方法，应用于 cpdch 相关疾病/正常样本比较
- **初步方法**：对每个局部区域计算多种分布（指数、Weibull、Gamma、对数正态）的拟合优度，选择最优者计算 p 值
- **验证方式**：模拟数据基准测试 + 真实数据中与 ChIP-seq 重叠率比较
- **创新状态**：unverified

**候选 3：cpdch 互作网络的跨方法一致性分析**
- **来源局限/观察**：WLoops 与 CHIA-PET/HiChIP 重叠率仅 24%–34%，说明不同方法捕获的互作集合差异大
- **核心假设**：cpdch 基因的"高置信互作"（多方法一致）与"方法特异互作"具有不同生物学功能
- **增量**：建立 cpdch 互作的多方法一致性评分体系
- **初步方法**：对 cpdch 基因座分别用 WLoops、Mustache、HICCUPS、CHIA-PET、HiChIP 检测互作，计算一致性评分，分析高置信互作涉及的生物学通路
- **验证方式**：功能富集分析、CRISPR 干扰验证特定互作的功能
- **创新状态**：unverified

**候选 4：背景模型对 cpdch 相关增强子-启动子互作检测的影响**
- **来源局限/观察**：本文发现背景模型影响环检测数量，但未聚焦增强子-启动子互作
- **核心假设**：cpdch 的增强子-启动子互作在指数分布背景下被系统性低估
- **增量**：量化背景模型对 cpdch 调控互作检测的敏感性影响
- **初步方法**：在 cpdch 基因座比较两种背景模型下检测到的增强子-启动子环，结合组蛋白修饰（H3K27ac、H3K4me1）数据验证
- **验证方式**：报告基因实验验证预测的增强子-启动子互作
- **创新状态**：unverified