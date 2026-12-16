# Claims and Evidence — MCPMA-2027

**Version:** v0.1.0  
**Status:** Research evidence ledger; not an empirical market validation report  
**Scope:** Market Curve Pattern Matching Algorithm 2027

## 1. Purpose and evidence taxonomy

This ledger separates what follows mathematically from what is proposed, illustrated, or awaiting empirical qualification. Claim IDs are stable within this release; revisions must preserve earlier evidence and record changed assumptions.

| Code | Evidence category | Meaning |
|---|---|---|
| M | Mathematical identity | Derivable under stated definitions |
| G | Conditional guarantee | Valid only under an explicit computational contract |
| S | Synthetic fixture | Reproducible behavior on authored data, not market evidence |
| A | Architectural proposal | Specified design; implementation and benefit not established |
| H | Empirical hypothesis | Requires independent testing |

Categories are not a linear maturity ranking. A theorem can be valid while its implementation is untested. A passing fixture cannot establish external validity. Evidence copied across documents is not independent evidence.

## 2. Claim index

| ID | Category | Claim |
|---|---|---|
| CE-01 | A | Three-phase responsibility sharing |
| CE-02 | A | Event Language |
| CE-03 | G | Deterministic merge |
| CE-04 | A | Dynamic filler qualification |
| CE-05 | M | Reference conversion |
| CE-06 | A | Progressive reference formation |
| CE-07 | M | Signed Half-Magnitude |
| CE-08 | G | Safe score bound |
| CE-09 | S | Descriptor collision |
| CE-10 | G | Complementary split-frame bounds |
| CE-11 | G | Missing evidence bounds |
| CE-12 | A | Typed residual routing |
| CE-13 | G | Partial scoring interval |
| CE-14 | S | End-to-end fixture |
| CE-15 | M | Conditional recall propagation |
| CE-16 | A | Multi-pattern organization |
| CE-17 | G | Group-level exclusion |
| CE-18 | H | Mountain-Echo economics |
| CE-19 | A | Dependency-aware reuse |
| CE-20 | M | Filter ordering |
| CE-21 | A | Market evaluation separation |
| CE-22 | S | Conditional market replay |
| CE-23 | H | Conditional branching |
| CE-24 | H | Growing pattern and method intelligence |
| CE-25 | A | Perspective and FIU organization |
| CE-26 | H | Collaborative intelligence scaling |
| CE-27 | H | General time-series transfer |
| CE-28 | H | Empirical market advantage |

## 3. Detailed claims, evidence and qualification gates

### CE-01 — Three-phase responsibility sharing

**Category:** A

**Claim:** Symbolic localization, anchor-based geometric filtering and structural fine matching can be separated into specialized interfaces, followed by independent market evaluation.

