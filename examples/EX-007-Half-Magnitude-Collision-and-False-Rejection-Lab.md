# EX-007 — Half-Magnitude Collision and False Rejection Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Synthetic reference experiment  
**Prerequisites:** EX-003, EX-006; SPEC-008, SPEC-009

## 1. Objective

This lab investigates two distinct limitations of a low-cost geometric filter: descriptor collisions and premature rejection. A collision is not necessarily a recognition error: it may simply transfer additional work to Phase 3. A false rejection, by contrast, removes a candidate that would qualify under the frozen downstream contract.

The objective is to learn the boundary of a method rather than demand that every method solve the entire matching problem. Counterexample-Driven Evolution (CDE) provides a route from observed residuals to alternative filtering methods and independently qualified revisions.

![Half-Magnitude collisions and filtering boundaries](../figures/Fig-010-Half-Magnitude-Collisions-and-Filtering-Boundaries.png)

## 2. Frozen experimental contract

Use six manually designated frame members, equally spaced at 60-second intervals, with the last member as an observed anchor. Include the anchor in the frame. Assume Phase 1 has supplied compatible roles and all necessary evidence is available. This is not an automatic VIP extraction experiment.

For a price vector y, define anchor deltas D_i = y_i - y_a and signed Half-Magnitude H = -mean(D). For two frames define:

- h = abs(H_T - H_C).
- e = mean(abs(D_Ti - D_Ci)), under fixed one-to-one correspondence.
- q_G = max(0, 1 - e/s_Y), with s_Y = 2 price units.
- Q = 0.2 q_E + 0.6 q_G + 0.2 q_T, with q_E = q_T = 1 for this fixture.
- Final qualification: Q >= 0.85, with mandatory gates satisfied.

These are illustrative settings, not market-calibrated defaults. H is a signed anchor-to-mean descriptor, not half the peak-to-peak range.

## 3. Canonical and adversarial fixtures

| ID | Prices | Purpose |
|---|---|---|
| T | 100, 110, 103, 112, 106, 115 | Target |
| A | 120, 130, 123, 132, 126, 135 | Translation |
| B | 100, 112, 101, 112, 106, 115 | Collision |
| C | 200, 220, 206, 224, 212, 230 | Scaling |
| D | 100.4, 110.4, 103.4, 112.4, 106.4, 115 | Near match |
| E | 100.6, 110.6, 103.6, 112.6, 106.6, 115 | Exact qualification boundary |

The target is a reference, not a counted candidate. All five candidates are synthetic and intentionally selected to expose different behaviors. Their frequency is not representative of market data.

## 4. Collision experiment

T and B both have sum 646 and anchor 115. Consequently H_T = H_B = 22/3. Their anchor-delta vectors are:

```text
T: -15, -5, -12, -3, -9, 0
B: -15, -3, -14, -3, -9, 0
B-T: 0, 2, -2, 0, 0, 0
```

Signed residuals cancel in the mean. The mean absolute residual does not cancel: e = 4/6 = 2/3. Thus q_G = 2/3 and Q = 4/5, below 0.85.

A has the same H and the same anchor-delta vector as T. It qualifies. The distinction between A and B demonstrates why equality of a descriptor is not equality of a structure.

## 5. False rejection experiment

Choose an aggressive heuristic tolerance tau = 1/4. Reject when h > tau, without checking downstream qualification.

D has five non-anchor residuals of +0.4 and one zero residual. Therefore h = e = 1/3, q_G = 5/6, and Q = 9/10. D qualifies downstream but is rejected by the heuristic.

E has five residuals of +0.6 and one zero. Hence h = e = 1/2, Q = 17/20 = 0.85. It also qualifies at the inclusive boundary, but the aggressive heuristic rejects it.

Neither example requires missing observations or alignment ambiguity. False rejection can arise even with complete, aligned evidence when the filter contract is incompatible with the downstream contract.

## 6. Certified rejection

By the triangle inequality, h <= e. Under the frozen score contract:

```
U_Q = 1 - w_G + w_G * max(0, 1 - h/s_Y)
Q <= U_Q
```

Reject safely only if U_Q < theta. Equality is retained. For theta = 0.85, w_G = 0.6, s_Y = 2, the implied necessary condition is h <= 0.5. This follows by solving the bound on its linear branch. The strict exclusion boundary is h > 0.5.

A practical two-gate implementation may additionally require h > tau before evaluating the certificate. This is conservative: it can retain more candidates, but cannot introduce false rejection if the certificate is valid. A tolerance of 2 is used in EX-006; here we deliberately use 0.25 to expose the distinction between heuristic and certified modes.

The certificate depends on identical compatible membership, equal weights in H and MAE, fixed correspondence, the common positive scale, and the specified score aggregation. Changing these assumptions requires requalification. If the score threshold is at or below 1-w_G, this bound alone cannot strictly exclude any candidate. If w_G = 0, H provides no exclusion through this bound.

