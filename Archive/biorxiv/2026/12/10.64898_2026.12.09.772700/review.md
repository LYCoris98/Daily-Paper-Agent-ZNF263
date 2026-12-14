## Review setup

- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, tables, or supplementary materials were provided for evaluation
- **Shared manuscript claim summary** The authors report measuring chromatin accessibility and protein occupancy using Fiber-seq across 78 human haplotypes within each donor's own diploid assembly, comparing these measurements using a pangenome graph. They report that 9% of accessible regulatory elements fall within sequence absent from GRCh38, that structural variation is the leading genetic contributor to haplotype-selective accessibility, that they resolved driver variants at 3,233 elements and experimentally tested 5,204 alleles, that at 79% of peaks with additional haplotype differences the driver variant acts independently of surrounding haplotype, and that driver variants concentrate within the MHC class II region where distinct variants within the XL9 insulator act non-additively and a reference-absent retroviral insertion creates a second occupied CTCF element associated with reduced HLA-DQB1 expression.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or supplementary materials were provided.
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods description, statistical details, validation data, and supplementary information. The absence of these materials substantially limits the depth of technical assessment possible.

## Reviewer

- **Overall assessment** This abstract describes a technically ambitious and potentially important study that applies long-read epigenomic profiling (Fiber-seq) to personal diploid assemblies and a pangenome graph framework to identify genetic drivers of chromatin variation that are invisible to GRCh38-based analyses. The central premise, that reference-free chromatin measurement across haplotypes can reveal regulatory elements and driver variants missed by conventional approaches, is timely and conceptually compelling. The reported findings, particularly the 9% of accessible elements absent from GRCh38 and the MHC class II region results, are potentially significant. However, the abstract alone provides insufficient methodological detail to evaluate the robustness of the key claims. The experimental validation of 5,204 alleles is a notable strength, but the reported 79% independence rate and the MHC region findings require scrutiny of the underlying data and statistical approaches. The study is likely to be of broad interest to human genetics, genomics, and gene regulation communities, but the current evidence base is too limited to fully assess technical soundness.
- **Who would be interested in the results, and why** Human geneticists studying non-coding variation and its contribution to complex traits and disease will be interested because the study addresses a fundamental limitation of reference-based regulatory genomics. Researchers working on pangenome methods and graph-based approaches will be interested in the demonstration of a pangenome framework for chromatin data. Epigenomics researchers will be interested in the application of Fiber-seq at scale across haplotypes. Immunogenomics researchers will be interested in the MHC region findings, which connect regulatory architecture to HLA expression. Clinically oriented researchers studying variants in regions absent from GRCh38 will be interested in the potential for identifying previously invisible regulatory variation.
- **Major strengths** The study addresses a genuine and important limitation in the field, namely the reliance on a single linear reference for interpreting non-coding variation. The use of donor-specific diploid assemblies combined with pangenome graph comparison is a conceptually strong design. The scale of the study, 78 haplotypes with experimental testing of 5,204 alleles, is substantial. The MHC class II region findings, including the XL9 insulator analysis and the reference-absent retroviral insertion creating a second CTCF element, are specific and mechanistically interesting. The claim that structural variation is the leading genetic contributor to haplotype-selective accessibility is a potentially field-shaping observation.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that 9% of accessible regulatory elements fall within sequence absent from GRCh38.
- **Evidence pointer** Abstract, no figure or table location provided
- **Concern** The abstract provides no information about how accessible regulatory elements were defined, how the 9% figure was calculated, what the denominator was, or how the comparison to GRCh38 was performed. It is unclear whether this 9% represents elements entirely absent from GRCh38 or elements with partial overlap with unaligned sequence. The definition of "accessible regulatory elements" and the thresholds used for calling accessibility are not stated.
- **Why it matters** This is a headline quantitative claim that motivates the entire study. If the definition of "absent from GRCh38" is too permissive or the element calling is not robust, the 9% figure could be an overestimate. The interpretation of this number depends critically on the technical details of both the Fiber-seq analysis and the pangenome alignment.
- **Resolution test** The full manuscript must provide a clear definition of accessible regulatory elements, the exact criteria for classifying an element as absent from GRCh38, and the statistical uncertainty around the 9% estimate. A sensitivity analysis showing how this figure changes with different element-calling thresholds would strengthen the claim.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that structural variation is the leading genetic contributor to haplotype-selective accessibility across the pangenome.
- **Evidence pointer** Abstract, no figure or table location provided
- **Concern** The abstract does not describe how "haplotype-selective accessibility" was defined, how the contribution of structural variation was quantified relative to other variant classes, or what statistical framework was used to attribute causality. The claim that structural variation is the "leading" contributor requires a comparison against SNPs, indels, and other variant types, and the methods for this comparison are not described.
- **Why it matters** This is a central claim of the paper and, if correct, would shift thinking about the relative importance of variant classes in regulatory variation. Without knowing how the comparison was performed and whether the analysis was adequately powered, the claim cannot be evaluated.
- **Resolution test** The manuscript must describe the statistical model used to partition variance in haplotype-selective accessibility among variant classes, including how structural variants were genotyped and how the analysis accounted for linkage disequilibrium between variant types.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that at 79% of peaks whose haplotypes differed at additional variants, the driver variant acts independently of the surrounding haplotype.
- **Evidence pointer** Abstract, no figure or table location provided
- **Concern** The abstract states that 5,204 alleles were experimentally tested, but the relationship between the 3,233 elements with resolved driver variants and the 5,204 tested alleles is unclear. The 79% independence rate is presented without any description of the experimental assay used, the criteria for calling a driver variant, or the statistical framework for determining independence from the surrounding haplotype.
- **Why it matters** This claim is central to the interpretability of driver variants. If the experimental assay has limited sensitivity or the definition of independence is permissive, the 79% figure could be misleading. The relationship between the number of elements, the number of tested alleles, and the number of peaks used for the 79% calculation must be clarified.
- **Resolution test** The manuscript must describe the experimental assay, the criteria for variant selection, the definition of independence, and the statistical power to detect haplotype-dependent effects. A clear flow diagram from elements to tested alleles to the 79% claim would be helpful.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** The authors claim that distinct variants within the XL9 insulator act non-additively to control occupancy at a CTCF element, and that a reference-absent retroviral insertion creates a second occupied CTCF element associated with reduced HLA-DQB1 expression.
- **Evidence pointer** Abstract, no figure or table location provided
- **Concern** The MHC region findings are presented as the culminating example of the study, but the abstract provides no details on how non-additivity was defined or tested, how the retroviral insertion was identified and validated, how CTCF occupancy was measured, or how the association with reduced HLA-DQB1 expression was established. The sample size for these observations is not stated.
- **Why it matters** These are the most mechanistically specific claims in the abstract. Non-additive effects between variants are notoriously difficult to establish and require careful experimental design. The association with HLA-DQB1 expression has potential clinical relevance but requires evidence of a causal link rather than mere correlation.
- **Resolution test** The manuscript must provide the experimental evidence for non-additivity, including the specific variants tested and the assay used. The retroviral insertion must be validated at the sequence level, and the HLA-DQB1 expression association must be supported by appropriate statistical analysis with adequate sample size.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, first sentence
- **Evidence pointer** Abstract, location not provided
- **Issue** The phrase "the framework used to interpret it predates complete genome assemblies and long-read epigenomics" is vague. It is unclear what specific framework is being referred to and how it "predates" these technologies.
- **Required correction** Specify the framework being referenced and clarify the temporal claim.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, "78 human haplotypes"
- **Evidence pointer** Abstract, location not provided
- **Issue** The abstract does not state how many individuals the 78 haplotypes represent, whether they are phased, or how they were selected. This information is relevant for assessing the generalizability of the findings.
- **Required correction** State the number of individuals, the phasing approach, and the population representation.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Abstract, "driver variants"
- **Evidence pointer** Abstract, location not provided
- **Issue** The term "driver variant" is used without definition. It is unclear whether this refers to variants that causally determine accessibility differences or variants that are statistically associated with them.
- **Required correction** Define "driver variant" explicitly in the abstract or ensure the full manuscript provides a clear operational definition.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract, "acts independently of the surrounding haplotype"
- **Evidence pointer** Abstract, location not provided
- **Issue** The concept of independence from the surrounding haplotype is not defined. It is unclear what the alternative hypothesis would be and how independence was operationalized.
- **Required correction** Clarify the definition of independence and the alternative model being tested.

