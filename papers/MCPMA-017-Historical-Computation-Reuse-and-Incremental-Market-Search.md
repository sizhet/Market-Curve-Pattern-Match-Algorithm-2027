# MCPMA-017 — Historical Computation Reuse and Incremental Market Search

**Research series:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering architecture; mathematical identities and synthetic examples, not empirical performance results.

## Abstract

Market curves continuously acquire new observations, while target patterns, event languages, qualification policies and matching methods evolve at different rates. Repeating every historical computation after each change is potentially wasteful. This paper proposes a dependency-aware architecture that preserves historical computations as reusable, evidence-bearing resources. The three-phase MCPMA pipeline, dual differential trees and Mountain-Echo Search are integrated with incremental maintenance, versioned provenance, conservative invalidation and independent verification. The central research hypothesis is that structural organization of historical computation can improve lifecycle computational economics without sacrificing search completeness or point-in-time validity. The architecture distinguishes exact reuse, conditional reuse, heuristic guidance and recomputation. It also separates the reuse of computational results from the inheritance of research conclusions.

**Keywords:** incremental search, historical computation, Delta-Aware reuse, CCC, differential trees, Mountain-Echo, FIU, method learning, computational economics.

![Historical computation reuse and incremental search](../figures/Fig-018-Historical-Computation-Reuse-and-Incremental-Search.png)

*Figure 18. Proposed dependency-aware reuse architecture. Illustration is a design asset, not measured evidence.*

## 1. Research problem and scope

Let a market research system maintain a set of target patterns P, a set of market curves C, and a versioned method configuration M. Its output is a collection of qualified occurrences, structural scores, residuals and separately measured outcomes. Each trading session may append observations, revise data or introduce newly available event evidence. Researchers may also add patterns or change methods.

A full rebuild is a useful reference implementation, but it should not be the only operational strategy. The objective is to compute the same declared result for the same snapshot and configuration while avoiding work whose inputs and semantics remain unchanged. This is an engineering objective, not a claim that every update admits a small incremental computation.

The MVP assumes finite search windows, deterministic versioned methods, explicit dependencies and a reproducible data snapshot. Unbounded adaptive transformations, distributed consistency and general unaligned matching remain extensions.

## 2. Three levels of historical accumulation

| Level | Accumulated resource | Computational responsibility |
|---|---|---|
| Historical data | Prices, timestamps, event observations | Preserve source evidence |
| Historical computation | VIPs, tokens, frames, comparisons, bounds, outcomes | Avoid equivalent repeated work |
| Historical method intelligence | Qualified methods, failures, applicability conditions | Guide future method generation and organization |

These levels must not be conflated. A historical result may remain reproducible but cease to be applicable under a new method. A historically successful method may be useful as a proposal without being independently validated for a new market regime.

## 3. Reusable resources across the three phases

Phase 1 stores raw observation references, VIP extraction results, Event CCC, effective event sequences, adjacent deltas and compatible index postings. Dynamic filler decisions depend on the qualification policy and possibly the target; target-dependent decisions cannot automatically be shared across all patterns.

Phase 2 stores candidate anchor references, anchor-relative coordinates, VIP membership, frame sums and counts, Half-Magnitude and conservative envelopes. Anchor changes, membership changes and normalization changes have distinct invalidation consequences.

Phase 3 stores correspondence maps, local comparison results, scoring-tree nodes, coverage, qualification and residuals. A change in aggregation weights need not invalidate unchanged local comparisons, provided their definitions and scales remain compatible.

Downstream outcome measurements depend on entry eligibility, horizon, price data, benchmark, event availability and cost assumptions. A new outcome horizon should not invalidate a purely morphological match unless the matching method explicitly depends on that horizon.

## 4. Evidence-bearing computation records

Each reusable computation is an immutable logical record with a versioned identity. Physical storage may deduplicate identical payloads.

```text
ComputationRecord:
  record_id, operation_id, operation_version
  input_record_ids, input_content_digests
  data_snapshot_id, observation_cutoff, availability_cutoff
  perspective_id, effective_settings_digest
  target_version (when relevant), anchor_ref (when relevant)
  output_schema_version, output_payload_ref
  evidence_refs, coverage, residual_refs
  status, numerical_policy, created_at
```

