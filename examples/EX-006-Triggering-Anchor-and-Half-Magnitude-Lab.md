# EX-006 — Triggering Anchor and Half-Magnitude Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic, reproducible engineering lab; not empirical market validation  
**Prerequisites:** EX-001, EX-003, EX-004; SPEC-007 and SPEC-008

![Triggering-anchor-based VIP framing](../figures/Fig-008-Triggering-Anchor-Based-VIP-Framing.png)

## 1. Purpose

Phase 1 localizes candidate windows using an event language and proposes anchor hypotheses. Phase 2 establishes a qualified common reference and evaluates inexpensive geometric descriptors. Phase 3 retains responsibility for detailed correspondence and structural similarity.

This lab demonstrates the transition from an anchor hypothesis to a qualified frame, the signed Half-Magnitude (H) descriptor, and its use in a conservative filtering cascade. The central lesson is that a lossy descriptor can be useful without being a complete representation of the pattern.

## 2. Canonical dataset and experimental contract

All observations below are synthetic. Time is measured in seconds and price in common price units. The six frame members are manually designated; they are not a claim that an automatic P/V extractor recognizes six extrema. In the canonical curve, the four interior P/V events are P V P V. The terminal sample is assigned an anchor role by the fixture, not automatically classified as a peak.

| Member | Time | Target T | Translation A | Scaling B | Collision C |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 100 | 120 | 200 | 100 |
| 1 | 60 | 110 | 130 | 220 | 112 |
| 2 | 120 | 103 | 123 | 206 | 101 |
| 3 | 180 | 112 | 132 | 224 | 112 |
| 4 | 240 | 106 | 126 | 212 | 106 |
| 5 | 300 | 115 | 135 | 230 | 115 |

Assume Phase 1 has supplied compatible candidate hypotheses for all four curves. This lab does not perform global localization. The frame contract is equal-weight, raw-price, six-member, anchor-included, fixed one-to-one alignment, with identical relative times. All samples are available at the decision cutoff of 300 seconds in this fixture. A real anchor may require additional confirmation evidence and a later cutoff.

## 3. Anchor qualification

An Anchor Hypothesis is not a Qualified Triggering Anchor. The latter requires an observed reference member, compatible role, valid price and time, membership in the candidate interval, and evidence available at the decision cutoff.

| Case | Evidence | Result |
|---|---|---|
| A1 | Index 5, observed price 115, role compatible, available at 300 | QUALIFIED |
| A2 | Index 5, observation unavailable | UNRESOLVED |
| A3 | Index 5, confirmation available at 360, cutoff 300 | UNRESOLVED |
| A4 | Index 6 outside the six-member window | REJECT |
| A5 | Observed member with incompatible anchor role | REJECT |

An unresolved anchor must not be replaced by a guessed price or treated as a zero delta. Route the residual to evidence recovery or anchor qualification. A rejected hypothesis does not prove that all alternative anchors in the window are invalid.

## 4. Construct the anchor-relative VIP frame

For member i and qualified anchor a:

$$X_i=t_i-t_a,\qquad D_i=y_i-y_a.$$

For T, the anchor is (300, 115).

| i | X (s) | D (price units) |
|---:|---:|---:|
| 0 | -300 | -15 |
| 1 | -240 | -5 |
| 2 | -180 | -12 |
| 3 | -120 | -3 |
| 4 | -60 | -9 |
| 5 | 0 | 0 |

The anchor defines the origin, not necessarily the maximum or minimum. Positive and negative D values are valid. The anchor role is independent of the event token. The frame must retain member identities, anchor reference, metric, units, perspective, method revision, membership revision and evidence cutoff.

Phase 1 filler qualification does not automatically remove members from this frame. Frame membership is independently resolved by the Phase 2 contract.

## 5. Compute signed Half-Magnitude

For a nonempty equal-weight frame M with n members:

$$H=y_a-\frac{1}{n}\sum_{i\in M}y_i=-\frac{1}{n}\sum_{i\in M}D_i.$$

For T, the price sum is 646 and n=6. Therefore H=115−646/6=22/3, approximately 7.333333.

The name Half-Magnitude identifies this specific descriptor. It does not mean half the price range, half the peak-to-valley amplitude, or an absolute magnitude. Do not take the absolute value of H itself. The distance between two compatible H values is absolute.

