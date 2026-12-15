# SPEC-012 — Multi-Pattern, Multi-Curve, and Event Interference

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Proposed engineering specification  
**Evidence status:** Mathematical identities and synthetic fixtures; implementation and empirical validation pending.

## 1. Purpose and scope

Extend the three-phase search FIU from a single target–curve pair to a many-to-many research workload. Preserve the independence of morphology, context, outcome and economic qualification while enabling shared computation, recursive organization and conditional pattern evolution.

The MVP SHALL support fixed registered patterns, multiple versioned curves, deterministic search contracts, sparse comparison records and explicit event-context cohorts. It SHALL NOT infer causal effects from observational contrasts or claim that a discovered branch is profitable. SHALL denotes a proposed acceptance requirement, not an implemented feature.

Related papers: [MCPMA-013](../papers/MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md), [MCPMA-014](../papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md).

## 2. Many-to-many computational model

Let P be a set of target pattern revisions and C a set of curve revisions. Each pair (p,c) defines a search task under a resolved contract K. A task may produce zero, one or many candidate occurrences. Each occurrence may match multiple patterns. Therefore the authoritative representation is a sparse relation, not a single-label classification tree.

Define R = {(p,c,o,k,e)} where o is an occurrence revision, k a contract revision and e a comparison evidence reference. Preserve overlapping windows and competing anchor hypotheses unless an explicit deduplication policy establishes equivalence. A rejected candidate remains a comparison record, not a qualified occurrence.

An absent relation is not proof of no match: it may represent an unsearched pair, incomplete coverage, unresolved evidence or a completed search with no qualifying occurrence. Maintain a separate task coverage ledger, including tasks yielding zero results.

## 3. Identity and data contracts

Use immutable revision references for patterns, curves, occurrences, events, methods, settings and snapshots. The logical comparison key includes pattern revision, occurrence revision, resolved contract and observation snapshot. An occurrence key includes curve revision, half-open interval, anchor hypothesis and extraction contract. Repeated execution with identical inputs SHALL be idempotent at the logical result level; execution attempts retain distinct audit identifiers.

Example record (illustrative, not a formal JSON Schema):

```json
{
  "comparison_id": "cmp-001",
  "pattern_ref": "pattern-A@1",
  "curve_ref": "curve-X@3",
  "occurrence_ref": "occ-X-001@1",
  "contract_ref": "search-contract@1",
  "snapshot_ref": "snapshot-001",
  "morphology": {"status": "PASS", "score": 0.91},
  "context_ref": "context-001@1",
  "outcome_refs": ["outcome-001@1"],
  "evidence_refs": ["comparison-evidence-001"],
  "dependency_refs": ["frame-X-001@1", "pattern-frame-A@1"]
}
```

Context and outcome revisions SHALL be independently addressable. Updating an outcome must not overwrite a historical morphology decision.

## 4. Multi-perspective organizational views

| View | Root | Typical children | Responsibility |
|---|---|---|---|
| Pattern-centric | Pattern revision | Curves, occurrences | Search distribution and effectiveness |
| Curve-centric | Curve revision | Patterns, occurrences | Market structure inventory |
| Occurrence-centric | Occurrence revision | Competing patterns | Multi-label comparison |
| Event-centric | Event or context cohort | Occurrences, patterns | Conditional interference research |
| Method-centric | Method revision | Tasks, residual classes | Method evaluation and evolution |

Views reference the same underlying evidence. They SHALL NOT independently duplicate or mutate authoritative comparison records. Each view declares its grouping key, membership rule, snapshot, aggregation metric and missing-evidence policy. A record may appear in multiple views; cross-view totals must deduplicate by the declared analytical unit.

![Multi-pattern and multi-curve organization](../figures/Fig-014-Multi-Pattern-and-Multi-Curve-Organization.png)

## 5. Scoring tree of scoring trees

A comparison-level tree follows SPEC-009. Higher-level trees organize comparison references and cohort summaries. Distinguish three aggregation semantics:

- Morphological qualification: scores and mandatory gates for an individual comparison.
- Search organization: counts, coverage, best scores and distributions across comparisons.
- Market evaluation: outcome distributions, uncertainty and benchmark-relative measures over a defined cohort.

