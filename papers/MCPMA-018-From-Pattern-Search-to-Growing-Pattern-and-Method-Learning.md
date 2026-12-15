# MCPMA-018 — From Pattern Search to Growing Pattern and Method Learning

**Research series:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research proposal and engineering design; empirical validation pending.

## Abstract

The preceding MCPMA papers establish a three-phase architecture for locating, filtering and qualifying known market curve patterns, measuring subsequent outcomes, and organizing historical computations. This paper extends that architecture toward endogenous pattern discovery and growing method intelligence. Historical occurrences, structural residuals, conditional outcomes, failed searches and computational traces become resources for proposing new patterns and methods. Proposal generation, execution and independent validation remain distinct responsibilities. A versioned registry, differential lineage, controlled proliferation and recursive Flow Intelligence Units (FIUs) provide a proposed engineering foundation for sustained growth without confusing discovery with evidence of predictive value.

![From pattern search to growing method intelligence](../figures/Fig-021-From-Pattern-Search-to-Growing-Method-Intelligence.png)

*Figure 21. Proposed learning architecture; illustration path reserved for the repository figure.*

## 1. From externally supplied patterns to endogenous research objects

The initial MCPMA problem takes a target pattern and a market curve as inputs. Event-language localization, triggering-anchor framing and structural scoring return qualified occurrences. This remains the stable execution foundation of the proposed system.

The next research question is whether historical occurrences can themselves supply candidate target patterns. An occurrence may contain a recurring substructure, a systematic deviation from its parent pattern, or a combination of structures that existing patterns do not explain. Such evidence can motivate a new research object rather than merely contribute to a historical count.

The transition is not from deterministic search to unconstrained generation. It is from a fixed target registry to a versioned, evidence-governed registry whose members may be proposed, compared, qualified and revised.

## 2. Five independently learnable objects

| Learning object | Proposed learning responsibility | Evaluation target |
|---|---|---|
| Pattern | Discover or revise structural templates and conditions | Reproducibility, coverage, distinctiveness |
| Recognition method | Improve VIP extraction, event encoding and localization | Recall, precision, localization cost |
| Filtering method | Learn useful frames, thresholds and filter ordering | False rejection, certified exclusion, cost |
| Qualification method | Improve correspondence, scoring and evidence routing | Structural accuracy, uncertainty, robustness |
| Organization method | Improve grouping, inheritance, reuse and search scheduling | Lifecycle cost, coverage, maintainability |

Outcome measurement and empirical validation are additional method families with independent governance. Their criteria must not be silently changed by the discovery process. A pattern can be structurally useful without possessing predictive or economic value.

## 3. Historical computation as a learning substrate

MCPMA-017 distinguishes historical data, historical computation and historical method intelligence. The proposed learning system consumes all three through explicit evidence references.

Useful records include accepted and rejected candidates, original and effective event sequences, frame summaries, correspondence maps, scoring-tree residuals, unresolved evidence, outcome CCCs, event associations, group envelopes, cache dependencies and computational costs.

A record must identify the data snapshot, observation cutoff, perspective, method version and qualification policy. A rejected candidate is not automatically a negative example: a heuristic filter may have rejected a genuine occurrence. Audited samples of rejected candidates and an exhaustive reference search are needed to expose such errors. Missing evidence must remain distinct from evidence of absence.

## 4. Residual-driven proposal generation

A residual is a localized discrepancy relative to a declared expectation. It may concern morphology, correspondence, outcome, computational cost or method behavior. Different residuals call different learning units.

For example, repeated geometric discrepancies may motivate a child pattern; missed weak VIPs may motivate a filler policy revision; equal Half-Magnitude values with dissimilar structures may motivate an additional frame descriptor; poor conditional outcomes may motivate an event-conditioned research hypothesis. None of these observations alone establishes the correctness of the proposed explanation.

A proposal record should contain the parent object, residual references, alternative explanations, proposed change, intended scope, expected benefit, evaluation plan and complexity budget. This implements a concrete connection to counterexample-driven Dynamic Growing Method Learning and Iterative Localization (DGML-IFL).

## 5. Bottom-Up pattern discovery

