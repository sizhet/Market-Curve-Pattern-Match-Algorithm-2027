# SPEC-006 — Dynamic Filler Plugin and Qualification Control

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification defines the qualification interface between the generic Event Sequence Search Engine and the domain-specific Control Plane. It allows low-importance VIP events to be treated as fillers for a particular search without deleting their original structural evidence.

The architectural objective is a stable merge mechanism, a replaceable qualification method, and an evolving Control Plane. The MVP supports deterministic, bounded near-aligned matching through candidate-side filler skipping. It does not solve arbitrary insertions, deletions, missing observations, or general unaligned time-series matching.

Normative terms MUST, SHOULD and MAY denote proposed requirements, recommendations and optional capabilities respectively.

Related documents: [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [SPEC-002](SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md), [SPEC-004](SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), and [SPEC-005](SPEC-005-Event-Sequence-Search-and-Merge-Engine.md).

![Control Plane and Dynamic Filler Qualification](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png)

## 2. Structural existence versus computational qualification

An original P, V or C event is a structural observation produced by an extraction method. Its effective search token is a purpose-specific qualification result. These attributes MUST remain distinct.

| Original token | Effective token | Meaning |
|---|---|---|
| P/V/C | Same token | Retained for the current search |
| P/V/C | F | Qualified for skipping under a particular policy |
| F | F | Original filler, still subject to skip budgets |
| Any | Unresolved | Insufficient evidence for a deterministic decision |

Downgrade is not deletion. The original event identity, revision, CCC, evidence and extraction provenance MUST survive projection. A subsequent Perspective MAY retain an event previously downgraded. Phase 1 qualification MUST NOT implicitly determine Phase 2 frame membership or Phase 3 correspondence.

## 3. Input contract

The plugin consumes an immutable EventWord revision and a resolved Search Control Plane. The latter binds the target revision, extraction and encoding Perspectives, method version, settings closure, observation cutoff and protected member references.

Required event fields include original token, event reference, representative timestamp and price, evidence availability time, quality status and relevant CCC references. Cliff events additionally require interval boundaries and a declared representative-coordinate convention. The plugin MUST NOT invent missing prominence, duration or confidence values.

Context-dependent qualification MAY use a bounded neighborhood or target-specific role information supplied by the resolved contract. Every such dependency MUST be explicit. A plugin cannot use future observations unavailable at the declared cutoff.

## 4. Stable interface and rich decision contract

The motivating interface is intentionally small:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

For production integration, the authoritative interface SHOULD return a structured decision:

```text
qualifyFiller(wordRevision, resolvedControlPlane)
    -> FillerDecision

FillerDecision:
    original_token
    effective_token          # null when unresolved
    status                   # RETAIN | FILLER | UNRESOLVED
    reason_codes[]
    event_ref
    evidence_refs[]
    dependency_refs[]
    perspective_ref
    method_ref
    settings_ref
    available_at
```

The Boolean adapter returns true only for FILLER. False alone does not distinguish RETAIN from UNRESOLVED. Therefore a caller using the adapter MUST obtain or preserve the rich decision before declaring coverage complete. Operational failure MUST NOT be silently interpreted as a successful qualification.

The plugin MUST be deterministic for identical immutable inputs in the MVP, free of mutations to the event store, and independent of the merge cursor. It MUST NOT consume skip budgets itself; budget accounting belongs to the merge engine.

## 5. Qualification precedence and baseline method

The following precedence is normative for the proposed baseline:

1. Validate contract compatibility, event identity and point-in-time availability. Invalid or unavailable required evidence produces UNRESOLVED.
2. Protect explicitly required candidate roles and anchor hypotheses. A valid protected P/V/C event is retained regardless of weakness. A protected original F cannot satisfy a required P/V/C role and produces an unresolved or invalid role assignment.
3. Preserve an original F as FILLER when its evidence and policy are compatible.
4. For P/V, evaluate local prominence using the declared extraction CCC. For C, apply its separate interval-specific policy; do not reuse a point-prominence threshold implicitly.
5. Emit FILLER only when the configured predicate is satisfied. Otherwise retain the original token. Missing predicate inputs produce UNRESOLVED unless the policy explicitly defines a conservative alternative.

A simple baseline predicate for eligible P/V events is `prominence < min_retained_prominence`. Equality retains the event. This is a heuristic qualification rule, not a proof that a weak event is irrelevant to final morphology or market outcomes. Recognition confidence is a separate evidence-quality attribute; low confidence does not prove low structural importance.

## 6. Control Plane settings closure

The following YAML is an illustrative SPEC-014-compatible settings fragment, not a calibrated market default:

```yaml
filler_qualification:
  method_ref: prominence-baseline@0.1.0
  eligible_tokens: [P, V]
  prominence_metric: local_prominence
  prominence_unit: price_unit
  min_retained_prominence: 1.0
  comparison: strict_less_than
  cliff_policy: retain
  unknown_policy: unresolved
  protect_required_roles: true
  protect_anchor: true
  qualification_mode: deterministic_prequalification
filler_budget:
  max_consecutive: 2
  max_total: 2
  max_skipped_span_seconds: 180
  max_skipped_variation: 2.0
  variation_unit: price_unit
```

The effective settings closure MUST resolve inherited settings before execution, record their revision and reject conflicting units, negative budgets or incompatible metric definitions. An omitted optional constraint means disabled only if explicitly defined by the contract. Thresholds and budgets MUST NOT change during an individual search run.

## 7. Protected anchors and role binding

The target declares required roles, including its triggering anchor role. Candidate anchor identity may be unknown before localization. Consequently, protection is applied relative to an explicit candidate anchor hypothesis, not to a presumed globally known anchor.

For the MVP, enumerate eligible candidate anchor hypotheses or use a proven-compatible candidate generator. Bind each hypothesis before candidate-specific qualification. Reject any completed mapping that does not map the target anchor role to the protected candidate anchor. A protected event cannot be skipped to rescue a failed match.

An index built under a target-independent qualification policy MUST NOT be treated as complete for target-dependent protection or qualification unless compatibility is established. Exhaustive candidate enumeration is the reference fallback.

## 8. Filler budgets and merge responsibility

The merge engine MUST account for skipped members using original event references. It MUST enforce all enabled budgets, including maximum consecutive skips, maximum total skips, skipped span and skipped variation.

For a skipped run between retained point members at indices l and r, define the span as t[r] - t[l] and the skipped excess variation as:

```
V_excess = sum(abs(y[k] - y[k-1]), k=l+1..r)
           - abs(y[r] - y[l])
```

This nonnegative quantity measures detour variation beyond the direct retained-member displacement. Accumulate it over disjoint skipped runs. The baseline supports internal skips only; leading and trailing skips are excluded from the candidate window. For interval events, use a separately declared coordinate and variation contract or return unresolved. Time gaps and session boundaries MUST NOT be crossed merely because nearby members are fillers.

Budget equality is permitted. A budget violation is a rejection under the current search contract, not a universal statement of structural dissimilarity.

## 9. Deterministic prequalification and merge

```text
for each candidate hypothesis in declared search domain:
    bind protected roles and immutable settings
    decisions = qualify required candidate members
    if required decision is UNRESOLVED:
        record unresolved hypothesis; continue
    project retained members, preserving original indices
    merge target required sequence with retained members
    account for internal skipped runs and enforce budgets
    recompute effective adjacent deltas
    check enabled delta and time constraints
    verify protected anchor correspondence
    emit candidate or contract-specific rejection
```

The MVP uses prequalification rather than checking `isFiller` only after a token mismatch. A weak P could otherwise greedily consume a required P position before a later stronger P is considered. Prequalification gives reproducible behavior but may still suppress a useful event; that risk belongs to qualification-method validation.

If a target has optional members, their qualification requires a separately declared target projection contract. The baseline does not silently skip required target members.

## 10. Effective delta reconstruction

For retained original indices i and j, with i < j:

```
d_effective(i,j) = y[j] - y[i]
                 = sum(d_original[k], k=i+1..j)
```

This identity requires a compatible connected coordinate sequence. Missing observations or incompatible adjustments invalidate the summation shortcut. Original deltas remain immutable. Effective deltas MUST identify both retained endpoints, the projection revision and relevant dependencies. Prefix sums MAY accelerate compatible queries; they do not remove the need to verify skip budgets and membership.

## 11. Worked synthetic example

Use the separate merge fixture from SPEC-005. Assume one-minute spacing, compatible evidence and supplied local prominence CCC for the two weak events. These values are synthetic, not market measurements.

| Index | Original | Price | Local prominence (weak events) | Effective |
|---:|---|---:|---:|---|
| 0 | P | 110 | — | P |
| 1 | V | 103 | — | V |
| 2 | P | 104 | 0.5 | F |
| 3 | V | 103.5 | 0.5 | F |
| 4 | P | 112 | — | P |
| 5 | V | 106 | — | V |
| 6 | P | 115 | — | P (protected anchor) |

Assume the other P/V events have valid prominence at least 1.0. The target is P V P V P. The retained indices are [0,1,4,5,6]. The original deltas are [-7,1,-0.5,8.5,-6,9]; the effective deltas are [-7,9,-6,9].

The internal skipped run spans 180 seconds. Its excess variation is 1 + 0.5 + 8.5 - 9 = 1.0 price unit. Two consecutive skips, two total skips, span 180 seconds and excess variation 1.0 satisfy the example budgets. Reducing max_consecutive to one rejects this full-window hypothesis. Other windows may still match.

The resulting candidate is localized, not finally qualified. The original weak events remain available for geometric and structural assessment.

## 12. Evidence, reversibility and historical reuse

Every decision MUST retain original event identity, effective token, reason codes, method and settings revisions, cutoff and dependency references. Suggested reason codes include BELOW_PROMINENCE_THRESHOLD, ORIGINAL_FILLER, PROTECTED_ROLE, CLIFF_RETAINED, MISSING_CCC, INCOMPATIBLE_CONTRACT and BUDGET_EXCEEDED (the last belongs to merge evidence).

Reversibility means that a new projection can be constructed from preserved original evidence; it does not imply that a compact token string alone reconstructs the original curve.

Cache qualification by event revision plus complete resolved contract, including target and anchor hypothesis when relevant. A changed prominence CCC, policy, protected role, neighborhood or cutoff can invalidate a cached decision. A changed merge budget alone need not invalidate independent member decisions, but MUST invalidate affected merge qualifications. Historical results remain auditable under their original contracts.

## 13. Missing VIP and responsibility routing

A filler is an observed or encoded member qualified for skipping. A missing VIP is not automatically a filler. Observation missingness, recognition missingness, Perspective missingness and structural absence require different diagnoses.

If a required target member cannot be mapped, emit a residual or unresolved hypothesis as appropriate. A bounded upstream request MAY ask for local evidence recovery, re-extraction or an alternative Perspective. Do not fabricate an event or silently relax a required role. The strict MVP can reject a complete observed sequence under its contract while separately reporting that general unaligned matching was not attempted.

See [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

## 14. Qualification method learning

The learnable object is the qualification policy, not merely a scalar threshold. Candidate methods may vary prominence measures, neighborhood rules, event-specific predicates, protection policies and bounded alternatives.

Use a proposal–execution–validation loop. Collect residuals from false localization rejection, candidate expansion, downstream structural mismatch and meaningful events incorrectly downgraded. Compare candidate methods against a frozen baseline on development data, then on independent chronological validation data. Market outcome evidence must remain separate from morphological ground truth.

An illustrative objective is to minimize lifecycle cost plus a complexity penalty, subject to minimum localization recall and maximum false-rejection rate. Report candidate expansion, downstream workload, latency, memory and uncertainty. Do not promote a policy merely because it removes more events. New methods receive immutable revisions, explicit applicability conditions and human approval in the MVP. Failed methods remain recorded as evidence.

## 15. Complexity and generalization

For a candidate containing m retained and s skipped members, deterministic verification costs O(m+s) if qualification lookup, budget updates and coordinate access are constant time. Prequalification cost must be added when not already cached. Target-specific or neighborhood-dependent qualification can increase this cost. Global search additionally includes candidate generation, indexing, cache maintenance and output costs.

The generalization is a contextual structural-node qualification interface:

```text
qualifySkippability(nodeRevision, structuralControlPlane)
    -> StructuralQualificationDecision
```

Potential applications include language tokens, trajectory channels and calling paths. A calling-path node with required side effects or dependencies cannot be skipped simply because its local score is low. Each domain must define its own preservation constraints and equivalence semantics. This generalization is a research proposal, not an established universal algorithm.

## 16. Acceptance tests

| ID | Fixture / condition | Expected result |
|---|---|---|
| A01 | Eligible P below threshold | FILLER; original P preserved |
| A02 | Prominence equals threshold | RETAIN |
| A03 | Protected weak P | RETAIN |
| A04 | Missing required prominence | UNRESOLVED, not fabricated zero |
| A05 | Valid original F | FILLER subject to merge budget |
| A06 | C with retain policy | RETAIN; interval preserved |
| A07 | Worked fixture, budget two | Full-window candidate localized |
| A08 | Same fixture, budget one | Full-window hypothesis rejected |
| A09 | Span exactly 180 seconds | Allowed under example policy |
| A10 | Excess variation exceeds limit | Budget rejection |
| A11 | Worked fixture projection | Effective deltas [-7,9,-6,9] |
| A12 | Change Perspective | Original evidence unchanged; new projection |
| A13 | Change only merge budget | Reuse compatible member decisions; revalidate merge |
| A14 | Future CCC availability | No point-in-time qualification |
| A15 | Gap between retained members | No implicit cross-gap merge |
| A16 | Required target VIP absent | No fabricated correspondence |
| A17 | Repeat identical inputs | Identical semantic decisions and evidence dependencies |
| A18 | Target-dependent policy with incompatible index | Fallback or partial coverage, never false completeness |
| A19 | Protected anchor mapping differs from hypothesis | Reject candidate mapping |
| A20 | Plugin error or timeout | Unresolved evidence and explicit coverage limitation |

Tests are proposed acceptance criteria; none are claimed to have been executed. Integration tests SHOULD compare exhaustive and indexed search under the same qualification contract.

## 17. MVP boundary and relay

Implement a deterministic P/V prominence plugin, explicit C retention, protected candidate anchors, internal skip budgets, reversible projection, effective delta reconstruction and exhaustive reference search first. Defer learned predicates, multiple competing projections, general missing-VIP alignment and contextual graph-node skipping until baseline evidence exists.

Next specification: [SPEC-007 — Triggering Anchor and VIP Frame Construction](SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md). Further research: [EXT-003 — From Dynamic Filler Words to Contextual Structural Nodes](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md).

> Preserve structural existence, qualify computational importance explicitly, and evolve qualification methods without destabilizing the search mechanism.
