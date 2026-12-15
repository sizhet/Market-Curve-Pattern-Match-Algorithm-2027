# EX-001 — A Simple Market Curve Pattern Walkthrough

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic, hand-verifiable engineering lab; implementation and empirical validation pending.

## 1. Learning objectives

Follow one target pattern through symbolic localization, anchor-based geometric filtering, and structural fine matching. Explain why passing one stage does not establish qualification at the next stage. Preserve the comparison evidence and distinguish recognition from market effectiveness.

Suggested duration: 30–45 minutes. Requirements: arithmetic, a spreadsheet or a short Python script. No market feed is required.

## 2. Research question

Given a target curve and a market curve containing several possible occurrences, which occurrences satisfy the target's structural matching contract? Can inexpensive calculations eliminate some candidates before detailed comparison?

The exercise deliberately uses synthetic observations. It does not test whether a recognized shape predicts returns.

## 3. Canonical target and candidate fixtures

All six members have relative observation coordinates 0 through 5 in bar units. The last member is the designated anchor. Prices are in synthetic price units.

| Member | Target T | Identical I | Translation A | Collision B | Scaling C | Different sequence D |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 100 | 100 | 120 | 100 | 200 | 100 |
| 1 | 110 | 110 | 130 | 112 | 220 | 110 |
| 2 | 103 | 103 | 123 | 101 | 206 | 112 |
| 3 | 112 | 112 | 132 | 112 | 224 | 103 |
| 4 | 106 | 106 | 126 | 106 | 212 | 106 |
| 5 | 115 | 115 | 135 | 115 | 230 | 115 |

These candidate windows can be embedded in a synthetic curve collection as separate segments. For a single curve, concatenate I, A, B, C and D with explicit hard segment boundaries. No search may cross those boundaries. This fixture does not claim exhaustive discovery in unrestricted sliding windows.

## 4. Resolve the experimental contract

```yaml
profile: ex-001-manual-walkthrough
revision: '0.1.0'
extraction:
  left_support_bars: 1
  right_support_bars: 1
  min_local_prominence: 1
  cliff_detection: disabled
  endpoint_policy: unconfirmed
search:
  mode: exact_aligned
  adjacent_delta_gate: disabled
  dynamic_filler: disabled
  candidate_scope: five_declared_segments
frame:
  membership: explicit_six_member_fixture
  anchor: last_observed_member
  include_anchor: true
  coordinate: raw_price
filter:
  metric: signed_half_magnitude
  tolerance: 2
  rejection_mode: certified_only
matching:
  correspondence: fixed_order_one_to_one
  geometric_scale: 2
  weights: {event: 0.2, geometry: 0.6, time: 0.2}
  threshold: 0.85
```

These are local lab settings, not calibrated defaults or a substitute for the project registry. The anchor is a manually designated observed role, not an automatically confirmed endpoint peak. The lab supplies segment boundaries and anchor eligibility; a production localizer must establish candidate boundaries and anchor hypotheses under its own contract.

## 5. Step 1 — Extract and encode structural events

For the target, strict interior extrema with one neighbor on each side are:

| Index | Price | Word | Local prominence |
|---|---:|---|---:|
| 1 | 110 | P | 7 |
| 2 | 103 | V | 7 |
| 3 | 112 | P | 6 |
| 4 | 106 | V | 6 |

The event language is `P V P V`. Endpoints 0 and 5 are not confirmed extrema. The frame's six members are explicitly selected for the arithmetic experiment; they must not be confused with the four automatically extracted VIP events.

The event sequence of I, A, B and C is also `P V P V`. D has interior events `P V` at indices 2 and 3. All retained events meet the local prominence threshold. The endpoint anchor is a separate role, not a fifth event word.

## 6. Step 2 — Phase 1 localization

Perform exact matching of the target event word sequence within each declared segment. Require the four event words and a compatible supplied anchor hypothesis. Record the original event references and the candidate segment boundaries.

| Candidate | Event words | Phase 1 |
|---|---|---|
| I | P V P V | LOCALIZED |
| A | P V P V | LOCALIZED |
| B | P V P V | LOCALIZED |
| C | P V P V | LOCALIZED |
| D | P V | REJECT within exact contract |

The four localized candidates are forwarded. D is rejected only under the stated exact event-language contract, not under every possible structural similarity definition.

### Adjacent delta representation

The target's raw-member adjacent deltas are `[10, -7, 9, -6, 9]`. Its interior event-to-event deltas are `[undefined, -7, 9, -6]`. These are different representations with different memberships. The search gate on numeric deltas is disabled in this lab, so the scaled candidate remains eligible. In a richer search contract, numeric deltas may provide additional localization evidence.

## 7. Step 3 — Progressive reference formation

After localization, qualify the supplied observed anchor at index 5 and construct the six-member frame. Define `X_i = x_i - x_a` and `D_i = y_i - y_a`.

