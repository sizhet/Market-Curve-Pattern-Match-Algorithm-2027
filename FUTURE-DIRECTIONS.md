# Future Directions — MCPMA-2027

**Market Curve Pattern Matching Algorithm 2027**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*

**Version:** v0.1.0 | **Status:** Proposed research agenda | **Date:** 2026-12-15

## 1. From a bounded algorithm to a growing research system

MCPMA-2027 starts with a practical question: given a target market curve pattern, how can we locate its occurrences, qualify their structural similarity, and investigate their subsequent market impact? Its proposed answer separates symbolic localization, anchor-dependent geometric filtering, and structural fine matching. This separation is not merely a pipeline optimization. It provides a setting in which computational responsibilities, reference systems, methods, and evidence can evolve independently while retaining explicit interfaces.

The next research objective is to turn this architecture into a reproducible implementation, then investigate whether its organization yields measurable computational and methodological advantages. The long-term objective is a system that learns not only market patterns but also how to generate, select, validate, organize and inherit methods for studying them.

These objectives are distinct. A mathematical identity is not a runtime benchmark; a synthetic regression fixture is not market evidence; a successful structural matcher is not a profitable trading strategy; a proposed learning architecture is not demonstrated autonomous intelligence. The roadmap below does not change the qualification gates in [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), or [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md).

## 2. Research horizons and dependencies

Horizons are dependency-based, not promised calendar dates. Priorities are proposed and may be revised with evidence.

| Horizon | Main objective | Exit evidence |
|---|---|---|
| Near term | MVP-0 through MVP-3: correctness and reproducible core cascade | Executable reference, candidate ledger, verified exclusion certificates, comparative measurements |
| Medium term | MVP-4 and MVP-5: market validation, multi-pattern organization, reuse and controlled learning | Independent market tests, complete pair coverage accounting, dependency-aware reuse, validated method revisions |
| Long term | General structural matching, principle learning and collective learning | Cross-domain experiments, independently qualified transfers and controlled collaboration studies |

Track A measures mathematical and implementation correctness; Track B measures computational economics; Track C measures empirical market behavior; Track D measures growing intelligence. Work on these tracks can overlap, but success on one cannot substitute for evidence on another. Market data auditing can start immediately; scaling research need not wait for evidence of market profitability.

## 3. Near-term directions: establish the computational foundation

### FD-01 — Reproducible reference and evidence model

Build a small exhaustive aligned matcher before optimizing. Load the six registries, reproduce the sixteen canonical fixtures, and distinguish raw observations, extracted VIPs, effective search words, and explicitly designated frame members. Preserve availability timestamps, original evidence, method revisions and resolved Control Plane digests. Exercise equality boundaries, invalid inputs, unknown evidence and deterministic replay.

**Deliverable:** executable reference, fixture runner and immutable candidate ledger. **Gate:** all applicable Track A contracts pass; any certified false exclusion blocks qualification. This reference is the oracle for later optimization, not a claim of universal market ground truth.

### FD-02 — High-performance Event Language search

Develop P/V/C/F extraction, typed point and interval events, exact and bounded near-aligned search, and index strategies. Compare exhaustive enumeration, merge scanning, compatible n-gram retrieval and appropriate multi-pattern methods. Keep raw and effective event sequences separately addressable. Measure preparation, index build, candidate starts, memory, output cardinality and recall relative to an explicitly defined universe. Linear work per attempted merge is not a proof of linear global search.

**Deliverable:** RP-001 candidate search engine. **Trace:** OR-01/02, TH-001/002. **Gate:** exact-mode candidate equivalence and independent structural recall reporting.

### FD-03 — Dynamic filler and adaptive VIP extraction

Keep the merge engine stable while allowing a versioned qualification plugin to determine whether a node is retained, downgraded to filler, or unresolved. Compare static filler, deterministic prequalification and bounded alternative alignments. Protect anchors and segment boundaries; enforce filler count, span and variation budgets. Recompute adjacent deltas between retained events without deleting original evidence. Test same-type greedy ambiguity, weak VIP pairs and missing quality evidence.

Extend this work to multiple extraction perspectives, including prominence, sampling scale, volatility and cliff criteria. A perspective change must generate a new qualification record rather than silently rewrite history. Search-stage filler decisions must not automatically dictate frame or fine-matching membership.

**Deliverable:** RP-002 qualification plugin and counterexample suite. **Trace:** OR-03/04/05, TH-003/007. **Gate:** compare recall, candidate expansion, cost and protected-node violations against fixed policies.

### FD-04 — Progressive reference formation

Investigate the engineering benefit of separating local adjacent differences from anchor-relative differences. For ordered members, adjacent deltas can be precomputed; the candidate anchor is established during localization and qualified before anchor-dependent framing. The representations are mathematically convertible, but their reference availability and computational responsibilities differ.

