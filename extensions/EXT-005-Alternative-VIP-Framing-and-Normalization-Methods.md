# EXT-005 — Alternative VIP Framing and Normalization Methods

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research extension; mathematical identities and synthetic fixture checks, not empirical market validation.

## Abstract

Half-Magnitude (H) is a deliberately inexpensive descriptor of a triggering-anchor-relative VIP frame. Its simplicity is an advantage, but cancellation, changing membership, price scale, temporal distortion and uncertain evidence limit its discriminatory power. This extension proposes a family of complementary frame descriptors, explicit X/Y normalization contracts, certified lower bounds and a residual-driven method-learning process. The objective is not to replace the three-phase architecture with a universal geometric metric, but to improve the allocation of computational responsibility between localization, filtering and structural qualification. Normalization is treated as a choice of computational Perspective rather than a universally beneficial preprocessing operation.

## 1. Scope and research position

Phase 1 uses the Event Language and adjacent-event deltas for generic localization. Phase 2 establishes a qualified triggering anchor and evaluates inexpensive geometric evidence. Phase 3 establishes structural correspondence and final qualification. Impact measurement and market effectiveness remain separate downstream responsibilities.

The original H filter remains a baseline. Alternative methods may run in parallel, in a cascade, or conditionally after a residual is detected. A more expressive descriptor is not necessarily a better filter: its cost, availability, recall, compatibility with the final score and maintenance burden matter.

This extension builds on [MCPMA-007](../papers/MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md), [MCPMA-008](../papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md), [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), and [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md). It also connects the multi-scale Perspectives of [EXT-004](EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md) to geometric method learning.

## 2. Reference formation and normalization contracts

Let a frame contain n ordered members (x_i,y_i), with a qualified observed anchor (x_a,y_a). Define X_i=x_i-x_a and D_i=y_i-y_a. The default H is signed:

    H = -mean(D_i) = y_a - mean(y_i).

The anchor is included in the mean in the canonical fixture. Other membership conventions are different contracts. A frame is not merely a vector: it includes member identities, support intervals, units, observation revision, anchor role, availability time, Perspective, and method version.

Adjacent deltas d_i=y_i-y_(i-1) remain useful upstream. For i<a, D_i=-sum(d_k, k=i+1..a). The two references are mathematically convertible when the underlying path is complete, but have different availability and computational responsibilities. No anchor-dependent normalization is required before Phase 1 has localized an anchor hypothesis.

## 3. Y-normalization method family

| Method | Coordinate z_i | Preserved or emphasized property | Boundary |
|---|---|---|---|
| Raw anchor delta | y_i-y_a | Absolute price displacement | Not scale invariant |
| Relative anchor delta | (y_i-y_a)/y_a | Relative displacement under positive multiplicative scaling | Requires positive anchor price |
| Log anchor ratio | log(y_i/y_a) | Multiplicative price changes | All prices strictly positive |
| Common-scale delta | D_i/s, shared s>0 | Comparable absolute displacement in declared units | Scale must be fixed independently of pair outcome |
| Volatility-adjusted delta | D_i/sigma | Displacement relative to prior volatility | Positive point-in-time scale, explicit estimator and window |
| Range-normalized delta | D_i/(max(y)-min(y)) | Shape independent of positive affine scaling | Zero range unresolved or separate flat-frame contract |

Raw H is invariant under translation, but under y'=a*y+b it becomes H'=a*H. Relative and log coordinates are invariant under positive multiplicative scaling, not arbitrary translation. Range normalization is invariant under positive affine scaling when the range is nonzero. It can hide economically meaningful amplitude differences. A volatility-normalized match is not necessarily an absolute-price match.

Store the original amplitude and scale as CCC even when the normalized view is used. Never silently replace the original evidence. If a scale is zero, unavailable or incompatible, return UNRESOLVED or an explicit invalid-contract result; do not substitute an arbitrary epsilon without a versioned policy. Corporate-action adjustments, currency and price basis must be point-in-time compatible.

## 4. X-normalization and temporal responsibility

Use raw anchor-relative time X_i for duration-sensitive matching. A normalized coordinate u_i=X_i/T can support shape matching across durations, where T is a declared positive span. Trading-bar counts and elapsed seconds are distinct coordinate systems. Session gaps, halts and irregular sampling require explicit calendar and support rules.

Time normalization can remove information that matters to execution and impact. Retain raw duration, inter-event intervals and confirmation latency. For a causal decision frame, all members and normalization inputs must be available by decision time; a future endpoint cannot define T for an earlier decision.

A joint Perspective is a tuple of X method, Y method, membership, anchor policy, correspondence policy and final scoring contract. Independent selection of X and Y does not imply that their effects on qualification are independent.

## 5. Alternative VIP frame descriptors

