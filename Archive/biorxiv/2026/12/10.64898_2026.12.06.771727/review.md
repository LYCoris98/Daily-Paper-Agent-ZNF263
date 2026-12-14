## Review setup
- **Input scope** 完整手稿（摘要、引言、结果、方法、图表说明、补充材料说明）
- **Assessment boundary** 仅基于提供的材料进行评估；未提供主要图表数据文件、补充表格内容及补充图的具体数值
- **Shared manuscript claim summary** 该研究系统评估了长上下文DNA序列模型（AlphaGenome 1、AlphaGenome 2、Cerberus）在预测远端增强子-启动子通讯相关分子特征方面的能力，使用了CRISPR干扰、CRISPR prime editing、MPRA及CTCF插入等多种扰动数据集
- **Visible evidence base** 摘要、引言、结果叙述、方法学描述、图例说明、补充材料清单
- **Missing materials affecting confidence** 主要图表（Fig. 1-2）的实际数据点、补充图（S1-S5）的具体数值、补充表（S1-S5）的完整内容、MPRA数据的具体处理细节、AlphaGenome 2 API调用的具体参数

## Reviewer
- **Overall assessment** 该手稿针对一个及时且重要的问题：长上下文DNA序列模型是否真正学习了增强子-启动子通讯的分子机制。作者整合了多种新兴的基因组扰动数据集，构建了多层次的基准测试框架，这一方法本身具有价值。然而，从提供的材料来看，核心结论的支撑力度不均衡：在增强子-基因连接任务上，模型在K562细胞中表现良好但在其他细胞类型中显著下降；在prime editing变异效应预测上，近端预测较好但远端几乎无预测能力；在分子特征层面，模型未能捕捉启动子响应性这一关键非线性参数。这些发现本身具有科学意义，但手稿在结果呈现的完整性和某些分析的解释深度上存在不足，需要在数据完整性和分析严谨性方面加强后方可充分评估其结论的稳健性。

- **Who would be interested in the results, and why** 计算基因组学领域的研究人员，特别是开发和应用DNA序列模型预测非编码变异功能的团队；功能基因组学研究者，关注增强子-启动子通讯机制及CRISPR筛选数据解读的实验室；以及临床基因组学领域，依赖这些模型进行非编码变异优先级排序和疾病机制推断的研究者。该基准框架为模型评估提供了可复用的方法学参考。

