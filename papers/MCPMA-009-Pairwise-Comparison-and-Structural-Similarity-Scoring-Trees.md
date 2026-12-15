# MCPMA-009 — Pairwise Comparison and Structural Similarity Scoring Trees

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Proposed engineering method; analytical examples, not empirical validation

![Pairwise comparison and structural scoring tree](../figures/Fig-011-Pairwise-Comparison-and-Structural-Scoring-Tree.png)

## Abstract

The third phase of MCPMA-2027 qualifies candidates localized by event-sequence search and retained by low-cost geometric filtering. Rather than collapsing an entire curve into a single descriptor, it establishes explicit correspondence between structural members, compares their CCC attributes and relations, and organizes the resulting evidence into a hierarchical scoring tree. The tree exposes local agreement, disagreement, missing evidence, and qualification conditions. This paper presents an interpretable minimum viable product (MVP), a numerical walkthrough, mathematical pruning conditions, and interfaces for evolving comparison methods. The design separates morphological recognition from market context, impact measurement, and predictive effectiveness. Its broader research objective is reusable comparison intelligence between generic structured containers.

**Keywords:** VIP correspondence, pairwise comparison, structural similarity, scoring tree, CCC, residual, method learning, market curve matching.

## 1. Why a third phase?

A market practitioner may recognize two curves as broadly similar while noticing that one recovery is weaker, one valley is deeper, or one movement takes much longer. A symbolic event sequence can identify their shared skeleton. Half-Magnitude can reject some gross amplitude discrepancies. Neither alone establishes that the detailed structures agree.

The three phases therefore have distinct responsibilities:

| Phase | Primary operation | Output |
|---|---|---|
| 1 | Event language and sequence localization | Candidate interval, event references, anchor hypothesis |
| 2 | Anchor-based framing and inexpensive filtering | Qualified or unresolved frame, geometric summaries |
| 3 | Correspondence, local comparison and scoring tree | Structural qualification, evidence, residuals |

Phase 3 is not intended to repeat every upstream calculation. It consumes versioned upstream evidence, computes additional comparisons where necessary, and can request targeted upstream refinement. A Phase 2 pass is permission to investigate, not proof of similarity.

See [MCPMA-005](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md) and [MCPMA-008](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md).

## 2. Comparison objects and shared evidence

Represent a target T and candidate C as structured containers of events, relations, frame attributes and provenance. Each event may expose its original type, effective search type, time, price, anchor-relative coordinates, prominence, duration, slope, observation quality and confirmation time. CCC denotes the project's structured evidence representation; a CCC field must carry its unit, semantic role and applicable Perspective.

The comparison contract specifies the target version, candidate interval, anchor roles, extraction policy, normalization, correspondence method, required features, and qualification thresholds. A raw price must not be compared directly with a normalized return. A cliff interval must not silently be treated as a point event. Phase 1 filler status is evidence about search qualification, not an instruction to remove an event from Phase 3.

The original observations remain immutable. Derived comparisons are versioned and reproducible.

## 3. Correspondence before scoring

Let the ordered target events be T = (t1,...,tm) and candidate events C = (c1,...,cn). A correspondence A is a set of pairs (i,j), supplemented by unmatched members and, in future methods, explicitly typed group correspondences.

The initial MVP uses one-to-one, order-preserving correspondence with compatible event roles and a protected anchor. Equal sequence length alone does not establish correspondence: event type, temporal order and anchor role must also agree.

Three capability levels are proposed:

- **L1 — Aligned:** fixed one-to-one correspondence, linear traversal.
- **L2 — Near-aligned:** bounded insertions/deletions, explicit gap penalties, protected anchors and limited local alternatives.
- **L3 — General unaligned:** partial, uncertain or one-to-many correspondence, multiple hypotheses and evidence requests. This is an extension, not an MVP capability claim.

For L2, a dynamic-programming alignment may minimize the sum of local pair costs and gap costs, subject to role and order constraints. A standard unrestricted pairwise DP has O(mn) time; bounded bands can reduce work under stated assumptions. A greedy merge is not guaranteed to find the optimal alignment. If the alignment objective differs from the final scoring objective, its result must be treated as a candidate correspondence, not a proof of global optimality.

## 4. Pairwise CCC comparison

For an aligned pair (i,j), define anchor-relative price D = y - y_a and relative time X = x - x_a. Example local distances are:

