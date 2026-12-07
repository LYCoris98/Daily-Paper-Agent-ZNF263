## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or statistical details were available for verification
- **Shared manuscript claim summary** The authors report that two paralogous transcription factors, ZBTB7A and ZBTB7B, compete for binding at shared genomic motifs, many of which are adjacent to CTCF motifs. Acute depletion of ZBTB7A increases nearby CTCF occupancy, while depletion of ZBTB7B decreases it. These opposing effects converge on the same ZBTB7-CTCF motif pairs and modulate CTCF-mediated chromatin looping frequency and nearby gene expression. Simultaneous depletion of both factors neutralizes these effects. The authors propose a "rheostat" model in which paralog competition tunes CTCF function and genome organization.
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** All experimental details, including degradation system validation, genome-wide mapping data (ChIP-seq, Hi-C, RNA-seq), statistical analyses, replicate information, and motif-level quantification

## Reviewer
- **Overall assessment** The abstract presents a conceptually interesting and potentially significant model in which two paralogous transcription factors act as opposing rheostats on CTCF-mediated chromatin looping. The central claim, that ZBTB7A and ZBTB7B compete for shared motifs and thereby bidirectionally modulate CTCF occupancy and looping, is mechanistically plausible and would be of broad interest to the chromatin biology and gene regulation communities. However, the abstract alone provides no quantitative evidence, no experimental validation details, and no indication of effect sizes or statistical robustness. The strength of the conclusions cannot be assessed from the supplied material. The conceptual framing is attractive, but the evidentiary basis is entirely unverifiable at this stage.
- **Who would be interested in the results, and why** Chromatin biologists studying 3D genome organization, transcription factor biologists interested in paralog functional diversification, and researchers working on CTCF-mediated loop regulation. The proposed rheostat mechanism would also interest those studying homeostatic control of genome architecture and the interplay between sequence-specific TFs and architectural proteins.
- **Major strengths** The conceptual model is novel and clearly articulated. The idea that two paralogous TFs compete for the same motifs to bidirectionally tune CTCF occupancy and looping is an elegant extension of existing knowledge. The use of acute protein degradation is methodologically appropriate for distinguishing direct from indirect effects. The neutralizing effect of double depletion is a logical and powerful experimental design.
- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "Loss of ZBTB7A or ZBTB7B alone turns up or down nearby CTCF occupancy level, respectively"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract states directional effects on CTCF occupancy without providing any quantitative data, effect sizes, genomic context, or statistical significance. It is unclear how many loci show these effects, whether the effects are genome-wide or restricted to a subset of sites, and how robust the directionality is across biological replicates.
- **Why it matters** The bidirectional effect on CTCF occupancy is the foundational observation upon which the entire rheostat model rests. If this effect is weak, highly variable, or restricted to a small number of loci, the model's generalizability would be substantially weakened.
- **Resolution test** Provide genome-wide occupancy data (e.g., ChIP-seq) with clear quantification of CTCF signal changes at ZBTB7-CTCF motif duos following single and double depletion, including effect size distributions, statistical tests, and replicate consistency.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Causal inference
- **Claim pointer** "Such competitions converge at the same group of ZBTB7-CTCF motif duos"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract claims that the effects of ZBTB7A and ZBTB7B depletion converge on the same motif duos, but no data are shown to demonstrate that the affected loci overlap between the two depletion conditions. It is also unclear whether the competition is direct (both factors binding the same motif) or indirect (e.g., via shared cofactors or chromatin state changes).
- **Why it matters** The convergence claim is central to the rheostat model. If the two factors act on largely non-overlapping loci, the model would need substantial revision. Direct competition at shared motifs is mechanistically distinct from indirect effects and has different implications for how the system is regulated.
- **Resolution test** Show overlap analysis of ZBTB7A- and ZBTB7B-affected CTCF sites, with statistical enrichment testing. Provide evidence for direct competition, such as reciprocal ChIP-seq changes at shared motifs or in vitro binding assays.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Functional consequence
- **Claim pointer** "ZBTB7A and ZBTB7B play opposing roles in tuning CTCF-mediated chromatin looping frequency and nearby gene transcription level"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract asserts that looping frequency and transcription are modulated in opposing directions by the two factors, but no quantitative data are presented. It is unclear whether the changes in looping and transcription are of biologically meaningful magnitude, whether they correlate with CTCF occupancy changes at the same loci, and whether the transcriptional effects are direct or secondary to looping changes.
- **Why it matters** The physiological relevance of the proposed mechanism depends on demonstrating that the occupancy changes translate into functional consequences at the level of chromatin structure and gene expression. Without these data, the model remains speculative.
- **Resolution test** Provide Hi-C or similar data showing loop strength changes at affected loci, with matched RNA-seq data demonstrating directional transcriptional changes. Include correlation analyses between CTCF occupancy, loop strength, and gene expression changes.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "Our results provide a paradigm of how competitions between two paralogous TFs for the same binding sites can serve as rheostats for nearby target protein functions"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract generalizes from a single pair of paralogous TFs to a broader paradigm. While this is a reasonable framing for a high-impact claim, the evidence presented in the abstract is limited to ZBTB7A and ZBTB7B. It is unclear whether the authors provide any additional data (e.g., other paralog pairs, evolutionary analysis, or predictive modeling) to support the generality of the paradigm.
- **Why it matters** The paradigm claim substantially increases the significance of the work. If unsupported by additional evidence, it should be framed as a hypothesis rather than a conclusion.
- **Resolution test** Either provide additional supporting data (e.g., analysis of other paralog pairs, conservation analysis, or a predictive framework) or temper the claim to reflect that this is a proposed paradigm based on a single example.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; "rheostat"
- **Issue** The term "rheostat" is used without definition. While the intended meaning is likely clear to specialists, a brief operational definition would improve accessibility.
- **Required correction** Define "rheostat" in the context of the model, e.g., a mechanism that continuously tunes output rather than acting as a binary switch.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Experimental system
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract does not state the cell type or organism in which the experiments were performed. This is essential context for evaluating the relevance and generalizability of the findings.
- **Required correction** Specify the cell type and species in the abstract.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Neutralization claim
- **Evidence pointer** Abstract; "The acute depletion of both ZBTB7A and ZBTB7B neutralizes their opposite effects"
- **Issue** The neutralization result is presented as a clean outcome, but it is unclear whether the double depletion restores CTCF occupancy and looping to baseline levels or to an intermediate state. The term "neutralizes" is ambiguous.
- **Required correction** Clarify whether double depletion returns the system to baseline or to a different state, and describe the quantitative outcome.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Scope
- **Affected element** Motif definition
- **Evidence pointer** Abstract; "shared motifs"
- **Issue** The abstract does not specify what constitutes a "shared motif" for ZBTB7A and ZBTB7B, nor how "juxtaposed with a CTCF motif" is defined (distance threshold, orientation, etc.).
- **Required correction** Provide operational definitions for "shared motif" and "juxtaposed" in the abstract or methods.

## Risk / unsupported claims
- The directional effects of ZBTB7A and ZBTB7B depletion on CTCF occupancy are stated without quantitative support.
- The convergence of effects at shared motif duos is claimed without overlap data.
- The opposing effects on looping frequency and transcription are asserted without functional data.
- The "paradigm" claim generalizes beyond the single example studied.
- The neutralization effect of double depletion is described without quantitative detail.
- The term "rheostat" is used as a mechanistic model without supporting kinetic or dose-response data.