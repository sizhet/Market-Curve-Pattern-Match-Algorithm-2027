# Open Residuals and Relay

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*

Version: v0.1.0 | Status: research roadmap, not implementation or empirical qualification

## 1. Purpose and evidence boundary

This document turns open research questions into addressable research assets. A residual may expose a mathematical boundary, an implementation defect, an evidence gap, a computational bottleneck, or a failed transfer. These are different diagnoses. Do not treat every residual as a reason to add a method or branch. First localize the responsible computation and establish whether the evidence is sufficient.

The canonical examples are synthetic regression fixtures. Mathematical guarantees apply only under their stated contracts. All residuals below are OPEN; priorities and ownership are proposed, not assigned commitments. A negative result is a valid relay contribution. See [claims](CLAIMS-AND-EVIDENCE.md), [hypotheses](TESTABLE-HYPOTHESES.md), [baselines](BASELINES-AND-RELATED-WORK.md), [benchmark design](BENCHMARK-DESIGN-AND-METRICS.md), and [market protocol](MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md).

## 2. Residual organization and priority

P0: correctness, coverage, reproducibility or evidence integrity required before the affected MVP can qualify. P1: comparative improvement or extension after the relevant baseline works. P2: exploratory growth or transfer. Priority is not a claim of scientific importance. Dependencies may change execution order.

Use a typed residual record: residual ID and revision, parent claim and hypothesis, affected method and perspective revisions, frozen contract digest, observed and expected behavior, evidence IDs and availability, minimal reproducer, suspected responsibility, competing explanations, proposed intervention, acceptance gate, owner (optional), status and lineage. Keep raw evidence immutable. Unknown values are not zero.

## 3. Open residual register

### OR-01 — Event vocabulary and completeness

**Priority:** P0 | **Proposed relay:** RP-001 | **Status:** OPEN

**Trace:** TH-002; CE-02, CE-03; [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md); [EX-004](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md).

**Residual:** Strict P/V/C/F search may omit a structurally acceptable window before fine matching.

**Experiment:** Compare exhaustive window enumeration with exact scan and indexed retrieval; freeze token semantics, overlap and segment boundaries.

**Qualification gate:** Identical eligible candidate sets in exact mode; report independent structural recall separately.

**Relay evidence:** A missed window with original observations, tokens, start position and index revision.

### OR-02 — Search engine economics

**Priority:** P0 | **Proposed relay:** RP-001 | **Status:** OPEN

