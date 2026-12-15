# MCPMA-016 — Mountain-Echo Search and Group-Level Filtering

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed research architecture and mathematical specification; empirical validation pending.

## Abstract

This paper develops a Mountain-Echo search architecture over the dual differential trees introduced in MCPMA-015. Instead of independently comparing every target pattern with every candidate market-curve occurrence, the architecture calls groups of structural objects, receives compact evidence-bearing echoes, and progressively localizes the remaining search space. Conservative group-level Half-Magnitude bounds provide a concrete mathematical mechanism for eliminating entire Cartesian products of candidates. Representatives and historical weak evidence may guide scheduling, but cannot substitute for certified exclusion. The proposed architecture integrates the three-phase matching pipeline, versioned evidence reuse, distributed execution, and counterexample-driven method learning. Its mathematical guarantees are conditional on complete candidate coverage, compatible measurement contracts, sound bounds, and exhaustive processing of unresolved branches. Its practical computational advantage remains a testable hypothesis.

![Mountain-Echo and group-level Half-Magnitude bounds](../figures/Fig-017-Mountain-Echo-and-Group-Level-Half-Magnitude-Bounds.png)

## 1. From faster comparisons to fewer comparisons

MCPMA-010 decomposes matching into event-sequence localization, anchor-based geometric filtering, and structural fine matching. MCPMA-013 organizes many-to-many results, and MCPMA-015 introduces independent differential trees for target patterns and occurrence candidates. The next question is how to use these structures to avoid unnecessary work.

Mountain-Echo Search is proposed as a computational organization method rather than a new universal distance metric. A caller submits a qualification question to a group; the group returns an echo describing what can be established at its current granularity. The caller can exclude, refine, or schedule the group accordingly. Historical comparisons help improve grouping and future calls.

The occurrence tree must include all eligible candidates produced by the declared localization policy, not merely previously successful matches. New or unindexed candidates require an explicit frontier or fallback scan. Otherwise, even a mathematically sound group filter cannot guarantee complete search coverage.

## 2. Calling, Echoing, and Grouping

The proposed primitives have distinct responsibilities:

| Primitive | Responsibility | Output |
|---|---|---|
| Calling | Specify a search question, scope, metric and budget | Versioned query contract |
| Echoing | Compute or retrieve evidence at the receiving node | Bound, coverage, status, provenance |
| Grouping | Organize members and accumulate shared and differential descriptors | Versioned group and summaries |
| Refinement | Select a finer granularity when evidence is insufficient | Child-pair tasks |
| Qualification | Apply the declared individual matching contract | Occurrence result and residuals |

Grouping is both a prerequisite for search and a possible outcome of accumulated search evidence. It is not necessary to rebuild a tree during every query. The MVP uses a fixed snapshot for each query and applies structural updates between queries.

## 3. Dual-tree search space

Let P be a finite set of target patterns and O a finite set of eligible occurrence candidates. Let T_P and T_O be rooted differential trees whose leaves cover P and O respectively. In the MVP, children partition the membership of their parent.

A search task is a pair of nodes (u,v), representing the Cartesian product P(u) × O(v). The root pair represents the complete eligible search space. Splitting u into its children replaces the task with the disjoint union of child-pair tasks; splitting v works symmetrically.

The two trees need not share a branching factor, depth, construction algorithm, or semantic organization. They need only expose compatible comparison interfaces. Alternative overlapping perspectives may be added later, with explicit pair deduplication and coverage accounting.

## 4. Group-level Half-Magnitude mathematics

For a qualified VIP frame with anchor price y_a and n included VIP prices y_i, define signed Half-Magnitude:

    H = y_a - (sum_i y_i)/n.

Equivalently, H is the negative mean of the anchor-relative deltas. Anchor inclusion, VIP membership, units, normalization and perspective must be explicit. The name Half-Magnitude does not imply that H is nonnegative or exactly half of the peak-to-peak range.

For a pattern group u and occurrence group v, let conservative envelopes be:

    I_P(u) = [a,b],  I_O(v) = [c,d].

Every eligible member's H must lie inside its group's envelope. The minimum possible absolute difference between the intervals is:

    L_H(u,v) = max(0, a-d, c-b).

