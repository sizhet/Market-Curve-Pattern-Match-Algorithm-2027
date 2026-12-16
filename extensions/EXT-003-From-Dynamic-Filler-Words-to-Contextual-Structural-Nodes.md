# EXT-003 — From Dynamic Filler Words to Contextual Structural Nodes

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Research extension; proposed architecture and executable synthetic fixture  
**Related figure:** [Fig-007 — Control Plane and Dynamic Filler Qualification](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png)

## Abstract

A market event sequence can contain weak peaks and valleys that obstruct efficient symbolic localization without materially contributing to the intended pattern. MCPMA-2027 separates their qualification from the stable sequence merge engine through a Control-Plane-driven `isFiller` plugin. This extension generalizes that separation to contextual structural nodes: members of sequences, calling paths, trajectory channels, graphs and generic containers may receive task-specific computational qualifications without losing their original identities or evidence. The proposed architecture separates immutable evidence, qualification methods, effective structural views and execution engines. It further makes qualification policies learnable through residual-driven proposals, controlled experiments and independent validation. Skipping is not deletion, low importance is not proof of irrelevance, and a legal projection in one computational phase need not be legal in another. The extension specifies safety boundaries, evidence contracts, a synthetic reference implementation and a research roadmap rather than claiming a validated general-purpose structural simplification algorithm.

## 1. From lexical stop words to contextual qualification

Conventional stop-word filtering provides an intuitive starting point: some tokens are less useful for a particular retrieval task. A fixed stop list, however, cannot express all the roles a token plays in different contexts. A negation, for example, may be frequent but indispensable to meaning. Similarly, a small market peak may be noise for coarse localization but decisive for a fine-grained trading hypothesis.

The original MCPMA proposal uses `isFiller(w)` to isolate this decision from sequence merging. Rather than inventing a new merge engine for every extraction threshold or pattern family, a stable engine consumes a qualified view of the same evidence. This is an engineering separation, not a claim that every context-sensitive filtering technique is novel.

A **Contextual Stop Node (CSN)** is a structural member qualified as skippable for a specified operation, purpose, perspective, scope and method revision. CSN is a role in an effective view, not an intrinsic node type. A node may be skippable for localization, mandatory for execution and informative for outcome analysis at the same time.

## 2. Canonical market example

Use the manually labeled event fixture from EX-004 and EX-005. It is not a claim about the output of an automatic VIP extractor.

| ID | Original type | Price | Quality | Effective type under policy B |
|---|---|---:|---:|---|
| 0 | P | 110 | 7 | P |
| 1 | V | 103 | 7 | V |
| 2 | P | 104 | 0.5 | F |
| 3 | V | 103.5 | 0.5 | F |
| 4 | P | 112 | 6 | P |
| 5 | V | 106 | 6 | V |
| 6 | P | 115 | 9 | P (protected anchor hypothesis) |

Target: `P V P V P`. Original candidate: `P V P V P V P`. With a strict quality threshold of 1, nodes 2 and 3 are downgraded in the localization view. The effective sequence becomes `P V P V P`, retaining IDs 0, 1, 4, 5, 6.

Original adjacent price deltas are `[undefined, -7, 1, -0.5, 8.5, -6, 9]`. The effective deltas are `[undefined, -7, 9, -6, 9]`. In particular, the bridge from ID 1 to ID 4 has net delta 9 but total absolute path variation 10. Both quantities must remain distinguishable. A projection must not erase the intermediate path or pretend that its net displacement describes all its behavior.

Policy A, with strict threshold 0.5, retains the two weak members. Policy B, with threshold 1, skips them subject to a maximum consecutive skip count of two and a connecting-path budget of 10. A stricter budget of 9 disallows that bridge. These are deliberately chosen teaching settings, not empirically optimized market thresholds.

## 3. General qualification contract

A Boolean plugin is convenient only after qualification has resolved. The general interface should retain uncertainty:

```text
qualifyNode(node, context, resolvedControlPlane) -> QualificationRecord
isSkippable(node, context, resolvedControlPlane) -> bool  # resolved adapter only
```

The record contains:

- Node identity, original type, source revision and evidence references.
- Task identity, operation, perspective, target family and structural scope.
- Policy version, resolved settings digest and evidence availability cutoff.
- Decision: RETAIN, SKIP or UNRESOLVED; reason codes and supporting evidence.
- Protected roles, dependency checks, local cost and proposed projection.
- Qualification validity interval and downstream invalidation dependencies.

