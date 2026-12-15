# Market Curve Pattern Matching Algorithm 2027

## Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence

**Research series:** MCPMA-2027 · **Paper:** MCPMA-001 · **Version:** v0.1.0  
**Status:** Mathematical and engineering proposal; empirical validation pending.

![Proposed MCPMA-2027 architecture](../figures/Fig-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.png)

## Abstract

Given a target market curve pattern, how can a research system discover its occurrences across large collections of historical and streaming market curves, qualify their structural similarity, and investigate their subsequent market outcomes? This paper proposes a three-phase architecture that separates generic sequence localization, anchor-dependent geometric filtering, and fine structural matching. Phase 1 encodes Peak, Valley, Cliff, and Filler events into a searchable language using adjacent-point differences. Phase 2 establishes a triggering anchor and uses anchor-relative geometry, including a proposed Half-Magnitude statistic, to reject unsuitable candidates at low cost. Phase 3 compares corresponding structural members through a hierarchical scoring tree. A separate empirical evaluation layer investigates impact and effectiveness without equating morphological similarity with predictive validity. Dynamic filler qualification, dual differential trees, historical computation reuse, and counterexample-driven method learning provide paths toward a growing research system. The central engineering principle is to share underlying evidence while decoupling computational responsibilities and reference systems. The architecture is a testable proposal, not a demonstrated trading strategy or performance claim.

**Keywords:** market curve pattern matching, event language, VIP, adjacent delta, triggering anchor, Half-Magnitude, scoring tree, Structural Intelligence, method learning.

## 1. The practical problem

A market practitioner may recognize a recurring configuration of rallies, pullbacks, and a triggering movement. Visual inspection can suggest a hypothesis, but it cannot reliably enumerate occurrences across thousands of instruments and long histories. An engineer needs a reproducible definition of the configuration, a search procedure, a qualification rule, and a way to investigate what happened afterward.

The proposed system accepts one or more target patterns and market curves. It returns candidate intervals, triggering anchors, qualified occurrences, correspondence maps, similarity scores, evidence quality, residuals, and separately measured outcomes. “All occurrences” means all occurrences satisfying the declared search and qualification contract within the specified data universe; it is not a guarantee of exhaustive discovery under arbitrary heuristic filtering.

Three questions must remain distinct:

| Question | Research responsibility |
|---|---|
| Does this interval resemble the target? | Pattern recognition |
| What happened after the occurrence? | Market impact measurement |
| Does the relationship reproduce under independent conditions? | Effectiveness validation |

The third question cannot be answered by the first two alone.

## 2. A three-phase division of responsibility

A useful analogy is recognizing a melody: first identify a plausible sequence of notes, then compare its broader tonal configuration, and finally inspect finer details. The analogy illustrates progressive qualification, not a mathematical equivalence to music recognition.

| Phase | Representation | Responsibility | Output |
|---|---|---|---|
| 1 | Event language and adjacent deltas | High-recall localization | Candidate interval and anchor hypothesis |
| 2 | Triggering-anchor-relative frame | Low-cost geometric qualification | Pass, Reject, or Undetermined |
| 3 | Corresponding structural members | Fine similarity and residual analysis | Qualified occurrence or rejection |
| Evaluation | Time-qualified market evidence | Impact and effectiveness research | Outcome statistics and validation evidence |

The phases need not use the same metric. Each should perform the least expensive computation adequate for its responsibility and preserve evidence needed downstream. A phase may request additional evidence when its input is insufficient.

## 3. Market curves and event language

Represent a sampled curve as ordered observations `(t_i, y_i)`, with timestamps, price convention, instrument identifier, and provenance. A VIP (very important point, used here as a project term) is a qualified structural event, not necessarily every sample. The event vocabulary includes:

- **P — Peak:** a qualified local high.
- **V — Valley:** a qualified local low.
- **C — Cliff:** a qualified abrupt movement, potentially an interval with direction and duration.
- **F — Filler:** an event not required for a particular search perspective.

