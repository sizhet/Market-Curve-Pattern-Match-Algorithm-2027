# SPEC-009 — VIP Correspondence and Scoring Tree Algorithm

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending  
**Scope:** Phase 3 — Structural Fine Matching

![Pairwise comparison and structural scoring tree](../figures/Fig-011-Pairwise-Comparison-and-Structural-Scoring-Tree.png)

## 1. Purpose and computational responsibility

Phase 1 localizes candidate structures; Phase 2 establishes anchor-relative frames and performs inexpensive geometric filtering. Phase 3 determines whether a surviving candidate satisfies an explicit structural comparison contract. It must not treat a Half-Magnitude pass as a final match, nor repeat upstream work without a specific residual or invalidated dependency.

The proposed mechanism separates correspondence formation, local comparison, hierarchical aggregation, qualification, and residual publication. This is a concrete instance of generic-container-to-generic-container comparison: members, relations, descriptors, and comparison methods are independently identifiable and versioned. Market impact and predictive effectiveness remain downstream responsibilities.

## 2. Input and output contracts

Inputs are immutable target and occurrence or candidate revisions, qualified anchor and frame references, original event evidence, upstream localization and filtering decisions, an observation cutoff, and a resolved matching contract. Candidate materialization follows SPEC-003; coordinate formation follows SPEC-004 and SPEC-007.

Validate units, coordinate perspectives, member inclusion, role compatibility, method versions, snapshot consistency, and evidence availability before comparison. An upstream heuristic pass is not evidence of correspondence. A missing dependency is not a zero residual.

Outputs include a correspondence map, unmatched members, local CCC residuals, scoring-tree node results, coverage, root score or interval, qualification, reason codes, evidence and dependency references, and an optional separate context assessment. Invalid contracts must be distinguished from valid comparisons with insufficient evidence.

## 3. Correspondence levels

| Level | Contract | Release scope |
|---|---|---|
| L1 Aligned | Fixed, order-preserving one-to-one correspondence; compatible required roles | Baseline MVP |
| L2 Near-aligned | Bounded insertion/deletion with explicit gap costs and protected roles | Limited experimental implementation |
| L3 General unaligned | Partial, one-to-many or many-to-one correspondence; competing hypotheses | Research extension |

L1 requires equal cardinality and an explicit role-compatible mapping, not merely equal array lengths. L2 allows structural differences without inventing observations. L3 requires separate methods for granularity reconciliation and uncertain correspondence. No market-wide assumption of perfect alignment is made.

## 4. Deterministic L1 correspondence

Order both frames according to their resolved membership contract. Bind the anchor role and other mandatory roles first. Check that positional pairing preserves order, compatible member types and required role bindings. Reject a verified mandatory incompatibility; return unresolved when evidence is insufficient to establish it.

The correspondence record contains pairs of member revision references, role bindings, alignment method, evidence references and unmatched-member lists. A Phase 1 effective sequence can guide correspondence but cannot silently determine Phase 3 membership. Original events downgraded to filler remain available for comparison under an independent policy.

A manually designated frame member is not automatically a confirmed peak or valley. Cliff intervals require a declared representation and compatible comparison method. Avoid double-counting overlapping events or shared observations unless the weighting contract explicitly permits it.

## 5. Bounded L2 alignment

For target members T[1..m] and candidate members C[1..n], a baseline dynamic program uses nonnegative substitution cost s(i,j), deletion cost gT(i), and insertion cost gC(j):

```text
A[0,0] = 0
A[i,0] = A[i-1,0] + gT(i)
A[0,j] = A[0,j-1] + gC(j)
A[i,j] = min(A[i-1,j-1] + s(i,j),
             A[i-1,j]   + gT(i),
             A[i,j-1]   + gC(j))
```

Forbidden role substitutions and protected-role gaps have infinite cost. Anchor binding is enforced by splitting alignment at the bound anchors or an equivalent constrained state machine. A hard gap budget requires an additional state dimension tracking gaps; merely rejecting an unconstrained optimum does not establish that no feasible bounded alignment exists. A band may restrict admissible states only under a declared search contract.