For a fixed normalized coordinate vector z and fixed positive weights p_i summing to one, define:

| Descriptor | Definition | Primary responsibility |
|---|---|---|
| Signed H | -sum(p_i*z_i) | Low-cost mean displacement |
| Upper excursion | max(0,max(z_i)) | Upper envelope |
| Lower excursion | max(0,max(-z_i)) | Lower envelope |
| Absolute magnitude | sum(p_i*abs(z_i)) | Reduce signed cancellation |
| RMS magnitude | sqrt(sum(p_i*z_i^2)) | Emphasize large displacements |
| Dispersion | sqrt(sum(p_i*(z_i-mean_p(z))^2)) | Spread around mean |
| Split-frame means | weighted means of declared member blocks | Localize cancellation |
| Temporal span | max(X)-min(X) | Duration qualification |
| Path variation | sum(abs(z_i-z_(i-1))) | Oscillation and path complexity |
| Cliff descriptor | interval displacement, duration and slope | Typed interval evidence |
| P/V balance | counts and qualified amplitudes by event type | Event-specific structure |

These descriptors have different invariances and sensitivity. None alone establishes structural equivalence. Peak and Valley point events and Cliff interval events must not be double-counted without an explicit membership policy. A descriptor calculated from VIP points does not automatically represent the raw path between them.

## 6. Certified bounds versus heuristic filters

Assume a fixed one-to-one correspondence, identical weights and a common coordinate contract. Define the final geometric error E=sum(p_i*abs(z_Ti-z_Ci)). Then:

    abs(H_T-H_C) <= E
    abs(mean_p(abs(z_T))-mean_p(abs(z_C))) <= E

Both follow from the triangle inequality. For a fixed disjoint partition P of corresponding member indices, let w_B=sum(p_i for i in B) and m_B=sum(p_i*z_i for i in B)/w_B. Define

    L_split = sum(w_B*abs(m_TB-m_CB) for B in P).

Then abs(H_T-H_C) <= L_split <= E. Refining a partition cannot decrease this bound when the same weights and correspondence are preserved. Singleton blocks recover E itself; increased tightness can therefore approach the cost of full comparison.

For the established aligned score Q=w_E*q_E+w_G*max(0,1-E/s_Y)+w_X*q_X, with nonnegative weights summing to one and other scores in [0,1], any certified lower bound L<=E yields

    U_Q = 1-w_G+w_G*max(0,1-L/s_Y).

Reject safely if U_Q < theta. Equality is retained. The original H filter may additionally require abs(H_T-H_C)>tau_H as its own two-gate policy; a separately qualified split-frame filter can use its own certified bound without requiring H to fail. This is a new filter contract, not a silent change to SPEC-008.

Maxima, RMS, dispersion and path variation must not automatically be substituted for L. For example, a single extreme residual can exceed the mean absolute error. Such descriptors need a proven conversion bound or must remain heuristic guidance. With uncertain alignment, a bound must hold for every admissible correspondence; a bound for just one proposed alignment cannot exclude the others.

## 7. Canonical collision and normalization experiment

Use manually designated six-member frames with terminal anchor and equal weights, not automatic VIP extraction:

| Frame | Prices | Raw H | Relative H |
|---|---|---:|---:|
| T | 100,110,103,112,106,115 | 22/3 | 22/345 |
| A | 120,130,123,132,126,135 | 22/3 | 22/405 |
| B | 100,112,101,112,106,115 | 22/3 | 22/345 |
| C | 200,220,206,224,212,230 | 44/3 | 22/345 |

T and A are identical in raw anchor-relative coordinates. T and C are identical in relative and range-normalized coordinates. T and B collide under H, yet their signed coordinate residuals are [0,2,-2,0,0,0] and E=2/3. Their absolute-magnitude means also collide because all coordinates are nonpositive.

Partition indices into [0,1] and [2,3,4,5]. The weighted split-frame bound is 2/3. Under s_Y=2, w_G=0.6, theta=0.85, the score upper bound is 0.8; B can be safely rejected by the alternative certified filter. The original H filter forwards B. A different partition [0,1,2] and [3,4,5] still cancels the residual. Partition choice is therefore a meaningful method-learning object.

C is rejected under the raw score contract (upper bound 0.4), but can pass a relative-coordinate contract. This is a difference of research objectives, not evidence that either normalization is universally superior. Compare methods under a fixed final contract when measuring filtering efficiency; compare different final contracts against independent labels when measuring recognition quality.

## 8. Uncertain frames and group-level CCC

For a known anchor and fixed n, missing member intervals [l_i,u_i] yield H in [y_a-sum(u_i)/n, y_a-sum(l_i)/n]. Unknown membership or anchor identity requires separate hypotheses or a conservative enclosure over all admissible frames. Inferred values must retain their provenance and cannot become observed evidence by normalization.

