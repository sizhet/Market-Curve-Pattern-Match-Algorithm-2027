# SPEC-010 — Three-Phase Search Pipeline and FIU Interfaces

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification integrates SPEC-001 through SPEC-009 into a reproducible pattern-search pipeline. The pipeline localizes candidate occurrences, qualifies their anchor-based geometry, and evaluates structural correspondence and similarity. It returns evidence-bearing comparison records and explicit search coverage, not trading recommendations.

The principal design is a Mother Flow Intelligence Unit (FIU) composed of specialized Child FIUs. Each child has an independently versioned computational contract. The mother owns orchestration, resource allocation, dependency tracking and final publication. This is a proposed architecture, not a claim of demonstrated performance.

![Three-phase integration](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png)

## 2. Responsibility allocation

| Stage | Input | Responsibility | Output | Non-responsibility |
|---|---|---|---|---|
| Preparation | Curve snapshot | Extract VIPs, encode words, build index | Versioned event resources | Final matching |
| Phase 1 | Target and index | High-recall localization | Candidate windows and anchor hypotheses | Final similarity |
| Phase 2 | Candidate and target | Qualify anchor, construct frame, filter cheaply | Frame references and filter evidence | Full correspondence |
| Phase 3 | Compatible frames | Correspondence, pairwise scoring, qualification | Comparison record and residuals | Predictive effectiveness |
| Publication | Stage evidence | Commit results and coverage | Search result revision | Invent missing evidence |

Phase 1 uses adjacent references; Phase 2 establishes a common anchor reference; Phase 3 establishes correspondence-dependent references. Shared observations do not imply shared membership policies. The pipeline shall not require each stage to independently solve the complete matching problem.

## 3. Mother-Child FIU architecture

```text
MarketPatternSearchFIU (Mother)
  PreparationFIU (shared service)
  LocalizationFIU
    EventQualificationPlugin
    CandidateGeneration / MergeEngine
  GeometricFilteringFIU
    AnchorQualification
    FrameConstruction / HalfMagnitudeGate
  FineMatchingFIU
    Correspondence / PairwiseComparison / ScoringTree
  EvidencePublicationFIU
  ResidualRoutingFIU (bounded feedback)
```

The search mother can itself be a child of a broader MarketResearchFIU, alongside OrganizationalSearchFIU, MarketEvaluationFIU and MethodLearningFIU. This recursive composition does not require a distributed runtime for the MVP. A deterministic in-process implementation is sufficient.

Each FIU declares its accepted input types, required evidence, output types, method and settings versions, failure semantics, resource budget and dependencies. A replacement child must satisfy the same interface and semantic contract; interface compatibility alone does not establish equivalent results.

## 4. Three-plane organization

- **Control Plane:** resolves Perspectives, settings, method versions, thresholds, qualification gates, budgets and feedback policy.
- **Computational Plane:** executes the children and routes typed results. It must not silently modify the resolved policy.
- **Data and Evidence Plane:** stores immutable observation revisions, event words, CCC records, frames, correspondence, certificates, residuals and coverage records.

A run freezes its resolved settings and observation cutoff before execution. Any alternative Perspective or learned method creates a separately identified run or explicitly authorized sub-run. A mutable global configuration is not an acceptable source of historical reproducibility.

## 5. Search request and result contract

```json
{
  "request_id": "search-001",
  "target_refs": ["pattern-T@1"],
  "curve_snapshot_refs": ["curve-A@1"],
  "observation_cutoff": "2026-01-05T15:00:00Z",
  "search_domain_ref": "domain-A@1",
  "control_plane_ref": "search-policy@0.1.0",
  "resolved_settings_ref": "settings-001",
  "execution_mode": "deterministic_baseline"
}
```

The result includes run revision, request reference, qualified comparison references, rejected candidate evidence references, unresolved work references, coverage report, resource accounting and dependency manifest. A candidate is not an occurrence qualified against a target until the corresponding comparison has passed the final gates. Occurrence identity remains independent of comparison identity (SPEC-003).

The request is illustrative, not a finalized JSON Schema. Target revisions must have been available at the declared cutoff for point-in-time evaluation; retrospective discovery must be labeled separately.

## 6. Common FIU execution interface