A proposed discovery FIU can begin with historical VIP windows generated at declared scales. Candidate windows should use only information available at their recorded confirmation time. The procedure is:

1. Enumerate eligible windows or sample them under a recorded policy.
2. Encode each window using a versioned Event Language and anchor convention.
3. Group compatible sequences and frames using low-cost descriptors.
4. Perform structural correspondence and fine matching within retained groups.
5. Select a representative or construct a candidate template from aligned members.
6. Search the discovery partition for additional occurrences using the ordinary three-phase pipeline.
7. Compare the proposal with existing registry members, including possible duplicates.
8. Submit it to independent qualification.

A representative is not necessarily a valid synthetic market trajectory. For an initial MVP, use an observed medoid under a declared distance and deterministic tie-breaking. More elaborate consensus templates require explicit membership, alignment and geometric validity checks.

Sampling and heuristic grouping can miss patterns. Discovery coverage must therefore be reported relative to a declared search universe, not described as exhaustive without proof.

## 6. Top-Down growth and differential lineage

An existing pattern can generate candidate children through controlled changes in VIP membership, relative geometry, temporal constraints or context predicates. A child inherits only those parent components whose qualification remains applicable.

Let a pattern record be represented as `P = (id, version, structure, perspective, conditions, methods, evidence)`. A child proposal is `P' = apply(P, delta)`, where `delta` records explicit changes and dependencies. This is an engineering representation, not a claim that every pattern admits a unique minimal delta.

The parent remains available for comparison. Structural inheritance, method inheritance and effectiveness inheritance are separate decisions. An unchanged event sequence does not justify inheriting a historical return estimate under a new market condition.

The initial differential tree may use one primary parent per child for simple traversal. Additional derivation and comparison relations should be retained as graph edges rather than discarded to force a tree representation. Cycles in derivation lineage are prohibited.

## 7. Canonical mathematical example

Use the established synthetic VIP frame `T = [100, 110, 103, 112, 106, 115]`, with final anchor 115 and all six members included. Its sum is 646 and signed Half-Magnitude is `H = 115 - 646/6 = 22/3`.

A translated occurrence `[120, 130, 123, 132, 126, 135]` has identical anchor-relative deltas and the same H. It is evidence of translation equivalence under this geometry, not evidence of a profitable pattern.

A second occurrence `C = [100, 112, 101, 112, 106, 115]` also has sum 646 and H = 22/3. Yet its anchor-relative deltas differ at the second and third members. Under fixed one-to-one correspondence, the mean absolute geometric difference is 4/6 = 2/3.

This collision suggests a candidate additional descriptor: the population standard deviation of anchor-relative deltas, or another low-cost dispersion measure. The variance of T is `sum((y_i - mean(y))^2)/6 = 26.8889...`; the variance of C is `32.8889...`. Both are translation invariant, but neither is scale invariant. The variance distinguishes these particular frames without guaranteeing discrimination of all shapes.

The proper learning response is to propose and test the additional descriptor. It is not to declare it a universally safe rejection rule. A certified bound requires a proof linking the descriptor to the final qualification condition; otherwise the filter is heuristic and its false-rejection rate must be measured.

## 8. Learning computational methods at two levels

At the first level, a method performs a task: extracting VIPs, searching an event sequence, constructing a frame or scoring correspondence. At the second level, a method proposes, selects, composes or revises first-level methods.

A stable merge engine with a learnable `isFiller` policy illustrates the distinction. The execution engine retains its interface and invariants; the proposal unit explores new qualification policies. A separate validator tests the policies on independent evidence and measures recall, candidate expansion and computational cost.

The same principle applies to filter order, scoring weights, tree grouping and Mountain-Echo scheduling. Stable interfaces should constrain the search space of method generation while allowing internal specialization. The method-generation unit itself may later be evaluated and improved, but it must not grant its own proposals validation status.

## 9. Proposal, execution and validation FIUs

```text
Historical Evidence / Residuals
    -> Proposal FIU
    -> Candidate Pattern or Method Registry
    -> Execution FIU (sandboxed, versioned)
    -> Validation FIU (independent evidence)
    -> Promotion / Revision / Rejection
    -> Updated Registry and Differential Lineage
    -> Future Search and New Residuals
```