For every member pair (p,o) in the group product:

    |H(p)-H(o)| >= L_H(u,v).

If the mandatory pairwise condition is |H(p)-H(o)| <= tau(p,o), and a certified upper bound tau_max covers all pairwise tolerances in the group product, then:

    L_H(u,v) > tau_max  =>  no pair satisfies that mandatory condition.

The strict inequality matters: equality may satisfy an inclusive threshold. In floating-point implementations, interval bounds must be outward-rounded or conservatively expanded. Unknown or incompatible measurements cannot be treated as zero.

## 5. Safe exclusion versus heuristic filtering

A mandatory H gate defines one possible matching policy. Excluding a group under that policy is not automatically safe relative to a different fine-matching policy that does not require H agreement.

For the aligned, equal-cardinality case in MCPMA-009, with the same frame membership convention and units, the triangle inequality gives:

    MAE_D(p,o) >= |H(p)-H(o)| >= L_H(u,v).

Suppose the geometric score is q_G = max(0, 1 - MAE_D/s_Y), with common positive scale s_Y, and the root score is a fixed weighted sum of bounded component scores with geometric weight w_G. A conservative group-level upper bound is:

    U_Q = 1 - w_G + w_G max(0, 1 - L_H/s_Y).

If U_Q < theta, no pair can reach the declared root threshold theta under those assumptions. If weights, scales, correspondence, or aggregation vary, a new bound must be derived or the group must be retained. A representative score is not a certified upper bound.

The distinction is central: a heuristic may save computation at the expense of recall; a certified exclusion preserves the result set of the specified exhaustive reference policy.

## 6. Canonical worked example

Use the canonical target prices [100,110,103,112,106,115], with the last value as anchor and all six points included. The sum is 646, so H = 115 - 646/6 = 22/3.

For illustration, a target group contains H values 6, 22/3 and 8. Its envelope is [6,8]. The occurrence tree has three groups:

| Group | Member H values | Envelope | L_H | Decision at tau=2 |
|---|---|---|---:|---|
| A | 12,14,16 | [12,16] | 4 | Exclude |
| B | 8,9,10 | [8,10] | 0 | Refine |
| C | 2,3,4 | [2,4] | 2 | Refine |

Group A excludes nine member pairs in one group-level decision. Group C cannot be excluded because the boundary pair (6,4) satisfies the inclusive threshold. Group B overlaps the target envelope, but not all of its member pairs qualify.

There are 27 possible leaf pairs. Under this simple H gate, 9 pairs are excluded by the group-A bound, and the remaining 18 can be refined. Of those 18, six pairs in B and one pair in C satisfy the gate: B has one qualifying pair for target 6, two for target 22/3, and three for target 8. Seven pairs therefore proceed to fine matching. These are synthetic H values, not observed market occurrences. Passing H is not evidence of final morphological similarity or predictive effectiveness.

## 7. Echo contract and uncertainty

A proposed echo record contains:

```text
Echo {
  query_id, task_id, pattern_node_id, occurrence_node_id,
  snapshot_ids, metric_contract_id, policy_version,
  status: EXCLUDE | REFINE | LEAF_READY | UNRESOLVED,
  lower_bound, upper_score_bound, bound_kind,
  member_pair_count, coverage, missing_evidence_refs,
  certificate_ref, residual_refs, estimated_refinement_cost
}
```

An EXCLUDE echo requires a valid certificate for the active policy. REFINE means the group cannot be excluded and finer evidence is available. LEAF_READY requests individual matching. UNRESOLVED means the available evidence is insufficient, incompatible, stale, or the execution budget is exhausted. It is not a negative match.

The echo can carry representative similarity or historical success frequency as a separate scheduling signal. Such signals must never silently change the semantics of certified exclusion.

## 8. Progressive localization algorithm

```text
search(pattern_root, occurrence_root, control, snapshot):
    queue = [(pattern_root, occurrence_root)]
    results, unresolved, certificates = [], [], []
    while queue is not empty:
        if budget_exhausted(control):
            unresolved.extend(queue)
            break
        u, v = choose_task(queue, control)
        echo = call_and_echo(u, v, control, snapshot)
        if valid_exclusion_certificate(echo, control, snapshot):
            certificates.append(echo)
        else if is_leaf(u) and is_leaf(v):
            result = three_phase_qualify(u, v, control)
            record_result_or_unresolved(result, results, unresolved)
        else if can_refine(u, v):
            queue.extend(partition_pair(u, v, control))
        else:
            unresolved.append((u, v, echo))
    return results, unresolved, certificates, coverage_report()
```

