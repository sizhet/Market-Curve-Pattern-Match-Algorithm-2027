# MCPMA-008 — Half-Magnitude and Low-Cost Geometric Filtering

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Mathematical analysis and proposed engineering design; empirical validation pending.

## Abstract

After event-sequence localization, a candidate market curve may share the symbolic structure of a target while differing substantially in magnitude. This paper develops Half-Magnitude (HM), a signed scalar projection of a triggering-anchor-based VIP frame, as a low-cost second-phase filtering method. It establishes its mathematical properties, illustrates collisions and missing-event sensitivity, distinguishes heuristic rejection from provably safe pruning, and proposes a versioned filtering interface. Historical summaries and differential trees extend the same calculation from individual candidates to groups. The objective is not to replace structural matching, but to allocate computational responsibility economically while preserving evidence and enabling method learning.

![Half-Magnitude mathematical filtering](../figures/Fig-009-Half-Magnitude-Mathematical-Filtering.png)

*Figure 9. Planned illustration of anchor-relative framing and scalar filtering.*

## 1. The practical problem

A practitioner may recognize a familiar sequence of rallies and pullbacks without believing that every occurrence has the same economic significance. A small oscillation and a large market move can have identical Peak/Valley words. Conversely, different local shapes can have identical aggregate magnitudes.

The proposed pipeline separates these questions:

| Stage | Responsibility | Output |
|---|---|---|
| Phase 1 | Event-sequence localization using adjacent references | Candidate and anchor hypothesis |
| Phase 2 | Anchor-relative geometric qualification | Pass, Reject or Undetermined |
| Phase 3 | Correspondence and structural scoring | Qualified occurrence, score and residual |
| Evaluation | Market impact and effectiveness | Independently measured outcomes |

Phase 2 should spend less computation than Phase 3 wherever possible. Its value must be measured against both the cost saved and the relevant candidates lost. A shape filter is not a trading signal.

## 2. Mathematical definition

Let a frame contain a nonempty qualified set of VIP representatives `V = {1,...,n}`, with prices `y_i`, and a triggering anchor with price `y_a`. Define anchor-relative coordinates and signed Half-Magnitude:

```text
D_i = y_i - y_a
mean_y = (1/n) sum_i y_i
H(V,a) = y_a - mean_y = -(1/n) sum_i D_i
```

The MVP uses equal weights, includes the anchor once when it is a qualified frame member, and counts each selected representative once. An interval event such as a Cliff requires an explicitly declared representative or a separately versioned aggregation policy. The anchor need not be a Peak or the final sample in every pattern family.

The term Half-Magnitude is a project-specific name. It is not generally half the peak-to-trough range, nor is it necessarily positive. A downward anchor can produce negative H. Taking an absolute value would erase directional information and constitutes a different metric.

A weighted extension `H_w = y_a - sum(w_i*y_i)/sum(w_i)` is possible for nonnegative weights with positive total weight. It must not be silently substituted for the unweighted metric.

## 3. Canonical worked example

Use the six qualified representatives from the project walkthrough. Times are synthetic and equally spaced; the final point is the anchor.

| i | Price | Adjacent delta | Anchor delta |
|---:|---:|---:|---:|
| 0 | 100 | — | -15 |
| 1 | 110 | 10 | -5 |
| 2 | 103 | -7 | -12 |
| 3 | 112 | 9 | -3 |
| 4 | 106 | -6 | -9 |
| 5 | 115 | 9 | 0 |

The sum is 646, the count is 6, and the mean is 107.6667. Therefore `H = 115 - 646/6 = 22/3 = 7.3333` price units. Excluding the anchor instead gives 8.8; this demonstrates why membership conventions must accompany every score.

The example treats endpoints as qualified representatives by construction; it does not claim that an online extremum detector would automatically confirm them at their timestamps.

## 4. Invariance and normalization

For a positive affine transformation `y'_i = s*y_i + b`, with the same anchor and membership, `H' = s*H`. Thus translation leaves H unchanged, while positive scaling changes its magnitude proportionally. This statement assumes unchanged membership; a price-dependent VIP detector may select different points after transformation.

| Perspective | Metric | Important boundary |
|---|---|---|
| Absolute price | H | Comparable price units required |
| Anchor-relative percentage | H / y_a | Positive nonzero anchor; invariant to positive multiplicative scaling, not translation |
| Log price | log(y_a) - mean(log(y_i)) | All prices positive; invariant to multiplicative scaling |
| Volatility-adjusted | H / sigma | Positive scale estimate, known at decision time |