An event word provides a compact searchable symbol. Its associated CCC (project terminology for structured characteristic evidence) retains price, time, prominence, direction, duration, confidence, extraction settings, and provenance. A cliff may overlap point events; the extraction policy must specify ordering and overlap handling. An anchor is a role attached to an event, not necessarily a fifth event type.

Event extraction is perspective-dependent. Sampling frequency, smoothing, prominence thresholds, and confirmation rules must be versioned. Raw observations remain available even when their event representations change.

## 4. Reference decoupling: the mathematical foundation

### 4.1 Adjacent-point reference for generic search

For an ordered VIP sequence, define `d_i = y_i - y_(i-1)` for i ≥ 1. The reference moves with the sequence. This representation can be computed before any particular target occurrence or triggering anchor is known. It supports reusable indexing, incremental updates, and symbolic search.

### 4.2 Triggering-anchor reference for geometric qualification

Once a candidate anchor at index a is identified, define `g_i = y_i - y_a`. Time may likewise be expressed as `t_i - t_a`. All members now share a common origin. The representation is candidate-dependent and supports comparison of the overall frame relative to the triggering event.

### 4.3 Conversion and invariance

For i < a, `g_i = -sum(d_k, k=i+1..a)`; for i > a, `g_i = sum(d_k, k=a+1..i)`; and `g_a = 0`. With prefix sums or retained original prices, each difference is available in constant time. Both representations are invariant to additive price translation. Neither is invariant to multiplicative scaling without an additional normalization policy.

The two systems are mathematically compatible but serve different operational responsibilities. A common-anchor frame requires an anchor hypothesis; a generic adjacent-delta index does not. Other search architectures may enumerate anchors or use alternative invariant features. The proposal is not that adjacent deltas are the only possible search representation, but that this separation removes unnecessary candidate dependence from the chosen search engine.

**Progressive Reference Formation:** an upstream computation produces evidence that enables a downstream reference system. This converts a potential circular design dependency into a staged computation.

## 5. Phase 1 — Event sequence localization

Encode the target and searchable curves as event sequences with adjacent-delta attributes. Candidate generation may use inverted indexes, sequence postings, n-grams, or a merge-based search engine. The initial MVP should favor high recall over final geometric precision.

### Dynamic filler qualification

A low-quality VIP can interrupt an otherwise plausible sequence. Rather than immediately invoke unrestricted alignment, introduce a policy interface:

```cpp
bool isFiller(const EventWord& w, const SearchControlPlane& cp);
```

The engine may skip a qualified filler under a bounded policy. Prominence, confidence, local noise, event type, target perspective, and protected anchors can influence qualification. The original event is preserved; only its effective search role changes. Record the reason, policy version, and skipped evidence.

For example, a candidate `V P V P V P` may contain a weak internal `V P` pair. A policy can downgrade that pair to filler and expose a shorter effective sequence. This is not permission to erase arbitrary mismatches. Set limits on consecutive skips, total skips, elapsed time, and accumulated magnitude. Protect required events. Prequalification or bounded alternative alignments may be necessary when greedy matching would consume a weak same-type event instead of a stronger later event.

If effective adjacency changes after skipping, recompute the corresponding delta from retained endpoints or sum the intervening original deltas. Do not silently reuse an incompatible original edge delta.

A deterministic single scan of two fixed sequences with constant-cost qualification can be linear in their lengths; this is not a bound on the entire indexed search or on general unaligned matching.

## 6. Phase 2 — Triggering-anchor framing and Half-Magnitude

For a declared VIP set S with n > 0 members and anchor price y_a, define:

`H = y_a - (sum(y_i for i in S) / n) = -mean(g_i for i in S)`.

Half-Magnitude is the project name for this signed anchor-to-mean statistic; it is not necessarily half the peak-to-peak range. The anchor inclusion policy, VIP perspective, units, and normalization must be explicit.

