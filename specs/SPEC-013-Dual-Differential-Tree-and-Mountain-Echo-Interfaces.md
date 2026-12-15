# SPEC-013 — Dual Differential Tree and Mountain-Echo Interfaces

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification organizes historical pattern and occurrence computations into two independently growing differential trees. It defines a conservative group-level search interface that can avoid unnecessary leaf comparisons while preserving the qualification semantics of SPEC-008 and SPEC-009.

Mountain-Echo Search is a proposed organizational execution method, not a demonstrated complexity improvement. Its baseline is exhaustive evaluation of the same declared candidate universe under the same frozen contracts. Mathematical exclusion certificates, heuristic prioritization, and measured performance must remain distinguishable.

Related papers: [MCPMA-015](../papers/MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md), [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md), and [MCPMA-017](../papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md).

## 2. Dual differential tree architecture

![Dual differential trees](../figures/Fig-016-Dual-Differential-Trees-for-Patterns-and-Occurrences.png)

The Target Pattern Tree organizes immutable target revisions. The Occurrence Tree organizes candidate structural windows and materialized occurrence revisions. The latter must not be restricted to previously successful matches: doing so would silently redefine the search universe and prevent discovery of new occurrences.

Each tree has its own membership, grouping method, revision history, and summary dependencies. A sparse comparison relation connects leaf revisions across trees. Comparison records remain independent of either tree's current topology.

A differential edge describes a child group's distinguishing attributes relative to its parent. It is not automatically a causal relation or a proof of method inheritance. A representative, centroid, or medoid may guide search but cannot replace a conservative envelope.

## 3. Search universe and identity

A SearchUniverse record declares target revisions, curve snapshots, eligible windows, observation cutoff, extraction perspectives, and coverage obligations. Phase 1 may generate candidate windows lazily; an occurrence tree can cover materialized windows while an explicit frontier represents windows not yet enumerated.

Completeness requires both exhaustive coverage of the declared universe and justified treatment of every excluded region. A tree covering only historical candidates cannot certify completeness over a newly extended curve.

Use immutable object revisions and canonical pair keys comprising target revision, occurrence revision, and resolved comparison contract. Multiple anchor hypotheses remain distinct when they change the comparison semantics. Overlapping windows are not automatically duplicates.

## 4. Tree node and Group-Level CCC contract

Each node contains the following logical fields. This example is illustrative, not a formal JSON Schema.

```json
{
  "node_ref": "occurrence-group-A@1",
  "tree_kind": "OCCURRENCE",
  "tree_revision": "occurrence-tree@1",
  "parent_ref": "occurrence-root@1",
  "child_refs": ["leaf-1@1", "leaf-2@1"],
  "member_count": 2,
  "membership_ref": "membership-A@1",
  "grouping_method_ref": "interval-partition@0.1.0",
  "differential_descriptor_refs": [],
  "summary": {
    "metric_id": "signed_half_magnitude",
    "unit": "price_unit",
    "contract_ref": "frame-contract-1",
    "lower": 12,
    "upper": 16,
    "unknown_count": 0,
    "coverage": "COMPLETE",
    "bound_kind": "DETERMINISTIC_ENCLOSURE"
  },
  "snapshot_ref": "snapshot-1",
  "dependency_refs": ["leaf-1@1", "leaf-2@1"]
}
```

For the baseline, children partition parent membership without duplication. Every summary must enclose every eligible descendant, including uncertainty where applicable. Empty groups have explicit EMPTY status, not a fabricated zero descriptor. Unknown or incompatible members must be separately routed or represented by an unbounded summary. A finite envelope over known members alone is insufficient to exclude the whole group.

## 5. Bottom-up construction and differential grouping

Start with qualified leaf descriptors and partition them by compatible metric contracts. Within each partition, a deterministic baseline may sort by signed Half-Magnitude and split into bounded-size groups. Recursively combine neighboring groups until a root is formed. Tie-break by immutable member identity.

For compatible nonempty children, the parent envelope is the minimum child lower bound and maximum child upper bound. Propagate unknown counts and coverage states. Preserve the actual membership and the reasons for each partition.

Alternative grouping by event language, temporal extent, geometry, or residual profiles is a proposed method-learning object. Grouping quality may affect selectivity and cost but must not alter leaf qualification. Conditional market branches are separate from physical search partitions; a branch can reference members in multiple partitions without duplicating their underlying evidence.

