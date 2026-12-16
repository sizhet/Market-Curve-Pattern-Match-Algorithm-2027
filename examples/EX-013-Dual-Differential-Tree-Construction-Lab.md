# EX-013 — Dual Differential Tree Construction Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic engineering lab; proposed architecture, executable reference fixture  
**Prerequisites:** EX-006, EX-007, EX-010, SPEC-013

![Dual Differential Trees](../figures/Fig-016-Dual-Differential-Trees-for-Patterns-and-Occurrences.png)

## 1. Objective

Construct independent differential trees over target patterns and candidate occurrences, using compatible historical CCC summaries. Demonstrate how local differences become group-level computational resources without losing individual evidence. Prepare a certified search interface for EX-014 rather than claiming that tree construction alone constitutes Mountain-Echo Search.

The two trees organize different populations. A target is a query definition; an occurrence candidate is a window of observed evidence, not necessarily a qualified match. Neither tree is a substitute for the sparse target–occurrence comparison relation introduced in EX-010.

## 2. Canonical data and contract

Use the six-member, equal-weight, anchor-included frame of EX-006. All prices are synthetic; time coordinates are equally spaced at 60 seconds. The last member is the designated observed anchor. Membership is manually specified independently of the strict P/V token extraction. These are retrospective fixtures, not executable trading signals.

| ID | Prices | Signed H | Role |
|---|---|---:|---|
| T1 | 100,110,103,112,106,115 | 22/3 | Target |
| T2 | 100,112,101,112,106,115 | 22/3 | Target |
| T3 | 200,220,206,224,212,230 | 44/3 | Target |
| T4 | 200,224,202,224,212,230 | 44/3 | Target |
| W1 | 100,110,103,112,106,115 | 22/3 | C1 |
| W2 | 120,130,123,132,126,135 | 22/3 | C1 |
| W3 | 100,112,101,112,106,115 | 22/3 | C2 |
| W4 | 200,220,206,224,212,230 | 44/3 | C2 |
| W5 | 100,110,112,103,106,115 | 22/3 | C3 |
| W6 | 100,110,104,112,107,115 | 7 | C3 |
| W7 | 200,224,202,224,212,230 | 44/3 | C3 |
| W8 | Missing anchor evidence | Unknown | C3 |

W5 is intentionally retained in the occurrence universe despite its incompatible event sequence. A tree must not silently remove a candidate before the responsible gate evaluates it. W8 is unresolved, not zero and not rejected. W7 and W8 extend the EX-010 fixture for this lab; identifiers are local to this dataset revision.

The common contract fixes raw-price units, anchor role, frame cardinality, weighting, perspective and method revision. In real systems, partition by compatible contracts before computing bounds. A common H value does not establish structural equivalence.

## 3. Per-node CCC

For each qualified frame, store anchor price a, sum S, count n and H = a - S/n. Store original observation references, event words, membership, availability time, method version and evidence status alongside these summaries. A leaf retains its stable identity even when its position in the tree changes.

A missing anchor yields unknown H. A contract mismatch is an execution error or a separate partition, not a numerical distance. Historical scores and residuals may be attached by reference, but a score against one target must not be inherited as a score against another target.

## 4. Bottom-up construction method

1. Partition compatible records and route unknown summaries to an explicit unresolved frontier.
2. Sort known leaves by signed H, breaking ties by stable ID.
3. Form contiguous groups of at most two leaves in this teaching fixture.
4. Merge adjacent groups in pairs until a root is obtained; carry an odd group forward unchanged.
5. Compute parent CCC from child CCC, not by rescanning prices.
6. Verify that children are disjoint and cover their parent exactly.

This is a deterministic baseline grouping method, not a learned optimal tree. Equal H values may be split across groups; a future method may use event signatures or split-frame descriptors to improve discrimination.

## 5. Target tree

```text
T-root [22/3,44/3] count=4
├── T-low [22/3,22/3] count=2
│   ├── T1
│   └── T2
└── T-high [44/3,44/3] count=2
    ├── T3
    └── T4
```

The low and high branches differ by 22/3 in signed H. T1 and T2 collide in H; they remain separate leaves. Their local residuals are useful resources for future descriptor learning.

## 6. Occurrence tree

```text
O-root [7,44/3] count=7 (known H only)
├── O-left [7,22/3] count=4
│   ├── [7,22/3] W6,W1
│   └── [22/3,22/3] W2,W3
└── O-right [22/3,44/3] count=3
    ├── [22/3,44/3] W5,W4
    └── W7 [44/3,44/3]
Unresolved frontier: W8
```

The full occurrence population contains eight windows. The finite root interval covers only seven. Never advertise that interval as covering W8. A unified root could instead carry an unknown count and an unbounded interval, but the explicit frontier is simpler here.

## 7. Group-level CCC and invariants

