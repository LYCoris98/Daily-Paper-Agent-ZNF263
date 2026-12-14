## Review setup
- **Input scope** 综述论文全文（约5000词，含4个图、2个表，参考文献约180篇）
- **Assessment boundary** 仅评估科学内容、逻辑结构、文献覆盖与表述准确性，不涉及排版与语言润色
- **Shared manuscript claim summary** 本文系统综述3D基因组架构（compartment、TAD、loop）的分子机制，阐述CTCF、cohesin、Mediator等architectural proteins的功能，并讨论SVs、architectural protein突变通过enhancer hijacking、TAD boundary disruption、neo-TAD formation、ecDNA等机制驱动肿瘤发生的证据
- **Visible evidence base** 全文正文、4个图（图1：3D基因组层级示意；图2：CTCF/cohesin介导loop形成模型；图3：SVs导致TAD重排的机制示意；图4：ecDNA与regulatory hub示意）、2个表（表1：3C衍生技术比较；表2：癌症中architectural protein突变与SVs的实例）、参考文献列表
- **Missing materials affecting confidence** 补充材料（如有）未提供；图例细节不完整；部分引用文献的原始数据未逐一核对

## Reviewer
- **Overall assessment** 这是一篇结构清晰、内容全面的综述，覆盖了3D基因组从分子机制到癌症相关性的主要进展。作者在TAD与E-P interaction的机制讨论中展现了较好的平衡性，既介绍了经典模型，也提及了争议与替代观点。癌症部分以具体案例（PDGFRA、MYC）支撑论点，增强了可读性。然而，综述在若干关键概念的定义一致性、技术局限性的批判性讨论、以及部分结论的证据强度方面存在不足。总体而言，本文适合作为该领域的入门综述，但需在修改后达到更高标准。

- **Who would be interested in the results, and why** 主要受众为基因组学、表观遗传学与癌症生物学领域的研究生和科研人员。对从事Hi-C等3C技术应用的研究者，表1的技术比较具有实用参考价值；对研究SVs与enhancer hijacking的癌症基因组学团队，表2的实例汇总可作为快速索引。此外，临床转化方向的研究者可能对architectural protein突变与肿瘤分型关联的讨论感兴趣。

- **Major strengths** 
  1. 系统性强，从分子机制到疾病关联的逻辑链条完整，适合作为教学或入门材料
  2. 图1-4设计直观，将复杂概念可视化，有助于非专业读者理解
  3. 表1对3C衍生技术的比较（分辨率、通量、适用场景）具有实用价值
  4. 癌症部分选取的案例（PDGFRA、MYC）具有代表性，且引用了较新的文献
  5. 对TAD模型争议（如TAD是否在所有物种中普遍存在）有所提及，体现了批判性思维

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** 概念定义一致性
- **Claim pointer** 文中将TAD定义为"topologically associating domains"，但在讨论其边界时，未明确区分"boundary"在不同技术分辨率下的操作定义（如Hi-C bin size对TAD边界定位的影响）
- **Evidence pointer** Section 2.2（TADs and their boundaries），图1
- **Concern** 作者在正文中交替使用"TAD boundary"与"insulator boundary"，但未说明二者在CTCF结合位点密度、cohesin occupancy等方面的差异。此外，Micro-C与Hi-C在TAD检测上的分辨率差异未被讨论，可能导致读者对TAD的"真实"尺寸和边界精度产生误解。
- **Why it matters** TAD边界是本文核心论点（boundary disruption导致癌症）的基础。如果边界定义不精确，后续关于"boundary disruption"的机制讨论和癌症案例解读将缺乏可靠的操作性框架。
- **Resolution test** 在修改稿中增加一段明确说明：不同技术（Hi-C vs Micro-C）和不同分辨率下TAD边界的操作定义差异，并统一全文对"boundary"的术语使用。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** 证据强度与因果推断
- **Claim pointer** 文中声称"architectural protein mutations can promote tumorigenesis by rewiring 3D genome organization"，并列举了CTCF突变在多种癌症中的例子
- **Evidence pointer** Section 4.2（Architectural protein mutations in cancer），表2
- **Concern** 作者将CTCF突变与癌症的关联主要基于相关性研究（如突变频率、共发生模式），但未充分讨论这些突变是否直接导致3D基因组重排，还是通过其他机制（如转录调控异常）发挥作用。部分引用的研究（如CTCF haploinsufficiency）在动物模型中的表型与3D基因组变化之间的因果关系尚不明确。
- **Why it matters** 综述的核心卖点之一是"3D基因组重排驱动肿瘤"，但如果architectural protein突变的致癌机制并非主要通过3D基因组改变，则该论点的因果链不成立，会削弱全文的整合性。
- **Resolution test** 增加一段讨论：区分"correlation"与"causation"，明确哪些案例有直接证据（如CRISPR编辑或inducible system）证明3D基因组重排是致癌的必要步骤，哪些仅为间接证据。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** 技术局限性批判
- **Claim pointer** 表1比较了多种3C衍生技术，但未提及各技术的固有偏差（如Hi-C的ligation bias、Micro-C的MNase偏好性）及其对下游分析的潜在影响
- **Evidence pointer** 表1，Section 3（Chromatin interaction technologies）
- **Concern** 综述对技术原理和分辨率的描述准确，但缺乏对技术局限性的批判性讨论。例如，Hi-C在检测short-range interactions时的灵敏度限制、Micro-C对nucleosome positioning的依赖、以及single-cell Hi-C的稀疏性问题均未涉及。
- **Why it matters** 对于计划选择合适技术的读者，了解技术偏差是实验设计的关键。综述若仅罗列优点而不讨论局限，可能误导初学者。
- **Resolution test** 在表1中增加一列"Known limitations"，并在正文中简要讨论每种技术的主要偏差及其对生物学结论的影响。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 领域争议覆盖
- **Claim pointer** 文中将"loop extrusion"作为cohesin介导loop形成的主要模型，但未充分讨论该模型的争议点（如cohesin的卸载机制、PDS5/WAPL的作用）
- **Evidence pointer** Section 2.3（Chromatin loops and loop extrusion）
- **Concern** 作者对loop extrusion模型的描述偏向"教科书式"呈现，未提及近年来的关键争议，例如cohesin在G1 vs G2期的不同行为、以及"loop extrusion"是否在所有细胞类型中均为主导机制。此外，对"static loop"与"dynamic loop"的讨论不足。
- **Why it matters** 该领域正处于模型快速演进的阶段，综述若仅呈现单一模型，可能使读者对机制的理解过于简化，且无法解释某些实验观察（如CTCF-independent loops）。
- **Resolution test** 增加一段"Controversies and open questions"，讨论loop extrusion模型的局限性，并引用支持替代模型（如"diffusion capture"）的文献。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 术语一致性
- **Affected element** 全文
- **Evidence pointer** Section 2.1-2.3
- **Issue** 作者交替使用"chromatin compartment"与"nuclear compartment"，未明确二者是否同义
- **Required correction** 在首次出现时定义术语，并统一后续使用

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 图表标注
- **Affected element** 图2
- **Evidence pointer** 图2（loop extrusion示意）
- **Issue** 图中未标注cohesin的ATP hydrolysis cycle与loop growth的对应关系，可能使读者误以为loop extrusion是单向连续过程
- **Required correction** 在图中增加ATP hydrolysis步骤的标注，或在图例中说明

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 文献时效性
- **Affected element** 表2
- **Evidence pointer** 表2（癌症中architectural protein突变实例）
- **Issue** 表2中部分条目引用的文献为2020-2022年，考虑到本文2026年发表，建议补充2023-2025年的最新研究
- **Required correction** 更新表2，纳入近3年发表的代表性研究

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** 临床转化表述
- **Affected element** Section 5（Conclusions and perspectives）
- **Evidence pointer** Section 5
- **Issue** 结论部分提到"targeting 3D genome organization as a therapeutic strategy"，但未讨论该策略的可行性障碍（如药物特异性、脱靶效应）
- **Required correction** 增加1-2句关于治疗策略挑战的讨论，避免过度乐观

