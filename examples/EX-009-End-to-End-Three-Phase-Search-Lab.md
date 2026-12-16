# EX-009 — End-to-End Three-Phase Search Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Executable synthetic teaching fixture; proposed engineering architecture, not a market benchmark.

## 1. Purpose

Integrate EX-001 through EX-008 into a single reproducible localization, filtering and qualification pipeline. The objective is not to make each stage solve the entire matching problem. It is to allocate computational responsibilities so that inexpensive evidence establishes the conditions for progressively more selective computation.

The lab demonstrates exact symbolic localization, bounded filler-aware merge, progressive reference formation, certified geometric exclusion, fixed-correspondence scoring, evidence preservation and residual routing. Market impact and effectiveness remain separate downstream responsibilities.

## 2. Architecture and responsibility contracts

```mermaid
flowchart TD
 A[Observation and Event CCC] --> B[Phase 1: Merge Localization]
 B --> C[Anchor Qualification and Frame Summary]
 C --> D[Phase 2: H Filter]
 D -->|Forward| E[Phase 3: Pairwise Scoring Tree]
 D -->|Certified exclusion| F[Decision Ledger]
 E --> F
 B -->|Contract rejection or unresolved| F
 F --> G[Residual Routing and Method Learning]
 F -->|Qualified occurrence| H[Separate Market Evaluation]
```

See [Fig-012](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png).

Phase 1 consumes event words and emits a candidate window, matched and skipped member references, and an anchor hypothesis. Phase 2 qualifies the reference and constructs a frame under its own membership contract. Phase 3 consumes compatible frame evidence and correspondence, not merely a scalar H. A Phase 1 filler decision does not automatically delete a Phase 2 frame member.

The Mother FIU coordinates child FIUs for preparation, localization, frame qualification, fine matching and publication. Residual routing is a bounded follow-up operation, not an unrestricted recursive retry.

## 3. Canonical dataset

Use independent synthetic segments, sampled every 60 seconds. The target price vector is `[100,110,103,112,106,115]`. The final sample is the designated anchor. All six samples are manually designated frame members, including the anchor; this is not a claim that all six are automatically extracted VIPs.

| ID | Prices | Purpose |
|---|---|---|
| I | 100,110,103,112,106,115 | Identical |
| A | 120,130,123,132,126,135 | Translation |
| B | 100,112,101,112,106,115 | H collision |
| C | 200,220,206,224,212,230 | Scaling |
| D | 100,110,112,103,106,115 | Different event sequence |
| E | 100,110,104,112,107,115 | Near match |

No segment may be joined to another. This fixture enumerates six predeclared windows, not every sliding window of a real market history. Each segment has its own observation and availability timestamps. Assume zero ingestion delay for this offline example. The last observation must be available before the full frame can be qualified.

## 4. Resolved Control Plane

```yaml
contract: ex009-baseline@0.1.0
perspective: raw-price-aligned
extraction:
  left_neighbors: 1
  right_neighbors: 1
  minimum_prominence: 1
  cliffs: disabled
  endpoints: unconfirmed
search:
  mode: exact
  adjacent_delta_gate: disabled
  filler: disabled
frame:
  anchor_role: designated_terminal_sample
  membership: all_six_designated_samples
  anchor_included: true
  weights: equal
filter:
  h_tolerance: 2
  rejection_mode: certified_only
matching:
  correspondence: fixed_order_one_to_one
  price_scale: 2
  time_scale_seconds: 60
  weights: {event: 0.2, geometry: 0.6, temporal: 0.2}
  threshold: 0.85
  equality: retain
```

These settings are illustrative, not production defaults. Freeze them for each run. Changes create a new contract revision and may invalidate dependent results.

## 5. Phase 1 — Event Sequence Localization

For an interior sample, emit P when both adjacent differences support a strict maximum with minimum prominence at least one; emit V for the analogous minimum. Endpoints are not automatically extrema. The target sequence is `P V P V`, with interior indices 1,2,3,4. Its adjacent event deltas are undefined, -7, +9, -6. The anchor is a separate designated terminal role, not a fifth word.