- **Major strengths** 1) 选题具有高度时效性，针对当前最先进的序列模型进行独立评估，填补了系统基准测试的空白；2) 整合了多种互补的扰动数据类型（CRISPRi、prime editing、MPRA、CTCF插入），从不同角度检验模型能力；3) 方法学设计较为严谨，包括对训练数据重叠的考量、多种评分策略的比较、以及bootstrap置信区间的使用；4) 作者诚实地报告了模型的失败案例，而非仅展示成功指标。

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** 结论支撑度
- **Claim pointer** 摘要和引言声称"使用新兴基因组扰动数据集评估序列模型预测远端变异和增强子对靶基因影响的能力"，且结论部分提出"机制聚焦的基准测试将有助于评估模型性能、解释模型推理并识别改进机会"
- **Evidence pointer** 结果部分"Benchmarking element–gene regulatory interactions"；Fig. 1b-d
- **Concern** 核心基准结果仅以叙述形式呈现，未提供实际的AUPRC数值、置信区间或效应量。例如，K562中AlphaGenome的AUPRC = 0.745与ENCODE-rE2G的0.660之间的差异，以及非K562细胞中仅AlphaGenome 2显著优于基线（AUPRC = 0.717 vs. 0.412），这些关键数值缺乏完整的统计细节和效应量报告。此外，非K562数据集的规模（2,460对，72个阳性）远小于K562数据集（10,356对，471个阳性），但手稿未讨论这一统计功效差异对结论的影响。
- **Why it matters** 读者无法从当前材料中验证核心结论的统计稳健性。基准测试的价值在于其可量化性和可重复性，缺乏完整数据呈现将严重限制该工作的参考价值。
- **Resolution test** 提供Fig. 1b-d的完整数据（各模型的AUPRC值、置信区间、阳性/阴性数量），并讨论非K562数据集统计功效对结论的影响。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** 结论支撑度
- **Claim pointer** 结果部分声称"在prime editing数据集中，模型对近端编辑的预测较好，但对远端编辑的预测与实测几乎不相关"
- **Evidence pointer** 结果部分"Benchmarking effects of regulatory variants with CRISPR prime editing"；Fig. 1e-i
- **Concern** 近端预测的"较好"（Pearson r = 0.81-0.84）与远端预测的"不相关"（r = -0.01至0.13）之间的对比是手稿的核心发现之一，但手稿未报告这些相关性是否经过多重检验校正，也未讨论近端预测的高相关性是否可能部分由训练数据中相似序列的分布驱动。更关键的是，远端预测的零相关性可能受到数据集规模、编辑类型分布或PPIF位点特异性的影响，手稿未充分讨论这些替代解释。
- **Why it matters** 该发现直接挑战了长上下文模型的核心卖点——远端调控预测能力。如果这一结论不稳健，将影响领域对模型能力的整体判断。
- **Resolution test** 提供远端预测的散点图、编辑类型分层分析、以及排除PPIF位点特异性效应的敏感性分析。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** 方法学严谨性
- **Claim pointer** 结果部分声称"AlphaGenome未能捕捉启动子响应性参数，其预测的增强子-启动子组合效应更接近线性相乘模型而非实验观察到的非线性模型"
- **Evidence pointer** 结果部分"Benchmarking predictions of enhancer activity, promoter activity, and promoter responsiveness"；Fig. 2e-i；补充图S3
- **Concern** MPRA分析的核心逻辑依赖于从实验数据中推断启动子响应性参数，但手稿未充分说明这一推断过程的稳健性。具体而言，实验模型Exp(e,p) = p_basal · e_activity^p_resp与线性模型之间的区分度如何？是否有模型选择的标准（如AIC/BIC）？此外，AlphaGenome预测的响应性参数与实验值相关性r = 0.53（basal-adjusted），这一中等相关性是否可能受到MPRA构建体设计（如增强子-启动子距离、方向）的影响？手稿未报告这些分析。
- **Why it matters** 启动子响应性是增强子-启动子通讯的核心参数之一。如果模型无法捕捉这一参数，将限制其在预测细胞类型特异性基因调控方面的应用。
- **Resolution test** 提供模型比较的统计标准、MPRA构建体设计的协变量分析、以及响应性参数推断的敏感性分析。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 泛化性
- **Claim pointer** 结果部分声称"在CTCF插入实验中，AlphaGenome预测了方向正确的3D接触变化，但未能预测相应的基因表达变化"
- **Evidence pointer** 结果部分"Benchmarking effects of CTCF insertions on enhancer–mediated gene expression"；Fig. 2j-n；补充图S4
- **Concern** CTCF插入实验仅在单个小鼠位点（Car2）和10个额外的人类位点进行了测试。手稿承认了这一局限性，但未讨论这些位点的选择标准是否可能引入选择偏差。此外，3D接触预测与表达预测之间的脱节是重要发现，但手稿未深入探讨这一脱节的机制含义——是模型对接触频率的编码不准确，还是接触频率本身不足以预测表达变化？
- **Why it matters** 该发现涉及序列模型是否真正学习了染色质架构的调控逻辑，对理解模型内部表征具有重要意义。
- **Resolution test** 提供位点选择标准的详细说明，并讨论接触-表达脱节的潜在机制解释。

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** 方法学严谨性
- **Claim pointer** 方法部分声称"AlphaGenome 2预测通过托管API获得，使用预训练的all-folds模型"
- **Evidence pointer** 方法部分M11a
- **Concern** AlphaGenome 2通过API调用引入了潜在的不确定性：API版本更新、模型权重变化、以及推理时的随机性（如dropout）都可能影响结果的可重复性。手稿未报告API调用的具体时间、版本号、或任何质量控制措施来确保结果的可重复性。此外，AlphaGenome 2的推理成本和时间未提及，这影响读者评估该模型的实际可用性。
- **Why it matters** 可重复性是计算生物学研究的基石。API依赖引入的不可控变量可能影响其他研究者的复现尝试。
- **Resolution test** 提供API调用的详细日志（版本、时间戳）、以及至少一次独立重复实验的结果一致性报告。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 可读性
- **Affected element** 结果部分"Benchmarking element–gene regulatory interactions"
- **Evidence pointer** 结果部分第一段；Fig. 1a
- **Issue** "RNA-gradient"和"permutation"两种评分方法的描述较为技术化，对非专业读者不够友好。特别是"RNA-gradient"方法的生物学直觉（梯度反映序列对表达的敏感性）未得到充分解释。
- **Required correction** 在方法描述中增加1-2句生物学直觉解释，帮助读者理解两种评分策略的差异和互补性。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 完整性
- **Affected element** 结果部分"Benchmarking predictions of enhancer activity, promoter activity, and promoter responsiveness"
- **Evidence pointer** 结果部分；Fig. 2f-h
- **Issue** 手稿报告了AlphaGenome在增强子活性和启动子活性预测上的相关性（r = 0.78和0.63），但未提供这些预测的绝对误差或校准度信息。相关性高不一定意味着预测准确。
- **Required correction** 增加预测误差指标（如RMSE或中位绝对误差），并讨论预测的系统性偏差。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 方法学透明度
- **Affected element** 方法部分M4
- **Issue** 非K562数据集的"直接效应权重"（direct-effect weights）的来源和计算方法未详细说明。这些权重如何影响AUPRC计算？
- **Required correction** 在方法部分增加直接效应权重的定义、来源和计算细节。

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** 可读性
- **Affected element** 讨论部分
- **Evidence pointer** 讨论部分（如提供）
- **Issue** 讨论部分对模型失败原因的推测较为笼统，缺乏对具体机制假设的深入探讨。例如，远端prime editing预测失败是否可能因为模型对增强子-启动子环化的编码不足？
- **Required correction** 增加对失败机制的具体假设，并建议可区分这些假设的实验或分析方法。

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** 完整性
- **Affected element** 数据可用性
- **Evidence pointer** 数据可用性声明
- **Issue** 数据可用性声明仅提供了两个GitHub/Zenodo链接，但未明确说明这些链接中是否包含所有分析所需的输入数据、中间文件和完整代码。特别是MPRA数据的处理流程和过滤标准是否完全可复现？
- **Required correction** 在数据可用性声明中增加更详细的文件清单和复现指南。