**Trace:** TH-001, TH-002; CE-01, CE-03, CE-15; [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md); [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Residual:** Linear merge per attempted start does not imply linear global search.

**Experiment:** Measure preparation, index build, candidate starts, output cardinality and memory against BL-001 and BL-006; include repetitive streams.

**Qualification gate:** Meet TH-001 under equivalent coverage; report worst-case and amortized costs.

**Relay evidence:** Workload seed, candidate ledger and timing breakdown.

### OR-03 — Dynamic filler qualification

**Priority:** P0 | **Proposed relay:** RP-002 | **Status:** OPEN

**Trace:** TH-003; CE-04; [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md); [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

**Residual:** Greedy matching can consume a weak same-type event; excessive downgrades can erase meaningful structure.

**Experiment:** Prequalify under frozen policy, compare static filler and bounded alignment; vary prominence and filler budgets.

**Qualification gate:** Meet TH-003; protected anchors and hard boundaries never skipped.

**Relay evidence:** Original and effective event sequences, reasons and failed alignment.

### OR-04 — Missing VIP diagnosis

**Priority:** P1 | **Proposed relay:** RP-002 | **Status:** OPEN

**Trace:** TH-007, TH-018; CE-11, CE-12, CE-27; [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md); [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md).

**Residual:** Observation, recognition, perspective and structural absence are not interchangeable.

**Experiment:** Inject each missing type independently; route local evidence acquisition, re-extraction or perspective change.

**Qualification gate:** Report diagnosis confusion matrix, recovery recall and cost; unknown remains unresolved.

**Relay evidence:** Missing support interval, competing explanations and routing trace.

### OR-05 — Adaptive multi-scale event language

**Priority:** P1 | **Proposed relay:** RP-002 | **Status:** OPEN

**Trace:** TH-002, TH-003, TH-018; CE-02, CE-04, CE-25; [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md); [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md).

**Residual:** Different extraction scales need not produce nested event sets.

**Experiment:** Compare fixed and adaptive scales with identical availability cutoffs; map support relations and deduplicate hypotheses.

**Qualification gate:** Independent recall improvement without hidden candidate loss or unbounded expansion.

**Relay evidence:** Cross-perspective mapping, vocabulary version and ambiguous events.

### OR-06 — Progressive reference formation

**Priority:** P0 | **Proposed relay:** RP-003 | **Status:** OPEN

**Trace:** TH-004; CE-05, CE-06; [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md); [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md).

**Residual:** An anchor may be ambiguous or unavailable when localization begins.

**Experiment:** Compare adjacent-delta localization with raw-price and anchor-conditioned alternatives; test reanchoring and delayed confirmation.

**Qualification gate:** Exact reference transforms on compatible support; no future evidence; unresolved hypotheses retained.

**Relay evidence:** Anchor hypotheses, availability times and transform residual.

### OR-07 — Half-Magnitude exclusion

**Priority:** P0 | **Proposed relay:** RP-003 | **Status:** OPEN

**Trace:** TH-005; CE-07, CE-08, CE-09; [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md); [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Residual:** Equal H does not imply equal shape; heuristic thresholds may discard valid matches.

**Experiment:** Compare certified two-gate exclusion, shadow heuristics and exhaustive fine matching.

**Qualification gate:** Zero invalid certificates; TH-005 fine-call target evaluated separately.

**Relay evidence:** Rejected pair, H, score bound, threshold and contract digest.

### OR-08 — Complementary descriptors and ordering

**Priority:** P1 | **Proposed relay:** RP-003 | **Status:** OPEN

**Trace:** TH-006, TH-012; CE-10, CE-20; [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md); [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Residual:** Tighter bounds may cost more than the computations they avoid.

**Experiment:** Compare fixed partitions, normalization variants and conditional filter orders; use BL-002 and BL-004.

**Qualification gate:** Prove bounds for each compatible contract; measure net cost at equal quality.

**Relay evidence:** Partition, residual vector, bound tightness and marginal cost.

### OR-09 — Correspondence and scoring semantics

**Priority:** P0 | **Proposed relay:** RP-004 | **Status:** OPEN

**Trace:** TH-008; CE-13, CE-14; [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md); [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Residual:** A weighted score can hide a critical structural mismatch or missing evidence.

**Experiment:** Compare fixed L1, bounded L2, flat scoring and constrained DTW with independent labels.

**Qualification gate:** Mandatory gates preserved; incomplete score intervals sound; report precision and recall.

**Relay evidence:** Correspondence map, node residuals, coverage and veto trace.

### OR-10 — General unaligned matching

**Priority:** P1 | **Proposed relay:** RP-004 | **Status:** OPEN

**Trace:** TH-007, TH-018; CE-11, CE-12, CE-27; [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md); [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Residual:** Multiple plausible correspondences can make fixed-alignment bounds invalid.

**Experiment:** Test insertions, deletions, irregular sampling and partial alignment; compare bounded DP and exhaustive small cases.

**Qualification gate:** Never transfer L1 certificates without proof; quantify ambiguity and budget truncation.

**Relay evidence:** Alternative alignments, unexplored frontier and evidence requests.

### OR-11 — Context versus morphology

**Priority:** P1 | **Proposed relay:** RP-004 | **Status:** OPEN

**Trace:** TH-008, TH-014; CE-23, CE-25; [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md); [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md).

**Residual:** Market context may affect outcomes without changing shape.

**Experiment:** Keep morphology fixed while varying contextual evidence and compare separate versus combined scoring.

**Qualification gate:** No outcome leakage into recognition; contextual decisions independently qualified.

**Relay evidence:** Shared morphology ID, context revision and branch evidence.

### OR-12 — Multi-pattern organization

**Priority:** P0 | **Proposed relay:** RP-005 | **Status:** OPEN

**Trace:** TH-009; CE-16; [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md); [EX-010](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md).

**Residual:** Tree views can duplicate or omit pairwise results.

**Experiment:** Compare sparse canonical pair relation with independent per-pattern scans and five organizational views.

**Qualification gate:** Identical pair keys and terminal decisions; deduplicate overlaps only under explicit policy.

**Relay evidence:** Pair ledger, view mapping and duplicate/missing keys.

### OR-13 — Dual-tree Mountain-Echo certificates

**Priority:** P0 | **Proposed relay:** RP-005 | **Status:** OPEN

**Trace:** TH-010; CE-17, CE-18; [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md); [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

**Residual:** Group bounds can become unsound under mixed contracts, unknown members or stale revisions.

**Experiment:** Compare flat filtering and conventional interval trees; inject missing H and revision changes.

**Qualification gate:** Zero invalid exclusions; exact coverage ledger; TH-010 cost gate tested independently.

**Relay evidence:** Region membership, enclosure, certificate and child coverage.

### OR-14 — Incremental reuse and invalidation

**Priority:** P0 | **Proposed relay:** RP-005 | **Status:** OPEN

**Trace:** TH-011; CE-19; [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md); [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Residual:** Reusing scores after changes in membership, weights or thresholds can silently alter decisions.

**Experiment:** Replay append, correction, method and setting revisions against full recomputation.

**Qualification gate:** Equivalent results and valid provenance; TH-011 cumulative cost gate.

**Relay evidence:** Dependency graph, changed inputs, invalidated artifacts and reuse classification.

### OR-15 — Control Plane and method selection

**Priority:** P1 | **Proposed relay:** RP-005 | **Status:** OPEN

**Trace:** TH-012, TH-016; CE-20, CE-24, CE-25; [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md); [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Residual:** Adaptive ordering and settings may overfit workloads or break dependency constraints.

**Experiment:** Compare frozen policies with development-trained policies on held-out workload families.

**Qualification gate:** Quality constraints preserved; independent net cost improvement including learning overhead.

**Relay evidence:** Policy revision, training evidence, failed selection and cost trace.

### OR-16 — Point-in-time outcome measurement

**Priority:** P0 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-013; CE-21, CE-22; [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md); [EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md).

**Residual:** Retrospective extrema, revised prices or event timestamps can leak future evidence.

**Experiment:** Replay using as-of snapshots, confirmation times, executable entry and mature outcomes.

**Qualification gate:** Zero availability violations; exact impact arithmetic and explicit missing outcomes.

**Relay evidence:** Timestamp audit, data revision, execution assumptions and outcome path.

### OR-17 — Conditional market branching

**Priority:** P1 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-014, TH-019; CE-23, CE-28; [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md); [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md).

**Residual:** Observed event-associated differences may be confounded or unstable.

**Experiment:** Compare parent and conditional methods with matched controls, chronological holdout and complexity penalty.

**Qualification gate:** Meet independent statistical and economic gates; no causal claim from association.

**Relay evidence:** Context support, matched-control balance, uncertainty and failed branch.

### OR-18 — Independent market advantage

**Priority:** P0 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-019; CE-28; [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md); [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Residual:** Synthetic replay does not establish predictive or trading value.

**Experiment:** Freeze universe, costs, policies and test partition; compare BL-012 under equal opportunity and risk constraints.

**Qualification gate:** Meet TH-019 with net outcomes, uncertainty, multiple-testing control and economic relevance.

**Relay evidence:** Full trial ledger including abstentions, missing data and negative results.

### OR-19 — Endogenous pattern discovery

**Priority:** P2 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-015; CE-24; [SPEC-003](../specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md); [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Residual:** Mining residuals can produce redundant patterns and selection bias.

**Experiment:** Reserve exploration budget; compare known-pattern search with motif discovery and residual-driven proposals.

**Qualification gate:** Independent incremental coverage or utility after complexity and multiplicity controls.

**Relay evidence:** Candidate lineage, discovery data, rejected duplicates and validation split.

### OR-20 — LLM-assisted method distillation

**Priority:** P2 | **Proposed relay:** RP-005 | **Status:** OPEN

**Trace:** TH-016; CE-24, CE-25; [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md); [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Residual:** Plausible generated methods may be incorrect or expensive; behavior does not reveal hidden internals.

**Experiment:** Compare human-only, fixed-tool and LLM-assisted proposal pipelines with independent validators.

**Qualification gate:** Independent correctness and net savings after proposal, validation and maintenance costs.

**Relay evidence:** Prompt/context provenance, candidate code, counterexample and qualification record.

### OR-21 — Human-AI collective learning

**Priority:** P2 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-017; CE-26; [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md); [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Residual:** Shared familiarity can amplify common errors as well as reduce localization cost.

**Experiment:** Compare isolated and relay-enabled units on matched tasks; track evidence independence and duplication.

**Qualification gate:** Meet TH-017 without lower validation quality; preserve provenance and permissions.

**Relay evidence:** Relay package, contribution lineage, independent review and conflict record.

### OR-22 — Cross-domain transfer

**Priority:** P2 | **Proposed relay:** RP-006 | **Status:** OPEN

**Trace:** TH-018; CE-27; [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md); [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Residual:** Market-specific VIP assumptions may fail in sparse sensor or geological time series.

**Experiment:** Transfer only typed interfaces; compare domain-specific extraction and alignment with native baselines.

**Qualification gate:** Independent domain qualification; explicitly report failed inheritance and adaptation cost.

**Relay evidence:** Domain contract, missing-type distribution and transfer residual.

## 4. Six proposed Relay Pieces

The following packages are proposed future additions under `relay/`. They are not existing directories or completed implementations. Each should be independently reviewable and preserve the parent release.

### RP-001 — High-Performance Event Sequence Search Engine

Proposed directory: `relay/RP-001-High-Performance-Event-Sequence-Search-Engine/`.

Primary residuals: OR-01, OR-02.

Deliver an exact reference scan, indexed alternative, completeness ledger and workload benchmark.

### RP-002 — Adaptive VIP Extraction and Dynamic Filler Learning

Proposed directory: `relay/RP-002-Adaptive-VIP-Extraction-and-Dynamic-Filler-Learning/`.

Primary residuals: OR-03, OR-04, OR-05.

Deliver immutable event qualification records, bounded filler plugin, missing-type routing and multi-scale comparison.

### RP-003 — Alternative Framing and Geometric Filtering Methods

Proposed directory: `relay/RP-003-Alternative-Framing-and-Geometric-Filtering-Methods/`.

Primary residuals: OR-06, OR-07, OR-08.

Deliver reference transformation tests, certified bounds, shadow heuristic evaluation and cost-aware ordering.

### RP-004 — Structural Scoring Tree and Correspondence Intelligence

Proposed directory: `relay/RP-004-Structural-Scoring-Tree-and-Correspondence-Intelligence/`.

Primary residuals: OR-09, OR-10, OR-11.

Deliver alignment contracts, scoring-tree traces, partial evidence intervals and independent labels.

### RP-005 — Dual Differential Trees and Mountain-Echo Scaling

Proposed directory: `relay/RP-005-Dual-Differential-Trees-and-Mountain-Echo-Scaling/`.

Primary residuals: OR-12, OR-13, OR-14, OR-15, OR-20.

Deliver dual-tree construction, region certificates, coverage accounting and incremental revision tests.

### RP-006 — Empirical Market Validation and Growing Pattern Discovery

Proposed directory: `relay/RP-006-Empirical-Market-Validation-and-Growing-Pattern-Discovery/`.

Primary residuals: OR-16, OR-17, OR-18, OR-19, OR-21, OR-22.

Deliver point-in-time replay, frozen market policies, independent validation and protected discovery experiments.

## 5. Dependency and relay sequence

RP-001 and RP-002 establish the localization and evidence foundation. RP-003 requires explicit frame membership and qualified anchors. RP-004 provides the exhaustive reference qualification against which optional filters are tested; develop it in parallel with RP-003. RP-005 requires stable pair identities and certificate contracts from RP-001–004. RP-006 can begin data auditing early, but market claims require a frozen recognition and execution contract. Exploratory learning must not change a locked test.

A mature external method is a candidate resource, not automatically a qualified replacement. For example, the UCR Suite provides an established exact subsequence-search baseline under DTW and Euclidean distance; its guarantees do not automatically extend to MCPMA scoring trees. See Rakthanmanon et al. (2012), [DOI](https://doi.org/10.1145/2339530.2339576) and [project page](https://www.cs.ucr.edu/~eamonn/UCRsuite.html).

## 6. Relay package and lifecycle

Recommended package: README.md, a core relay paper, optional extensions, specs, examples, research evidence and figures. Include a manifest of parent revisions, changed contracts, executable reproducer, baseline configuration, measurement records, negative results, known limitations and a license/provenance note. Avoid empty directories or claiming that a proposed package exists.

Lifecycle: OPEN → LOCALIZED → PROPOSED → DEVELOPMENT_TESTED → INDEPENDENTLY_REVIEWED → RESOLVED_WITHIN_SCOPE. INCONCLUSIVE, BLOCKED and NOT_SUPPORTED are explicit alternative outcomes. Reopen on a new counterexample or changed contract. Resolution of a mathematical issue does not imply implementation or market qualification. Independent review must not simply repeat the same evidence or model-generated assertion.

## 7. Counterexample-driven growth

For the canonical target T = [100,110,103,112,106,115] and collision B = [100,112,101,112,106,115], the six-member anchor-included H is 22/3 for both. Pairwise anchor-delta MAE is 2/3. With fixed partition {0,1}, {2,3,4,5}, the weighted block-mean lower bound is 2/3. This motivates a complementary descriptor, not a claim of universal superiority. Under the fixed canonical scoring contract its upper score bound is 4/5, below 0.85. Under changed geometry weights or correspondence the certificate must be requalified.

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
def H(y): return F(y[-1]) - F(sum(y),len(y))
r = [(b-B[-1])-(t-T[-1]) for t,b in zip(T,B)]
e = F(sum(map(abs,r)),len(r))
L = F(abs(sum(r[:2]))+abs(sum(r[2:])),len(r))
assert H(T)==H(B)==F(22,3)
assert abs(H(T)-H(B)) <= L == e == F(2,3)
assert 1-F(3,5)+F(3,5)*max(0,1-L/2)==F(4,5) < F(85,100)
```

The residual-to-method loop is: detect → localize → propose alternatives → execute → independently validate → conditionally inherit. A failed proposal remains an evidence asset, not an active method.

## 8. Open research beyond the six relays

Two prospective independent research topics are preserved without adding new release assets: **Principle Learning and Growing Market Intelligence (PL-GMI)**, studying how investment principles are generated and qualified from historical cases; and **Growing Human-AI Collaborative Intelligence and Collective Learning (HACI-CL)**, studying whether collaborative familiarity and portable research assets reduce the cost of independently qualified work. Neither establishes a claim about proprietary investment systems or subjective AI consciousness.

General time-series transfer should begin with domain-specific observation contracts. Dynamic filler qualification may generalize to contextual structural nodes, but graph dependencies and calling-path obligations must be respected. The transferable object is the qualified interface and its evidence, not an unconditional rule.

## 9. Contribution and closure checklist

- Identify the residual and parent release; state whether the issue is correctness, evidence, economics or transfer.
- Supply the smallest reproducible example and frozen comparison contract.
- Preserve unknown and unvisited cases in the ledger.
- Report both successful and failed trials, including costs and uncertainty.
- Link method, perspective, settings, metric and fixture revisions using the six registries.
- State precisely what has been resolved and what remains open.
- Request independent review before promotion; do not overwrite the parent release.

Registry references: [METHOD-REGISTRY.json](../registry/METHOD-REGISTRY.json), [METRIC-REGISTRY.json](../registry/METRIC-REGISTRY.json), [PATTERN-REGISTRY.json](../registry/PATTERN-REGISTRY.json), [PERSPECTIVE-REGISTRY.json](../registry/PERSPECTIVE-REGISTRY.json), [Control Plane](../registry/CONTROL-PLANE-DEFAULTS.json), [Canonical Data](../registry/CANONICAL-EXAMPLE-DATA.json).

**Guiding principle:** Preserve residuals as addressable research resources; inherit only qualified intelligence; let independent evidence determine the next generation of methods.