Use deterministic tie-breaking and retain ambiguity metadata. The alignment objective is distinct from the final scoring objective: a minimum alignment-cost path need not maximize the final score. If the contract requires the best final score across alignments, evaluate sufficient alternatives or return incomplete coverage. The MVP uses a fixed deterministic alignment policy.

## 6. Pairwise CCC comparison

For a paired member i, define anchor-relative price and time coordinates D and X as in SPEC-007. With positive, shared scales sY and sX:

```text
dY(i) = abs(D_T(i) - D_C(i)) / sY
dX(i) = abs(X_T(i) - X_C(i)) / sX
q(d)  = max(0, 1 - d)
```

Scales are fixed by the resolved contract or computed using a declared point-in-time method. Do not choose scales retrospectively to improve a match. Compare prominence, cliff direction, duration, and local relation descriptors only when compatible. Preserve signed residuals as well as absolute distances; signs support directional diagnosis.

A missing metric is unknown, not zero. An observed incompatible type may be a scored mismatch or a mandatory veto according to policy. A verified structural absence is distinct from missing observation evidence.

## 7. Structural similarity scoring tree

```text
Morphological Qualification
├── Event Structure
│   ├── Type and role compatibility
│   ├── Correspondence coverage
│   └── Gap and unmatched-member quality
├── Geometric Structure
│   ├── Anchor-relative price residual
│   ├── Prominence comparison
│   └── Cliff geometry
└── Temporal Structure
    ├── Anchor-relative time residual
    ├── Duration comparison
    └── Temporal distortion

Independent Context Assessment
└── Market-event and regime conditions
```

Each node declares its metric, child references, aggregation method, weights, applicability, mandatory gates, evidence requirements, and method revision. The tree is a computational view; shared CCC resources may be represented by a dependency DAG. Detect cycles and avoid accidental duplicate weighting.

Context is a companion assessment, not an implicit component of morphological similarity. A conditional market-use decision may consume both assessments under a separate declared policy. Outcome data cannot influence historical morphology qualification before it becomes available.

## 8. Aggregation and uncertainty

The baseline aggregation is a fixed weighted sum Q = sum(w_j q_j), with nonnegative weights summing to one and q_j in [0,1]. Hierarchical weighted sums induce effective leaf weights through products along paths. A score is not a calibrated probability.

For observed child scores with total weight c and weighted sum L, and unknown children bounded by [0,1], the root interval is [L, L + 1 - c]. More informative certified child intervals can be propagated using weighted sums of their endpoints. Coverage is reported separately from similarity; do not renormalize away missing required evidence.

Example: weights 0.7 and 0.3, first score 0.9, second unknown. The root interval is [0.63,0.93], coverage 0.7. At threshold 0.8 the result is unresolved. Optional inapplicable nodes may be excluded only by a predeclared applicability contract, with a distinct resolved weight set and compatibility identity.

## 9. Qualification and early termination

For inclusive acceptance threshold theta:

- REJECT if a verified mandatory veto applies or the certified upper score bound is strictly below theta.
- PASS if the certified lower bound is at least theta and all mandatory evidence, coverage and role gates are satisfied.
- UNRESOLVED otherwise, including missing mandatory evidence or exhausted computation budget.

An invalid contract is a separate error result. Early termination must retain its certificate, unevaluated node references, and coverage status. Budget exhaustion alone never establishes a mismatch. A pass with a bounded score is not a claim that all nodes have been evaluated.

## 10. Integration with Half-Magnitude filtering

Under fixed aligned equal-cardinality frames and compatible coordinates, SPEC-008 establishes |H_T-H_C| <= M, where M is mean absolute anchor-delta residual. If a geometric leaf uses qG = max(0,1-M/sY), then its upper bound is max(0,1-|H_T-H_C|/sY).

Let wG be that leaf's effective root weight. If all other scores are bounded above by one, a valid root upper bound is:

```text
U = 1 - wG + wG * max(0, 1 - abs(H_T-H_C)/sY)
```

U < theta safely excludes the candidate under this exact contract. Equality does not exclude. Changes in membership, alignment, normalization, aggregation, effective weight, or scale require requalification of the certificate. A heuristic H threshold without a compatible necessary condition is not safe pruning. Use conservative numerical bounds at threshold boundaries.