Compare direct anchor-conditioned search, reference-decoupled search, and normalized subsequence baselines under identical output contracts. Test anchor ambiguity, endpoint confirmation, nonuniform sampling, price transformations and changes in frame membership. Avoid claiming that all alternative architectures suffer circular dependencies.

**Deliverable:** reference transformation module and comparative experiment. **Trace:** OR-06, TH-004. See [EXT-006](extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md).

### FD-05 — Half-Magnitude and complementary filtering

For a declared frame F of n members, define H = y_a − sum(y_i)/n. The anchor and membership convention must be explicit. Translation leaves H unchanged; positive scaling multiplies H by the scale factor. Equal H does not establish shape equality.

Under fixed compatible alignment and equal weights, the absolute difference of H is bounded by the mean absolute error of anchor-relative member values. With the canonical geometry score, a certified upper bound on the root score can therefore support safe exclusion. The canonical two-gate rule requires both distance greater than the frame tolerance and score upper bound strictly below the final threshold. Equality is retained. Without the necessary contract, a proposed rejection is heuristic, not a certificate.

Explore split-frame means, upper/lower magnitude, dispersion, slopes, duration, and volatility-adjusted frames. Compare incremental cost against additional safe exclusions. Use shadow-mode evaluation for heuristic filters and report false rejection against the exhaustive reference. Missing membership or anchor evidence may require interval bounds or an unresolved decision.

**Deliverable:** RP-003 descriptor library and certified/heuristic filter comparison. **Trace:** OR-07/08, TH-005/006/012. See [EXT-005](extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md).

### FD-06 — Correspondence and structural scoring trees

Separate correspondence formation, local comparison, aggregation and final qualification. Start with L1 fixed correspondence; extend to L2 bounded insertions, deletions and granularity changes. L3 general partial correspondence remains exploratory. Alignment level is not a similarity score band.

Use transparent event, geometric and temporal nodes for the initial scoring tree. Keep market context distinguishable from morphology. Investigate vetoes, conditional aggregation, uncertainty intervals and learned weights only after the reference is stable. Report local residuals, coverage, correspondence maps and method versions. Compare with edit distance, DTW and other applicable baselines without assuming their inferiority.

**Deliverable:** RP-004 matcher and residual ledger. **Trace:** OR-09/10/11, TH-007/008. **Gate:** independent labeled or synthetic ground-truth tests, calibrated qualification where applicable, and explicit unresolved evidence.

## 4. Medium-term directions: organize and validate market intelligence

### FD-07 — Independent market impact and effectiveness

Construct point-in-time market datasets with corporate-action handling, universe membership, liquidity constraints, trading calendars and evidence availability. Distinguish occurrence time, confirmation time, decision time, executable entry and outcome maturity. Measure endpoint return, favorable/adverse excursions, persistence, benchmark-relative impact and net outcomes under stated cost assumptions.

Freeze pattern definitions, thresholds, horizons and baselines before confirmatory testing. Use chronological development, validation and untouched test partitions, with appropriate purging, embargo and dependence-aware uncertainty estimates. Report opportunity-level and trade-level results, abstention coverage, multiplicity and sensitivity to costs. Do not optimize on the test partition or treat unavailable outcomes as zero.

**Deliverable:** reproducible historical replay and independent market evaluation. **Trace:** OR-16/18, TH-013/019. **Gate:** the prespecified [market protocol](research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md); negative and inconclusive results remain publishable.

### FD-08 — Per-event interference and conditional branching

Distinguish morphological, contextual, outcome and method interference. Similar morphology can coexist with different context or outcome distributions. Preserve a shared parent pattern where justified, then test conditional branches for specified events, regimes or market conditions. Unknown context is not verified absence of an event.

Use matched controls, support requirements, complexity penalties and independent validation to compare parent and child methods. A branch discovered in development must earn its own qualification; association does not establish causation. Record failed branches and merge or retire those that do not generalize.

**Deliverable:** conditional pattern tree and branch qualification records. **Trace:** OR-11/17, TH-014. See [EX-012](examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md).

### FD-09 — Multi-pattern and multi-curve organization

Represent pairwise target–occurrence results as a shared sparse relation. Expose pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric views without duplicating evidence. Encapsulate the three-stage pipeline in composable FIUs and investigate recursive scheduling, shared preparation and reusable intermediate results.

**Deliverable:** multi-pattern orchestration and consistent view projections. **Trace:** OR-12, TH-009. **Gate:** equivalence with independent pair runs under the same contracts; report resource savings rather than assuming them.

### FD-10 — Dual differential trees and Mountain-Echo search

