## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or supplementary data were provided for verification
- **Shared manuscript claim summary** The authors expressed human CTCF in budding yeast, a lineage that diverged before CTCF evolution. They report that human CTCF is efficiently expressed, nuclear-localized, and associates with yeast chromatin, but fails to establish robust sequence-specific binding or substantial transcriptional responses. Genome-wide analyses show no significant chromatin accessibility changes, though modest footprinting and nucleosome-positioning effects were detected around predicted CTCF motifs. The authors conclude that chromatin association can occur independently of prior evolutionary history, whereas key aspects of CTCF target recognition and regulatory activity depend on long-term genome-protein coevolution.
- **Visible evidence base** Abstract text only. No figures, tables, methods, or supplementary materials were provided.
- **Missing materials affecting confidence** All experimental details, including expression constructs, ChIP-seq and ATAC-seq methodologies, motif prediction approaches, statistical analyses, and all primary data. Without these, the strength of the evidence cannot be independently assessed.

## Reviewer
- **Overall assessment** The central question is timely and interesting. Testing whether a deeply conserved animal regulatory protein can function in a heterologous eukaryotic context is a conceptually valuable approach to dissect intrinsic versus coevolved properties. However, the abstract presents a largely negative result with modest positive signals, and the interpretive leap from "no robust binding or transcriptional response" to "evolutionary dependence of CTCF functions" is substantial. The evidence as summarized is insufficient to establish the strong evolutionary conclusion offered. The manuscript may be suitable for a specialized journal after full review, but the current abstract does not provide enough detail to evaluate technical rigor or the robustness of the negative and marginal positive findings.
- **Who would be interested in the results, and why** Researchers studying genome organization, chromatin biology, and the evolution of gene regulatory mechanisms. The heterologous expression approach may also interest those working on synthetic biology or on the functional conservation of transcription factors across deep evolutionary distances. The finding that chromatin association can occur without coevolution, while sequence-specific targeting cannot, would be of conceptual interest to evolutionary cell biologists.
- **Major strengths** The experimental design is conceptually elegant. Using budding yeast as a "naïve" system to test the autonomy of a metazoan regulatory protein is a clever and potentially powerful approach. The distinction between chromatin association and sequence-specific targeting is a useful framing. The negative result on transcriptional responses and accessibility changes, if technically solid, would be informative.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Human CTCF was efficiently expressed, localized to the nucleus and associated with yeast chromatin, yet failed to establish robust sequence-specific binding or substantial transcriptional responses."
- **Evidence pointer** Abstract only; no figures or methods provided
- **Concern** The abstract reports efficient expression, nuclear localization, and chromatin association, but provides no quantitative or qualitative data to support these claims. "Efficiently expressed" and "associated with yeast chromatin" are vague descriptors. Without knowing the expression level relative to endogenous yeast proteins, the fraction of cells expressing CTCF, the stoichiometry, or the nature of the chromatin association (e.g., ChIP-seq signal distribution, enrichment over background), it is impossible to judge whether the experimental system was actually functional or whether the negative results reflect a failed experiment rather than a biological finding.
- **Why it matters** The entire conclusion rests on the premise that human CTCF was present at sufficient levels and in a functional state in yeast. If expression was low, aggregated, or mislocalized at the subnuclear level, the negative results would be trivial. The abstract does not allow the reader to distinguish between "CTCF cannot function in yeast" and "our CTCF construct did not work in yeast."
- **Resolution test** Provide quantitative data on expression levels (e.g., western blot with a known standard), localization (e.g., microscopy images with a nuclear marker), and chromatin association (e.g., ChIP-seq enrichment scores, peak numbers, or genome-wide correlation with input). Show that the CTCF protein is intact, nuclear, and chromatin-bound at levels comparable to functional studies in human cells.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Interpretation of negative results
- **Claim pointer** "key aspects of CTCF target recognition and regulatory activity depend on long-term genome-protein coevolution"
- **Evidence pointer** Abstract only; no data on binding specificity or transcriptional responses provided
- **Concern** The abstract reports "no robust sequence-specific binding" and "no substantial transcriptional responses," but these are negative results. The strength of a negative conclusion depends entirely on the sensitivity and appropriateness of the assays used. For example, if the transcriptional analysis was performed under conditions where yeast cells were not actively growing or where the reporter system was insensitive, the negative result would be uninformative. Similarly, if the motif prediction used human CTCF motifs that are not conserved in yeast, the "predicted CTCF motifs" may be irrelevant. The abstract does not describe the assays, their dynamic range, or the positive controls used.
- **Why it matters** The evolutionary conclusion is only as strong as the negative evidence. If the assays were underpowered or poorly controlled, the conclusion that CTCF function requires coevolution is not supported. Conversely, if the assays were highly sensitive and well-controlled, the negative results would be compelling. The abstract does not allow this distinction.
- **Resolution test** Describe the sensitivity and controls for the binding and transcriptional assays. For binding, show that the ChIP-seq approach can detect sequence-specific binding of a known yeast DNA-binding protein under the same conditions. For transcription, show that the RNA-seq or reporter assay can detect modest transcriptional changes and that positive controls (e.g., a known yeast activator) produce the expected response.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Interpretation of marginal positive signals
- **Claim pointer** "modest footprinting and nucleosome-positioning effects were detected around predicted CTCF motifs"
- **Evidence pointer** Abstract only; no data shown
- **Concern** The abstract reports modest footprinting and nucleosome-positioning effects around predicted CTCF motifs, yet also states that no significant chromatin accessibility changes were observed. These two statements are in some tension. If CTCF is binding to predicted motifs and affecting nucleosome positioning, one might expect some accessibility changes, even if localized. The abstract does not explain how these modest effects were detected, whether they are statistically significant, or whether they are specific to CTCF motifs versus random genomic locations.
- **Why it matters** These modest effects are the only positive evidence that CTCF has any functional interaction with yeast chromatin. If they are robust and specific, they would support the idea that some aspects of CTCF function are evolutionarily autonomous. If they are marginal or nonspecific, they may represent noise. The abstract's framing is ambiguous.
- **Resolution test** Show the footprinting and nucleosome-positioning data with appropriate statistical comparisons to control regions. Demonstrate that the effects are specific to predicted CTCF motifs and are not observed at matched random loci. Quantify the magnitude of the effects and their reproducibility.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Title
- **Evidence pointer** Title
- **Issue** The title "A naïve genome reveals the evolutionary dependence of CTCF functions" is somewhat overstated relative to the abstract's findings. The abstract shows that some aspects of CTCF function (chromatin association) are independent of coevolution, while others (sequence-specific targeting, regulation) appear dependent. The title implies a stronger and more unidirectional conclusion than the data presented.
- **Required correction** Consider a more nuanced title, such as "Heterologous expression of human CTCF in yeast reveals coevolution-dependent and independent aspects of its function."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Terminology
- **Affected element** "naïve genome"
- **Evidence pointer** Title and abstract
- **Issue** The term "naïve genome" is not standard and may be confusing. It is not clear whether it refers to the absence of CTCF, the absence of CTCF binding sites, or the absence of any prior exposure to CTCF-like proteins. Yeast genomes may contain sequences that resemble CTCF motifs by chance, and the term "naïve" could be misinterpreted.
- **Required correction** Define the term explicitly or replace it with a more precise description, such as "a genome that has not coevolved with CTCF."

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Introduction of the evolutionary framework
- **Evidence pointer** Abstract, first sentence
- **Issue** The abstract opens with a general statement about genome regulatory proteins and coevolution, but does not provide any specific context for why CTCF is a particularly good test case. A brief mention of CTCF's conservation across animals and its known roles would help nonspecialist readers understand the significance.
- **Required correction** Add one sentence summarizing CTCF's known functions and its conservation, to frame the question for a broad audience.