## 11. Canonical collision fixture

Use the manually designated six-member frames below, anchor index 5 included in the mean. These are arithmetic fixtures, not claims that every member is an automatically confirmed VIP.

| Index | Target price | Candidate price | Target D | Candidate D | Absolute residual |
|---:|---:|---:|---:|---:|---:|
| 0 | 100 | 100 | -15 | -15 | 0 |
| 1 | 110 | 112 | -5 | -3 | 2 |
| 2 | 103 | 101 | -12 | -14 | 2 |
| 3 | 112 | 112 | -3 | -3 | 0 |
| 4 | 106 | 106 | -9 | -9 | 0 |
| 5 | 115 | 115 | 0 | 0 | 0 |

Both sums equal 646 and both H values equal 22/3. Yet M = 4/6 = 2/3. With sY = 2, geometric score qG = 2/3. Assume identical time coordinates, compatible declared roles and complete alignment, giving qE = qX = 1. Using illustrative weights (0.2,0.6,0.2), Q = 0.8. At theta = 0.85 reject; at theta = 0.75 pass. At theta = 0.8 accept if mandatory gates pass, using exact arithmetic or qualified numerical tolerance. Translation of the target by +20 gives M = 0 and Q = 1 under the same assumptions.

The fixture demonstrates a collision in a compressed descriptor, not empirical market effectiveness. The example weights are not calibrated defaults.

## 12. Control Plane and result record

Illustrative resolved settings (not a formal schema):

```yaml
matching:
  method_ref: aligned-weighted-tree@0.1.0
  alignment_level: L1
  protect_anchor: true
  membership_policy: explicit_frame_members
  price_metric: anchor_delta_mae
  price_scale: 2.0
  price_unit: price_unit
  time_scale: 60.0
  time_unit: seconds
  weights: {event: 0.2, geometry: 0.6, temporal: 0.2}
  threshold: 0.85
  minimum_coverage: 1.0
  unknown_policy: bounded_unresolved
  context_policy: separate_assessment
```

Example result for the collision fixture:

```json
{
  "target_ref": "target-T@1",
  "occurrence_ref": "occurrence-C@1",
  "correspondence_ref": "alignment-T-C@1",
  "frame_refs": ["frame-T@1", "frame-C@1"],
  "method_ref": "aligned-weighted-tree@0.1.0",
  "settings_ref": "fixture-settings@1",
  "snapshot_id": "synthetic-fixture@1",
  "node_scores": {"event": 1, "geometry": 0.6666666666666666, "temporal": 1},
  "morphology_score": 0.8,
  "coverage": 1,
  "qualification": "REJECT",
  "reason": "ROOT_BELOW_THRESHOLD",
  "residual_refs": ["price-residual-index-1@1", "price-residual-index-2@1"],
  "evidence_refs": ["synthetic-fixture@1"]
}
```

Production records additionally require observation cutoff, decision availability time, policy and perspective references, evidence lineage, uncertainty bounds, node evaluation states, and dependency revisions. Synthetic fixtures may explicitly declare a non-market time domain.

## 13. FIU interfaces and orchestration

```text
buildCorrespondence(targetFrame, candidateFrame, contract)
    -> CorrespondenceRecord | Unresolved | InvalidContract
compareMembers(correspondence, metricContract)
    -> PairwiseCCCSet + ResidualSet
scoreTree(pairwiseCCC, treeContract, evidence)
    -> TreeEvaluation + CoverageReport
fineMatch(targetRevision, candidateRevision, matchingControlPlane)
    -> MatchDecision + EvidenceBundle | InvalidContract
```

Orchestration resolves settings, validates upstream evidence, forms correspondence, evaluates necessary gates and inexpensive bounds, computes required leaves, aggregates the tree, and publishes the decision and residuals. Every child FIU can be replaced by a compatible version without changing the external result contract. Upstream requests are bounded and traceable; avoid recursive retry loops without a termination budget.

## 14. Residual intelligence and responsibility routing

Publish residuals with tree path, paired or unmatched member references, signed and absolute difference, metric, unit, evidence quality, suspected cause, and recommended next computational responsibility. A suspected cause is a hypothesis, not a diagnosis.

