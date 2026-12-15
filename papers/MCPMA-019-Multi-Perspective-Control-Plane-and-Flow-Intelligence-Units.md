# MCPMA-019 — Multi-Perspective Control Plane and Flow Intelligence Units

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research proposal and engineering design; empirical validation pending.

## 1. Abstract

MCPMA separates symbolic localization, anchor-dependent geometric filtering, structural qualification, and independent market evaluation. This paper organizes these responsibilities through a multi-perspective Control Plane and recursively composable Flow Intelligence Units (FIUs). Stable computational engines expose explicit interfaces; replaceable qualification plugins implement specialized decisions; versioned settings define the applicable perspective and evidence requirements. The architecture additionally supports historical computation reuse, dual differential trees, Mountain-Echo search, and independently qualified method evolution. The central hypothesis is that intelligence can grow through improved organization of computational responsibilities as well as through improved individual algorithms. This is an engineering hypothesis, not a demonstrated performance or investment claim.

## 2. Motivation and scope

A single market curve can be represented as a raw price series, a VIP sequence, an anchor-relative frame, a structural correspondence graph, or a sequence of market outcomes. Each representation answers a different question. Requiring one representation or one algorithm to solve every question creates unnecessary coupling.

MCPMA-004 establishes reference decoupling; MCPMA-010 establishes the three-phase cascade; MCPMA-017 establishes dependency-aware reuse; MCPMA-018 establishes the proposed learning loop. This paper supplies their common orchestration contract. The initial scope is aligned and bounded near-aligned market curve matching. General unaligned time-series intelligence, autonomous policy generation, and distributed execution remain extensions.

## 3. Three logical planes

| Plane | Responsibility | Typical resources |
|---|---|---|
| Data and Evidence Plane | Preserve observations and derived evidence | Prices, VIP CCC, frames, correspondences, outcomes, provenance |
| Computational Plane | Execute qualified methods | Merge search, H filtering, scoring trees, Mountain-Echo, evaluation |
| Control Plane | Select and constrain computation | Perspectives, settings, method versions, budgets, routing and qualification policies |

These are logical responsibilities rather than mandatory deployment tiers. The Control Plane may be implemented initially as immutable configuration objects and a deterministic orchestrator. It must not silently alter observations or manufacture evidence. A control decision is itself an auditable record.

## 4. Perspective as a computational contract

A Perspective specifies the purpose, representation, reference system, granularity, applicable domain, and qualification semantics of a computation. A Perspective is more than a display option. Changing it can change the set of valid VIPs, the meaning of a distance, or the scope of a result.

| Perspective | Reference or organization | Purpose |
|---|---|---|
| Event sequence | Adjacent effective VIP | Generic localization |
| Geometric frame | Triggering anchor | Low-cost qualification |
| Structural matching | Explicit correspondence | Fine morphological comparison |
| Market outcome | Decision-eligible entry and horizon | Outcome measurement |
| Event context | Point-in-time event evidence | Conditional comparison |
| Organizational | Pattern, curve, occurrence, event or method | Grouping and reuse |

A Perspective identifier and version accompany every derived result. Two results are comparable only under compatible contracts or an explicitly qualified transformation. Multiple perspectives may coexist without requiring a universal scalar score.

## 5. Control Plane structure and settings closure

A run resolves its settings before execution. The following illustrative YAML is not a normative registry entry:

```yaml
run_policy: mcpma-aligned-demo@1
perspective_versions:
  extraction: vip-fixed@1
  localization: adjacent-delta@1
  framing: anchor-delta@1
  matching: aligned-morphology@1
methods:
  localization: merge-search@1
  filler: protected-anchor-policy@1
  framing: signed-half-magnitude@1
  matching: weighted-tree@1
settings:
  include_anchor_in_frame: true
  half_magnitude_tolerance: 2.0
  morphology_threshold: 0.85
  unresolved_policy: retain_and_route
  max_refinement_calls: 100
  market_outcomes_available_to_matching: false
```

Resolve settings in a documented order: schema defaults, perspective defaults, method requirements, approved task overrides, then validation of the resulting closure. Mandatory method preconditions and evidence safeguards cannot be overridden by a task preference. Reject incompatible units, missing versions, cyclic dependencies, or contradictory settings. Persist the resolved configuration and its digest; do not rely on mutable defaults during a running task.

The numerical settings above are examples only. SPEC-014 and the Control Plane registry are intended to define the eventual canonical configuration.

## 6. Stable engines and learnable qualification plugins