RETAIN means the current operation must preserve the node. SKIP means the policy proposes or authorizes omission from a particular effective view, subject to group-level constraints. UNRESOLVED means the evidence is insufficient. The Boolean adapter must not silently map unknown to true. A conservative execution may retain unknown nodes while explicitly recording unresolved qualification and incomplete coverage.

Node-level decisions are insufficient by themselves: two individually skippable nodes may jointly violate a path, connectivity, coverage or accumulated-loss constraint. A separate projection validator must qualify the complete skipped set.

## 4. Stable engine and evolving control plane

```text
Immutable source structure and CCC
            |
Resolved Control Plane --> Qualification Plugin
            |                     |
            +------> Qualified Effective View
                              |
                     Stable Computing Engine
                              |
                     Result + Coverage + Residuals
                              |
                     Method Proposal / Validation
                              |
                     New version of Control Plane
```

The engine owns traversal, merge mechanics, resource accounting and deterministic execution. The plugin owns contextual qualification. The Control Plane owns policy selection, protected roles, thresholds, budgets and method versions. The projection validator owns structural admissibility. The validation FIU owns independent evaluation and promotion evidence.

A stable interface does not imply a universally stable algorithm. Sequence merge, graph traversal and workflow execution require different engines. The reusable abstraction is the qualification interface and responsibility separation, not an assumption that all structures share sequence semantics.

Freeze the resolved contract before a run. A policy update creates a new revision rather than mutating an ongoing execution. Hard safety and dependency constraints cannot be overridden by a learned importance score.

## 5. Structural projection and preservation

Let S be the original structure, K the retained member set, and P(S,K) a proposed effective projection. Let Q be the operation-specific qualification predicate. A valid projection must satisfy Q(S,P(S,K),context). This notation does not assert that Q is cheap or always decidable.

For a sequence with original adjacent deltas d_i = y_i - y_(i-1), the bridge between retained indices i and j has:

    net(i,j) = sum(d_k, k=i+1..j) = y_j - y_i
    variation(i,j) = sum(abs(d_k), k=i+1..j)
    abs(net(i,j)) <= variation(i,j)

The equality for net displacement is exact; preservation of downstream matching decisions is a separate claim requiring proof or measurement. Prefix sums of signed deltas and absolute deltas can support constant-time bridge summaries after linear preparation, for contiguous observed segments. They cannot justify bridging missing observations or hard boundaries.

Projection records should preserve skipped identities, original ordering, edge or bridge provenance, cumulative variation, elapsed time, uncertainty and the contract under which the projection was produced. Reversibility means the original evidence remains accessible; it does not mean a compressed summary alone can reconstruct it.

## 6. Generalization across structural families

| Structure | Candidate contextual stop node | Required preservation constraint |
|---|---|---|
| Text | Low-information token | Negation, scope, named entities and task semantics |
| Market curve | Weak peak or valley | Anchor roles, segment boundaries, path and coverage budgets |
| General time series | Redundant observed event | Sampling gaps, uncertainty and temporal constraints |
| Calling path / FIU | Optional diagnostic or presentation step | Dependencies, side effects, authorization and required verification |
| Trajectory channel | Low-information waypoint | Feasibility, collision constraints, time and geometry |
| Graph | Redundant intermediate node | Typed reachability, direction, edge semantics and protected cut vertices |
| Generic container | Low-weight member | Schema, mandatory fields, cardinality and aggregation semantics |

For a calling path, skipping an observational log step in a retrieval representation does not authorize omitting a required execution audit. A read-only projection and an executable workflow rewrite are different operations. For a graph, contracting a degree-two node is not automatically valid: typed edges, weights, direction and path constraints may make the contraction semantically incorrect. For a trajectory, a straight bridge between two retained waypoints may cross an obstacle even if the original trajectory did not. The correct response is to preserve the original path or qualify a replacement independently.

## 7. Multi-phase responsibility and upstream routing

Phase 1 may use an aggressive but measured effective sequence to improve localization. Phase 2 independently selects frame membership and qualifies its anchor. Phase 3 may revisit skipped members for correspondence and fine scoring. Outcome analysis may use the full original evidence, including members omitted from all earlier search views.