A higher-level mean is not automatically a similarity score or probability. For a declared nonnegative weighting policy, A = sum(w_i q_i)/sum(w_i), provided the denominator is positive and all included scores have compatible semantics. Unknown values require explicit coverage or bounds; never silently renormalize away required evidence. Do not average incompatible scales or combine returns and morphology into an unexplained scalar.

For overlapping occurrences, declare whether the unit is a comparison, unique occurrence, asset-time cluster or executable trade. Portfolio accounting remains a separate responsibility under SPEC-011.

## 6. Shared preparation and execution planning

Resolve the task universe before execution. Group tasks by compatible curve preparation contracts. Share observation snapshots, VIP extraction, original event sequences, adjacent deltas and indexes when their dependencies match. Target-dependent filler qualification, anchor binding and frame membership may require separate derived views.

```text
for each compatible preparation group:
    prepare each curve revision once
    for each registered target and eligible curve:
        execute three-phase search under frozen contract
        publish comparison evidence and task coverage
        attach context using point-in-time evidence
        schedule outcome measurement when mature
materialize requested organizational views
```

Cache keys include method, settings, perspective, snapshot and all relevant dependency revisions. A matching identifier alone is insufficient for reuse. Parallel execution may change scheduling, but not the deterministic baseline result set under the same contract and completed coverage.

## 7. FIU architecture and responsibility boundaries

The Multi-Object Market Research Mother FIU coordinates Preparation, Three-Phase Search, Organizational View, Event Context, Market Evaluation and Branch Learning Child FIUs. Each child returns execution status, qualification, output references, evidence, residuals, dependencies and resource usage as in SPEC-010.

The Control Plane freezes task scope, eligibility, methods, event taxonomy, aggregation and budgets. The Computational Plane executes qualified tasks. The Data and Evidence Plane stores immutable revisions and derived views. Branch learning proposes new contracts rather than mutating a running search.

A failure or exhausted budget SHALL produce partial coverage, not a negative match. Unresolved context SHALL NOT automatically invalidate a morphological PASS.

## 8. Market event CCC and temporal qualification

Market events are distinct from P/V/C/F structural event words. A market event may be a scheduled announcement, an observed disclosure or another registered context observation. Its record includes event identity, type, affected scope, event time or interval, scheduled time if known, publication time, available_at, source revision, quality and uncertainty. Preserve schedule revisions and actual announcements separately.

For decision time t_d, a context feature is eligible only if its evidence was available by t_d. A scheduled announcement within a future horizon can be a decision-time feature if the schedule was already known; the actual surprise cannot. Retrospective explanatory context is stored separately and must not enter historical decision features.

Context states are PRESENT, VERIFIED_ABSENT, UNKNOWN and NOT_APPLICABLE. Verified absence requires a declared event taxonomy, scope, interval and sufficient calendar coverage. Missing event data is UNKNOWN, not absence.

## 9. Per-event interference taxonomy

| Interference class | Residual | Responsible FIU |
|---|---|---|
| Morphological | Shape or correspondence changes | Fine Matching |
| Contextual | Different event or regime conditions | Event Context |
| Outcome | Different realized post-pattern outcomes | Market Evaluation |
| Method | Recognition or execution behavior changes | Method Learning |

The term interference denotes a candidate explanatory relationship, not an established causal mechanism. Multiple events may overlap; retain their identities and time relationships. A single event may affect many assets, creating dependent observations. Event exposure rules SHALL specify instrument mapping, interval boundaries, event type and evidence availability.

![Per-event interference and conditional branching](../figures/Fig-015-Per-Event-Interference-and-Conditional-Branching.png)

## 10. Conditional evaluation and residuals

Let Y be a mature outcome measured under SPEC-011 and Z a qualified context class. Define mu_z = E[Y | pattern match, Z=z]. For an exhaustive disjoint partition with compatible weights, the pooled mean equals sum_z pi_z mu_z. Unknown context must be included as a separate class or explicitly reported as excluded coverage.

