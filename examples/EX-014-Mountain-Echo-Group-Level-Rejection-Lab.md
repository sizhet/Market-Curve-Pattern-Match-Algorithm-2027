# EX-014 — Mountain-Echo Group-Level Rejection Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Synthetic executable research example  
**Prerequisites:** EX-007, EX-008, EX-009, EX-013; SPEC-008, SPEC-009, SPEC-013  
**Figure:** [Fig-017 — Mountain-Echo and Group-Level Half-Magnitude Bounds](../figures/Fig-017-Mountain-Echo-and-Group-Level-Half-Magnitude-Bounds.png)

## 1. Objective

Construct a deterministic dual-tree traversal that uses historical frame summaries to exclude entire Cartesian regions before expensive pairwise matching. Demonstrate Calling, Echoing, Grouping, recursive refinement, certified rejection, and coverage accounting. Compare its results against exhaustive reference evaluation on the same finite universe.

This is a laboratory realization of a proposed Mountain-Echo method, not a production implementation or a measured market-speed claim. The central research question is whether organization of historical computation can reduce subsequent computation while preserving qualification semantics.

## 2. Computational contract

Use six-member, equally weighted, manually designated frames with the last member as anchor. All known frames share the same units, relative times, compatible member roles and fixed one-to-one correspondence. Event and temporal scores are one in this deliberately restricted lab; Phase 1 has already admitted the known windows. This isolates the geometric responsibility. Unknown anchor evidence remains unresolved rather than rejected.

For a frame y, define signed H = y[-1] - mean(y), and D_i = y_i - y[-1]. For a pair define h = |H_T-H_O| and e = mean(|D_Ti-D_Oi|). The fixed final score is Q = 2/5 + (3/5) max(0,1-e/2). Qualification is Q >= 17/20. The H tolerance is 2. Both the tolerance and the score certificate must authorize group exclusion in this lab. Equality is retained. Scores are not probabilities.

## 3. Canonical fixture

Use the following local fixture identifiers. These extend the low/high H organization of EX-013; this lab explicitly defines its own W5 and W7 frames rather than assuming identical window IDs across examples.

| ID | Prices | H |
|---|---|---:|
| T1 | 100,110,103,112,106,115 | 22/3 |
| T2 | 100,112,101,112,106,115 | 22/3 |
| T3 | 200,220,206,224,212,230 | 44/3 |
| T4 | 200,224,202,224,212,230 | 44/3 |
| W1 | T1 | 22/3 |
| W2 | T1 + 20 | 22/3 |
| W3 | T2 | 22/3 |
| W4 | T3 | 44/3 |
| W5 | T1 + 40 | 22/3 |
| W6 | 100,110,104,112,107,115 | 7 |
| W7 | T4 | 44/3 |
| W8 | Missing anchor | unknown |

There are 4 x 8 = 32 pair identities. Twenty-eight have complete evidence; four belong to the unresolved frontier. W5 is a separate window even though its geometry is a translation of T1. No identity deduplication is performed on geometry alone.

## 4. Grouping and tree construction

Sort known leaves by (signed H, stable ID), then recursively split the ordered sequence at its midpoint. Each node owns a disjoint union of its children. Its Group CCC contains member IDs, count, lower and upper H bounds, and the contract and tree revision identifiers. The root covers all known leaves. Unknown leaves are recorded in a separate frontier, not silently omitted from the universe.

The target tree has two low-H and two high-H leaves. The occurrence tree has five low-H and two high-H leaves. The midpoint policy is deliberately simple; it need not produce optimal homogeneous groups. A future method may learn split dimensions and group sizes subject to coverage and cost constraints.

## 5. Mathematical exclusion certificate

For intervals A=[a,b] and B=[c,d], define

```
d_min = max(0, a-d, c-b)
d_max = max(abs(a-d), abs(b-c))
```

Every member pair satisfies d_min <= h <= d_max. Since H is the negative mean of anchor-relative coordinates, the triangle inequality gives h <= e. Consequently

```
U_Q = 2/5 + (3/5) max(0, 1-d_min/2)
```