- **Technical failings that need to be addressed before the case is established** R1-M1（核心基准数据未完整呈现）、R1-M2（远端预测失败的稳健性未充分验证）、R1-M3（启动子响应性推断的方法学细节不足）

- **Assessment against Nature-style criteria** 
  - **Originality** 该工作并非首个序列模型基准测试，但其聚焦于"分子机制对齐"而非单纯的端到端性能比较，这一角度具有一定新意。将CRISPRi、prime editing、MPRA和CTCF插入整合到统一评估框架中的做法是新颖的。
  - **Scientific importance** 高。长上下文序列模型正被广泛应用于非编码变异解读，独立评估其机制学习能力对领域至关重要。该工作的发现——模型在近端预测上表现良好但远端预测失败，且未能捕捉启动子响应性——对模型开发和应用均有直接指导意义。
  - **Interdisciplinary readership** 中等到高。计算生物学家、功能基因组学家和临床遗传学家均会关注。但手稿的技术细节可能对非计算背景读者构成一定门槛。
  - **Technical soundness** 方法学设计总体合理，但存在上述R1-M1至R1-M3所述的数据呈现和分析深度问题。bootstrap置信区间和多种评分策略的使用值得肯定，但关键结论的统计支撑不足。
  - **Readability for nonspecialists** 摘要和引言写得清晰，但结果部分的技术细节较多。建议在结果开头增加对评估框架的直观概述。

- **Recommendation posture** 目前证据尚不足以完全确立核心结论的稳健性。该工作具有重要科学价值，但需要在数据完整呈现、统计严谨性和机制解释深度方面进行实质性修订后方可推荐发表。建议大修后重新评估。