Log-price H is not exactly H divided by anchor price. Volatility scales must specify estimator, window, units and availability time. A zero or unavailable denominator yields Undetermined rather than an invented score. Thresholds cannot be transferred across perspectives without calibration. Time warping is not directly measured by H; changing sampling or membership can change H indirectly.

## 5. Candidate qualification

For target T and candidate C under compatible policies, define `d_H = abs(H_T - H_C)`. A proposed absolute tolerance `tau >= 0` gives:

```text
PASS          if d_H <= tau
REJECT        if d_H > tau and the policy permits rejection
UNDETERMINED  if required evidence or compatibility is absent
```

The boundary is inclusive. A pass means only that this filter did not exclude the candidate. An illustrative tolerance of 1 price unit gives the following synthetic results:

| Candidate prices | H | Distance | HM decision |
|---|---:|---:|---|
| 100,110,103,112,106,115 | 7.3333 | 0 | Pass |
| 120,130,123,132,126,135 | 7.3333 | 0 | Pass |
| 200,220,206,224,212,230 | 14.6667 | 7.3333 | Reject |
| 100,111,102,113,105,115 | 7.3333 | 0 | Pass |

The last candidate is a deliberately constructed collision. These are arithmetic demonstrations, not empirical market results. A relative tolerance may use `max(tau_abs, tau_rel*abs(H_T))` with a declared floor; near-zero H makes purely relative tolerances unstable.

## 6. Collisions and the limits of scalar projection

![Half-Magnitude collisions and filtering boundaries](../figures/Fig-010-Half-Magnitude-Collisions-and-Filtering-Boundaries.png)

*Figure 10. Planned illustration of distinct shapes sharing one Half-Magnitude.*

With fixed anchor and count, any perturbations of the non-anchor prices summing to zero preserve H. The collision in Section 5 changes the intermediate prices by +1, -1, +1, -1. Its adjacent movements differ despite identical H and event-type order. H cannot uniquely identify shape, event correspondence, duration, local slope, volatility or economic context.

Even H = 0 need not indicate a flat curve: positive and negative anchor-relative deviations may cancel. A complementary absolute-deviation metric `A = mean(abs(D_i))` can detect some cancellations, but also has collisions. Phase 3 retains responsibility for detailed structural qualification.

## 7. Heuristic rejection versus safe pruning

A threshold is not automatically a safe bound on the final structural distance. If final acceptance is explicitly defined to require `d_H <= tau`, rejecting candidates outside the interval is logically safe relative to that definition. It may nevertheless exclude economically useful patterns outside the chosen definition.

A stronger mathematical example uses aligned frames with equal count and membership conventions. Define `L = mean(abs(D_Ti - D_Ci))`. By the triangle inequality,

```text
d_H = abs(mean(D_Ti - D_Ci)) <= L.
```

If final acceptance requires `L <= epsilon`, then `d_H > epsilon` safely excludes the candidate for that criterion. This proof does not automatically apply to arbitrary weighted scoring trees, DTW, unequal counts, or different normalization policies. A weighted version requires identical normalized weights on corresponding elements.

If the downstream acceptance rule lacks a proven necessary condition, HM rejection is heuristic. Measure false rejection against an independently specified Phase 3 reference, not against labels already defined by HM. An audit mode should retain or sample rejected candidates for downstream evaluation. Never describe heuristic pruning as complete search.

## 8. Missing VIP sensitivity

For unchanged anchor, omitting one non-anchor representative `y_k` from a frame of n > 1 gives:

```text
mean_new = (n*mean_y - y_k)/(n-1)
H_new - H = (y_k - mean_y)/(n-1)
```

Removing the price 100 from the canonical frame yields mean 109.2 and H = 5.8, a shift of -1.5333. A tolerance of 1 would reject this incomplete observation despite its origin in the same frame. The formula assumes the anchor remains fixed and no other membership changes.

Distinguish Observation Missing, Recognition Missing, Perspective Missing and Structural Missing. Phase 1 filler downgrade does not itself remove a VIP from Phase 2. A missing anchor, unknown event count, or uncertain representative requires explicit evidence routing rather than automatic zero imputation.

If the total count n is known and each missing price has a defensible interval `[l_j,u_j]`, with observed sum S and anchor interval `[a_l,a_u]`, then a conservative HM interval is:

```text
H_low  = a_l - (S + sum(u_j))/n
H_high = a_u - (S + sum(l_j))/n
```