| Frame convention | Sum | n | H |
|---|---:|---:|---:|
| All six members | 646 | 6 | 22/3 |
| Anchor excluded | 531 | 5 | 44/5 |
| Remove indices 2 and 3 | 431 | 4 | 29/4 |
| Anchor index 3, all six (retrospective) | 646 | 6 | 13/3 |
| Anchor index 3, prefix through index 3 | 425 | 4 | 23/4 |

The fourth row uses observations after its anchor and is only a retrospective mathematical example. It is not executable at time 180. Different membership and reference contracts cannot be mixed silently.

## 6. Translation, scaling and collision

For y'=ay+b with positive a and unchanged membership and anchor role, H'=aH. Thus raw-price H is translation invariant but not scale invariant.

| Candidate | Price sum | Anchor | H | Distance from T |
|---|---:|---:|---:|---:|
| T | 646 | 115 | 22/3 | 0 |
| A | 766 | 135 | 22/3 | 0 |
| B | 1292 | 230 | 44/3 | 22/3 |
| C | 646 | 115 | 22/3 | 0 |

Candidate C has the same H as T but different local geometry. Candidate B has the same shape under positive scaling, yet differs in the raw-price metric. Rejecting B is appropriate only relative to a contract that requires raw-price similarity. A scale-normalized perspective may retain it; that is a different experiment and requires its own metric identity and validation.

![Half-Magnitude filtering](../figures/Fig-009-Half-Magnitude-Mathematical-Filtering.png)

## 7. Filtering and qualification

Define delta_H=|H_T−H_C|. An illustrative tolerance is tau=2 price units, with equality retained. A candidate within tolerance is forwarded, not declared a final match. A candidate outside tolerance is not automatically safe to exclude.

Under fixed aligned equal-weight membership, define the downstream geometric error e=mean(|D_Ti−D_Ci|). By the triangle inequality, delta_H <= e. For geometric score q_G=max(0,1−e/s_Y), with s_Y=2, and fixed geometric branch weight w_G=0.6, all other branches bounded above by 1, the root score satisfies:

$$Q\le U_Q=1-w_G+w_G\max(0,1-\delta_H/s_Y).$$

With final threshold theta=0.85, a strict U_Q < theta is a safe rejection certificate under these assumptions. This lab uses the conjunction delta_H > tau and U_Q < theta for its Phase 2 safe-rejection policy. The H tolerance alone is only a heuristic unless independently established as a necessary condition.

| Candidate | delta_H | U_Q | Phase 2 | Phase 3 reference Q |
|---|---:|---:|---|---:|
| T | 0 | 1 | FORWARD | 1 |
| A | 0 | 1 | FORWARD | 1 |
| B | 22/3 | 0.4 | SAFE_REJECT | 0.4 |
| C | 0 | 1 | FORWARD | 0.8 |

Phase 3 reference scores assume compatible event roles and identical times, with event and temporal scores both 1. C has e=2/3 and q_G=2/3. It fails theta=0.85 despite passing the H filter. This collision is the subject of EX-007.

If alignment, weights, metric, membership or score mapping changes, revalidate the certificate. In shadow mode, a heuristic rejection is recorded as proposed rejection and forwarded for evaluation. Do not report exhaustive coverage if heuristic exclusions are unverified.

## 8. Missing evidence and uncertain H

If a non-anchor member k is omitted from a complete frame with mean mu and n>1, the changed descriptor satisfies H'−H=(y_k−mu)/(n−1). For T, omitting index 2 yields H'=6.4, a change of −14/15. This is a changed membership calculation, not a recovery of missing evidence.

If index 2 is unknown but certified to lie in [102,104], the other five prices sum to 543. The full six-member H lies in [43/6,45/6]. Without such bounds, do not fabricate an interval.

For deterministic enclosures T=[L_T,U_T], C=[L_C,U_C], the minimum distance is max(0,L_T−U_C,L_C−U_T) and maximum distance is max(|L_T−U_C|,|U_T−L_C|). For T=[7,8] and C=[9,10], distance lies in [1,3]. At tau=2, the tolerance decision is UNDETERMINED. Retain the candidate and request evidence or proceed to a compatible downstream method. These intervals are deterministic bounds, not statistical confidence intervals.

## 9. Control Plane and FIU handoff

Illustrative settings (not calibrated defaults):

