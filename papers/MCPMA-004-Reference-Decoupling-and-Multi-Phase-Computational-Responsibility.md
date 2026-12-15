# MCPMA-004 — Reference Decoupling and Multi-Phase Computational Responsibility

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
Version: v0.1.0 | Research and engineering proposal

![Adjacent Delta and Triggering Anchor Delta](../figures/Fig-004-Adjacent-Delta-and-Triggering-Anchor-Delta.png)

*Figure 4. Two reference systems over the same underlying curve. Planned repository illustration.*

## Abstract

A market curve can be represented by differences between consecutive observations or by differences relative to a designated triggering anchor. These representations preserve related information but serve different computational responsibilities. Adjacent differences support reusable, anchor-independent event-sequence localization; anchor-relative differences support candidate-specific geometric framing and low-cost qualification. Attempting to impose one reference system on both responsibilities can introduce unnecessary candidate-dependent computation or weaken the geometric meaning of the comparison. MCPMA-2027 proposes a three-phase architecture in which localization establishes candidate references, geometric filtering uses those references, and structural scoring resolves remaining differences. This paper derives the reference transformations, defines their interfaces and evidence boundaries, and proposes experiments for evaluating computational cost, localization recall, and filtering reliability. The mathematical identities are exact under stated assumptions; the architecture's performance advantages remain hypotheses.

## 1. The practical problem

A practitioner wants to locate historical occurrences of a known market pattern without scanning every possible window with an expensive structural comparison. Absolute prices are often unsuitable as the sole comparison coordinate: similar movements may occur at different price levels. Yet simply replacing prices with differences does not settle the problem. One must specify **relative to what**.

A difference relative to the previous event describes a local transition. A difference relative to the triggering point describes the position of an event within a candidate pattern. The former is suitable for reusable sequence search; the latter is suitable for measuring the geometry of an already localized occurrence.

The engineering insight is not to choose a universally superior reference, but to allocate each reference to the responsibility it serves.

## 2. Shared evidence and notation

Let an ordered curve be `C = ((t_0,y_0),...,(t_n,y_n))`, with strictly increasing observation times. Let `V = (v_0,...,v_m)` be an ordered sequence of extracted VIP events, with representative observation indices `j_k` and values `z_k = y_{j_k}`. VIP events may be Peak, Valley, Cliff or other qualified events; a Cliff may carry an interval and a separately declared representative point. Filler is a search qualification, not a deletion of evidence.

Use distinct identifiers for raw samples and extracted events. The same formulas apply to either ordered sequence, but their deltas are not interchangeable without aggregation. The anchor is a declared structural role, not a new basic event type.

## 3. Phase 1: adjacent-reference representation

For the raw curve define `d_i = y_i - y_{i-1}` for `i = 1,...,n`. For the extracted event sequence define `e_k = z_k - z_{k-1}` for `k = 1,...,m`.

The raw and event deltas satisfy:

`e_k = sum(d_i, i=j_{k-1}+1,...,j_k)`.

Adjacent differences use a moving reference. They can be computed before a target pattern or candidate anchor is known. This makes them useful as reusable features alongside P/V/C/F event words, duration buckets, and other local attributes. The event sequence search engine can index stable tokens and apply query-specific qualification through a control plane.

The MVP uses adjacent-reference features for generic localization; this does not imply that all possible subsequence search algorithms must use adjacent differences. Absolute, normalized and anchor-relative search methods are legitimate comparison baselines.

## 4. Phase 2: triggering-anchor reference

Let `a` identify a triggering anchor with value `y_a`. For any observation `i`, define:

`D_i^(a) = y_i - y_a`.

All events in the frame now share one reference. A corresponding time coordinate may be defined as `T_i^(a) = t_i - t_a`. Price and time normalization are separate policy choices.

For a declared nonempty VIP frame `S`, define signed Half-Magnitude:

`H(C,a,S) = y_a - (1/|S|) sum(y_i, i in S) = -(1/|S|) sum(D_i^(a), i in S)`.

Half-Magnitude is a proposed framing statistic, not necessarily half of the price range. It can be negative. Anchor inclusion, event representative points, frame membership, units and normalization must be identical or explicitly reconciled between target and candidate.

For target `T` and candidate `Q`, a simple qualification rule is `|H_T-H_Q| <= tau`, with nonnegative tolerance `tau`. This is a heuristic filter for general shape matching unless the final qualification contract explicitly requires the same bound. Equal Half-Magnitude does not establish equal shape.

## 5. Mathematical transformation between references

For an anchor at index `a`:

- If `i < a`, `D_i^(a) = -sum(d_k, k=i+1,...,a)`.
- If `i = a`, `D_i^(a) = 0`.
- If `i > a`, `D_i^(a) = sum(d_k, k=a+1,...,i)`.

Conversely, `d_i = D_i^(a) - D_{i-1}^(a)`.

Define prefix differences `P_0=0` and `P_i=sum(d_k,k=1,...,i)`. Then `D_i^(a)=P_i-P_a`. Each anchor-relative coordinate can be recovered in constant time from a precomputed prefix array. A full frame still requires work proportional to its size unless sufficient aggregates already exist. For a contiguous interval in a fixed event sequence, prefix sums of event values and counts can yield the mean in constant time; arbitrary dynamic subsets require suitable maintained aggregates or enumeration.