```text
execute(inputRef, resolvedContract, executionContext)
  -> FIUResult

FIUResult:
  execution_status: COMPLETED | PARTIAL | FAILED | CANCELLED
  qualification: PASS | REJECT | UNRESOLVED | NOT_APPLICABLE
  output_refs, evidence_refs, residual_refs
  dependency_refs, coverage_ref, resource_usage
  method_ref, settings_ref, snapshot_ref
```

Execution status and qualification are orthogonal. A completed calculation may reject a candidate; a failed calculation is not evidence of mismatch. An invalid contract is a typed diagnostic, not a negative market observation. Retryable failures must be distinguishable from invalid inputs. All outputs must be attributable to their execution context.

## 7. Phase 1 integration

Invoke `localize(targetRevision, indexRevision, searchControlPlane)` as defined in SPEC-005. Preserve original and effective sequences, skipped member references, effective adjacent deltas, anchor hypotheses and candidate interval boundaries. Candidate generation must declare whether its index is exhaustive under the resolved contract or heuristic.

Dynamic filler qualification follows SPEC-006. A local filler decision does not authorize violating global skip budgets. Protected roles cannot be silently downgraded. Unknown evidence remains unresolved. The candidate handoff must retain sufficient original evidence for independent Phase 2 membership selection.

Overlapping candidate windows remain distinct unless the explicit identity policy identifies duplicates. Multiple anchor hypotheses may be routed separately under a declared budget; unexplored hypotheses are reported, not discarded as mismatches.

## 8. Phase 2 integration

For each candidate, qualify its anchor, select frame members, and construct the minimum sufficient frame summary using SPEC-007. Then call `qualifyFrame(targetFrameRef, candidateFrameRef, resolvedContract)` from SPEC-008.

A PASS forwards the candidate. A REJECT terminates it only if the certificate establishes a necessary condition of downstream acceptance, or an explicitly enabled and independently qualified heuristic policy permits exclusion. The latter is labeled heuristic and does not establish exhaustive final-match recall. In shadow mode, heuristic rejections are recorded but forwarded.

An UNDETERMINED result triggers bounded evidence recovery or bypass to Phase 3 if Phase 3 can legitimately resolve it. Otherwise it remains unresolved. A missing anchor cannot be bypassed into an algorithm requiring anchor-relative coordinates. No fabricated frame is permitted.

## 9. Phase 3 integration

Invoke `fineMatch(targetRevision, candidateRevision, matchingControlPlane)` under SPEC-009, with compatible frame references supplied through the execution context. Establish correspondence before pairwise comparison. The MVP uses L1 aligned matching; optional L2 bounded alignment requires its own contract. L3 general unaligned matching remains a research extension.

Use fixed nonnegative scoring weights, explicit missing-evidence bounds and mandatory gates. A verified veto or a conservative upper score bound below the threshold permits early rejection. A lower bound meeting the threshold permits acceptance only when all mandatory gates are satisfied. Market context and future outcomes are separate from morphological similarity.

Publish the correspondence, node scores or intervals, coverage, signed residuals, qualification and dependency references. A score is not a probability unless separately calibrated and validated.

## 10. Orchestration algorithm

```text
runSearch(request):
    cp = resolveAndFreeze(request.control_plane_ref, request)
    validateRequest(request, cp)
    resources = prepareOrReuse(request.snapshots, cp)
    for target in request.targets:
        candidates, coverage = localize(target, resources.index, cp.search)
        for candidate in candidates:
            if budgetExhausted():
                recordPending(candidate); continue
            frameResult = qualifyAndConstruct(target, candidate, cp.frame)
            if not frameResult.ready:
                routeOrRecord(frameResult); continue
            gate = qualifyFrame(frameResult.frames, cp.filter)
            if authorizedExclusion(gate, cp):
                recordRejection(gate); continue
            if gate.unresolved and not canResolveDownstream(gate, cp):
                routeOrRecord(gate); continue
            match = fineMatch(target, candidate, cp.matching)
            publishComparison(match)
            routeEligibleResiduals(match, cp.feedback)
        reconcileCoverage(target, coverage, pendingWork, certificates)
    return commitRunManifest()
```

This is orchestration pseudocode; adapters bind the precise signatures in earlier specifications. Feedback tasks are processed through a bounded work queue. Final coverage is reconciled only after authorized retries finish or are recorded as pending. Cancellation must preserve committed evidence and mark unfinished work.

