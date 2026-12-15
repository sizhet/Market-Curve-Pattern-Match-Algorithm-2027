# MCPMA-010 — Three-Phase Integration and Computational Economics

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
Version: v0.1.0 | Core engineering paper | December 2026  
Status: Proposed architecture, mathematical analysis and illustrative calculations; implementation and empirical validation pending.

![Three-phase integration and computational economics](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png)

*Figure 12 (planned). Progressive localization, geometric filtering and structural qualification, with evidence-preserving interfaces and feedback-driven method evolution.*

## Abstract

Market curve pattern matching requires both broad search coverage and discriminating structural comparison. Performing detailed comparison at every possible location can be expensive; conversely, a cheap representation may discard information essential to qualification. MCPMA-2027 addresses this tension through three computational responsibilities: anchor-independent event sequence localization, triggering-anchor-based geometric filtering, and correspondence-based structural scoring. This paper integrates these responsibilities into an executable design, develops a cost and recall model, distinguishes safe pruning from heuristic rejection, and proposes a controlled path toward learning the allocation of computational responsibilities. Market impact and effectiveness are evaluated separately from morphological qualification. The architecture is a research proposal, not evidence of profitable trading or measured computational superiority.

## 1. The engineering problem

A practitioner wants to find occurrences of a known shape in historical or incoming market curves, inspect their differences, and investigate subsequent outcomes. A model engineer must decide which calculations to perform, when to perform them, and which evidence to preserve. The most expensive comparison is not necessarily the best first operation. The cheapest operation is not necessarily sufficient for a final decision.

The musical analogy is useful: identify a plausible sequence of notes, compare its broad magnitude and framing, and only then examine detailed correspondence. The analogy motivates the architecture; it is not a mathematical proof of efficiency.

The design objective is to minimize lifecycle computation subject to explicit search coverage, qualification quality, latency and reproducibility requirements. It is not simply to maximize the number of candidates rejected.

## 2. Three responsibilities, one evidence lineage

| Stage | Reference | Main operation | Output | Principal obligation |
|---|---|---|---|---|
| Phase 1 | Adjacent extracted events | Event sequence search and merge | Candidate interval, anchor hypothesis, event mapping | Localization and recall |
| Phase 2 | Triggering anchor | VIP frame and low-cost geometric tests | Frame evidence, pass/reject/undetermined | Economical filtering |
| Phase 3 | Correspondence and structural relations | Pairwise CCC comparison and scoring tree | Qualification, score bounds, residuals | Fine morphological matching |
| Downstream | Decision-available time | Impact and effectiveness evaluation | Outcome evidence and statistics | Independent market validation |

Each stage may use a different Perspective and Settings. All stages retain references to the same immutable source evidence. A Phase 1 filler designation is not a deletion and does not automatically determine Phase 2 frame membership or Phase 3 scoring eligibility.

## 3. Progressive reference formation

Let ordered VIP observations have values $y_i$ and times $t_i$. Phase 1 uses adjacent deltas $d_i=y_i-y_{i-1}$ for $i\ge 1$. Once localization supplies anchor index $a$, Phase 2 can construct $D_i=y_i-y_a$ and $X_i=t_i-t_a$.

For $i<a$, $D_i=-\sum_{k=i+1}^{a}d_k$; for $i>a$, $D_i=\sum_{k=a+1}^{i}d_k$. Thus the representations are mathematically convertible, but their operational responsibilities differ. A reusable event index need not know a future query's candidate anchor. An anchor-relative frame needs a selected anchor or an explicit anchor hypothesis.

This is Progressive Reference Formation: one computation establishes the conditions required by the next. It does not imply that all alternative search architectures require the same order.

## 4. Phase interfaces and evidence contracts

The following conceptual interfaces are proposed for the MVP. CCC denotes the structured evidence and computed attributes associated with an object in the SI framework.

```text
localize(target, index, SearchControlPlane) -> CandidateStream
qualifyFrame(target, candidate, FrameControlPlane) -> FrameDecision
fineMatch(target, candidate, frameEvidence, MatchingControlPlane) -> MatchDecision
```

A candidate carries source curve and target identifiers, interval boundaries, original event IDs, effective token mapping, anchor hypothesis, evidence availability time, Perspective and policy versions. A frame decision carries membership IDs or a reproducible membership rule, anchor identity, units, normalization, statistics, decision status and rejection justification. A match decision carries correspondence, local scores, aggregate score or bounds, coverage, mandatory gates and residuals.

Every record should identify source revision and method version. A missing value must be distinguishable from zero. An unresolved anchor is not a valid numerical anchor. A downstream unit may request bounded upstream recomputation without silently changing the original candidate identity.

## 5. End-to-end execution

