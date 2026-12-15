# MCPMA-007 — Triggering-Anchor-Based Delta Curve and Framing

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed mathematical and engineering design; empirical validation pending  
**Audience:** Market practitioners, quantitative researchers and model engineers

![Triggering-anchor-based VIP framing](../figures/Fig-008-Triggering-Anchor-Based-VIP-Framing.png)

*Figure 8. Candidate localization establishes a triggering-anchor hypothesis; Phase 2 uses that reference to construct a comparable VIP frame. The figure is a planned architecture illustration, not an experimental result.*

## Abstract

A market pattern may recur at a different price level, at a different time, and with different local fluctuations. Comparing absolute prices is therefore often inappropriate. Yet the reference needed to compare the geometry of two occurrences is not necessarily available when a generic search begins. MCPMA-2027 resolves this engineering tension through multi-phase computational responsibility. Phase 1 searches an event language using reusable local evidence, including adjacent price differences. Phase 2 receives localized candidates and establishes a candidate-specific coordinate frame around a designated triggering anchor. Phase 3 performs detailed structural correspondence and qualification.

This paper defines the anchor-relative Delta Curve, the construction of a VIP frame, the relationship between adjacent and anchor-relative differences, and the signed Half-Magnitude statistic. It specifies membership, normalization, timing, uncertainty, provenance and computational interfaces. The proposed frame is a low-cost geometric representation rather than a complete description of pattern identity or a predictor of market returns. Its value must be established through controlled comparisons and chronological market replay.

## 1. The practical problem

A practitioner may recognize a sequence of peaks and valleys in two stocks even when one trades at 100 and the other at 150. A model engineer needs to express that recognition in reproducible coordinates. Simply subtracting the first price in every arbitrary window is possible, but the first sample may not have the same structural role in each occurrence. A designated triggering event offers a meaningful common reference when the pattern definition and localization evidence support it.

The triggering anchor is the event relative to which the pattern is framed. It may be a final peak, a valley, a breakout event or another explicitly designated structural role. The word *triggering* does not imply a profitable trading signal, a causal mechanism or immediate tradability. The anchor need not be the highest price, the last event, or even a Peak or Valley.

For the initial MVP, use a single protected, observed anchor with an explicit correspondence to the target anchor. More complicated anchor hypotheses remain an extension.

## 2. Progressive reference formation

The target pattern can carry its anchor before a query begins. A candidate's corresponding anchor may become identifiable only after Phase 1 localizes the event sequence. This difference in reference availability motivates the following division of responsibility:

| Phase | Representation | Responsibility | Output |
|---|---|---|---|
| 1 | Event words and adjacent deltas | High-recall localization | Candidate interval and anchor hypotheses |
| 2 | Anchor-relative coordinates and VIP frame | Low-cost geometric qualification | Frame, statistics, qualification and residuals |
| 3 | Corresponding events and structural scoring tree | Fine matching | Similarity, correspondence and confidence |
| Evaluation | Chronologically available market observations | Impact and effectiveness assessment | Independent empirical evidence |

Phase 2 does not require Phase 1 to solve all correspondence problems. It requires enough evidence to construct one or more admissible anchor hypotheses. This is Progressive Reference Formation: an upstream computation produces the reference needed by a downstream computation.

The two representations are mathematically convertible. Their separation is an architectural choice, not a mathematical impossibility of using either representation elsewhere. Alternative anchor-indexing approaches should remain benchmark candidates.

## 3. Mathematical definition of the anchor-relative Delta Curve

Let an ordered curve or event sequence contain observations `(t_i, y_i)`, where `t_i` is a timestamp and `y_i` is a price or a declared transformed price. Let `a` denote the anchor index.

Define the anchor-relative coordinates:

$$
X_i^{(a)}=t_i-t_a,\qquad D_i^{(a)}=y_i-y_a.
$$

The anchor maps to `(0,0)`. Events before it have negative relative time; events after it have positive relative time. The latter must not be used in a decision-time frame unless they are already available at that decision time.

The Delta Curve is the ordered collection of these coordinates together with event identities and associated CCC evidence. It is not merely a sequence of adjacent differences. The original curve remains recoverable if the anchor coordinates and all corresponding relative coordinates are retained. A selected VIP frame, however, cannot generally reconstruct omitted raw samples.

A common translation of all prices or timestamps leaves the respective relative coordinates unchanged. Scaling price or time changes the coordinates proportionally unless a corresponding normalization is applied.

## 4. Transformation from adjacent deltas

For adjacent observations in the same ordered sequence, define `d_i = y_i - y_(i-1)` for `i >= 1`. Let `P_0 = 0` and `P_i = sum(d_k, k=1,...,i)`.