## 7. Expected results

| Candidate | H distance | MAE | Q | Heuristic tau=.25 | Certified two-gate | Reference |
|---|---:|---:|---:|---|---|---|
| A | 0 | 0 | 1 | Forward | Forward | Pass |
| B | 0 | 2/3 | .8 | Forward | Forward | Reject |
| C | 22/3 | 22/3 | .4 | Reject | Reject | Reject |
| D | 1/3 | 1/3 | .9 | Reject | Forward | Pass |
| E | 1/2 | 1/2 | .85 | Reject | Forward | Pass |

Let G be the set of downstream-qualified candidates and R the set rejected by the filter. False rejection rate is |G intersect R| / |G|. Report undefined if G is empty. Filter recall is 1 minus that rate, on the same candidate universe.

| Metric | Aggressive heuristic | Certified two-gate |
|---|---:|---:|
| Rejected | 3/5 | 1/5 |
| Forwarded | 2/5 | 4/5 |
| False rejections | 2 | 0 |
| Conditional filter recall | 1/3 | 3/3 |
| Nonqualifying candidates forwarded | 1 | 1 |

These are exact fixture results, not statistical estimates. End-to-end recall also depends on Phase 1 coverage and other stages.

## 8. Missing membership and uncertain H

Removing a non-anchor member y_k from a complete n-member frame while holding the anchor fixed changes H by (y_k - mean(y))/(n-1). For T, removing the price 100 changes H from 22/3 to 5.8, a difference of -23/15. This is a changed membership contract, not evidence that the original pattern is different.

If a required observation is missing, do not silently remove it or impute zero. If the missing price is known only to lie in [99,101], with the other five values fixed, the original six-member H lies in [43/6,45/6]. The interval encloses the true H. A deterministic enclosure is not a statistical confidence interval.

For compatible intervals T=[L_T,U_T] and C=[L_C,U_C], a lower bound on distance is max(0,L_T-U_C,L_C-U_T). An upper bound is max(abs(L_T-U_C),abs(U_T-L_C)). For [7,8] and [9,10], the distance lies in [1,3]. At tau=2, the tolerance decision is undetermined. A separate certified score bound may still exclude if its assumptions hold. Otherwise retain and route the missing evidence upstream.

## 9. Alternative low-cost descriptor: split-frame means

Partition the six aligned members into two fixed groups of three. Define H_g = -mean(D_i in group g). A stronger lower bound is

```
L_split = sum_g (n_g/n) * abs(H_Tg - H_Cg)
h <= L_split <= e
```

The first inequality follows from the triangle inequality over groups; the second follows within each group. This is valid only for the same fixed partition and correspondence. It costs more summary storage and computation than a single H, but can expose cancellations across groups.

For B, both nonzero residuals are in the first group and cancel, so this particular split still gives zero. An alternative fixed partition [0,1] and [2,3,4,5] yields L_split = 2/3 and a score upper bound of .8, sufficient to reject B. This is a counterexample-driven proposal, not evidence that this partition generalizes. Freeze the partition before independent validation; do not choose it retrospectively on the test set.

## 10. Shadow evaluation and CDE

Run a proposed heuristic in shadow mode: record proposed rejection but forward the candidate to the reference matcher. Record candidate ID, frame contract, method and policy revisions, H, tolerance, score bound, reference Q, final qualification, evidence refs and residual category.

Use the following residual categories:

| Category | Interpretation | Next responsibility |
|---|---|---|
| COLLISION | H equal, structure fails | Propose additional summaries |
| FALSE_REJECTION | Proposed reject, reference passes | Revise policy or certificate |
| CONTRACT_MISMATCH | Incompatible frame or score | Resolve settings and dependencies |
| MISSING_EVIDENCE | Required evidence unavailable | Route upstream or retain unresolved |
| COST_RESIDUAL | Filter overhead exceeds savings | Reorder or disable filter |

Method proposal, execution and validation are distinct responsibilities. Preserve the original evidence and method lineage. Compare revisions on chronological development data, then on independent held-out data. For exhaustive matching, activate only certified exclusion; a validated heuristic can still be useful in explicitly approximate search with disclosed coverage limitations.

## 11. Computational economics

For N candidates, filter cost c_H, fine matching cost c_F and retained fraction r, the simplified cost is N(c_H+r*c_F). It improves on direct matching when c_H < (1-r)c_F. Include preparation, summary storage, certificate checking, index maintenance, shadow execution and output in a real benchmark.

For the five fixtures, assume c_H=2 and c_F=50. Direct cost is 250; certified two-gate cost is 210; aggressive heuristic cost is 110 but loses two qualified candidates. The apparent cost advantage of the heuristic is not a valid like-for-like exhaustive-search improvement. These are hypothetical cost units.

