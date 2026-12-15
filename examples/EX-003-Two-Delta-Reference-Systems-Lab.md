# EX-003 — Two Delta Reference Systems Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic reference lab; not empirical market validation.

![Adjacent and anchor delta reference systems](../figures/Fig-004-Adjacent-Delta-and-Triggering-Anchor-Delta.png)

## 1. Purpose

This lab demonstrates Reference-Decoupled Computational Responsibility: local adjacent differences support generic localization before a candidate anchor is known, while common-anchor differences support geometric qualification after localization. The two representations are mathematically convertible; their computational roles and reference availability differ. Neither representation is universally superior.

Learning objectives:

- Compute adjacent sample, adjacent event and effective event deltas without conflating their memberships.
- Transform adjacent deltas into anchor-relative coordinates and back.
- Explain Progressive Reference Formation and its point-in-time constraints.
- Reconstruct effective deltas after dynamic filler qualification.
- Calculate signed Half-Magnitude and distinguish translation invariance from scale invariance.
- Identify reusable resources and invalidated dependencies when the anchor or membership changes.

## 2. Canonical dataset and contracts

Use six observed prices, equally spaced by 60 seconds. Prices are synthetic and expressed in a common price unit. The six-member frame is manually designated for this lab; it is not the output of automatic VIP extraction. The last sample is an explicitly designated, observed anchor for the frame experiment.

| Index i | Time (s) | Price y_i | Role |
|---:|---:|---:|---|
| 0 | 0 | 100 | Start boundary |
| 1 | 60 | 110 | P |
| 2 | 120 | 103 | V |
| 3 | 180 | 112 | P |
| 4 | 240 | 106 | V |
| 5 | 300 | 115 | Anchor boundary |

Under the strict P/V extractor in [EX-002](EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md), with cliffs disabled, only indices 1–4 are confirmed extrema. Neither endpoint is automatically a P or V. Anchor is a structural role, not a fifth event token. The anchor binding in this lab is supplied as fixture evidence, not discovered by the extractor.

Illustrative control contract:

```yaml
price_metric: raw_price
sampling_interval_seconds: 60
frame_members: [0, 1, 2, 3, 4, 5]
anchor_index: 5
anchor_included: true
frame_weights: equal
adjacent_first_delta: null
missing_observation_policy: split_or_unresolved
numeric_policy: exact_rational_for_fixture
```

## 3. Reference system A: adjacent delta

For an ordered member sequence, define d_i = y_i - y_(i-1), for i >= 1. The first member has no predecessor within this sequence, so its delta is undefined, not zero.

| i | Price | Adjacent sample delta | Adjacent time delta (s) |
|---:|---:|---:|---:|
| 0 | 100 | undefined | undefined |
| 1 | 110 | +10 | 60 |
| 2 | 103 | -7 | 60 |
| 3 | 112 | +9 | 60 |
| 4 | 106 | -6 | 60 |
| 5 | 115 | +9 | 60 |

The sum of the five differences is 15, equal to y_5 - y_0. These local differences can be prepared before any target-specific anchor is selected. A search index may use event tokens and compatible local delta descriptors; a numeric tolerance is a separate search policy, not an inherent property of token equality.

The extracted P/V event sequence has prices [110, 103, 112, 106], tokens P V P V, and event deltas [undefined, -7, +9, -6]. Do not substitute the six-member sample delta vector for this four-member event vector.

## 4. Reference system B: triggering-anchor delta

Once a candidate anchor a is qualified, define D_i = y_i - y_a and X_i = t_i - t_a. For a = 5:

| i | Price | Anchor delta D_i | Relative time X_i (s) |
|---:|---:|---:|---:|
| 0 | 100 | -15 | -300 |
| 1 | 110 | -5 | -240 |
| 2 | 103 | -12 | -180 |
| 3 | 112 | -3 | -120 |
| 4 | 106 | -9 | -60 |
| 5 | 115 | 0 | 0 |