$$d_Y(i,j)=|D_{Ti}-D_{Cj}|/s_Y,$$

$$d_X(i,j)=|X_{Ti}-X_{Cj}|/s_X.$$

The positive scales s_Y and s_X are declared in the control plane and shared by both objects. They may be fixed engineering tolerances or derived by a documented normalization policy. The scale cannot be selected retrospectively merely to make a candidate pass.

Other local comparisons may include event-type compatibility, prominence, cliff direction and duration, or confidence in the observed evidence. A relation comparison can evaluate the difference between successive event intervals or changes in slope. Missing data is represented explicitly, not encoded as zero distance.

A local distance is not necessarily a mathematical metric. Asymmetric qualification, clipping, conditional rules and alignment can violate metric axioms. Metric-index pruning requires separate proof.

## 5. From local distances to a scoring tree

A proposed morphological tree is:

```text
Morphological Qualification
├── Event Structure
│   ├── Type and role compatibility
│   ├── Correspondence coverage
│   └── Gap / insertion cost
├── Geometric Structure
│   ├── Anchor-relative price distances
│   ├── Prominence and amplitude relations
│   └── Cliff geometry
└── Temporal Structure
    ├── Anchor-relative time distances
    ├── Inter-event duration relations
    └── Timing distortion
```

Market context is a separate sibling assessment in a broader qualification container. It may support conditional pattern selection but must not silently alter the reported morphology score. Future realized outcomes are never morphology features.

Each leaf returns a distance or similarity, availability state, evidence references and residual. Each internal node declares its aggregation method, weights, mandatory children, coverage requirement and veto conditions. The root reports the result and its supporting tree rather than only a number.

A simple MVP maps nonnegative dimensionless distance d to similarity q = max(0, 1-d). For available required children with normalized nonnegative weights, the aggregate is

$$Q=\sum_k w_k q_k,\qquad \sum_k w_k=1.$$

This is a proposed scoring convention, not a probability of a match. A threshold and any mandatory gates are separate control-plane decisions. Clipping loses information, so the raw distance and residual must remain available.

## 6. Evidence coverage and qualification

A high score based on very little evidence must not be mistaken for a high-quality match. With fixed normalized weights, let O be the observed children. The observed weighted sum is L = sum over O of w_k q_k; coverage is c = sum over O of w_k. If missing scores are only known to lie in [0,1], the aggregate lies in [L,L+1-c].

For a threshold theta, a proposed conservative policy is:

- Reject if the upper bound is below theta or a verified mandatory veto fires.
- Pass if the lower bound meets theta and all mandatory evidence and coverage gates are satisfied.
- Otherwise return Undetermined and identify the missing evidence.

For example, two children have weights 0.7 and 0.3. The first has score 0.9 and the second is missing. The aggregate interval is [0.63,0.93], not 0.9. At threshold 0.8 the result is unresolved. A missing mandatory anchor cannot be waived by a favorable average.

These bounds assume the stated fixed aggregation and score range; conditional weight changes require their own bounds. Confidence, evidence coverage and similarity are distinct quantities. Probability calibration, if needed, requires labeled validation data.

## 7. Canonical numerical walkthrough

Use six synthetic frame members, including the anchor at index 5. Times are 0 through 5 in arbitrary equal units. Prices are illustrative, not historical observations. Endpoint membership is a declared frame convention, not a claim that every endpoint is a confirmed peak or valley.

| Index | Target price | Candidate price | Target D | Candidate D | Absolute residual |
|---:|---:|---:|---:|---:|---:|
| 0 | 100 | 100 | -15 | -15 | 0 |
| 1 | 110 | 112 | -5 | -3 | 2 |
| 2 | 103 | 101 | -12 | -14 | 2 |
| 3 | 112 | 112 | -3 | -3 | 0 |
| 4 | 106 | 106 | -9 | -9 | 0 |
| 5 | 115 | 115 | 0 | 0 | 0 |

Both price sums equal 646. Both Half-Magnitudes equal 115 - 646/6 = 22/3. Thus a Half-Magnitude-only filter cannot distinguish these frames, even at zero tolerance. Yet their mean absolute anchor-relative residual is 4/6 = 2/3 price units.

