# EXT-001 — From Aligned Market Curve Matching to General Unaligned Time-Series Intelligence

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Date:** 2026-12-15  
**Status:** Research extension; proposed architecture and analytical examples, not an empirically validated implementation.

## Abstract

MCPMA-2027 decomposes curve matching into symbolic localization, anchor-based geometric filtering, and structural fine matching. Its initial market-oriented implementation deliberately favors aligned or near-aligned event sequences. General time series, however, may contain missing observations, extra events, inconsistent sampling, different temporal scales, uncertain anchors, and ambiguous structural correspondences. This extension proposes a progressive transition from aligned matching to general unaligned time-series intelligence without abandoning the computational economics of the original architecture. It introduces correspondence hypotheses, explicit evidence coverage, conditional inheritance, bounded structural alignment, and residual-driven responsibility routing. The central research hypothesis is that much of the complexity of unaligned matching can be distributed across specialized computational responsibilities rather than concentrated in a universal alignment algorithm.

**Keywords:** unaligned time series, VIP, Event Language, correspondence, dynamic filler, weak evidence, progressive reference formation, Structural Intelligence, FIU, method learning.

## 1. Motivation and scope

The initial stock-market MVP benefits from a comparatively standardized observation environment: a declared trading calendar, consistent sampling rules, common price units, and a fixed VIP extraction Perspective. These conditions motivate testing a simple correspondence model first. They do not establish that missing VIPs are rare in actual market data. Trading halts, gaps, illiquidity, corporate actions, and threshold-sensitive recognition can all invalidate that assumption.

General time series extend the problem substantially. A sensor may stop reporting; a geological survey may sample irregularly; a robot may lose visibility of a landmark; an industrial process may skip an optional operation. Two series may express similar underlying processes without having the same observed event sequence.

A complete observation sequence is not necessarily a complete structural recognition sequence. Conversely, an incomplete observation sequence does not prove that an underlying structural event is absent.

The extension preserves the original market MVP as a specialized, efficient case. It does not require every market search to execute a general-purpose alignment procedure.

## 2. Three levels of correspondence intelligence

| Level | Correspondence contract | Typical computational method | Research status |
|---|---|---|---|
| L1 — Aligned | Fixed one-to-one ordered VIP correspondence | Merge search, fixed frame, pairwise scoring | Core MVP design |
| L2 — Near-aligned | Limited insertions, deletions, timing distortion or granularity differences | Dynamic filler qualification, bounded edit alignment | Controlled extension |
| L3 — General unaligned | Partial, uncertain, one-to-many or many-to-one correspondence | Multiple hypotheses, constrained alignment, evidence routing | Open research |

These levels describe computational contracts, not intrinsic properties of a domain. A market window may require L3; a carefully instrumented industrial process may qualify for L1.

Promotion to a more expensive level should be justified by unresolved evidence, expected value of additional computation, or a declared coverage requirement. Failure under L1 does not prove failure under L2 or L3.

![Aligned, near-aligned and general unaligned matching](../figures/Fig-019-Aligned-Near-Aligned-and-General-Unaligned-Matching.png)

## 3. Evidence and structural representation

Represent a time series as a versioned collection of observations:

`Observation = (id, event_time, available_at, value, unit, quality, source, revision)`

A VIP is a derived structural object rather than a raw sample:

`VIP = (id, type, support_interval, representative_time, value_CCC, recognition_evidence, perspective_id, method_version)`

The Event Language retains P (Peak), V (Valley), C (Cliff), and F (Filler). A cliff may occupy an interval, while a peak or valley has a representative point. Anchor is a role, not an additional event type. Missing evidence is represented by a separate state, not silently encoded as F.

Keep raw observations, recognized events, effective search tokens, frame membership, and correspondence as separate versioned views. This allows an upstream re-extraction to revise recognition without rewriting the original evidence.

For multivariate series, each channel additionally requires its own units, availability, normalization, and synchronization contract. A joint event may reference several channels without implying that they were observed simultaneously.