Compare target and candidate using `D_H = abs(H_target - H_candidate)`. A simple policy passes if D_H ≤ τ and rejects otherwise, subject to evidence quality. Missing or ambiguous evidence may yield Undetermined and trigger further examination. A threshold is a heuristic unless the final qualification contract establishes it as a necessary condition.

For a fixed VIP set with cached sum and count, H requires constant-time arithmetic after the anchor is known. Dynamic selection, data access, and cache maintenance still have costs. Additional framing features may include upper/lower excursions, dispersion, duration, slope, or multi-scale summaries.

H is lossy: different shapes can have the same H. If one non-anchor member y_k is omitted while the anchor remains fixed, `H_new - H_old = (y_k - mean(S))/(n-1)` for n > 1. Extreme omitted members can cause substantial errors. This motivates explicit evidence qualification and false-rejection tests.

## 7. A canonical worked example

The following synthetic data will serve as a common teaching example. Times are illustrative equally spaced event indices; the final P carries the triggering-anchor role A.

| Event | Price | Adjacent delta | Anchor delta |
|---|---:|---:|---:|
| V0 | 100 | — | -15 |
| P1 | 110 | +10 | -5 |
| V2 | 103 | -7 | -12 |
| P3 | 112 | +9 | -3 |
| V4 | 106 | -6 | -9 |
| P5 / A | 115 | +9 | 0 |

For this example only, S includes all six events, including the anchor. The sum is 646, the mean is 107.6667, and H = 7.3333. Adding 50 to every price preserves both delta representations and H. Multiplying every price by two doubles them. A candidate with prices `[100, 109, 104, 112, 106, 115]` has the same sum and anchor, hence the same H, but differs locally. It demonstrates why Phase 2 cannot replace Phase 3.

A candidate whose internal weak events are downgraded may survive Phase 1; whether it survives Phase 2 depends on that phase's independently declared VIP policy. Phase 3 determines whether the remaining structural differences are acceptable.

## 8. Phase 3 — Pairwise structural scoring

Establish correspondence before scoring. For the aligned MVP, pair ordered events with compatible roles. Near-aligned extensions permit bounded insertions, deletions, and alternative correspondences. General alignment is a separate research problem.

A scoring tree may organize local comparisons into event structure, geometry, time structure, and optional market context. For a simple MVP, each node returns a normalized score s_j in [0,1] and a nonnegative weight w_j. A parent may compute `S = sum(w_j*s_j)/sum(w_j)` when the denominator is positive. Missing evidence must not be silently scored as perfect agreement. Explicit coverage, veto rules, and uncertainty handling are required. A similarity score is not a calibrated probability unless calibration has been demonstrated.

Return the correspondence map, local scores, aggregate score, evidence coverage, confidence status, residuals, and method version. Market context should remain distinguishable from morphology; subsequent outcomes must not enter an ex-ante recognition score.

Residuals are not merely errors to discard. They are candidate evidence for improving extraction, qualification, alignment, or pattern definitions.

## 9. Missing VIPs and bounded generalization

Liquid, regularly sampled market data may be a favorable starting domain for aligned matching, but this is an empirical assumption. Complete observations do not guarantee complete event recognition. Gaps, halts, threshold effects, and granularity changes remain relevant.

Distinguish observation missing, recognition missing, perspective missing, and genuine structural absence. These require different responses: obtain evidence, re-extract locally, switch perspective, or accept a structural difference. Unknown causes may require competing hypotheses. Dynamic filler qualification addresses surplus or low-quality recognized events, not genuinely absent observations.

The initial implementation should support aligned matching and bounded near-aligned cases. General unaligned time series intelligence is reserved for extensions. Phase 1 must expose a route for uncertain candidates if later stages are expected to investigate missing evidence.

## 10. Market impact and effectiveness