I, A, B, C and E have the target sequence. D has only `P V` at indices 2 and 3 and is rejected under this exact search contract. This rejection is not a theorem about unrestricted geometric similarity.

For each successful localization, retain the segment ID, event correspondence, window [0,6), terminal anchor hypothesis, evidence availability and contract version. The minimal event span is [1,5); the designated frame window extends beyond it by explicit fixture policy.

## 6. Phase 2 — Progressive Reference Formation

After localization, verify the anchor is observed, its role is compatible, and all required observations are available at the decision cutoff. A missing anchor is UNRESOLVED; a verified incompatible role is REJECT. Do not invent an anchor from a mean or substitute the latest available point.

For each frame member i, compute X_i = t_i - t_a and D_i = y_i - y_a. The target coordinates are X = [-300,-240,-180,-120,-60,0] seconds and D = [-15,-5,-12,-3,-9,0].

The signed Half-Magnitude is H = y_a - S/n = -mean(D), where S is the sum of the designated member prices. The target has S=646, n=6, H=22/3. This is a signed descriptor, not half the peak-to-peak range.

## 7. Certified geometric filtering

Let h = abs(H_T-H_C). For fixed equal-cardinality aligned frames, the triangle inequality gives h <= mean(abs(D_C-D_T)) = E_Y. With q_G=max(0,1-E_Y/2), and the other branch scores bounded by one, the root score satisfies:

`Q <= U = 0.4 + 0.6 * max(0,1-h/2)`.

The lab rejects in Phase 2 only if h > 2 AND U < 0.85. Equality is retained. This deliberately conservative policy combines a configured H gate with a mathematical certificate. The certificate requires the same metric, membership, correspondence and scoring contract. It cannot be transferred to arbitrary alignments or normalization policies.

| ID | H | h | U | Phase 2 |
|---|---:|---:|---:|---|
| I | 22/3 | 0 | 1 | Forward |
| A | 22/3 | 0 | 1 | Forward |
| B | 22/3 | 0 | 1 | Forward |
| C | 44/3 | 22/3 | 2/5 | Certified reject |
| E | 7 | 1/3 | 9/10 | Forward |

An H collision is not a false rejection. It is a limitation of a summary descriptor that leaves more work for Phase 3. An uncertified heuristic rejection should be recorded in shadow mode and forwarded for independent comparison.

## 8. Phase 3 — Pairwise scoring tree

Use fixed one-to-one correspondence for all six frame members, including the anchor. Event compatibility is one for localized candidates in this fixture. Temporal score is one because the relative timestamps are identical. In general, q_X=max(0,1-E_X/60), where E_X is the mean absolute relative-time error in seconds.

Compute signed residual r_i=D_Ci-D_Ti, E_Y=mean(abs(r_i)), and Q=0.2*q_E+0.6*q_G+0.2*q_X. Pass if Q >= 0.85 and mandatory gates are satisfied.

For B, r=[0,2,-2,0,0,0], E_Y=2/3 and Q=4/5. Its H collision is resolved by fine matching. For E, r=[0,0,1,0,1,0], E_Y=1/3 and Q=9/10. E is a valid near match under this contract.

Missing branch scores must not be silently zeroed or renormalized. For known weighted sum L and known weight coverage c, use the conservative interval [L,L+1-c]. Reject if the upper endpoint is strictly below threshold or a verified mandatory veto applies; pass only if the lower endpoint meets threshold and mandatory gates are verified. Otherwise return UNRESOLVED.

## 9. End-to-end result ledger

| ID | Phase 1 | Phase 2 | Phase 3 | Terminal decision |
|---|---|---|---|---|
| I | Localized | Forward | 1 | PASS |
| A | Localized | Forward | 1 | PASS |
| B | Localized | Forward | 4/5 | REJECT_P3 |
| C | Localized | Certified reject | Not executed | SAFE_REJECT_P2 |
| D | Contract reject | Not executed | Not executed | REJECT_P1 |
| E | Localized | Forward | 9/10 | PASS |

