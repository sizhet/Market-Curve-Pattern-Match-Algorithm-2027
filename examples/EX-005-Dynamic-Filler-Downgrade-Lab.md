# EX-005 — Dynamic Filler Downgrade Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic engineering lab; proposed method, not market-validated.  
**Prerequisites:** [EX-004](EX-004-Event-Sequence-Merge-Search-Lab.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md).

## 1. Objective

Demonstrate how a stable sequence merge engine can consume a qualified event view produced by a replaceable policy. A weak but observed VIP may become a filler for a particular localization task without ceasing to exist as a structural observation. This is a restricted solution to near-aligned matching, not a general solution to missing or unaligned structures.

![Control Plane and Dynamic Filler Qualification](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png)

The lab separates three responsibilities: evidence preservation, contextual member qualification, and deterministic sequence execution. A fourth responsibility, independent validation, evaluates whether the resulting policy improves the search system.

## 2. Canonical fixture

Use the manually labeled event sequence from EX-004. These prominence values are supplied quality CCCs, not the output of automatic extrema extraction. Time is in seconds, price and prominence in compatible price units.

| ID | Time | Price | Original word | Prominence CCC | Protected |
|---:|---:|---:|:---:|---:|:---:|
| 0 | 0 | 110 | P | 7 | No |
| 1 | 60 | 103 | V | 7 | No |
| 2 | 120 | 104 | P | 0.5 | No |
| 3 | 180 | 103.5 | V | 0.5 | No |
| 4 | 240 | 112 | P | 6 | No |
| 5 | 300 | 106 | V | 6 | No |
| 6 | 360 | 115 | P | 9 | Yes |

Target words: `P V P V P`. The last target member has the triggering-anchor role. The final candidate member is protected by the supplied anchor-eligibility policy; its actual anchor qualification belongs to Phase 2. All fixture evidence is assumed available at the observation cutoff. No market outcome is used.

## 3. Control Plane

```yaml
policy_id: prominence-filler
revision: 0.1.0
perspective: raw-price-event-localization
minimum_prominence: 1
comparison: strictly_below
eligible_types: [P, V]
protected_role_override: retain
missing_quality: unresolved
max_consecutive_fillers: 2
max_total_fillers: 4
max_skipped_member_span_seconds: 120
max_connecting_absolute_price_path: 10
adjacent_delta_gate: disabled
```

These values are illustrative, not recommended market thresholds. A resolved contract must identify the evidence snapshot, target revision, metric units, policy implementation and settings revision. Unknown protection status or incompatible quality units require resolution before applying the policy.

## 4. Qualification plugin

A Boolean plugin is sufficient only when evidence and eligibility are already resolved. The general interface is tri-state:

```text
qualifyWord(eventRef, resolvedControlPlane)
    -> RETAIN | FILLER | UNRESOLVED
       + reason + evidenceRefs + policyRevision

isFiller(event, resolvedControlPlane) -> bool
    # permitted only for resolved RETAIN/FILLER decisions
```

Order of responsibility: verify contract and observed member identity; retain protected members; accept explicitly eligible native fillers; check type and quality eligibility; downgrade only when prominence is strictly below the threshold. Missing quality is not zero quality. A missing observation is not a filler. A protected member remains retained even when its prominence is low; retention does not certify its anchor role.

## 5. Step-by-step projection

| ID | Original | Effective qualification | Reason |
|---:|:---:|:---:|---|
| 0 | P | P | Prominence >= 1 |
| 1 | V | V | Prominence >= 1 |
| 2 | P | F | 0.5 < 1 |
| 3 | V | F | 0.5 < 1 |
| 4 | P | P | Prominence >= 1 |
| 5 | V | V | Prominence >= 1 |
| 6 | P | P | Protected role |

Original: `P V P V P V P`  
Qualified: `P V F F P V P`  
Effective: `P V P V P`

The original record is immutable. Publish a separate qualification record containing event ID, original word, effective word, decision, reason, quality evidence reference, perspective, target scope, snapshot and policy revision. A new policy creates a new view, not a rewrite of old evidence.

## 6. Merge execution and budgets

The stable engine starts at each eligible retained member. At a retained word it compares the next required target word; at a qualified filler it advances only the candidate cursor. It stops at a mismatch, unresolved member, segment boundary, budget violation or successful completion. Leading and trailing fillers are outside the minimal matched window. No required target member may be silently skipped.

For the start at ID 0, matched IDs are `[0,1,4,5,6]`, skipped IDs `[2,3]`, minimal half-open window `[0,7)`, anchor hypothesis ID 6. The skipped-member span is 180 - 120 = 60 seconds. The connecting path includes the edges from the preceding retained member through the skipped run to the next retained member:

- Signed effective delta: 1 - 0.5 + 8.5 = 9.
- Absolute connecting path: 1 + 0.5 + 8.5 = 10.
- Excess variation: 10 - abs(9) = 1.
- Consecutive and total skipped members: 2.