- **Technical failings that need to be addressed before the case is established** R1-M1 and R1-M2 are the primary technical concerns. The lack of quantitative expression and binding data, and the absence of assay sensitivity controls, must be addressed before the evolutionary conclusion can be considered supported. R1-M3 also requires clarification of the specificity and significance of the modest positive signals.

- **Assessment against Nature-style criteria** 
  - Originality: The approach is original in its use of a deeply diverged heterologous system to test CTCF function. This is a creative experimental design.
  - Scientific importance: The question of which protein functions are intrinsic versus coevolved is of broad interest. However, the abstract's findings are largely negative, and the importance of a negative result depends heavily on the rigor of the demonstration. As presented, the importance is not yet established.
  - Interdisciplinary readership: The topic would appeal to molecular biologists, evolutionary biologists, and chromatin researchers. The abstract is written in a way that is accessible to these groups, though the "naïve genome" terminology may confuse some.
  - Technical soundness: Cannot be assessed from the abstract alone. The lack of methodological detail and quantitative data is a major limitation.
  - Readability for nonspecialists: The abstract is generally clear, but the evolutionary framing could be strengthened with a brief context on CTCF's known roles. The term "naïve genome" is not self-explanatory.
  - Overall, the manuscript has a conceptually interesting premise, but the evidence as summarized is not sufficient to support the strong evolutionary conclusion. The technical rigor and the interpretation of negative and marginal results need to be fully documented.

- **Recommendation posture** Currently not established from the provided evidence. The conceptual framing is promising, but the abstract does not provide sufficient data to evaluate the technical soundness of the experiments or the robustness of the negative and marginal positive findings. A full manuscript with detailed methods and quantitative results would be needed to assess whether the evolutionary conclusion is warranted. I would be supportive of the approach and interested in seeing the full data, but the case is not made in the abstract alone.

## Risk / unsupported claims
- The claim that "chromatin association can occur independently of prior evolutionary history" is supported only by the vague statement that CTCF "associated with yeast chromatin." No quantitative data are provided.
- The claim that "key aspects of CTCF target recognition and regulatory activity depend on long-term genome-protein coevolution" is an interpretation of negative results. Without evidence of assay sensitivity and appropriate controls, this conclusion is not supported.
- The claim of "modest footprinting and nucleosome-positioning effects" is unverifiable without data showing the magnitude, specificity, and statistical significance of these effects.
- The term "naïve genome" is used without definition and may imply a stronger claim about the yeast genome's evolutionary history than is warranted.