For a nonempty known group G, define H_min = min(H_i), H_max = max(H_i), count = |G| and optional sum_H. Merge children by min, max, count sum and sum_H addition. The group mean is sum_H/count, not an unweighted mean of child means. A mean is a search hint, not an enclosure.

Required invariants: every leaf is covered once; every finite interval encloses all covered values; counts agree; summaries use the same contract; revisions and dependencies are traceable. Empty groups have no finite interval. Unknown records must be counted separately. Floating-point implementations require conservative outward rounding for certificates.

## 8. Dual-tree interaction preview

For target interval [a,b] and occurrence interval [c,d], the minimum possible H distance is

`d_min = max(0, a-d, c-b)`.

With tolerance 2, T-high versus O-left has d_min = 22/3, so all eight pairs in this region exceed the H tolerance. T-low versus O-left overlaps and cannot be excluded by this bound. T-high versus O-right overlaps too; refine it rather than excluding it using a centroid.

For the fixed aligned scoring contract of EX-008, H distance is a lower bound on anchor-delta MAE. With geometry weight 3/5, scale 2 and final threshold 17/20, the score upper bound is `U = 1-w + w*max(0,1-d_min/scale)`. The first region has U=2/5, strictly below the threshold, so it is certified rejectable under that contract. If correspondence, membership or score compatibility is not established, the bound is guidance only. Equality at the final threshold must be retained.

The initial Cartesian population is 4 × 8 = 32 pairs: 28 known-H pairs and four unresolved-H pairs. A complete search must account for all 32, including unresolved and unvisited regions. EX-014 will implement traversal and coverage accounting.

## 9. Incremental update and inheritance

Append W9 with prices [120,130,123,132,126,135], H=22/3. The known occurrence count becomes eight; the unknown frontier remains one. The target tree is unchanged. The full pair population becomes 36, adding four pair tasks. Rebuilding the simple sorted tree may change several group boundaries, so this baseline does not promise logarithmic insertion cost.

Reuse unchanged leaf summaries and compatible pair evidence. Recompute changed group summaries and invalidate certificates tied to changed region membership. A certificate for an unchanged subset can be reused only with an explicit subset proof and unchanged scoring contract. A revised anchor, frame membership or perspective invalidates dependent H summaries; a threshold revision invalidates affected decisions but not raw observations.

Publish new tree revisions atomically. Do not mix group bounds from one revision with children from another. Historical records remain auditable.

## 10. FIU and Control Plane

The Dual Tree Construction Mother FIU calls Target Tree Builder, Occurrence Tree Builder, Summary Validator and Revision Publisher child FIUs. The Control Plane freezes the compatibility key, grouping method, maximum group size, tie-breaking rule and revision identifiers. The data plane holds immutable observations and summaries; the execution plane constructs and validates nodes.

Suggested interfaces:

```text
buildTree(records, resolvedContract, groupingSettings) -> TreeRevision
mergeCCC(children, resolvedContract) -> GroupCCC
validateTree(tree, expectedPopulation) -> CoverageReport
updateTree(previousRevision, delta, resolvedContract) -> TreeRevision
compareRegion(targetNode, occurrenceNode, scoringContract) -> BoundEvidence
```

A future learned grouping method must be evaluated against the deterministic baseline with identical coverage. Grouping changes the search organization, not the meaning of the underlying pairwise score.

## 11. Executable Python reference implementation

Python 3, standard library only. Exact fractions avoid numerical boundary ambiguity. This code constructs trees and tests a region certificate; it does not implement a full market search or automatic VIP extraction.