| Member | X | Target D | I | A | B | C |
|---|---:|---:|---:|---:|---:|---:|
| 0 | -5 | -15 | -15 | -15 | -15 | -30 |
| 1 | -4 | -5 | -5 | -5 | -3 | -10 |
| 2 | -3 | -12 | -12 | -12 | -14 | -24 |
| 3 | -2 | -3 | -3 | -3 | -3 | -6 |
| 4 | -1 | -9 | -9 | -9 | -9 | -18 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 |

Adjacent deltas use moving local references; anchor deltas use a common candidate-specific reference. They are mathematically convertible, but serve different computational responsibilities. The second reference becomes operational after localization and anchor qualification.

## 8. Step 4 — Phase 2 Half-Magnitude filtering

For n explicitly selected members, including the anchor:

`H = y_a - sum(y_i)/n = -sum(D_i)/n`.

| Frame | Sum of prices | Anchor | H | Absolute H distance from T |
|---|---:|---:|---:|---:|
| T / I | 646 | 115 | 22/3 | 0 |
| A | 766 | 135 | 22/3 | 0 |
| B | 646 | 115 | 22/3 | 0 |
| C | 1292 | 230 | 44/3 | 22/3 |

The tolerance is 2 price units. I, A and B pass the H gate. C exceeds the tolerance. A constant translation leaves H unchanged; positive scaling multiplies H by the scale factor. B demonstrates a collision: different frames may share exactly the same H.

### Why rejection is safe in this particular lab

For fixed equal-weight aligned frames, `abs(H_T-H_C) <= mean(abs(D_T-D_C))`. With geometry score `q_G=max(0,1-MAE/2)` and root geometry weight 0.6, the root upper bound is:

`U = 0.4 + 0.6 * max(0, 1 - abs(H_T-H_C)/2)`.

For C, U=0.4, below the final threshold 0.85. More generally, a distance greater than the chosen tolerance 2 also gives U=0.4 in this contract. Thus C can be safely rejected without full fine matching. This certificate depends on fixed correspondence, membership, metric, scale and weights. If those change, revalidate it; a heuristic H threshold alone is not a universal safe rejection rule.

## 9. Step 5 — Phase 3 correspondence and pairwise comparison

For I, A and B, bind member i to member i, with the anchor paired to the anchor. Confirm the four interior event roles, explicit endpoint roles, and equal relative time coordinates. This is the L1 aligned fixture; it does not solve general unaligned matching.

For B the signed candidate-minus-target anchor-delta residual is `[0, 2, -2, 0, 0, 0]`. Its absolute residual is `[0, 2, 2, 0, 0, 0]`.

`MAE_B = 4/6 = 2/3`.

I and A have zero residual. Preserve the signed residual and member references; the mean alone hides where the difference occurs.

## 10. Step 6 — Structural similarity scoring tree

Use the following simplified tree:

```text
Morphological Qualification
├── Event Structure (0.2): compatible roles and full correspondence
├── Geometric Structure (0.6): normalized anchor-delta MAE
└── Temporal Structure (0.2): identical relative coordinates
```

In this fixture event and temporal scores are 1 for all forwarded candidates. The geometric score is `max(0, 1-MAE/2)`. Root score is `Q=0.2*q_E+0.6*q_G+0.2*q_T`.

| Candidate | MAE | Geometry score | Root score | Qualification |
|---|---:|---:|---:|---|
| I | 0 | 1 | 1 | PASS |
| A | 0 | 1 | 1 | PASS |
| B | 2/3 | 2/3 | 0.8 | REJECT |

Threshold equality is accepted, provided mandatory gates pass. Scores are similarity values, not probabilities. No context or future outcome is used in the morphology tree.

## 11. End-to-end result and coverage

| Candidate | Phase 1 | Phase 2 | Phase 3 | Final |
|---|---|---|---|---|
| I | Localized | Pass | Pass | Qualified |
| A | Localized | Pass | Pass | Qualified |
| B | Localized | Pass | Reject | Rejected |
| C | Localized | Certified reject | Not executed | Rejected |
| D | Exact-language reject | Not executed | Not executed | Rejected within contract |

Five declared segments evaluated, four localized, three forwarded to fine matching, two qualified. The search is complete within this declared fixture and exact-language contract only. These counts are not estimates of market recall or precision. A skipped stage is not a zero score. Preserve the rejection stage and reason.

## 12. Step 7 — Optional market outcome measurement

Attach a separate synthetic post-decision path to occurrence I. The anchor price is 115; assume the decision is available before an executable entry at 116. The observed path from entry is `[116,119,113,121,118]` over four subsequent bars.

For a long direction and fixed entry notional:

- Endpoint return: `(118-116)/116 = 1.7241%`.
- Maximum favorable excursion: `(121-116)/116 = 4.3103%`.
- Maximum adverse excursion: `(116-113)/116 = 2.5862%`.
- Positive persistence: 3/4 = 75% of subsequent bars above entry.
- With a hypothetical benchmark return of 1%, excess return is 0.7241 percentage points.
- With a hypothetical round-trip cost of 0.2 percentage points, simplified net return is 1.5241%.

Use separate occurrence, decision and outcome timestamps. Future prices must not enter the recognition contract. These values describe one synthetic path, not predictive effectiveness, portfolio performance or causal market impact. In the concatenated search fixture, this path is a separate outcome attachment, not an extension of a search segment.

