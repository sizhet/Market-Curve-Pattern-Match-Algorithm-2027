# EX-010 — Multi-Pattern Multi-Curve Search Lab

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
Version: v0.1.0 | Bottom-Up Engineering Example | Synthetic executable experiment

## 1. Objective and scope

EX-009 integrates localization, geometric filtering and fine matching for one target. This lab lifts that pipeline into a many-to-many search system. The central question is whether multiple research perspectives can consume the same qualified comparison evidence without repeating the underlying computation.

The experiment separates curve preparation, target-dependent search, pairwise qualification, organizational views and market evaluation. A sparse comparison relation is the authoritative evidence layer; trees are materialized views of that relation, not independent copies of truth.

The fixtures are synthetic, with explicitly declared six-sample windows. This is not an exhaustive sliding-window market search, a trading strategy, or an empirical performance result.

## 2. Canonical dataset

Two target patterns use the same observation times `[0,60,120,180,240,300]` seconds. All six samples are designated frame members; the last is the anchor. Only interior extrema become P/V search words. Endpoint anchor designation is supplied independently of automatic VIP extraction.

| Target | Prices | Event words | H |
|---|---|---|---:|
| T1 | 100,110,103,112,106,115 | P V P V | 22/3 |
| T2 | 100,112,101,112,106,115 | P V P V | 22/3 |

Three curves contain two declared windows each. Windows are separate segments; no search crosses a segment boundary. Each window has its own observation identity even when values are identical.

| Curve | Window | Prices | Context label |
|---|---|---|---|
| C1 | W1 | 100,110,103,112,106,115 | N |
| C1 | W2 | 120,130,123,132,126,135 | E |
| C2 | W3 | 100,112,101,112,106,115 | N |
| C2 | W4 | 200,220,206,224,212,230 | U |
| C3 | W5 | 100,110,112,103,106,115 | N |
| C3 | W6 | 100,110,104,112,107,115 | E |

N means verified absence of the specified event in the declared context window; E means a known scheduled event; U means unknown context. These labels are supplied synthetic metadata, assumed available at decision time. They are not inferred from prices and have no effect on morphology in this lab. No market outcomes are supplied.

## 3. Resolved computational contract

```yaml
contract: multi-search-lab@0.1.0
perspective: raw-price-aligned@1
observation_snapshot: synthetic-ex010@1
extraction:
  neighborhood: 1
  minimum_local_prominence: 1
  cliffs: disabled
  endpoints: unconfirmed
search:
  mode: exact_event_words
  dynamic_filler: disabled
  adjacent_delta_gate: disabled
frame:
  membership: all_six_designated_samples
  anchor: last_observed_sample
  anchor_included: true
  weights: equal
filter:
  h_tolerance: 2
  mode: certified_only
matching:
  correspondence: fixed_order_one_to_one
  geometric_scale: 2
  weights: [0.2, 0.6, 0.2]
  threshold: 0.85
  threshold_equality: pass
```

All values are illustrative lab settings, not calibrated registry defaults. Both targets share extraction and frame contracts. If a target introduces a different extraction perspective or target-dependent filler policy, only compatible upstream resources remain reusable.

## 4. Shared preparation and target-dependent execution

For each window, prepare immutable observations, event words, adjacent deltas, anchor-relative coordinates and H once per compatible contract. The lab eagerly prepares all descriptors to simplify inspection; a production pipeline may materialize frames lazily after localization.

For target t and window w:

1. Compare event words under the search contract. Reject incompatible sequences within this declared search language.
2. Validate the supplied anchor and frame contract. Compute `dH = abs(H_t - H_w)`.
3. Under the fixed aligned scoring contract, compute the upper bound `U = 1 - wG + wG * max(0, 1 - dH/sY)`. Reject only when `dH > tolerance` and `U < threshold`.
4. Otherwise compute pairwise anchor-relative price residuals, their mean absolute error E, and `qG = max(0,1-E/sY)`. Compatible event roles and identical times give qE=qX=1 in this fixture.
5. Publish `Q = wE*qE + wG*qG + wX*qX` and PASS when Q >= threshold. Preserve signed residuals and comparison provenance.

The upper bound follows from the triangle inequality: dH <= E. It is not valid for arbitrary changed membership, correspondence, weights or metrics. A missing anchor or incomplete frame must be routed as unresolved rather than silently treated as zero. This complete-data reference implementation rejects malformed inputs; it does not implement general missing-evidence routing.

## 5. Expected comparison relation