These identities show that the reference systems are not mathematically incompatible. Their distinction is operational: reference availability, index reuse, candidate dependency and the semantics of the resulting measurements.

## 6. Canonical worked example

Consider six illustrative VIP representative values at times 0 through 5. The final point is the designated anchor; all six points are included in the Half-Magnitude frame for this example. Event labels are illustrative, not a claim about a particular extraction algorithm.

| Index | Price | Adjacent delta | Anchor delta |
|---:|---:|---:|---:|
| 0 | 100 | — | -15 |
| 1 | 110 | +10 | -5 |
| 2 | 103 | -7 | -12 |
| 3 | 112 | +9 | -3 |
| 4 | 106 | -6 | -9 |
| 5 | 115 | +9 | 0 |

The mean price is `646/6 = 107.6667`; the signed Half-Magnitude is `115 - 646/6 = 22/3 = 7.3333`.

Adding 50 to every price changes neither delta representation nor Half-Magnitude. Multiplying all prices by 2 doubles both delta representations and Half-Magnitude. Translation invariance is therefore not scale invariance.

If the anchor is changed to index 3 while the frame is held fixed, the Half-Magnitude becomes `112 - 646/6 = 13/3`. The adjacent differences remain unchanged. If changing the anchor also changes frame membership, the mean must be recomputed.

## 7. Progressive Reference Formation

![Reference Availability and Progressive Reference Formation](../figures/Fig-005-Reference-Availability-and-Progressive-Reference-Formation.png)

*Figure 5. Planned illustration of reference availability and responsibility transfer.*

The target anchor may be known at query construction. The corresponding candidate anchor is not necessarily known before localization. Phase 1 therefore returns candidate intervals and candidate anchor hypotheses; Phase 2 constructs a frame relative to each admissible hypothesis. Phase 3 may refine correspondence or request a revised anchor, subject to explicit budgets and requalification.

This is **Progressive Reference Formation**: a computational stage establishes evidence or a reference needed by a later stage. It avoids requiring the candidate-specific reference as a prerequisite for the reusable index in this architecture. It does not prohibit alternative architectures from enumerating or indexing possible anchors in advance.

## 8. Multi-phase computational responsibility

| Phase | Primary responsibility | Reference | Output |
|---|---|---|---|
| 1 | High-recall localization | Adjacent events and local attributes | Candidate interval, anchor hypotheses, evidence |
| 2 | Low-cost geometric qualification | Candidate triggering anchor | Frame, statistic, pass/reject/undetermined |
| 3 | Fine structural matching | Pairwise and structural references | Correspondence, score, residual, confidence |
| Downstream | Impact and effectiveness evaluation | Decision-available time and outcome horizon | Independently measured market outcomes |

Phase 1 need not prove geometric equivalence. Phase 2 need not reconstruct every local correspondence. Phase 3 should not unnecessarily repeat completed upstream work. Each stage has its own qualification policy and may consume shared evidence without inheriting all upstream decisions.

## 9. Dynamic filler and reference consistency

Suppose an intermediate event `v_k` is downgraded by `isFiller(w)` under a Phase-1 control plane. If the effective sequence connects `v_{k-1}` directly to `v_{k+1}`, its effective adjacent delta is `e_k + e_{k+1}`, not either original delta alone. More generally, a transition across skipped events is the sum of the original transitions.

Maintain original events, original deltas, effective transitions, qualification reasons and policy versions. A protected anchor cannot be silently skipped. Filler budgets constrain skipped counts, durations and magnitudes. Prequalification or bounded alternatives may be needed where a greedy merge would consume a weak event that happens to match the next target token.

Phase-1 filler status does not automatically exclude an event from the Phase-2 frame. Frame membership is governed by its own control plane. If the canonical frame above excludes the value 110, its mean becomes `536/5 = 107.2` and H becomes `7.8`. This illustrates why frame policy must be explicit.

## 10. Normalization and units

For a common affine transformation `y'_i = b + s*y_i`, with positive `s`, both difference systems and H are multiplied by `s`; the additive offset cancels. A negative scale reverses orientation and requires requalification of event types. Nonlinear transformations generally change the geometry.

Possible perspectives include absolute price differences, percentage differences, log-price differences and volatility-normalized differences. Log prices require positive values; percentage normalization requires a nonzero declared denominator. Adjacent percentage returns do not add exactly to anchor-relative percentage returns; gross returns compound. Log returns do add in log-price space. Volatility estimates must use information available at the decision time.

Each representation requires a metric identifier, units, normalization policy and version. Thresholds cannot be transferred blindly between metrics. Compare alternative perspectives independently before selecting a production default.

## 11. Missing VIP and uncertain references

Observation missing, recognition missing, perspective missing and structural absence require different responses. If an anchor is unavailable or ambiguous, Phase 2 should return undetermined or evaluate bounded anchor hypotheses rather than invent a value. If a frame member is missing, its mean may change materially.