No phase inherits a skip decision merely because another phase accepted it. Reuse requires compatible purpose, evidence and preservation constraints. A Phase 3 residual may trigger a local upstream call to restore a skipped member, change perspective, or revise a qualification policy. EXT-002 provides the complementary missing-evidence routing model.

An overly strict Phase 1 policy may lose a valid candidate before downstream correction is possible. Shadow search, bounded alternative views and exhaustive small-fixture references are therefore necessary to measure missed candidates. A downstream residual alone cannot reveal all upstream false negatives.

## 8. Complexity and computational economics

For a fixed candidate start, deterministic prequalification followed by a no-backtracking merge can take O(m+n) time for target length m and candidate span n, assuming constant-time node qualification and incremental budget checks. This does not establish linear complexity for searching every possible start, generating multiple views, or general unaligned matching. A bounded edit-distance method or other alignment method may still be needed.

For N attempts, let B be qualification/view construction cost, c0 the baseline per-attempt cost, c1 the projected per-attempt cost, and R restoration, validation and maintenance overhead. The proposed method has a cost advantage only when:

    N(c0 - c1) > B + R

For example, N=10,000, c0=20, c1=8, B=15,000 and R=5,000 give baseline cost 200,000 and projected cost 100,000, a hypothetical 50% saving. These are illustrative cost units, not measured runtime. Compare methods at equivalent required recall, qualification and coverage; otherwise a cheaper method may simply be doing less of the required work.

## 9. Learning contextual qualification

A qualification policy is itself a method asset. Start with explicit rules, then learn candidate thresholds, feature combinations, target-specific settings, protected roles and escalation policies from residuals.

Useful residual categories include false skip (important member omitted), false retain (unnecessary work), candidate expansion (too many weak matches), missed localization, bridge budget violation, downstream restoration and semantic constraint violation. Record both successful and unsuccessful proposals. A learned score may rank optional members, but must not bypass mandatory constraints.

The method learning loop follows proposal, execution and validation responsibilities. Use a frozen reference task and compare policies on identical candidate universes. Select policies on development data, qualify on validation data, and evaluate a frozen revision on independent test data. For market tasks, all features and policy selection must respect point-in-time availability. A policy learned from future outcome labels cannot be retrospectively treated as historically available.

Promote only after predefined recall, safety, coverage and cost criteria are met. Preserve the previous policy and support rollback. A policy may be development-qualified without being independently validated or active.

## 10. Differential organization and conditional inheritance

Historical qualification records can be organized by node type, perspective, target family, local noise, role and residual type. A parent policy may be inherited by a child context when its preconditions hold. Conflicting evidence should generate a conditional branch proposal rather than overwrite the parent policy.

This is a proposed application of NCII-style conditional inheritance and DGML-IFL-style counterexample-driven method growth. A Mountain-Echo search may eventually call group summaries to identify reusable policies, but group-level skipping requires a certificate that every affected member and joint constraint is covered. Average importance is not such a certificate.

The long-term objective is not maximal skipping. It is a growing ability to allocate computational attention at the appropriate granularity while preserving qualification accountability.

## 11. Executable synthetic reference fixture

The following Python 3 example uses exact rational arithmetic. It implements only a sequence projection, not a graph or workflow optimizer. Unknown quality is conservatively retained and marked unresolved; a protected node is retained even when its quality is unknown. A rejected projection is not silently used by the engine.

```python
from fractions import Fraction as F

prices = list(map(F, ['110','103','104','103.5','112','106','115']))
types = list('PVPVPVP')
quality = list(map(F, ['7','7','0.5','0.5','6','6','9']))

def qualify(q, protected, threshold):
    if protected:
        return 'RETAIN'
    if q is None:
        return 'UNRESOLVED'
    return 'SKIP' if q < threshold else 'RETAIN'

def project(qs, threshold, max_run=2, path_budget=F(10)):
    decisions = [qualify(q, i in (0, 6), threshold)
                 for i, q in enumerate(qs)]
    kept = [i for i, d in enumerate(decisions) if d != 'SKIP']
    bridges = []
    for i, j in zip(kept, kept[1:]):
        net = prices[j] - prices[i]
        variation = sum(abs(prices[k]-prices[k-1])
                        for k in range(i+1, j+1))
        assert abs(net) <= variation
        if j-i-1 > max_run or (j-i > 1 and variation > path_budget):
            return 'INVALID_PROJECTION', kept, bridges
        bridges.append((i, j, net, variation))
    status = 'UNRESOLVED' if 'UNRESOLVED' in decisions else 'QUALIFIED'
    return status, kept, bridges

status, kept, bridges = project(quality, F(1))
assert status == 'QUALIFIED'
assert kept == [0,1,4,5,6]
assert ''.join(types[i] for i in kept) == 'PVPVP'
assert [b[2] for b in bridges] == [-7,9,-6,9]
assert bridges[1] == (1,4,F(9),F(10))
assert project(quality, F('0.5'))[1] == list(range(7))
assert project(quality, F(1), max_run=1)[0] == 'INVALID_PROJECTION'
assert project(quality, F(1), path_budget=F(9))[0] == 'INVALID_PROJECTION'
unknown = quality.copy(); unknown[2] = None
assert project(unknown, F(1))[0] == 'UNRESOLVED'
assert 2 in project(unknown, F(1))[1]
assert qualify(None, True, F(1)) == 'RETAIN'
assert qualify(F(0), True, F(1)) == 'RETAIN'
assert prices[2] == 104 and types[2] == 'P'
print('All fixture assertions passed.')
```