The cache identity is derived from the operation and its complete effective dependencies, rather than a curve identifier alone. A snapshot manifest can map unchanged local content to existing records; blindly including a new global snapshot identifier in every cache key would defeat local reuse. Snapshot membership and provenance must nevertheless remain auditable.

Canonical serialization, units, ordering, missing-value semantics and numerical precision are part of the identity contract. Hashes are implementation aids, not substitutes for dependency completeness.

## 5. Four reuse qualifications

| Qualification | Meaning | Permitted use |
|---|---|---|
| EXACT | Same effective inputs and semantics | Substitute for recomputation |
| CONDITIONAL | A documented transformation or bound establishes applicability | Use within the stated conditions |
| GUIDANCE | Similar historical evidence without equivalence proof | Prioritize search or propose methods |
| INVALID | Dependency changed or compatibility is unknown | Recompute or mark unresolved |

For example, a uniform price translation preserves raw anchor deltas and Half-Magnitude for a fixed VIP membership. It does not necessarily preserve a percentage-return normalization or a VIP extraction rule based on absolute price. Conditional reuse must therefore name the affected operation and its assumptions.

An old rejection decision is not automatically valid under a relaxed threshold. A stored certified distance bound may, however, be reevaluated against the new threshold without recomputing the underlying distance.

## 6. Dependency graph and Delta-Aware invalidation

Represent computation dependencies as a directed acyclic graph G=(V,E), where an edge u→v means v depends on u. For changed inputs D, a conservative affected set is D together with all reachable descendants.

This set may overestimate the actual changes. Recompute affected nodes in dependency order and compare their new canonical outputs with the old outputs. If an output and its relevant evidence semantics are unchanged, propagation through that dependency can stop. Changes in availability, coverage or qualification status must not be hidden by numerical equality alone.

The correctness argument is inductive: unchanged deterministic operations with equivalent inputs produce equivalent outputs; changed operations are recomputed before their dependents. With complete dependencies and consistent snapshots, incremental evaluation therefore agrees with full evaluation under the declared numerical policy.

This argument fails if a dependency is omitted, an operation uses hidden mutable state, or an external data revision is not detected. The system must fall back to conservative invalidation in those cases.

## 7. Incremental market-curve search

For append-only observations, an existing confirmed VIP may remain stable while the terminal region remains provisional. Peak, valley and cliff detection may require right-side evidence. A newly appended bar can confirm, revise or remove a provisional event.

For a fixed raw window length W and a single changed sample at index j, affected window starts lie in [j-W+1,j], clipped to valid starts. If VIP extraction has additional bounded left/right context, expand the affected range accordingly. Event-count windows require their own dependency mapping because a single changed event may shift sequence membership. Global normalization or adaptive thresholds can invalidate much larger regions.

Maintain a stable prefix and a mutable frontier only when the extractor provides a justified stability contract. New windows and changed windows enter the three-phase search; obsolete occurrences are superseded rather than silently overwritten. A late correction is treated as a revision, not as an ordinary append.

## 8. Incremental Half-Magnitude and reference transformations

For fixed VIP membership of size n, let S=Σ y_i and H=y_a−S/n. When one member changes by Δy and the anchor changes by Δa,

```text
S' = S + Δy
H' = H + Δa − Δy/n
```

If a new VIP with value z is inserted and the anchor changes to y_a',

```text
S' = S + z
n' = n + 1
H' = y_a' − S'/n'
```

These are exact arithmetic identities for the specified membership and raw-price metric. They do not prove that the revised frame is structurally equivalent to the old one. In particular, changing an anchor can invalidate correspondence, temporal coordinates and qualification.

For the canonical sequence [100,110,103,112,106,115], including all six points in the frame, S=646 and H=115−646/6=22/3. A synthetic correction of 103 to 105 gives S'=648 and H'=7 if the anchor and membership remain fixed. The event extractor must independently establish whether that assumption holds.

A subsequent hypothetical VIP at 117, with a new anchor at 117 and all seven points retained, yields S''=765 and H''=54/7≈7.7143. This is a new frame version, not a silent update of the old occurrence.

## 9. Incremental pattern and method updates