The three responsibilities may share data contracts and computational infrastructure but must preserve distinct evidence roles. Validation should be independently specified and auditable, even when implemented within the same software system.

A candidate method cannot overwrite the active method. Parallel execution on a controlled subset permits comparison with the parent and baseline. Promotion is an explicit transaction with rollback support. A rejected candidate remains a research record, not an active execution policy.

## 10. Controlled proliferation and qualification gates

Unbounded generation can produce duplicate patterns, unstable thresholds, expensive searches and false discoveries. The proposed Control Plane limits candidate count, branch depth, compute budget and allowable parameter changes.

A promotion gate should check structural reproducibility, novelty relative to existing members, sufficient independent evidence, declared quality constraints, operational cost and complexity. Predictive and economic claims require separate market validation. No universal numeric threshold is prescribed here.

For a method candidate m, a possible research objective is to minimize `C(m) + lambda*K(m)` subject to `Recall(m) >= R_min` and other predeclared quality constraints. C denotes measured lifecycle cost and K a declared complexity measure. The objective and units must be specified before comparison. Confidence intervals or conservative quality bounds should be used where appropriate; a noisy point estimate is insufficient for promotion.

A candidate that fails a gate may be revised, archived or retained as unresolved. Pruning the research registry must not erase provenance or negative evidence.

## 11. Market outcomes and conditional pattern learning

The recognition, impact and effectiveness layers established in MCPMA-011 and MCPMA-012 remain separate. A structural candidate can be discovered without using future returns. Outcome-conditioned discovery is also possible, but its discovery outcomes cannot serve as independent validation of the resulting pattern.

Per-event interference provides one source of conditional hypotheses. Compare occurrences with similar morphology under declared event conditions, retain unknown context separately, and consider alternative explanations such as volatility, liquidity, regime changes or selection bias. A conditional child should be promoted only after suitable independent evidence supports its intended claim.

Chronological discovery, tuning and locked test partitions must account for overlapping windows and outcome horizons. Purge or otherwise prevent leakage across boundaries. Repeated use of a locked test converts it into development evidence; a new independent evaluation period is then necessary. Statistical association does not establish causal interference.

## 12. Two-Ways CCC and organizational intelligence

Forward computation begins with a pattern or method and produces occurrences, scores, outcomes and costs. Reverse computation begins with residuals or desired capabilities and proposes candidate structural or method changes. Reverse proposals are hypotheses to be tested through forward execution.

Dual differential trees provide a reusable organizational substrate. New patterns can be inserted into the pattern tree; new observations can update the occurrence tree. Compatible historical computations can be reused under MCPMA-017. Group envelopes must be updated conservatively before they are used for certified exclusion.

Mountain-Echo traces can reveal ineffective groups, repeated calls and expensive refinements. These are evidence for learning organizational methods, not merely for learning market patterns. The system can therefore improve its computation organization even if no new predictive pattern is discovered.

## 13. Registry and execution contracts

A minimal proposal schema is:

```json
{
  "proposal_id": "proposal-001",
  "object_kind": "filter_method",
  "parent_version": "half-magnitude-v1",
  "perspective_id": "canonical-raw-price",
  "change": "evaluate an additional dispersion descriptor",
  "evidence_refs": ["synthetic-h-collision"],
  "status": "candidate",
  "validation_plan_ref": "pending",
  "promotion_evidence_refs": []
}
```

This is illustrative, not a finalized registry entry. The actual schema should align with the planned PATTERN-REGISTRY, METHOD-REGISTRY, PERSPECTIVE-REGISTRY and CONTROL-PLANE-DEFAULTS assets. Record data versions, method dependencies, random seeds where relevant, discovery partition and validation status. Distinguish candidate, experimental, qualified-for-scope, suspended and retired states. Qualification is always scoped and versioned.

## 14. Proposed growing-learning loop

```python
def learning_round(snapshot, active_registry, control):
    evidence = execute_search(snapshot.discovery, active_registry)
    residuals = localize_residuals(evidence, control)
    proposals = generate_candidates(residuals, control.budget)
    for p in deduplicate(proposals, active_registry):
        trial = execute_candidate(p, snapshot.development)
        if not passes_development_gate(trial, control):
            archive(p, trial)
            continue
        freeze(p)
        report = independent_validate(p, snapshot.eligible_holdout)
        if passes_promotion_gate(report, control):
            promote_versioned(p, report)
        else:
            archive_or_revise(p, report)
    return update_dependencies_and_lineage()
```

