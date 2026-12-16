# MCPMA-2027 — Glossary

**Market Curve Pattern Matching Algorithm 2027 | v0.1.0 | Research terminology**

This glossary defines local usage for the proposed research architecture. It does not establish universal terminology or certify implementation, empirical effectiveness, or novelty. Specifications and resolved contracts govern execution; registries govern machine-readable identifiers. See [README](README.md), [START-HERE](START-HERE.md) and [CONTENTS](CONTENTS.md).

## 1. Research objects and event language
| Term | Definition and boundary | Source |
|---|---|---|
| **Market Curve** | A time-ordered series of market observations under an explicit instrument, calendar, sampling and price-adjustment contract. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Target Pattern** | A versioned structural template with event, frame and qualification contracts; not a prediction by itself. | [SPEC-003](specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md) |
| **Candidate Occurrence** | A localized window proposed for comparison with a target; not yet a qualified match. | [SPEC-003](specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md) |
| **Qualified Occurrence** | A target-window pair satisfying the declared final structural qualification contract. | [SPEC-003](specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md) |
| **VIP** | An important structural point or interval selected under an extraction Perspective. The original proposal uses VIP as a project term; importance is contextual. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Peak (P)** | A qualified local maximum under the extraction and confirmation policy. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Valley (V)** | A qualified local minimum under the extraction and confirmation policy. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Cliff (C)** | A qualified steep-change event, potentially an interval rather than a point. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Filler (F)** | A native or dynamically qualified event that may be skipped under the search contract. | [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| **Event Language** | Compact P/V/C/F vocabulary paired with rich structural evidence; not a replacement for numerical data. | [MCPMA-003](papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md) |
| **Event Word** | A token with a stable reference to its underlying event evidence. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Event CCC** | Purpose-qualified descriptor record containing event attributes, units, provenance and method/Perspective references. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Prominence** | A measure of local extremum significance under a declared extraction method; not a universal quality score. | [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| **Confirmation Time** | Time when required evidence for a structural event becomes available; distinct from its representative event time. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Available At** | Earliest time a particular evidence revision may legitimately be used. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Perspective** | Versioned computational viewpoint specifying observation, extraction, qualification and representation choices. | [EXT-004](extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md) |
| **Dynamic Filler Qualification** | Context-dependent assignment of effective Filler status while preserving original type and evidence. | [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| **Effective Sequence** | Retained event sequence after applying a qualified filler policy. | [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) |
| **Filler Budget** | Constraints on skipped count, consecutive skips, time span and connecting path magnitude. | [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| **Protected Anchor** | An event role protected against filler downgrade under the relevant search contract; not proof of final anchor qualification. | [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| **Contextual Structural Node** | Generalized structural member whose computational role may be qualified by purpose and dependency constraints. | [EXT-003](extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md) |
## 2. References, framing and mathematical filtering
| Term | Definition and boundary | Source |
|---|---|---|
| **Adjacent Delta** | Local difference d_i = y_i - y_(i-1), relative to the preceding member in the specified sequence. | [SPEC-004](specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md) |
| **Anchor Delta** | Difference D_i = y_i - y_a, relative to a common qualified anchor. | [SPEC-004](specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md) |
| **Triggering Anchor** | A qualified reference event or sample defining the frame origin; not a fifth event token. | [SPEC-007](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) |
| **Anchor Hypothesis** | Proposed reference requiring qualification before downstream use. | [SPEC-007](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) |
| **VIP Frame** | Explicit set of structural members, reference, coordinates, weights and membership policy. | [SPEC-007](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) |
| **Frame Membership** | The selected members participating in a frame calculation, independent of Phase 1 filler decisions unless explicitly linked. | [SPEC-007](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) |
| **Half-Magnitude (H)** | Signed anchor price minus the mean price of frame members; not half the range or an absolute magnitude. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Half-Magnitude Distance** | Absolute difference between target and candidate H values under compatible contracts. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Reference-Decoupled Computational Responsibility** | Allocation of distinct reference systems to stages according to availability and purpose. | [MCPMA-004](papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md) |
| **Progressive Reference Formation (PRF)** | Upstream computation proposes and qualifies references needed by downstream responsibilities. | [EXT-006](extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md) |
| **Reference Transformation** | Change of coordinate reference with fixed member identity. | [SPEC-004](specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md) |
| **Membership Transformation** | Change of participating structural members, requiring descriptor recomputation or qualified update. | [EXT-006](extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md) |
| **Normalization** | Declared transformation of values or time to a comparison space; raw, relative, log and volatility-adjusted views are distinct. | [EXT-005](extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md) |
| **Translation Invariance** | H remains unchanged when a common constant is added to all frame prices and anchor. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Scale Sensitivity** | Under y' = a y + b with a positive, H' = a H; H is not inherently scale invariant. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Descriptor Collision** | Different structures yielding the same descriptor value. | [EX-007](examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md) |
| **Split-Frame Lower Bound** | Weighted absolute block-mean residuals, bounded above by aligned MAE under fixed compatible correspondence and weights. | [EXT-005](extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md) |
| **Heuristic Filtering** | Candidate reduction without a proof of preserving every final qualifying match. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Certified Safe Exclusion** | Rejection supported by a valid necessary-condition or score-bound certificate under the frozen final contract. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Score Upper Bound** | A proven ceiling on possible final score, used for exclusion only when strictly below the acceptance threshold. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
## 3. Search, correspondence and qualification
| Term | Definition and boundary | Source |
|---|---|---|
| **Phase 1** | Generic Event Sequence Search and Merge Localization; produces candidate windows and anchor hypotheses. | [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) |
| **Phase 2** | Anchor qualification, framing and low-cost geometric filtering; survivors are not final matches. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **Phase 3** | Correspondence, pairwise comparison, scoring-tree aggregation and final structural qualification. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Merge Engine** | Stable sequence-matching mechanism consuming effective tokens and explicit skip constraints. | [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) |
| **isFiller** | Boolean plugin interface for resolved dynamic filler decisions; unresolved evidence requires a richer result. | [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| **isSkippable** | Proposed generalized interface for context-qualified structural skipping subject to dependencies. | [EXT-003](extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md) |
| **Correspondence** | Explicit mapping of target and candidate members, including permitted gaps and multiplicities. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **L1 Aligned Matching** | Fixed one-to-one correspondence; independent of similarity score. | [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md) |
| **L2 Near-Aligned Matching** | Bounded insertions, deletions or correspondence adjustments. | [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md) |
| **L3 General Unaligned Matching** | Research direction involving partial mappings, weak evidence and competing hypotheses. | [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md) |
| **Pairwise Comparison** | Local comparison of corresponding members or descriptors under declared scales and metrics. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Structural Scoring Tree** | Hierarchical aggregation of local scores, evidence, weights and qualification gates. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Morphology Score** | Structural similarity score, distinct from market context and outcome measures; not a probability. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Residual** | Localized discrepancy or unresolved evidence that may guide further computation or method proposals. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Observation Missing** | Underlying observation unavailable; route to evidence recovery or qualified uncertainty. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **Recognition Missing** | Observation exists but extraction misses the event; route to local re-extraction. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **Perspective Missing** | Event is not qualified under the current view; route to alternative Perspective evaluation. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **Structural Missing** | Evidence supports actual structural absence; route to partial correspondence and residual analysis. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **Responsibility Routing** | Dispatch of a localized residual to the responsible upstream or alternative computation. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **Coverage** | Extent of the declared candidate universe accounted for; incomplete or heuristic search must be reported explicitly. | [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) |
| **False Rejection** | Exclusion of a candidate that would qualify under the exhaustive reference final contract. | [EX-007](examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md) |
| **PASS / REJECT / UNDETERMINED** | Phase 2 outcomes: retain, reject under the declared policy, or preserve uncertainty. Heuristic rejection is not certified exclusion. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| **UNRESOLVED** | Qualification or evidence state requiring further work; not a negative observation. | [SPEC-010](specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md) |
| **INVALID_CONTRACT** | Execution error caused by incompatible or invalid computational inputs, not a similarity decision. | [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
## 4. Market evidence and validation
| Term | Definition and boundary | Source |
|---|---|---|
| **Pattern Recognition** | Determination of structural correspondence and similarity. | [MCPMA-012](papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md) |
| **Market Impact** | Measured post-decision market behavior under explicit horizon and direction conventions. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Pattern Effectiveness** | Empirical assessment of predictive or economic usefulness against eligible baselines and independent data. | [MCPMA-012](papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md) |
| **Decision Time** | Time at which all evidence used by a decision is available. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Entry Time** | Executable entry observation at or after decision time, under declared trading assumptions. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Outcome Maturity** | Time at which the full outcome and its required evidence are available. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Return** | Endpoint price ratio minus one under the declared price convention. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **MFE** | Maximum favorable excursion, nonnegative directional gain over the observation horizon. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **MAE (market)** | Maximum adverse excursion, nonnegative directional loss over the horizon; distinct from mean absolute error. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **MAE (structural)** | Mean absolute error of aligned residuals under declared membership and units. | [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| **Persistence** | Fraction of post-entry observations with positive directional return under the declared convention. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Benchmark-relative Return** | Return minus the compatible benchmark return; directional convention must be explicit. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Net Return** | Return after specified transaction costs and execution assumptions. | [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| **Precision / Recall** | Recognition metrics defined against an explicit reference labeling and candidate universe. | [MCPMA-012](papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md) |
| **Look-ahead Bias** | Use of evidence not available at the simulated decision time. | [EX-016](examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md) |
| **Out-of-Sample Validation** | Evaluation on independent time-separated data not used for method selection. | [EX-016](examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md) |
| **Per-Event Interference** | Potential event-conditioned difference in morphology, context, outcome or method performance. | [MCPMA-014](papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md) |
| **Conditional Branching** | Proposal of a context-specific pattern or method variant, subject to support, complexity and independent validation. | [EX-012](examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md) |
| **N / E / U** | Verified absence of specified event, known event context, and unknown context respectively; U is not N. | [SPEC-012](specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md) |
| **Association vs Causation** | Observed conditional differences do not alone establish causal market effects. | [MCPMA-014](papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md) |
## 5. Organization, reuse and control
| Term | Definition and boundary | Source |
|---|---|---|
| **CCC** | SI vocabulary for explicit purpose-qualified structural descriptors; no universal acronym expansion is imposed here. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Group-Level CCC** | Descriptor summary with certified enclosure, membership, coverage and provenance for a group. | [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| **Differential Tree** | Hierarchical organization of members and group summaries by qualified differences. | [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| **Dual Differential Trees** | Independently versioned target-pattern and candidate-occurrence trees supporting cross-tree comparison. | [EX-013](examples/EX-013-Dual-Differential-Tree-Construction-Lab.md) |
| **Mountain-Echo Search** | Calling, Echoing and Grouping with progressive localization and qualified group exclusion. | [MCPMA-016](papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md) |
| **Echo Response** | EXCLUDE, REFINE, LEAF_READY or UNRESOLVED, with evidence and coverage information. | [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| **Group-Level H Bounds** | Certified interval containing compatible H values of every covered member. | [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| **Comparison Relation** | Shared versioned target-occurrence comparison records; organizational views do not require duplicated underlying computation. | [SPEC-012](specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md) |
| **Organizational Perspectives** | Pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric views of shared results. | [MCPMA-013](papers/MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md) |
| **Historical Computation Asset** | Versioned intermediate or final result with dependencies and provenance. | [MCPMA-017](papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md) |
| **Delta-Aware Reuse** | Reuse based on the actual changed dependencies rather than indiscriminate recomputation. | [MCPMA-017](papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md) |
| **EXACT / CONDITIONAL / GUIDANCE / INVALID** | Reuse classes: compatible exact result, proof-dependent reuse, advisory-only use, or unusable result. | [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| **Control Plane** | Resolves settings, method versions, constraints, resource budgets and qualification policies. | [SPEC-014](specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md) |
| **Settings** | Typed versioned parameters governing a particular computational contract. | [SPEC-014](specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md) |
| **Resolved Contract** | Frozen effective settings and dependency references for a computation. | [SPEC-014](specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md) |
| **FIU** | Flow Intelligence Unit; encapsulates a versioned computational flow and its responsibility, inputs, outputs and evidence. | [SPEC-010](specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md) |
| **Mother–Child FIU** | Recursive composition of parent flow and specialized child flows. | [MCPMA-019](papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md) |
| **Three Planes** | Data/evidence, computational and control planes with distinct responsibilities. | [SPEC-001](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md) |
| **Computational Economics** | Comparison of total cost at equivalent qualification and coverage, including preparation and maintenance. | [MCPMA-010](papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md) |
## 6. Growing intelligence and research inheritance
| Term | Definition and boundary | Source |
|---|---|---|
| **Structural Intelligence (SI)** | Research framework emphasizing explicit structures, computational responsibilities, comparison and evolution. | [MCPMA-020](papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md) |
| **UTN** | Universal Type and Name; semantic and identifier alignment across research assets and interfaces. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **Two-Ways CCC** | Bidirectional use of structural descriptors for comparison and constraint-driven localization; research lineage concept. | [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) |
| **CDE** | Counterexample-driven evolution: use qualified failures to propose and test improved methods. | [EXT-007](extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md) |
| **DGML-IFL** | Dynamic Growing Method Learning and Iterative Localization; iterative residual-driven method research lineage. | [EXT-007](extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md) |
| **NCII** | Node CCC Intelligence Inheritance; conditional, partial or complete inheritance under evidence constraints. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **IBMT** | Imitation-Based Method Transfer; adaptation and qualification of inherited methods. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **GSTFI** | General Structure Transformer Folding and Intelligence; research lineage for structural attention and learnable interfaces. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **EFI** | Evolutionary Freedom of Intelligence; open method evolution research lineage. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **LMSI** | Language-Mediated Structural Intelligence; language-based structural representation and scaling research lineage. | [MCPMA-003](papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md) |
| **Language Scaling** | Growth of expressive and computational language capability, distinct from simply increasing vocabulary size. | [EXT-004](extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md) |
| **Method Learning** | Generation, execution and independent verification of candidate methods. | [MCPMA-018](papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md) |
| **Pattern Learning** | Discovery, qualification, organization and evolution of pattern templates. | [EXT-008](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md) |
| **Recognition Method Learning** | Learning methods for extraction and localization. | [MCPMA-018](papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md) |
| **Filtering Method Learning** | Learning complementary descriptors, bounds and filtering order. | [EXT-007](extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md) |
| **Qualification Method Learning** | Learning correspondence, scoring and qualification policies. | [MCPMA-018](papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md) |
| **Organizational Method Learning** | Learning allocation and composition of computational responsibilities. | [MCPMA-019](papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md) |
| **Second-Order Method Learning** | Learning how methods are proposed, evaluated and evolved, rather than only executing a method. | [EXT-009](extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md) |
| **Endogenous Pattern Discovery** | Generating candidate patterns from residuals, unexplained windows and other evidence under protected exploration. | [EXT-008](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md) |
| **Active Method Distillation** | Behavioral extraction of candidate methods from AI-assisted experiments; not proof of hidden internal computations. | [EXT-009](extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md) |
| **Collaborative Familiarity** | Proposed accumulated shared semantics, localization fluency, method-call fluency, mutual inspiration and method maturation. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **Interaction Intelligence** | Proposed contribution arising from collaborative interaction; not an established additive intelligence measure. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **Accumulation Intelligence** | Proposed contribution from inherited shared research assets and experience. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **HACU** | Human-AI Collaborative Unit, a proposed research unit with shared state and validation responsibilities. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **AI Messenger** | Proposed AI-assisted transfer of research context, methods, evidence and open residuals. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **Collective Learning** | Cross-unit comparison, conditional inheritance, adaptation and independent qualification of research assets. | [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) |
| **Collaborative Intelligence Scaling** | Hypothesized growth of collaborative capability through effective organization, not mere unit count. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **HACI-CL** | Growing Human-AI Collaborative Intelligence and Collective Learning; future independent research topic. | [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) |
| **PL-GMI** | Principle Learning and Growing Market Intelligence; future research window on systematic investment method learning. | [MCPMA-020](papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md) |
| **Relay Piece** | Bounded incremental research contribution with evidence, contracts, residuals and lineage. | [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md) |
| **Research High-Water Mark** | Recorded current research understanding and its evidence boundary, not a claim of final truth. | [RESEARCH-HIGH-WATER-MARKS](research/RESEARCH-HIGH-WATER-MARKS.md) |
## 7. Canonical mathematical notation
| Symbol | Meaning |
|---|---|
| $y_i, x_i$ | Price and time coordinate of member i |
| $a, F, n$ | Anchor index, frame membership and member count |
| $d_i$ | Adjacent delta |
| $D_i$ | Anchor delta |
| $H$ | Signed Half-Magnitude |
| $D_H, \tau_H$ | H distance and configured tolerance |
| $s_Y$ | Positive common geometric scale |
| $q_E,q_G,q_T$ | Event, geometry and temporal branch scores |
| $Q,\theta$ | Root score and acceptance threshold |
| $L_T,U_T,L_C,U_C$ | Certified target and candidate group interval endpoints |

$$H=y_a-\frac{1}{n}\sum_{i\in F}y_i=-\frac{1}{n}\sum_{i\in F}D_i$$

For compatible fixed aligned equal-weight frames, $D_H\leq MAE$. A fixed partition of residuals gives $D_H\leq L_{split}\leq MAE$. These are conditional mathematical bounds, not market hypotheses.

$$d_{min}=\max(0,L_T-U_C,L_C-U_T)$$

Under PC-001, exclusion requires both $d_{min}>\tau_H$ and $U_Q<\theta$, where $U_Q=1-w_G+w_G\max(0,1-d_{min}/s_Y)$. Equality is retained. Unknown or incompatible group evidence cannot justify exclusion.

Canonical synthetic target T = [100,110,103,112,106,115] and collision B = [100,112,101,112,106,115] use manually designated six-member frames, anchor included. Both H = 22/3; structural MAE = 2/3; with weights (0.2,0.6,0.2), scale 2 and branch scores (1,2/3,1), Q = 0.8, below threshold 0.85. These are not automatically extracted VIP sets or market evidence.
## 8. Semantic boundaries and governance
- Alignment qualification is not similarity qualification.
- Downgrade is not deletion; missing evidence is not evidence of absence.
- Phase 2 retention is not final structural acceptance.
- Structural match is not predictive effectiveness or trading profitability.
- A proposed method is not an independently validated or active method.
- Execution status, qualification status, search coverage and evidence status are separate dimensions.
- Shared terminology does not establish semantic equivalence across incompatible contracts.
Use the [Pattern Registry](registry/PATTERN-REGISTRY.json), [Method Registry](registry/METHOD-REGISTRY.json), [Perspective Registry](registry/PERSPECTIVE-REGISTRY.json), [Control Plane Defaults](registry/CONTROL-PLANE-DEFAULTS.json), [Canonical Example Data](registry/CANONICAL-EXAMPLE-DATA.json) and [Metric Registry](registry/METRIC-REGISTRY.json) for identifiers, versions and precise definitions. Proposed aliases must preserve original identifiers and be reviewed for semantic compatibility. Do not silently change metric units, membership, evidence availability or qualification thresholds. Record revisions and migration rules in the changelog.
Evidence categories: mathematical identity, conditional result, synthetic fixture, proposed architecture and empirical hypothesis. Consult [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md).
**Research principle:** Preserve shared language, explicit computational semantics, and the evidence boundaries required for responsible inheritance.
