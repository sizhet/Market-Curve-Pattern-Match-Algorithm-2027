# SPEC-008 — Half-Magnitude Filtering Algorithm

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.  
**Dependencies:** SPEC-001, SPEC-003, SPEC-004, SPEC-007; downstream SPEC-009, SPEC-010, SPEC-013.

## 1. Purpose and scope

Half-Magnitude (H) is a signed, anchor-relative summary of a qualified VIP frame. Phase 2 uses it to reduce the number of candidates requiring expensive structural comparison. It does not establish structural equivalence, predict returns, or measure market effectiveness. The specification distinguishes a necessary-condition filter from an empirical heuristic and preserves unresolved evidence. The baseline uses a single observed triggering anchor, equal member weights, raw price coordinates and explicitly declared membership including the anchor.

## 2. Input contract

Each comparison MUST identify immutable target and candidate frame revisions, qualified anchor references, membership contracts, coordinate and unit definitions, method and settings revisions, observation snapshots and availability cutoffs. Frame summaries MUST contain count, sum, anchor coordinate and evidence dependencies. A count of zero, nonfinite coordinate, incompatible unit or invalid membership MUST NOT produce a numeric qualification. Missing required evidence yields UNDETERMINED; malformed contracts yield INVALID_CONTRACT. Neither is a structural rejection. A frame may be constructed lazily under SPEC-007.

## 3. Mathematical definition

For a frame F with n > 0 members, anchor coordinate a and member coordinates y_i:

```text
S = sum(y_i), i = 1..n
mu = S/n
D_i = y_i - a
H(F) = a - mu = -sum(D_i)/n
Delta_H = abs(H(T) - H(C))
```

H is signed, despite its historical name. It is neither half the peak-to-peak range nor the mean absolute deviation. Negative values MUST be preserved. The anchor contributes zero to the anchor-delta sum if included in membership. Inclusion affects the denominator and MUST be explicit. For a common affine coordinate transformation y' = b*y + c, H' = b*H; translation invariance follows, but scale invariance does not. For positive b, the absolute comparison distance scales by b. Normalized or logarithmic coordinates define distinct metric contracts, not interchangeable cached values.

## 4. Canonical mathematical fixture

| Frame | Members | Anchor | Sum | H |
|---|---|---:|---:|---:|
| T | 100,110,103,112,106,115 | 115 | 646 | 22/3 |
| C1 | 120,130,123,132,126,135 | 135 | 766 | 22/3 |
| C2 | 200,220,206,224,212,230 | 230 | 1292 | 44/3 |
| C3 | 100,112,101,112,106,115 | 115 | 646 | 22/3 |

All six members are explicitly selected for this mathematical fixture, not asserted to be confirmed extrema. With an illustrative raw-price tolerance tau = 2, T versus C1 and C3 pass the H gate; T versus C2 exceeds the tolerance by 16/3. Excluding the anchor from T changes H to 8.8 and changes the membership contract. C3 is a collision: identical H but anchor-delta MAE = 2/3 under index correspondence. The filter must not label C3 structurally identical. The tolerance is a test setting, not a calibrated market parameter.

## 5. Decision semantics

The gate returns PASS, REJECT or UNDETERMINED. PASS means only that the configured H condition has been satisfied. REJECT MUST include a reason and rejection class: SAFE_NECESSARY_CONDITION or HEURISTIC. UNDETERMINED retains the candidate for evidence recovery or downstream qualification, subject to explicit budget reporting. INVALID_CONTRACT is an execution error outside the three qualification states.

For exact compatible H values and nonnegative tolerance tau, PASS if Delta_H <= tau; otherwise reject according to the qualified rejection class. Equality is retained. A heuristic gate may run in SHADOW mode: record its proposed rejection but forward the candidate. An operational heuristic rejection cannot be counted as a proof of complete structural search coverage.

## 6. Safe pruning theorem and applicability

Assume fixed one-to-one correspondence, identical cardinality n, compatible coordinate units and equal weights. Let e_i = D_Ti - D_Ci and M = sum(abs(e_i))/n. By the triangle inequality:

