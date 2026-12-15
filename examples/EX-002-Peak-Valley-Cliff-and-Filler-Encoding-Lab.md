# EX-002 — Peak, Valley, Cliff, and Filler Encoding Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Synthetic reference lab  
**Prerequisite:** [EX-001](EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md)  
**Specification:** [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)

## 1. Objective

Convert numerical observations into a searchable event language without discarding the evidence needed by downstream structural computations. This lab demonstrates P (Peak), V (Valley), C (Cliff), and F (Filler), their different structural semantics, point-in-time availability, and the distinction between original and effective event sequences. All prices are synthetic; no market performance claim is made.

![Event language architecture](../figures/Fig-003-VIP-Events-and-Market-Curve-Event-Language.png)

## 2. Four representation layers

| Layer | Object | Responsibility |
|---|---|---|
| Observation | Timestamped price samples | Preserve original evidence |
| Structural | Point VIP or interval VIP | Identify local structure |
| Language | P/V/C/F token | Enable symbolic search |
| Qualification | Effective token, policy and reason | Adapt search to its purpose |

A token is a projection of an event, not a replacement for it. Each token references an immutable structural event and its CCC. An anchor is a role assigned to a structural member or observation under a separate contract, not a fifth token type.

## 3. Experimental settings

These settings are local to the lab, not calibrated production defaults.

```yaml
perspective: raw_price_local_structure
sample_interval_seconds: 60
smoothing: none
peak_valley:
  left_support: 1
  right_support: 1
  minimum_prominence: 1
  plateau_representative: last
cliff:
  enabled: true
  maximum_duration_seconds: 60
  minimum_absolute_delta: 8
  minimum_absolute_rate_per_second: 0.1
  reference: interval_end
native_filler: optional
same_time_order: [P, V, C, F]
missing_observation_policy: split_segment
```

Run the first fixture with cliffs disabled to isolate P/V extraction. Use inclusive magnitude thresholds. No interpolation, smoothing, or implicit endpoint classification is permitted.

## 4. Lab A — Canonical peak and valley extraction

| Index | Time (s) | Price | Confirmed event | Local prominence |
|---:|---:|---:|---|---:|
| 0 | 0 | 100 | — | — |
| 1 | 60 | 110 | P | 7 |
| 2 | 120 | 103 | V | 7 |
| 3 | 180 | 112 | P | 6 |
| 4 | 240 | 106 | V | 6 |
| 5 | 300 | 115 | — | — |

For a strict peak, require `y[i] > y[i-1]` and `y[i] > y[i+1]`. Its prominence in this one-neighbor contract is `min(y[i]-y[i-1], y[i]-y[i+1])`. For a valley reverse the differences and inequalities. A qualifying prominence must be at least 1.

Expected original sequence: `P V P V`.

The first and last samples are not confirmed extrema. In EX-001 the last sample is an explicitly designated triggering anchor and all six samples form a manually defined frame. That fixture does not imply six automatically extracted VIPs.

## 5. Lab B — Cliff intervals and overlapping events

Enable cliff extraction on the same observations. For adjacent samples define `d = y[i]-y[i-1]`, `dt = t[i]-t[i-1]`. A cliff qualifies if `0 < dt <= 60`, `abs(d) >= 8`, and `abs(d)/dt >= 0.1`.

| Interval | Delta | Absolute rate | Cliff |
|---|---:|---:|---|
| 0–1 | +10 | 0.1667 | C UP |
| 1–2 | -7 | 0.1167 | No |
| 2–3 | +9 | 0.1500 | C UP |
| 3–4 | -6 | 0.1000 | No |
| 4–5 | +9 | 0.1500 | C UP |

Cliffs are intervals; peaks and valleys are points. Preserve both when they overlap. Under endpoint reference and P,V,C,F tie ordering, the sequence becomes `P C V P C V C`. The cliff at the final sample is observable even though the final sample is not a confirmed peak. Cliff direction belongs to CCC; the basic token remains C.

A downward test fixture `[120,110,111]` yields a DOWN cliff over the first interval and a valley at index 1. The magnitude gate is independent of direction.

## 6. Lab C — Native filler and dynamic filler

