# EX-008 — Pairwise Scoring Tree Fine Matching Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Executable synthetic teaching fixture  
**Scope:** Phase 3 — structural fine matching, not market prediction

## 1. Purpose and prerequisites

Phase 1 localizes candidate event sequences. Phase 2 qualifies anchor-relative frames and applies inexpensive geometric filters. Phase 3 resolves the remaining structural differences through explicit correspondence, local comparisons and a hierarchical scoring tree.

This lab follows [EX-007](EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md), [MCPMA-009](../papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md) and [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md). It illustrates the intended architecture in [Fig-011](../figures/Fig-011-Pairwise-Comparison-and-Structural-Scoring-Tree.png).

The learning objectives are to establish a reproducible correspondence contract, calculate pairwise CCC, aggregate scores without losing local evidence, qualify incomplete evidence conservatively, and turn residuals into proposals for subsequent method learning. A score is not a probability of future market success.

## 2. Canonical dataset

All curves below are synthetic. The six frame members are explicitly designated, not automatically extracted VIPs. Interior members 1–4 carry the compatible event roles P, V, P, V. Member 0 is a boundary support and member 5 is a supplied, qualified anchor for this fixture. Neither endpoint is automatically an extracted extremum. The sampling interval is 60 seconds; all members and anchor evidence are assumed available at the evaluation cutoff.

| Member | Role | Time (s) | Target T | Translation A | Collision B | Scaling C |
|---:|---|---:|---:|---:|---:|---:|
| 0 | Support | 0 | 100 | 120 | 100 | 200 |
| 1 | P | 60 | 110 | 130 | 112 | 220 |
| 2 | V | 120 | 103 | 123 | 101 | 206 |
| 3 | P | 180 | 112 | 132 | 112 | 224 |
| 4 | V | 240 | 106 | 126 | 106 | 212 |
| 5 | Anchor | 300 | 115 | 135 | 115 | 230 |

C is normally rejected by the certified Phase 2 filter under the default contract. It is included here as an exhaustive reference comparison, not as a claim that the production cascade forwards it.

## 3. Correspondence before comparison

The L1 aligned contract requires equal cardinality, order-preserving one-to-one correspondence, compatible structural roles, and corresponding qualified anchors. For this fixture the map is `[(0,0),(1,1),(2,2),(3,3),(4,4),(5,5)]`.

The map is a first-class evidence object. It must not be inferred merely from equal H values. Incompatible roles reject the L1 correspondence contract; absent evidence leaves it unresolved. L2 bounded insertions/deletions may be handled by a separately versioned alignment method. L3 general unaligned matching is outside this lab. Never silently truncate unequal sequences or substitute an invented observation.

A candidate may be outside this L1 contract without being dissimilar under every possible matching method. Record the distinction.

## 4. Pairwise CCC and reference coordinates

For each member, define X_i = t_i - t_a and D_i = y_i - y_a. The target X vector is [-300,-240,-180,-120,-60,0] seconds. Its D vector is [-15,-5,-12,-3,-9,0] price units.

Use signed candidate-minus-target residuals rY_i = D_Ci - D_Ti and rX_i = X_Ci - X_Ti. The signed residual preserves direction; its absolute value contributes to a distance. The geometric distance E_Y is the mean absolute rY over the fixed six-member frame. E_X is defined analogously in seconds.

| Member | Target D | Collision B D | Signed rY | Absolute rY |
|---:|---:|---:|---:|---:|
| 0 | -15 | -15 | 0 | 0 |
| 1 | -5 | -3 | +2 | 2 |
| 2 | -12 | -14 | -2 | 2 |
| 3 | -3 | -3 | 0 | 0 |
| 4 | -9 | -9 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 |

E_Y = 4/6 = 2/3. Both frames have H = 22/3. Signed cancellation explains the collision; it does not erase the local residuals.

Each pairwise CCC should retain member references, metric ID, unit, signed residual, absolute residual, correspondence revision, perspective, method/settings revision, evidence references and availability. The local geometric error is not the market-outcome metric Maximum Adverse Excursion, despite the possible shared abbreviation MAE.

## 5. Hierarchical scoring tree

```text
Morphological Qualification Q
├── Event Structure qE (weight 0.2)
│   └── Compatible roles and complete L1 correspondence
├── Geometric Structure qG (weight 0.6)
│   └── Mean absolute anchor-relative price residual
│       └── Six member-level residual CCC
└── Temporal Structure qX (weight 0.2)
    └── Mean absolute anchor-relative time residual
        └── Six member-level residual CCC

Companion assessments (not included in Q)
├── Market Context / Event Interference
└── Market Outcome / Effectiveness (after maturity)
```