## 6. Group-level Half-Magnitude mathematics

![Mountain-Echo bounds](../figures/Fig-017-Mountain-Echo-and-Group-Level-Half-Magnitude-Bounds.png)

For a target group with H in [L_T, U_T] and an occurrence group with H in [L_C, U_C], the minimum possible absolute distance is:

$$d_{min}=\max(0,L_T-U_C,L_C-U_T).$$

The maximum possible distance is:

$$d_{max}=\max(|L_T-U_C|,|U_T-L_C|).$$

If every pair must satisfy absolute H distance <= tau, then d_min > tau excludes every pair in the group product. Equality does not exclude. If d_max <= tau, all pairs satisfy this particular H gate, but not necessarily any other qualification gate.

For varying pair tolerances, use a certified upper bound on all applicable tolerances for exclusion. If no such bound exists, refine the group or retain it. A heuristic H threshold cannot be presented as a safe exclusion of final matches.

Under SPEC-009's fixed aligned membership, common coordinate metric, positive normalization scale s_Y, and fixed effective weight w_G on the anchor-delta MAE score, a root-score upper bound is:

$$U_Q=1-w_G+w_G\max(0,1-d_{min}/s_Y).$$

If U_Q is strictly below the final threshold, exclusion is safe under that contract. This certificate is invalid for unrestricted realignment, incompatible normalization, changed membership, or variable weights unless a separate conservative bound is established. Numerical bounds must be rounded outward; ambiguous floating-point comparisons retain the group.

## 7. Mountain-Echo Calling and Echoing

A Calling message identifies a target node, occurrence node, requested qualification, snapshot, resolved contract, and remaining budget. It also carries a unique task key and parent task reference. A receiver evaluates only the evidence available under that contract.

Echo states:

| State | Meaning |
|---|---|
| EXCLUDE | All pairs in the declared region are excluded by a valid certificate. |
| REFINE | The region requires smaller-granularity evaluation. |
| LEAF_READY | A leaf pair is ready for the applicable three-phase comparison. |
| UNRESOLVED | Evidence, compatibility, or execution resources are insufficient. |

An Echo carries the covered region, bounds, certificate or reason, dependency references, resource usage, and proposed child tasks. REFINE and LEAF_READY are not positive match decisions. Execution failures and timeouts are unresolved, never exclusions.

## 8. Grouping and progressive refinement

Grouping combines compatible Echo results and schedules remaining work. It may batch calls by shared target, occurrence partition, or preparation contract. It must preserve the union of covered regions and avoid double-counting overlaps.

The deterministic baseline splits one nonleaf side at a time. Prefer the side with larger member count, then use a stable tie-break. The resulting child products must partition the parent product. Splitting both sides is permitted only when the full Cartesian product of children is covered or separately certified.

Heuristic priorities may use representative distances or historical selectivity, but they only change execution order. A bounded search must publish its remaining frontier. A priority score cannot silently become an exclusion criterion.

## 9. Reference traversal algorithm

```text
searchDualTrees(targetRoot, occurrenceRoot, contract, budget):
    frontier = [(targetRoot, occurrenceRoot)]
    ledger = emptyCoverageLedger()
    while frontier is not empty and budget permits:
        region = popDeterministically(frontier)
        if ledger.hasCompatibleTerminalResult(region): continue
        echo = evaluateRegion(region, contract)
        if echo.state == EXCLUDE:
            verifyCertificate(echo, region, contract)
            ledger.recordExcluded(region, echo)
        else if echo.state == LEAF_READY:
            result = executeApplicablePipeline(region, contract)
            ledger.recordLeafResult(region, result)
        else if echo.state == REFINE:
            children = partitionProduct(region)
            verifyCoveragePartition(region, children)
            frontier.addAll(children)
        else:
            ledger.recordUnresolved(region, echo)
    ledger.recordRemainingFrontier(frontier)
    return publishResultsAndCoverage(ledger)
```

A failed certificate verification routes the region to refinement or unresolved status. A leaf comparison may reuse prior phase evidence only when its dependencies and qualification contracts remain valid. Phase 1 evidence is not assumed merely because a leaf exists.

## 10. Coverage, certificates, and termination

For disjoint complete node partitions, a region with m target leaves and n occurrence leaves represents m*n potential leaf pairs. Count only eligible pairs under the universe contract; additional pair-specific restrictions require explicit accounting.