```text
for candidate in localize(target, index, searchCP):
    frame = qualifyFrame(target, candidate, frameCP)
    record(frame)
    if frame.status == REJECT and authorized(frame, policy):
        continue
    if frame.status == UNDETERMINED:
        frame = boundedEvidenceRecovery(frame, candidate)
        if frame.status == REJECT and authorized(frame, policy):
            continue
    match = fineMatch(target, candidate, frame, matchingCP)
    record(match)
    if match.status == PASS:
        emitQualifiedOccurrence(candidate, match)
    elif match.status == UNDETERMINED:
        emitUnresolvedCandidate(candidate, match)
```

Authorization distinguishes mathematically certified pruning from explicitly enabled heuristic rejection. In a recall-preserving run, heuristic rejection is disabled or audited without removing candidates. Evidence recovery has a finite budget; unresolved candidates are retained or explicitly deferred, never silently converted to negative examples. Phase 3 must not require a complete frame if its own policy can validly handle partial evidence.

The stable pipeline can be represented as a composite Flow Intelligence Unit (FIU), with stage-level child FIUs and independently versioned methods. The proposed interfaces are not an implemented API.

## 6. Canonical numerical walkthrough

Use six synthetic VIP values at times 0 through 5, with the last point as anchor. Endpoint roles are supplied by the example, not inferred from an unavailable future sample.

| Index | Target T | Translation A | Collision B | Scale C |
|---:|---:|---:|---:|---:|
| 0 | 100 | 120 | 100 | 200 |
| 1 | 110 | 130 | 112 | 220 |
| 2 | 103 | 123 | 101 | 206 |
| 3 | 112 | 132 | 114 | 224 |
| 4 | 106 | 126 | 104 | 212 |
| 5 | 115 | 135 | 115 | 230 |

The target adjacent deltas are [10, -7, 9, -6, 9]. All four examples have the same alternating direction sequence. Under a deliberately broad direction-only Phase 1 Perspective, all three candidates survive. A tighter delta encoding could behave differently.

With all six VIPs included, signed Half-Magnitude is $H=y_a-\sum_i y_i/6$. The target sum is 646, so $H_T=115-646/6=22/3$. A and B have the same H; C has $H_C=44/3$. With an illustrative absolute-price tolerance of 2, A and B pass and C fails the H gate. This rejection is heuristic unless the final qualification contract entails that gate. Under a scale-invariant Perspective, C could instead be an exact shape match.

The target anchor-relative values are [-15,-5,-12,-3,-9,0]. B has [-15,-3,-14,-1,-11,0]. Their mean absolute anchor-relative difference is $8/6=4/3$, whereas A has zero difference. An illustrative Phase 3 rule requiring this distance to be at most 1 accepts A and rejects B. This demonstrates why equal H is not sufficient. It also demonstrates why the earlier tolerance of 2 is a safe but weaker gate for this particular distance rule.

These are hand-calculated synthetic examples, not market observations or measured accuracy results.

## 7. Safe pruning and the qualification contract

For equally sized, aligned frames with identical membership conventions and units,

$$|H_T-H_C|\leq \frac{1}{n}\sum_i |D_{Ti}-D_{Ci}|=d_Y.$$

The triangle inequality establishes this bound. If Phase 3 requires $d_Y\leq\epsilon$, then $|H_T-H_C|>\epsilon$ safely excludes that candidate. A different correspondence, weighting, normalization or membership rule can invalidate the certificate.

For a fixed weighted similarity tree with a geometric leaf $s_Y=\max(0,1-d_Y/b)$, $b>0$, and leaf weight $w$, an upper bound on the total score is

$$Q\leq 1-w+w\max(0,1-|H_T-H_C|/b).$$

This assumes all other leaf scores are at most one and weights sum to one. If the bound is strictly below the required score, pruning is safe under that contract. Equality must respect the final threshold convention. Unknown evidence, alternative alignments and numerical error require conservative bounds. A certificate should record the exact assumptions and policy version.

## 8. A computational economics model

Let $N$ be the number of eligible candidate locations under a fixed search universe, $c_1$ the amortized Phase 1 cost per location, $r_1$ the fraction emitted by Phase 1, $c_2$ the average Phase 2 cost per emitted candidate, $r_2$ the fraction forwarded by Phase 2 (including unresolved cases), and $c_3$ the average Phase 3 cost per forwarded candidate.

$$C_{cascade}=N c_1+Nr_1c_2+Nr_1r_2c_3.$$

A direct detailed comparison baseline has simplified cost $C_{direct}=Nc_3$, assuming the same candidate universe and equivalent per-candidate detailed work. The cascade is cheaper under this model when

$$c_1+r_1c_2 < (1-r_1r_2)c_3.$$