- **Technical failings that need to be addressed before the case is established** 
  R1-M1（TAD边界定义不一致）和R1-M2（因果推断证据不足）需优先解决。前者影响全文概念框架的严谨性，后者影响核心论点的可信度。R1-M3和R1-M4虽不直接推翻结论，但影响综述的全面性和批判性深度。

- **Assessment against Nature-style criteria** 
  - **Originality**：中等。综述内容为领域内已有知识的整合，未提出新的概念框架或假说，但案例选择和组织方式有一定新意
  - **Scientific importance**：较高。3D基因组与癌症的关联是当前热点，本文为跨学科读者提供了有价值的整合视角
  - **Interdisciplinary readership**：较好。从分子机制到临床案例的跨度较大，但部分技术细节（如Hi-C normalization方法）可能超出非专业读者理解范围
  - **Technical soundness**：基本可靠，但存在上述概念定义和证据强度问题。图1-4的准确性需核对（如TAD边界在图中是否与Hi-C heatmap数据一致）
  - **Readability for nonspecialists**：良好。图表辅助理解，但术语密度较高，建议增加"Glossary"或"Key terms"框

- **Recommendation posture** 
  **Supportive if technical concerns are resolved**。本文具有发表价值，但需在修改后解决R1-M1和R1-M2的核心问题，并补充R1-M3和R1-M4的讨论深度。若作者能明确区分"established mechanism"与"hypothetical model"，并更新文献至2025年，本文可成为该领域有价值的参考综述。

## Risk / unsupported claims
- 文中声称"TAD boundary disruption is a common mechanism in cancer"（Section 4.1），但所引案例多为个别肿瘤类型，缺乏泛癌种系统分析的支持，该表述过于泛化
- 图3中"neo-TAD formation"的示意可能被读者误解为普遍机制，实际该现象仅在少数案例（如GATA2 enhancer hijacking）中有直接证据
- 结论部分"targeting 3D genome organization as a therapeutic strategy"缺乏具体靶点或临床前数据支持，属于前瞻性展望而非已验证结论
- 表2中部分条目（如CTCF mutation in breast cancer）的3D基因组重排证据仅来自细胞系实验，未在原发性肿瘤中验证，需在正文中明确标注证据等级