## 13. Reference arithmetic implementation

The following Python fragment is an executable reference for the declared fixture, not a production search engine. Exact rational arithmetic avoids threshold rounding ambiguity.

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
candidates = {
    'I': T[:], 'A': [v+20 for v in T],
    'B': [100,112,101,112,106,115],
    'C': [2*v for v in T], 'D': [100,110,112,103,106,115]
}
def words(y):
    out = []
    for a,b,c in zip(y,y[1:],y[2:]):
        if b > max(a,c) and min(b-a,b-c) >= 1:
            out.append('P')
        elif b < min(a,c) and min(a-b,c-b) >= 1:
            out.append('V')
    return out

def frame(y): return [v-y[-1] for v in y]
def h(y): return -F(sum(frame(y)),len(y))
for name,y in candidates.items():
    if words(y) != words(T):
        print(name,'REJECT_P1'); continue
    dh = abs(h(T)-h(y))
    upper = F(2,5)+F(3,5)*max(0,1-dh/2)
    if dh > 2 and upper < F(85,100):
        print(name,'SAFE_REJECT_P2'); continue
    mae = F(sum(abs(a-b) for a,b in zip(frame(T),frame(y))),6)
    q = F(2,5)+F(3,5)*max(0,1-mae/2)
    print(name,'PASS' if q >= F(85,100) else 'REJECT_P3',q)
```

Expected output: I PASS 1; A PASS 1; B REJECT_P3 4/5; C SAFE_REJECT_P2; D REJECT_P1. The code assumes all fixture-specific role, time, membership and anchor gates are already satisfied for the localized candidates.

## 14. Evidence and FIU handoff

Store immutable references to the target revision, candidate segment, original event sequence, anchor decision, frame membership, H descriptor, correspondence, leaf scores, residuals, final qualification, snapshot and resolved settings. Store a certificate for C and a search-language rejection reason for D. Record NOT_EXECUTED for skipped stages. Publish the coverage ledger separately from outcome coverage.

The Preparation FIU produces observations and event words; Localization FIU produces candidates and anchor hypotheses; Filtering FIU produces frame evidence and certificates; Fine Matching FIU produces comparison evidence. The Mother FIU coordinates these contracts. The Market Evaluation FIU consumes qualified occurrences without rewriting morphology.

## 15. Exercises and expected answers

1. Add 50 to every target price. H and all anchor deltas remain unchanged; under this contract Q=1.
2. Exclude the anchor from the mean. Target H becomes 44/5=8.8. This is a new membership contract, not an interchangeable cached descriptor.
3. Lower the root threshold to 0.75. B now passes with Q=0.8; revalidate all affected certificates.
4. Change geometry weight to 0.4 and assign 0.3 to each other branch. B scores 13/15 (about 0.8667), passing threshold 0.85.
5. Remove target member 1 from the frame while retaining the anchor. H becomes 7.8. The changed membership invalidates fixed six-member correspondence and the previous certificate. Do not silently compare unequal frames.
6. Replace the final observation with an unavailable value. The anchor and frame become unresolved; do not invent a price or mark the candidate as structurally rejected.
7. Enable a numeric adjacent-delta gate. Explain why C might be rejected earlier, and why the recall of the changed search contract must be measured independently.
8. Give A a negative future outcome. Its morphology score remains 1; its market outcome and effectiveness evidence change independently.

## 16. Acceptance checklist and limitations

- Verify the four target interior extrema and their prominence values.
- Verify all six-member sums, H values, anchor deltas and collision residuals.
- Verify exact-language rejection of D and the certified upper bound for C.
- Verify B's score and the two qualified occurrences.
- Verify no search crosses a segment boundary and no skipped score is fabricated.
- Verify threshold changes requalify decisions and dependent certificates.
- Verify unavailable evidence is not treated as a negative observation.
- Verify outcome data is unavailable to the recognition decision.

This lab demonstrates arithmetic and contract integration only. It does not establish production extraction quality, unrestricted search completeness, market calibration, trading profitability or runtime superiority. General unaligned correspondence, adaptive filler qualification, multi-pattern organization and dual-tree search are developed in later labs.

## 17. Reading and relay

- [MCPMA-001 — Overview](../papers/MCPMA-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.md)
- [SPEC-002 — VIP Extraction](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)
- [SPEC-008 — Half-Magnitude Filtering](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md)
- [SPEC-009 — Correspondence and Scoring](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md)
- [SPEC-010 — Pipeline and FIU Interfaces](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md)
- [SPEC-011 — Market Evaluation](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md)
- [Fig-001 — Overview](../figures/Fig-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.png)
- [Fig-012 — Integration](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png)
- Next: [EX-002 — Peak, Valley, Cliff and Filler Encoding Lab](EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md).

**Engineering takeaway:** Localize with inexpensive symbolic evidence, form the reference needed for geometric qualification, and reserve detailed structural comparison for candidates that require it. Preserve every meaningful residual as a potential resource for future method learning.