Observation missingness routes to evidence recovery; recognition missingness to local VIP re-extraction; perspective missingness to a compatible alternative perspective; verified structural absence to gap or mismatch scoring. Unknown causes may retain competing hypotheses. Recompute only affected dependencies and requalify the result under the new revision. Never silently replace the original evidence.

Market-event interference may motivate conditional branches after independent validation, but a shape residual alone does not establish causation. Preserve the original morphology assessment when evaluating contextual or outcome differences.

## 15. Complexity and historical reuse

For L1 with n paired members and f constant-cost local features, comparison costs O(nf); a tree with v nodes costs O(v) to aggregate. Explicit all-pairs relation comparisons may cost O(n²). Ordinary L2 dynamic programming costs O(mn) time and storage with traceback; a hard gap budget B can increase state cost to O(mn(B+1)). Banded or rolling implementations have separate coverage and traceback constraints.

Cache correspondence, pairwise CCC and tree nodes independently using immutable dependency revisions and resolved contracts. A threshold-only change may reuse scores; a weight change may reuse compatible leaves but requires aggregation; a membership or alignment change invalidates affected correspondence and dependent leaves. Include cache maintenance, feature preparation and evidence recovery in benchmarks.

## 16. Acceptance tests

| ID | Fixture or condition | Expected result |
|---|---|---|
| A01 | Identical complete L1 frames | Q=1 under identity-compatible metrics |
| A02 | Canonical translation +20 | Zero anchor-delta residual |
| A03 | Canonical H collision | M=2/3, Q=0.8 |
| A04 | Threshold 0.85 / 0.75 | Reject / pass for A03 |
| A05 | Exact threshold equality | Retain or pass if all gates satisfied |
| A06 | Equal length, incompatible required role | Verified veto |
| A07 | Protected anchor gap | Forbidden alignment |
| A08 | L2 single permitted insertion | Explicit unmatched member and gap cost |
| A09 | Hard gap budget | Constrained optimum agrees with exhaustive small fixture |
| A10 | Alignment tie | Deterministic result and ambiguity metadata |
| A11 | Missing child, weights 0.7/0.3 | Interval [0.63,0.93] |
| A12 | Missing mandatory evidence | No pass despite high lower bound |
| A13 | Unknown versus verified absence | Distinct reason codes |
| A14 | Phase 1 filler retained in frame | Original evidence preserved |
| A15 | Incompatible coordinate units | Invalid contract |
| A16 | H-derived upper bound | Never excludes an accepted aligned fixture |
| A17 | Changed alignment or weight | Old pruning certificate requalified |
| A18 | Budget exhaustion | Unresolved unless certified decision exists |
| A19 | Threshold-only update | Reused score agrees with full recomputation |
| A20 | Context change, fixed morphology | Morphology unchanged |
| A21 | Future evidence beyond cutoff | Not consumed in historical decision |
| A22 | Cyclic tree or invalid weights | Invalid contract |
| A23 | Residual-driven local re-extraction | New revision; old evidence preserved |
| A24 | Incremental versus full recomputation | Equivalent decisions within numerical contract |

These are proposed acceptance criteria, not executed test results. Add randomized small-fixture alignment checks, property tests for bounds, and independent empirical benchmarks before promotion.

## 17. Method learning and research relay

Learnable objects include correspondence methods, local metrics, normalization, weights, tree structure, gate order, and responsibility routing. Separate method proposal, controlled execution, and independent validation. Compare against fixed alignment, edit distance, DTW and direct geometric baselines under equivalent information and search coverage. Evaluate structural accuracy separately from market effectiveness, and record latency, candidate retention, false rejection, uncertainty and maintenance cost.

Promote methods only through versioned evidence and independent validation. Retain counterexamples, failed methods and open residuals. L3 correspondence, adaptive tree topology, learned confidence, and general structural matching remain research directions rather than implemented capabilities.

Related assets: [MCPMA-009](../papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md), [SPEC-007](SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md), [SPEC-008](SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [SPEC-010](SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md), [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

> Establish correspondence before comparison, organize comparison evidence before qualification, and preserve residuals as resources for growing method intelligence.
