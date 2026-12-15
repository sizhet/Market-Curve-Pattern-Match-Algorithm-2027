# MCPMA-014 — Per-Event Interference and Conditional Pattern Branching

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Date:** 2026-12-15  
**Status:** Proposed research and engineering design; not empirically validated.

![Per-Event Interference and Conditional Branching](../figures/Fig-015-Per-Event-Interference-and-Conditional-Branching.png)

*Figure 15. Shared morphological evidence, event-conditioned outcome comparison, and evidence-gated differential branching. Planned illustration.*

## Abstract

A market curve pattern may recur with nearly identical geometry while its subsequent market outcomes differ substantially. Earnings announcements, policy changes, liquidity conditions, and other events may be associated with these differences. This paper proposes a per-event research architecture that preserves the three-phase matching pipeline while organizing event evidence, local residuals, conditional outcomes, and candidate method branches. Rather than treating every discrepancy as noise or immediately creating a new pattern, the system localizes the discrepancy, proposes an explanation, compares competing hypotheses, and promotes a branch only after independent validation. The architecture connects Structural Intelligence (SI), Two-Ways CCC, differential trees, and Flow Intelligence Units (FIUs) to practical market research. It explicitly separates association from causation, retrospective explanation from executable prediction, and morphological similarity from economic effectiveness.

**Keywords:** market curve pattern matching; event interference; conditional effectiveness; differential tree; residual localization; method learning; point-in-time evidence.

## 1. Motivation: Similar Shapes, Different Outcomes

Consider two occurrences of the same price pattern. Both pass event-sequence localization, Half-Magnitude filtering, and structural similarity qualification. One is followed by an upward move; the other by a decline around an earnings announcement.

A conventional pattern study might pool these observations into a single average. Such an average is useful, but it may conceal meaningful conditional differences. Conversely, attributing the decline to earnings merely because the two occurred together is not justified.

The engineering question is therefore: can the system discover, represent, and independently test the conditions under which an otherwise similar pattern behaves differently?

The proposed principle is **discover interference and branch when warranted**. A discrepancy is an invitation to investigate, not automatic evidence for a new rule.

## 2. Position in the Three-Phase Architecture

The core matching pipeline remains intact:

1. Phase 1: adjacent-delta event sequence localization.
2. Phase 2: triggering-anchor VIP framing and low-cost geometric filtering.
3. Phase 3: correspondence and structural similarity scoring.

Event-conditioned comparison is introduced as an independently organized subtree or companion FIU at Phase 3. It consumes qualified or provisionally qualified morphological evidence. Subsequent market outcomes are measured by a separate evaluation FIU after the outcome horizon matures.

The default MVP does not use market context to silently remove geometrically valid occurrences. A context-qualified search may be offered as an explicit alternative query with its own recall definition and policy version.

This preserves the separation established in [MCPMA-011](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md) and [MCPMA-012](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md).

## 3. Four Types of Interference

| Type | Research question | Possible response |
|---|---|---|
| Morphological | Is an event associated with a changed curve structure? | Localize changed VIPs and test a structural variant. |
| Contextual | Does an occurrence belong to a distinct market environment? | Attach context CCC and compare conditional groups. |
| Outcome | Do subsequent returns or risks differ across event conditions? | Test conditional effectiveness. |
| Method | Does a recognition or evaluation method fail under a condition? | Diagnose and test a specialized method. |

These categories may overlap. A gap associated with an announcement may alter both geometry and recognition reliability. An event can also change outcome distributions without visibly changing the preceding curve.

Interference is used here as an operational research term for a suspected or observed relationship. It does not imply a proven causal effect, deliberate manipulation, or a known responsible actor.

## 4. Market Events Are Not VIP Events

The Event Language in [MCPMA-003](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md) describes geometric events such as Peak, Valley, Cliff, and Filler. A market-context event is a different typed object, such as a scheduled earnings release or an observed liquidity shock.

A proposed Market Event CCC includes:

| Field | Meaning |
|---|---|
| event_id, event_type | Stable identity and typed classification |
| subject_ids | Issuer, sector, instrument, or relevant economic entity |
| event_time / interval | When the event occurred or is expected to occur |
| available_at | When this particular information became available |
| revision_id | Version of the information |
| attributes | Values, units, surprise measures, and source-specific fields |
| source_ref | Provenance and supporting evidence |
| confidence / status | Evidence quality and known, unknown, or disputed state |