For two group intervals [a,b] and [c,d], the distance lower bound is max(0,a-d,c-b). For a fixed split partition, compute an enclosing interval for each block mean at each group node. The weighted sum of blockwise interval distances is a lower bound on every pair's split-frame distance, even when block values are correlated. It can be loose but remains conservative. Use outward rounding in floating-point implementations.

Store these summaries in the dual differential trees with membership, coordinate and method revisions. Mountain-Echo can call group-level descriptors before materializing leaf coordinates. Missing or incompatible summaries cause refinement or unresolved evidence, not automatic exclusion. A revised normalization invalidates dependent bounds and certificates unless compatibility is demonstrated.

## 9. Method family interfaces and control plane

```text
resolveFrameContract(task, perspective, methodVersion)
qualifyAnchor(candidate, contract)
constructFrame(candidate, anchor, membershipPolicy)
normalizeFrame(frame, coordinateContract)
computeDescriptor(frame, descriptorMethod)
compareDescriptor(targetCCC, candidateCCC, comparisonContract)
qualifyBound(comparison, finalScoreContract)
routeResidual(result, evidenceBudget)
```

A descriptor result carries method ID/version, frame ID/revision, coordinate units, value or interval, availability, evidence dependencies, validity status and cost accounting. A filter result carries PASS_CONDITION, REJECT_CERTIFIED or UNDETERMINED, plus certificate or reason. Passing a descriptor condition is not a final match. A heuristic rejection proposal should remain shadow evidence until its coverage consequences are explicitly authorized and measured.

The stable FIU interface separates method proposal, execution and validation. Phase 1 filler decisions do not automatically alter Phase 2 membership. Context and market outcome descriptors remain distinct from morphological geometry unless a new explicit qualification contract is adopted.

## 10. Computational economics and descriptor ordering

For N candidates and a cascade of k compatible filters, with incremental costs c_j and conditional retention rates r_j, expected work is

    C = N*sum(c_j*product(r_i for i<j))
        + N*product(r_i for i<=k)*c_f + B + M.

B and M include preparation and maintenance. For two commutative filters A and B evaluated on the same population with fixed costs, A first is cheaper when c_A*(1-r_B)<=c_B*(1-r_A), using marginal retention rates for that population. Conditional costs, shared descriptors and correlated evidence require measured joint statistics.

Illustrative example: 10,000 candidates, H cost 2, retention 0.4, split-frame cost 3, conditional retention 0.5, fine cost 50. H alone costs 220,000 units; the cascade costs 132,000 units before extra maintenance. The hypothetical saving is 40%. This is not a timing benchmark. The extra descriptor is justified only if it preserves the required match set and its additional maintenance cost is below 88,000 units.

## 11. Residual-driven framing method learning

Record collision, false exclusion, scale mismatch, missing evidence, anchor ambiguity, temporal distortion and cost residuals. Localize the cause before proposing a method change. A collision may suggest a block split; a scale mismatch may suggest a different normalization Perspective; an uncertain anchor may require upstream calling rather than a new metric.

A proposed method must specify its intended responsibility, invariances, applicability, proof obligations, dependency footprint and validation plan. Run controlled experiments against the original H baseline, holding the final qualification contract fixed where appropriate. Separate development qualification from independent validation. Retain unsuccessful proposals as evidence, and promote only versioned methods with explicit authorization.

The longer-term research direction is a differential tree of framing methods: parent methods provide shared primitives, child methods specialize under qualified conditions, and method selection itself becomes a learnable Control Plane function. Avoid combinatorial proliferation through budgets, complexity penalties, deduplication and retirement. LLM-assisted proposals may accelerate exploration but do not establish mathematical certificates or empirical effectiveness by themselves.

## 12. Testable hypotheses and validation design

| ID | Hypothesis | Test and falsification criterion |
|---|---|---|
| H1 | Split-frame bounds reduce unnecessary fine calls | Compare H-only and certified cascade on identical aligned pairs; fail if savings disappear after overhead or a valid match is excluded |
| H2 | Relative normalization improves cross-price-scale recognition | Use independently labeled multiplicative and amplitude-sensitive cases; fail if gains are offset by unacceptable amplitude confusion |
| H3 | X/Y Perspectives improve robustness to temporal and amplitude variation | Factorial ablation with frozen labels and contracts; fail if joint methods do not outperform simpler baselines at matched coverage |
| H4 | Interval descriptors reduce erroneous exclusion under missing evidence | Inject missing members and compare against complete-data reference; fail if certified exclusions are incorrect or unresolved coverage becomes unacceptable |
| H5 | Group-level block summaries improve Mountain-Echo economics | Compare exhaustive and dual-tree searches with identical output requirements; fail if construction and traversal overhead exceed savings |
| H6 | Residual-driven method selection generalizes | Freeze proposals on development data, evaluate on independent chronological data; fail if gains vanish or complexity grows without benefit |