For this minimal fixture, qE = 1 after compatible complete L1 correspondence; role incompatibility is a contract gate rather than a compensable penalty. Define qG = max(0,1-E_Y/sY), qX = max(0,1-E_X/sX), with fixed positive scales sY = 2 price units and sX = 60 seconds. Q = 0.2 qE + 0.6 qG + 0.2 qX. All scores are in [0,1]. Weights are nonnegative and sum to one. The threshold theta = 0.85 is inclusive.

Aggregate the distance before clipping the branch score. Averaging individually clipped member scores would define a different method and may invalidate the Phase 2 certificate. Richer prominence, cliff, duration and relational leaves are reserved for future revisions, not implicitly scored here.

## 6. Fine matching results

| Candidate | H distance | E_Y | qE | qG | qX | Q | Qualification |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| T | 0 | 0 | 1 | 1 | 1 | 1 | PASS |
| A | 0 | 0 | 1 | 1 | 1 | 1 | PASS |
| B | 0 | 2/3 | 1 | 2/3 | 1 | 4/5 | REJECT |
| C | 22/3 | 22/3 | 1 | 0 | 1 | 2/5 | REJECT |

B loses 0.2 root-score units through its geometric branch. Its two nonzero member residuals each contribute 1/3 to E_Y. Under the unsaturated linear branch in B, each contributes 0.1 to root-score loss. In general, clipped scores are nonlinear; do not claim additive member attribution without a defined attribution method.

A passes because the selected raw-price anchor-relative metric is translation invariant. C fails because this metric is scale sensitive. A normalized metric could yield a different result; that would be a different contract.

## 7. Temporal residual experiment

Define candidate F with target prices and times [0,60,120,210,240,300]. All roles and anchors remain compatible. Only member 3 has a nonzero temporal residual of +30 seconds. E_X = 30/6 = 5 seconds, qX = 11/12, Q = 59/60. F passes at theta = 0.85, but the temporal residual remains useful evidence. This demonstrates that a passing root score does not imply identical structure.

## 8. Missing evidence and conservative qualification

For fixed branch weights w_j, observed branch scores contribute L = sum(w_j q_j) over observed branches. Coverage c = sum(w_j) over those branches. If missing branch scores are bounded only by [0,1], the root interval is [L, L+1-c]. Coverage is weighted evidence availability, not statistical confidence.

| Known evidence | Coverage | Score interval | Decision at 0.85 |
|---|---:|---|---|
| qE=1, qG=1, qX unknown | 0.8 | [0.8,1] | UNRESOLVED |
| qE=1, qG=0, qX unknown | 0.8 | [0.2,0.4] | REJECT |
| qE=1, qX=1, qG unknown | 0.4 | [0.4,1] | UNRESOLVED |

Reject when the upper bound is strictly below theta or a verified mandatory veto applies. Pass when the lower bound is at least theta and mandatory gates are satisfied. Otherwise return UNRESOLVED. For example, with weights 0.7 and 0.3, observed score 0.9 in the first branch gives [0.63,0.93], unresolved at 0.8.

An unavailable anchor or correspondence is a mandatory unresolved gate. A known incompatible L1 role is a verified veto. Missing branch evidence must not be converted to zero, nor should observed weights be silently renormalized. These intervals are deterministic enclosures under the stated contract, not confidence intervals.

## 9. Phase 2 certificate and Phase 3 consistency

With equal aligned membership, the triangle inequality gives Delta_H = |H_T-H_C| <= E_Y. Therefore Q <= U_Q = 1-wG+wG max(0,1-Delta_H/sY), provided other branches are bounded by one and the fixed geometric branch uses the stated mean absolute error.

For C, U_Q = 0.4 < 0.85, so the Phase 2 rejection is certified. For B, U_Q = 1; Phase 2 cannot reject B by this certificate, although Phase 3 rejects it. At equality U_Q = theta, retain. A tolerance-only rejection is not automatically certified. Changes to correspondence, membership, weights, scale or aggregation invalidate the old certificate unless compatibility is demonstrated. See [EX-007](EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md) for the split-frame extension.

## 10. Control Plane and method comparison