A scheduled announcement date and its actual reported contents are separate information records. A scheduled date may be known before the anchor; the surprise value may not be known until publication.

The system must not encode an unobserved event as a confirmed absence. Unknown context is a distinct state.

## 5. Event Association and Temporal Responsibility

Let an occurrence o have anchor time t_a, confirmation time t_c, decision-available time t_d, and eligible entry time t_e. For the default causal replay contract, t_a <= t_c <= t_d <= t_e.

For event e, define the anchor-relative offset:

$$\delta t(e,o)=t_e^{event}-t_a(o).$$

The association window may be defined around the anchor, the occurrence interval, or the outcome interval. These are different Perspectives and must be recorded separately.

For a decision-time context feature, the eligibility rule is:

$$available\_at(e,version)\leq t_d(o).$$

Subject relevance and temporal proximity are additional association conditions. Proximity alone does not establish relevance or causation.

An event learned after t_d may be attached to a retrospective explanation record, but cannot enter the historical decision feature set. A later scheduled event can be represented using only the schedule information available at t_d.

## 6. Per-Event Comparison as a Companion Scoring Tree

The Phase 3 morphological tree compares event types, anchor-relative geometry, and temporal structure. The proposed context tree compares event evidence separately:

```text
Occurrence comparison
├── Morphological qualification (MCPMA-009)
│   ├── Event structure
│   ├── Geometric structure
│   └── Temporal structure
├── Context comparison
│   ├── Event type and subject relevance
│   ├── Relative timing and availability
│   ├── Event attributes and surprise
│   └── Evidence coverage and uncertainty
└── Retrospective outcome comparison (after maturity)
    ├── Return and benchmark excess return
    ├── Favorable/adverse excursion
    └── Persistence and economic outcome
```

The tree is an organization of computational responsibilities, not a requirement to average all branches into a single score. A high morphology score and low context similarity can coexist. Outcome values cannot influence a historical recognition score.

For an event comparison leaf, a bounded distance may be defined as min(1, |x-y|/s), with a positive, predeclared scale s and compatible units. Categorical differences may use a typed equality rule. Missing attributes yield unknown evidence rather than an automatic zero distance.

## 7. Conditional Outcome Mathematics

Let P denote a qualified pattern, Z an event condition, and Y a specified outcome such as a four-bar net return. Define:

$$\mu_z=E[Y\mid P,Z=z],\qquad \Delta=\mu_1-\mu_0.$$

The sample estimate of the conditional mean is the sum of mature outcomes in the group divided by its observed sample count. The difference of means is an association contrast, not an intervention effect.

For mutually exclusive and exhaustive conditions, including an unknown category where applicable, the pooled mean satisfies:

$$E[Y\mid P]=\sum_z Pr(Z=z\mid P)\mu_z.$$

This identity explains how changing event prevalence can change pooled effectiveness even if conditional means remain stable.

A useful additional comparison is the pattern's incremental value against an appropriate non-pattern baseline within each condition:

$$L_z=E[Y\mid P,Z=z]-E[Y\mid B,Z=z],$$

where B is a defined comparison population. The difference L_1-L_0 helps distinguish a general event-associated market movement from a pattern-specific association. Neither contrast alone proves causality. Comparable sampling, time alignment, market regime, liquidity, and other confounders matter.

## 8. Canonical Worked Example

Use the established synthetic target prices [100, 110, 103, 112, 106, 115], with the final value as anchor. Including all six VIPs gives H = 115 - 646/6 = 7.3333. A translated occurrence [120, 130, 123, 132, 126, 135] has the same adjacent deltas and H. Assume compatible timing and event roles for this demonstration.

Now consider eight synthetic, non-overlapping occurrences of the same pattern. All outcomes are measured from eligible entry using a fixed four-bar horizon. Event condition E denotes an announcement scheduled within that horizon and known at decision time; N denotes a verified absence of such a scheduled announcement in the defined calendar scope.