```python
from fractions import Fraction as F
from dataclasses import dataclass

@dataclass(frozen=True)
class Node:
    ids: tuple
    lo: F
    hi: F
    total: F
    children: tuple = ()
    @property
    def count(self):
        return len(self.ids)


def half(prices):
    if prices is None:
        return None
    assert len(prices) == 6
    return F(prices[-1]) - sum(map(F, prices))/len(prices)


def merge(children):
    children = tuple(children)
    assert children
    ids = tuple(i for c in children for i in c.ids)
    assert len(ids) == len(set(ids))
    return Node(ids, min(c.lo for c in children),
                max(c.hi for c in children),
                sum(c.total for c in children), children)


def build(records):
    known, unknown = [], []
    for ident, prices in records.items():
        h = half(prices)
        if h is None:
            unknown.append(ident)
        else:
            known.append(Node((ident,), h, h, h))
    level = sorted(known, key=lambda n: (n.lo, n.ids))
    while len(level) > 1:
        level = [merge(level[i:i+2]) if len(level[i:i+2]) == 2
                 else level[i] for i in range(0, len(level), 2)]
    return (level[0] if level else None), tuple(sorted(unknown))


def validate(node, records):
    values = [half(records[i]) for i in node.ids]
    assert all(v is not None for v in values)
    assert node.lo == min(values) and node.hi == max(values)
    assert node.total == sum(values)
    if node.children:
        assert tuple(i for c in node.children for i in c.ids) == node.ids
        for c in node.children:
            validate(c, records)
    else:
        assert node.count == 1


def distance(a, b):
    return max(F(0), a.lo-b.hi, b.lo-a.hi)


def upper(d):
    return F(2,5) + F(3,5)*max(F(0), 1-d/2)


def certified(a, b):
    d = distance(a,b)
    return d > 2 and upper(d) < F(17,20)


t1 = [100,110,103,112,106,115]
t2 = [100,112,101,112,106,115]
t3 = [2*x for x in t1]
t4 = [2*x for x in t2]
targets = dict(T1=t1,T2=t2,T3=t3,T4=t4)
windows = dict(W1=t1,W2=[x+20 for x in t1],W3=t2,W4=t3,
               W5=[100,110,112,103,106,115],
               W6=[100,110,104,112,107,115],W7=t4,W8=None)
tr, tu = build(targets)
wr, wu = build(windows)
validate(tr, targets)
validate(wr, windows)
assert tr.count == 4 and not tu
assert wr.count == 7 and wu == ('W8',)
assert set(wr.ids).union(wu) == set(windows)
assert (tr.lo,tr.hi) == (F(22,3),F(44,3))
assert (wr.lo,wr.hi) == (F(7),F(44,3))
low, high = tr.children
left, right = wr.children
assert left.ids == ('W6','W1','W2','W3')
assert distance(high,left) == F(22,3)
assert certified(high,left)
assert not certified(low,left) and not certified(high,right)
# Exhaustive reference check for the certified region.
for i in high.ids:
    for j in left.ids:
        a,b = targets[i],windows[j]
        mae = sum(abs((F(x)-a[-1])-(F(y)-b[-1]))
                  for x,y in zip(a,b))/6
        assert distance(high,left) <= mae
        assert upper(mae) < F(17,20)
assert tr.count*(wr.count+len(wu)) == 32
updated = dict(windows,W9=[x+20 for x in t1])
new, nu = build(updated)
validate(new,updated)
assert new.count == 8 and nu == wu
assert (new.lo,new.hi) == (wr.lo,wr.hi)
assert tr.count*(new.count+len(nu)) == 36
assert build({'unknown':None}) == (None,('unknown',))
print('Target root:',tr.count,tr.lo,tr.hi)
print('Occurrence root:',wr.count,wr.lo,wr.hi,'unknown:',wu)
print('Certified region:',high.ids,left.ids,'pairs:',high.count*left.count)
print('Incremental population: 32 -> 36')
print('All fixture assertions passed.')
```

## 12. Computational economics and validation

Sorting N known leaves costs O(N log N); a binary tree with N leaves has N-1 internal nodes, each with constant-size numerical summary. This reference stores full descendant ID tuples for auditability, which costs O(N log N) space and copying for balanced trees. Production nodes should use child references and counts instead, with explicit membership manifests where necessary. No measured speedup is claimed.

Benchmark construction time, memory, update amplification, bound tightness, excluded pair count, unresolved coverage and downstream calls. Compare flat exhaustive matching, sorted range lookup, and dual-tree traversal. Include adversarial H collisions and broad intervals. Worst-case search remains Cartesian when bounds cannot discriminate. A useful tree must save more work than its construction, maintenance and traversal cost.

## 13. Exercises and expected results

| Exercise | Expected result |
|---|---|
| E01: Translate every price in W1 by 20 | H remains 22/3; identity and evidence revision remain distinct. |
| E02: Double W1 prices | H becomes 44/3; raw-price contract is scale sensitive. |
| E03: Merge unequal groups | Weighted mean uses counts; min/max still enclose every member. |
| E04: Compare T-low with O-left | Distance lower bound is zero; refine or evaluate. |
| E05: Compare T-high with O-left | Eight pairs certified excludable under the stated scoring contract. |
| E06: Remove W8 from the ledger | Coverage becomes incorrect; missing evidence is not absence. |
| E07: Append W9 | Four new pair tasks; known root count becomes eight. |
| E08: Change final threshold to 2/5 | The existing score-bound certificate no longer proves strict rejection. |
| E09: Replace H by split-frame bounds | Potentially tighter bounds; require compatible partition and new validation. |
| E10: Change grouping policy | Rebuild group summaries; preserve compatible leaf evidence and compare search cost. |

## 14. Research boundary and relay

Mathematical results: min/max enclosure, interval distance lower bound, and the conditional score certificate. Executable evidence: synthetic construction and invariant assertions. Proposed methods: dual-tree organization, incremental revision management and FIU integration. Open hypotheses: learned grouping improves search economics, historical CCC reuse pays for maintenance, and multi-perspective bounds improve pruning without reducing recall.

Related documents: [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [MCPMA-015](../papers/MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md), [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md), [EX-014](EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

**Engineering principle:** Organize historical computation into independently growing structures, inherit only qualified evidence, and use group summaries to reduce future computation without losing leaf-level accountability.