A context contrast mu_E - mu_N describes association. Incremental pattern information within context z requires a comparable nonpattern baseline: lift_z = E[Y | match,z] - E[Y | baseline,z]. Baseline selection must be point-in-time, with comparable instruments, horizons and eligibility. Neither contrast alone establishes causality.

For a frozen prediction m(x), retain residual r = Y - m(x), outcome maturity, context references and model revision. Route competing explanations to the appropriate FIUs. Avoid selecting branches solely from large in-sample residuals.

## 11. Conditional differential branching

A branch is a versioned conditional specialization of a parent pattern or method. It may share the parent's geometry while adding a context predicate, outcome model or execution policy. Changing geometry creates a new structural revision and requires requalification of affected comparisons.

Branch record fields: branch_id, parent_refs, predicate_ref, inherited_resource_refs, overridden_contract_refs, discovery_evidence_refs, validation_refs, lifecycle_state, fallback_policy and dependency_refs.

Lifecycle: CANDIDATE → DEVELOPMENT_QUALIFIED → INDEPENDENTLY_VALIDATED → ACTIVE → RETIRED (or revised through a new candidate). Promotion requires explicit approval and evidence. An unknown predicate routes to a declared parent fallback or unresolved state; it must not silently enter the negative branch.

Two-Ways CCC provides a research interpretation: reverse comparison proposes conditions explaining residual differences; forward computation tests those conditions on independent observations. Conditional inheritance is not automatic transfer of predictive validity.

## 12. Controlled proliferation and validation

With k binary context features, up to 2^k joint assignments are possible before unknown states and interactions. Restrict candidate predicates by depth, support, complexity, domain plausibility and computation budget. Record all attempted branches, including failures, for multiple-testing control.

An illustrative development objective is gain = loss_parent - loss_branch - lambda K, where K is a declared complexity penalty and lambda is chosen using development evidence only. Positive development gain is necessary only if the policy says so; it is never sufficient for promotion.

Freeze predicates, outcome definitions and thresholds before independent chronological testing. Account for overlapping horizons, shared market events, asset dependence, transaction costs and multiple comparisons. Report sample sizes, effect sizes and uncertainty. Use fresh test evidence after method revision. See [SPEC-011](SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md).

## 13. Synthetic end-to-end fixture

Use target prices [100,110,103,112,106,115] and a translated candidate [120,130,123,132,126,135]. With explicitly designated six-member frames including the final anchor, both have H = 22/3 and identical anchor deltas. This fixture does not assert automatic extrema recognition.

Assume eight independently identified synthetic comparison records pass the same morphology contract. Their mature directional returns (percent) are:

| Context | Returns | Count | Mean gross | Mean net at 0.2 pp cost |
|---|---|---:|---:|---:|
| N: verified no scheduled event | 2, 1, -0.5, 1.5 | 4 | 1.0% | 0.8% |
| E: scheduled event known at decision | -2, 0.5, -1, -1.5 | 4 | -1.0% | -1.2% |
| Pooled | all eight | 8 | 0.0% | -0.2% |

The E-minus-N contrast is -2 percentage points. It motivates a conditional branch proposal, not a trading rule or causal conclusion. No nonpattern baseline is supplied, so incremental pattern lift is not established. The sample is intentionally too small for meaningful market validation. If another record has unknown context, retain it in a separate cohort and report its outcome coverage.

## 14. Control Plane and interfaces

Illustrative settings (not calibrated defaults):

```yaml
multi_object:
  overlap_policy: retain
  task_coverage_required: true
  comparison_identity: revision_and_contract
  aggregation_unit: unique_occurrence
  context:
    taxonomy_ref: scheduled-announcement-demo@1
    exposure_window: decision_to_horizon
    availability_policy: point_in_time
    unknown_policy: separate_cohort
  branching:
    max_predicate_depth: 2
    max_candidate_branches: 16
    min_development_support: 30
    independent_validation_required: true
    unknown_fallback: parent_or_unresolved
    auto_activate: false
```

The eight-record fixture is not eligible for promotion under this illustrative support policy. The numbers are engineering choices, not market-optimal settings.