```yaml
method: aligned-scoring-tree@0.1.0
perspective: raw-price-anchor-relative
correspondence: fixed-order-one-to-one
membership: explicit-six-members-anchor-included
scales: {price: 2, time_seconds: 60}
weights: {event: 0.2, geometry: 0.6, temporal: 0.2}
threshold: 0.85
boundary: inclusive
missing_policy: conservative_interval
mandatory_gates: [qualified_anchor, compatible_correspondence]
context_policy: separate_assessment
```

These are local lab settings, not calibrated market defaults. Under alternative weights (0.3,0.4,0.3), B scores 13/15 and passes at 0.85; at 0.90 it rejects. The pairwise residual evidence is unchanged. Only the aggregation and qualification decisions need revision if their dependencies are compatible. This is a controlled comparison, not evidence that the alternative weights are superior.

## 11. Executable Python reference implementation

Save the following block as `ex008.py` and run with Python 3. No third-party packages are required. Exact rational arithmetic avoids floating-point ambiguity at qualification boundaries.

```python
from fractions import Fraction as F

T = [100, 110, 103, 112, 106, 115]
A = [x + 20 for x in T]
B = [100, 112, 101, 112, 106, 115]
C = [2*x for x in T]
TIMES = [0, 60, 120, 180, 240, 300]
ROLES = ('support', 'P', 'V', 'P', 'V', 'anchor')
W = (F(1,5), F(3,5), F(1,5))
THETA = F(17,20)

def relative(values):
    if not values or values[-1] is None:
        raise ValueError('qualified anchor required')
    return [None if x is None else F(x)-F(values[-1]) for x in values]

def mean_abs(residuals):
    if any(x is None for x in residuals):
        return None
    return sum(map(abs, residuals), F(0))/len(residuals)

def residuals(target, candidate):
    if len(target) != len(candidate):
        raise ValueError('incompatible membership')
    return [None if a is None or b is None else b-a
            for a,b in zip(target,candidate)]

def branch(error, scale):
    return None if error is None else max(F(0), 1-error/scale)

def interval(scores, weights=W):
    if len(scores) != len(weights) or any(w < 0 for w in weights) or sum(weights) != 1:
        raise ValueError('invalid weights')
    if any(q is not None and not 0 <= q <= 1 for q in scores):
        raise ValueError('invalid score')
    lo = sum((w*q for w,q in zip(weights,scores) if q is not None), F(0))
    coverage = sum((w for w,q in zip(weights,scores) if q is not None), F(0))
    return lo, lo+1-coverage, coverage

def decide(bounds, theta=THETA, gate='PASS'):
    lo,hi,_ = bounds
    if gate == 'REJECT' or hi < theta:
        return 'REJECT'
    if gate == 'PASS' and lo >= theta:
        return 'PASS'
    return 'UNRESOLVED'

def fine_match(prices, times=TIMES, roles=ROLES, weights=W, theta=THETA):
    if len(prices) != 6 or len(times) != 6 or len(roles) != 6:
        return {'decision':'OUTSIDE_L1_CONTRACT'}
    if any(r is not None and r != t for r,t in zip(roles,ROLES)):
        return {'decision':'REJECT', 'reason':'role incompatibility'}
    if any(r is None for r in roles) or prices[-1] is None or times[-1] is None:
        return {'decision':'UNRESOLVED', 'reason':'mandatory evidence missing'}
    if any(b <= a for a,b in zip(times,times[1:]) if a is not None and b is not None):
        return {'decision':'OUTSIDE_L1_CONTRACT', 'reason':'non-increasing time'}
    ry = residuals(relative(T), relative(prices))
    rx = residuals(relative(TIMES), relative(times))
    ey,ex = mean_abs(ry),mean_abs(rx)
    scores = (F(1),branch(ey,F(2)),branch(ex,F(60)))
    bounds = interval(scores,weights)
    return dict(decision=decide(bounds,theta), correspondence=list(zip(range(6),range(6))),
                ry=ry,rx=rx,ey=ey,ex=ex,scores=scores,bounds=bounds)

def half_magnitude(prices):
    return -sum(relative(prices),F(0))/len(prices)

def upper_bound(prices):
    dh = abs(half_magnitude(T)-half_magnitude(prices))
    return 1-W[1]+W[1]*branch(dh,F(2))

for name,prices,expected in [('T',T,F(1)),('A',A,F(1)),('B',B,F(4,5)),('C',C,F(2,5))]:
    r = fine_match(prices)
    assert r['bounds'] == (expected,expected,F(1))
    assert expected <= upper_bound(prices)
    print(name, 'E_Y=',r['ey'],'Q=',expected,r['decision'])
assert half_magnitude(T) == half_magnitude(B) == F(22,3)
assert fine_match(B)['ry'] == [0,2,-2,0,0,0]
assert upper_bound(C) == F(2,5) < THETA
assert fine_match(T,[0,60,120,210,240,300])['bounds'][0] == F(59,60)
assert fine_match(T,[0,60,None,180,240,300])['bounds'] == (F(4,5),F(1),F(4,5))
assert fine_match(C,[0,60,None,180,240,300])['decision'] == 'REJECT'
assert fine_match(T[:-1]+[None])['decision'] == 'UNRESOLVED'
assert fine_match(T,roles=('support','V','V','P','V','anchor'))['decision'] == 'REJECT'
assert fine_match(T[:-1])['decision'] == 'OUTSIDE_L1_CONTRACT'
assert decide((THETA,THETA,F(1))) == 'PASS'
assert decide((F(1),F(1),F(1)),gate='UNRESOLVED') == 'UNRESOLVED'
assert fine_match(B,weights=(F(3,10),F(2,5),F(3,10)))['bounds'][0] == F(13,15)
assert fine_match(B,weights=(F(3,10),F(2,5),F(3,10)),theta=F(9,10))['decision'] == 'REJECT'
print('All fixture assertions passed.')
```