For each qualified occurrence, record the event time, confirmation time, and earliest decision-available time. A peak or valley may require later observations for confirmation. Historical replay must not make that information available prematurely.

Possible outcome measures include forward returns, benchmark-relative returns, maximum favorable and adverse excursion, time to threshold, and persistence. Specify the horizon and price convention before evaluation. Adjust for corporate actions where appropriate and address survivorship bias, missing data, overlapping occurrences, liquidity, transaction costs, and multiple testing.

Use time-separated training, validation, and test periods, with appropriate purging or embargo when outcome windows overlap. Compare with meaningful baselines. Market impact in this paper denotes measured subsequent outcomes or associations, not established causal effects.

Per-event interference may motivate conditional variants: similar shapes around different economic events may have different outcomes. A branch should be supported by sufficient evidence and independent validation, not merely by a favorable retrospective subgroup.

## 11. Multiple patterns, curves, and historical computation reuse

A sparse pattern-occurrence relation can support pattern-centric, curve-centric, occurrence-centric, event-centric, and method-centric views. A scoring tree of scoring trees is a useful hierarchical view, not a requirement to duplicate every pairwise result. Shared identifiers and versioned evidence allow reuse.

Two proposed differential trees organize target patterns and historical occurrences respectively. Group-level summaries support Mountain-Echo Search: Calling, Echoing, Grouping, and selective drill-down. For example, if a group has a valid H interval [L,U] under a common framing policy, and this interval does not intersect [H_target-τ,H_target+τ], the group can be excluded from that H condition. This is safe for that condition only; it guarantees final-match exclusion only when the condition is necessary for final qualification. Stale summaries, incompatible normalization, and unknown members require conservative handling.

Incremental updates should invalidate affected summaries and cached results. Worst-case search may still require individual comparisons. Performance gains must be measured against indexing and maintenance overhead.

## 12. Computational economics

A simplified model with N initial candidate units, average phase costs c1, c2, c3, and conditional retention fractions r1, r2 gives:

`C_cascade = N*c1 + N*r1*c2 + N*r1*r2*c3`.

Direct fine matching costs approximately `N*c3` under comparable candidate definitions. For N = 100,000, c1 = 1, c2 = 5, c3 = 100, r1 = 0.10, r2 = 0.20, the modeled costs are 350,000 versus 10,000,000 units, or about 28.57 times lower modeled cost. These are hypothetical arithmetic values, not measured speedups. Index construction, retrieval, parallelism, maintenance, and quality differences are omitted. Candidate recall and final accuracy must be held comparable when evaluating efficiency.

## 13. From search to growing method intelligence

A fixed search system executes existing methods. A growing system additionally proposes, executes, validates, and revises methods. These responsibilities should remain separable. Phase-specific control planes and Flow Intelligence Unit (FIU) interfaces allow independent evolution of extraction, filler qualification, framing, scoring, and organization.

A proposed learning loop is:

1. Preserve qualified occurrences, rejected candidates, residuals, and counterexamples.
2. Localize the responsible phase or uncertain evidence.
3. Propose bounded changes to a pattern, method, or perspective.
4. Execute controlled comparisons against the current version.
5. Validate on independent evidence and promote, reject, or branch the proposal.
6. Preserve lineage and enable rollback.

The system may eventually discover new patterns rather than only search for supplied targets. This is a research direction, not an implemented autonomous capability.

Publicly described systematic investment research, including Ray Dalio's emphasis on historical cases and explicit principles, provides a useful future comparison for method formation. Bridgewater's actual proprietary algorithms are not established by this analogy. A future study should examine public primary sources and distinguish human-led principle formation, computerized execution, and AI-assisted method learning. The present project focuses first on curve geometry, not macroeconomic mechanism inference.

## 14. Engineering interfaces and MVP roadmap

```text
localize(target, curve_index, search_settings) -> candidates
qualifyFrame(target, candidate, frame_settings) -> filter_result
fineMatch(target, candidate, match_settings) -> match_result
evaluate(occurrences, time_qualified_data, protocol) -> evidence_report
```