**Research basis:** [MCPMA-001](../papers/MCPMA-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.md), [MCPMA-004](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md), [MCPMA-010](../papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Boundary:** An architecture proposal, not proof of superiority; upstream recall losses propagate.

**Qualification gate:** Compare against exhaustive matching at equal coverage and quality, including preprocessing and maintenance.

### CE-02 — Event Language

**Category:** A

**Claim:** P/V/C/F tokens provide a compact localization view while rich Event CCC preserves numerical evidence and provenance.

**Research basis:** [MCPMA-003](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md), [MCPMA-005](../papers/MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md), [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md), [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md).

**Boundary:** Token equality does not establish geometric equality; cliffs are intervals and endpoints need confirmation.

**Qualification gate:** Measure recall, candidate expansion and indexing cost across extraction settings.

### CE-03 — Deterministic merge

**Category:** G

**Claim:** A fixed prequalified sequence can be scanned for one candidate in O(m+s) steps, with m matched target members and s skipped members, assuming constant-cost access and qualification.

**Research basis:** [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [EX-004](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

**Boundary:** Not a global search bound; multiple starts, preparation, alternative alignments and output add cost.

**Qualification gate:** Count operations under increasing candidate count and filler budgets; compare exhaustive eligible starts.

### CE-04 — Dynamic filler qualification

**Category:** A

**Claim:** A stable merge engine can accept a versioned qualification plugin that downgrades weak VIPs without deleting original evidence.

**Research basis:** [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [EXT-003](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

**Boundary:** Protected anchors, hard boundaries and joint skip budgets constrain the projection; no automatic transfer to framing.

**Qualification gate:** Compare strict and dynamic policies on weak insertion and meaningful-event counterexamples.

### CE-05 — Reference conversion

**Category:** M

**Claim:** For d_i=y_i-y_(i-1), D_i=y_i-y_a, D_i=-sum(d_k, k=i+1..a) when i<a. Reanchoring gives D_i^b=D_i^a-D_b^a.

**Research basis:** [MCPMA-004](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md), [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md), [EXT-006](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md).

**Boundary:** Same observed coordinates and compatible units; gaps and changed normalization require qualification.

**Qualification gate:** Check telescoping, translation and reanchoring with exact arithmetic.

### CE-06 — Progressive reference formation

**Category:** A

**Claim:** Localization can establish an anchor hypothesis that downstream framing independently qualifies.

**Research basis:** [MCPMA-007](../papers/MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md), [SPEC-007](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md), [EXT-006](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md).

**Boundary:** Anchor availability is task-dependent; retrospective anchors cannot authorize earlier decisions.

**Qualification gate:** Compare deferred and eager framing at equal candidate coverage; audit availability.

### CE-07 — Signed Half-Magnitude

**Category:** M

**Claim:** H=y_a-mean(y_i)=-mean(D_i). Under y'=ay+b, H'=aH for fixed membership and weights.

**Research basis:** [MCPMA-008](../papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md), [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [EX-006](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md).

**Boundary:** Translation invariant, not generally scale invariant; signed descriptor, not absolute amplitude.

**Qualification gate:** Verify anchor inclusion and exclusion, translation, scale and membership changes.

### CE-08 — Safe score bound

**Category:** G

**Claim:** With fixed aligned equal-weight members, h=|H_T-H_C|<=e=mean(|D_T-D_C|). For qG=max(0,1-e/sY), Q<=1-wG+wG max(0,1-h/sY).

**Research basis:** [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Boundary:** Positive common sY, nonnegative normalized weights, other scores <=1, same membership and correspondence. Reject only when upper bound is strictly below threshold. Original H two-gate policy additionally requires h>tau.

**Qualification gate:** Exhaustive reference comparison, threshold equality, changed weights and incompatible correspondence.

### CE-09 — Descriptor collision

**Category:** S

**Claim:** T=[100,110,103,112,106,115] and B=[100,112,101,112,106,115] have H=22/3 and PVPV, yet aligned MAE=2/3 and Q=4/5 under PC-001.

**Research basis:** [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md), [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Boundary:** Synthetic counterexample; H equality is not sufficient for structural equivalence.

**Qualification gate:** Recompute with exact fractions; retain B through H filtering and reject at Q threshold 0.85.

### CE-10 — Complementary split-frame bounds

**Category:** G

**Claim:** For a fixed partition of aligned residuals, L=sum over blocks of (block size/n)*abs(block mean). Then h<=L<=e; refinement cannot decrease L.

**Research basis:** [EXT-005](../extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md), [EXT-009](../extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Boundary:** Same fixed alignment and weights; not valid after arbitrary rematching. Complementary filter needs its own qualification.

**Qualification gate:** Check all partitions and residual signs; compare bound against exhaustive MAE.

### CE-11 — Missing evidence bounds

**Category:** G

**Claim:** If one non-anchor member y_k is removed from an n-member frame, H_new-H=(y_k-mean(y))/(n-1). For interval H values, minimum separation is max(0,L_T-U_C,L_C-U_T).

**Research basis:** [EXT-001](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md), [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md), [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md).

**Boundary:** Fixed anchor, n>1, compatible intervals and membership. Unknown is not zero; absence is not established by missing evidence.

**Qualification gate:** Test missing extremes, small frames, unknown anchors and interval boundary equality.

### CE-12 — Typed residual routing

**Category:** A

**Claim:** Observation, recognition, perspective and structural missingness are distinct explanatory hypotheses; local upstream calls can seek additional evidence.

**Research basis:** [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

**Boundary:** Causes may coexist; bounded calls and new evidence revisions required.

**Qualification gate:** Compare diagnosis accuracy, recall and total cost with unconditional general alignment.

### CE-13 — Partial scoring interval

**Category:** G

**Claim:** For known weighted score sum L and known weight c, Q lies in [L,L+1-c] when all node scores are in [0,1].

**Research basis:** [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Boundary:** Fixed weights and no unresolved mandatory veto; do not renormalize away missing evidence.

**Qualification gate:** Enumerate missing node scores and test acceptance/rejection boundaries.

### CE-14 — End-to-end fixture

**Category:** S

**Claim:** Six predeclared windows yield 5 localized, 4 forwarded to fine matching and 3 accepted (I,A,E) under PC-001.

**Research basis:** [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Boundary:** Not a measured market recall or throughput result; fixed synthetic universe.

**Qualification gate:** Reproduce each stage ledger and compare with reference fine matching.

### CE-15 — Conditional recall propagation

**Category:** M

**Claim:** End-to-end recall is r1*r2*r3 when each r is conditional on surviving reference positives from the previous stage.

**Research basis:** [MCPMA-010](../papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

**Boundary:** Same reference universe, nested survival sets, nonzero denominators; no independence assumption.

**Qualification gate:** Verify counts and explicitly report undefined conditional rates.

### CE-16 — Multi-pattern organization

**Category:** A

**Claim:** A sparse pair relation supports pattern-, curve-, occurrence-, event- and method-centric views without duplicating underlying pair evidence.

**Research basis:** [MCPMA-013](../papers/MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md), [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), [EX-010](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md).

**Boundary:** Views do not establish independent evidence; pair identity includes versions and contract.

**Qualification gate:** Compare deduplicated views and incremental results with exhaustive pair evaluation.

### CE-17 — Group-level exclusion

**Category:** G

**Claim:** For enclosing H intervals, their minimum separation lower-bounds every member-pair H distance; a compatible score upper bound may certify a whole region.

**Research basis:** [MCPMA-015](../papers/MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md), [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md), [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EX-013](../examples/EX-013-Dual-Differential-Tree-Construction-Lab.md), [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

**Boundary:** Complete enclosure, compatible contracts, outward rounding, strict threshold; unknown members cannot be silently excluded.

**Qualification gate:** Check every certified pair against exhaustive evaluation and invalidate stale certificates.

### CE-18 — Mountain-Echo economics

**Category:** H

**Claim:** Calling, Echoing and Grouping over dual differential trees may reduce repeated pair computation.

**Research basis:** [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md), [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

**Boundary:** Worst case remains exhaustive; tree construction, updates, communication and unresolved frontier count.

**Qualification gate:** Benchmark against brute force and flat indexed filtering at equal coverage.

### CE-19 — Dependency-aware reuse

**Category:** A

**Claim:** Immutable evidence and versioned dependency records permit selective requalification after observation, method or settings changes.

**Research basis:** [MCPMA-017](../papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Boundary:** Reuse requires exact or proven conditional compatibility; topology alone is insufficient.

**Qualification gate:** Compare incremental results with clean rebuilds after append, correction and weight changes.

### CE-20 — Filter ordering

**Category:** M

**Claim:** For two compatible commutative filters with fixed costs cA,cB and survival fractions rA,rB on the same input, A first costs cA+rA*cB; A first is no worse iff cA*(1-rB)<=cB*(1-rA).

**Research basis:** [EXT-007](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

**Boundary:** No order-dependent semantics or costs; general conditional pipelines require separate estimation.

**Qualification gate:** Compare both orders with measured conditional costs and identical output sets.

### CE-21 — Market evaluation separation

**Category:** A

**Claim:** Recognition, impact measurement and effectiveness validation are distinct responsibilities.

**Research basis:** [MCPMA-011](../papers/MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md), [MCPMA-012](../papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md), [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md).

**Boundary:** Shape score is not probability of profit. Decision evidence must be available by decision time.

**Qualification gate:** Audit timestamps, execution assumptions, costs, matched controls and untouched test partitions.

### CE-22 — Conditional market replay

**Category:** S

**Claim:** Authored replay fixture gives test net return per eligible opportunity -0.04% for M0 and +0.12% for M1.

**Research basis:** [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Boundary:** Synthetic protocol demonstration, not independent market evidence; abstention is zero only under the declared opportunity metric.

**Qualification gate:** Recompute eligibility, purging, embargo, costs and denominators.

### CE-23 — Conditional branching

**Category:** H

**Claim:** Event-conditioned pattern or method branches may improve independent effectiveness relative to a parent.

**Research basis:** [MCPMA-014](../papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md), [EXT-008](../extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md), [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md).

**Boundary:** Association is not causality; support, complexity, multiplicity and regime stability matter.

**Qualification gate:** Freeze branches on development data, compare on later untouched data with matched controls.

### CE-24 — Growing pattern and method intelligence

**Category:** H

**Claim:** Residuals, counterexamples and historical computations may support endogenous pattern discovery and method generation.

**Research basis:** [MCPMA-018](../papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md), [EXT-008](../extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md), [EXT-009](../extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md).

**Boundary:** Discovery is not qualification; protect exploration budget and independent test data.

**Qualification gate:** Measure independently qualified proposal yield and net cost against fixed-method baseline.

### CE-25 — Perspective and FIU organization

**Category:** A

**Claim:** Versioned perspectives, stable interfaces and frozen control settings organize specialized computation and conditional inheritance.

**Research basis:** [MCPMA-019](../papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [EXT-004](../extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md), [EXT-006](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md).

**Boundary:** Shared support does not imply equivalence; no automatic promotion or cross-perspective certificate transfer.

**Qualification gate:** Test compatibility, dependency invalidation and bounded alternative selection.

### CE-26 — Collaborative intelligence scaling

**Category:** H

**Claim:** Structured human-AI relay packages and conditional inheritance may reduce duplicated research while improving qualified coverage.

**Research basis:** [EXT-010](../extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md), [MCPMA-020](../papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md).

**Boundary:** Agreement, familiarity and duplicated evidence are not independent validation; no consciousness claim.

**Qualification gate:** Compare isolated and organized teams at matched quality, including adaptation, review and governance costs.

### CE-27 — General time-series transfer

**Category:** H

**Claim:** Aligned and near-aligned market matching may provide a starting point for general unaligned time-series intelligence.

**Research basis:** [EXT-001](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md), [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md), [EXT-003](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md).

**Boundary:** Market VIP completeness is an empirical assumption; L3 is future research, not implemented capability.

**Qualification gate:** Test gaps, occlusion, sampling differences and genuinely absent structures across domains.

### CE-28 — Empirical market advantage

**Category:** H

**Claim:** The proposed system may improve quality-constrained search economics and discover useful market patterns.

**Research basis:** [MCPMA-020](../papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md), [MCPMA-012](../papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md), [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Boundary:** No real-market performance, novelty, profitability or causal advantage established by these fixtures.

**Qualification gate:** Compare prespecified baselines on point-in-time data with costs, uncertainty, multiplicity and independent replay.

## 4. Mathematical and fixture cross-checks

The following exact-arithmetic checks accompany this ledger. They are deliberately small and do not execute the complete search engine.

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
H = lambda y: F(y[-1])-F(sum(y),len(y))
D = lambda y: [v-y[-1] for v in y]
r = [b-a for a,b in zip(D(T),D(B))]
e = F(sum(map(abs,r)),len(r))
L = F(abs(sum(r[:2]))+abs(sum(r[2:])),len(r))
assert H(T)==H(B)==F(22,3)
assert H([v+20 for v in T])==H(T)
assert H([2*v for v in T])==2*H(T)
assert abs(H(T)-H(B)) <= L == e == F(2,3)
Q = 1-F(3,5)*e/2
assert Q==F(4,5) < F(85,100)
assert 1-F(2,5)*e/2==F(13,15)
assert H(T[1:])-H(T)==-F(23,15)
assert F(99,100)*F(98,100)*F(97,100)==F(470547,500000)
```

The score calculation assumes event and temporal scores equal one. The changed geometry weight illustrates why old exclusion certificates cannot automatically survive a contract revision.

## 5. Evidence inventory and provenance

The six registry files provide machine-readable definitions and selected fixtures, not six independent sources of empirical support.

- [Pattern registry](../registry/PATTERN-REGISTRY.json): proposed objects and contracts.
- [Method registry](../registry/METHOD-REGISTRY.json): method identities and dependencies.
- [Perspective registry](../registry/PERSPECTIVE-REGISTRY.json): views and variants.
- [Control plane](../registry/CONTROL-PLANE-DEFAULTS.json): default settings and constraints.
- [Canonical examples](../registry/CANONICAL-EXAMPLE-DATA.json): authored regression fixtures.
- [Metric registry](../registry/METRIC-REGISTRY.json): measurement definitions.

For every future evidence record retain claim ID/revision, evidence ID, source and license, dataset revision, availability cutoff, method and perspective revisions, resolved contract digest, implementation digest, test partition, eligible and missing counts, result and uncertainty, counterexamples, reviewer and qualification scope. Unknown values remain null. Reused evidence retains its original identity.

## 6. Independent qualification protocol

1. Freeze the claim, scope, reference universe, baseline, metric and acceptance criterion before evaluation.
2. Separate mathematical verification, software correctness, quality-constrained performance and market effectiveness.
3. Use synthetic boundary tests and exhaustive reference evaluation before performance optimization.
4. For market evaluation use point-in-time observations, a declared universe, execution timing, costs, purged temporal partitions and an untouched test set. Account for dependence and multiple comparisons.
5. Report failures, unresolved cases, unvisited frontier, resource consumption and negative results. Do not remove inconvenient cases from denominators.
6. Requalify after contract or method changes. A test set used for revision becomes development evidence; obtain new independent evidence.

## 7. Promotion and inheritance policy

PROPOSED -> DEVELOPMENT_QUALIFIED -> INDEPENDENTLY_VALIDATED -> ACTIVE is a scoped lifecycle, not an automatic consequence of a passing test. RETIRED and superseded revisions remain traceable. Mathematical claims retain their explicit assumptions independently of software maturity. Conditional inheritance requires compatible scope, units, evidence, versions and qualification. A failed compatibility check yields guidance or unresolved status, not a certified result.

## 8. Open evidence gaps and release boundary

No real-market dataset, production implementation benchmark, independent replication, causal identification, or demonstrated investment advantage is asserted by this ledger. The comparative novelty of the integration requires related-work review. L2 alignment and L3 general unaligned matching require separate qualification. The proposed collective-learning and method-distillation benefits remain research hypotheses. Future validation should prioritize safe exclusion correctness, localization coverage, full cost accounting, and independent market evaluation before deployment.

**Research principle:** Preserve the distinction between a useful proposal, a valid mathematical relation, a reproducible computational result, and an independently qualified empirical claim.