## 11. Coverage and state transitions

A candidate moves through LOCALIZED, FRAME_READY, FILTER_EVALUATED and MATCH_EVALUATED, followed by QUALIFIED, REJECTED or UNRESOLVED. An authorized early exclusion can terminate before MATCH_EVALUATED. PENDING and FAILED describe execution, not structural qualification.

Maintain coverage separately for enumeration, filter decisions and final matching. COMPLETE_WITHIN_CONTRACT requires all required candidate starts and hypotheses to be enumerated or excluded with valid certificates, with no unfinished required work. PARTIAL_BUDGET, PARTIAL_HEURISTIC and UNRESOLVED_EVIDENCE may coexist as coverage reasons. A complete search under a restrictive contract does not establish completeness under a broader alignment contract.

The manifest records domain partitions, processed ranges, exclusion certificates, unresolved ranges and index versions. Empty qualified results must never be interpreted as absence of matching patterns when coverage is incomplete.

## 12. Shared resources and delta-aware reuse

| Resource | Typical consumers | Invalidation trigger |
|---|---|---|
| Raw observations | All stages | Data revision |
| Original VIP events | Localization, framing | Extraction dependency change |
| Effective sequence | Localization | Filler policy or role change |
| Adjacent prefix sums | Localization, framing | Member order or coordinate change |
| Frame summary | Filtering, matching | Anchor, membership or metric change |
| Correspondence | Fine matching | Frame or alignment contract change |
| Score tree evaluation | Publication, learning | Metric, weight or evidence change |

Cache keys include subject revisions, relevant resolved settings, method version, Perspective, coordinate contract and evidence cutoff. Reuse requires EXACT or explicitly justified CONDITIONAL qualification; GUIDANCE is not a substitute for computation. Threshold-only changes may reuse compatible descriptors but require new decisions. Historical records are immutable; invalidation prevents inappropriate current reuse rather than erasing history.

## 13. Residual feedback and bounded responsibility routing

| Residual | Responsible child | Permitted response |
|---|---|---|
| Missing observation | Preparation | Recover evidence available within cutoff |
| Recognition missing | Preparation | Local re-extraction |
| Perspective missing | Control Plane / preparation | Authorized alternative Perspective |
| Structural missing | Fine matching | Explicit gap or mismatch qualification |
| Anchor ambiguity | Geometric filtering | Evaluate permitted hypotheses |
| H collision | Fine matching | Compare detailed structure; retain learning evidence |

Unknown causes may generate competing hypotheses. Each feedback task carries affected interval, cause hypothesis, requested evidence, parent execution, remaining budget and dependency references. Use a visited key over subject, contract and evidence revision to avoid repeated identical work. Set maximum feedback depth and task count. If no new evidence is available, terminate as unresolved rather than loop.

A new evidence revision invalidates only affected downstream resources. A changed Perspective creates a distinct comparison contract. The original result remains auditable. Feedback must not access observations beyond the original cutoff in a historical replay.

## 14. Computational economics and method learning

For N initial candidate opportunities, average costs c1, c2, c3 and conditional forwarding fractions r1, r2, a simplified model is:

`C = N*c1 + N*r1*c2 + N*r1*r2*c3`.

For N=1,000,000, costs (1,8,100), and fractions (0.05,0.20), the modeled cost is 2,400,000 units versus 100,000,000 for direct fine matching of all opportunities. This is arithmetic, not measured speedup. Include preparation, index construction, caching, feedback, publication and memory costs in benchmarks. Compare equivalent search domains and qualification contracts.

If conditional true-match retention is 0.99, 0.98 and 0.97, overall retention is their product, 0.941094. This illustrates why upstream recall matters; no independence assumption is needed for conditional rates.

For two interchangeable filters with fixed costs and unchanged acceptance semantics, A before B costs `cA+rA*cB`; B before A costs `cB+rB*cA`. A is preferable when `cA*(1-rB) <= cB*(1-rA)`. Dependencies, correlated costs and differing evidence semantics may invalidate this simplified ordering rule.