$$
D_i^{(a)}=P_i-P_a.
$$

For `i < a`, this is the negative sum of the adjacent deltas from `i+1` through `a`; for `i > a`, it is the positive sum from `a+1` through `i`. The same identity applies to elapsed time differences.

The sequence must be identified: adjacent raw observations and adjacent extracted VIPs are not interchangeable index domains. If a Phase-1 projection skips an event, the effective adjacent delta equals the sum of the original transitions across that gap. It is not the original last transition alone.

Prefix differences permit constant-time recovery of an individual coordinate after preprocessing. Direct subtraction from retained original prices is equally valid and often simpler. Neither method makes construction of an arbitrary frame of N events constant-time.

## 5. From a Delta Curve to a VIP frame

A VIP frame is a policy-qualified selection of events represented in the anchor-relative coordinate system. A useful engineering definition is:

`Frame = (anchor, members, coordinates, aggregates, perspective, policy, provenance, availability)`.

Members may include Peak, Valley, Cliff representative points and other explicitly qualified events. Filler is an operational qualification, not necessarily a physical absence. A Cliff may be an interval: the frame policy must select its start, end, or another reproducible representative, or retain interval attributes separately. Counting both endpoints as independent frame members changes the statistic and must be explicitly declared.

The MVP uses an ordered set of unique representative event IDs with equal weight. It includes the anchor in the canonical example. A production policy may exclude it, but target and candidate must use the same convention or an explicitly qualified conversion. Empty frames are invalid; an anchor-only frame is geometrically uninformative even though its Half-Magnitude is zero.

The frame is not required to have exactly the same number of members as the target in every future implementation. However, differences in membership and density can alter the statistic independently of genuine shape differences. The aligned MVP should require compatible membership semantics and route significant discrepancies to an uncertainty or correspondence handler.

## 6. Canonical worked example

Consider the six illustrative VIP representatives used throughout the project. Times are synthetic units, not actual trading timestamps. The final event is the designated anchor.

| Index | Time | Price | Adjacent delta | Relative time | Anchor delta |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 100 | — | -5 | -15 |
| 1 | 1 | 110 | +10 | -4 | -5 |
| 2 | 2 | 103 | -7 | -3 | -12 |
| 3 | 3 | 112 | +9 | -2 | -3 |
| 4 | 4 | 106 | -6 | -1 | -9 |
| 5 | 5 | 115 | +9 | 0 | 0 |

All six representatives are included. Their sum is 646 and their mean is 646/6 = 107.6667. The signed Half-Magnitude is 115 - 646/6 = 22/3 = 7.3333.

Adding 50 to every price produces `[150,160,153,162,156,165]`. Its anchor-relative coordinates and Half-Magnitude are unchanged. Multiplying all prices by two doubles every price delta and H. Stretching all time intervals by two preserves the price coordinates but doubles the relative times. These are exact consequences of the definitions, not measured search performance.

Changing the anchor to index 3 while holding membership fixed produces H = 112 - 646/6 = 13/3. This is a different reference hypothesis, not a change in the original observations.

## 7. Half-Magnitude as a frame statistic

For a nonempty member set S of size N, define:

$$
\mu_S=\frac{1}{N}\sum_{i\in S}y_i,\qquad H_S=y_a-\mu_S=-\frac{1}{N}\sum_{i\in S}D_i^{(a)}.
$$

Half-Magnitude measures the signed displacement of the anchor from the mean of the selected representatives. Despite its project name, it is not generally half the price range, half the maximum excursion, or the average absolute deviation. A valley anchor may yield negative H. If the anchor is excluded from the canonical frame, H becomes 44/5 = 8.8, illustrating the importance of membership conventions.

For compatible target and candidate frames, the proposed low-cost residual is `abs(H_target - H_candidate)`. A threshold can be applied in Phase 2. The detailed filtering algorithm, threshold qualification and collision analysis are developed in [MCPMA-008](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md).

For example, `[100,109,104,112,106,115]` has the same anchor and sum as the canonical target. Its H is identical although its local shape differs. Passing the filter is not a proof of structural equivalence.

## 8. Framing perspectives and normalization

Different market tasks require different notions of equivalence. Absolute price differences are useful when absolute movement matters. Relative or volatility-normalized coordinates may be preferable when comparing instruments with very different price levels or risk scales.

| Perspective | Vertical coordinate | Conditions |
|---|---|---|
| Absolute | `y_i - y_a` | Comparable price units and adjustment conventions |
| Anchor-relative return | `(y_i - y_a)/y_a` | Nonzero anchor; normally positive equity prices |
| Log-price | `log(y_i) - log(y_a)` | Strictly positive prices |
| Volatility-normalized | `(y_i - y_a)/s` | Positive, declared price-unit scale s |