The coverage ledger separates safely excluded, evaluated, unresolved, heuristic-excluded, and unvisited regions. COMPLETE_WITHIN_CONTRACT requires every eligible pair to have a terminal qualified decision or a valid exclusion certificate, with no unresolved or unvisited work. Heuristic exclusions must be separately disclosed and cannot certify exhaustive final-match coverage.

Each exclusion certificate records region membership revisions, metric and method versions, bound values, tolerance or root threshold, theorem identifier, snapshot, and numerical policy. Termination follows from finite trees and strict refinement, plus bounded retries for unresolved evidence. Distributed execution uses idempotent task keys and deterministic reduction; duplicate Echo delivery must not duplicate results.

## 11. Incremental maintenance and reuse

![Historical computation reuse](../figures/Fig-018-Historical-Computation-Reuse-and-Incremental-Search.png)

New observations may extend the candidate universe, alter previously provisional VIPs, or revise historical data. Determine affected windows from actual extraction dependencies rather than assuming that only the newest leaf changes.

Insert, remove, or revise affected leaves and recompute ancestor envelopes. Publish new immutable tree revisions atomically. Rebalancing may change topology without changing leaf comparison semantics. Reuse prior leaf results independently of tree topology when their contracts remain valid.

Group certificates require requalification if membership or bound dependencies change. A widened envelope can invalidate a previous exclusion. A narrowed envelope may support reuse only when subset membership and unchanged qualification conditions are established. A stale envelope must never exclude new members.

Classify reuse as EXACT, CONDITIONAL, GUIDANCE, or INVALID. Guidance can prioritize work but cannot substitute for a current qualification. Retain prior evidence and record the revision lineage.

## 12. Control Plane and FIU interfaces

Illustrative settings, not empirically calibrated defaults:

```yaml
dual_tree:
  grouping_method: interval_partition@0.1.0
  max_leaf_group_size: 32
  partition_by_contract: true
  unknown_policy: retain_or_refine
mountain_echo:
  split_policy: larger_member_count_first
  exclusion_policy: certified_only
  threshold_equality: retain
  max_region_calls: 100000
  max_evidence_retries: 1
  coverage_policy: explicit_frontier
  numerical_policy: outward_bounds
```

The Mother FIU owns the frozen search contract and coverage ledger. Child FIUs own tree construction, summary computation, Echo evaluation, leaf comparison, and incremental maintenance. A method change creates a new revision; it does not mutate an active execution contract.

```text
buildTree(memberRefs, treeKind, groupingContract)
    -> TreeRevision + CoverageReport
summarizeNode(nodeRef, summaryContract)
    -> GroupCCC | Unresolved
callRegion(targetNodeRef, occurrenceNodeRef, resolvedContract)
    -> EchoRecord
searchDualTrees(targetRoot, occurrenceRoot, contract, budget)
    -> ComparisonRefs + CoverageLedger
updateTree(treeRevision, memberDelta, resolvedContract)
    -> NewTreeRevision + AffectedDependencyRefs
qualifyReuse(resourceRef, requestedContract)
    -> ReuseDecision
```

All interfaces preserve evidence references, method and settings revisions, snapshot, and observation cutoff. Outcome data cannot enter a historical decision-time search unless it was already available and explicitly authorized by the contract.

## 13. Canonical group filtering fixture

Use target H envelope [6,8] and mandatory tolerance 2, with complete compatible deterministic envelopes.

| Occurrence group | Envelope | d_min | d_max | Decision |
|---|---|---:|---:|---|
| A | [12,16] | 4 | 10 | EXCLUDE |
| B | [8,10] | 0 | 4 | REFINE |
| C | [2,4] | 2 | 6 | REFINE |
| D | Unknown | Unknown | Unknown | UNRESOLVED or REFINE |

Group C demonstrates the strict exclusion boundary. Group B's overlap is not proof that every pair passes. For a separate root-score example with w_G=0.6, s_Y=2, and threshold 0.85, group A has U_Q=0.4 and can be excluded if the aligned scoring assumptions hold.