- **Technical failings that need to be addressed before the case is established** R1-M1, R1-M2, R1-M3, R1-M4. The abstract presents several quantitative and mechanistic claims that cannot be evaluated without the underlying methods and data. The 9% figure, the structural variation contribution ranking, the 79% independence rate, and the MHC region findings all require detailed methodological support. The absence of any information about statistical methods, quality control, or validation approaches is a significant limitation of the provided material.

- **Assessment against Nature-style criteria** 
  - Originality: The approach of measuring chromatin in personal diploid assemblies and comparing via a pangenome graph is genuinely novel and represents a conceptual advance over reference-based epigenomics. The application to the MHC region with specific mechanistic findings adds originality.
  - Scientific importance: If the claims hold, the study would have substantial importance for understanding non-coding variation, particularly in regions absent from current references. The MHC findings could have implications for immunogenetics and disease association studies.
  - Interdisciplinary readership: The study bridges genomics, epigenomics, population genetics, and immunology. The pangenome methodology would interest computational biologists, while the MHC findings would attract immunologists and clinical geneticists.
  - Technical soundness: Cannot be adequately assessed from the abstract alone. The scale of the study is impressive, but the lack of methodological detail prevents evaluation of the robustness of the key claims.
  - Readability for nonspecialists: The abstract is reasonably accessible but uses several terms without definition ("driver variant," "haplotype-selective accessibility," "XL9 insulator") that would benefit from brief clarification for a broad readership.

- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a potentially important study with a strong conceptual framework, but the evidence base provided is insufficient to evaluate the technical soundness of the central claims. A full assessment requires the complete manuscript, figures, and methods. The recommendation would be supportive if the technical concerns raised above are adequately addressed in the full manuscript.

## Risk / unsupported claims

- The 9% of accessible regulatory elements absent from GRCh38 cannot be evaluated without the element-calling and alignment methods.
- The claim that structural variation is the leading genetic contributor to haplotype-selective accessibility is unsupported without the comparative statistical framework.
- The 79% independence rate of driver variants from surrounding haplotypes is unsupported without the experimental and statistical details.
- The non-additive effects of variants within the XL9 insulator are unsupported without the specific experimental evidence.
- The claim that a reference-absent retroviral insertion creates a second occupied CTCF element associated with reduced HLA-DQB1 expression is unsupported without validation data and expression analysis details.
- The general claim that "genetic diversity across the MHC region reshapes regulatory architecture as well as peptide-binding sequence" is a broad conclusion that requires the full evidence base to assess.