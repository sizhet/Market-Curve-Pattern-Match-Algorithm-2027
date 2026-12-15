# EX-004 — Event Sequence Merge Search Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Synthetic reference lab  
**Prerequisites:** [EX-002](EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md), [EX-003](EX-003-Two-Delta-Reference-Systems-Lab.md)  
**Specification:** [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md)

## 1. Objective

Given a target event sequence and a longer market event stream, locate every occurrence admitted by a fixed search contract. Return candidate windows, original member identities, skipped members, effective adjacent deltas and anchor hypotheses. Do not claim final morphological qualification or market effectiveness.

The lab separates the reusable sequence engine from market-specific event qualification. It illustrates why a simple deterministic merge can be sufficient for a restricted near-aligned search language, without claiming to solve general unaligned matching.

## 2. Experimental contract

The input is an already encoded, synthetic event stream, not raw prices awaiting VIP extraction. Each row has an original type, effective type, price, timestamp and stable index. P and V are point events; C is an interval event represented at its declared reference endpoint. F denotes an observed member qualified as skippable. Missing observations are not F.

The target is `P V P V P`, with the final P assigned the triggering-anchor role. This is a separate fixture from the six-member frame in EX-001. The target is nonempty, all its members are required, and its anchor role must be mapped to a retained candidate member. Anchor qualification itself belongs downstream.

| Setting | Lab value |
|---|---|
| Matching | Exact retained token equality |
| Candidate filler skipping | Enabled |
| Maximum consecutive skipped members | 2 |
| Maximum total skipped members | 4 |
| Maximum connecting span per skipped run | 120 seconds |
| Maximum connecting absolute price path | 10 price units |
| Adjacent delta gate | Disabled by default; optional tolerance 2 |
| Unknown qualification | Unresolved, never silently skipped |
| Segment boundary | Hard; no cross-gap matching |
| Window | First through last matched member, inclusive indices |
| Overlap | Retain distinct windows |

The span budget measures the elapsed time between the first and last skipped members; the connecting path budget includes both edges connecting the skipped run to retained members. These are different measures. For a single skipped member the span is zero. All settings are illustrative, not calibrated market defaults.

## 3. Canonical merge fixture

| Index | Time (s) | Original | Effective | Price | Original adjacent delta |
|---:|---:|---|---|---:|---:|
| 0 | 0 | P | P | 110 | undefined |
| 1 | 60 | V | V | 103 | -7 |
| 2 | 120 | P | F | 104 | +1 |
| 3 | 180 | V | F | 103.5 | -0.5 |
| 4 | 240 | P | P | 112 | +8.5 |
| 5 | 300 | V | V | 106 | -6 |
| 6 | 360 | P | P | 115 | +9 |

The two weak VIPs are prequalified as fillers for this experiment. Their original evidence remains immutable. EX-005 will study the qualification policy itself.

```text
Target:      P V     P V P
Original:    P V P V P V P
Qualified:   P V F F P V P
Index:       0 1 2 3 4 5 6
Matched:     0 1     4 5 6
Skipped:         2 3
```

## 4. Hand execution

| Step | Target cursor | Candidate cursor | Action |
|---:|---:|---:|---|
| 1 | 0 | 0 | Match P |
| 2 | 1 | 1 | Match V |
| 3 | 2 | 2 | Skip qualified F |
| 4 | 2 | 3 | Skip qualified F |
| 5 | 2 | 4 | Match P; validate skipped-run budgets |
| 6 | 3 | 5 | Match V |
| 7 | 4 | 6 | Match P; emit anchor hypothesis |

The connecting absolute path is `1 + 0.5 + 8.5 = 10`. The skipped-member span is 60 seconds. Both budgets pass inclusively. The candidate window is [0,6], or [0,7) in half-open index notation. The effective sequence is `P V P V P`.

## 5. Effective adjacent delta reconstruction

The retained prices are `[110,103,112,106,115]`. Their effective deltas are `[undefined,-7,+9,-6,+9]`.

The bridge from index 1 to index 4 is `1 - 0.5 + 8.5 = 9`, not 8.5. The signed sum telescopes to the endpoint difference. The absolute path of 10 measures traversed variation, not signed displacement. Never substitute one for the other.

If the target deltas are `[-7,9,-6,9]`, an optional absolute per-edge tolerance of 2 admits this candidate. A target bridge delta of 12 would fail that gate. Such a gate defines a narrower search language; it is not automatically a safe bound for all possible downstream similarity methods.

## 6. Stable merge algorithm

Prequalify the effective view before scanning. For each eligible retained start, advance two cursors. A qualified filler advances only the candidate cursor; a matching retained token advances both. A nonmatching retained token terminates that attempt. Validate skipped-run budgets before accepting the next retained token. Never skip a required target member or cross a hard segment boundary.