All budgets pass, including equality at the path limit. Original adjacent deltas are `[undefined,-7,1,-0.5,8.5,-6,9]`; effective deltas are `[undefined,-7,9,-6,9]`. Excess variation is a separate descriptor, not a replacement for the absolute path budget.

## 7. Why prequalification matters

At candidate ID 2 the original word P equals the next target word P. A mismatch-only filler test would consume this weak P before asking whether it should be skipped. It may then consume weak V at ID 3 and finish at ID 4, yielding a different anchor hypothesis. Prequalification avoids this greedy ambiguity under a fixed policy. This does not prove that the prequalified interpretation is always correct. Competing interpretations can be evaluated under distinct versioned policies.

## 8. Controlled policy experiments

| Revision | Minimum prominence | Max run | Expected result at start 0 |
|---|---:|---:|---|
| A | 0.5 | 2 | Exact localization at IDs 0–4; anchor hypothesis 4 |
| B | 1 | 2 | Localization at IDs 0,1,4,5,6; anchor hypothesis 6 |
| C | 1 | 1 | Reject this start under filler budget |
| D | 7 | 2 | Reject this start: required retained sequence is incomplete |

Revision A illustrates that exact symbolic matching can produce a different occurrence, not necessarily a failure. For this comparison the last matched P is an anchor hypothesis, not a qualified anchor; if a task mandates candidate ID 6 as the only eligible anchor, revision A must fail that separate gate. Revision D retains IDs 0,1,6 because the threshold is strict and ID 6 is protected. None of these outcomes establishes which policy is best for real markets.

## 9. Executable Python reference

The following standard-library implementation uses exact rational arithmetic. It models one segment at a time, fixed target words, supplied quality CCCs and prequalified native fillers. It is intentionally a teaching baseline rather than a production search index.

```python
from dataclasses import dataclass, replace
from fractions import Fraction as F

@dataclass(frozen=True)
class Event:
    id: int
    t: int
    y: F
    word: str
    quality: F | None
    protected: bool = False
    segment: int = 0

@dataclass(frozen=True)
class Policy:
    threshold: F = F(1)
    max_run: int = 2
    max_total: int = 4
    max_span: int = 120
    max_path: F = F(10)


def qualify(e, p):
    if e.protected:
        return 'RETAIN', 'protected'
    if e.word == 'F':
        return 'FILLER', 'native'
    if e.word not in ('P', 'V'):
        return 'RETAIN', 'ineligible_type'
    if e.quality is None:
        return 'UNRESOLVED', 'missing_quality'
    if e.quality < p.threshold:
        return 'FILLER', 'low_prominence'
    return 'RETAIN', 'threshold_met'


def merge_at(events, decisions, target, start, p):
    if not target or not 0 <= start < len(events):
        return {'status': 'INVALID_CONTRACT'}
    if decisions[start][0] == 'UNRESOLVED':
        return {'status': 'UNRESOLVED'}
    if decisions[start][0] != 'RETAIN':
        return {'status': 'REJECT'}
    matched, skipped, run = [], [], []
    j = 0
    for i in range(start, len(events)):
        if events[i].segment != events[start].segment:
            return {'status': 'REJECT', 'reason': 'segment_boundary'}
        state, reason = decisions[i]
        if state == 'UNRESOLVED':
            return {'status': 'UNRESOLVED', 'reason': reason}
        if state == 'FILLER':
            run.append(i)
            skipped.append(i)
            if len(run) > p.max_run or len(skipped) > p.max_total:
                return {'status': 'REJECT', 'reason': 'count_budget'}
            continue
        if events[i].word != target[j]:
            return {'status': 'REJECT', 'reason': 'word_mismatch'}
        if run:
            span = events[run[-1]].t - events[run[0]].t
            path = sum(abs(events[k].y-events[k-1].y)
                       for k in range(matched[-1]+1, i+1))
            if span > p.max_span or path > p.max_path:
                return {'status': 'REJECT', 'reason': 'run_budget'}
            run.clear()
        matched.append(i)
        j += 1
        if j == len(target):
            ids = [events[k].id for k in matched]
            delta = [None] + [events[b].y-events[a].y
                              for a,b in zip(matched, matched[1:])]
            return dict(status='LOCALIZED', matched=ids,
                        skipped=[events[k].id for k in skipped],
                        window=(start,i+1), anchor=ids[-1], delta=delta)
    return {'status': 'REJECT', 'reason': 'incomplete'}


def run(events, p, start=0):
    return merge_at(events, [qualify(e,p) for e in events],
                    'PVPVP', start, p)

E = tuple(Event(i,60*i,F(y),w,F(q),i==6)
          for i,(y,w,q) in enumerate(zip(
              ['110','103','104','103.5','112','106','115'],
              'PVPVPVP',['7','7','.5','.5','6','6','9'])))
p = Policy()
r = run(E,p)
assert r['matched'] == [0,1,4,5,6]
assert r['skipped'] == [2,3] and r['window'] == (0,7)
assert r['delta'] == [None,-7,9,-6,9]
assert r['anchor'] == 6
assert run(E,replace(p,threshold=F('.5')))['anchor'] == 4
assert run(E,replace(p,max_run=1))['status'] == 'REJECT'
assert run(E,replace(p,max_path=F('9.5')))['status'] == 'REJECT'
assert run(E,replace(p,max_span=59))['status'] == 'REJECT'
assert run(E,replace(p,threshold=F(7)))['status'] == 'REJECT'
unknown = E[:2]+(replace(E[2],quality=None),)+E[3:]
assert run(unknown,p)['status'] == 'UNRESOLVED'
assert qualify(replace(E[6],quality=F(0)),p)[0] == 'RETAIN'
broken = E[:4]+tuple(replace(e,segment=1) for e in E[4:])
assert run(broken,p)['status'] == 'REJECT'
shifted = tuple(replace(e,y=e.y+20) for e in E)
assert run(shifted,p) == r
assert ''.join(e.word for e in E) == 'PVPVPVP'
print('Matched:',r['matched'],'Skipped:',r['skipped'])
print('Effective deltas:',r['delta'])
print('All fixture assertions passed.')
```