## 12. Reference implementation (Python 3)

The following standard-library-only code uses exact rational arithmetic. It implements the frozen fixture contract, not a production market search engine.

```python
from fractions import Fraction as F

T = [100,110,103,112,106,115]
C = {
    'A': [120,130,123,132,126,135],
    'B': [100,112,101,112,106,115],
    'C': [200,220,206,224,212,230],
    'D': ['100.4','110.4','103.4','112.4','106.4',115],
    'E': ['100.6','110.6','103.6','112.6','106.6',115],
}
W, S, THETA, TAU = F(3,5), F(2), F(17,20), F(1,4)

def mean(xs):
    if not xs:
        raise ValueError('empty frame')
    return sum(xs, F(0))/len(xs)

def frame(y):
    if len(y) != 6 or any(v is None for v in y):
        raise ValueError('incomplete or incompatible frame')
    y = list(map(F,y))
    return [v-y[-1] for v in y]

def upper(d):
    return 1-W+W*max(F(0),1-d/S)

def compare(y):
    t,c = frame(T),frame(y)
    residual = [b-a for a,b in zip(t,c)]
    h = abs(mean(residual))
    e = mean([abs(v) for v in residual])
    q = upper(e)
    u = upper(h)
    assert h <= e and q <= u
    return h,e,q,h>TAU,h>TAU and u<THETA,q>=THETA

rows = {k:compare(v) for k,v in C.items()}
for k,r in rows.items():
    print(k, *(str(v) for v in r))
good = {k for k,r in rows.items() if r[5]}
heuristic = {k for k,r in rows.items() if r[3]}
certified = {k for k,r in rows.items() if r[4]}
assert good == {'A','D','E'}
assert heuristic == {'C','D','E'}
assert certified == {'C'}
assert good & heuristic == {'D','E'}
assert not good & certified
assert rows['B'][:3] == (F(0),F(2,3),F(4,5))
assert rows['E'][2] == THETA
assert upper(F(1,2)) == THETA

r = [b-a for a,b in zip(frame(T),frame(C['B']))]
def split_bound(groups):
    assert sorted(i for g in groups for i in g) == list(range(6))
    return sum(F(len(g),6)*abs(mean([r[i] for i in g])) for g in groups)
assert split_bound([[0,1,2],[3,4,5]]) == 0
assert split_bound([[0,1],[2,3,4,5]]) == F(2,3)
assert upper(split_bound([[0,1],[2,3,4,5]])) < THETA
assert F(115)-mean(list(map(F,T[1:]))) == F(29,5)
assert F(115)-mean(list(map(F,T[:-1]))) == F(44,5)
assert F(115)-mean(list(map(F,T))) == F(22,3)
print('All fixture assertions passed.')
```

## 13. Exercises and expected answers

1. Translate T by +50. H and anchor deltas remain unchanged.
2. Scale T by 3. H becomes 22 and the raw-price metric changes; scale invariance requires another contract.
3. Set tau=0.5. D and E are retained by the heuristic; this happens to agree with the necessary condition for this frozen score.
4. Lower theta to 0.4. No strict certified rejection is possible using the H score bound alone.
5. Set w_G=0.4 and theta=.85. The necessary H bound becomes .75 under the same scale and aggregation.
6. Remove the anchor from H membership only. H becomes 8.8 for T; the previous six-member certificate is no longer applicable without a new proof.
7. Explain why B is not a false rejection. It is forwarded and subsequently rejected by the reference matcher.
8. Compare the two split partitions. Only the second separates the opposing residuals in B; neither has been validated on independent data.
9. Introduce unknown anchor evidence. Return unresolved; do not construct a numerical H from a fabricated anchor.
10. Design a shadow benchmark. Freeze the candidate universe, score contract, policy revisions and chronological splits; measure false rejection, retention, cost and coverage separately.

## 14. Engineering handoff and research boundaries

Inputs: qualified anchor refs, frame summary refs, perspective and metric IDs, resolved control contract, downstream score contract. Outputs: PASS/FORWARD, REJECT or UNDETERMINED, rejection class, evidence and certificate refs, dependencies and residuals. FORWARD is a pipeline action, not final qualification. An invalid contract is an execution error rather than a negative match.

Related specifications: [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md). Continue with [EX-008](EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md). Group-level extensions are developed in SPEC-013 and EX-014.

The split-frame proposal, threshold settings and cost model require independent validation. The fixture proves only the stated arithmetic and illustrates the conditional mathematical certificate. No real-market effectiveness, speedup or generalization is claimed. Repository links are planned relative paths and should be checked during release integration.

> Learn not merely how to reject more candidates, but under which computational contracts rejection is qualified. Preserve collisions and false rejections as distinct residual resources for growing method intelligence.