A mismatch-only filler policy is insufficient: a weak P might match a required P prematurely, even when a later stronger P is the intended member. Prequalification avoids this particular ambiguity under the fixed contract. It does not guarantee optimal correspondence across all possible qualification policies.

The engine returns a candidate, not a confirmed anchor. The anchor hypothesis references index 6 and price 115. Phase 2 must independently qualify the anchor and choose its frame membership. Phase 1 skipping does not automatically remove members from that frame.

## 7. Searching a longer stream

Construct a stream with three independent segments: the canonical seven-member fixture; a five-member exact retained copy; and a five-member segment with types `P V C V P`. Search every eligible retained start in each segment. Expected results: one candidate in the first segment, one in the second, none in the third. No cross-segment match is permitted.

Overlapping occurrences are not automatically duplicates. Searching `P V P V P V P` for `P V P V P` yields windows [0,5) and [2,7). Deduplicate only identical candidate identities under the same target revision, stream snapshot, contract and correspondence.

## 8. Reference implementation (Python 3)

The following standalone code uses exact rational prices. It intentionally operates on prequalified words and independent segments. Unknown words conservatively mark an attempt unresolved. A production implementation must retain a coverage ledger, observation availability, policy provenance and stable global identifiers.

```python
from fractions import Fraction as F
from dataclasses import dataclass

@dataclass(frozen=True)
class Event:
    original: str
    effective: str
    price: F
    time: int

TARGET = tuple('PVPVP')

def fixture(original, effective, prices):
    assert len(original) == len(effective) == len(prices)
    return [Event(o, e, F(str(p)), i * 60)
            for i, (o, e, p) in enumerate(zip(original, effective, prices))]

def merge_at(events, start, target=TARGET, *, max_run=2,
             max_total=4, max_span=120, max_path=F(10),
             target_deltas=None, tolerance=F(2)):
    if not target or any(t not in 'PVC' for t in target):
        raise ValueError('target must contain required retained tokens')
    if target_deltas is not None and len(target_deltas) != len(target)-1:
        raise ValueError('delta cardinality mismatch')
    if not 0 <= start < len(events):
        return 'REJECT', None
    if events[start].effective == '?':
        return 'UNRESOLVED', None
    if events[start].effective != target[0]:
        return 'REJECT', None
    matched, skipped, run = [], [], []
    j = start
    while j < len(events):
        e = events[j]
        if e.effective == '?':
            return 'UNRESOLVED', None
        if e.effective == 'F':
            run.append(j)
            skipped.append(j)
            if len(run) > max_run or len(skipped) > max_total:
                return 'REJECT', None
            j += 1
            continue
        if e.effective != target[len(matched)]:
            return 'REJECT', None
        if matched:
            prev = matched[-1]
            if run:
                span = events[run[-1]].time - events[run[0]].time
                path = sum(abs(events[k].price-events[k-1].price)
                           for k in range(prev+1, j+1))
                if span > max_span or path > max_path:
                    return 'REJECT', None
            if target_deltas is not None:
                delta = e.price-events[prev].price
                if abs(delta-target_deltas[len(matched)-1]) > tolerance:
                    return 'REJECT', None
        matched.append(j)
        run = []
        if len(matched) == len(target):
            deltas = [None] + [events[b].price-events[a].price
                               for a,b in zip(matched,matched[1:])]
            return 'LOCALIZED', dict(window=(start,j+1),
                matched=matched, skipped=skipped, deltas=deltas,
                anchor_hypothesis=j)
        j += 1
    return 'REJECT', None

def search(segments, **settings):
    found, unresolved = [], []
    for sid, events in enumerate(segments):
        for i,e in enumerate(events):
            if e.effective == 'F':
                continue
            status, record = merge_at(events,i,**settings)
            if status == 'LOCALIZED':
                found.append((sid,record))
            elif status == 'UNRESOLVED':
                unresolved.append((sid,i))
    return found, unresolved

canonical = fixture('PVPVPVP','PVFFPVP',[110,103,104,103.5,112,106,115])
exact = fixture('PVPVP','PVPVP',[110,103,112,106,115])
wrong = fixture('PVCVP','PVCVP',[110,103,112,106,115])
status, r = merge_at(canonical,0)
assert status == 'LOCALIZED'
assert r['window'] == (0,7)
assert r['matched'] == [0,1,4,5,6]
assert r['skipped'] == [2,3]
assert r['deltas'] == [None,-7,9,-6,9]
assert r['anchor_hypothesis'] == 6
assert merge_at(canonical,0,max_run=1)[0] == 'REJECT'
assert merge_at(canonical,0,max_path=F(9))[0] == 'REJECT'
assert merge_at(canonical,0,max_span=59)[0] == 'REJECT'
assert merge_at(canonical,0,target_deltas=[-7,9,-6,9])[0] == 'LOCALIZED'
assert merge_at(canonical,0,target_deltas=[-7,12,-6,9])[0] == 'REJECT'
found, unresolved = search([canonical,exact,wrong])
assert [(s,r['window']) for s,r in found] == [(0,(0,7)),(1,(0,5))]
assert not unresolved
unknown = fixture('PVPVPVP','PV?FPVP',[110,103,104,103.5,112,106,115])
assert merge_at(unknown,0)[0] == 'UNRESOLVED'
overlap = fixture('PVPVPVP','PVPVPVP',[110,103,112,106,115,108,117])
assert [r['window'] for _,r in search([overlap])[0]] == [(0,5),(2,7)]
assert not search([exact[:2],exact[2:]])[0]
print('Matched:', r['matched'])
print('Skipped:', r['skipped'])
print('Effective deltas:', [None if x is None else str(x) for x in r['deltas']])
print('Localized windows:', [(s,r['window']) for s,r in found])
print('All fixture assertions passed.')
```

