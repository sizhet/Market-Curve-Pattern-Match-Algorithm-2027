# SPEC-014 — Control Plane Settings and Method Versioning

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification closes the control architecture of SPEC-001 through SPEC-013. It defines how computational responsibilities, perspectives, settings, methods, evidence dependencies and historical resources are selected, frozen, executed and evolved. It does not prescribe a universally optimal market model or claim that adaptive control has already improved market performance.

The normative terms MUST, SHOULD and MAY express proposed implementation requirements. Numerical settings in this document are illustrative fixtures, not calibrated production defaults.

The central design principle is to separate the stability of computational interfaces from the evolutionary freedom of methods behind those interfaces.

## 2. Three-plane organization

| Plane | Responsibility | Principal resources |
|---|---|---|
| Control Plane | Decide what, how, when and under which constraints to compute | Perspectives, Settings, method bindings, policies, budgets |
| Computational Plane | Execute qualified computational responsibilities | Mother and Child FIUs, search engines, plugins, scoring trees |
| Data and Evidence Plane | Preserve observations, derived resources and evidence | CCC, snapshots, comparison records, residuals, certificates |

A Control Plane revision MUST NOT silently modify raw observations or historical results. A computational unit MUST NOT change its active contract in response to a favorable outcome. Feedback MAY propose a new contract for a subsequent execution.

The Market Research Mother FIU delegates responsibilities to preparation, three-phase recognition, organizational search, market evaluation and method-learning units. Each Child FIU receives a resolved local contract and explicit references to shared resources. A parent contract constrains child contracts; it does not eliminate their independent computational semantics.