The anchor has zero relative coordinates by definition. A missing anchor does not have zero coordinates: its frame remains unresolved. Members after an anchor, if admitted by a future contract, may have positive relative time. The MVP fixture ends at the anchor.

## 5. Mathematical conversion and prefix sums

Define P_0 = 0 and P_i = sum(d_k, k=1..i). Then P_i = y_i - y_0 and D_i = P_i - P_a. For i < a, D_i = -sum(d_k, k=i+1..a); for i > a, D_i = sum(d_k, k=a+1..i). Conversely d_i = D_i - D_(i-1).

The prefix vector is [0, 10, 3, 12, 6, 15]. Subtracting P_5 = 15 produces [-15, -5, -12, -3, -9, 0]. Recovering adjacent differences yields the original vector exactly.

Building a prefix vector costs O(n) time and O(n) storage. A single anchor-relative coordinate then costs O(1), but materializing n coordinates still costs O(n). Raw prices also permit O(1) individual coordinate subtraction when directly accessible. Prefix sums are useful when differences are the stored representation; they are not a mandatory optimization for all data layouts.

Absolute price levels cannot be recovered from differences alone without at least one absolute reference price. The transformation preserves relative geometry, not the discarded translation offset.

## 6. Half-Magnitude from anchor deltas

For an explicit equal-weight membership M of size n, signed Half-Magnitude is H = y_a - sum(y_i for i in M)/n = -sum(D_i for i in M)/n.

The six prices sum to 646. Therefore H = 115 - 646/6 = 22/3. The anchor deltas sum to -44, giving the same H = 44/6 = 22/3 (approximately 7.3333).

If the anchor is excluded from membership, the remaining sum is 531 and H = 115 - 531/5 = 44/5 = 8.8. The two results belong to different frame contracts. Signed H may be negative for other frames; it is not an absolute range or half of the peak-to-trough amplitude.

For a fixed compatible contiguous membership, a prefix sum of prices (distinct from the prefix sum of deltas) supports sum and count queries without materializing all coordinates. Arbitrary VIP subsets require their own membership-aware summaries.

## 7. Dynamic filler and effective references

In the four-member P/V sequence, manually downgrade index 2 (V) to F. Original evidence remains immutable. The effective sequence becomes P P V at indices [1,3,4], with prices [110,112,106]. Effective deltas are [undefined,+2,-6]. The new +2 equals -7 + 9, the sum of the original event differences across the skipped member.

In a separate six-member frame projection, omit indices 2 and 3, retaining [0,1,4,5]. Prices become [100,110,106,115]; adjacent deltas are [undefined,+10,-4,+9]. The -4 equals -7+9-6. Anchor deltas become [-15,-5,-9,0]. If this projection is independently qualified as a new equal-weight frame, H = 29/4 = 7.25.

Phase 1 filler qualification does not automatically change Phase 2 frame membership. These are two separate examples of projection, not a rule that every skipped word must disappear from geometric comparison. Protected anchor roles cannot be silently downgraded.

## 8. Translation, scaling and anchor changes

| Variant | Prices | Adjacent deltas (first omitted) | H |
|---|---|---|---:|
| Original | 100,110,103,112,106,115 | 10,-7,9,-6,9 | 22/3 |
| Translation +20 | 120,130,123,132,126,135 | 10,-7,9,-6,9 | 22/3 |
| Scaling x2 | 200,220,206,224,212,230 | 20,-14,18,-12,18 | 44/3 |
| H collision | 100,112,101,112,106,115 | 12,-11,11,-6,9 | 22/3 |

For y'_i = b + s*y_i with s > 0, both delta systems and H scale by s, while b cancels. Translation invariance is exact for the raw-price contract; scale invariance is not. Relative-price, log-price and volatility-adjusted perspectives are separate metric contracts requiring validation.