The leaf procedure may reuse completed phases only if their evidence contracts match. It must not repeat localization unnecessarily, nor bypass a required phase. For a complete query, all eligible leaf pairs must be covered by either certified exclusion or a terminal individual result; unresolved tasks must be reported separately.

## 9. Correctness invariant and termination

Maintain a partition of the original eligible pair space into pending tasks, certified excluded tasks, individually evaluated pairs, and unresolved tasks. A refinement replaces a parent product by an exact partition. A valid exclusion removes only pairs that cannot satisfy the active policy. Individual qualification uses the same policy as the exhaustive baseline.

For finite trees, strict descent on at least one side of every refined pair ensures termination if calls complete and the budget is sufficient. Induction on the partition operations establishes equivalence with exhaustive evaluation when unresolved coverage is zero. This is a conditional correctness argument, not a proof of the correctness of any future implementation.

Distributed retries must be idempotent. Overlapping trees require a different coverage invariant based on sets of unique pair identifiers rather than additive counts.

## 10. Multi-perspective echoes and responsibility routing

A group can expose event-language compatibility, H envelopes, duration bounds, geometric score bounds, and evidence availability. Each perspective has its own measurement contract. A proven necessary condition may independently exclude a group; combining heuristic signals does not turn them into a proof.

Phase 1 is responsible for high-recall candidate localization. Phase 2 supplies inexpensive geometric evidence. Phase 3 establishes structural correspondence and final qualification. A missing VIP or incompatible frame discovered downstream can trigger a bounded upstream call for re-extraction or alternative perspective evaluation. The caller must preserve the original evidence and record the new method version.

Market context and outcomes are separate perspectives. Future returns must not influence a historical decision-time morphology search. Outcome-based grouping is permitted for retrospective research, with explicit temporal isolation.

## 11. Historical evidence and group maintenance

Store node summaries with membership version, data snapshot, extraction method, frame convention, normalization, and bound construction method. A new member can widen an envelope by taking the minimum and maximum of the old envelope and the new certified value. Removal may require recomputation; a stale wider envelope can remain safe only if all remaining values are still covered and the metric contract is unchanged.

Changes to VIP extraction, filler policy, anchor definition, price adjustment, or normalization may invalidate both leaf results and ancestor summaries. Use dependency-aware invalidation rather than assuming that similar version labels imply compatibility.

Historical echoes may be reused when the query contract and dependencies match. Evidence from a different perspective can guide a new call but cannot serve as its exclusion certificate without a sound transformation.

## 12. Distributed Mountain-Echo execution

A coordinator can send group calls to workers that hold local curve data or tree partitions. Workers compute echoes in situ and return compact summaries, avoiding unnecessary movement of full curves. The coordinator schedules refinement and merges evidence using stable task identities.

The MVP may implement the same protocol in a single process. Distributed execution is an extension, not a requirement for validating the algorithm. Network latency, serialization, duplicate work, worker failure, and snapshot consistency must be included in distributed benchmarks. A timeout yields unresolved evidence, never a certified exclusion.

## 13. Computational economics

Let M and N be the eligible leaf counts, K the number of group calls, b their average cost, L the number of individual evaluations, and c their average cost. A simplified query model is:

    C_direct = MN c
    C_echo = K b + L c + C_schedule + C_communication.

For example, with M=100, N=10,000, c=100, K=2,000, b=5 and L=20,000, the direct cost is 100,000,000 units and the group-call plus leaf cost is 2,010,000 units. The illustrative ratio is approximately 49.75 before scheduling, communication, indexing, maintenance and storage. These values are assumptions, not measured performance.

Over Q queries, include initial tree construction, maintenance, cache costs and learning costs. Compare against a strong indexed three-phase baseline as well as exhaustive fine matching. When envelopes overlap broadly or the result set is dense, the method may approach exhaustive pairwise work and add overhead. No universal subquadratic bound is claimed.