The event merge engine illustrates the separation between a stable computational mechanism and an evolving qualification method.

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

For an MVP, this predicate is deterministic under a frozen context. A richer implementation returns the effective role, reason, confidence, evidence references, and policy version. It cannot downgrade a protected anchor. Filler budgets constrain consecutive skipped words, total skipped words, time span, and accumulated magnitude. Original VIP records remain unchanged.

Prequalification of event words avoids the ambiguity of deciding only after a mismatch. Effective adjacent deltas are recomputed across retained members. Phase 1 filler status does not automatically remove a member from the Phase 2 frame or Phase 3 correspondence.

The general engineering pattern is:

**Stable Engine + Learnable Qualification Plugin + Evolving Control Plane.**

This pattern can be applied to frame filters, scoring nodes, group envelopes, and reuse qualification. A plugin must satisfy the engine's semantic contract, not merely its type signature. A heuristic plugin cannot acquire certified-exclusion authority by returning the same Boolean value as a mathematically safe filter.

## 7. Flow Intelligence Unit contract

An FIU is a computational responsibility with a declared input, output, method, settings, dependencies, and qualification boundary. An FIU may be elementary or recursively composed. Its internal implementation may evolve while its external contract remains stable.

```text
FIUContract:
  unit_id, contract_version
  input_schema, output_schema
  perspective_id, perspective_version
  method_id, method_version
  required_evidence, preconditions
  settings_schema, dependency_manifest
  allowed_result_states, resource_budget
  validation_requirements

FIUResult:
  run_id, unit_id, input_refs, output_refs
  status, evidence_refs, residual_refs
  coverage, cost_observations
  resolved_settings_digest, dependency_versions
  observation_cutoff, decision_available_time
```

The contract separates successful execution from successful qualification. A method may execute correctly and return REJECT or UNRESOLVED. Infrastructure failures, budget exhaustion, and missing evidence are not negative market observations.

## 8. Recursive FIU organization

The proposed root FIU is a market research workflow, not a single trading signal generator.

```text
MarketResearchFIU
  CurvePreparationFIU
    VIPExtractionFIU
    EventEncodingFIU
    IndexMaintenanceFIU
  PatternSearchFIU
    EventLocalizationFIU
    AnchorFrameFIU
    GeometricFilteringFIU
    StructuralMatchingFIU
  OrganizationalSearchFIU
    DualTreeMaintenanceFIU
    MountainEchoFIU
  MarketEvaluationFIU
    ImpactMeasurementFIU
    EffectivenessValidationFIU
    EventContextComparisonFIU
  MethodLearningFIU
    ProposalFIU
    ExecutionFIU
    ValidationFIU
```

This hierarchy expresses responsibility, not necessarily a serial call sequence. OrganizationalSearchFIU may schedule PatternSearchFIU for surviving leaf pairs. Shared evidence and intermediate resources are referenced rather than copied. The actual execution dependency graph must be acyclic for a frozen run; feedback produces a new run or method generation.

See the planned architecture illustration in [Fig-001](../figures/Fig-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.png) and the integration view in [Fig-012](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png).

## 9. Three-phase orchestration and progressive reference formation

Phase 1 locates candidates using adjacent-delta event language. Its output includes candidate intervals and anchor hypotheses. Phase 2 qualifies the anchor and constructs the anchor-relative frame. Phase 3 establishes correspondence and performs fine matching. The reference required downstream is progressively established by upstream computation.

```text
search(target, curve, policy, snapshot):
    cp = resolve_and_freeze(policy, snapshot)
    candidates = localize(target, curve.index, cp.search)
    for candidate in candidates:
        frame = qualifyFrame(target, candidate, cp.frame)
        if frame.certified_exclusion:
            record_exclusion(frame)
            continue
        if frame.unresolved:
            route_or_retain(candidate, frame.residual, cp)
            continue
        result = fineMatch(target, candidate, cp.matching)
        persist(result)
        if result.qualified:
            enqueue_independent_outcome_measurement(result)
    return coverage_and_results()
```

A heuristic rejection policy may be enabled only in an explicitly approximate search mode with measured recall loss. In exact mode, uncertified exclusions cannot remove candidates. Unresolved candidates must remain visible in coverage accounting. The orchestrator never treats a partial search as exhaustive.

## 10. Residual-driven responsibility routing

A downstream FIU may discover evidence that an upstream FIU is better equipped to obtain. The residual is a typed request, not an unrestricted instruction to repeat the pipeline.