Change the anchor to index 3 while retaining all six members solely as an algebraic experiment. D'_i = D_i + 3, giving [-12,-2,-9,0,-6,3]; H' = H - 3 = 13/3. Adjacent deltas remain unchanged. This alternative anchor is not automatically eligible for a causal pre-anchor frame: members 4 and 5 occur later. A causal frame ending at index 3 instead uses [0,1,2,3] and H = 112 - 425/4 = 23/4.

## 9. Progressive Reference Formation

![Progressive reference formation](../figures/Fig-005-Reference-Availability-and-Progressive-Reference-Formation.png)

1. Prepare observations, original event words and local adjacent delta CCC.
2. Localize candidate windows using the Phase 1 search contract.
3. Obtain an anchor hypothesis and qualify it against observed evidence and role constraints.
4. Form the candidate-specific anchor frame under an independent membership contract.
5. Calculate H and other inexpensive geometric descriptors.
6. Forward retained or unresolved candidates to fine matching as required by the contract.

An anchor-dependent comparison can also be performed by exhaustive anchor enumeration; this lab does not claim that other architectures are impossible. The proposed cascade avoids requiring a target-specific anchor in its generic preparation stage. An anchor timestamp is not necessarily its confirmation or decision-available timestamp. If a role requires later observations, the decision must wait for those observations.

## 10. Evidence, reuse and failure semantics

An adjacent delta record should retain ordered member references, metric/unit, perspective, method and settings revisions, snapshot, evidence dependencies and available_at. An anchor-relative record additionally needs anchor reference and membership revision. H additionally needs the weighting and anchor-inclusion contract.

| Change | Reusable if compatible | Recompute or requalify |
|---|---|---|
| Anchor binding | Original adjacent deltas | Anchor coordinates, H, dependent scores |
| Filler policy | Original words and deltas | Effective words, effective deltas, search decisions |
| Frame membership | Raw observations, compatible local deltas | Frame summary, H, correspondence |
| H tolerance | H descriptor | Filter decision and dependent certificates |
| Price correction | Unaffected observations and resources | Affected differences, prefixes, frames and dependent decisions |

Missing observations must not be bridged by an invented adjacent delta. An observed gap can only be crossed under an explicit, qualified gap policy. Missing anchor evidence yields UNRESOLVED. Invalid units, unordered timestamps or incompatible contracts yield an explicit error, not a non-match. A change of H does not alone establish safe rejection; consult SPEC-008 for the necessary-condition certificate.

## 11. Executable Python reference implementation

The following standard-library program uses exact rational arithmetic for the synthetic fixture. It does not implement market ingestion, automatic anchor discovery or a production search engine.

```python
from fractions import Fraction as F

T = [100, 110, 103, 112, 106, 115]

def adjacent(y):
    if not y or any(v is None for v in y):
        raise ValueError('nonempty complete segment required')
    return [None] + [b-a for a, b in zip(y, y[1:])]

def prefix(d):
    if not d or d[0] is not None or any(v is None for v in d[1:]):
        raise ValueError('invalid adjacent vector')
    p = [0]
    for v in d[1:]:
        p.append(p[-1] + v)
    return p

def anchor_delta(y, a):
    if not 0 <= a < len(y) or any(v is None for v in y):
        raise ValueError('unresolved frame or anchor')
    return [v-y[a] for v in y]

def from_adjacent(d, a):
    p = prefix(d)
    if not 0 <= a < len(p):
        raise ValueError('invalid anchor')
    return [v-p[a] for v in p]

def half_magnitude(y, a, members):
    if not members or len(set(members)) != len(members):
        raise ValueError('invalid membership')
    if any(not 0 <= i < len(y) for i in members):
        raise ValueError('invalid member reference')
    D = anchor_delta(y, a)
    return -sum(F(D[i]) for i in members)/len(members)

d = adjacent(T)
D = anchor_delta(T, 5)
assert d == [None, 10, -7, 9, -6, 9]
assert prefix(d) == [0, 10, 3, 12, 6, 15]
assert D == [-15, -5, -12, -3, -9, 0]
assert from_adjacent(d, 5) == D
assert adjacent(D) == d
assert half_magnitude(T, 5, list(range(6))) == F(22, 3)
assert half_magnitude(T, 5, list(range(5))) == F(44, 5)
assert adjacent([T[i] for i in [1,2,3,4]]) == [None,-7,9,-6]
assert adjacent([T[i] for i in [1,3,4]]) == [None,2,-6]
assert adjacent([T[i] for i in [0,1,4,5]]) == [None,10,-4,9]
assert half_magnitude(T, 5, [0,1,4,5]) == F(29,4)
assert anchor_delta([v+20 for v in T], 5) == D
assert anchor_delta([2*v for v in T], 5) == [2*v for v in D]
assert half_magnitude([2*v for v in T], 5, list(range(6))) == F(44,3)
assert half_magnitude([100,112,101,112,106,115], 5, list(range(6))) == F(22,3)
assert anchor_delta(T, 3) == [-12,-2,-9,0,-6,3]
assert half_magnitude(T, 3, list(range(6))) == F(13,3)
assert half_magnitude(T, 3, [0,1,2,3]) == F(23,4)
for bad in ([100,None,110], []):
    try:
        adjacent(bad)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid segment accepted')
print('Adjacent:', d)
print('Anchor:', D)
print('Half-Magnitude:', half_magnitude(T, 5, list(range(6))))
print('All fixture assertions passed.')
```