The complete declared universe has 2 x 6 = 12 pair attempts. The following matrix is a display view, not a requirement to store a dense matrix.

| Target | W1 | W2 | W3 | W4 | W5 | W6 |
|---|---|---|---|---|---|---|
| T1 | PASS 1 | PASS 1 | REJECT_P3 4/5 | SAFE_REJECT_P2 | REJECT_P1 | PASS 9/10 |
| T2 | REJECT_P3 4/5 | REJECT_P3 4/5 | PASS 1 | SAFE_REJECT_P2 | REJECT_P1 | REJECT_P3 7/10 |

T2 versus W6 has residuals `[0,-2,3,0,1,0]`, E=1 and Q=7/10, so this pair is rejected in Phase 3.

The cascade counts are 12 input pairs, 10 localized pairs, 8 fine matching calls and 4 accepted pairs. Two Phase 1 exclusions and two certified Phase 2 exclusions remain in the coverage ledger. The four Phase 3 rejections retain their scores and residuals.

A production sparse representation can store accepted and evaluated pairs individually and certified excluded regions compactly. Absence of a pair record alone never means rejection.

## 6. Five organizational perspectives

| Perspective | Grouping key | Example result |
|---|---|---|
| Pattern-centric | target revision | T1: W1,W2,W6; T2: W3 |
| Curve-centric | curve revision | C1: two accepted pairs; C2: one; C3: one |
| Occurrence-centric | window identity | W1: T1; W2: T1; W3: T2; W6: T1 |
| Event-centric | point-in-time context label | N: two; E: two; U: zero accepted pairs |
| Method-centric | resolved method contract | one contract, twelve attempts, four accepted |

Counts are pair counts unless explicitly labeled unique windows. In general one window may match several patterns, so summing pattern counts need not equal the number of unique occurrences. Overlapping windows are not automatically duplicates. All views reference stable pair IDs and evidence revisions.

A pattern-centric tree may group Target -> Curve -> Window -> Comparison -> Scoring Tree. A curve-centric tree reverses the first two grouping dimensions. These are alternative organizations of the same evidence, not alternative pairwise computations.

## 7. Recursive scoring and FIU organization

```text
Multi-Search Mother FIU
  Curve Preparation FIU (shared by compatible targets)
  Target Search FIU (one logical task per target/curve pair)
    Localization FIU
    Frame Qualification FIU
    Fine Matching FIU
  Evidence Publication FIU
  Perspective Materialization FIU
  Market Evaluation FIU (separate, when outcomes mature)
  Method Learning FIU (residual-driven, independently validated)
```

A leaf comparison has its own morphological scoring tree. An organizational node may summarize counts, coverage, score distributions or resource usage over those leaves. It must not automatically interpret a mean of similarity scores as a probability of market success. Any higher-level qualification needs its own objective, aggregation contract, weights and evidence coverage.

Execution status and qualification status remain separate. A cancelled task is not a rejected pattern. Partial budgets must expose the unvisited frontier. A complete ledger accounts for all declared pair attempts exactly once, either individually or through valid disjoint region certificates.

## 8. Evidence and reuse contract

A minimal comparison key includes target revision, curve/window revision, anchor and frame references, observation snapshot, perspective, method and resolved settings. A published comparison carries stage decisions, evidence references, score or interval, residuals, context reference, coverage and availability time. The reference code uses simplified IDs because its dataset and contract are frozen.

| Resource | Share across targets? | Condition |
|---|---|---|
| Raw observations | Yes | Same immutable snapshot |
| VIP and event encoding | Yes | Same extraction contract |
| Effective event view | Conditional | Same filler policy and target dependence |
| Anchor frame and H | Conditional | Same anchor, membership and metric |
| Pairwise residuals | Generally pair-specific | Identical correspondence and operands required |
| Branch scores | Conditional | Same metric and local scoring method |
| Root qualification | Conditional | Same weights, threshold and gates |
| Organizational view | Rebuild from references | Same underlying evidence snapshot |

Classify reuse as EXACT, CONDITIONAL, GUIDANCE or INVALID. Historical similarity alone is not a proof that a previous result remains valid.

## 9. Incremental experiment

Append W7 to C3 as a new segment with prices `[130,140,133,142,136,145]` and context U. It is a translation of T1. Under unchanged contracts, prepare only W7 and execute two new pair attempts. T1 passes with score 1; T2 rejects with score 4/5. The ledger grows from 12 to 14 attempts and from 4 to 5 accepted pairs. The old twelve records remain unchanged.