| Residual | Responsible FIU | Permitted response |
|---|---|---|
| Missing observation | Data acquisition | Retrieve evidence or mark unavailable |
| Recognition missing VIP | VIP extraction | Re-extract a bounded interval |
| Perspective mismatch | Perspective controller | Run an approved alternative perspective |
| Structural missing VIP | Correspondence | Record gap or partial alignment |
| Uncertain group envelope | Tree maintenance | Refresh summary or refine |
| Outcome inconsistency | Market evaluation | Compare conditions and propose hypotheses |

A routing record carries the affected interval, reason, evidence references, permitted method, budget, and parent run. Repeated requests with identical inputs and settings are deduplicated. A finite refinement budget prevents unbounded recursion. If the budget is exhausted, preserve UNRESOLVED rather than inventing a decision. This is the concrete meaning of downstream residual discovery and upstream responsibility supplementation.

## 11. Multi-perspective qualification and mathematical boundaries

For a fixed VIP membership and anchor a, define H = y_a - mean(y_i). The Phase 2 comparison uses compatible units and conventions. Phase 3 may use a weighted score Q = sum(w_j q_j), with nonnegative weights summing to one and component scores in [0,1]. Missing components produce an interval, not an automatically renormalized score.

If observed components have weighted sum L and total observed weight c, then Q lies in [L, L+1-c]. A mandatory threshold theta permits rejection when the upper bound is strictly below theta and qualification when the lower bound is at least theta and all mandatory gates hold. Otherwise, retain uncertainty.

A group envelope can safely exclude a group pair only if its bound is conservative and the tested condition is necessary for final qualification. Representative values and learned confidence scores may prioritize calls but cannot substitute for such a proof. See MCPMA-008, MCPMA-009, and MCPMA-016.

## 12. Canonical walkthrough

Use the established synthetic target T = [100,110,103,112,106,115] and collision candidate C = [100,112,101,112,106,115]. Assume compatible event roles, identical observation times, fixed one-to-one alignment, and an anchor at the final member. Both sums are 646, both anchors are 115, and both H values are 22/3.

The localization FIU supplies the candidate; the frame FIU cannot distinguish the pair using H alone. The structural matching FIU observes absolute anchor-relative differences [0,2,2,0,0,0], giving mean absolute error 2/3. With a common geometric scale of 2, geometric score is 2/3. If event and temporal scores are both 1 and weights are 0.2, 0.6, 0.2 respectively, Q = 0.8. A threshold of 0.85 rejects this candidate; 0.75 qualifies it, subject to mandatory gates.

These are illustrative settings, not learned defaults. The Control Plane preserves both method versions and threshold choices. A threshold-only change can reuse compatible component scores, but must revisit any earlier exclusions that no longer hold. No market outcome is inferred from either decision.

## 13. Historical reuse and control-plane deltas

A reusable resource is keyed by its actual dependencies, including data snapshot, method, perspective, relevant settings, and input evidence. Avoid keying every resource by the entire run configuration when a narrower dependency manifest is sufficient.

| Control delta | Reusable resource | Required action |
|---|---|---|
| H threshold | Compatible H values | Requalify; revisit invalidated pruning |
| Scoring weights | Compatible component scores | Reaggregate and reconsider bounds |
| Filler policy | Original VIP CCC | Rebuild affected effective sequences |
| VIP extraction perspective | Raw observations | Re-extract and invalidate descendants |
| Outcome horizon | Morphology results | Recompute eligible outcomes |

Use immutable snapshots and explicit invalidation propagation. A stale group envelope cannot certify exclusion after a membership change. An exact-reuse claim requires equivalence of the relevant dependencies; conditional reuse requires a qualified transformation. Guidance-only evidence may influence ordering but not replace required computation. This connects FIU resource sharing with NCII inheritance boundaries and MCPMA-017.

## 14. Computational economics of orchestration

Let a policy pi select methods, ordering, and refinement decisions. A proposed objective is to minimize expected lifecycle cost C(pi), including preparation, calls, leaf comparisons, validation, storage, maintenance, and learning, subject to declared recall, precision, coverage, latency, and evidence constraints. Exact mode additionally requires preservation of the reference result set.

For two mandatory filters A and B with constant per-candidate costs c_A and c_B and marginal pass rates r_A and r_B on the same incoming population, the expected per-candidate costs are c_A+r_A*c_B and c_B+r_B*c_A. A-first is cheaper when c_A*(1-r_B) <= c_B*(1-r_A). This comparison assumes equivalent final decisions, no side effects, and no prerequisite dependency. With positive rejection rates, it favors smaller cost per expected rejection. More general cascades require conditional rates and measured dependencies.

