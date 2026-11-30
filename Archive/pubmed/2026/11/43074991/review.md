## Review setup
- **Input scope** Full manuscript text (Abstract, Introduction, Results, Discussion, Methods, Data availability)
- **Assessment boundary** Scientific and technical evaluation of the claims, methods, and evidence as presented; no external replication or code execution performed
- **Shared manuscript claim summary** The manuscript claims that the exponential background model used by Mustache for assigning statistical significance to chromatin loop candidates in scale-space Hi-C analysis is suboptimal, and that replacing it with a Weibull distribution improves loop detection, uncovering thousands of additional loops supported by enrichment analyses and biological features.
- **Visible evidence base** Results sections with figures referenced (Figures 1–4), supplementary figures and tables referenced, Methods section describing distribution fitting and significance calculation, data availability statement
- **Missing materials affecting confidence** Figures and supplementary materials not provided; exact numerical values for many reported percentages and counts not given in text; code repository not inspected; details of Mustache implementation adaptation not fully specified

## Reviewer
- **Overall assessment** The manuscript addresses a relevant and potentially impactful question in chromatin loop detection, namely the choice of background distribution in the scale-space approach implemented by Mustache. The core observation that the Weibull distribution fits background DoG responses better than the exponential distribution is plausible and worth investigating. However, the manuscript as presented has several technical gaps that prevent full evaluation of the claims. The lack of figures and supplementary materials, incomplete methodological details, and some inconsistencies in the text make it difficult to assess the robustness of the results. The biological validation is reasonable but not comprehensive. The work is likely of interest to the computational genomics community, but the current evidence does not fully establish that the Weibull background is universally superior.

- **Who would be interested in the results, and why** Computational biologists and bioinformaticians working on 3D genome organization, specifically those developing or using Hi-C analysis tools. The results are also relevant to researchers applying loop calling methods in their studies, as the choice of background model could affect the set of loops identified. The paper may also interest method developers working on scale-space approaches in other imaging or signal processing contexts.

- **Major strengths**
  1. The question is well-motivated and addresses a specific, testable limitation of a widely used tool (Mustache).
  2. The approach of keeping the detection algorithm fixed while changing only the background model is a clean experimental design that isolates the effect of the distribution choice.
  3. Multiple validation strategies are employed, including APA, CTCF/Cohesin overlap, and comparison with orthogonal interaction capture methods.
  4. The software is made available, which facilitates reproducibility and further testing by the community.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "We found that the Weibull distribution describes the local background DoC responses the best with the least average Residual Sum of Squares (RSS) value followed by the exponential distribution"
