## Review setup

- **Input scope**: Abstract only (no full text, figures, tables, or supplementary materials provided)
- **Assessment boundary**: Claims and conclusions as stated in the abstract; technical evaluation limited to what is described therein
- **Shared manuscript claim summary**: The authors relocated two enhancers to over one thousand positions within the mouse Nanog locus, generating high-resolution functional maps. They report that enhancer activity on the Nanog promoter extends over tens of kilobases with asymmetric up/downstream patterns, that a weaker enhancer and an alternative promoter reporter produce similar landscapes, that 3D chromatin contacts (distance decay, CTCF, cohesin) largely explain the observed patterns, that promoters differ in responsiveness to enhancer activation, and that enhancer insertions at other loci can erase H3K27me3 heterochromatin over tens to hundreds of kilobases.
- **Visible evidence base**: Abstract text only; no figures, tables, methods, or statistical details
- **Missing materials affecting confidence**: Full manuscript, all figures and tables, methods section, statistical analyses, supplementary data, and code repository contents

## Reviewer

- **Overall assessment**: The abstract describes a technically ambitious and potentially valuable systematic study of enhancer position effects within a gene-dense locus. The scale of the experiment (over one thousand insertions) is impressive and the findings, if fully supported, would contribute meaningfully to understanding how genomic context shapes enhancer function. However, the abstract alone provides insufficient detail to evaluate the robustness of the conclusions. Several claims are stated without quantitative support, and the relationship between the chromatin contact model and the observed activity patterns is described only qualitatively. The heterochromatin erasure finding is intriguing but its connection to the main enhancer positioning theme is not clearly articulated. The manuscript may be of interest to researchers in gene regulation, chromatin biology, and genome engineering, but the case for the central claims cannot be fully assessed from the supplied material.

- **Who would be interested in the results, and why**: Researchers studying enhancer-promoter communication, 3D genome organization, and transcriptional regulation would be the primary audience. The systematic perturbation approach may also interest those developing or using high-throughput enhancer assays. The heterochromatin erasure observation could attract investigators working on epigenetic silencing and chromatin state transitions. The methodological framework of large-scale enhancer relocation may be of broader interest to the genome engineering community.

- **Major strengths**: The experimental scale is substantial, with over one thousand insertion positions providing high-resolution mapping. The use of two enhancers of different strengths and an alternative promoter reporter constitutes a thoughtful design for testing generality. The integration of 3D chromatin contact data with functional readouts addresses a central question in the field. The inclusion of heterochromatin erasure as an additional outcome broadens the scope beyond promoter activation.

- **Major Concerns**:

- **Concern ID**: R1-M1
- **Severity**: Major
- **Blocking**: Yes
- **Axis**: Evidence sufficiency
- **Claim pointer**: "a strong enhancer can activate the Nanog promoter over several tens of kilobases, but in patterns that differ strongly between up- and downstream positions"
- **Evidence pointer**: Abstract, no figure or table specified
- **Concern**: The abstract states that enhancer activity extends over tens of kilobases with strong up/downstream asymmetry, but provides no quantitative metrics. No effect sizes, distance thresholds, statistical significance values, or comparison of the two directions are given. The term "strongly" is a qualitative judgment that cannot be evaluated.
- **Why it matters**: The magnitude and directionality of enhancer action are central to the paper's thesis. Without quantitative support, the reader cannot assess whether the observed patterns are robust, reproducible, or biologically meaningful versus marginal effects.
- **Resolution test**: Provide effect size measurements with confidence intervals, statistical comparisons between up- and downstream activity at matched distances, and the number of independent replicates supporting each position.

- **Concern ID**: R1-M2
- **Severity**: Major
- **Blocking**: Yes
- **Axis**: Evidence sufficiency
- **Claim pointer**: "This landscape is largely explained by 3D chromatin contacts as driven by a combination of distance-dependent decay, CTCF binding sites and cohesin, but not by detected focal contacts among other regulatory elements in the locus"
- **Evidence pointer**: Abstract, no figure or table specified
- **Concern**: The claim that the activity landscape is "largely explained" by a specific combination of factors is stated without any quantitative model fit, variance explained, or comparison against alternative models. The negative claim regarding focal contacts is also presented without supporting data. The relative contribution of each factor (distance decay, CTCF, cohesin) is not disaggregated.
- **Why it matters**: This is the mechanistic core of the paper. A claim of explanation requires a formal model with goodness-of-fit metrics and ideally a comparison against competing models. Without this, the conclusion is not established.
- **Resolution test**: Present a quantitative model (e.g., regression or machine learning) relating chromatin contact features to enhancer activity, with variance explained, feature importance, and model comparison against alternatives that include or exclude focal contacts.

- **Concern ID**: R1-M3
- **Severity**: Major
- **Blocking**: Yes
- **Axis**: Evidence sufficiency
- **Claim pointer**: "promoters differ substantially in their responsiveness to enhancer activation"
- **Evidence pointer**: Abstract, no figure or table specified
- **Concern**: The abstract reports that promoters differ in responsiveness but provides no information on which promoters were tested, the magnitude of differences, or the experimental design. It is unclear whether this is a systematic comparison or an incidental observation.
- **Why it matters**: Promoter responsiveness is presented as a distinct finding, but without details on the promoter panel and the range of responses, its significance cannot be evaluated. This claim may also interact with the main enhancer positioning results in ways that are not described.
- **Resolution test**: Specify the promoters tested, the range of activity differences observed, and the statistical significance of the differences. Clarify whether promoter identity interacts with enhancer position effects.