is an upper bound on every final score in the region. If d_min > 2 AND U_Q < 17/20, all pairs in the region may be certified rejected. The strict inequalities preserve boundary cases. A region with overlapping intervals is not thereby qualified; it merely lacks this exclusion proof.

Example: the high target group [44/3,44/3] versus a low occurrence group [7,22/3] has d_min=22/3 and U_Q=2/5. All pairs in that region are safely excluded. The same-H T1/T2 collision cannot be excluded by H alone and requires fine matching.

The proof is conditional on the exact membership, alignment, weights, scales and score formula. Changing to arbitrary DTW, different normalization, or an average of clipped member scores invalidates this certificate unless a new proof is supplied.

## 6. Calling–Echoing–Grouping protocol

A Calling request identifies the target node, occurrence node, immutable tree revisions, resolved contract, and remaining call budget. The Echo returns one of:

| Echo | Meaning | Next responsibility |
|---|---|---|
| EXCLUDE | Valid certificate covers entire region | Record terminal rejection |
| REFINE | Bound insufficient and children available | Partition region and call children |
| LEAF_READY | Both nodes are leaves | Execute fine matching |
| UNRESOLVED | Missing or incompatible evidence | Route evidence request or retain frontier |

Grouping constructs and maintains the nodes before traversal. Echoes may later inform a new grouping method, but must not mutate the active snapshot. For REFINE, split the larger side by member count, breaking ties toward the target side when splittable. Children cover the original Cartesian region exactly once. Priority may change order but not coverage.

## 7. Coverage ledger and stopping

Each terminal pair belongs to exactly one of SAFE_EXCLUDED, EVALUATED_PASS, EVALUATED_REJECT, UNRESOLVED, or UNVISITED_BUDGET. A production heuristic mode would additionally require HEURISTIC_EXCLUDED; it is not implemented here. The ledger accounts for all 32 identities even when budget is exhausted. Complete accounting is not complete qualification: unresolved and unvisited pairs prevent a complete result claim.

A call budget is consumed once per visited region, including leaf regions. When exhausted, record the entire pending region as unvisited, without charging another call. No timeout or failed Echo may be converted into a rejection. The reference code expands terminal regions into pair IDs for audit; production should use compact region certificates and disjointness checks instead.

## 8. Executable reference implementation

Python 3, standard library only. Exact rational arithmetic avoids floating-point boundary errors. Save this block as `ex014.py` and run `python ex014.py`.