These are synthetic arithmetic fixtures. See [EX-013](../examples/EX-013-Dual-Differential-Tree-Construction-Lab.md) and [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

## 14. Computational economics and benchmarks

Let M and N be target and occurrence leaf counts, c the mean exhaustive leaf comparison cost, K the number of region calls, b their mean cost, L the number of evaluated leaf pairs, and C_s and C_n the summary maintenance and communication/coordination costs. A simplified model is:

$$C_{direct}=MNc,\qquad C_{tree}=Kb+Lc+C_s+C_n.$$

For M=100, N=10000, c=100, K=2000, b=5, and L=20000, direct cost is 100,000,000 units and traversal cost before maintenance and coordination is 2,010,000 units. The modeled reduction is 97.99%. This is a hypothetical workload, not a measured speedup or a prediction of selectivity.

In the worst case, overlapping envelopes require all MN leaf comparisons plus traversal overhead. No universal subquadratic bound is asserted. Benchmark exhaustive equivalence, region calls, exclusion selectivity, recall, memory, latency, construction and update costs, and amortized cost across repeated queries. Include adversarial overlapping envelopes and changing membership.

## 15. Residual-driven organizational method learning

Record weak bounds, excessive refinement, stale summaries, failed reuse, and expensive leaf calls as organizational residuals. Candidate methods may change grouping features, granularity, split order, summary families, or scheduling. Compare methods under the same universe and qualification semantics before promotion.

Separate method proposal, controlled execution, and independent validation. Require correctness equivalence for certified search and disclose any intentional approximate search contract. Penalize maintenance cost and complexity; retain counterexamples and rejected methods. A learned summary is guidance unless it has a proven conservative enclosure.

The intended growth path is member-level CCC to group-level CCC to tree-level localization, then learning of the organization itself. This is a research hypothesis about computational economics and method learning, not evidence of autonomous intelligence growth.

## 16. Acceptance tests

The following tests are required before claiming baseline implementation conformance. They are specified, not executed.

| ID | Required result |
|---|---|
| A01 | Target and occurrence trees have independent identities and revisions. |
| A02 | Candidate universe includes previously unmatched eligible windows. |
| A03 | Children partition parent membership without omission or duplication. |
| A04 | Parent envelopes enclose all compatible descendant values. |
| A05 | Empty groups never fabricate a zero descriptor. |
| A06 | Unknown descendants prevent unsupported whole-group exclusion. |
| A07 | Incompatible units or frame contracts prevent bound reuse. |
| A08 | Group A fixture excludes at tolerance 2. |
| A09 | Group B fixture retains and refines. |
| A10 | Group C retains at threshold equality. |
| A11 | Variable tolerance exclusion uses a valid maximum bound. |
| A12 | Root-score bound reproduces the aligned fixture. |
| A13 | Changed correspondence invalidates an incompatible certificate. |
| A14 | Floating-point boundary uncertainty cannot cause unsafe exclusion. |
| A15 | Every Echo state preserves its distinct qualification meaning. |
| A16 | Refinement partitions the complete eligible pair region. |
| A17 | Duplicate Echo delivery is idempotent. |
| A18 | Exhaustive and certified traversal yield identical qualified leaf results. |
| A19 | Heuristic ordering changes no exhaustive qualification result. |
| A20 | Budget exhaustion preserves the unvisited frontier. |
| A21 | Timeout or failure never becomes a negative match. |
| A22 | Insertion widens envelopes where required. |
| A23 | Deletion and correction update affected ancestor summaries. |
| A24 | Stale certificates cannot exclude newly inserted members. |
| A25 | Incremental and full rebuild searches agree under identical contracts. |
| A26 | Rebalancing preserves compatible leaf evidence. |
| A27 | Point-in-time replay excludes unavailable observations. |
| A28 | Serial and distributed reductions agree for the same completed work. |
| A29 | Overlapping envelopes expose worst-case traversal overhead. |
| A30 | Method promotion requires correctness and independent cost evidence. |

## 17. Integration, limitations, and relay

Dependencies: [SPEC-008](SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [SPEC-009](SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [SPEC-010](SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [SPEC-012](SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), and [SPEC-014](SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

The proposed MVP uses deterministic disjoint partitions, compatible scalar envelopes, certified exclusion, bounded refinement, and explicit coverage. Distributed Echo transport, multidimensional envelopes, adaptive grouping, cross-tree learned interfaces, and automatic method promotion remain research openings. Repository links and registry identifiers require release-level consistency checks. No production implementation or market performance is claimed.

**Engineering principle:** Organize historical computation before repeating it; exclude at the largest granularity supported by evidence; refine only where necessary; and preserve the residuals that can improve the organization itself.