- **Concern ID**: R1-M4
- **Severity**: Major
- **Blocking**: No
- **Axis**: Coherence and framing
- **Claim pointer**: "insertions in other genomic loci demonstrate that an enhancer can trigger erasure of H3K27me3 heterochromatin over tens to hundreds of kilobases"
- **Evidence pointer**: Abstract, no figure or table specified
- **Concern**: The heterochromatin erasure finding appears as a separate result without explicit connection to the enhancer positioning theme of the Nanog locus. The abstract does not explain how this observation relates to the main conclusions about enhancer-promoter communication or genomic context effects.
- **Why it matters**: If this is a major finding, its relationship to the central narrative should be articulated. If it is a secondary observation, its inclusion in the abstract without context may overstate its importance relative to the main results.
- **Resolution test**: Clarify the conceptual link between heterochromatin erasure and the enhancer positioning study, or reposition this finding as a distinct but related observation with its own supporting evidence.

- **Minor Comments**:

- **Concern ID**: R1-m1
- **Severity**: Minor
- **Axis**: Reproducibility
- **Affected element**: Experimental design description
- **Evidence pointer**: Abstract
- **Issue**: The abstract does not state the cell type or experimental system used for the enhancer relocation experiments.
- **Required correction**: Specify the cell type and any relevant culture or differentiation conditions in the abstract or clearly reference the methods section.

- **Concern ID**: R1-m2
- **Severity**: Minor
- **Axis**: Terminology
- **Affected element**: "focal contacts"
- **Evidence pointer**: Abstract
- **Issue**: The term "focal contacts" is used without definition. It is unclear whether this refers to specific chromatin interactions, loop extrusion barriers, or something else.
- **Required correction**: Define the term at first use or use more standard terminology such as "specific chromatin loops" or "point-to-point interactions."

- **Concern ID**: R1-m3
- **Severity**: Minor
- **Axis**: Completeness
- **Affected element**: Data availability statement
- **Evidence pointer**: Footnotes
- **Issue**: The GitHub and Zenodo links are provided but the abstract does not indicate whether these contain processed data, analysis code, or both.
- **Required correction**: Briefly state what is available at each repository in the data availability section.

- **Concern ID**: R1-m4
- **Severity**: Minor
- **Axis**: Interpretation
- **Affected element**: "weaker enhancer yielded a highly similar landscape"
- **Evidence pointer**: Abstract
- **Issue**: The similarity between the strong and weak enhancer landscapes is stated qualitatively. It is unclear whether this similarity is in the spatial pattern, the magnitude of activity, or both.
- **Required correction**: Clarify whether the similarity refers to the shape of the activity profile, the absolute activity levels, or a normalized comparison.

## Risk / unsupported claims

- The claim that the activity landscape is "largely explained" by 3D chromatin contacts is unsupported without quantitative model fitting and variance metrics.
- The claim that promoters "differ substantially" in responsiveness is unsupported without specification of the promoter panel and effect magnitudes.
- The claim of "strong" up/downstream asymmetry is unsupported without quantitative comparisons.
- The heterochromatin erasure claim is unverifiable from the abstract alone; no data on the loci tested, the extent of erasure, or the kinetics are provided.
- The generalizability of the findings beyond the Nanog locus and the two enhancers tested is not established.
- The relationship between the enhancer relocation results and the heterochromatin erasure observation is not articulated, making the overall coherence of the study difficult to assess.

## Assessment against Nature-style criteria

- **Originality**: The systematic relocation of enhancers to over one thousand positions within an endogenous locus represents a distinctive approach. While enhancer reporter assays and chromatin contact mapping are established methods, the scale and integration of these approaches within a single gene-dense locus may offer a novel perspective. The originality cannot be fully assessed without seeing how the results compare to existing models of enhancer-promoter communication.
- **Scientific importance**: The question of how genomic context shapes enhancer activity is of central importance to gene regulation. If the findings are robust and generalizable, they could inform models of enhancer-promoter specificity and the interpretation of disease-associated noncoding variants. The importance is potentially high, but the abstract does not yet demonstrate the breadth of implications.
- **Interdisciplinary readership**: The topic is relevant to molecular biology, genomics, and chromatin biology. The methodological approach may also interest computational biologists working on 3D genome modeling. The heterochromatin erasure finding could extend the readership to epigenetics researchers. The interdisciplinary reach is moderate to high, depending on how the full manuscript frames these connections.
- **Technical soundness**: The experimental scale suggests technical sophistication, but the abstract provides no details on the insertion strategy, controls for position effects, replication, or statistical methods. The chromatin contact analysis is described only qualitatively. Technical soundness cannot be evaluated from the supplied material.
- **Readability for nonspecialists**: The abstract is concise and uses standard terminology, but several terms ("focal contacts," "H3K27me3 heterochromatin") assume background knowledge. The logical flow from enhancer positioning to chromatin contacts to heterochromatin erasure is not fully developed. The abstract is accessible to specialists but would benefit from clearer articulation of the conceptual thread for a broader audience.

## Recommendation posture

Currently not established from the provided evidence. The abstract describes a potentially significant study, but the central mechanistic claims are stated without quantitative support, and the technical details necessary for evaluation are absent. A full assessment requires the complete manuscript, figures, and methods. The recommendation is conditional: if the full manuscript provides robust quantitative support for the chromatin contact model and the promoter responsiveness claim, the study could be of considerable interest. The heterochromatin erasure finding, if rigorously demonstrated, would add further value. However, based on the abstract alone, the case for the paper's central conclusions is not yet made.