Dependencies may tighten this enclosure; unsupported price bounds must not be invented. For target and candidate intervals, reject safely for the HM condition only when their minimum possible separation exceeds tau. Pass with certainty only when their maximum possible separation is at most tau; otherwise retain Undetermined. A single known anchor and complete frame are the initial MVP scope.

## 9. Low-cost computation and reuse

The sufficient statistics for unweighted H are anchor price, sum and count. A direct scan costs O(n) time and O(1) auxiliary space. If a compatible VIP stream has prefix sums `P[k] = sum_{i<k} y_i`, the sum over a contiguous index range `[l,r]` is `P[r+1]-P[l]`, and the count is `r-l+1`. H then costs O(1) per frame query after preprocessing.

Arbitrary membership sets, candidate-dependent weights and changing perspectives may require additional work. A filtered-stream prefix sum is reusable only for the policy that produced it. For append-only fixed-policy streams, sum and count can be updated incrementally; corrections and revised VIP recognition require invalidation or an appropriate dynamic range-sum structure.

Use integer ticks or sufficiently precise arithmetic, with declared rounding rules. Near a threshold, conservative numerical error bounds or exact arithmetic can prevent accidental rejection. Include preprocessing, memory, updates and cache invalidation in performance accounting.

## 10. Proposed filtering interface

```text
qualifyHalfMagnitude(targetFrame, candidateFrame, controlPlane):
    verify units, membership semantics, metric and versions
    if incompatible or evidence insufficient:
        return UNDETERMINED with reason and evidence request
    compute or retrieve compatible H values or intervals
    evaluate distance bounds against configured tolerance
    if lower_distance > tolerance and rejection is authorized:
        return REJECT with bound, policy and evidence references
    if upper_distance <= tolerance:
        return PASS with metric and evidence references
    return UNDETERMINED with residual and routing request
```

For exact scalar inputs, lower and upper distances coincide. A policy may authorize heuristic rejection, but must label it separately from proof-based rejection. Undetermined candidates proceed to a richer filter, local evidence recovery or Phase 3 according to budget; they are not silently discarded.

Recommended result fields: target ID, candidate ID, anchor ID, frame membership policy, perspective ID, metric version, H values or bounds, tolerance, decision, rejection basis, evidence references, data snapshot, availability timestamp and method version. Preserve original CCC and Phase 1 projection provenance.

## 11. A family of low-cost geometric filters

HM is the first member of a proposed filter family, not a mandatory universal descriptor.

| Descriptor | Complementary information |
|---|---|
| Mean absolute anchor deviation | Cancellation-sensitive amplitude |
| Minimum and maximum anchor delta | Extremes and directional extent |
| Dispersion of anchor deltas | Spread around the mean |
| Frame time span | Overall duration |
| Peak/Valley counts and balance | Event composition |
| Cliff magnitude and duration | Abrupt movements |
| Selected slope summaries | Local directional behavior |

Each descriptor requires its own definition, compatibility contract and validation. A filter cascade can use cheap, selective descriptors first, but correlated descriptors may add little benefit. A combined hard rejection rule must preserve the necessary-condition guarantees of every rejecting stage if completeness is required. Otherwise the combined false-rejection rate must be measured.

## 12. Differential trees and Mountain-Echo filtering

For a group G of candidates with compatible H values, store conservative bounds `H_min(G)` and `H_max(G)`. The target's acceptable interval is `[H_T-tau,H_T+tau]`. If the two closed intervals do not intersect, no member can pass the HM condition. If they intersect, the group may contain a passing candidate; intersection alone does not establish that it does.

Example: for H_T = 7.3333 and tau = 1, a group bounded by [10,14] can be excluded, while [6,9] requires further inspection. Boundary contact must be retained. Unknown or stale bounds cannot support rejection.

The same idea extends to a pair of target and occurrence groups: reject the group pair when the minimum separation between their conservative intervals exceeds a common valid tolerance. Candidate-specific tolerances require conservative aggregation or subdivision.

This provides a concrete proposed Mountain-Echo interface: Calling transmits a target interval and policy; Echoing returns group bounds, provenance and qualification; Grouping organizes retained groups for finer localization. A differential tree must maintain valid bounds over every relevant descendant, including incremental changes. Worst-case overlap may still require inspecting every candidate. Safe group exclusion for HM is safe for final matching only under the conditions in Section 7.

## 13. Computational economics

Let N be the number of possible candidates, r1 the fraction retained by Phase 1, r2 the fraction of those retained for Phase 3, and c1,c2,c3 the respective average per-input costs. A simplified cascade cost is:

```text
C = N*c1 + N*r1*c2 + N*r1*r2*c3
```