For the canonical example, the anchor-relative return frame has H = (22/3)/115 = 0.063768 approximately, or 6.3768%. This is a normalized geometric statistic, not a realized investment return. Log-price H is the anchor log-price minus the mean log-price, not the logarithm of the absolute-price H.

Horizontal framing may use elapsed clock time, trading-session time, event index or a declared duration scale. A normalized time coordinate can hide economically meaningful differences in duration, so retain original timestamps and duration CCC. Use only information available at the intended decision time to estimate scales. Zero or unavailable denominators yield an invalid or undetermined frame, not a silent zero.

A perspective defines what differences are meaningful; it should not be selected retrospectively to maximize a backtest result without accounting for model selection.

## 9. Frame membership and the dynamic filler boundary

Phase 1 may downgrade low-quality VIPs to Filler using its Control Plane. Phase 2 has an independent Frame Control Plane. A skipped event may still be informative for geometry, or it may be excluded under a separately qualified frame policy.

In the canonical example, excluding the representative at price 110 while retaining the anchor yields mean 536/5 = 107.2 and H = 7.8. This differs from 7.3333 even though the underlying curve is unchanged. A membership change is therefore a material computation change.

The frame builder should retain original event IDs, original and effective types, membership reasons, protected roles and policy versions. If a frame is reconstructed under a different policy, produce a new version rather than overwriting the original. The Phase-1 projection must not silently become the Phase-2 frame.

## 10. Anchor hypotheses and missing evidence

A candidate may have several plausible anchor correspondences. The initial MVP accepts a unique admissible anchor; ambiguous cases return `UNDETERMINED` or enter a bounded hypothesis queue. Each hypothesis receives its own frame and provenance. If Phase 3 revises the anchor, Phase 2 qualification must be repeated under the revised reference.

Missing VIPs can reflect observation missing, recognition missing, perspective missing or genuine structural absence. These require different remedies. A missing anchor must not be replaced with an arbitrary nearby point. A missing frame member must not be represented as zero.

For N > 1, removing a member with value x while keeping the anchor fixed changes H by `(x - mu_S)/(N-1)`. The effect can be large for small frames or extreme VIPs. If exactly one known member is missing and its price lies in a defensible interval [L,U], with observed sum A and observed count m, the completed H lies in `[y_a-(A+U)/(m+1), y_a-(A+L)/(m+1)]`. This bound assumes a fixed observed anchor and exactly one missing member. Unknown counts or uncertain anchors require additional hypotheses or wider justified bounds.

An upstream re-extraction request should carry the candidate interval, affected role, residual, perspective and computation budget. Preserve the original evidence and distinguish inferred values from observations. No reliable bound means no bound-based rejection.

## 11. Time, confirmation and market availability

A Peak may be identifiable only after subsequent observations establish a reversal. Its occurrence time and its confirmation time are different. Data ingestion latency and computation latency may delay decision availability further.

Every frame should record at least the anchor occurrence time, anchor confirmation time, latest member evidence availability time and frame decision-available time. The latter cannot precede the availability of any input used to construct the frame. Retrospective research frames can include later observations but must be labeled retrospective and excluded from earlier trading decisions.

Corporate actions, price adjustment revisions, missing bars, exchange calendars and trading halts also affect frame comparability. Historical replay should use point-in-time data and adjustment information where available. An ex-post corrected series must not be presented as information available in real time.

## 12. Engineering interface and construction algorithm

A proposed language-neutral interface is:

```text
buildFrame(candidate, anchorHypothesis, frameControlPlane, evidenceSnapshot)
    -> FrameResult
```

`FrameResult` contains status, frame ID, curve and pattern IDs, anchor ID, ordered member IDs, relative coordinates, aggregates, units, perspective ID, data and policy versions, evidence availability, residuals and reasons. Construction status is separate from filter qualification: a successfully constructed frame may subsequently fail a filter.

```text
validate candidate, evidence snapshot and policy compatibility
resolve anchor hypothesis; if unresolved, return UNDETERMINED
check anchor observation, role and availability
select eligible members using the frame policy
resolve representative points; deduplicate by declared identity
check membership, time bounds and normalization denominators
compute relative coordinates and sufficient aggregates
record missing evidence, uncertainty and provenance
return frame or explicit INVALID / UNDETERMINED result
```

The target frame can be precomputed under a fixed versioned policy. Candidate frames may reuse event evidence and aggregates. A cache key must distinguish data version, candidate interval, anchor, membership policy, perspective, normalization parameters and decision-time snapshot. A cache hit must not bypass evidence availability checks.