## 9. Indexing and computational economics

For target length m and at most s skipped members, one attempt costs O(m+s), assuming constant-time qualification lookup and bounded per-member work. The connecting-path calculations traverse disjoint runs within an attempt. With K eligible starts, the simple baseline costs O(K(m+s)) plus preparation and output. This is not a claim of globally linear search.

A posting list for the first required token can reduce K. A q-gram index can help when built on the same effective view and when the q-gram is guaranteed contiguous in the admitted search language. A raw contiguous q-gram index alone can miss candidates containing qualified fillers. Target-dependent qualification may require a target-specific effective view or a conservative index.

For a hypothetical 100,000 eligible positions, m=5 and s=4, the baseline upper bound is 900,000 cursor visits. If a compatible first-token index reduces starts to 20,000, the corresponding bound is 180,000 visits, excluding index construction, budget checks and output. These are illustrative operation bounds, not measured speedups.

## 10. Coverage and evidence

A production candidate record includes target revision, curve snapshot, segment, half-open interval, original matched/skipped IDs, effective deltas, anchor hypothesis, policy revision, evidence references and availability cutoff. Preserve failed-attempt reasons when useful for method learning.

Distinguish COMPLETE_WITHIN_CONTRACT from PARTIAL_BUDGET, PARTIAL_HEURISTIC and UNRESOLVED_EVIDENCE. Exhausting the permitted starts establishes completeness only for the declared search language. It does not establish recall against unrestricted structural matching. Unknown evidence must remain visible in the coverage ledger.

## 11. Downstream handoff

Phase 1 publishes candidate references and localization evidence. Phase 2 independently qualifies the anchor, selects frame membership and computes H or other descriptors. Phase 3 resolves structural correspondence and scoring. The candidate may fail either downstream phase. Market impact is evaluated separately using point-in-time evidence.

## 12. Exercises and expected results

| Exercise | Expected result |
|---|---|
| E01: Disable skipping by retaining original types | Canonical start 0 matches indices 0–4; the window is different, and another overlapping match begins at 2. |
| E02: Set max consecutive filler to 1 | Canonical start 0 rejects. |
| E03: Set path budget to 9 | Reject; absolute path is 10, not signed delta 9. |
| E04: Translate all prices by 20 | Same token matching, deltas and path budgets. |
| E05: Set target bridge delta to 12 with tolerance 2 | Reject under optional delta gate. |
| E06: Mark index 2 unknown | Unresolved at start 0, not filler. |
| E07: Split the exact sequence into two segments | No cross-segment candidate. |
| E08: Search the overlapping seven-token sequence | Two distinct windows. |
| E09: Change the final anchor role | Requires a new target contract; do not silently reuse the old anchor hypothesis. |
| E10: Compare raw and effective q-grams | Raw contiguous indexing may omit admitted filler-containing windows. |

## 13. Acceptance and research boundaries

The reference lab passes when its assertions reproduce the declared windows, correspondence, delta reconstruction, inclusive budgets, unknown handling, overlap and segment isolation. The implementation is a deterministic teaching baseline, not a production index or empirical market experiment. General insertions/deletions, missing required VIPs, multiple anchor hypotheses, adaptive qualification, streaming availability and performance benchmarking remain open. Compare future engines against exhaustive enumeration under identical contracts before making efficiency or recall claims.

## 14. Engineering principle and relay

> Keep the sequence engine stable, qualify structural members through explicit policies, and preserve the evidence needed by downstream computational responsibilities.

The next lab, [EX-005 — Dynamic Filler Downgrade](EX-005-Dynamic-Filler-Downgrade-Lab.md), develops the qualification plugin and its Control Plane. See also [MCPMA-005](../papers/MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md) and [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md).

Planned illustration: [Fig-006 — Event Sequence Search and Merge Localization](../figures/Fig-006-Event-Sequence-Search-and-Merge-Localization.png).