## 14. Learning the search organization

The method-learning loop has three responsibilities: propose a grouping, summary, or scheduling method; execute it under a versioned contract; independently verify correctness and computational economics. Candidate methods include splitting the group with the widest envelope, prioritizing expected exclusions per unit cost, learning additional conservative summaries, and specializing groups for different event-language perspectives.

Historical residuals reveal loose bounds, repeated refinements, cache misses, and expensive unresolved branches. CDE-style counterexamples can guide new methods. A learned bound must still be certified; a learned priority may be heuristic as long as completeness is preserved for exhaustive queries. Budgeted approximate search must declare its coverage and measure recall separately.

The research hypothesis is that the organization of search can improve through historical computation, not merely that a fixed tree accelerates a fixed algorithm.

## 15. FIU interfaces and control plane

Proposed recursive Flow Intelligence Units:

- Group Calling FIU: validates scope, snapshot and metric compatibility.
- Echo FIU: produces a bound, coverage statement and evidence references.
- Refinement FIU: partitions a task and schedules children.
- Leaf Matching FIU: invokes the existing three-phase pipeline.
- Evidence Organization FIU: stores certificates, residuals and reusable results.
- Method Learning FIU: proposes and evaluates new grouping and scheduling policies.

The control plane defines perspective, required gates, tolerance policy, permitted summaries, refinement strategy, completeness mode, resource budget and version identifiers. Fixed deterministic scheduling and certified H envelopes are recommended for the first implementation. Adaptive policies should be introduced only after baseline equivalence is established.

## 16. Validation roadmap and acceptance tests

| Test | Required observation |
|---|---|
| Interval separation | Strictly separated groups are excluded under the declared gate |
| Boundary equality | Equality at an inclusive tolerance is retained |
| Signed H | Negative values and translated curves are handled consistently |
| Incompatible metrics | No certified exclusion across incompatible contracts |
| Missing VIP | Unknown frame evidence is retained or routed for recovery |
| Coverage | Every eligible pair is accounted for, including new candidates |
| Exhaustive equivalence | Complete certified search returns the same qualified pair set as baseline |
| Incremental update | New members widen bounds or trigger valid recomputation |
| Version invalidation | Changed extraction or frame contracts invalidate dependent evidence |
| Budget and retry | Pending work is reported as unresolved; retries do not duplicate results |
| Performance | Report group calls, leaf calls, latency, memory, build and update costs |
| Market isolation | Future outcomes cannot affect decision-time search |

Use synthetic fixtures for mathematical tests, adversarial overlapping envelopes for worst-case behavior, and chronological market replay for realistic workload tests. Measure both cold and warm cache conditions. Separate exact-search equivalence from heuristic recall experiments. No market effectiveness claim follows from a successful search benchmark.

## 17. Conclusion and research relay

Mountain-Echo Search connects individual CCC computation, group-level evidence, and progressive tree-level localization. The dual differential trees provide organizational structure; the calling and echoing protocol provides computational behavior; conservative bounds provide a concrete correctness mechanism; historical residuals provide resources for future method learning.

The proposed MVP is deliberately narrow: partitioned trees, compatible signed H envelopes, deterministic refinement, explicit unresolved coverage, and comparison with exhaustive evaluation. Future relays can explore distributed in-situ echoes, multiple conservative geometric bounds, adaptive grouping, cross-perspective evidence routing, and learned computational responsibility allocation.

**Research principle:** Intelligence can grow not only by improving individual computations, but also by learning which computations need to be performed, at what granularity, and with which evidence.

### Related repository assets

- [MCPMA-008 — Half-Magnitude Filtering](MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md)
- [MCPMA-009 — Structural Scoring Trees](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
- [MCPMA-015 — Dual Differential Trees](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md)
- [MCPMA-017 — Historical Computation Reuse](MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md)
- [SPEC-013 — Dual-Tree and Mountain-Echo Interfaces](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md)
- [EX-014 — Group-Level Rejection Lab](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md)
- [Benchmark Design and Metrics](../research/BENCHMARK-DESIGN-AND-METRICS.md)

Conceptual lineage: [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence) and [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units). These links identify the research lineage; this paper does not assert independent empirical validation or novelty over existing hierarchical search methods.