```text
abs(H_T - H_C) = abs(sum(e_i)/n) <= M
```

If the downstream acceptance contract requires M <= tau, Delta_H > tau safely excludes the candidate. This is a necessary condition, not a sufficient condition. A different correspondence, weighted frame, normalization, membership, or scoring objective invalidates this certificate unless a new bound is established. A filter is also safe relative to an explicitly mandatory H gate, but that does not establish recall relative to an independent morphology definition.

For the illustrative SPEC-009-style scoring contract with q_G = max(0,1-M/s_Y), s_Y > 0, fixed geometry weight w_G in [0,1], all other normalized scores <= 1, and root acceptance Q >= theta:

```text
U_Q = 1 - w_G + w_G * max(0,1-Delta_H/s_Y)
```

If U_Q < theta, rejection is safe under that exact scoring contract. Equality is not grounds for exclusion. Weight renormalization, alternate aggregation or alignment requires requalification. For C3, Delta_H=0 gives U_Q=1 and cannot exclude the collision. Certificates MUST reference the downstream contract revision and proof assumptions.

## 7. Missing evidence and uncertainty

Missing VIPs are not automatically fillers. Observation missingness, recognition missingness, perspective missingness and actual structural absence require different responses. If a non-anchor member y_k is removed from a frame of n > 1 while the anchor remains fixed:

```text
H_new - H_old = (y_k - mu)/(n-1)
```

An extreme missing member or small frame can materially change H. Do not silently compare the reduced mean against a complete-frame threshold. If certified intervals H_T=[L_T,U_T] and H_C=[L_C,U_C] describe the intended complete-frame values, define:

```text
lower = max(0, L_T-U_C, L_C-U_T)
upper = max(abs(L_T-U_C), abs(U_T-L_C))
```

PASS if upper <= tau; REJECT if lower > tau under the declared rejection class; otherwise UNDETERMINED. Without defensible bounds, retain unresolved status. Example: T=[7,8], C=[9,10], tau=2 gives distance bounds [1,3], hence UNDETERMINED. Statistical confidence intervals are not deterministic bounds and MUST NOT be presented as safe certificates.

## 8. Control Plane settings

```yaml
half_magnitude_filter:
  method_ref: signed-anchor-mean@0.1.0
  metric_id: half_magnitude_raw
  coordinate_unit: price_unit
  membership_policy: explicit_equal_weight_anchor_included
  tolerance: 2.0
  rejection_mode: shadow_heuristic
  downstream_contract_ref: null
  unknown_policy: retain_and_route
  boundary_policy: inclusive
  numeric_policy: conservative_bounds
  group_pruning: certified_only
```

This is an illustrative resolved configuration, not a registry default. Production settings MUST bind exact revision references. A safe mode MUST require a verified necessary-condition contract or an explicit mandatory gate. Incompatible currencies, price adjustment bases, normalization scales or membership policies require a qualified transformation or separate perspective. Thresholds MUST be selected on development data and frozen for independent validation.

## 9. Algorithm and interfaces

```text
computeHalfMagnitude(frameRef, resolvedContract)
  -> Descriptor | Unresolved | InvalidContract

qualifyFrame(targetFrameRef, candidateFrameRef, resolvedContract)
  -> FilterDecision | InvalidContract

qualifyGroup(targetSummary, groupSummary, resolvedContract)
  -> GroupDecision | InvalidContract

updateHalfMagnitude(previousDescriptor, frameDelta, resolvedContract)
  -> Descriptor | RecomputeRequired | Unresolved
```

```text
qualifyFrame(T, C, cp):
    validate contract and compatibility
    if malformed: return INVALID_CONTRACT
    resolve qualified H descriptors or certified intervals
    if evidence insufficient: return UNDETERMINED
    compute conservative distance bounds lo, hi
    if hi <= cp.tolerance: return PASS
    if lo <= cp.tolerance: return UNDETERMINED
    if verified necessary-condition certificate applies:
        return REJECT(SAFE_NECESSARY_CONDITION)
    if cp permits operational heuristic rejection:
        return REJECT(HEURISTIC)
    return UNDETERMINED(proposed_heuristic_reject, forward=true)
```