Relative to applying Phase 3 to all Phase 1 candidates, Phase 2 saves work when `c2 < (1-r2)*c3`, ignoring fixed costs and changes in downstream cost. Undetermined candidates forwarded downstream count as retained. Index construction, maintenance, audit sampling and evidence recovery must be included in real benchmarks.

For illustration only, if c2 = 2, c3 = 50 and r2 = 0.4 in arbitrary cost units, the post-localization cost per candidate is 22 instead of 50. This is not a measured speedup. The economic objective includes recall and the cost of missed relevant patterns, not merely rejection volume.

## 14. Benchmark and acceptance plan

Use a synthetic geometry suite before market replay. Include exact copies, translations, scaling, time stretching, zero-H cancellation, collisions, missing extreme VIPs, anchor changes, policy mismatches, threshold equality and stale tree bounds. Verify formulas against direct computation and test incremental summaries against full rebuilds.

Compare no Phase 2 filter, HM alone, alternative descriptors and combined cascades using identical Phase 1 candidates and a fixed independent Phase 3 reference. Report:

- False rejection among reference-positive candidates, and candidate retention among all inputs.
- Precision of rejection, with denominators and undefined cases explicitly reported.
- Undetermined rate and recovery cost.
- End-to-end latency, throughput, memory and preprocessing cost.
- Group pruning rate, bound validity and agreement with exhaustive HM evaluation.

If the reference-positive denominator is zero, false-rejection rate is undefined, not zero. For proof-based pruning, test for zero violations and retain the mathematical proof; finite testing alone cannot establish universal safety. For heuristic filtering, set recall and cost targets before tuning. Use separate calibration and held-out evaluation periods, and account for correlated overlapping windows. Market impact, costs and predictive effectiveness belong to separate evaluation protocols.

## 15. From filtering to growing method intelligence

A filtering method can be represented as a versioned FIU with input contract, descriptor, threshold policy, execution cost, evidence requirements and qualification history. Method learning separates proposal, execution and validation.

Historical residuals may reveal that a threshold is too strict, that an alternative normalization is more stable, or that an additional descriptor resolves frequent collisions. CDE-style counterexamples can trigger candidate method proposals. Evaluate alternatives in shadow mode, compare against the incumbent on independent data, and promote only under explicit acceptance criteria. Retain rollback capability and method lineage.

The Control Plane may learn descriptor selection, order, tolerances and routing by pattern family or perspective. Conditional specialization must be justified by held-out evidence rather than repeated fitting to historical winners. Preserve rejected examples to avoid a self-confirming learning loop. A downstream structural residual can request a richer frame or upstream VIP recovery without forcing every candidate through the most expensive computation.

## 16. Evidence status and research boundaries

The definition, affine transformation identity, omission formula, aligned L1 bound and interval exclusion rule are mathematical results under the stated assumptions. The canonical examples are synthetic arithmetic checks. The interface, normalization alternatives, cascade, tree integration and method-learning workflow are proposed engineering designs.

It remains a testable hypothesis that HM materially reduces computational cost while preserving useful localization recall on market data. Neither market profitability nor historical novelty has been established. Related time-series lower bounds and multistage search methods should be compared in the project's related-work study. No empirical benchmark or production implementation is claimed here.

## 17. Conclusion and relay

Half-Magnitude turns an anchor-relative VIP frame into a compact, inexpensive geometric summary. Its strength is its limited responsibility: reject candidates when justified, preserve uncertain evidence, and leave detailed correspondence to Phase 3. The same scalar can support historical reuse and group-level exclusion, provided compatibility and bounds are maintained.

The next engineering step is to implement and compare the simplest complete-frame HM filter, then introduce uncertainty, alternative descriptors and hierarchical search only as evidence warrants. This is a bottom-up path from a small mathematical primitive to growing filtering-method intelligence.

### Related project assets

The following relative links follow the planned repository structure; assets not yet generated are forward references.

- [MCPMA-007 — Anchor-based framing](MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md)
- [MCPMA-009 — Structural scoring trees](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
- [MCPMA-010 — Computational economics](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [MCPMA-016 — Group-level filtering](MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md)
- [SPEC-008 — Half-Magnitude filtering](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md)
- [EX-006 — Anchor and HM lab](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md)
- [EX-007 — Collision and false rejection lab](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md)
- [EX-014 — Group-level rejection lab](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md)
- [EXT-005 — Alternative framing](../extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md)
- [EXT-007 — Learning filtering methods](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md)
- [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md)