```text
planSearch(patternRefs, curveRefs, resolvedContract)
  -> TaskPlan + PreparationGroups
executeMultiSearch(taskPlan, executionContext)
  -> ComparisonRefs + CoverageLedger
materializeView(comparisonRefs, viewContract)
  -> ViewRevision + AggregationEvidence
qualifyEventContext(occurrenceRef, eventSnapshot, contextContract)
  -> ContextRecord | Unresolved
proposeBranches(parentRef, residualRefs, learningContract)
  -> BranchCandidates + ProposalEvidence
validateBranch(branchRef, independentDatasetRef, validationContract)
  -> ValidationReport + PromotionRecommendation
```

## 15. Incremental maintenance and computational economics

For m targets and n curves, naive repeated preparation costs m times sum_j B_j, where B_j is curve preparation cost. Compatible shared preparation costs sum_j B_j, saving (m-1) times sum_j B_j before cache, storage and coordination overhead. Search itself can still require all mn pairs. No universal subquadratic guarantee is implied.

New patterns create new task rows; new curves create columns; new observations invalidate affected windows and derived resources. Event revisions invalidate dependent context records and cohort views, not unrelated morphology. Mature outcomes update evaluation views. Method changes invalidate only dependencies whose contracts are affected. Preserve prior revisions and coverage certificates. Full recomputation is the reference oracle for incremental equivalence.

Dual differential trees and Mountain-Echo may later reduce pair exploration using conservative group summaries; their contracts belong to SPEC-013. A sparse result store alone does not prove search completeness.

## 16. Acceptance tests

All tests below are proposed; none are reported as executed.

| ID | Acceptance condition |
|---|---|
| A01 | Two patterns and two curves produce four planned pair tasks. |
| A02 | One occurrence can reference multiple qualified patterns. |
| A03 | Completed zero-result tasks differ from unsearched tasks. |
| A04 | Overlapping windows are retained under the baseline policy. |
| A05 | Repeated identical execution does not duplicate logical records. |
| A06 | Five views resolve to the same authoritative comparison revisions. |
| A07 | Cross-view totals respect the declared deduplication unit. |
| A08 | Incompatible score semantics cannot be silently aggregated. |
| A09 | Missing required scores preserve uncertainty and coverage. |
| A10 | Compatible curve preparation is shared. |
| A11 | Target-dependent qualification does not contaminate another target. |
| A12 | Changed settings invalidate incompatible cached results. |
| A13 | Budget exhaustion reports partial task coverage. |
| A14 | Unknown context is not classified as verified absence. |
| A15 | Future announcement content is excluded from decision-time features. |
| A16 | Previously known schedules remain eligible under the frozen snapshot. |
| A17 | Context changes do not overwrite morphology evidence. |
| A18 | Pending outcomes do not enter mature-return means as zero. |
| A19 | Synthetic cohort means equal 1%, -1% and 0%. |
| A20 | Synthetic net means equal 0.8%, -1.2% and -0.2%. |
| A21 | A context contrast is not published as causal evidence. |
| A22 | Unknown predicates follow explicit fallback policy. |
| A23 | Insufficient support prevents branch promotion. |
| A24 | Locked test evidence cannot be reused for tuning without reclassification. |
| A25 | Incremental results equal full recomputation under the same contract. |
| A26 | Serial and parallel completed searches agree on logical results. |
| A27 | Branch revision preserves parent lineage and historical evidence. |
| A28 | Shared-event dependence and multiple testing appear in validation reports. |

## 17. Research boundaries and relay

The baseline is a proposed deterministic multi-object orchestration and conditional evaluation contract. Real-market event coverage, branch stability, incremental predictive lift, execution economics and scalability remain empirical questions. Future work includes learned event exposure methods, multi-event interactions, causal research designs, cross-market inheritance and organizational search over dual differential trees.

Related labs: [EX-010](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md), [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md). Next specification: [SPEC-013](SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md). Repository links refer to planned release assets and require release-time verification.

> Share computation across objects without conflating evidence; discover interference through residuals; branch only under explicit conditions and promote only through independent validation.