This is an accounting identity under the stated assumptions, not an asymptotic complexity guarantee. Real indexing may avoid scanning locations; multiple anchor hypotheses may increase the number of emitted records beyond the location count. In that case use actual record counts $N_1,N_2$ and measured stage totals rather than fractions. Candidate complexity can also vary systematically between stages.

## 9. Illustrative cost calculation

Assume one million eligible locations, one candidate per surviving location, and arbitrary cost units $c_1=1$, $c_2=8$, $c_3=100$. Let $r_1=0.05$ and $r_2=0.20$.

| Operation | Count | Cost per operation | Total cost units |
|---|---:|---:|---:|
| Phase 1 | 1,000,000 | 1 | 1,000,000 |
| Phase 2 | 50,000 | 8 | 400,000 |
| Phase 3 | 10,000 | 100 | 1,000,000 |
| Cascade | | | 2,400,000 |
| Direct detailed comparison | 1,000,000 | 100 | 100,000,000 |

The modeled ratio is 41.67 and the modeled reduction is 97.6%. Neither number is a measured speedup. If all candidates survive, the same cascade costs 109 million units, more than direct comparison. Selectivity, overhead and workload composition determine whether staging is beneficial.

A Phase 2 filter costing $c_2$ is beneficial relative to sending all Phase 1 candidates directly to Phase 3 when $c_2<(1-r_2)c_3$, assuming no additional effects on downstream cost or quality. With the illustrative costs, the required rejection fraction exceeds 8%.

## 10. Recall is an economic constraint

Let G be the set of true qualified occurrences under a frozen reference definition. Let $q_1$ be the fraction of G retained by Phase 1, $q_2$ the conditional fraction retained by Phase 2 among those surviving Phase 1, and $q_3$ the conditional fraction correctly accepted by Phase 3. End-to-end recall is $q_1q_2q_3$ when each occurrence is counted consistently and unresolved outcomes are not counted as accepted. This product uses conditional rates and requires no independence assumption.

For example, 0.99, 0.98 and 0.97 yield 0.941094, or about 94.1% recall. Individually strong stages can accumulate material losses. Candidate survival rates $r_i$ are not recall rates $q_i$.

Measure false rejection using a direct reference matcher and synthetic ground truth. Audit rejected samples and stratify by market regime, volatility, event type, Perspective and pattern family. A safe certificate can preserve the specified final rule, but it cannot guarantee that the final rule represents economically meaningful patterns.

## 11. Ordering low-cost tests

For two equivalent conjunctive filters A and B with costs $c_A,c_B$ and pass probabilities $p_A,p_B$ on the same incoming population, expected cost is $c_A+p_Ac_B$ for A first and $c_B+p_Bc_A$ for B first. A first is preferred when $c_A(1-p_B)\leq c_B(1-p_A)$. With positive rejection probabilities this is equivalent to comparing cost per rejection probability.

This rule assumes fixed costs, identical final acceptance semantics, and no side effects or prerequisite dependencies. Correlated filters, shared intermediate results, variable costs and uncertainty can require conditional estimates and a richer scheduling policy. A filter that is cheap but loses essential evidence is not a valid substitute for a safe filter.

Candidate-local tests may include signed H, relative time span, VIP count, prominence bounds and cliff geometry. Their eligibility and order are controlled by versioned methods, not hard-coded as universally optimal.

## 12. Lifecycle costs and reusable evidence

For a workload of Q queries, a more complete model is

$$C_{life}=C_{build}+C_{maint}+C_{storage}+\sum_{j=1}^{Q}(C_{query,j}+C_{audit,j}+C_{recovery,j})+C_{learning}.$$

All terms must use a common accounting unit or be reported separately. Wall-clock latency, CPU time, memory, I/O and monetary cost should not be added without an explicit conversion model. Index construction, policy-specific projections, cache invalidation and version migration can dominate small workloads.

Cache source-derived CCC, event encodings, candidate frames, sum/count statistics, and comparison results with source revision, membership, anchor, units, normalization and method versions in their keys. Reuse only when dependencies remain compatible. Appended observations can revise provisional VIPs near the live boundary; invalidate affected records and re-evaluate them. Preserve the historical as-of view for replay.

## 13. Multiple patterns, curves and historical organization

Represent comparisons as sparse relationships between target patterns and candidate occurrences. Pattern-centric, curve-centric and event-centric trees can be views over the same evidence rather than duplicated calculations.

A future dual differential tree may organize both target patterns and historical occurrences. For a group with certified H range $[l,u]$, the group is outside the target H acceptance interval $[H_T-\tau,H_T+\tau]$ if $u<H_T-\tau$ or $l>H_T+\tau$. This excludes the group for that gate; final safe pruning additionally requires the qualification contract in Section 7 or an equivalent certificate.