- **Evidence pointer** Figure 1, Supplementary Table S1
- **Concern** The manuscript reports that the Weibull distribution fits best based on RSS, AIC, and Anderson-Darling statistics, but the actual figures and supplementary tables are not provided in the submitted material. Without seeing the distribution fits, the magnitude of differences, or the variability across local regions, it is impossible to assess whether the improvement is substantial or marginal. Furthermore, the text states that "the averaged RSS analysis" was used, but no details are given on how many local regions were tested, how representative they are, or whether the improvement is consistent across regions or driven by a subset.
- **Why it matters** The entire premise of the paper rests on the claim that the Weibull distribution is a better background model. If the improvement is marginal or inconsistent, the subsequent claims about improved loop detection are weakened. The reader needs to see the actual fit comparisons to judge the significance of the finding.
- **Resolution test** Provide the figures and supplementary tables, including quantitative summaries of RSS, AIC, and Anderson-Darling statistics across all tested regions, with measures of variability. Show representative examples of fits for each distribution.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Technical soundness
- **Claim pointer** "In GM13078 cell line, adopting exponential background distribution yielded 16,350 loops... switching to the Weibull distribution uncovered 23,159 loops, out of which 7,405 loops were unique to the Weibull distribution and 15,754 common with the exponential background"
- **Evidence pointer** Figure 2
- **Concern** The manuscript reports specific loop counts but does not provide the actual Venn diagrams or bar plots referenced as Figure 2. More critically, the text does not explain how the significance threshold was applied when switching from exponential to Weibull. The FDR correction procedure is mentioned, but it is unclear whether the same raw p-value threshold, the same FDR threshold, or the same number of loops was used for both distributions. If the thresholding approach differs, the comparison may not be fair. Additionally, the statement "We also verified that none of the loops unique to the Weibull distribution overlapped with the loops reported in one of the earliest results of detection of chromatin loops using the tool HICCUPS" is confusing, as it seems to contradict the later statement that the Weibull background found 3,321 previously unreported loops while recovering 9,538 of 10,089 exponential loops. The relationship between the HICCUPS comparison and the exponential/Weibull comparison needs clarification.
- **Why it matters** The claim of uncovering thousands of new loops is central to the paper. If the thresholding is not comparable, the additional loops may simply be an artifact of a more lenient threshold. The HICCUPS comparison is also unclear and could confuse readers about the actual novelty of the findings.
- **Resolution test** Clarify the thresholding procedure for both distributions. Provide the actual Figure 2 with Venn diagrams and APA plots. Explain the HICCUPS comparison more clearly, specifying whether the 3,321 loops are those not found by either HICCUPS or exponential background, and how the overlap was defined.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Reproducibility
- **Claim pointer** "We used the blob detection algorithm directly from Mustache... We adapted the code from Mustache and modified it to allow the choice of Weibull or exponential distribution as the background model"
- **Evidence pointer** Methods section, Data availability statement
- **Concern** The Methods section states that the blob detection algorithm from Mustache was used directly, but the description of how the Weibull distribution was integrated is incomplete. Specifically, the manuscript does not explain how the Weibull parameters are estimated for each local region, whether the same estimation procedure (minimizing RSS) is used for both distributions, or how the p-value calculation differs between the two models. The reference to the "distfit" package is helpful, but the exact fitting procedure and any differences from the Mustache implementation are not described. Additionally, the code is said to be available on GitHub, but the repository was not inspected as part of this review.
- **Why it matters** For the results to be reproducible and for other researchers to adopt the Weibull background, the methodological details must be complete. If the implementation has any subtle differences from Mustache beyond the distribution choice, the comparison may not be clean.
- **Resolution test** Provide a detailed description of the Weibull fitting procedure, including parameter estimation, p-value calculation, and any modifications to the Mustache code. Ensure the GitHub repository contains clear documentation and is publicly accessible.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Statistical rigor
- **Claim pointer** "The APA scores were comparable for both the background distributions and like previously reported APA scores for chromatin loops by other methods"
- **Evidence pointer** Figure 2, Figure 3, Supplementary Figures S1–S4
- **Concern** The manuscript reports APA scores as a measure of enrichment but does not provide the actual numerical values or statistical comparisons between the exponential and Weibull unique loop sets. The text states that the Weibull-unique loops show "sharper enrichment" and "slightly higher APA score," but no statistical test is reported to determine whether these differences are significant. Furthermore, the APA analysis is performed on a 21×21 window, but the choice of window size and the handling of distance-dependent background are not discussed.
- **Why it matters** The claim that Weibull-unique loops are supported by enrichment relies on the APA analysis. Without statistical comparison, the reader cannot determine whether the observed differences are meaningful or within the range of noise.
- **Resolution test** Report the numerical APA scores for each loop set, with appropriate statistical tests (e.g., permutation test or bootstrap) comparing the distributions. Provide details on the APA window size selection and any normalization procedures.

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Biological validation
- **Claim pointer** "High percentage of the detected loops using both background models were found to overlap with CTCF peaks... The loops which were unique to the Weibull distribution showed 88% and 85% overlap with CTCF peaks in GM13078, and K562 lines, respectively"
- **Evidence pointer** Results section, no specific figure or table referenced
- **Concern** The manuscript reports high overlap percentages with CTCF and Cohesin binding, but the analysis is described only in text without a dedicated figure or table. The text does not specify how the overlap was defined (e.g., fraction of loops with at least one anchor overlapping a peak, or both anchors), how the background expectation was calculated, or whether the overlap is significantly higher than expected by chance. The comparison with CHIA-PET and HiChIP data is also presented without quantitative details or statistical assessment.
- **Why it matters** The biological validation is a key component of the claim that the newly discovered loops are real. Without a clear definition of overlap and a comparison to a null expectation, the high percentages may be misleading.
- **Resolution test** Provide a dedicated figure or table showing the overlap analysis, with clear definitions of overlap criteria, background expectations, and statistical significance. Include the CHIA-PET and HiChIP comparisons with quantitative results.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Abstract
- **Evidence pointer** Abstract
- **Issue** The abstract states "Previously uncovered loops (in the order of thousands) can be detected with the new background model" but does not specify the total number of loops detected or the proportion that are new. The phrase "in the order of thousands" is vague.
- **Required correction** Provide specific numbers in the abstract, e.g., "7,405 additional loops in GM13078 and 2,770 in K562."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Consistency
- **Affected element** Results section, Discussion section
- **Evidence pointer** Results, Discussion
- **Issue** The manuscript uses "Mustache" and "MUSTACHE" interchangeably. The original tool is published as "Mustache" and should be referred to consistently.
- **Required correction** Use a consistent capitalization throughout the manuscript.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Methods section
- **Evidence pointer** Methods, Data availability
- **Issue** The Methods section mentions "the Hi-C contact map is divided into smaller regions" but does not specify the size of these regions or how they are defined. This is relevant for reproducibility.
- **Required correction** Provide the region size and any overlap or sliding window parameters used.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Statistical reporting
- **Affected element** Results section
- **Evidence pointer** Results, "Chromatin loops show significant overlap with features involved in loop formation"
- **Issue** The text reports percentages of overlap with CTCF and Cohesin but does not report the number of loops in each category (e.g., total loops, unique loops) alongside the percentages.
- **Required correction** Report the absolute numbers alongside percentages for all overlap analyses.

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Discussion section
- **Evidence pointer** Discussion
- **Issue** The Discussion states "The loops unique to the exponential background are recommended not be completely discarded since they were also supported by chromatin features even though they had lower APA enrichment score." This is a reasonable suggestion, but the manuscript does not provide a clear framework for how users should integrate or prioritize loops from different background models.
- **Required correction** Provide a practical recommendation or decision tree for users of WLoops, e.g., which loop set to use as primary and which as supplementary.