Native filler is an optional language policy for observed non-VIP samples. It is not missing data. For `[100,103,106,110,105]` with cliffs disabled, indices 1 and 2 may be emitted as native F, index 3 is P, and endpoints remain unclassified under this policy. Expected sequence: `F F P`.

Dynamic filler instead requalifies an existing structural event for a particular search. Consider the canonical P/V sequence and an illustrative policy that downgrades the valley at index 2. The original sequence remains `P V P V`; the qualified sequence is `P F P V`; the effective search sequence is `P P V`.

This forced downgrade is a teaching override, not a claim that prominence 7 is weak. A realistic low-prominence example and budgeted merge appear in [EX-005](EX-005-Dynamic-Filler-Downgrade-Lab.md). A protected anchor cannot be downgraded by an ordinary filler rule.

## 7. Adjacent delta reconstruction

With cliffs disabled, original VIP prices are `[110,103,112,106]` and adjacent event deltas are `[null,-7,+9,-6]`. After skipping the valley at index 2, retained prices are `[110,112,106]`, so effective deltas are `[null,+2,-6]`.

The +2 equals -7 + 9. Simply copying the old delta of +9 would be incorrect. Preserve original CCC and compute a new effective-sequence descriptor. A first member has no predecessor; null is not zero.

For co-located events, reference-time delta can be zero. A rate with zero denominator is undefined, not infinite or zero by default. Event ordering does not imply elapsed physical time.

## 8. Event CCC and availability

Illustrative record for the peak at index 1:

```json
{
  "event_id": "A:P:1",
  "original_type": "P",
  "reference_index": 1,
  "reference_time_seconds": 60,
  "price": 110,
  "prominence": 7,
  "support_indices": [0, 1, 2],
  "available_at_seconds": 120,
  "perspective_ref": "raw_price_local_structure",
  "method_ref": "local_extrema_lab@0.1.0",
  "quality_status": "OBSERVED_CONFIRMED"
}
```

The availability time assumes each observation becomes available at its timestamp and zero computation latency. Production availability must include feed latency, revisions and execution latency. The peak cannot be used at time 60 merely because it is plotted there. At cutoff 60 it is unconfirmed; at cutoff 120 it can be confirmed. A cliff ending at index 1 may be available earlier than the co-located peak.

## 9. Plateau and missing evidence

For `[100,110,110,105]`, the maximal equal-price run at indices 1–2 is a peak plateau. Under the last-representative policy, emit one P at index 2 with prominence 5, available after index 3. Do not emit two peaks. The plateau policy must be explicit because it changes reference time and adjacent deltas.

For `[100,110,null,105,112]`, split at the missing sample. Neither segment has sufficient support for a strict interior extremum. The +10 cliff in the first segment remains valid. Do not bridge the gap to fabricate a peak or cliff. Missing observation is not F and not evidence of structural absence. An incomplete boundary remains unresolved where relevant to a query.

## 10. Executable Python reference lab

The following standard-library implementation covers the local fixtures, including plateau handling and gap segmentation. It is intentionally not a production feed or streaming engine.