| Change | Reusable resources | Required work |
|---|---|---|
| New target pattern | Compatible curve preprocessing and indexes | Search new pattern against eligible history |
| Filler policy change | Raw VIP evidence | Requalify affected sequences and downstream dependencies |
| Frame tolerance change | Compatible frames and distances | Reevaluate decisions; reopen previously excluded regions if needed |
| Scoring weights change | Compatible local scores | Reaggregate and reevaluate qualification |
| VIP extractor change | Raw observations | Reextract affected scope and rebuild dependent assets |
| Outcome horizon change | Morphological occurrences | Recompute or extend outcome measurements |

A new method version must be evaluated against its own declared baseline. Reusing inputs is not equivalent to reusing validation conclusions. Previously pruned pairs may lack local scores; relaxing a gate requires a new search over the affected domain, not merely rescoring retained occurrences.

## 10. Dual differential tree maintenance

The target tree organizes pattern families; the occurrence tree organizes observed candidate or occurrence families. Their membership and summaries evolve independently. Insertions, removals and revisions update affected ancestors and any cross-tree evidence that depends on them.

For an H-envelope [h_min,h_max], insertion of a compatible value h permits the update [min(h_min,h),max(h_max,h)]. Deletion of an extremal member requires an exact replacement extremum, a suitable multiset structure, or retention of the old wider conservative envelope. A stale narrow envelope is unsafe after insertion outside its range.

Tree nodes carry membership version, metric version, coverage and evidence provenance. A changed partition invalidates group-pair coverage certificates even if the individual leaf results remain valid. Uncertain members must be retained in an explicit unresolved partition or represented by a conservative bound.

## 11. Mountain-Echo reuse and coverage certificates

A historical Echo records the group pair, query semantics, evidence bounds, membership versions and disposition. A certified exclusion can be reused only if it still covers the current member pairs and qualification condition. If the groups expand, reuse may cover the unchanged subset while the new cross-product regions require fresh calls.

For groups A and B expanded by disjoint additions ΔA and ΔB, the new pair domain decomposes into A×B, ΔA×B, A×ΔB and ΔA×ΔB. The old certificate may cover the first block; the other three require independent qualification. This decomposition is exact for additions with stable identities and no removals.

Heuristic echoes can prioritize refinement but cannot certify completeness. A search that stops because of budget exhaustion returns an explicit unresolved frontier. Distributed workers must bind calls and echoes to compatible snapshots and reject stale responses.

## 12. Incremental search FIU

```text
incrementalSearch(previous, changes, requestedConfig):
    snapshot = freezeInputs(changes, requestedConfig)
    delta = classifyChanges(previous.manifest, snapshot)
    affected = conservativeDependencyClosure(delta)
    records = reevaluateInDependencyOrder(affected, snapshot)
    frontier = deriveNewAndChangedSearchRegions(records, delta)
    frontier += reopenRegionsWithInvalidCertificates(delta)
    updateDualTrees(records, snapshot)
    for region in deduplicate(frontier):
        echoes = mountainEcho(region, snapshot)
        for pair in echoes.leafReady:
            result = reuseOrRunThreePhaseMatching(pair, snapshot)
            stage(result)
        stageUnresolved(echoes.unresolved)
    supersedeObsoleteOccurrences()
    updateEligibleOutcomeMeasurements(snapshot)
    verifyCoverageAndProvenance()
    publishAtomically(snapshot)
```

This pseudocode specifies responsibilities rather than an executable implementation. The FIU exposes change manifests, reused and recomputed record counts, unresolved regions, resource costs and a reproducible output manifest. Retries use stable operation identities; partial failures must not publish a misleading complete result.

## 13. Lifecycle computational economics

For T updates, let F_t be the cost of a full rebuild, I_t the cost of incremental computation, V_t dependency checking and validation, and M_t maintenance and storage overhead expressed in a common cost unit. Let B be additional initial investment in reuse infrastructure.

```text
C_full = Σ F_t
C_incremental = B + Σ (I_t + V_t + M_t)
```

Reuse is economically beneficial over the measured horizon when Σ(F_t−I_t−V_t−M_t)>B. Wall time, CPU, memory, storage and network costs should also be reported separately rather than combined without an explicit conversion policy.