Build independent target and occurrence trees with versioned membership, compatible group CCC summaries and explicit unresolved frontiers. For signed H intervals [L_T,U_T] and [L_C,U_C], the minimum possible distance is max(0,L_T−U_C,L_C−U_T). Use this lower bound in a valid score-bound certificate, not as a substitute for fine matching.

Implement Calling, Echoing and Grouping with EXCLUDE, REFINE, LEAF_READY and UNRESOLVED responses. Ensure child regions partition parent pair regions without omission or double counting. Unknown or incompatible summaries cannot certify exclusion. Measure visited regions, excluded pairs, leaf computations, memory, maintenance cost and worst-case behavior. Tree topology alone provides no guaranteed speedup.

**Deliverable:** RP-005 dual-tree search prototype and coverage ledger. **Trace:** OR-13, TH-010. **Gate:** zero certified false exclusions and complete accounting of the declared pair universe.

### FD-11 — Historical computation reuse and incremental search

Preserve reusable event extraction, frame summaries, correspondence, scores and outcome evidence with dependency fingerprints. Classify reuse as EXACT, CONDITIONAL, GUIDANCE or INVALID. Requalify conditional inheritance; guidance may prioritize work but cannot silently substitute for evidence. Handle appends that change previously unconfirmed VIPs, corrections, revised corporate actions, policy changes and tree regrouping.

Compare cold recomputation and incremental execution, including invalidation and maintenance costs. Test equality of results against full recomputation and track the remaining unresolved frontier. Do not extrapolate synthetic reuse ratios to real workloads.