For a frame of size `N>1` with mean `mu`, removing value `x` while holding the anchor fixed changes H by `(x-mu)/(N-1)`. Thus missing extreme events can cause false rejection. Where defensible bounds exist, interval-valued framing can support conservative exclusion; otherwise retain the candidate for further evidence or fine matching. An upstream re-extraction request should specify the affected interval and residual, and preserve the original evidence.

## 12. Proposed engineering interfaces

```text
localize(target, eventIndex, searchControlPlane)
    -> CandidateSet
qualifyFrame(target, candidate, frameControlPlane)
    -> FrameQualification
fineMatch(target, candidate, matchingControlPlane)
    -> StructuralQualification
```

A candidate should carry curve and pattern IDs, interval, anchor hypotheses, source event IDs, evidence availability time, metric and perspective IDs, and method versions. A frame qualification should carry the selected anchor, frame member IDs, H, units, threshold, status and reason. An unresolved anchor or incompatible metric is not a numerical zero.

The implementation should retain raw observations or sufficient recoverable evidence. Reference transforms are reusable primitives; phase policies remain independently replaceable. Cache keys must include data version, perspective, frame membership, anchor and normalization where relevant.

## 13. Computational economics

For `N` initial candidate opportunities, per-stage costs `c1,c2,c3`, and conditional survival fractions `r1,r2`, an illustrative cascade cost is `N*c1 + N*r1*c2 + N*r1*r2*c3`. This simplified model assumes comparable opportunities and average costs; it omits index construction, maintenance, candidate expansion, memory, retries and outcome evaluation. Measure these separately.

The expected advantage of reference decoupling is reusable localization and deferred candidate-specific framing. Prefix transforms and shared frame aggregates may further reduce cost. Neither the cascade nor the reference transformation guarantees a speedup for every workload. Poor selectivity, ambiguous anchors or expensive qualification may erase the advantage.

## 14. Validation design

Use synthetic curves with known correspondences, followed by chronological market replay. Compare direct structural matching, adjacent-only search, anchor-based window search and the proposed cascade under comparable recall targets and hardware. Include translation, scaling, time distortion, weak VIP insertion, missing events, anchor ambiguity and Half-Magnitude collisions.

Measure localization recall, candidate count, conditional false rejection, final precision and recall, latency distributions, index build and update cost, memory, and total compute. Report ablations with and without dynamic filler, framing and reference caching. Separate mathematical identity tests from empirical performance tests. A market outcome study must separately use confirmation and decision-available times, chronological holdouts and realistic costs; shape similarity is not evidence of profitability.

## 15. Generalization to Structural Intelligence

The deeper principle is **Reference-Decoupled Computational Responsibility**: computational units may use different coordinate systems, representations or perspectives while sharing recoverable evidence and explicit transformation contracts. A Flow Intelligence Unit can establish a reference for another unit without requiring both to use identical internal representations.

Examples for future research include trajectory localization followed by local cross-section qualification, event-sequence localization followed by context-relative comparison, and structural node retrieval followed by correspondence-based scoring. These are proposed transfers, not validated applications. Method learning may compare reference policies, learn when to switch perspectives and revise responsibility allocation using residuals and measured cost.

## 16. Claims and limitations

| Claim | Evidence status |
|---|---|
| Adjacent and anchor differences are related by sums and differences | Mathematical identity under stated definitions |
| Both are translation invariant | Mathematical identity |
| Candidate localization can establish an anchor for later framing | Proposed architecture |
| Decoupling improves search economics at comparable recall | Testable hypothesis |
| Half-Magnitude is sufficient for shape equivalence | Not claimed; collisions exist |
| Reference conflict was the largest historical obstacle to stock search | Historical interpretation requiring independent evidence; not established here |
| The cascade improves investment outcomes | Not established |

The novelty of the architecture relative to established time-series search and filtering methods requires a separate literature review. No benchmark or production deployment is reported in this paper.

## 17. Repository connections and relay

- [MCPMA-003 — Event Language](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)
- [MCPMA-005 — First-Phase Localization](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
- [MCPMA-006 — Dynamic Filler Qualification](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
- [MCPMA-007 — Anchor-Based Framing](MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md)
- [MCPMA-008 — Half-Magnitude Filtering](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md)
- [SPEC-004 — Reference Transform](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md)
- [EX-003 — Two Reference Systems Lab](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md)
- [EXT-006 — Progressive Reference Formation](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md)
- [Research hypotheses](../research/TESTABLE-HYPOTHESES.md)

These links follow the planned repository structure; assets may be generated in subsequent release preparation.

## Conclusion

The question is not whether adjacent or anchor-relative differences are universally better. It is which computational responsibility each representation can fulfill economically and reliably. Phase 1 localizes with reusable local evidence; Phase 2 uses the resulting candidate reference to qualify geometry; Phase 3 resolves structural differences. Shared evidence and explicit reference transformations connect these responsibilities without collapsing them into a single metric.

**A computational system can become more capable not only by improving its individual algorithms, but also by learning how to allocate responsibilities, form references progressively, and coordinate specialized methods.**