This pseudocode specifies responsibilities, not a runnable implementation. The holdout manager must enforce test-use budgets and prevent reuse as independent evidence after results influence a proposal. Promotion may be limited to structural or computational qualification without authorizing market deployment.

## 15. From investment research to principle learning

A future research direction is to study how systematic investment researchers turn historical comparisons into explicit principles, and how those principles are revised when exceptions arise. Ray Dalio's publicly described investment research and principle-oriented writing provide a possible case-study direction. This paper does not establish equivalence between MCPMA and Bridgewater's internal methods, nor does it claim access to proprietary processes.

The proposed future topic, Principle Learning and Growing Market Intelligence (PL-GMI), would distinguish curve geometry, event conditions, economic context, mechanism hypotheses and reusable principles. MCPMA primarily supplies a geometric matching foundation and interfaces to event and outcome research. Higher-level economic explanations require additional evidence and domain expertise.

LLMs may assist in proposing candidate methods, extracting structured hypotheses from public texts, generating tests and documenting lineage. Their outputs remain proposals until independently verified. The deeper research objective is not only the computational execution of investment methods but the computational organization of the process by which methods are discovered and improved.

## 16. MVP and acceptance tests

Begin with a fixed VIP perspective, observed medoid templates, bounded candidate generation, deterministic execution and explicit human review of promotions. Defer autonomous open-ended discovery until evidence governance and resource limits are demonstrated.

| Test | Acceptance condition |
|---|---|
| Translation equivalence | Canonical translated frame retains the declared geometric equivalence |
| H collision | Equal H does not force fine-match acceptance |
| Discovery reproducibility | Same snapshot, policy and seed reproduce candidates |
| Duplicate control | Equivalent proposals are linked or consolidated without losing provenance |
| Rejection audit | Sampled heuristic rejections can be independently checked |
| Inheritance | Changed dependencies invalidate affected qualifications |
| Leakage prevention | Future outcomes cannot enter point-in-time recognition inputs |
| Independent validation | Development evidence is not relabeled as independent test evidence |
| Controlled proliferation | Candidate and compute budgets are enforced |
| Rollback | Previous qualified method remains recoverable |
| Incremental equivalence | Exact reuse agrees with full recomputation under declared conditions |
| Market claim separation | Structural promotion alone does not imply predictive or economic effectiveness |

Compare fixed-pattern search, conventional motif discovery, fixed method configurations and the proposed growing architecture under matched data, search universes and quality requirements. Measure discovery coverage, structural accuracy, false rejection, independent outcome performance, compute and maintenance costs. These are planned experiments, not reported results.

## 17. Research outlook and conclusion

The central hypothesis is that a market pattern system can grow through the joint evolution of patterns, computational methods and their organization, while maintaining stable execution interfaces and independent validation. Its potential advantage is not unlimited generation but qualified accumulation: preserving useful structures, learning from residuals, reusing compatible computations and controlling the cost of new branches.

Three closures remain essential: mathematical correctness, computational economics and evidence-governed method learning. The first two do not establish the third, and none alone establishes market profitability. The proposed architecture provides testable interfaces for investigating these distinctions.

**Search discovers occurrences. Learning discovers and qualifies new objects and methods. Organization makes their accumulated intelligence reusable.**

### Related repository assets

- [MCPMA-014 — Per-Event Interference and Conditional Pattern Branching](MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md)
- [MCPMA-015 — Dual Differential Trees](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md)
- [MCPMA-017 — Historical Computation Reuse](MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md)
- [MCPMA-019 — Multi-Perspective Control Plane and FIUs](MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md)
- [EXT-008 — Endogenous Pattern Discovery](../extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md)
- [EXT-009 — LLM-Assisted Market Pattern Engineering](../extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md)
- [EX-015 — Incremental Search and Method Learning Lab](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Relative links identify planned repository assets; their existence and consistency should be checked during release assembly.