## 13. Computational economics and group-level reuse

Constructing N explicit coordinates takes O(N) time and space. If only H is needed, a fixed contiguous event interval can use prefix sums and counts to calculate its mean in O(1) after O(M) preprocessing for a sequence of M events. Arbitrary dynamically qualified subsets require enumeration or compatible maintained aggregates. Building, updating and storing indexes has a cost.

The implementation may defer materialization of full coordinates until a candidate survives scalar filtering. This is a concrete instance of responsibility sharing inside Phase 2 itself.

Historical frames may be grouped in differential trees. For a group with certified compatible H bounds [H_min,H_max], a target acceptance interval [H_T-tau,H_T+tau] disjoint from that group interval excludes every member under that H condition. It is not a proof of exclusion under a different matching policy. Bounds must be maintained after insertions, deletions, policy changes and normalization changes. See [MCPMA-016](MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md).

## 14. From a scalar frame to structural framing

H is one projection of a richer frame. Candidate additional descriptors include upper and lower excursions, dispersion, temporal span, peak-valley balance, slopes and Cliff attributes. Each descriptor should have a declared membership policy, units, computational cost and evidence status.

A richer descriptor is not automatically a better early filter. The question is whether it excludes enough unsuitable candidates at an acceptable loss of recall and cost. Phase 3 retains responsibility for correspondence, pairwise residuals and structural scoring. Frame statistics can guide that stage but should not replace the original evidence.

The same reference-decoupled design can extend to trajectory channels and other time series where a localized structural role establishes a downstream coordinate system. General unaligned matching requires additional evidence and correspondence methods; it is not solved merely by choosing an anchor.

## 15. Validation and acceptance criteria

The first validation plane is mathematical. Unit tests should reproduce the canonical table, H, translation invariance, scaling behavior, changed-anchor results, membership changes and prefix-transform equivalence. Test empty frames, anchor-only frames, duplicate members, interval representatives, invalid denominators and ambiguous anchors. For a floating-point implementation, declare numerical tolerances.

The second plane is engineering. Compare direct structural matching, adjacent-only localization and the proposed cascade on the same candidate universe. Measure construction cost, cache reuse, candidate reduction, false rejection relative to an independently defined fine-match criterion, and total latency including preprocessing. Include H collisions, time stretching, missing VIPs and multiple anchor hypotheses. Compare at similar recall rather than merely reporting faster rejection.

The third plane is market evaluation. Use chronological replay, frozen policies, out-of-sample periods and realistic decision availability. Measure market impact and effectiveness separately from shape recognition. No framing statistic by itself establishes predictive power or profitability.

## 16. Evidence status and research relay

| Claim | Status |
|---|---|
| Anchor-relative differences equal differences of adjacent prefix sums | Mathematical identity |
| H equals the negative mean of anchor-relative coordinates | Mathematical identity |
| Common additive price translation preserves absolute H | Mathematical identity |
| Anchor-relative framing can serve as a modular Phase-2 representation | Proposed engineering architecture |
| Half-Magnitude provides useful early selectivity at acceptable recall | Testable hypothesis |
| Historical frame reuse and group bounds improve end-to-end economics | Testable hypothesis |
| Framing improves market prediction or trading results | Unestablished; independent empirical validation required |

Open research includes adaptive anchor selection, alternative frame memberships, multiscale normalization, uncertainty-aware framing and learned allocation of filtering responsibilities. A method-learning loop should record failures, propose alternatives, compare them on controlled data and retain only qualified methods with versioned evidence. The goal is not to freeze a single framing method but to provide a stable interface through which framing intelligence can grow.

## 17. Related repository assets and conclusion

- [MCPMA-004 — Reference Decoupling](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-005 — Event Sequence Search](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
- [MCPMA-006 — Dynamic Filler Qualification](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
- [MCPMA-008 — Half-Magnitude Filtering](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md)
- [SPEC-004 — Reference Transform](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md)
- [SPEC-007 — VIP Frame Construction](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md)
- [EX-006 — Anchor and Half-Magnitude Lab](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md)
- [EXT-005 — Alternative Framing](../extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md)
- [EXT-006 — Progressive Reference Formation](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md)

The central contribution of this design is the allocation of reference-dependent work to the stage where its reference becomes available. Phase 1 localizes; Phase 2 frames and qualifies; Phase 3 resolves structural correspondence. The anchor-relative Delta Curve makes candidate geometry comparable without imposing a candidate-specific reference on the generic search engine. Explicit membership, provenance, timing and uncertainty preserve the conditions under which that comparison is meaningful. This is a proposed foundation for economical and evolving market-pattern intelligence, not a claim of validated investment performance.