## 10. Complexity and index compatibility

With constant-time qualification and precomputed decisions, one merge attempt visits at most O(m+s) members for target length m and allowed filler count s, plus a constant number of terminating checks. The path calculations traverse disjoint skipped runs. Preparation costs O(N) for N events. Checking K starts costs O(K(m+s)) plus preparation and output. This is not a claim of linear global search. A target-specific qualification view may require its own index; raw contiguous q-grams need not be present in a legal effective sequence. Unknown starts must be recorded as unresolved rather than silently excluded from coverage.

## 11. Downstream responsibility and reuse

Phase 1 publishes matched/skipped IDs, effective deltas, window, policy revision and anchor hypothesis. Phase 2 independently qualifies the anchor and frame membership. Phase 3 independently qualifies correspondence and similarity. A filler in Phase 1 may remain a meaningful member in Phase 2 or 3. A policy revision invalidates dependent effective views, candidate sets and coverage certificates; compatible raw observations and original event CCCs remain reusable. Reuse of downstream records requires matching dependencies, not merely matching window endpoints.

## 12. Learning the qualification method

Treat the threshold policy as a baseline candidate, not a learned optimum. Compare alternative prominence, local volatility, duration, recognition confidence and contextual qualification policies using identical candidate universes and explicit budgets. Preserve false-negative residuals, candidate expansion, wrongly downgraded important members, unresolved evidence and computation cost. Use an exhaustive reference under a declared broader matching contract to estimate localization recall; distinguish this from completeness within the restricted merge contract.

A controlled development experiment can minimize computation cost subject to a minimum recall requirement and bounded candidate expansion. Freeze policies before independent chronological validation. Use separate development and test evidence, account for overlapping windows, and do not use future returns to qualify past VIPs. Market effectiveness is a separate downstream evaluation. Promote only independently validated revisions with explicit applicability conditions. The plugin interface remains stable while the policy family grows.

## 13. Exercises and expected answers

| Exercise | Change | Expected result |
|---|---|---|
| E01 | Threshold 0.5 | No weak VIP downgrade; first match ends at ID 4. |
| E02 | Threshold 1 | IDs 2 and 3 become fillers; first match ends at ID 6. |
| E03 | Max consecutive fillers 1 | Reject start 0 under the declared contract. |
| E04 | Path budget 9.5 | Reject because absolute path is 10, not 9. |
| E05 | Span budget 59 seconds | Reject because skipped-member span is 60 seconds. |
| E06 | Remove quality evidence for ID 2 | Unresolved, not filler. |
| E07 | Set protected ID 6 quality to zero | Retain; anchor qualification still separate. |
| E08 | Translate all prices by +20 | Same effective deltas and merge result with fixed quality CCCs. |
| E09 | Split segment before ID 4 | No cross-boundary match. |
| E10 | Restore the original policy | Reconstruct its view from immutable evidence; never rewrite old decisions. |

## 14. Generalization and limits

A future `isSkippable(StructuralNode, ControlPlane)` interface may support calling paths, trajectory channels and generic containers. Such a generalization requires structure-specific dependency constraints: skipping a mandatory operation in a calling path is not equivalent to ignoring a weak price extremum. The present lab cannot recover genuinely missing observations, resolve arbitrary insertions/deletions, establish causal market effects or demonstrate empirical performance gains.

**Engineering principle:** Keep the engine stable, make member qualification explicit and reversible, and learn qualification policies from independently validated residual evidence.

Related: [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [EXT-003](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md). Next: [EX-006](EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md).