The funnel is 6 -> 5 -> 4 -> 3. The reference Phase 3 score for C is 2/5 when calculated separately for verification. Do not report that reference calculation as a production pipeline execution. The ledger distinguishes rejected, unresolved, unvisited and evaluated candidates. Complete coverage means complete within the declared universe and search contract.

## 10. Optional integration — bounded filler-aware search

Use the separate EX-004/EX-005 labeled event fixture, not the six-member canonical frame:

- Original words: P V P V P V P.
- Prices: 110,103,104,103.5,112,106,115.
- Supplied prominence CCC: 7,7,0.5,0.5,6,6,9.
- Threshold: 1; terminal anchor protected from downgrade.
- Qualified words: P V F F P V P.
- Target: P V P V P with terminal anchor role.
- Matched indices: 0,1,4,5,6; skipped: 2,3.

The effective deltas are undefined,-7,+9,-6,+9. The connecting absolute price path across the skipped run is 10; excess variation is 1. With maximum consecutive fillers 2, total 4, skipped-member span 120 seconds and path 10, this match is admitted. The actual skipped-member span is 60 seconds. Equality is allowed.

This is a separate search contract with five required words. Its Phase 2 frame membership must be independently specified before comparing H; do not reuse the six-member target's certificate. Protected status prevents downgrade but does not establish anchor validity. Unknown quality evidence requires resolution rather than automatic skipping.

## 11. FIU interfaces and evidence handoff

```text
localize(targetRef, indexRef, searchContract) -> LocalizationResult
qualifyAnchor(hypothesisRef, frameContract, cutoff) -> AnchorResult
qualifyFrame(targetRef, candidateRef, frameContract) -> FilterResult
fineMatch(targetRef, candidateRef, matchingContract) -> MatchingResult
publishDecision(resultRefs, coverageRef) -> DecisionRecord
```

Every result carries immutable input references, method and settings revisions, evidence references, availability cutoff, status, residuals and resource usage. Execution status (COMPLETED/PARTIAL/FAILED/CANCELLED) is separate from qualification (PASS/REJECT/UNRESOLVED/NOT_APPLICABLE). A failed computation is not a negative match.

Example residual paths: B -> geometry -> members 1 and 2; D -> event sequence -> required words absent under current extraction; missing anchor -> observation evidence -> upstream qualification. Route only the affected interval or dependency, with bounded retries. Preserve the original decision and publish a new revision when evidence changes.

## 12. Computational economics and reuse

For N candidate starts, per-stage costs c1,c2,c3 and conditional retention r1,r2, the simplified cost is N*c1+N*r1*c2+N*r1*r2*c3. For N=1,000,000, costs 1,8,100 and retention .05,.2, the cascade costs 2.4 million units versus 100 million for direct fine matching. This is a hypothetical model, excluding preparation, index maintenance, certificate validation and output costs. It is not a measured speedup or a guarantee of equivalent coverage.

For conditional recalls q1,q2,q3 measured on the same nested reference population, total recall is their product. High individual recall does not imply perfect end-to-end recall. Use exhaustive reference matching and independent labels to evaluate each stage separately.

Cache raw observations, extraction CCC, effective event views, frame sums/counts and pairwise residuals under explicit dependencies. A threshold-only revision can reuse compatible scores; a weight revision can reuse branch scores but invalidates root decisions and dependent certificates. A membership revision invalidates frame summaries and correspondence-dependent evidence. Reuse requires compatible contracts, not merely matching IDs.

## 13. Executable Python reference implementation

Python 3 standard library only. The code implements the six-window exact-search fixture, independent reference checks, and the separate bounded-filler example. Fraction arithmetic avoids rounding ambiguity at qualification boundaries.

