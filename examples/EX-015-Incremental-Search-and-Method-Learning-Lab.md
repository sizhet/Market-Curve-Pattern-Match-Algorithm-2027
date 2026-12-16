# EX-015 — Incremental Search and Method Learning Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Executable synthetic teaching fixture; proposed engineering architecture

## 1. Objective

Extend the three-phase search pipeline into a revision-aware computational system. Distinguish the growth of observations, the growth of organizational structures, and the growth of methods. The central question is not merely how to compute a new answer, but which existing computational resources remain qualified after a change.

Prerequisites: [EX-009](EX-009-End-to-End-Three-Phase-Search-Lab.md), [EX-010](EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md), [EX-013](EX-013-Dual-Differential-Tree-Construction-Lab.md), and [EX-014](EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md). See also [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

![Historical computation reuse and incremental search](../figures/Fig-018-Historical-Computation-Reuse-and-Incremental-Search.png)

## 2. Two interacting growth loops

```text
Observation delta -> dependency localization -> compatible reuse
                  -> new computation -> tree revision -> evidence ledger
                                                |
                                                v
Residual discovery -> method proposal -> controlled execution
                   -> independent validation -> authorized promotion
                                                |
                                                v
                              new computational contract
```

The Mother FIU coordinates preparation, localization, frame qualification, fine matching, organization and validation Child FIUs. The Control Plane freezes each task's settings. The evidence plane stores immutable observations and derived evidence; the execution plane schedules work and reports coverage. Method proposals never silently change an executing task.

## 3. Canonical local fixture

Use six-member, manually designated frames, including the last member as anchor. All frames have identical relative times. This is a local fixture derived from earlier examples, not a continuation of EX-014's exact window identifiers. Strict interior peak/valley extraction is used only for symbolic localization; frame membership is independent.

| ID | Prices | H |
|---|---|---:|
| T1 | 100,110,103,112,106,115 | 22/3 |
| T2 | 100,112,101,112,106,115 | 22/3 |
| W1 | 100,110,103,112,106,115 | 22/3 |
| W2 | 120,130,123,132,126,135 | 22/3 |
| W3 | 100,112,101,112,106,115 | 22/3 |
| W4 | 200,220,206,224,212,230 | 44/3 |
| W5 (append) | 100,110,104,112,107,115 | 7 |

The initial population contains eight pairs. Appending W5 creates two new pair tasks. All six-member frames are assumed independently available and qualified at decision time. No actual market prediction is inferred.

## 4. Frozen computational contract

Let D_i = y_i - y_anchor, H = -mean(D_i), h = abs(H_T-H_W), and e = mean(abs(D_Ti-D_Wi)). With compatible equal-weight aligned frames, h <= e by the triangle inequality.

The event and temporal branches each score one in this fixture. The geometric score is max(0,1-e/2). The root score is Q = 1-w + w*max(0,1-e/2), where w=3/5 and the remaining weight is divided equally between event and time. The threshold is 17/20 and H tolerance is 2. A candidate is safely excluded only when h > tolerance AND U=1-w+w*max(0,1-h/2) < threshold. Equality is retained. This certificate is specific to the frozen downstream contract.

An incompatible sequence is rejected at phase 1. Missing evidence is unresolved, not a zero score. The fixture does not implement general unaligned correspondence or dynamic filler search.

## 5. Dependency-aware reuse

| Change | Reusable evidence | Recompute or requalify |
|---|---|---|
| Independent window append | Existing immutable leaf and pair records | New leaf, new pairs, affected group summaries |
| Historical price correction | Unaffected observations and pairs | Corrected leaf and dependent pairs, bounds, certificates |
| VIP extraction settings | Raw observations | Event words, index, localization and dependent frames |
| Filler policy | Original event CCC | Effective words, candidates and dependent hypotheses |
| Frame membership | Raw observations | Frame CCC, H, correspondence, pair residuals |
| H tolerance | Frame CCC, H, compatible pair residuals | Filter decisions and certificates |
| Root weights | Pair residuals and compatible branch scores | Root score, certificates and qualification |
| Final threshold | Existing scores | Qualification and exclusion certificates |
| Outcome horizon | Morphological evidence | Outcome CCC and effectiveness statistics |

Reuse categories: EXACT (same dependencies), CONDITIONAL (explicit compatibility proof), GUIDANCE (historical evidence for proposals only), INVALID (must not be used for a current decision). A cache hit is not itself a proof of compatibility.

Production keys should include object IDs and content revisions, data availability, perspective, extraction and frame methods, correspondence contract, scoring method and resolved settings digest. The teaching implementation uses immutable price tuples as a limited content key and explicit contract arguments. It does not implement a persistent cache or distributed transaction manager.

## 6. Incremental experiment A: append

Initial T1 passes W1 and W2; T2 passes W3. W4 is safely excluded for both targets. The other three pairs are evaluated rejects. After appending W5, T1 passes with Q=9/10; T2 rejects with Q=7/10.

| State | Population | Pass | Fine reject | Safe exclude |
|---|---:|---:|---:|---:|
| Initial | 8 | 3 | 3 | 2 |
| Append | 10 | 4 | 4 | 2 |

Eight historical pair records are reused and two new pair tasks are evaluated. This is valid only because W5 is a separate immutable window. In streaming curves, appending a bar can confirm or revise an endpoint VIP, extend overlapping windows or change an anchor hypothesis. Such affected windows must be invalidated, not blindly reused.

## 7. Incremental experiment B: correction and tree revision

Correct W3 to the prices of W1. Keep its identity but create a new observation revision. Only the two pairs involving W3 need new decisions; the other eight remain valid under the unchanged contract. T1/W3 now passes and T2/W3 rejects. Preserve the superseded record for audit.

Group summaries must enclose every current member. Rebuild or update affected nodes and publish a new tree revision atomically with the associated membership. For example, a group containing only W4 has H interval [44/3,44/3]; against T1 it is safely excluded. Adding W5 expands the interval to [7,44/3], making the old certificate invalid for the expanded region. The old W4-only certificate remains valid for its original immutable region. A new region certificate requires a new proof.

An unknown anchor belongs to an unresolved frontier. An unenumerated frontier must also be recorded; neither may disappear from coverage accounting. Store disjoint terminal regions or pair identities so that excluded, evaluated, unresolved and unvisited populations reconcile without double counting.

## 8. Incremental experiment C: method revision

Change the geometry weight from 3/5 to 2/5 while retaining the threshold 17/20. The collision pair T1/W3 (original W3) changes from Q=4/5 to Q=13/15. Its pairwise error remains 2/3. This is a change of method, not a change of observation. The revised method may admit previously rejected structures; it has not thereby become more accurate.

All root qualifications and certificates must be revalidated under the new contract. Previously computed pairwise residuals may be reused. Previously excluded pairs may lack fine evidence and must be reopened if the new certificate fails. For example, lowering the threshold to 2/5 invalidates the strict exclusion certificate for W4 under the original weights; the full score equals the new threshold and passes. The engine must not treat a missing historical fine score as zero.

## 9. Residual-driven method proposal

A Half-Magnitude collision occurs when signed residuals cancel. T1 versus original W3 has residual vector [0,2,-2,0,0,0], h=0, e=2/3. The scalar H filter cannot separate it.

Propose a split-frame descriptor using the fixed partition {0,1} and {2,3,4,5}. For each block B, compute the mean anchor-relative delta. Let L_split be the sum of absolute block-mean differences weighted by block size / n. By the triangle inequality, h <= L_split <= e. For the collision, L_split=2/3. Thus the score upper bound is 4/5, below 17/20.

The alternative method uses a separately declared descriptor gate L_split > 1/2 and the certified score bound. It does not pretend that the original H tolerance of 2 has been satisfied. The original H gate can remain as a first cheap filter. Both partitions and thresholds are frozen before test execution. This proposal is a mathematical extension of EX-007, not evidence of empirical novelty.

## 10. Controlled execution and validation

Compare baseline H filtering with H followed by split-frame filtering. Development uses W1–W5 and both targets. Hold the final score contract fixed so the comparison measures filtering rather than changing the meaning of a match.

Use a distinct synthetic test fixture: translated collision [130,142,131,142,136,145], near match [100,110,104,112,107,115], and identical shape translated by 50. The translated collision tests invariance, not statistical independence; these are deliberately constructed test cases. Include an equality boundary with five members shifted by 0.6 and unchanged anchor: e=1/2 and Q=17/20. It must survive both certified gates.

Record false exclusions against exhaustive fine matching, retained matches, descriptor calls and fine calls. A synthetic gate pass is not independent empirical market validation. Real promotion requires chronological held-out data, point-in-time evidence, compatible search coverage, measured end-to-end cost and an authorized promotion decision. Failed proposals remain evidence for future CDE experiments.

## 11. Computational economics

For P old pairs and d new pairs, a full replay costs (P+d)c; incremental evaluation costs dc+R under exact reuse, where R includes dependency checking and maintenance. With P=8, d=2, c=100 and R=50, the hypothetical costs are 1000 versus 250 units, a 75% reduction. This is not a runtime measurement.

For an added descriptor costing c_s on K surviving pairs and avoiding J fine calls costing c_f, the marginal benefit is J*c_f-K*c_s minus construction, storage and maintenance overhead. In the development fixture the baseline performs eight fine calls and the alternative performs four. At c_s=3 and c_f=50, the illustrative gross marginal saving is 176 units before other overhead. Measure actual latency, memory, update cost and certificate verification in future benchmarks.

## 12. Executable Python reference implementation

Python 3 standard library only. Exact rational arithmetic avoids threshold-rounding ambiguity. The implementation simulates immutable pair decisions and descriptor certificates, not production FIU scheduling.

```python
from fractions import Fraction as F
from collections import Counter

T = (100,110,103,112,106,115)
B = (100,112,101,112,106,115)
targets = {'T1':T,'T2':B}
windows = {'W1':T,'W2':tuple(x+20 for x in T),
           'W3':B,'W4':tuple(x*2 for x in T)}
W5 = (100,110,104,112,107,115)

def words(y):
    return tuple('P' if a<b>c else 'V' if a>b<c else '-'
                 for a,b,c in zip(y,y[1:],y[2:]) if a<b>c or a>b<c)

def delta(y):
    return tuple(F(x)-F(y[-1]) for x in y)

def mean(xs):
    return sum(xs,F(0))/len(xs)

def hval(y):
    return -mean(delta(y))

def residual(t,o):
    return tuple(b-a for a,b in zip(delta(t),delta(o)))

def split_bound(r):
    return (abs(sum(r[:2]))+abs(sum(r[2:])))/len(r)

def score(e,w):
    return 1-w+w*max(F(0),1-e/2)

def decide(t,o,w=F(3,5),theta=F(17,20),tau=F(2),split=False):
    if any(x is None for x in (*t,*o)):
        return ('UNRESOLVED',None)
    if len(t)!=6 or len(o)!=6:
        raise ValueError('incompatible frame')
    if words(t)!=words(o):
        return ('REJECT_P1',None)
    h=abs(hval(t)-hval(o))
    if h>tau and score(h,w)<theta:
        return ('SAFE_EXCLUDED',None)
    r=residual(t,o)
    if split:
        s=split_bound(r)
        if s>F(1,2) and score(s,w)<theta:
            return ('SAFE_EXCLUDED',None)
    q=score(mean(tuple(map(abs,r))),w)
    return ('PASS' if q>=theta else 'REJECT_P3',q)

def update(ts,ws,old):
    result={}; reused=0
    for ti,t in ts.items():
        for oi,o in ws.items():
            key=(ti,oi,t,o) # fixed baseline contract only
            if key in old:
                result[key]=old[key]; reused+=1
            else:
                result[key]=decide(t,o)
    return result,reused

def counts(ledger):
    return Counter(v[0] for v in ledger.values())

initial,_=update(targets,windows,{})
assert counts(initial)=={'PASS':3,'REJECT_P3':3,'SAFE_EXCLUDED':2}
expanded={**windows,'W5':W5}
inc,reused=update(targets,expanded,initial)
assert reused==8 and len(inc)==10
assert counts(inc)=={'PASS':4,'REJECT_P3':4,'SAFE_EXCLUDED':2}
corrected={**expanded,'W3':T}
rev,reused=update(targets,corrected,inc)
assert reused==8 and len(rev)==10
assert decide(T,corrected['W3'])[0]=='PASS'
assert decide(B,corrected['W3'])[0]=='REJECT_P3'
assert decide(T,B)[1]==F(4,5)
assert decide(T,B,w=F(2,5))[1]==F(13,15)
assert decide(T,windows['W4'],theta=F(2,5))==('PASS',F(2,5))
assert decide(T,(100,110,103,112,106,None))[0]=='UNRESOLVED'
assert split_bound(residual(T,B))==F(2,3)
assert decide(T,B,split=True)[0]=='SAFE_EXCLUDED'

def compare(ws):
    stats=Counter()
    for t in targets.values():
        for o in ws.values():
            if words(t)!=words(o): continue
            r=residual(t,o); e=mean(tuple(map(abs,r)))
            assert abs(hval(t)-hval(o))<=split_bound(r)<=e
            reference=score(e,F(3,5))>=F(17,20)
            for name,split in [('base',False),('new',True)]:
                status,_=decide(t,o,split=split)
                assert (status=='PASS')==reference
                stats[name+'_fine']+=status in ('PASS','REJECT_P3')
                stats[name+'_pass']+=status=='PASS'
    return stats

dev=compare(expanded)
assert dev['base_fine']==8 and dev['new_fine']==4
assert dev['base_pass']==dev['new_pass']==4
boundary=tuple(F(x)+F(3,5) for x in T[:-1])+(F(T[-1]),)
assert decide(T,boundary,split=True)==('PASS',F(17,20))
test=compare({'X':tuple(x+30 for x in B),'Y':W5,
              'Z':tuple(x+50 for x in T),'boundary':boundary})
print('Initial:',dict(counts(initial)))
print('Append:',dict(counts(inc)))
print('Correction reused:',reused)
print('Development:',dict(dev))
print('Synthetic test:',dict(test))
print('All fixture assertions passed.')
```

## 13. Method lifecycle and operational safeguards

PROPOSED -> DEVELOPMENT_QUALIFIED -> INDEPENDENTLY_VALIDATED -> ACTIVE -> RETIRED or REVISED. The example only supports a synthetic development qualification, not the empirical validation transition. Each revision records its parent, hypothesis, training and validation partitions, settings, evidence, counterexamples, cost and approval status. Keep rollback references. Publish new tree and method snapshots atomically; a task in progress continues under its original snapshot or is explicitly restarted. Failed or budget-limited work remains unresolved or unvisited, never a silent rejection.

The proposed learning objects include descriptor selection, filter ordering, tree partitioning, refinement priority, dependency invalidation and resource promotion. A method that improves one fixture may worsen another. Maintain separate objectives for recall, cost, memory, update latency and market effectiveness rather than optimizing a single pooled score.

## 14. Exercises and expected results

| Exercise | Expected result |
|---|---|
| E01 Append a target | One new task per current window; compatible old records retained |
| E02 Append a bar to an open window | Recheck endpoint recognition and overlapping windows |
| E03 Correct W3 | Two affected pairs; eight reused |
| E04 Lower threshold to 2/5 | Reopen W4; equality passes |
| E05 Change geometry weight | Collision score becomes 13/15; no proof of improved accuracy |
| E06 Remove anchor evidence | UNRESOLVED, not rejection |
| E07 Expand W4 group with W5 | Old region certificate cannot cover the expanded group |
| E08 Split-frame collision | Bound 2/3; safe exclusion under declared split gate |
| E09 Change partition | Recompute descriptor and validate its certificate |
| E10 Compare maintenance overhead | Reuse advantageous only when saved computation exceeds overhead |

## 15. Research boundary and relay

The fixture demonstrates deterministic incremental accounting and a certified alternative descriptor. It does not demonstrate autonomous method discovery, production caching, distributed Mountain-Echo scheduling, empirical market effectiveness or measured speedup. The split descriptor is manually proposed; future learning should generate alternatives under bounded complexity and test them on independent evidence. A production implementation should benchmark against full replay and preserve identical qualification and coverage contracts.

Next: [EX-016 — Historical Market Replay and Out-of-Sample Lab](EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Engineering principle:** Preserve compatible historical intelligence, localize the computational consequences of change, and evolve methods through controlled proposals and independent qualification rather than silently rewriting past evidence.