Next add a new target T3 with the same values as T1 but a distinct target identity. Existing compatible curve preparation is reusable; seven new pair attempts are required in this simple implementation. Identical content may permit deeper memoization if provenance and qualification contracts are preserved, but distinct target identities must not be erased.

A change in root threshold can reuse existing exact scores. Previously certified exclusions must be checked against the new threshold; a weaker threshold can invalidate a certificate. Changing extraction settings invalidates dependent words and search coverage, not raw observations. Updating a curve segment invalidates only dependent resources where dependency closure is known.

## 10. Computational economics

Let m be the number of targets, B_j the compatible preparation cost for curve j, and A the total target-dependent comparison cost. A naive repeated-preparation model costs `m * sum(B_j) + A`; shared preparation costs `sum(B_j) + A + R`, where R includes reuse qualification, cache access and maintenance. Savings are `(m-1)*sum(B_j)-R`.

Illustrative units: 20 targets, 100 curves, preparation cost 500 per curve, pair-dependent cost 200 per target/curve, reuse overhead 20,000. Repeated preparation costs 1,400,000; shared preparation costs 470,000; hypothetical savings 930,000 (66.43%). This assumes compatible contracts and identical coverage. It is not a measured runtime improvement.

The lab itself reduces window preparation calls from twelve to six, excluding target preparation in both counts. Pair attempts remain twelve. Sparse output alone does not guarantee subquadratic search. Dual differential trees and Mountain-Echo may reduce pair attempts when certified group summaries are available; EX-013 and EX-014 address those mechanisms.

## 11. Executable Python reference

Python 3 standard library only. Fractions preserve exact threshold boundaries. Copy the block into a Python file and run it.

```python
from fractions import Fraction as F
from collections import Counter

T = (100,110,103,112,106,115)
B = (100,112,101,112,106,115)
targets = {'T1': T, 'T2': B}
windows = {
    'W1': ('C1', T, 'N'),
    'W2': ('C1', tuple(x+20 for x in T), 'E'),
    'W3': ('C2', B, 'N'),
    'W4': ('C2', tuple(2*x for x in T), 'U'),
    'W5': ('C3', (100,110,112,103,106,115), 'N'),
    'W6': ('C3', (100,110,104,112,107,115), 'E'),
}
THETA = F(17,20)

def prepare(y):
    if len(y) != 6 or any(v is None for v in y):
        raise ValueError('complete six-member fixture required')
    y = tuple(map(F,y))
    words = []
    for l,v,r in zip(y,y[1:],y[2:]):
        if v-max(l,r) >= 1: words.append('P')
        elif min(l,r)-v >= 1: words.append('V')
    d = tuple(v-y[-1] for v in y)
    return tuple(words), d, -sum(d)/len(d)

def compare(t,c):
    tw,td,th = t
    cw,cd,ch = c
    if tw != cw:
        return ('REJECT_P1', None, None)
    dh = abs(th-ch)
    upper = F(2,5)+F(3,5)*max(0,1-dh/2)
    if dh > 2 and upper < THETA:
        return ('SAFE_REJECT_P2', None, upper)
    residual = tuple(b-a for a,b in zip(td,cd))
    e = sum(map(abs,residual))/len(residual)
    q = F(2,5)+F(3,5)*max(0,1-e/2)
    assert dh <= e and q <= upper
    return ('PASS' if q >= THETA else 'REJECT_P3',q,residual)

pt = {k:prepare(v) for k,v in targets.items()}
pw = {k:prepare(v[1]) for k,v in windows.items()}
ledger = {(t,w):compare(a,b) for t,a in pt.items() for w,b in pw.items()}

def accepted(records):
    return [k for k,v in records.items() if v[0]=='PASS']

def views(records):
    pairs = accepted(records)
    return (Counter(t for t,w in pairs),
            Counter(windows[w][0] for t,w in pairs),
            Counter(w for t,w in pairs),
            Counter(windows[w][2] for t,w in pairs))

assert len(ledger)==12
assert set(accepted(ledger))=={('T1','W1'),('T1','W2'),('T1','W6'),('T2','W3')}
assert ledger['T2','W6'][1]==F(7,10)
assert ledger['T1','W6'][1]==F(9,10)
assert Counter(v[0] for v in ledger.values())=={
    'PASS':4,'REJECT_P3':4,'SAFE_REJECT_P2':2,'REJECT_P1':2}
assert views(ledger)[0]=={'T1':3,'T2':1}
assert views(ledger)[1]=={'C1':2,'C2':1,'C3':1}
assert views(ledger)[3]=={'N':2,'E':2}
for (t,w),v in ledger.items():
    print(t,w,v[0],v[1])
old = dict(ledger)
windows['W7'] = ('C3',tuple(x+30 for x in T),'U')
pw['W7'] = prepare(windows['W7'][1])
for t,a in pt.items():
    ledger[t,'W7'] = compare(a,pw['W7'])
assert len(ledger)==14 and len(accepted(ledger))==5
assert all(ledger[k]==v for k,v in old.items())
assert ledger['T2','W7'][1]==F(4,5)
# Independent exhaustive score check for every certified exclusion.
for (t,w),v in ledger.items():
    if v[0]=='SAFE_REJECT_P2':
        e=sum(abs(a-b) for a,b in zip(pt[t][1],pw[w][1]))/6
        q=F(2,5)+F(3,5)*max(0,1-e/2)
        assert q < THETA and q <= v[2]
print('Initial funnel: 12 -> 10 -> 8 -> 4')
print('Incremental ledger:',len(ledger),'accepted:',len(accepted(ledger)))
print('All fixture assertions passed.')
```