```python
from fractions import Fraction as F

T = tuple(map(F, [100,110,103,112,106,115]))
CASES = {
    'I': T,
    'A': tuple(y+20 for y in T),
    'B': tuple(map(F,[100,112,101,112,106,115])),
    'C': tuple(2*y for y in T),
    'D': tuple(map(F,[100,110,112,103,106,115])),
    'E': tuple(map(F,[100,110,104,112,107,115])),
}
THETA = F(17,20)

def events(y):
    out = []
    for i in range(1,len(y)-1):
        if None in y[i-1:i+2]:
            continue
        a,b,c = y[i-1:i+2]
        if min(b-a,b-c) >= 1:
            out.append((i,'P'))
        elif min(a-b,c-b) >= 1:
            out.append((i,'V'))
    return out

def words(y):
    return tuple(w for _,w in events(y))

def frame(y, cutoff=300, role_ok=True):
    if not role_ok:
        return 'REJECT', None
    if len(y)!=6 or any(v is None for v in y) or cutoff<300:
        return 'UNRESOLVED', None
    d = tuple(v-y[-1] for v in y)
    return 'QUALIFIED', (d,-sum(d)/len(d))

def fine(d, target, event=F(1), temporal=F(1)):
    assert len(d)==len(target)>0
    r = tuple(a-b for a,b in zip(d,target))
    e = sum(map(abs,r))/len(r)
    qg = max(F(0),1-e/2)
    return F(1,5)*event+F(3,5)*qg+F(1,5)*temporal,r

_, (td,th) = frame(T)

def pipeline(y, cutoff=300, role_ok=True):
    record = {'p1':False,'p2_forward':False,'p3':False}
    if any(v is None for v in y) or cutoff<300:
        return 'UNRESOLVED',record
    if words(y)!=words(T):
        return 'REJECT_P1',record
    record['p1']=True
    status, fr = frame(y,cutoff,role_ok)
    if status!='QUALIFIED':
        return status+'_ANCHOR',record
    d,h=fr
    dist=abs(h-th)
    upper=F(2,5)+F(3,5)*max(F(0),1-dist/2)
    record.update(h=h,distance=dist,upper=upper)
    if dist>2 and upper<THETA:
        return 'SAFE_REJECT_P2',record
    record['p2_forward']=True
    q,r=fine(d,td)
    record.update(p3=True,score=q,residual=r)
    return ('PASS' if q>=THETA else 'REJECT_P3'),record

results={k:pipeline(y) for k,y in CASES.items()}
assert [v[0] for v in results.values()]==[
    'PASS','PASS','REJECT_P3','SAFE_REJECT_P2','REJECT_P1','PASS']
assert results['B'][1]['score']==F(4,5)
assert results['E'][1]['score']==F(9,10)
assert results['B'][1]['residual']==(0,2,-2,0,0,0)
assert not results['C'][1]['p3']
assert fine(frame(CASES['C'])[1][0],td)[0]==F(2,5)
assert pipeline(T,cutoff=299)[0]=='UNRESOLVED'
assert pipeline(T[:-1]+(None,))[0]=='UNRESOLVED'
assert pipeline(T,role_ok=False)[0]=='REJECT_ANCHOR'
for k,(decision,r) in results.items():
    if r['p1']:
        ref,_=fine(frame(CASES[k])[1][0],td)
        assert ref<=r['upper']
        if decision=='SAFE_REJECT_P2':
            assert ref<THETA
    print(k,decision,r.get('score','not executed'))
print('Funnel:',len(results),sum(r['p1'] for _,r in results.values()),
      sum(r['p2_forward'] for _,r in results.values()),
      sum(d=='PASS' for d,_ in results.values()))

# Separate prequalified filler fixture: fixed start, fixed role.
y=tuple(map(F,['110','103','104','103.5','112','106','115']))
quality=tuple(map(F,['7','7','.5','.5','6','6','9']))
original='PVPVPVP'
qualified=''.join('F' if q<1 and i!=6 else original[i]
                  for i,q in enumerate(quality))
def merge(qualified,y,max_run=2,max_total=4,max_span=120,max_path=10):
    target='PVPVP'; matched=[]; skipped=[]; run=[]
    for i,w in enumerate(qualified):
        if w=='?': return 'UNRESOLVED',matched,skipped
        if w=='F':
            if not matched: return 'REJECT',matched,skipped
            run.append(i); skipped.append(i)
            if len(run)>max_run or len(skipped)>max_total:
                return 'REJECT',matched,skipped
            continue
        if w!=target[len(matched)]: return 'REJECT',matched,skipped
        if run:
            path=sum(abs(y[k]-y[k-1]) for k in range(matched[-1]+1,i+1))
            if path>max_path or (run[-1]-run[0])*60>max_span:
                return 'REJECT',matched,skipped
            run=[]
        matched.append(i)
        if len(matched)==len(target):
            return ('LOCALIZED' if i==6 else 'REJECT'),matched,skipped
    return 'REJECT',matched,skipped
status,m,s=merge(qualified,y)
assert qualified=='PVFFPVP' and status=='LOCALIZED'
assert m==[0,1,4,5,6] and s==[2,3]
assert [y[b]-y[a] for a,b in zip(m,m[1:])]==[-7,9,-6,9]
assert merge(qualified,y,max_run=1)[0]=='REJECT'
assert merge(qualified,y,max_path=9)[0]=='REJECT'
assert merge('PV?FPVP',y)[0]=='UNRESOLVED'
print('Filler fixture:',status,m,s)
print('All fixture assertions passed.')
```