This fixture assumes a single complete segment, fixed ordering and protected endpoints. Production qualification must additionally check timestamps, hard boundaries, source revisions, event types, role dependencies and total skip budgets. It demonstrates deterministic projection and budget checks, not an exhaustive search engine or empirical performance result.

## 12. Testable hypotheses and evaluation design

| ID | Hypothesis | Suggested test and falsification condition |
|---|---|---|
| H1 | Contextual qualification improves localization efficiency over a static filler list | Compare equal-recall search cost on held-out curves; reject if recall falls below the predefined floor or cost fails to improve. |
| H2 | Stable engine interfaces reduce adaptation effort | Implement multiple policies with and without engine changes; measure changed modules, defects and integration time. |
| H3 | Joint projection constraints reduce invalid skips | Inject dependency and path violations; compare node-only and joint validation, including validation overhead. |
| H4 | Phase-specific qualification improves responsibility allocation | Compare shared versus independent phase policies using candidate recall, false rejection, restoration cost and final accuracy. |
| H5 | Residual-driven policy learning improves over fixed thresholds | Freeze learned and fixed policies; evaluate on new time periods or independent structural tasks. |
| H6 | Conditional inheritance transfers useful qualification methods | Compare inherited policies against local training and no-transfer baselines; measure negative transfer and adaptation cost. |

Use synthetic perturbations with known correspondences, exhaustive small-instance references, real chronological market data and domain-specific semantic tests. Report unresolved and unvisited objects separately. Include no-skipping, fixed stop-list, contextual rule, learned rule and appropriate alignment baselines. Do not compare a reduced search universe against a full one without disclosing the difference.

## 13. MVP and relay roadmap

- G0: Fixed filler rule and immutable source evidence.
- G1: Versioned contextual qualification with protected roles and reversible views.
- G2: Joint projection validation, dependency tracking and phase-specific reuse.
- G3: Residual-driven alternative policy proposals and shadow experiments.
- G4: Independently qualified conditional policy inheritance across contexts.
- G5: Domain-specific structural adapters and controlled organizational learning.

G0–G1 are illustrated by the fixture. G2 is only partially illustrated by its bridge constraints. G3–G5 remain research objectives. Open questions include how to define semantic preservation for heterogeneous graphs, how to bound multi-view proliferation, how to calibrate weak evidence, and how to measure the value of restoring a skipped member. These questions are suitable for future relay pieces rather than premature general-purpose implementation claims.

## 14. Research connections and conclusion

The immediate engineering connections are [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md), [EXT-001](EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md) and [EXT-002](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md). The broader research connections include LMSI (language-mediated computation), GSTFI (learnable interfaces), FIU (responsibility organization), NCII (conditional inheritance), MET and DGML-IFL (method learning). These are conceptual connections, not claims of demonstrated cross-domain transfer.

The mathematical identities in Section 5 and the synthetic assertions in Section 11 are distinct from the proposed architecture and empirical hypotheses. Related-work and novelty assessment remain part of the project's research baseline work.

> Preserve the original structure, qualify contextual importance independently of the stable engine, validate the resulting projection, and learn when omission is useful without confusing omission with absence.

The transition from dynamic filler words to contextual structural nodes opens a research path from fixed member processing to task-dependent computational qualification, and ultimately to learning the allocation of structural attention itself.