## 12. Acceptance criteria and failure handling

The experiment succeeds when all declared pairs are accounted for, both targets share the same six prepared windows, the expected accepted relation is reproduced, certified exclusions agree with exhaustive reference scoring, and the incremental append leaves old records unchanged. A view must not trigger a new pairwise comparison merely to regroup evidence.

For production, add explicit unknown states, point-in-time evidence checks, immutable revision references, transactional publication, index coverage certificates and resource counters. If a view cannot resolve a referenced revision, report incomplete coverage. Do not replace unknown context with N, or unvisited pairs with rejection. Distinguish a candidate window from a qualified occurrence and a qualified occurrence from an economically effective signal.

## 13. Exercises and expected results

1. **Reverse the grouping order.** Curve-centric counts remain C1=2, C2=1, C3=1 before append; accepted pair IDs are unchanged.
2. **Lower threshold to 0.8.** T1/W3 and T2/W1,W2 join the accepted set; T2/W6 remains rejected. Seven pairs pass. Recheck exclusion certificates.
3. **Add T3 identical to T1 before append.** Six additional attempts and three additional accepted pairs; unique accepted windows remain four.
4. **Change only event context W2 from E to U.** Morphological results remain unchanged; event view changes to N=2,E=1,U=1.
5. **Use a target-dependent filler policy.** Reuse raw observations but qualify the effective view separately; a shared raw index may need conservative candidate expansion.
6. **Remove the anchor observation of W1.** The production design routes both affected comparisons as unresolved; the complete-data code raises an error.
7. **Append W7.** Two additional attempts, one additional acceptance, no old pair recomputation under unchanged contracts.
8. **Change geometric weight to 0.4.** Collision scores become 13/15, above 0.85. Reuse residuals, recompute root scores and requalify certificates.
9. **Introduce overlapping windows.** Preserve distinct window and anchor identities; deduplicate only under an explicit equivalence rule.
10. **Benchmark shared preparation.** Compare equal-coverage implementations, including cache construction, memory, validation, invalidation and output costs. Report measured results separately from the hypothetical model.

## 14. Research relay and limitations

The next research step is to organize both target patterns and candidate occurrences into growing differential trees, with conservative group summaries and evidence-bearing Mountain-Echo calls. A further step is to learn which perspectives and shared resources provide the greatest benefit under measured recall and cost constraints.

This lab establishes a finite executable example, not a proof of market effectiveness, universal scaling, automated method learning or production-grade FIU orchestration. Event labels are synthetic; causal interference and outcome measurement belong to separate experiments.

**Engineering principle:** Compute compatible evidence once, organize it through multiple perspectives, and evolve only the resources whose computational dependencies have changed.

## 15. Related repository assets

- [MCPMA-013 — Multi-Pattern and Multi-Curve Structural Organization](../papers/MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md)
- [SPEC-012 — Multi-Pattern Multi-Curve and Event Interference](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md)
- [EX-009 — End-to-End Three-Phase Search Lab](EX-009-End-to-End-Three-Phase-Search-Lab.md)
- [EX-011 — Pattern Impact and Effectiveness Lab](EX-011-Pattern-Impact-and-Effectiveness-Lab.md)
- [EX-013 — Dual Differential Tree Construction Lab](EX-013-Dual-Differential-Tree-Construction-Lab.md)
- Planned illustration: [Fig-014 — Multi-Pattern and Multi-Curve Organization](../figures/Fig-014-Multi-Pattern-and-Multi-Curve-Organization.png)