| Occurrence | Condition | Gross return (%) |
|---|---|---:|
| O1 | N | 2.0 |
| O2 | N | 1.0 |
| O3 | N | -0.5 |
| O4 | N | 1.5 |
| O5 | E | -2.0 |
| O6 | E | 0.5 |
| O7 | E | -1.0 |
| O8 | E | -1.5 |

The N mean is 1.00%; the E mean is -1.00%; the pooled mean is 0.00%. The E-minus-N contrast is -2.00 percentage points. With an illustrative constant round-trip cost of 0.20 percentage points, the corresponding net means are 0.80%, -1.20%, and -0.20%.

This example illustrates why conditional grouping can be informative. Eight invented observations provide no empirical evidence of a real market effect. No trading rule should be promoted from this table.

## 9. Residual Localization and Competing Explanations

Let a parent outcome method predict m(x) from decision-time features x. For a mature observation, define the signed residual r = Y - m(x). A group of residuals associated with a candidate event condition may motivate a new research hypothesis.

The system should distinguish at least these explanations:

- A real conditional association worth investigating.
- A change in market regime or another correlated variable.
- A recognition error or missing VIP.
- A data revision, timestamp error, or measurement inconsistency.
- A chance pattern arising from repeated searches.

A residual is not a label identifying its cause. The first task is localization: determine which evidence, method, time interval, or structural node requires further investigation. Route missing geometric evidence to the appropriate upstream FIU; route outcome inconsistencies to the evaluation FIU.

## 10. Conditional Pattern Branching

A parent pattern can retain a shared morphological definition while acquiring conditional outcome branches:

```text
P: shared geometric pattern
├── N: verified no relevant scheduled event
├── E: relevant scheduled event known at decision time
│   ├── E1: candidate subtype, pending qualification
│   └── E2: candidate subtype, pending qualification
└── U: unknown or incomplete context
```

The branches are illustrative. The MVP first proposes context and outcome branches, rather than duplicating the geometry. A morphology branch is justified only when evidence supports a distinct structural definition. A method branch is justified when a different computational method demonstrably improves a defined task.

Each branch stores its parent, predicate, inherited components, overrides, evidence IDs, method versions, validation status, and fallback policy. Unknown context falls back to the parent or abstains according to the declared policy. It must not be silently routed into N.

## 11. Evidence-Gated Promotion and Controlled Proliferation

The branch lifecycle is proposed as Candidate -> Development Qualified -> Independently Validated -> Active -> Retired or Revised. A failed branch remains a historical research asset rather than being deleted.

A development objective may be expressed as:

$$J=\widehat{Loss}_{parent}-\widehat{Loss}_{branch}-\lambda K,$$

where loss is evaluated on comparable development-validation observations, K measures additional complexity, and lambda is a declared nonnegative penalty. This is a proposal-selection objective, not a substitute for independent testing.

Promotion requires a frozen predicate, adequate effective sample size, a practically meaningful improvement over the parent and relevant baselines, uncertainty assessment, and independent chronological evaluation. Account for overlapping outcome windows, correlated instruments, repeated hypothesis testing, and transaction costs. No universal sample-size or significance threshold is asserted.

Retire or revise branches that fail monitoring. A revised branch requires new independent evidence; it cannot reuse its own discovery data as a fresh test.

## 12. Two-Ways CCC and Conditional Inheritance

Forward computation starts with a pattern and context predicate, locates occurrences, and measures their outcomes. Reverse computation starts with outcome or recognition residuals and searches for candidate context predicates or structural differences.

This is a concrete proposed application of Two-Ways CCC. Reverse search produces hypotheses, not verified causes. The forward direction then tests the proposed predicate on eligible evidence.

Conditional inheritance allows a child to reuse the parent's event language, geometry, and search method while replacing only a context or outcome component. Every inherited component has a compatibility contract. If the child changes VIP extraction or normalization, dependent caches and bounds must be invalidated.

This is preferable to copying the entire pipeline for every new hypothesis.

## 13. Per-Event Research FIU

```text
research_interference(parent, occurrences, event_store, policy):
    evidence = join_point_in_time(occurrences, event_store, policy)
    outcomes = load_mature_outcomes(evidence, policy.horizon)
    discovery, validation, test = chronological_partition(outcomes)
    proposals = propose_conditions(discovery, policy.search_budget)
    candidates = compare_parent_and_branches(proposals, validation)
    frozen = freeze_selected_candidates(candidates, policy)
    results = evaluate_once(frozen, test, policy.baselines)
    return register_evidence_and_promotion_decisions(results)
```