Method learning is a separate proposal–execution–validation loop. It may propose new filters, thresholds, child methods or responsibility allocations. Compare against frozen baselines, enforce recall and cost constraints, and require independent validation before promotion. Do not self-modify an active run.

## 15. Canonical integration fixture

Use manually designated six-member frames, anchor index 5, identical time coordinates and compatible roles. These are not automatically confirmed VIP sequences; strict local-extrema extraction of the target confirms only interior indices 1–4 when cliffs are disabled (SPEC-002). For this integration fixture, inject successful localization evidence under a declared synthetic contract.

| Frame | Prices | H | Anchor-delta MAE |
|---|---|---:|---:|
| Target | 100,110,103,112,106,115 | 22/3 | 0 |
| Translation | 120,130,123,132,126,135 | 22/3 | 0 |
| Collision | 100,112,101,112,106,115 | 22/3 | 2/3 |
| Scaling | 200,220,206,224,212,230 | 44/3 | 22/3 |

With geometric scale 2, weights (0.2,0.6,0.2) for event, geometry and time, and threshold 0.85, translation scores 1 and passes; collision scores 0.8 and rejects. Scaling has H distance 22/3 and a root upper bound 0.4, allowing safe exclusion under this fixed scoring contract. A standalone H threshold of 2 is not automatically safe for every scoring contract. These fixture settings are not calibrated market defaults.

## 16. Acceptance tests and operational requirements

All tests below are proposed, not executed. Use deterministic fixtures and compare optimized execution against exhaustive reference execution where applicable.

| ID | Required test |
|---|---|
| A01 | Identical fixture passes all applicable stages |
| A02 | Translation preserves raw anchor-relative geometry |
| A03 | H collision forwards and fails fine matching at 0.85 |
| A04 | Scaling is safely excluded under the stated score bound |
| A05 | Threshold equality is not excluded by a strict upper-bound test |
| A06 | Invalid coordinate contract yields diagnostic, not mismatch |
| A07 | Missing anchor cannot enter anchor-dependent matching |
| A08 | Phase 1 filler remains available for independent framing |
| A09 | Effective adjacent deltas are reconstructed |
| A10 | Protected anchor is never silently skipped |
| A11 | Unknown evidence remains unresolved |
| A12 | Shadow heuristic rejection still forwards candidate |
| A13 | Enabled heuristic exclusion is explicitly labeled |
| A14 | Exhaustive and certified indexed results agree |
| A15 | Overlapping distinct candidates are retained |
| A16 | Duplicate execution is idempotent under stable identity |
| A17 | Budget exhaustion produces partial coverage |
| A18 | Failure and cancellation preserve committed evidence |
| A19 | Cache hit and fresh calculation agree under same contract |
| A20 | Changed weights invalidate score decisions, not raw data |
| A21 | Local re-extraction invalidates affected descendants |
| A22 | Feedback cycles terminate under declared budget |
| A23 | Alternative Perspective retains distinct provenance |
| A24 | Future evidence and future target versions are blocked in replay |
| A25 | Parallel execution agrees with deterministic serial baseline |
| A26 | Outcome data cannot affect morphological qualification |

Use stable output ordering, atomic publication or idempotent commits, and resource counters for each child. Parallel execution is optional; it must not silently change candidate coverage or tie-breaking. Report latency distributions, peak memory, cache hit rates, forwarded counts, unresolved counts and conditional recall separately.

## 17. Implementation roadmap and relay

Begin with serial deterministic execution, exhaustive localization, fixed frame policy, certified filtering and L1 scoring. Add index optimization only after equivalence tests; add bounded L2 matching, incremental resource reuse and feedback after the baseline is reproducible. Integrate multi-pattern/multi-curve orchestration and dual differential trees through SPEC-012 and SPEC-013. SPEC-011 owns market impact and effectiveness evaluation; SPEC-014 owns settings and method versioning.

Related assets: [MCPMA-010](../papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md), [MCPMA-019](../papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md), [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md), [EXT-007](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md). These links refer to planned repository assets and require release-time verification.

Open research includes optimal responsibility allocation, adaptive FIU composition, cross-run resource inheritance, bounded feedback economics and independent method promotion. No performance, predictive accuracy or production readiness is asserted.

> Assign each computational responsibility to a qualified unit, share evidence without conflating contracts, and evolve the flow through verified residual-driven method learning.