Include synthetic translation, scaling, collision, time-warp and missing-member fixtures; compare with direct aligned distance, constrained DTW and simple normalized subsequence baselines where appropriate. Report recall, false exclusion, unresolved coverage, candidate count, descriptor cost, wall time, memory and index maintenance. Market effectiveness requires a separate point-in-time out-of-sample protocol with costs and dependence-aware uncertainty.

## 13. Executable reference fixture

The following standard-library Python fixture uses exact rational arithmetic. It checks identities and deterministic synthetic cases, not market performance.

```python
from fractions import Fraction as F

def frame(y):
    return tuple(F(v)-F(y[-1]) for v in y)

def mean(v):
    return sum(v, F(0))/len(v)

def half(z):
    return -mean(z)

def relative(y):
    assert y[-1] > 0
    return tuple(v/F(y[-1]) for v in frame(y))

def range_normalized(y):
    scale = max(y)-min(y)
    assert scale > 0
    return tuple(v/F(scale) for v in frame(y))

def error(a,b):
    assert len(a)==len(b)
    return mean([abs(x-y) for x,y in zip(a,b)])

def split(a,b,blocks):
    assert len(a)==len(b)
    assert sorted(i for block in blocks for i in block)==list(range(len(a)))
    return sum((abs(sum(a[i]-b[i] for i in block))/len(a)
                for block in blocks), F(0))

def upper(l):
    return F(2,5)+F(3,5)*max(F(0),1-l/2)

T=[100,110,103,112,106,115]
A=[v+20 for v in T]
B=[100,112,101,112,106,115]
C=[2*v for v in T]
t,a,b,c=map(frame,(T,A,B,C))
assert half(t)==half(a)==half(b)==F(22,3)
assert half(c)==F(44,3)
assert t==a and relative(T)==relative(C)
assert relative(T)!=relative(A)
assert range_normalized(T)==range_normalized(A)==range_normalized(C)
assert error(t,b)==F(2,3)
assert mean(list(map(abs,t)))==mean(list(map(abs,b)))
assert split(t,b,[[0,1,2],[3,4,5]])==0
l=split(t,b,[[0,1],[2,3,4,5]])
assert l==F(2,3) and upper(l)==F(4,5)<F(85,100)
assert upper(abs(half(t)-half(c)))==F(2,5)
assert upper(F(1,2))==F(85,100)  # equality retained
for z in (a,b,c):
    assert abs(half(t)-half(z))<=split(t,z,[[0,1],[2,3,4,5]])<=error(t,z)
    assert abs(mean(list(map(abs,t)))-mean(list(map(abs,z))))<=error(t,z)
lo=F(115)-F(546+101,6)
hi=F(115)-F(546+99,6)
assert (lo,hi)==(F(43,6),F(45,6))
assert lo<=half(t)<=hi
assert 10000*2+4000*50==220000
assert 10000*2+4000*3+2000*50==132000
print('All fixture assertions passed.')
```

## 14. Implementation roadmap and open residuals

1. Freeze the raw aligned H baseline and evidence schema.
2. Add absolute magnitude and fixed split-frame means, with certified bounds and shadow evaluation.
3. Add independently versioned relative, log, volatility and time normalization Perspectives.
4. Add uncertain descriptors and group summaries with dependency-aware invalidation.
5. Benchmark descriptor ordering, group pruning and incremental reuse.
6. Introduce controlled partition and method selection learning, followed by independent validation.

Open questions include admissible bounds for general unaligned correspondence, optimal partition construction, robust scales under regime changes, multi-anchor frames, descriptor correlations, and the tradeoff between expressive capacity and index size. These are relay opportunities, not completed implementation claims.

## 15. Research synthesis

This extension connects the original Half-Magnitude primitive to a growing family of geometric computing methods. It preserves reference decoupling, stable interfaces, multi-Perspective responsibility sharing, conditional inheritance and residual-driven method evolution. The central research opportunity is to learn not merely a better distance, but which representation, descriptor and computational granularity should be called for a particular task.

> Preserve the original evidence, normalize for an explicit computational purpose, certify exclusions under the actual downstream contract, and learn complementary framing methods through controlled residual-driven experiments.

**Associated existing figure:** [Fig-009 — Half-Magnitude Mathematical Filtering](../figures/Fig-009-Half-Magnitude-Mathematical-Filtering.png). Also see [Fig-010 — Half-Magnitude Collisions and Filtering Boundaries](../figures/Fig-010-Half-Magnitude-Collisions-and-Filtering-Boundaries.png).

**Next extension:** [EXT-006 — Progressive Reference Formation and General Structural Matching](EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md).