For an illustrative geometric scale s_Y = 2 price units, define the geometric node as q_G = max(0, 1 - MAE/s_Y) = 2/3. Assume the event roles have been qualified as compatible, the correspondence is complete, and the times are identical. Set q_E = q_X = 1. With illustrative root weights (event, geometry, time) = (0.2, 0.6, 0.2), the root score is 0.8. A threshold of 0.85 rejects this candidate; a threshold of 0.75 passes it, absent vetoes. Neither threshold is empirically recommended.

The residual tree localizes the disagreement at indices 1 and 2. This is more useful for diagnosis than the root score alone. A translated copy of the target, with every price increased by 20, instead has identical anchor-relative coordinates and zero geometric residual under this convention.

The collision variant and weights here are local synthetic examples; they do not prescribe registry defaults.

## 8. Mathematical connection to Phase 2

For equal-sized, fully aligned frames using the same units and anchor convention, H = -mean(D). The triangle inequality gives

$$|H_T-H_C|\leq \frac{1}{n}\sum_i |D_{Ti}-D_{Ci}|.$$

Consequently, if the final qualification requires raw geometric MAE <= epsilon, a Half-Magnitude difference greater than epsilon safely excludes the candidate under those assumptions. This does not hold automatically for arbitrary correspondence, missing members, or different normalization.

For the specific root aggregation in Section 7, if geometric weight w_G > 0 and q_G = max(0,1-MAE/s_Y), then an upper bound on the root is

$$U=1-w_G+w_G\max(0,1-|H_T-H_C|/s_Y).$$

If U < theta, the root cannot pass the threshold under this scoring contract. The bound assumes fixed weights, other scores at most one, and the same aligned frame used in the proof. Otherwise Phase 2 rejection is heuristic unless another valid bound is available. A Half-Magnitude collision provides no positive evidence of detailed agreement beyond that descriptor.

## 9. Residuals as engineering assets

A residual is not merely a low score. Store its node path, signed difference where meaningful, absolute distance, unit, event references, correspondence hypothesis, and method version. A residual can indicate a true structural difference, observation error, extraction error, Perspective mismatch, or inadequate comparison method.

For example, a large time residual may justify testing a time-normalized Perspective; a missing valley may justify a targeted re-extraction request. Neither action should erase the original result. Retain both the initial evidence and the revised hypothesis, and record the reason for the change.

Repeated residuals can support candidate method branches. They do not establish that a new branch improves generalization until tested independently.

## 10. Control plane and proposed interfaces

```text
fineMatch(target, candidate, matchingControlPlane) -> MatchResult

MatchResult:
  target_id, candidate_id, interval, anchor_refs
  correspondence, unmatched_members
  morphology_score_or_interval, coverage, qualification
  scoring_tree, residuals, evidence_refs
  context_assessment_ref (optional)
  method_version, perspective_id, policy_version
  observation_cutoff, decision_available_time
```

The control plane specifies correspondence policy, scales, feature definitions, weights, thresholds, protected roles, missing-evidence policy, computational budgets and method versions. Invalid units, incompatible schemas, nonpositive scales or invalid weights produce an explicit error rather than a numerical match.

The proposed pipeline is:

```text
validate evidence and control plane
establish correspondence or return unresolved
compute mandatory gates and inexpensive local bounds
compute required pair and relation comparisons
aggregate scores and evidence intervals bottom-up
apply qualification policy
emit evidence, residuals and versioned result
```