- **Technical failings that need to be addressed before the case is established**
  - R1-M1: The core claim of Weibull being a better fit is not verifiable without the actual figures and quantitative comparisons.
  - R1-M2: The thresholding procedure for comparing loop sets between distributions is unclear, which could invalidate the claim of uncovering new loops.
  - R1-M3: The implementation details of the Weibull integration are incomplete, affecting reproducibility.
  - R1-M4: The APA analysis lacks statistical comparison between loop sets.
  - R1-M5: The biological validation lacks clear definitions and statistical assessment.

- **Assessment against Nature-style criteria**
  - **Originality**: Moderate. The idea of testing alternative background distributions in scale-space Hi-C analysis is a reasonable incremental contribution, but it is not conceptually novel. The manuscript does not introduce a new algorithm or a new biological insight, but rather a modification to an existing tool.
  - **Scientific importance**: Moderate. The results could be useful for the community, as they suggest that a simple change in background model can uncover additional loops. However, the broader biological significance of these additional loops is not deeply explored.
  - **Interdisciplinary readership**: Limited. The manuscript is primarily of interest to computational biologists working on Hi-C analysis. It is unlikely to attract readers from outside this niche.
  - **Technical soundness**: Currently insufficient. The main technical claims are not fully supported by the provided evidence, and several methodological details are missing.
  - **Readability for nonspecialists**: Acceptable. The manuscript is generally well-written and the concepts are explained clearly, but some parts (e.g., the description of the Weibull fitting) may be challenging for readers without a statistical background.

- **Recommendation posture** Currently not established from the provided evidence. The manuscript addresses a relevant question and the preliminary results are suggestive, but the missing figures, incomplete methodological details, and unclear statistical comparisons prevent a full evaluation. The authors should be encouraged to resubmit after addressing the major concerns, particularly providing the actual data and clarifying the thresholding and statistical procedures.

## Risk / unsupported claims
- The claim that the Weibull distribution is the "optimal" background model is not supported by the evidence presented, as only four distributions were tested and the comparison is not fully shown.
- The claim that "previously uncovered loops (in the order of thousands)" are detected is not fully supported without clarifying the thresholding procedure and showing the actual loop counts.
- The claim that the newly detected loops have "strong biological evidence" is based on overlap analyses that are not fully described or statistically assessed.
- The statement that "the Weibull background has 2 to 3 times more unique loops than the exponential distribution" in the supplementary analyses is not verifiable without the supplementary figures.
- The claim that the results "may have biological relevance" is speculative and not directly tested in this manuscript.