```python
from fractions import Fraction as F
from dataclasses import dataclass
from itertools import product

T1 = (100,110,103,112,106,115)
T2 = (100,112,101,112,106,115)
T3 = tuple(2*x for x in T1)
T4 = tuple(2*x for x in T2)
T = dict(T1=T1,T2=T2,T3=T3,T4=T4)
W = dict(W1=T1,W2=tuple(x+20 for x in T1),W3=T2,W4=T3,
         W5=tuple(x+40 for x in T1),W6=(100,110,104,112,107,115),
         W7=T4,W8=None)
THETA, TAU = F(17,20), F(2)

def H(y):
    return F(y[-1])-F(sum(y),len(y))

def score(a,b):
    assert len(a)==len(b)==6
    e = sum(abs((x-a[-1])-(y-b[-1])) for x,y in zip(a,b))/F(6)
    return F(2,5)+F(3,5)*max(F(0),1-e/2)

@dataclass(frozen=True)
class Node:
    ids: tuple
    lo: F
    hi: F
    children: tuple = ()

def build(data):
    ids = sorted((k for k,v in data.items() if v is not None),
                 key=lambda k:(H(data[k]),k))
    def rec(keys):
        if len(keys)==1:
            h=H(data[keys[0]])
            return Node(tuple(keys),h,h)
        m=len(keys)//2
        a,b=rec(keys[:m]),rec(keys[m:])
        return Node(a.ids+b.ids,min(a.lo,b.lo),max(a.hi,b.hi),(a,b))
    return rec(ids) if ids else None

def bound(a,b):
    d=max(F(0),a.lo-b.hi,b.lo-a.hi)
    u=F(2,5)+F(3,5)*max(F(0),1-d/2)
    return d,u

def search(targets,windows,budget=10000):
    ledger, certificates = {}, []
    calls=fine=0
    def mark(a,b,status):
        for key in product(a.ids,b.ids):
            assert key not in ledger
            ledger[key]=status
    for t,w in product(targets,windows):
        if targets[t] is None or windows[w] is None:
            ledger[t,w]='UNRESOLVED'
    def visit(a,b):
        nonlocal calls,fine
        if calls>=budget:
            mark(a,b,'UNVISITED_BUDGET'); return
        calls+=1
        d,u=bound(a,b)
        if d>TAU and u<THETA:
            mark(a,b,'SAFE_EXCLUDED')
            certificates.append((a.ids,b.ids,d,u)); return
        if not a.children and not b.children:
            fine+=1
            q=score(targets[a.ids[0]],windows[b.ids[0]])
            mark(a,b,'EVALUATED_PASS' if q>=THETA else 'EVALUATED_REJECT')
            return
        if a.children and (not b.children or len(a.ids)>=len(b.ids)):
            for child in a.children: visit(child,b)
        else:
            for child in b.children: visit(a,child)
    a,b=build(targets),build(windows)
    if a and b: visit(a,b)
    assert set(ledger)==set(product(targets,windows))
    return ledger,certificates,calls,fine

from collections import Counter
ledger,certs,calls,fine=search(T,W)
reference={(t,w):score(T[t],W[w]) for t,w in product(T,W) if W[w] is not None}
accepted={k for k,v in ledger.items() if v=='EVALUATED_PASS'}
assert accepted=={k for k,q in reference.items() if q>=THETA}
assert all(reference[k]<THETA for k,v in ledger.items() if v=='SAFE_EXCLUDED')
assert Counter(ledger.values())['UNRESOLVED']==4
assert fine==sum(v.startswith('EVALUATED') for v in ledger.values())
assert len(ledger)==32
assert H(T1)==H(T2)==F(22,3)
assert score(T1,T2)==F(4,5)
assert bound(Node(('a',),F(0),F(0)),Node(('b',),F(2),F(2)))[0]==TAU
for a,b,d,u in certs:
    assert d>TAU and u<THETA
    assert all(reference[t,w]<=u for t,w in product(a,b))
partial,_,limited_calls,_=search(T,W,budget=3)
assert limited_calls==3 and len(partial)==32
assert 'UNVISITED_BUDGET' in partial.values()
zero,_,_,_=search(T,W,budget=0)
assert Counter(zero.values())=={'UNVISITED_BUDGET':28,'UNRESOLVED':4}
assert search(T,{'unknown':None})[0]=={(t,'unknown'):'UNRESOLVED' for t in T}
print('Ledger:',dict(sorted(Counter(ledger.values()).items())))
print('Region calls:',calls,'Fine calls:',fine,'Certificates:',len(certs))
print('Accepted:',sorted(accepted))
print('Budget-3 ledger:',dict(sorted(Counter(partial.values()).items())))
print('All fixture assertions passed.')
```

## 9. Reference results and interpretation

```text
Ledger: {'EVALUATED_PASS': 7, 'EVALUATED_REJECT': 7, 'SAFE_EXCLUDED': 14, 'UNRESOLVED': 4}
Region calls: 33 Fine calls: 14 Certificates: 3
Accepted: [('T1', 'W1'), ('T1', 'W2'), ('T1', 'W5'), ('T1', 'W6'), ('T2', 'W3'), ('T3', 'W4'), ('T4', 'W7')]
Budget-3 ledger: {'UNRESOLVED': 4, 'UNVISITED_BUDGET': 28}
All fixture assertions passed.
```

The exhaustive oracle is an independent traversal of all known pairs using the same scoring contract. It checks both equality of accepted sets and the validity of every exclusion. The oracle is a test expense, not part of the proposed online savings. The unresolved frontier remains visible. The accepted set is complete only relative to the known finite fixture, not the entire market.