Reference availability can forbid a seemingly cheaper order: anchor-relative framing cannot precede anchor discovery in the proposed pipeline unless a separate method supplies valid anchors. Optimization must respect semantic dependencies before optimizing cost.

## 15. Dual-level method intelligence and controlled evolution

Level 1 FIUs execute current methods. Level 2 FIUs learn methods and their organization. The latter are separated into proposal, execution, and validation responsibilities.

A proposal may modify a filler policy, add a dispersion descriptor, change a tree grouping strategy, or introduce a new routing policy. It records parent versions, changed settings, targeted residuals, expected benefit, risks, and test plan. Execution compares parent and candidate on controlled development evidence. Validation uses frozen methods and independent evidence. Promotion requires predeclared quality and cost criteria, provenance, and rollback capability.

The Control Plane must not allow a proposal generator to promote its own method merely because development scores improve. Reusing a held-out dataset for tuning consumes its independence. LLM-assisted proposals are a future option; generated code or policy is untrusted until checked and qualified. A human-reviewed promotion gate is recommended for v0.1.0.

This design connects MET, DGML-IFL, FIU, GSTFI, NCII and EFI at the level of proposed engineering interfaces. It does not establish that these research frameworks have already been implemented or empirically validated together.

## 16. MVP implementation and acceptance tests

Start with one process, deterministic scheduling, immutable settings, explicit FIU contracts, and a small synthetic dataset. Add a persistent evidence store, dependency-aware reuse, and dual-tree traversal only after the basic cascade is correct. Add adaptive policies after independent benchmark infrastructure exists.

| Test | Acceptance condition |
|---|---|
| Configuration closure | Conflicting settings fail before execution |
| Replay | Same frozen inputs and methods reproduce decisions within declared numerical tolerance |
| Reference contract | Missing anchor prevents definitive anchor-frame qualification |
| Filler protection | Protected anchor cannot be downgraded |
| Evidence preservation | Original VIP records remain unchanged |
| Exact pruning | Qualified results agree with exhaustive reference search |
| Uncertainty | Missing evidence and budget exhaustion remain distinguishable from rejection |
| Routing | Bounded local recomputation terminates and retains provenance |
| Cache invalidation | Incremental output agrees with full recomputation after relevant changes |
| Group maintenance | Stale envelopes cannot certify exclusions |
| Temporal integrity | Future outcomes cannot enter morphology qualification |
| Method promotion | Candidate cannot bypass independent validation and rollback registration |

Report runtime, memory, index construction, maintenance cost, group calls, leaf comparisons, recall, precision, unresolved coverage, and reproducibility separately. Compare a fixed cascade, shared-resource cascade, and dual-tree orchestration on identical tasks. Real-market predictive and economic validation remain separate experiments.

## 17. Conclusion and relay directions

MCPMA offers a concrete setting in which the organization of intelligence can itself become a learnable object. A stable engine need not contain every specialized decision; a plugin need not control the whole workflow; a Control Plane need not perform the underlying computation. Their cooperation is mediated by explicit, evidence-bearing FIU contracts.

Future work includes learned filter ordering, adaptive perspective selection, distributed in-situ execution, cross-FIU resource promotion, and generational method inheritance. Each direction requires its own validation protocol and failure analysis. The proposed architecture favors controlled growth over unrestricted method proliferation.

**Research principle:** Stable interfaces make computational responsibilities composable; qualified methods make them evolvable; evidence makes their cooperation accountable.

### Repository navigation

- [MCPMA-004 — Reference Decoupling](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-006 — Dynamic Filler Qualification](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
- [MCPMA-010 — Three-Phase Integration](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [MCPMA-017 — Historical Computation Reuse](MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md)
- [MCPMA-018 — Growing Pattern and Method Learning](MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md)
- [SPEC-010 — Three-Phase Pipeline and FIU Interfaces](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md)
- [SPEC-014 — Control Plane Settings and Method Versioning](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md)
- [EXT-007 — Learning Filtering Methods and Responsibility Allocation](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md)
- [Next: MCPMA-020 — Engineering Synthesis and Research Outlook](MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md)

Related research repositories: [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units), [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), and [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence). These are conceptual research connections, not empirical performance evidence.

Repository links refer to the planned v0.1.0 layout; companion assets may still be under preparation.