Mountain-Echo Search can progressively call groups, receive summary evidence, reject or drill down, and reuse prior computations. Group summaries must cover every eligible member under compatible policies. Overlapping groups need deduplication. Stale bounds must be refreshed or treated as unknown. Worst-case work can still approach exhaustive comparison. See MCPMA-015 through MCPMA-017 for the planned detailed treatment.

## 14. Control plane and growing responsibility allocation

The control plane should version search encoding, filler policies, frame membership, normalization, thresholds, scoring methods, resource budgets and evidence-recovery rules. It should also distinguish strict recall-preserving mode from explicitly approximate exploratory mode.

A proposed learning objective is to minimize expected lifecycle cost subject to minimum recall and precision, maximum tail latency, and mandatory evidence constraints. Thresholds are application requirements, not universal constants. Candidate methods may change filter order, introduce a new bound, improve filler qualification, or move a calculation upstream when its reference is available and its result is reusable.

Use the method proposal–execution–validation separation: propose a policy, replay it on frozen development data, compare with a baseline, localize counterexamples, and qualify it on independent data before promotion. Keep rollback and method lineage. A residual may indicate a faulty extractor, an unsuitable Perspective, a weak filter, a correspondence error or a genuinely different pattern. Route it to the responsible unit rather than changing all stages at once.

## 15. Market evaluation is a separate responsibility

A qualified occurrence is a morphological finding, not a trade recommendation. Record event time, confirmation time and decision-available time separately. Any feature used for a historical decision must have been available at that time; a peak confirmed by later observations cannot be used retroactively.

Outcome evaluation may measure forward return, benchmark-relative return, maximum favorable/adverse excursion and persistence over declared horizons. Trading evaluation additionally needs executable prices, costs, liquidity assumptions, position sizing and risk controls. Use chronological splits, account for overlapping outcomes and repeated hypothesis testing, and reserve independent out-of-sample evaluation. Per-event interference is a conditional association hypothesis until stronger causal evidence is established.

## 16. Benchmark and MVP acceptance plan

| Experiment | Comparison | Required observations |
|---|---|---|
| Synthetic correctness | Exhaustive reference vs cascade | Recall, false rejection, correspondence, score agreement |
| Filter ablation | Phase 1+3 vs Phase 1+2+3 | Stage counts, cost, recall and precision |
| Index comparison | Scan vs indexed event search | Build time, query latency, memory, update cost |
| Reference comparison | Adjacent vs anchor-dependent alternatives | Reuse, candidate coverage, end-to-end cost |
| Filler policy | Exact vs deterministic projection vs bounded alternatives | Missed matches, candidate inflation, runtime |
| Historical reuse | Cold vs warm cache; flat vs grouped search | Amortized cost, invalidation, correctness |
| Market replay | Frozen chronological development and test periods | Outcome statistics and uncertainty, net costs |

Use the same eligible universe and final qualification rule when comparing equivalent search methods. Report alternative methods such as DTW, symbolic sequence search and Matrix Profile only with their actual objectives and constraints; do not treat different distance definitions as identical ground truth. Report hardware, software, data size, policy versions, repetitions and latency distributions. Include worst-case workloads and low-selectivity regimes.

MVP-0 establishes fixtures and reference outputs; MVP-1 validates localization; MVP-2 validates geometric filtering; MVP-3 integrates correspondence and scoring; MVP-4 evaluates market outcomes; MVP-5 explores historical organization and method learning. Each gate should be independently reproducible. No acceptance gate has yet been demonstrated by this paper.

## 17. Synthesis and relay

The architectural contribution is not that every stage must become more sophisticated. It is that each stage can perform an appropriate computation with an appropriate reference, evidence contract and cost budget. A simple operation may have high system value when placed at the correct point in a larger flow.

Three distinct closures are proposed: mathematical closure through compatible reference transformations and certified bounds; computational economics closure through measured costs and coverage; and growing intelligence closure through evidence-driven method evolution. Only the mathematical identities under their stated assumptions are established here. The engineering and market hypotheses remain open.

For practitioners, the immediate value proposition is transparent retrieval of comparable historical shapes with inspectable evidence. For engineers, it is a modular pipeline with replaceable methods and measurable responsibilities. For future relay researchers, it is a platform for studying how the allocation of computational responsibilities can itself become a learning object.

### Repository navigation

- [MCPMA-004 — Reference decoupling](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-005 — Event sequence search](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
- [MCPMA-006 — Dynamic filler qualification](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
- [MCPMA-007 — Anchor framing](MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md)
- [MCPMA-008 — Half-Magnitude filtering](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md)
- [MCPMA-009 — Structural scoring](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
- [MCPMA-011 — Market impact](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md)
- [SPEC-010 — Pipeline and FIU interfaces](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md)
- [EX-009 — End-to-end lab](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md)
- [EXT-007 — Learning responsibility allocation](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md)
- [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to later assets and Figure 12 are planned repository-relative references; their presence is to be checked before release.
