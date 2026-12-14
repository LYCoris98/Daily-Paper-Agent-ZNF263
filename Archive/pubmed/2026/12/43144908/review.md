## Review setup
- **Input scope** 摘要（abstract）仅
- **Assessment boundary** 仅评估摘要中报告的结果与结论，不评估未提供的全文数据、图、表或方法细节
- **Shared manuscript claim summary** 作者报告鉴定了三个与CP190互作的C2H2蛋白，其中两个为新型蛋白ZAF3（CG2712）和Pitf（CG2116），一个为已知的ZAF1。通过酵母双杂交确定互作区域，通过ChIP-seq确定二者在胚胎中的结合位点主要富集于持家基因启动子。结合基序与M1BP和ZIPIC频繁共定位。基因敲除实验显示ZAF3和Pitf缺失不影响果蝇生存力。作者提出三者功能部分冗余，参与增强发育重要基因启动子活性的稳定性。
- **Visible evidence base** 摘要中提及的实验方法包括酵母双杂交、ChIP-seq、基因敲除/缺失分析；未提供任何定量数据、统计检验、图或表
- **Missing materials affecting confidence** 全文、所有图与表、方法细节、ChIP-seq数据处理与统计、酵母双杂交对照与重复、敲除策略与验证数据均未提供

## Reviewer
- **Overall assessment** 该摘要报告了一个清晰且可能具有生物学意义的发现，即两个新型C2H2结构域蛋白与CP190互作并富集于持家基因启动子。然而，当前仅以摘要形式呈现，缺乏支持核心结论所需的定量证据、统计检验和方法细节。核心结论的强度取决于全文数据的质量，尤其是ChIP-seq的生物学重复、peak calling策略、敲除验证的严谨性以及互作的特异性对照。从摘要本身看，研究问题明确，结果方向合理，但结论中关于"部分冗余功能"和"增强启动子活性稳定性"的推断超出了当前可见证据所能支撑的范围。
- **Who would be interested in the results, and why** 染色质结构生物学、果蝇基因调控、 insulator 和启动子组织领域的研究人员会感兴趣。该工作扩展了已知的 architectural C2H2 蛋白家族成员，并提示一类功能冗余的启动子结合蛋白可能参与持家基因表达的稳健性。对于研究 CP190 互作网络和启动子-绝缘子相互作用的实验室具有直接参考价值。
- **Major strengths** 
  1. 研究问题明确，填补了 architectural C2H2 蛋白家族中未表征成员的空白。
  2. 结合蛋白互作、基因组定位和遗传缺失三个层面的证据，形成较为完整的研究框架。
  3. 发现 ZAF3 和 Pitf 与已知的 M1BP、ZIPIC 基序共定位，提示存在一个启动子结合的协同网络，具有潜在的系统性意义。
  4. 敲除不致死的结果与已知必需因子形成对比，为功能冗余假说提供了遗传学线索。
- **Major Concerns**
  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** "ChIP-seq analysis of the ZAF3 and Pitf binding sites in Drosophila embryos showed that both proteins, like the previously characterized ZAF1, are predominantly associated with promoters of housekeeping genes."
  - **Evidence pointer** 摘要中提及 ChIP-seq，但未提供任何图、表或定量指标
  - **Concern** 摘要未提供任何 ChIP-seq 的定量结果，包括 peak 数量、peak 在启动子区域的比例、与持家基因启动子关联的统计显著性、生物学重复数以及 peak calling 方法。没有这些信息，"predominantly associated with promoters of housekeeping genes" 这一核心定位结论无法被评估。
  - **Why it matters** 该结论是全文的核心发现之一，也是后续功能冗余推断的基础。如果 peak 富集程度不显著或重复性差，整个研究框架的支撑力将大幅下降。
  - **Resolution test** 在全文或修订摘要中提供 ChIP-seq 的 peak 数量、启动子关联比例、与随机背景的比较或统计检验结果，并明确生物学重复数。
  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** Yes
  - **Axis** Evidence sufficiency
  - **Claim pointer** "deletion of the genes encoding ZAF3 and Pitf does not affect Drosophila viability"
  - **Evidence pointer** 摘要中提及基因缺失，但未提供任何数据
  - **Concern** 摘要未说明敲除策略（是否完全删除编码区、是否有残留片段）、等位基因的纯合性、生存力评估的定量指标（如孵化率、成体比例）以及对照。也没有说明是否排除了母源效应或遗传补偿的可能性。
  - **Why it matters** "不致死"是一个负结果，其可信度完全取决于敲除的彻底性和表型检测的灵敏度。如果敲除不彻底或检测窗口过窄，该结论可能产生误导。
  - **Resolution test** 提供敲除构建的示意图或描述、纯合子存活率的定量数据、以及至少一个独立等位基因或 rescue 实验的验证。
  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** Logical inference
  - **Claim pointer** "These findings suggest that ZAF1, ZAF3, and Pitf perform partially redundant functions related to increasing the stability of promoter activity for genes important for Drosophila development."
  - **Evidence pointer** 摘要全文
  - **Concern** 从"三个蛋白结合大量启动子"和"单个缺失不致死"推断"部分冗余功能"和"增强启动子活性稳定性"是合理的假说，但摘要中未提供任何直接证据（如双突变或三突变体的表型、启动子活性或转录输出的变化）。该推断目前属于假说而非结论。
  - **Why it matters** 如果该推断被读者视为已验证的结论，可能过度解读数据。功能冗余假说需要遗传上位性或转录组层面的证据才能成立。
  - **Resolution test** 在全文或修订摘要中明确将该推断表述为假说，或提供双突变/三突变体表型或转录组数据作为支持。