See [MCPMA-019](../papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md) and [SPEC-010](SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

## 3. Perspective as a computational contract

A Perspective is more than a display option. It specifies the subject, representation, granularity, reference system, metric family, admissible evidence and qualification semantics of a computation.

| Perspective family | Example responsibility |
|---|---|
| Observation | Price field, adjustment basis, calendar, sampling |
| Extraction | Peak, valley, cliff and filler recognition |
| Localization | Effective event language, adjacent delta, merge policy |
| Framing | Triggering anchor, membership, anchor delta, normalization |
| Matching | Correspondence, pairwise metrics, scoring tree |
| Evaluation | Outcome horizon, benchmark, execution and validation |
| Organization | Grouping, envelopes, refinement and aggregation |
| Learning | Proposal generation, controlled experiments and promotion |

Every Perspective MUST have a stable identifier and immutable revision. Compatibility MUST be evaluated by the requested responsibility rather than inferred from similar names. A price translation-invariant frame does not automatically imply a scale-invariant frame. A Phase 1 filler policy does not automatically define Phase 2 membership or Phase 3 correspondence.

The [Perspective Registry](../registry/PERSPECTIVE-REGISTRY.json) is the planned machine-readable catalog. Universal Type and Name (UTN) conventions SHOULD align identifiers across FIUs while preserving explicit semantic differences.

## 4. Settings hierarchy and closure

Settings are organized as a typed tree with explicit scopes. The proposed resolution order, from lowest to highest precedence, is:

1. Versioned project defaults.
2. Perspective-specific defaults.
3. Method-specific defaults within their declared namespace.
4. Parent FIU settings and authorized child overrides.
5. Task-specific authorized overrides.

Hard constraints, schema requirements, parent restrictions and evidence policies are enforced independently of precedence. A higher-precedence override cannot relax a hard constraint unless a new authorized policy revision explicitly permits it. Conflicting constraints MUST fail resolution; they MUST NOT be silently reconciled by arbitrary precedence.

Each setting has a type, unit where relevant, allowed range, scope, source, override permission and semantic dependency classification. Unknown keys, cyclic references, incompatible units and missing required values MUST produce a resolution error. Explicit null is allowed only where declared; it is not equivalent to an omitted value.

Settings Closure is achieved when all required references and values are resolved, validated and frozen. A closure record includes the effective settings, source trace, registry revisions, method bindings, constraints and canonical digest. The resolver MUST distinguish a complete settings closure from the availability of runtime evidence.

## 5. Illustrative control profile

The following YAML is a logical example, not a formal registry schema or an assertion that these values are optimal. Names MUST be reconciled with the final registry before implementation.

```yaml
profile_id: mcpma-research-baseline
profile_revision: '0.1.0'
observation:
  price_field: close
  coordinate_unit: price_unit
  gap_policy: split
localization:
  method: deterministic-merge@0.1.0
  qualification_mode: prequalified
  max_consecutive_skips: 2
  max_total_skips: 4
  max_skip_span_seconds: 120
  max_skipped_abs_path: 10.0
  adjacent_delta_gate: disabled
framing:
  anchor_policy: single_observed_qualified_anchor
  membership_policy: explicit_equal_weight_anchor_included
  normalization: raw_price
filtering:
  method: signed-anchor-mean@0.1.0
  tolerance: 2.0
  rejection_mode: shadow_heuristic
  unknown_policy: retain_and_route
matching:
  correspondence: aligned
  geometric_scale: 2.0
  root_weights: {event: 0.2, geometry: 0.6, temporal: 0.2}
  threshold: 0.85
  missing_policy: conservative_score_interval
organization:
  group_pruning: certified_only
  overlap_policy: retain
execution:
  feedback_max_depth: 2
  feedback_max_tasks: 16
  candidate_budget: null
learning:
  auto_promote: false
  independent_validation_required: true
```

The filter tolerance is a shadow heuristic unless a compatible downstream necessary-condition certificate is available. The certified score bound in SPEC-008 and SPEC-009 is a separate qualification mechanism. A null candidate budget means no configured candidate-count limit, not unlimited memory or runtime. Resource failures still produce explicit partial coverage.

## 6. Method registry and stable interfaces

A method is a versioned computational resource, not merely a parameter vector. It includes a responsibility, input/output contract, implementation identity, supported Perspectives, settings schema, preconditions, failure semantics, dependencies and evidence of qualification.

```yaml
method_id: deterministic-merge
revision: '0.1.0'
responsibility: event_sequence_localization
interface_revision: '1.0.0'
implementation_digest: null
status: PROPOSED
supported_perspectives: [event_sequence_localization]
settings_schema_ref: null
parent_method_refs: []
validation_refs: []
```

Null implementation and schema references in this design fixture indicate pending implementation. Such a method MUST NOT be activated for production execution. Registry records SHOULD also include ownership, provenance, reproducibility requirements, known limitations and resource estimates.

Stable interfaces permit replacement of a qualified method without rewriting the entire pipeline. The dynamic filler plugin is a concrete example: the merge engine remains stable while the qualification policy evolves. Interface compatibility does not establish semantic equivalence; replacement still requires qualification against the intended responsibility.

See [METHOD-REGISTRY.json](../registry/METHOD-REGISTRY.json) and [SPEC-006](SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md).

## 7. Identity, versioning and lineage

Separate the identities of the method, implementation, interface, settings profile, Perspective, evidence snapshot and execution. Each immutable revision receives a unique reference. Semantic versioning MAY communicate compatibility intentions but MUST NOT substitute for explicit compatibility tests.

A method lineage records parent revisions, differential changes, proposal rationale, development evidence, independent validation and promotion decisions. Multiple parents are permitted for composed methods; lineage MUST remain acyclic. A version change may preserve the same interface while changing qualification behavior.

Historical records MUST retain the exact revisions used at execution. An active alias MAY point to a new revision for future runs, but historical references MUST never resolve through a mutable alias. Rollback changes future selection; it does not erase the intervening history.

## 8. Resolved execution contract

A formal execution requires a frozen contract containing at least:

```text
ResolvedContract:
  contract_id, contract_digest, schema_revision
  task_ref, responsibility, perspective_refs
  method_refs, implementation_digests
  resolved_settings, settings_source_trace
  registry_snapshot_refs, observation_snapshot_ref
  observation_cutoff, decision_availability_policy
  metric_refs, qualification_policy_ref
  resource_budget, numerical_policy, random_seed_policy
  parent_contract_ref, dependency_refs
```

Canonical serialization MUST specify ordering, number representation, units and treatment of nulls. A digest identifies the serialized contract; it does not prove correctness or completeness. Evidence availability MUST be checked at the actual decision boundary. Reproducibility additionally requires implementation and environment identity, and deterministic execution or recorded stochastic conditions.

A retry under the same contract is a new execution attempt, not a new method revision. A changed semantic setting requires a new contract. A budget-only change may preserve mathematical semantics while changing coverage; it still requires a distinct execution contract.

## 9. Cross-phase responsibility constraints

| Phase | Required control boundary |
|---|---|
| Preparation | Observation snapshot, extraction and encoding contracts |
| Phase 1 | Search language, filler qualification, admissible starts, skip budgets |
| Phase 2 | Qualified anchor, explicit membership, metric and filter certificate |
| Phase 3 | Correspondence, fixed scales, tree weights, mandatory gates |
| Evaluation | Decision-time evidence, outcome horizon, benchmark, execution policy |
| Mountain-Echo | Compatible envelopes, covered region, pruning proof, frontier |

Progressive Reference Formation means that a downstream unit may consume a qualified reference produced upstream. Settings Closure freezes the rule for obtaining that reference, not the future runtime value itself. A missing anchor remains unresolved; the resolver MUST NOT invent one.

An execution failure, unresolved evidence and a verified rejection are distinct states. The Control Plane MUST preserve these distinctions in coverage reporting. Budget exhaustion cannot be converted into a negative match result.

## 10. Computational dependencies and delta-aware invalidation

Maintain a dependency graph from observations, settings and methods to derived CCC, frames, comparisons, outcomes, summaries and certificates. Edges SHOULD distinguish value, membership, qualification, coverage and provenance dependencies.

For a changed resource set D, the conservative invalidation set is the reachable dependent closure of D. More selective invalidation is allowed only with an explicit dependency proof. Affected resources receive new revisions or an invalidation marker; original records remain immutable.

| Change | Typical affected resources |
|---|---|
| Extraction prominence | VIP sets, words, indexes, dependent frames and comparisons |
| Filler policy | Effective words, merge candidates and dependent anchor hypotheses |
| Anchor membership | Frame, H, correspondence and dependent scores |
| H tolerance | H-gate decisions and affected coverage certificates; not raw H values |
| Root weights | Aggregation, root decisions and score-bound certificates; not unchanged leaf metrics |
| Outcome horizon | Outcome records and evaluation reports; not morphology |
| Group membership | Group summaries, affected ancestor envelopes and exclusion certificates |
| Execution budget | Coverage and unfinished frontier; not completed compatible leaf arithmetic |

This table describes typical dependencies, not an exhaustive invalidation rule. For example, changing filler policy can alter the candidate universe, so unchanged frame values alone do not establish complete search reuse.

## 11. Conditional inheritance and reuse

Historical resources receive one of four reuse qualifications:

- EXACT: the relevant semantic dependencies and evidence identity are compatible.
- CONDITIONAL: reuse is permitted after specified checks or transformations.
- GUIDANCE: historical evidence may guide a new computation but cannot certify its result.
- INVALID: the requested use is incompatible or lacks necessary provenance.

The decision is relative to a requested responsibility. A historical leaf score may be EXACT for aggregation while its old root qualification is INVALID under new weights. A historical pattern may be GUIDANCE for a new market regime without carrying predictive qualification.

A reuse decision MUST record the resource revision, requested contract, dependency comparison, required conditions and evidence. Unknown compatibility MUST NOT be treated as EXACT. Conditional reuse MUST discharge its conditions before publication as qualified evidence.

This operationalizes conditional inheritance in NCII and historical computation reuse in MCPMA-017 without assuming that similarity implies inheritance.

## 12. Canonical control-delta example

Use the manually designated six-member frames T = [100,110,103,112,106,115] and C = [100,112,101,112,106,115], with the last member as anchor. These are synthetic frame fixtures, not automatically confirmed VIP sequences.

Both have H = 22/3. Under fixed aligned correspondence, the anchor-delta absolute errors are [0,2,2,0,0,0], giving mean absolute error 2/3. With geometric scale 2, geometric score is 2/3. Assume event and temporal scores are both 1 and all mandatory gates are satisfied.

| Contract revision | Event / geometry / temporal weights | Threshold | Root score | Decision |
|---|---|---|---|---|
| A | 0.2 / 0.6 / 0.2 | 0.85 | 0.80 | REJECT |
| B | 0.3 / 0.4 / 0.3 | 0.85 | 0.866666... | PASS |
| C | 0.3 / 0.4 / 0.3 | 0.90 | 0.866666... | REJECT |

A to B reuses compatible correspondence and leaf scores, but recomputes root aggregation and qualification. B to C reuses the root score and recomputes qualification. Both transitions invalidate any affected downstream score-bound pruning certificates until requalified. Neither transition changes the original H or the market observations.

Changing a threshold after inspecting outcomes is a method-selection activity, not independent validation. The example demonstrates dependency semantics only; it does not justify selecting B for trading.

## 13. Method learning and controlled proliferation

Separate method proposal, execution and validation. Proposals MAY originate from residual analysis, human research, LLM-assisted exploration, historical imitation or alternative organizational structures. Proposal evidence is not validation evidence.

The lifecycle is PROPOSED -> DEVELOPMENT_QUALIFIED -> INDEPENDENTLY_VALIDATED -> ACTIVE -> RETIRED. Failed or rejected proposals retain their evidence and reason; a revised proposal receives a new revision. Promotion requires an authorized decision and a declared scope. The MVP uses human approval rather than automatic production promotion.

A learning contract defines allowed changes, proposal budget, maximum branch depth, baseline, evaluation metrics, evidence split, complexity penalty and promotion gates. A possible objective is to minimize measured lifecycle cost plus a complexity penalty subject to predeclared recall, correctness and coverage constraints. Market effectiveness requires separate chronological validation under SPEC-011.

Computational responsibility learning MAY optimize filter ordering only where dependencies and qualification semantics permit it. For fixed costs and order-independent filter decisions, A before B is cheaper when c_A(1-r_B) <= c_B(1-r_A), with r denoting the initial-population pass fraction of the first filter. Actual workload costs, correlations and conditional execution behavior require measurement. No optimization may move anchor-dependent framing before the required anchor evidence exists.

## 14. Governance, audit and bounded feedback

Every formal run MUST publish an audit record with contract, input and output revisions, execution status, coverage, resource usage, residuals and decision evidence. Sensitive or licensed market data SHOULD be referenced under appropriate access controls rather than copied indiscriminately into public research assets.

Residual feedback MUST have bounded depth and task budgets, dependency-aware cycle detection and a remaining frontier. A feedback task may recover evidence or propose a new method; it MUST NOT silently alter the frozen contract. A new semantic method requires a new run or explicitly versioned sub-experiment.

Promotion gates SHOULD include deterministic fixtures, exhaustive-reference equivalence where applicable, missing-evidence handling, point-in-time tests, independent performance evaluation, and rollback readiness. A locked test set used for method revision becomes development evidence. A fresh independent test is required for the revised method.

## 15. Engineering interfaces

```text
resolveSettings(taskRef, profileRef, registrySnapshot, overrides)
  -> ResolvedContract | InvalidContract

registerMethod(methodDraft, provenance, parentRefs)
  -> MethodRevision | InvalidContract

validateContract(contractRef, responsibility)
  -> ContractValidationReport

qualifyReuse(resourceRef, requestedContract)
  -> ReuseDecision

computeAffectedResources(changeSet, dependencyGraph)
  -> InvalidationPlan

proposeMethodRevision(parentRefs, residualRefs, learningContract)
  -> MethodCandidates + ProposalEvidence

promoteMethod(methodRef, validationRefs, authorization)
  -> PromotionDecision + RegistryRevision
```

Registry publication and activation SHOULD be atomic. Concurrent executions pin immutable revisions. Promotion affects future resolutions only. Failed publication MUST leave the previously active registry intact. These interfaces are proposed logical contracts, not implemented APIs.

## 16. Acceptance tests

The following are planned tests, not completed test results.

| ID | Required behavior |
|---|---|
| A01 | Resolve identical inputs to identical canonical settings and digest. |
| A02 | Preserve source trace for every effective setting. |
| A03 | Apply authorized precedence deterministically. |
| A04 | Reject an override that violates a hard parent constraint. |
| A05 | Reject unknown keys and incompatible types or units. |
| A06 | Reject missing required values and cyclic references. |
| A07 | Distinguish explicit null from omission. |
| A08 | Freeze registry and method revisions throughout execution. |
| A09 | Reject activation of a method without required implementation identity. |
| A10 | Reject incompatible interface or Perspective binding. |
| A11 | Keep filler qualification separate from frame membership. |
| A12 | Resolve anchor rules without inventing runtime anchor evidence. |
| A13 | Preserve point-in-time evidence boundaries. |
| A14 | Reproduce canonical scores A, B and C in Section 12. |
| A15 | Reuse leaf metrics after a root-weight change when compatible. |
| A16 | Requalify root decisions after threshold changes. |
| A17 | Invalidate affected pruning certificates after semantic changes. |
| A18 | Recompute dependent resources after extraction changes. |
| A19 | Preserve morphology after an outcome-only horizon change. |
| A20 | Invalidate group summaries after membership changes. |
| A21 | Distinguish EXACT, CONDITIONAL, GUIDANCE and INVALID reuse. |
| A22 | Require conditional reuse checks before qualified publication. |
| A23 | Preserve partial coverage after budget exhaustion. |
| A24 | Terminate feedback under depth, task and cycle constraints. |
| A25 | Preserve immutable history after rollback. |
| A26 | Reject cyclic method lineage. |
| A27 | Prevent promotion based solely on development evidence. |
| A28 | Require fresh independent evidence after test-driven revision. |
| A29 | Keep concurrent runs pinned to their original registry revisions. |
| A30 | Match full recomputation after dependency-aware incremental updates. |
| A31 | Preserve the active registry after failed atomic promotion. |
| A32 | Reject unqualified reordering of dependent computational stages. |

## 17. Implementation roadmap and research outlook

MVP-0 uses manually defined immutable profiles and deterministic methods. MVP-1 adds typed resolution, source traces and registry validation. MVP-2 adds dependency tracking and conditional reuse. MVP-3 introduces bounded method proposals and controlled comparative execution. MVP-4 investigates adaptive control and organizational method learning under independent validation. These are control-plane maturity stages, not replacements for the project-wide MVP roadmap.

Related assets: [Control Plane Defaults](../registry/CONTROL-PLANE-DEFAULTS.json), [Metric Registry](../registry/METRIC-REGISTRY.json), [SPEC-013](SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EXT-007](../extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md), and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md). Planned visual references: [Fig-007](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png), [Fig-012](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png), [Fig-021](../figures/Fig-021-From-Pattern-Search-to-Growing-Method-Intelligence.png).

Open research includes learned Settings topology, cross-Perspective inheritance, automated compatibility proofs, distributed registry consistency and controlled autonomous promotion. The comparative advantage of these mechanisms remains a testable hypothesis. No market-calibrated defaults, production implementation or benchmark results are asserted here.

> Freeze the computational contract for execution, preserve the evidence and lineage of every method, and evolve computational control only through qualified, independently validated changes.

The Control Plane should eventually learn how to organize computational responsibilities, not merely how to tune their parameters. This is the proposed transition from fixed computational control to growing structural method intelligence.