## 4. Taxonomy of unalignment

| Residual | Meaning | Initial responsibility |
|---|---|---|
| Observation Missing | Required raw evidence unavailable | Evidence acquisition or bounded inference |
| Recognition Missing | Evidence exists but extraction failed | Local VIP re-extraction |
| Perspective Missing | Event not qualified at current scale or threshold | Alternative Perspective |
| Structural Missing | Evidence supports actual absence under a specified structural contract | Gap-aware correspondence |
| Extra VIP | Additional recognized event | Filler qualification or explicit insertion |
| Temporal Distortion | Similar events at different relative times | Temporal correspondence |
| Granularity Difference | One event corresponds to a sequence or vice versa | Hierarchical correspondence |
| Anchor Ambiguity | Multiple plausible reference points | Anchor hypothesis qualification |

These are diagnostic hypotheses, not labels that can always be determined from a single mismatch. Multiple explanations may coexist. Structural absence requires positive evidence of adequate observation and recognition coverage. An unknown cause must remain unknown until qualified.

Detailed Missing VIP diagnosis and routing are reserved for [EXT-002](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

## 5. Phase 1 — Localization before full alignment

The symbolic search engine should retain its fast aligned path. Under a near-aligned contract, a versioned Control Plane may qualify low-importance events as effective fillers through `isFiller(w, cp)`. Original event identity, type, quality and downgrade reason remain available.

For example, a candidate sequence `P V P V P V P` with weak middle events at positions 2 and 3 (zero-based) may become `P V F F P V P`, yielding effective sequence `P V P V P`. This is a change of search qualification, not deletion of observations.

Protected anchors, mandatory events, hard observation boundaries and filler budgets constrain the transformation. Recompute adjacent deltas between retained members rather than retaining stale local differences.

A truly missing target event cannot be recovered merely by skipping extra candidate events. To support such cases, Phase 1 may generate candidates using bounded edit search, compatible subsequence seeds, or alternative Perspective indexes. Each method must declare its coverage contract. Heuristic seed failure is not a certified rejection of every possible correspondence.

The deterministic merge fast path is linear in the lengths scanned for one attempt when qualification has constant cost. General edit alignment has quadratic worst-case table size in the two sequence lengths. Neither statement establishes end-to-end search complexity across all windows.

## 6. Phase 2 — Progressive reference formation and uncertain frames

Phase 1 uses adjacent-event deltas, which can be prepared before the triggering anchor is known. Phase 2 uses a qualified anchor to establish a shared local coordinate system:

$$d_i=y_i-y_{i-1},\qquad D_i=y_i-y_a.$$

For a fixed frame of n members with equal weights:

$$H=y_a-\frac{1}{n}\sum_i y_i=-\frac{1}{n}\sum_i D_i.$$

The anchor, frame membership, normalization and evidence cutoff must be explicit. An unresolved anchor may generate several candidate frames, each with a separate hypothesis identity. No frame may silently use future evidence in a point-in-time application.

### 6.1 Missing-member sensitivity

If a non-anchor member k is removed from a frame with n > 1, while the anchor remains unchanged, then

$$H'-H=\frac{y_k-\bar y}{n-1}.$$

For the canonical six-member manually designated frame `[100,110,103,112,106,115]`, with terminal anchor 115 and anchor inclusion, H = 22/3. Removing the member 100 yields H' = 29/5 = 5.8, a change of -23/15. This is an algebraic example, not an automatically extracted VIP sequence.

If the missing member is instead known to lie in [99,101] and remains a member of the six-position frame, H lies in [43/6,45/6]. The interval expresses bounded uncertainty rather than a recovered observation.

### 6.2 Qualification under uncertainty

For H intervals [a,b] and [c,d], define

$$d_{min}=\max(0,a-d,c-b),\qquad d_{max}=\max(|a-d|,|b-c|).$$

For a tolerance tau, the H condition is certainly satisfied if d_max <= tau, certainly violated if d_min > tau, and otherwise unresolved. A violation of this condition alone is not necessarily a safe rejection of final structural matching.

The original aligned score certificate requires compatible fixed correspondence and weights. If admissible correspondences change membership, weighting or normalization, the certificate must be rederived or disabled. A safe rejection of all hypotheses requires a valid exclusion for every admissible hypothesis, including any unresolved search frontier. Otherwise forward or retain unresolved status.

## 7. Phase 3 — Correspondence as an explicit computational object

For ordered event sets T and C, define a correspondence hypothesis A as an ordered collection of matched member groups and explicit unmatched members. An L1 hypothesis contains only one-to-one pairs. L2 allows bounded gaps. L3 may include one-to-many and many-to-one blocks.

Every hypothesis records:

- Member IDs, matched groups, unmatched members and anchor mapping.
- Type compatibility, temporal order, allowable time distortion and gap penalties.
- Evidence coverage, inferred versus observed status, and residual explanations.
- Method and Perspective versions, score contract, search completeness and resource usage.

The baseline L2 alignment may use the recurrence

$$F(i,j)=\min\{F(i-1,j-1)+c_{ij},F(i-1,j)+g_T(i),F(i,j-1)+g_C(j)\}.$$

Set F(0,0)=0 and initialize boundaries by cumulative gap costs. Incompatible matches or prohibited gaps receive infinite cost. All costs must be nonnegative and defined before execution. Protected roles cannot be skipped. Backtracking returns the correspondence, not merely its cost.

L3 can add bounded block transitions (r,s), with explicit aggregation and penalties. A block must preserve domain semantics; combining two physical events is not justified simply because it reduces numerical distance. Bound block size, gap length and search frontier. If a beam or budget truncates alternatives, report partial coverage.

Dynamic time warping (DTW) is an established alternative for temporal alignment. Constrained warping and step patterns provide useful baselines for the proposed temporal correspondence component [1]. The proposed architecture does not claim to invent alignment or replace DTW universally.

## 8. Scoring, coverage and weak evidence

Retain the separation between Event Structure, Geometric Structure, Temporal Structure and domain Context. The first three may form a morphology score; context and outcome evaluation remain separate unless a new score contract explicitly incorporates them.

For fixed normalized nonnegative leaf weights w_j and observed scores q_j in [0,1], let L be the weighted sum over observed leaves and c the observed weight. Then

$$Q\in[L,L+1-c].$$

For example, a leaf of weight 0.7 with score 0.9 and an unknown leaf of weight 0.3 gives [0.63,0.93]. At threshold 0.8, qualification remains unresolved. Renormalizing only observed leaves to report 0.9 would conceal the missing evidence.

For a complete fixed hypothesis, PASS requires the score and mandatory gates to qualify; REJECT requires sufficient contrary evidence; otherwise UNRESOLVED. Across multiple admissible hypotheses under an existential match contract, one qualified witness is sufficient for PASS, but REJECT requires complete exclusion of all hypotheses. A reported best score is not necessarily globally optimal if search is incomplete.

NCII-style conditional inheritance can propose a missing correspondence from neighboring evidence, historical cases or another Perspective. Inferred evidence must retain its provenance and uncertainty. It must not be promoted to observed evidence by repetition or agreement alone.

## 9. Bottom-Up correspondence fixture

Use abstract manually labeled VIPs with anchor role on the last P:

| Object | Ordered tokens | Intended experiment |
|---|---|---|
| T | P V P V P* | Reference |
| A | P V P V P* | L1 exact |
| B | P V P V P V P* | L2 weak extra pair |
| C | P V V P* | Missing middle P hypothesis |
| D | P V P* | Larger structural gap |
| E | P V P V P? | Anchor unresolved |

B can qualify for the merge fast path only if the extra P,V pair is legitimately downgraded under the declared policy. C may require a target-side gap or upstream re-extraction. D must not be accepted solely because its shorter subsequence matches. E must preserve unresolved anchor evidence.

The following executable illustration computes token edit distance with unit costs. It deliberately does not implement the complete correspondence contract, anchor qualification or morphology scoring.

```python
from fractions import Fraction as F

def edit_distance(a, b):
    row = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        nxt = [i]
        for j, y in enumerate(b, 1):
            nxt.append(min(row[j] + 1, nxt[j-1] + 1,
                           row[j-1] + (x != y)))
        row = nxt
    return row[-1]

assert edit_distance('PVPVP', 'PVPVP') == 0
assert edit_distance('PVPVP', 'PVPVPVP') == 2
assert edit_distance('PVPVP', 'PVVP') == 1
assert edit_distance('PVPVP', 'PVP') == 2

y = [100, 110, 103, 112, 106, 115]
h = F(y[-1]) - F(sum(y), len(y))
h_removed = F(y[-1]) - F(sum(y[1:]), len(y)-1)
assert h == F(22, 3)
assert h_removed - h == F(-23, 15)
assert (F(115)-F(sum(y)-1,6), F(115)-F(sum(y)+1,6)) == (F(45,6), F(43,6))
print('All illustrative assertions passed.')
```

## 10. Residual-driven responsibility routing

A downstream FIU may discover a residual that an upstream FIU is better positioned to resolve. The downstream unit should return a bounded request rather than recompute the entire pipeline.

| Residual | Calling target | Expected Echo |
|---|---|---|
| Missing observation | Data evidence FIU | New evidence, bound or unavailable status |
| Unrecognized event | VIP extraction FIU | Local revised recognition |
| Scale mismatch | Perspective FIU | Alternative qualified event view |
| Ambiguous anchor | Anchor FIU | Ranked or bounded hypotheses |
| Unresolved alignment | Correspondence FIU | Refined map or frontier |
| Weak filter | Method proposal FIU | Candidate descriptor or revised bound |

Each request carries the affected interval, evidence IDs, hypothesis, budget, method revision and reason. Each Echo records its dependencies and availability. Repeated calls require a changed evidence state or explicit retry policy; otherwise terminate as unresolved. Local updates invalidate dependent frames, scores and group certificates, not unrelated raw evidence.

This creates a controlled feedback path from fine matching to localization and framing. It does not authorize unrestricted recursive search.

## 11. Computational economics and progressive escalation

Let N be the number of candidate attempts, c1 the fast-path cost, r2 the fraction escalated to bounded alignment, c2 its incremental cost, r3 the conditional fraction escalated further, and c3 the incremental general-alignment cost. A simplified model is

$$C=Nc_1+Nr_2c_2+Nr_2r_3c_3+B+M,$$

where B and M include preparation and maintenance. For illustrative values N=10000, c1=1, r2=0.1, c2=20, r3=0.2, c3=200, and B+M=5000, the cost is 75000 units. Running the general stage alone at 200 units for every attempt would cost 2000000 units, excluding its own preparation. This is a hypothetical cost comparison, not a benchmark or proof of equal coverage.

Escalation policies must be evaluated against a common exhaustive reference on small fixtures. Track localization recall, correspondence quality, unresolved fraction, false exclusions, candidate expansion, latency, memory, and evidence recovery cost. An apparently cheap method that loses qualified matches is not equivalent to an exhaustive method.

## 12. Cross-domain transfer and limits

| Domain | Typical unalignment | Domain-specific constraint |
|---|---|---|
| Market curves | Missing bars, threshold-sensitive VIPs | Point-in-time availability, market calendar |
| Robotics | Occlusion, variable execution speed | Physical feasibility and safety |
| Geological observations | Sparse spatial sampling, uncertain boundaries | Spatial support and geological consistency |
| Industrial processes | Optional steps, sensor dropout | Process dependencies and mandatory operations |
| Physiological signals | Artifacts, irregular timing | Clinical context and measurement validity |

The transferable resource is the architecture of evidence qualification, reference formation, correspondence and residual routing. Domain-specific event semantics, score scales and validation criteria must be relearned or independently qualified. Curve similarity alone establishes neither shared causal mechanism nor practical effectiveness.

## 13. Research hypotheses and validation roadmap

| ID | Testable hypothesis | Proposed experiment |
|---|---|---|
| H1 | L1 fast path handles a substantial share of selected market windows | Measure alignment class distribution across instruments and sampling scales |
| H2 | Dynamic filler qualification improves near-aligned localization recall at controlled candidate cost | Inject weak extra VIPs and compare strict, filler and edit search |
| H3 | Local evidence routing resolves some missing VIPs more cheaply than full reprocessing | Inject recognition and observation faults separately |
| H4 | Interval frames reduce false exclusion under bounded missing evidence | Compare point estimates, interval filtering and exhaustive scoring |
| H5 | Progressive escalation reduces cost at equivalent coverage | Compare L1/L2/L3 cascade with exhaustive alignment |
| H6 | Conditional inheritance improves correspondence proposals without overstating certainty | Hold out structural families and audit inferred evidence |

Use synthetic transformations with known correspondence first, then independently labeled real sequences. Separate observation dropout from actual event deletion. Vary noise, sampling, temporal warp, anchor ambiguity and structural granularity independently. Report failure cases and confidence intervals; use chronological partitions where temporal prediction is involved.

Suggested progression: G0 fixed aligned fixture; G1 dynamic filler; G2 bounded gap alignment; G3 uncertain frames and local routing; G4 block correspondence and multiple hypotheses; G5 independently qualified method learning. These are proposed milestones, not completed implementation claims.

## 14. Integration with the MCPMA-2027 research system

- [MCPMA-004](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md): progressive computational responsibility.
- [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) and [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md): localization and dynamic filler.
- [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) and [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md): bounds and structural scoring.
- [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md), and [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md): controlled examples and residual-driven method evolution.
- [EXT-002](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md), [EXT-003](EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md), and [EXT-006](EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md): complementary research extensions.

The wider SI research connections include LMSI (Event Language), NCII (conditional inheritance), FIU (recursive computational responsibility), DGML-IFL (counterexample-driven method learning), TCI (trajectory structures), and GSTFI (stable interfaces and adaptive structural methods). These are conceptual connections, not evidence of implemented interoperability.

## 15. Open residuals and Relay invitation

The most important unresolved problems are how to establish admissible correspondence families, derive safe bounds across variable membership, diagnose missing-event causes, calibrate evidence confidence, and control hypothesis proliferation. Additional questions concern multivariate synchronization, streaming revisions, group-level pruning under uncertain frames, and independent validation of learned escalation policies.

Relay contributors are invited to supply small counterexample fixtures, reference alignments, domain-specific event schemas, and reproducible cost/coverage experiments. Preserve original evidence, method versions, failed hypotheses and negative results. A successful extension should demonstrate a qualified improvement under an explicit contract, not simply a more flexible matching result.

## Conclusion

Aligned market curve matching is a useful engineering starting point, not a universal assumption about time series. General unaligned intelligence can grow through progressively qualified localization, reference formation, correspondence, evidence recovery and method learning.

> Do not concentrate every structural uncertainty in a single matching algorithm. Localize the uncertainty, assign it to the appropriate computational responsibility, and preserve the evidence required for subsequent qualification and growth.

## Reference

[1] Giorgino, T. (2009). *Computing and Visualizing Dynamic Time Warping Alignments in R: The dtw Package*. Journal of Statistical Software, 31(7). https://doi.org/10.18637/jss.v031.i07. Supporting package documentation: https://cran.csiro.au/web/packages/dtw/vignettes/dtw.pdf . Used as background for constrained alignment; a comprehensive related-work review is reserved for the research baseline document.