The optional merge implementation tests one fixed start and a prequalified view. Production indexing, all-start enumeration and target-dependent qualification are separate engineering tasks. The exact pipeline conservatively waits for the complete segment; it does not simulate streaming confirmation.

## 14. Exercises and expected results

1. **Translation:** Add 50 to every target price. Both delta vectors and H remain unchanged; Q=1.
2. **Collision:** Inspect B. H distance is zero but E_Y=2/3; Q=0.8.
3. **Threshold revision:** Set theta to 0.75. B passes; recompute any affected certificates.
4. **Weight revision:** Set geometry weight to 0.4 and other weights to 0.3 each. B scores 13/15 and passes at 0.85.
5. **Aggressive heuristic:** Set H tolerance to 0.25 without certification. E is falsely rejected relative to the original Phase 3 contract. Shadow evaluation exposes the error.
6. **Anchor membership:** Exclude the anchor from the target mean. H becomes 8.8; the old six-member certificate cannot be reused unchanged.
7. **Missing evidence:** Remove the terminal observation. Return UNRESOLVED, not zero H or a fabricated anchor.
8. **Filler budget:** Reduce maximum connecting path to 9. The optional filler fixture is rejected under that search contract, despite its effective bridge delta being 9.
9. **Time availability:** Set cutoff to 299 seconds. The complete six-member frame is not yet available.
10. **Cost and recall:** Measure actual stage costs and reference-qualified candidates on a new dataset. Include preprocessing and coverage; do not treat the synthetic funnel as an empirical recall estimate.

## 15. Research relay and validation boundaries

This lab verifies arithmetic, interface behavior and the synthetic integration contract. It does not establish market predictability, empirical recall, novelty or production throughput. Next steps are exhaustive window enumeration, independent labels, near-aligned correspondence, shadow evaluation, chronological market replay and measured computational economics. Separate proposal, execution and validation responsibilities. Promote revised methods only after independent evaluation.

The qualified occurrences are inputs to market evaluation, not trading signals by themselves. Context, event interference, transaction costs and outcome availability belong to separate evaluation contracts.

**Engineering principle:** Share compatible evidence across stages, form new computational conditions where they become available, and assign each stage only the responsibilities for which its evidence and methods are qualified.

## 16. Related repository assets

- [EX-004 — Merge Search](EX-004-Event-Sequence-Merge-Search-Lab.md)
- [EX-005 — Dynamic Filler](EX-005-Dynamic-Filler-Downgrade-Lab.md)
- [EX-006 — Anchor and H](EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md)
- [EX-007 — Collision and False Rejection](EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md)
- [EX-008 — Fine Matching](EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md)
- [SPEC-010 — Pipeline and FIU Interfaces](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md)
- [MCPMA-010 — Integration and Computational Economics](../papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- Next: [EX-010 — Multi-Pattern and Multi-Curve Search](EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md).