The pseudocode assumes a predeclared split, purging or embargo where needed, and a test set unavailable to proposal generation. Once test results influence revisions, a fresh test period is required.

The FIU returns evidence references, conditional estimates, uncertainty, residuals, branch decisions, and method versions. It does not execute trades. Human review and a separately governed execution system are outside this MVP.

## 14. Multi-Event Conditions and Computational Economics

For k binary event predicates, exhaustive conjunction enumeration can produce up to 2^k assignments. Sparse evidence and correlated predicates make uncontrolled branching especially unreliable.

Begin with single-event comparisons. Add combinations only when a residual motivates them and support is sufficient. Use explicit budgets for predicate count, branch depth, search cost, and minimum effective support. Preserve unknown values and avoid treating overlapping event categories as mutually exclusive unless the grouping policy makes them so.

Reuse the underlying occurrence store and morphological scores across compatible branches. Index event records by subject and time. Cache joins only under compatible data snapshots, availability rules, and policy versions. Differential trees may organize recurring conditions and their residuals; their summaries are not causal estimates.

The expected reduction in repeated matching work is an engineering hypothesis. Index maintenance, branch evaluation, and statistical validation costs must be included in a full benchmark.

## 15. Validation and Acceptance Tests

| Test | Expected behavior |
|---|---|
| Identical geometry, different context | Morphology score remains unchanged under default policy. |
| Post-decision surprise | Excluded from decision-time features; retained for retrospective research. |
| Missing event coverage | Unknown, not confirmed absence. |
| Canonical conditional means | N = 1%, E = -1%, pooled = 0% before costs. |
| Overlapping conditions | No double-counting in a declared partition. |
| Overlapping outcome windows | Dependence handled in splitting and uncertainty estimation. |
| Spurious discovery branch | No promotion without independent evidence. |
| Method revision | New version and invalidation of incompatible cached results. |
| Multiple hypotheses | Search ledger and multiplicity-aware evaluation. |
| Unseen condition | Declared parent fallback or abstention. |

Compare pooled, single-event conditional, and complexity-controlled multi-event methods using the same point-in-time universe, outcome definition, and chronological protocol. Report both conditional performance and coverage, including rejected and unknown cases. A branch that improves only by excluding difficult cases must disclose that change in coverage.

## 16. Growing Market Intelligence and Research Outlook

The long-term research loop is occurrence discovery -> outcome measurement -> residual localization -> candidate condition generation -> independent validation -> controlled branching -> method inheritance.

This is a market-specific application of DGML-IFL, NCII, and FIU. The system learns not merely which pattern to search, but which conditions justify specialized research methods and which components should remain shared.

A future research direction is the comparative study of Ray Dalio's publicly described historical research and principle formation. The relevant question is how historical cases become conditional, testable methods. This paper does not claim that Bridgewater uses the proposed architecture or that curve matching reproduces its investment research. A separate source-based study is needed.

More general causal research could use explicit causal assumptions, natural experiments, or other identification designs where appropriate. Such work is beyond the observational MVP.

## 17. Conclusion and Relay

Per-event interference provides a bridge from geometric pattern recognition to conditional market research. The proposed architecture preserves morphological evidence, attaches point-in-time context, measures outcomes independently, and promotes new branches only when justified by evidence.

**Discover interference, localize the residual, propose a branch, and qualify it before inheritance.**

The mathematical identities and synthetic calculations in this paper are distinct from the proposed engineering policies and untested empirical hypotheses. No market profitability, causal effect, or measured computational advantage is claimed.

### Related repository assets

- [MCPMA-009 — Structural similarity scoring trees](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
- [MCPMA-013 — Multi-pattern and multi-curve organization](MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md)
- [MCPMA-015 — Dual differential trees](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md)
- [MCPMA-018 — Growing pattern and method learning](MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md)
- [SPEC-012 — Multi-pattern, multi-curve, and event interference](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md)
- [EX-012 — Event interference and pattern branching lab](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md)
- [Market validation and backtest protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

*Forward references follow the planned repository structure; assets may be generated in subsequent steps.*