## 10. Computational economics

Let K be the number of region calls (including leaf calls), L the number of fine evaluations, N the known pair population, c_g the cost of a region call excluding fine evaluation, and c_f the cost of fine evaluation. Then C_tree=K*c_g+L*c_f+B+M, where B is construction and M is maintenance and ledger overhead. The direct comparison cost is N*c_f under the same contract. Break-even requires (N-L)*c_f > K*c_g+B+M.

For a hypothetical large experiment with N=1,000,000, K=2,000, L=20,000 would be inconsistent because every fine evaluation requires a leaf call in this implementation. Instead use K=40,000, L=20,000, c_g=5, c_f=100: the modeled online cost is 2,200,000 versus 100,000,000, before B and M. This is a 97.8% hypothetical reduction, not a benchmark. The worst case still visits all leaf pairs and adds traversal overhead. Bound quality, output volume, data distribution and tree maintenance determine actual economics.

## 11. Historical reuse and certificate lifecycle

A certificate should store region membership digest, target and occurrence revisions, summary bounds, score contract version, tolerance, threshold, arithmetic policy and proof method. Reuse requires exact dependency compatibility or a new proof that a narrower region inherits the old bound. Appending W9 cannot automatically extend an old certificate to include W9. Rebuild affected summaries and validate affected certificates. Existing leaf scores can survive topology changes if their own dependencies remain unchanged.

For floating-point production implementations use conservative outward rounding for interval endpoints and score upper bounds. If the proof cannot establish a strict exclusion, refine or evaluate. The reference code uses exact arithmetic and a single immutable snapshot; it does not implement persistence or revision transactions.

## 12. FIU interfaces and residual routing

The Mother Search FIU coordinates Group Construction, Region Calling, Echo Evaluation, Leaf Matching and Coverage Publication. The control plane freezes the bound method, score method, threshold, tolerance, split policy and budget. The data plane supplies immutable leaf CCC and summaries. The execution plane schedules calls and records resource use.

Residual classes include loose bounds, H collisions, missing anchor, contract mismatch, excessive refinement and stale certificates. Route missing anchor evidence to frame qualification; route loose bounds to alternative descriptor and grouping proposals; route high traversal cost to split-policy experiments. A split-frame bound may improve discrimination, but must be certified under the same correspondence contract. Compare proposed methods on identical universes with independent validation and record failures as CDE evidence.

## 13. Exercises and expected results

| Exercise | Expected observation |
|---|---|
| E01: compare T1 and T2 | H collision; score 4/5 rejects at 17/20 |
| E02: compare high and low groups | d_min=22/3; upper score 2/5 |
| E03: set tolerance equal to d_min | strict H gate does not exclude |
| E04: overlap intervals | d_min=0; refine rather than qualify |
| E05: budget zero | 28 unvisited, four unresolved |
| E06: budget three | complete accounting, incomplete qualification |
| E07: restore W8 with T1 frame | four new known pair decisions; recompute affected groups |
| E08: append translated W9 | four new pair identities; no automatic certificate expansion |
| E09: change geometric weight | recompute score bound and verify certificates against oracle |
| E10: compare midpoint and H-gap splitting | identical accepted sets under complete traversal; compare calls, fine evaluations, build and maintenance cost |

## 14. Research boundary and relay

The lab establishes a mathematical certificate and executable finite-fixture behavior. It does not establish market effectiveness, general unaligned matching, distributed performance, optimal tree construction, or automatic method learning. Future benchmarks should compare brute force, single-tree traversal, dual-tree traversal and alternative descriptors using the same qualification universe, reporting recall, coverage, build/update cost, memory, latency and certificate validity. A learned traversal priority must not silently become an exclusion rule.

Related assets: [EX-013](EX-013-Dual-Differential-Tree-Construction-Lab.md), [EX-015](EX-015-Incremental-Search-and-Method-Learning-Lab.md), [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md).

> Call at the coarsest qualified granularity, exclude only with sufficient evidence, refine when necessary, and preserve accountability for every computational object.