- **Minor Comments**
  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** Nomenclature clarity
  - **Affected element** 蛋白命名
  - **Evidence pointer** 摘要第一段
  - **Issue** 作者将 CG2712 命名为 ZAF3，将 CG2116 命名为 Pitf。ZAF3 的命名逻辑（ZAD and Architectural Function 3）与 ZAF1 一致，但 Pitf 的命名来源未在摘要中说明，且与已知的 Pita 蛋白名称相近，可能造成混淆。
  - **Required correction** 在全文或修订摘要中简要说明 Pitf 命名的依据，并明确其与 Pita 的区分。
  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** Methodological transparency
  - **Affected element** 酵母双杂交互作区域描述
  - **Evidence pointer** 摘要第二段
  - **Issue** 摘要指出 ZAF1 和 Pitf 与 CP190 上 BTB 结构域下游的两个区域互作，但未说明这两个区域是否重叠、长度如何、以及是否包含已知的功能结构域。
  - **Required correction** 在全文或修订摘要中提供互作区域的氨基酸边界或结构域注释。
  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** Interpretive caution
  - **Affected element** 基序共定位的解读
  - **Evidence pointer** 摘要第三段
  - **Issue** "Binding motifs for ZAF3, Pitf, M1BP, and ZIPIC most frequently colocalize in various combinations within gene promoters" 一句中，"various combinations" 的表述模糊，未说明是否有特定的组合偏好或统计显著性。
  - **Required correction** 在全文或修订摘要中提供共定位组合的频率分布或统计检验。
- **Technical failings that need to be addressed before the case is established** R1-M1（ChIP-seq 定量证据缺失）、R1-M2（敲除验证不充分）
- **Assessment against Nature-style criteria** 
  - Originality：中等偏高。扩展了 architectural C2H2 蛋白家族成员，但该领域已有多个类似蛋白被表征，新意主要在于新成员的鉴定和冗余功能假说。
  - Scientific importance：中等。对果蝇启动子组织和持家基因表达稳健性的理解有贡献，但尚未展示机制层面的突破。
  - Interdisciplinary readership：有限。主要面向果蝇染色质和转录调控领域，对更广泛的分子生物学读者吸引力一般。
  - Technical soundness：当前摘要无法评估。关键结论缺乏定量数据和统计支持。
  - Readability for nonspecialists：摘要整体清晰，术语使用合理，但"architectural C2H2 proteins"和"BTB/POZ"等术语未加解释，对非专业读者有一定门槛。
- **Recommendation posture** 目前基于摘要无法支持发表。如果全文提供了 ChIP-seq 的严格定量分析、敲除验证的完整数据，并将功能冗余表述为假说而非结论，则可能达到发表标准。建议在收到全文后重新评估。

## Risk / unsupported claims
1. "ZAF3 and Pitf are predominantly associated with promoters of housekeeping genes" 缺乏定量证据，不可评估。
2. "deletion of the genes encoding ZAF3 and Pitf does not affect Drosophila viability" 缺乏敲除策略和定量表型数据，不可评估。
3. "ZAF1, ZAF3, and Pitf perform partially redundant functions related to increasing the stability of promoter activity" 属于推断性假说，当前证据不支持作为结论。
4. "ZAF3 interacts with the BTB domain of CP190, whereas ZAF1 and Pitf interact with two regions of CP190 located immediately downstream of the BTB domain" 互作结论依赖酵母双杂交，但摘要未提供对照和重复信息，可信度有限。