```yaml
perspective: raw-price-anchor-frame@0.1.0
anchor_role: terminal_fixture_member
membership: explicit_equal_weight_anchor_included
metric: half_magnitude_raw
unit: price_unit
tolerance: 2
boundary: inclusive
unknown_policy: retain_and_route
rejection_policy: certified_only
scoring_contract:
  alignment: fixed_one_to_one
  geometric_scale: 2
  geometric_weight: 0.6
  final_threshold: 0.85
```

The Phase 2 FIU consumes a candidate reference and resolved contract, qualifies its anchor, constructs a frame summary, and emits a qualification decision with H, distance, evidence, dependency references, and certificate if applicable. Distinguish execution failure from structural rejection. Incompatible contracts return INVALID_CONTRACT; missing evidence returns UNDETERMINED. A forward decision is not an occurrence qualification.

## 10. Lazy framing and computational reuse

The full frame costs O(n) to materialize. H requires only anchor price, sum and count. For a compatible contiguous interval, a precomputed price prefix sum supports O(1) summary queries after O(N) preparation. Arbitrary VIP membership needs its own compatible summary or a scan; raw-sample prefix sums do not automatically represent VIP subsets.

For fixed membership and n, H_new=H_old+delta_anchor−delta_sum/n. If the anchor is a member, its price change contributes to both terms. For T, increasing the anchor by 3 changes H by 3−3/6=2.5, yielding 59/6. This assumes no membership or role revision. A changed tolerance can reuse H but must requalify decisions and affected certificates.

A hypothetical workload of 100,000 localized candidates, H cost 2 units, fine matching cost 50 units, and retained fraction 0.2 costs 1.2 million units versus 5 million for direct fine matching, a 76% reduction before preparation, certificate, maintenance and output costs. These are assumed costs, not measured performance. Measure false rejection against exhaustive Phase 3 on the same candidate universe before adopting heuristic pruning.

## 11. Executable Python reference implementation

Python 3 standard library only. Exact rational arithmetic makes equality boundaries reproducible. This fixture implementation is deliberately narrower than the full SPEC interfaces.

```python
from fractions import Fraction as F

T = [100, 110, 103, 112, 106, 115]
A = [x + 20 for x in T]
B = [2*x for x in T]
C = [100, 112, 101, 112, 106, 115]

def qualify_anchor(y, a, available_at, cutoff, role_ok=True):
    if not 0 <= a < len(y) or not role_ok:
        return 'REJECT'
    if y[a] is None or available_at is None or available_at > cutoff:
        return 'UNRESOLVED'
    return 'QUALIFIED'

def frame(y, a, members):
    if not members or len(set(members)) != len(members):
        raise ValueError('invalid membership')
    if not 0 <= a < len(y) or any(not 0 <= i < len(y) for i in members):
        raise ValueError('invalid index')
    if y[a] is None or any(y[i] is None for i in members):
        raise ValueError('unresolved observation')
    return [(60*(i-a), F(y[i])-F(y[a])) for i in members]

def half_magnitude(y, a=5, members=tuple(range(6))):
    d = frame(y, a, members)
    return -sum(v for _, v in d)/len(d)

def compare(t, c, tau=F(2), theta=F(17,20), w=F(3,5), scale=F(2)):
    # Fixed compatible six-member contract only.
    if len(t) != 6 or len(c) != 6 or scale <= 0 or not 0 <= w <= 1:
        raise ValueError('incompatible contract')
    dh = abs(half_magnitude(t)-half_magnitude(c))
    upper = 1-w+w*max(F(0), 1-dh/scale)
    decision = 'SAFE_REJECT' if dh > tau and upper < theta else 'FORWARD'
    # Exhaustive reference score for lab verification, not production pruning.
    td, cd = frame(t,5,range(6)), frame(c,5,range(6))
    error = sum(abs(x[1]-z[1]) for x,z in zip(td,cd))/6
    score = 1-w+w*max(F(0),1-error/scale)
    assert score <= upper
    if decision == 'SAFE_REJECT':
        assert score < theta
    return dh, upper, decision, score

def distance_bounds(t, c):
    lt, ut = map(F,t)
    lc, uc = map(F,c)
    if lt > ut or lc > uc:
        raise ValueError('invalid interval')
    return max(F(0),lt-uc,lc-ut), max(abs(lt-uc),abs(ut-lc))

assert qualify_anchor(T,5,300,300) == 'QUALIFIED'
assert qualify_anchor(T,5,360,300) == 'UNRESOLVED'
assert qualify_anchor(T,6,300,300) == 'REJECT'
assert qualify_anchor(T,5,300,300,False) == 'REJECT'
assert qualify_anchor(T[:-1]+[None],5,300,300) == 'UNRESOLVED'
assert half_magnitude(T) == F(22,3)
assert half_magnitude(T,members=range(5)) == F(44,5)
assert half_magnitude(T,members=[0,1,4,5]) == F(29,4)
assert half_magnitude(T,3) == F(13,3)
assert half_magnitude(T,3,range(4)) == F(23,4)
assert half_magnitude(T,members=[0,1,3,4,5]) == F(32,5)
assert half_magnitude(T[:-1]+[118]) == F(59,6)
assert half_magnitude(A) == half_magnitude(T)
assert half_magnitude(B) == 2*half_magnitude(T)
assert compare(T,C)[3] == F(4,5)
assert compare(T,B)[2] == 'SAFE_REJECT'
assert compare(T,B,tau=F(22,3))[2] == 'FORWARD'
assert compare(T,B,theta=F(2,5))[2] == 'FORWARD'
assert distance_bounds((7,8),(9,10)) == (1,3)
for name, candidate in [('T',T),('A',A),('B',B),('C',C)]:
    dh, upper, decision, score = compare(T,candidate)
    print(name, 'H=',half_magnitude(candidate), 'distance=',dh,
          'upper=',upper, decision, 'reference Q=',score)
print('All fixture assertions passed.')
```