```python
from fractions import Fraction

ORDER = {k: i for i, k in enumerate('PVCF')}

def encode(y, cliffs=False, native_filler=False):
    events = []
    def add(kind, i, start, end, **ccc):
        events.append(dict(kind=kind, i=i, start=start, end=end,
                           available_at=end*60, price=y[i], **ccc))
    a = 0
    while a < len(y):
        if y[a] is None:
            a += 1
            continue
        b = a
        while b+1 < len(y) and y[b+1] is not None:
            b += 1
        occupied = set()
        i = a
        while i <= b:
            j = i
            while j < b and y[j+1] == y[i]:
                j += 1
            if i > a and j < b:
                left, right = y[i-1], y[j+1]
                p = min(y[i]-left, y[i]-right)
                v = min(left-y[i], right-y[i])
                if p >= 1 or v >= 1:
                    kind, prominence = ('P', p) if p >= 1 else ('V', v)
                    add(kind, j, i-1, j+1, prominence=prominence,
                        plateau=(i,j))
                    occupied.update(range(i,j+1))
            i = j+1
        if cliffs:
            for i in range(a+1,b+1):
                d = y[i]-y[i-1]
                rate = Fraction(abs(d),60)
                if abs(d) >= 8 and rate >= Fraction(1,10):
                    add('C',i,i-1,i,delta=d,
                        direction='UP' if d>0 else 'DOWN',rate=rate)
                    occupied.update((i-1,i))
        if native_filler:
            for i in range(a+1,b):
                if i not in occupied:
                    add('F',i,i-1,i+1,reason='native_non_vip')
        a = b+1
    return sorted(events,key=lambda e:(e['i'],ORDER[e['kind']]))

def words(events):
    return ' '.join(e['kind'] for e in events)

def deltas(events):
    return [None]+[b['price']-a['price']
                   for a,b in zip(events,events[1:])] if events else []

T = [100,110,103,112,106,115]
e = encode(T)
assert words(e) == 'P V P V'
assert [x['prominence'] for x in e] == [7,7,6,6]
assert deltas(e) == [None,-7,9,-6]
assert words(encode(T,cliffs=True)) == 'P C V P C V C'
assert words(encode([120,110,111],cliffs=True)) == 'V C'
assert words(encode([100,103,106,110,105],native_filler=True)) == 'F F P'
assert words(encode([100,110,110,105])) == 'P'
assert encode([100,110,110,105])[0]['i'] == 2
assert [(x['kind'],x['start'],x['end']) for x in
        encode([100,110,None,105,112],cliffs=True)] == [('C',0,1)]
assert words(encode([100,110,None,105,112])) == ''
assert e[0]['available_at'] == 120
qualified = [dict(x,effective_kind='F' if x['i']==2 else x['kind']) for x in e]
effective = [x for x in qualified if x['effective_kind']!='F']
assert words(effective) == 'P P V'
assert deltas(effective) == [None,2,-6]
assert words(e) == 'P V P V'
print('Original:',words(e),deltas(e))
print('Cliffs:',words(encode(T,cliffs=True)))
print('Effective:',words(effective),deltas(effective))
print('All fixture assertions passed.')
```

## 11. Expected output

```text
Original: P V P V [None, -7, 9, -6]
Cliffs: P C V P C V C
Effective: P P V [None, 2, -6]
All fixture assertions passed.
```

## 12. Search handoff and limitations

Publish original tokens, stable event references, effective tokens, recomputed deltas, segment boundaries, method and settings revisions, and availability timestamps. Phase 1 consumes the effective language; Phase 2 independently qualifies its anchor and frame membership; Phase 3 consumes detailed CCC and correspondence evidence. Filler status in Phase 1 does not automatically remove a member from a later frame.

The fixed-neighborhood extraction and adjacent cliff scan are linear in the number of samples, excluding sorting and output costs. This implementation sorts emitted events in O(k log k) worst case for k events. An ordered streaming implementation may avoid that sort. No global search complexity or market accuracy is inferred.

## 13. Exercises and expected answers

| Exercise | Expected answer |
|---|---|
| Raise prominence threshold to 7 | Canonical P V at indices 1,2 only |
| Raise threshold to 8 | No canonical P/V events |
| Translate all prices by +20 | Same P/V/C tokens and deltas |
| Double all prices | Same canonical P/V; all five adjacent intervals qualify as cliffs |
| Disable cliffs | P V P V |
| Change plateau representative to first | Reference index 1, confirmation still after index 3 |
| Skip canonical valley at index 2 | Effective delta +2, not +9 |
| Query at cutoff 60 | First peak not yet confirmed |

## 14. Acceptance and relay

Verify token order, support indices, prominence, cliff direction, inclusive thresholds, plateau identity, missing-data segmentation, immutable original events, effective delta reconstruction and availability. Compare batch and incremental implementations under the same frozen contract before claiming equivalence. Further work includes multiscale extraction, adaptive qualification, noise robustness and streaming invalidation.

**Related:** [MCPMA-003](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md), [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md).

**Next:** [EX-003 — Two Delta Reference Systems Lab](EX-003-Two-Delta-Reference-Systems-Lab.md).

> Encode structure compactly for localization, preserve its evidence for qualification, and evolve the language without rewriting the observations.