These are proposed interfaces. Shared evidence should be immutable or versioned; phase settings, rejection reasons, and method versions should accompany outputs.

| Milestone | Deliverable | Acceptance focus |
|---|---|---|
| MVP-0 | Synthetic data and mathematical primitives | Exact transformations and hand-calculated results |
| MVP-1 | Event extraction, encoding, merge search, filler plugin | Localization recall and candidate expansion |
| MVP-2 | Anchor frame and H filter | Rejection rate and false rejection |
| MVP-3 | Correspondence and scoring tree | End-to-end structural correctness |
| MVP-4 | Multi-curve research and outcome evaluation | Independent market evidence |
| MVP-5 | Dual trees, reuse, method learning | Measured scaling and controlled improvement |

Prioritize MVP-0 through MVP-3 before implementing the more ambitious growing architecture.

## 15. Validation and comparison

Maintain three independent benchmark planes: mathematical correctness on synthetic ground truth; computational performance on controlled workloads; and empirical market effectiveness on time-separated data. Compare against direct matching, relevant DTW variants, symbolic sequence methods such as SAX, and Matrix Profile approaches where their task definitions are comparable. Conduct ablations of dynamic filler qualification, H filtering, scoring components, and group-level pruning. Measure recall, precision, false rejection, latency, memory, and maintenance cost. A formal literature comparison is required before asserting novelty or superiority.

| Claim | Evidence status |
|---|---|
| Delta conversion and additive translation invariance | Mathematical derivation |
| H collision and missing-member sensitivity | Mathematical derivation / synthetic example |
| Dynamic filler improves localization quality | Testable hypothesis |
| Three-phase architecture improves cost at comparable quality | Testable hypothesis |
| Dual trees improve large-scale search | Testable hypothesis |
| Qualified patterns predict market outcomes | Unestablished; requires independent empirical evidence |

## 16. Reading and implementation paths

Market practitioners may proceed to [MCPMA-002](MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md), [MCPMA-003](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md), and [EX-001](../examples/EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md), then study [MCPMA-011](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md) and [MCPMA-012](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md).

Engineers may proceed to [MCPMA-004](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md), [MCPMA-005](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md), [MCPMA-006](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [MCPMA-007](MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md), [MCPMA-008](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md), [MCPMA-009](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md), and [MCPMA-010](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md). The [pipeline specification](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md) and [end-to-end lab](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md) are intended implementation entry points.

Related project directions include MI-SESI (market informetrics), MCN-MLP (curve normalization), LMSI (event language), CICWE (encoding cooperation), TCI (trajectory geometry), MES-SI (Mountain-Echo), DGML-IFL (counterexample-driven method learning), FIU (flow intelligence units), NCII (conditional inheritance), GSTFI (structural scoring and interfaces), and SI-CARO (research synthesis). These are conceptual research connections, not independent validation of this architecture.

See the planned [claims register](../research/CLAIMS-AND-EVIDENCE.md), [benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md), [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [relay invitation](../RELAY-INVITATION.md). Repository-relative links and the figure reference are reserved for companion assets in the planned release; they may not resolve during staged generation.

## 17. Conclusion

MCPMA-2027 proposes an engineering route from searchable market event sequences to anchor-based geometric qualification and fine structural matching, followed by independent market research. Its central contribution is a proposed organization of mathematical and computational responsibilities rather than a claim that any individual primitive is unprecedented.

**Share the underlying evidence, decouple the reference systems, qualify progressively, and learn from residuals.**

The immediate objective is a transparent, reproducible matching MVP. The longer-term objective is an open research system in which practitioners contribute patterns and counterexamples, engineers contribute methods and implementations, and independent researchers qualify the evidence. Market profitability, computational superiority, and autonomous method growth remain questions for validation.