## 12. Exercises and expected answers

1. **Recover absolute prices.** Given d and y_0=100, recover T by adding the prefix vector to 100. Without y_0, infinitely many translated solutions exist.
2. **Interior anchor.** Use a=2. D=[-3,7,0,9,3,12]. Positive relative time occurs after index 2; a causal pre-anchor frame cannot use those later members at that anchor time.
3. **Translation.** Add 50 to every price. Both delta vectors and H remain unchanged.
4. **Scaling.** Multiply every price by 3. H becomes 22; all price deltas triple.
5. **Filler projection.** Skip index 2 in the P/V sequence. Effective delta from index 1 to 3 is +2, not +9.
6. **Anchor inclusion.** Exclude index 5 from the H membership but retain it as reference. H becomes 8.8; the anchor reference and frame membership are independent roles.
7. **Missing member.** Remove index 2 from the six-member H frame with anchor unchanged. H becomes 115-543/5=6.4. This is a changed membership, not a valid silent replacement for the original H.
8. **H collision.** Compare T with [100,112,101,112,106,115]. Both H values are 22/3, but anchor-delta mean absolute error is 2/3. Fine matching remains necessary.
9. **Reference availability.** If the anchor role requires a later observation, retain the hypothesis but delay qualification until evidence is available. Do not backdate the decision.
10. **Complexity.** Query one coordinate from a prepared prefix vector in O(1); materialize the entire vector in O(n). Measure preparation and storage separately.

## 13. Acceptance and research boundary

Acceptance requires exact agreement of direct and prefix-based transforms, correct round-trip deltas, explicit first-delta null, correct membership projection, translation invariance, scale sensitivity, distinct anchor-inclusion results and rejection of incomplete segments. The executable assertions test the numerical fixture, not the full production contracts for timestamps, provenance, permissions or market data quality.

Future experiments should compare indexed adjacent-delta localization with direct normalized subsequence matching, quantify preparation and query costs, and measure recall under alternative perspectives. The advantage of responsibility allocation is a research hypothesis requiring empirical evaluation, not an established performance result.

## 14. Related assets and relay

- [SPEC-004 — Reference Transform](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md)
- [SPEC-007 — Anchor and Frame Construction](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md)
- [SPEC-008 — Half-Magnitude Filtering](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md)
- [MCPMA-004 — Reference Decoupling](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [EXT-006 — Progressive Reference Formation](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md)
- Next lab: [EX-004 — Event Sequence Merge Search](EX-004-Event-Sequence-Merge-Search-Lab.md)

**Engineering principle:** Share observations and compatible derived evidence, but assign reference formation to the computational stage where the required reference becomes qualified and available.