Early termination is permitted only when the remaining score bounds or mandatory gates establish the decision, or when a declared heuristic budget is exhausted. Budget exhaustion must be distinguishable from a verified rejection. See [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) and [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

## 11. Per-event interference and conditional comparison

Two geometrically similar patterns may occur under different earnings announcements, liquidity conditions or macroeconomic regimes. The system should retain a morphology assessment and a separate contextual assessment. A conditional strategy may require both, but the combined qualification must be labeled as such.

A useful research path is to compare outcome distributions within matched morphology groups and test whether a contextual variable supports stable conditional branches. Event information must have been available at the decision time. Confounding, selection bias, multiple testing and regime changes must be considered. Association alone does not establish causal interference.

See [MCPMA-014](MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md).

## 12. Computational economics and reuse

For fixed alignment with n members and f constant-cost features per member, local comparison is O(nf); aggregation is linear in the number of tree nodes. Relation comparisons are linear only when the selected relation set is bounded accordingly. All-pairs relations may require quadratic work. Alignment search, feature extraction and index maintenance are additional costs.

Cache local evidence and derived scores using target and candidate versions, correspondence identity, feature definition, normalization and method version. A weight-only change may reuse leaf scores. A changed anchor or normalization invalidates dependent geometry; a changed extraction policy may invalidate correspondence. Cache reuse must follow explicit dependencies, not merely identical pattern names.

The economic hypothesis is that upstream localization and filtering make richer Phase 3 computation affordable. Measure total pipeline cost, including indexing, maintenance, candidate expansion, cache misses and refinement requests. No speedup is asserted here.

## 13. Multiple patterns, curves and differential trees

Each target-candidate comparison can become a reusable result in a sparse comparison graph. Pattern-centric, curve-centric, occurrence-centric and method-centric scoring trees can organize these results without recomputing the underlying evidence. They are different views, not necessarily independent copies.

Historical residual distributions can help organize target patterns and occurrences into differential trees. Group summaries may support Mountain-Echo localization and low-cost exclusion. A group average is not a safe bound for every member; exact exclusion requires conservative bounds and compatible method versions. See [MCPMA-015](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md) and [MCPMA-016](MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md).

## 14. From scoring to growing comparison intelligence

The scoring tree is also a method-learning surface. Candidate methods can change local comparison functions, feature sets, correspondence policies, aggregation, weights, gates or computational order. Keep proposal, execution and verification distinct.

A proposed learning cycle is: collect errors and residuals; localize the responsible node; propose a controlled method variation; replay against fixed baselines; validate on independent cases; retain, reject or branch the method with provenance. Human review can remain mandatory for deployment.

An LLM may assist in proposing explanations or new comparison methods, but generated explanations are hypotheses, not evidence. The stable interface allows alternative scoring FIUs to compete without rewriting the entire pipeline. A learned weight vector is only one possible outcome; learning a new comparison structure or qualification method is a broader research objective.

## 15. Validation roadmap

Use three distinct validation planes:

| Plane | Tests | Measures |
|---|---|---|
| Mathematical | Translation, amplitude scaling, collision, missing evidence, alignment ambiguity | Expected identities, bound validity, qualification consistency |
| Engineering | Exact scan, edit-distance or DTW baselines, cascade ablation, cache reuse | Recall, precision, latency, candidate count, memory, false rejection |
| Market | Chronological replay with point-in-time data and independent evaluation | Outcome distributions, predictive metrics where defined, costs and uncertainty |

Include hard negatives with the same event sequence and Half-Magnitude, weak VIP insertions, missing mandatory events, and differing timing. Compare tree scoring against a flat weighted feature baseline using identical evidence. Evaluate correspondence independently where labeled alignments exist. Record false rejections at each upstream stage, not only accuracy among surviving candidates. Fit thresholds on training/validation periods and lock them before held-out testing. Account for overlapping occurrences and multiple comparisons.

Market recognition labels and future return labels must remain separate. A score of 0.8 is not an 80% probability of profit. See [BENCHMARK-DESIGN-AND-METRICS](../research/BENCHMARK-DESIGN-AND-METRICS.md) and [MARKET-VALIDATION-AND-BACKTEST-PROTOCOL](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md).

## 16. General structural comparison and open residuals

The architecture generalizes conceptually to generic container-to-container comparison: identify typed members, establish correspondence, compare compatible attributes and relations, organize evidence hierarchically, and return qualification with residuals. Calling paths, trajectory channels and other time series may benefit from the same separation of responsibilities, but their semantics, alignment constraints and evidence requirements differ.

Open questions include optimal correspondence under heterogeneous structures, calibrated uncertainty, learning tree topology without overfitting, avoiding duplicated evidence across branches, safe pruning under conditional aggregation, and routing missing-evidence requests to upstream FIUs. These are research openings, not solved capabilities.

For a hands-on exercise see [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md). For general unaligned matching see [EXT-001](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md).

## 17. Conclusion

Phase 3 completes the morphological matching responsibility of MCPMA-2027. Its essential contribution to the proposed architecture is not a particular weighted sum but the separation of correspondence, local comparison, evidence organization, and qualification. This separation enables interpretable decisions, targeted residual localization, controlled method evolution and reuse across structured objects.

The next paper, [MCPMA-010](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md), integrates the three phases and examines their computational economics. Subsequent papers address market impact and effectiveness separately. The mathematical identities in this paper are conditional derivations; all scoring policies, performance advantages and market applications remain subject to implementation and validation.