**Deliverable:** dependency-aware cache and revision ledger. **Trace:** OR-14, TH-011. See [EX-015](examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

### FD-12 — Growing pattern and method intelligence

Move from fixed settings to controlled experiments over five learning objects: patterns, recognition methods, filtering methods, qualification methods and organizational methods. Begin with human-authored proposals, then introduce counterexample-driven generation and LLM-assisted proposals. Keep proposal generation, execution and independent verification separate.

Learn filter order, descriptor choice, perspective selection, correspondence policy and resource allocation under equal budgets. Optimize against declared multi-objective criteria including correctness, coverage, cost and complexity. Record lineage, counterexamples, rejected proposals and rollback paths. A method that improves a development fixture is not automatically active or independently validated.

**Deliverable:** versioned method-learning loop and promotion records. **Trace:** OR-15/19/20, TH-012/015/016. See [EXT-007](extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md) and [EXT-008](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md).

## 5. Long-term directions: general structural intelligence

### FD-13 — General unaligned time-series intelligence

Transfer the architecture from aligned market curves to sensor, geological, industrial and other time series. Explicitly diagnose observation missing, recognition missing, perspective missing and structural missing. Route residuals to evidence recovery, local re-extraction, perspective switching or unaligned matching. Unknown causes may require parallel hypotheses. Missing evidence is not evidence of absence.

Evaluate how much of the stable search engine and qualification interface transfers without domain-specific rewrites. General unaligned matching is not solved by dynamic filler alone; genuinely unobserved critical events may remain unresolved. Test transfer with domain-specific ground truth and independent validation.

**Trace:** OR-04/10/22, TH-007/018. See [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md) and [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

### FD-14 — Contextual structural nodes and responsibility learning

Generalize `isFiller` toward `isSkippable(node, controlPlane)` with structure-specific semantics. Candidate domains include calling paths, trajectory channels, graphs and generic containers. Skipping a node must preserve required dependencies, safety constraints and the meaning of the requested computation. A text stop word and a required action in a workflow are not interchangeable.

Investigate Progressive Reference Formation as a broader pattern: upstream computations establish the references, constraints or correspondences required by downstream computations. Learn which responsibilities should be separated, shared, reordered or recombined. Compare against monolithic and fixed-pipeline baselines under identical tasks and budgets.

**Trace:** OR-06/15/22, TH-004/012/018. See [EXT-003](extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md).

## 6. Strategic research opening: PL-GMI

**Proposed title:** Principle Learning and Growing Market Intelligence (PL-GMI): From Ray Dalio's Systematic Investment Research to AI-Native Method Learning.

The public works *Principles: Life and Work* and *Principles for Navigating Big Debt Crises* provide conceptual starting points for studying how historical comparisons, conditional distinctions, explicit principles and systematic methods can be organized. This is a proposed study of public research, not a description of Bridgewater's internal systems or a claim that its methods are equivalent to SI. Existing quantitative investment research already includes extensive computational methods.

A future project should distinguish five levels: curve geometry; event structure; economic context; explanatory mechanisms; and principles or methods. MCPMA-2027 primarily addresses the first level, with interfaces to the next two. Higher levels require additional evidence, economic reasoning, alternative explanations and appropriate causal designs.

A candidate experiment would encode a small set of publicly documented principles with provenance, extract their stated conditions, construct competing method proposals, and compare them on frozen historical cases. Reserve genuinely independent cases for verification. Evaluate both the quality of the resulting method and the quality of the method-generation process. Do not infer a causal mechanism from shape similarity or claim to recover a private research process.

The strategic transition is from computational investment experience, to computational investment methods, to computational learning of investment methods themselves. This is an independent research opening, not a required MCPMA-2027 deliverable. Public-source verification and a dedicated related-work review are prerequisites.

## 7. Strategic research opening: HACI-CL

**Proposed title:** Growing Human-AI Collaborative Intelligence and Collective Learning (HACI-CL).

Long-term collaboration may develop shared semantic space, lower mutual localization cost, fluent method invocation, mutual inspiration and maturation of collaborative methods. These five dimensions of Collaborative Familiarity motivate measurable hypotheses, not a claim of subjective consciousness or a proven scaling law.

A conceptual decomposition distinguishes human contributions, AI contributions, interaction contributions and accumulated research assets. These terms are not assumed additive or statistically identifiable. Experiments should operationalize them through controlled comparisons: fresh versus context-rich collaboration, shared versus isolated research assets, and structured versus unstructured relay. Match model capability, task difficulty, time and proposal budgets; measure correctness, rework, transfer success, novelty of useful proposals and error propagation.

A Human-AI Collaborative Unit (HACU) may expose versioned research assets through UTN-aligned semantics, FIU interfaces, conditional inheritance and open Relay Pieces. An AI Messenger may help restore research context, high-water marks and residuals, but must distinguish documented evidence from reconstructed interpretation. Multiple units do not automatically form collective intelligence. Independent verification, provenance, permissions, attribution, conflict resolution and deduplication are essential.

The proposed research question is whether effective structural organization can turn collaboration scale into qualified collective learning. Negative transfer, shared-model correlated errors and overfamiliarity are important counterexamples. See [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) and [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md).

## 8. Research relay and dependency map

| Proposed Relay Piece | Directions | First bounded contribution |
|---|---|---|
| RP-001 — High-Performance Event Sequence Search Engine | FD-01/02 | Exhaustive versus indexed candidate equivalence |
| RP-002 — Adaptive VIP Extraction and Dynamic Filler Learning | FD-03/13 | Protected-anchor and weak-event counterexamples |
| RP-003 — Alternative Framing and Geometric Filtering Methods | FD-04/05 | Certified split-frame bound experiment |
| RP-004 — Structural Scoring Tree and Correspondence Intelligence | FD-06/14 | Fixed-alignment oracle and bounded edit cases |
| RP-005 — Dual Differential Trees and Mountain-Echo Scaling | FD-09/10/11 | Complete pair ledger and incremental invalidation |
| RP-006 — Empirical Market Validation and Growing Pattern Discovery | FD-07/08/12 | Frozen chronological replay and independent branch test |

These are proposed relay packages, not existing implementations or assigned commitments. See [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) for the authoritative 22-residual register. FD identifiers are local navigation labels and do not replace OR, TH or CE identifiers.

## 9. Research governance and evidence promotion

Every contribution should identify the frozen contract, baseline, hypothesis, data availability, method version, executable reproducer, measured result and residual frontier. Record negative and inconclusive outcomes. Keep canonical fixtures separate from independent evidence. Promote methods only through the lifecycle defined in the specifications and registry; human authorization and rollback remain necessary for the proposed MVP.

Before release, reconcile the figures with mathematical and algorithmic contracts, resolve blocking P0 issues, verify links and metadata, and distinguish research documentation from implementation status. Future releases should record changes in the changelog rather than silently overwrite earlier claims. New research should enter through extensions or modular Relay Pieces without renumbering existing assets.

Primary companions: [Benchmark Design](research/BENCHMARK-DESIGN-AND-METRICS.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), [Research High-Water Marks](research/RESEARCH-HIGH-WATER-MARKS.md), [Method Registry](registry/METHOD-REGISTRY.json), [Metric Registry](registry/METRIC-REGISTRY.json), [Figure Index](FIGURE-INDEX.md), and [Authors' Reflection](AUTHORS-REFLECTION.md).

## 10. Closing perspective

The immediate priority is a small, correct and reproducible computational system. Its next responsibility is to earn comparative evidence. Its longer-term opportunity is to make the methods of computation themselves addressable, learnable, inheritable and evolvable.

> Preserve the simplicity of each qualified computation while growing the intelligence of their organization, cooperation and evolution.

The value of this agenda will be determined by reproducible results and responsible research inheritance, not by the number of proposed directions.