The score-bound variant evaluates the conservative upper root score against its own acceptance threshold. It MUST NOT reuse the H tolerance as a score threshold. Every output records the actual forwarding action separately from the mathematical gate decision.

## 10. Filter decision data contract

Illustrative exact fixture record (symbolic references stand for resolved immutable revisions):

```json
{
  "target_frame_ref": "fixture:T@1",
  "candidate_frame_ref": "fixture:C3@1",
  "metric_id": "half_magnitude_raw",
  "method_ref": "signed-anchor-mean@0.1.0",
  "settings_ref": "fixture:filter-policy@1",
  "target_h": 7.333333333333333,
  "candidate_h": 7.333333333333333,
  "distance_bounds": [0, 0],
  "tolerance": 2,
  "unit": "price_unit",
  "decision": "PASS",
  "rejection_class": null,
  "forward": true,
  "reason": "WITHIN_H_TOLERANCE",
  "evidence_refs": ["fixture:T-summary@1", "fixture:C3-summary@1"],
  "dependency_refs": ["fixture:T@1", "fixture:C3@1"]
}
```

The full record also carries snapshot, available_at, perspective, numeric policy, coverage status and optional certificate reference per SPEC-001. A PASS record does not contain a fabricated fine-match score. Shadow rejection records MUST retain both the proposed decision and actual forwarding action.

## 11. Group-level filtering and Mountain-Echo

A group summary MUST bound all eligible descendants under the same metric and snapshot. For target scalar h and group interval [L,U], the lower distance is max(0,L-h,h-U). For two group intervals use the lower bound in Section 7. If the lower bound exceeds the maximum applicable tolerance across all descendant pairs, the group can be excluded under a verified necessary-condition contract. Otherwise refine, inspect leaves, or report unresolved. For target [6,8], tau=2: group [12,16] has lower distance 4 and can be excluded; [8,10] has lower distance 0 and must be retained; [2,4] has lower distance 2 and must also be retained. A centroid alone is not a conservative envelope.

Mountain-Echo Calling requests a qualified summary; Echoing returns a bound and evidence; Grouping organizes compatible summaries; refinement proceeds only where exclusion is not justified. Unknown descendants invalidate an unconditional exclusion certificate unless independently bounded. New or revised descendants require envelope maintenance before reuse. Group pruning relative to a heuristic gate is not proof of morphology completeness. SPEC-013 defines the organizational interfaces.

## 12. Lazy computation and incremental maintenance

With a fixed contiguous membership and compatible prefix sums, S and n can be obtained in constant time after preprocessing. Sparse or dynamic membership requires explicit aggregation or a suitable index. Computing H from a qualified summary and comparing two scalar values are O(1); obtaining qualified summaries is not necessarily O(1). For fixed n, anchor change delta_a and member sum change delta_S:

```text
H_new = H_old + delta_a - delta_S/n
```

If the anchor is a member, its coordinate change also contributes to delta_S. For membership additions/removals update S and n explicitly, then recompute H; requalify membership and correspondence. Cache keys include frame revision, metric, coordinate, membership, method, settings and snapshot dependencies. Threshold-only changes may reuse H but invalidate decisions. Revised frames invalidate affected group bounds and certificates. Use exact decimal/rational arithmetic where feasible, or outward-rounded bounds; near thresholds, refine or retain rather than exclude on rounding uncertainty.

## 13. Computational economics

For N candidates, per-candidate filter cost c_H, fine-match cost c_F and forwarded fraction r, the simplified cost is N*c_H + N*r*c_F versus N*c_F without the gate. A saving requires c_H < (1-r)*c_F. For synthetic N=100000, c_H=2, c_F=50, r=0.2, the model gives 1.2 million versus 5 million cost units (76% reduction). This is arithmetic, not a measured speedup. Include frame preparation, cache maintenance, uncertainty routing, indexing, audit and validation costs in lifecycle benchmarks. Report candidate retention, actual fine-match calls and latency distributions; a low retention rate is not by itself a quality metric.