## 12. Residual localization and learning loop

Store the root score, branch scores and residual paths, not merely PASS/REJECT. For B, the principal path is `Morphology/Geometry/AnchorDelta/Member[1,2]`. For F it is `Morphology/Temporal/AnchorTime/Member[3]`. For missing evidence, route to the responsible upstream FIU rather than treating absence as a geometric discrepancy.

A comparison record should carry target and candidate revision references, correspondence, frame and anchor references, score interval, weighted coverage, mandatory gates, local residuals, qualification, method/settings/perspective revisions, observation cutoff and decision availability. Preserve context assessment as a separate reference.

Use the residuals to propose alternative correspondence, metric, scale, weighting or tree structures. Run alternatives against frozen evidence, then validate on independent cases. A higher score on a selected counterexample is not sufficient for method promotion. Retain failed proposals and counterexamples as CDE resources. In Two-Ways CCC terms, forward comparison yields qualification; reverse inspection of residual paths proposes additional computation or revised methods, not automatic causal explanations.

## 13. Computational economics and limitations

For n fixed aligned members and f constant-cost features, local comparisons require O(nf) work; tree aggregation is linear in the number of score nodes. Full pairwise relation features may require O(n²), and general alignment may require O(mn) dynamic programming. The reference code deliberately omits production indexing, automatic anchor discovery, general alignment, parallel execution and empirical calibration.

Cache member-level CCC independently of root weights when dependencies permit. A threshold-only revision can reuse the score; a weight revision can reuse compatible branch scores; a changed anchor or correspondence generally invalidates dependent local residuals. Keep execution status separate from structural qualification. Market outcome and economic performance require separate point-in-time evaluation and independent data.

## 14. Exercises and expected answers

| Exercise | Task | Expected result |
|---|---|---|
| E01 | Translate every target price by 50 | Q=1 under the raw anchor-relative contract |
| E02 | Compare B using H only | H distance zero; no distinction by H alone |
| E03 | Inspect B's geometric residuals | +2 and -2 at members 1 and 2; E_Y=2/3 |
| E04 | Set theta=0.8 for B | PASS at equality |
| E05 | Use weights 0.3,0.4,0.3 for B | Q=13/15; PASS at 0.85 |
| E06 | Delay member 3 by 30 seconds | E_X=5; Q=59/60 |
| E07 | Remove member 2 time evidence | For T, interval [0.8,1]; UNRESOLVED |
| E08 | Remove anchor price evidence | Mandatory gate UNRESOLVED |
| E09 | Change member 1 role from P to V | L1 role veto; do not infer general dissimilarity |
| E10 | Attach different earnings contexts to T and A | Morphological Q unchanged; context assessed separately |

Acceptance requires reproducing the exact fixture scores, preserving residual signs, retaining equality boundaries, routing missing evidence, and distinguishing morphological qualification from market effectiveness. All numeric examples are synthetic; no empirical accuracy or speedup is claimed.

**Engineering principle:** Aggregate evidence to qualify structure, preserve local residuals to explain computational differences, and evolve the scoring method without rewriting the underlying observations.

**Next lab:** [EX-009 — End-to-End Three-Phase Search Lab](EX-009-End-to-End-Three-Phase-Search-Lab.md).