Synthetic example: 100,000 equal-cost historical computations, 1,000 affected per update, and 2,000 equivalent units of checking and maintenance. Full cost is 100,000 per update; incremental cost is 3,000. With additional initial investment B=200,000, three updates cost 300,000 versus 209,000. Two updates cost 200,000 versus 206,000, so break-even occurs at the third update under these assumptions.

The example is not a measured speedup. Large revisions, incompatible methods, expensive dependency tracking or low reuse frequency can reverse the advantage. Compare against a strong indexed baseline as well as full recomputation.

## 14. Point-in-time evidence and research validity

Historical replay must use only evidence available at the simulated decision time. An observation timestamp differs from its publication, ingestion and correction timestamps. A revised historical curve may support a retrospective study but cannot replace the originally available data in a point-in-time backtest.

Store event availability, confirmation time, decision eligibility and outcome maturity separately. Pending outcomes are not zero returns or failures. When a horizon matures, update the outcome record without changing the historical decision record. Preserve delisted instruments and historical universe membership where relevant to avoid survivorship bias.

A cache can accelerate a biased backtest as easily as a valid one. Reproducibility and empirical validity require separate checks, as described in MCPMA-012.

## 15. From result reuse to growing method intelligence

Historical computation exposes residuals beyond matching errors: repeated work, low-selectivity filters, excessive invalidation, weak group envelopes, stale certificates and costly cache misses. These become research objects for method learning.

A method-learning FIU proposes alternative cache granularity, dependency partitions, tree organization or filter order; executes controlled comparisons; and validates correctness and lifecycle cost before promotion. Candidate methods remain versioned and reversible. NCII-style conditional inheritance can guide reuse across related methods, while DGML-IFL-style counterexamples localize failed assumptions.

A resource may be promoted from a local intermediate result to a shared FIU resource when its interface, compatibility domain, provenance and economic value are established. Promotion is not automatic merely because the resource is frequently accessed.

## 16. MVP acceptance tests and benchmark design

1. Append stable observations and compare incremental output with a full rebuild.
2. Append observations that revise a provisional VIP; invalidate all affected frames.
3. Correct a historical price and verify dependency closure and supersession.
4. Add a target pattern and reuse only compatible preprocessing.
5. Relax a filter threshold and recover previously excluded eligible pairs.
6. Change scoring weights and verify local-score reuse and root recomputation.
7. Insert an out-of-envelope member and invalidate unsafe group exclusions.
8. Delete an extremal member and verify conservative bounds.
9. Expand both trees and verify complete cross-product coverage without duplicate results.
10. Mature an outcome horizon without rewriting the historical decision record.
11. Simulate stale worker responses, interrupted updates and retries.
12. Verify point-in-time replay and compare lifecycle cost across update workloads.

The primary correctness oracle is exhaustive or full-rebuild evaluation under identical configuration, snapshot and numerical policy. Measure result-set equivalence, score differences, unresolved coverage, invalidation precision, cache hit rate by operation, wall time, CPU, storage and update latency. Include append-heavy, revision-heavy, method-change-heavy and adversarial low-reuse workloads. Report cold and warm runs separately. No benchmark results are claimed in this release.

## 17. Conclusion and research relay

Historical computation becomes an intelligence resource when it is organized with explicit semantics, dependencies, evidence and qualification boundaries. The proposed architecture links the three-phase matching pipeline to dual differential trees, Mountain-Echo Search and growing FIU organization. Its immediate goal is correct incremental evaluation; its longer-term goal is learning how to organize computation itself.

The central design principle is: **reuse what remains qualified, recompute what has changed, and learn from the residuals of both.**

### Related repository assets

- [MCPMA-010 — Three-phase integration](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [MCPMA-012 — Empirical validation](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md)
- [MCPMA-015 — Dual differential trees](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md)
- [MCPMA-016 — Mountain-Echo search](MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md)
- [MCPMA-018 — Growing pattern and method learning](MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md)
- [SPEC-013 — Dual-tree and Mountain-Echo interfaces](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md)
- [SPEC-014 — Control plane and method versioning](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md)
- [EX-015 — Incremental search lab](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md)
- [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md)

Links identify planned repository assets; their presence and integration should be checked before release.