## 14. False rejection and empirical validation

Use an exhaustive fine-match baseline over the same Phase 1 candidate universe, including candidates the heuristic would discard. Let G be independently qualified structural matches and R the set rejected by the H gate. Report false rejection rate |G intersect R|/|G|, with undefined denominator reported as unavailable. Report recall conditional on Phase 1 separately from end-to-end recall. Also report rejection rate, unresolved rate, candidate expansion, cost and uncertainty by pattern family, membership, market regime and scale. Shadow evaluation avoids selection bias from observing only survivors. Separate synthetic transformations and missing-member stress tests from chronological market validation. Market returns are not labels for morphological equivalence. A single verified counterexample invalidates a claimed universal safe certificate; empirical zero errors alone do not prove safety.

## 15. FIU and residual-driven method learning

Encapsulate summary construction, filter qualification and group-bound evaluation as composable FIUs. Residuals include H collisions, false rejection, incompatible frames, missing evidence and excessive cost. Route missing anchor evidence to SPEC-007, recognition residuals to SPEC-002, and alignment residuals to SPEC-009. Bound retries and preserve unresolved candidates when budget expires. Candidate methods may add upper/lower anchor magnitude, dispersion, time extent or alternative normalization. Use separate metric identities and compare on common evidence. Proposal, execution and independent validation remain separate responsibilities. Promote methods only with versioned evidence and explicit acceptance criteria; retain rollback and prior lineage. Do not adapt thresholds using the locked test set.

## 16. Acceptance tests

All tests below are proposed; no execution is claimed.

| ID | Test | Expected result |
|---|---|---|
| A01 | Canonical T | H=22/3 |
| A02 | Translation C1 | distance=0 |
| A03 | Scaling C2 | distance=22/3; exceeds tau=2 |
| A04 | Collision C3 | PASS H gate; MAE=2/3 |
| A05 | Exclude anchor | H=8.8; distinct contract |
| A06 | Anchor below mean | negative H preserved |
| A07 | Distance equals tau | retain |
| A08 | Empty/nonfinite frame | no numeric qualification |
| A09 | Incompatible units | invalid contract or qualified conversion |
| A10 | Missing required VIP | unresolved unless certified bounds suffice |
| A11 | Remove non-anchor member | matches Section 7 identity |
| A12 | Uncertain intervals [7,8],[9,10] | unresolved at tau=2 |
| A13 | Aligned MAE bound | Delta_H <= MAE |
| A14 | Changed correspondence | prior certificate invalidated |
| A15 | Group [12,16] vs [6,8] | safe exclusion if contract qualified |
| A16 | Group boundary equality | retain |
| A17 | Unknown group descendant | no unconditional exclusion |
| A18 | Fixed-n incremental update | equals full recomputation |
| A19 | Threshold-only revision | descriptor reusable; decision recomputed |
| A20 | Shadow heuristic rejection | candidate forwarded and audited |
| A21 | Numerical boundary ambiguity | refine or retain |
| A22 | Point-in-time cutoff | no future evidence used |

## 17. Integration, limitations and relay

Related papers: [MCPMA-008](../papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md), [MCPMA-009](../papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md), [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md).

Planned figures: [Fig-009](../figures/Fig-009-Half-Magnitude-Mathematical-Filtering.png), [Fig-010](../figures/Fig-010-Half-Magnitude-Collisions-and-Filtering-Boundaries.png), [Fig-017](../figures/Fig-017-Mountain-Echo-and-Group-Level-Half-Magnitude-Bounds.png). Planned labs: EX-006, EX-007, EX-014. Figure and lab references follow the repository plan; this specification does not certify their existence or implementation.

The MVP is a deterministic, signed, equal-weight H gate with conservative uncertainty handling and shadow heuristic evaluation. Safe pruning is conditional on a verified contract. Adaptive framing, weighted and unaligned bounds, multi-perspective filtering and learned responsibility allocation remain research extensions. No empirical superiority or market effectiveness is claimed.

> Filter cheaply where the evidence permits, exclude only within a qualified contract, and preserve unresolved structure for downstream intelligence.