## 12. Expected output and acceptance criteria

```text
T H= 22/3 distance= 0 upper= 1 FORWARD reference Q= 1
A H= 22/3 distance= 0 upper= 1 FORWARD reference Q= 1
B H= 44/3 distance= 22/3 upper= 2/5 SAFE_REJECT reference Q= 2/5
C H= 22/3 distance= 0 upper= 1 FORWARD reference Q= 4/5
All fixture assertions passed.
```

Acceptance requires correct anchor qualification, exact frame coordinates, explicit membership, signed H, translation invariance, scale sensitivity, collision retention, strict certificate boundary, unresolved evidence routing and preservation of original observations. The reference score is computed for every candidate solely to check the certificate; a production filter would avoid that work for safely rejected candidates.

## 13. Exercises and expected answers

| Exercise | Task | Expected answer |
|---|---|---|
| E01 | Translate T by +50 | H remains 22/3. |
| E02 | Scale T by 0.5 | H becomes 11/3. |
| E03 | Exclude anchor from membership | H becomes 44/5. |
| E04 | Remove member 2 from membership | H becomes 32/5; contract changes. |
| E05 | Raise anchor price by 3 | H becomes 59/6 if membership fixed. |
| E06 | Use tau=22/3 for B | Equality retained by the chosen cascade. |
| E07 | Use theta=0.4 for B | Upper bound equals threshold; no safe rejection. |
| E08 | Compare H intervals [7,8] and [9,10] | Distance [1,3]; tolerance 2 unresolved. |
| E09 | Change geometric weight to 0.4 | C score becomes 13/15; passes 0.85 if all gates met. |
| E10 | Remove anchor evidence | Unresolved; request evidence, do not invent H. |

## 14. Research boundaries and relay

This lab establishes mathematical identities and a synthetic demonstration of a proposed filtering architecture. It does not establish empirical recall, optimal tolerances, predictive effectiveness or market profitability. Future work should compare raw-price, anchor-relative percentage, log-price and volatility-normalized frames under separately versioned contracts; measure conditional recall and cost; investigate missing VIPs and alternative descriptors; and learn filter ordering under independent validation.

The same H summary can support group-level conservative bounds in dual differential trees, provided every descendant is enclosed under compatible contracts. Unknown descendants require refinement or explicit unresolved coverage. See EX-014 for the planned group-level lab.

**Engineering principle:** Qualify the reference before forming the frame, use inexpensive summaries to reduce detailed computation only within their evidence boundaries, and preserve residuals for downstream matching and future method learning.

### Related assets

- [SPEC-007 — Anchor and frame construction](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md)
- [SPEC-008 — Half-Magnitude filtering](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md)
- [EX-003 — Two delta reference systems](EX-003-Two-Delta-Reference-Systems-Lab.md)
- [EX-005 — Dynamic filler downgrade](EX-005-Dynamic-Filler-Downgrade-Lab.md)
- [EX-007 — Half-Magnitude collision and false rejection](EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md)
