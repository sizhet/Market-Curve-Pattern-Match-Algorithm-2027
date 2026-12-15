# MCPMA-006 — Control-Plane-Driven Dynamic Filler Qualification

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
Version: v0.1.0 | Core engineering paper | Proposed architecture, not an empirical performance report

![Control Plane and Dynamic Filler Qualification](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png)

*Figure 007. Stable sequence-search machinery, contextual event qualification, reversible evidence retention, and feedback-driven policy evolution. Planned architecture illustration.*

## Abstract

Two market curves may exhibit essentially the same structural pattern while differing in the number of minor peaks, valleys, or other events recognized by an extraction algorithm. Treating every extracted event as equally indispensable makes exact sequence search unnecessarily brittle. Treating every event as optional, however, destroys discrimination and may produce an excessive number of candidates. This paper proposes a middle path: a Control Plane qualifies low-importance VIP events as dynamic fillers for a particular search purpose, while a stable Merge Engine performs sequence localization. The original event evidence remains intact. Qualification is perspective-dependent, versioned, budget-constrained, and independently testable. The approach supports a restricted class of near-aligned matching without requiring unrestricted sequence alignment at the first search stage. It also establishes an interface through which historical evidence and downstream residuals may improve qualification methods over time.

**Keywords:** VIP events, dynamic filler, stop word, event language, merge search, control plane, near-aligned matching, method learning, structural intelligence.

## 1. The practical problem

A market practitioner may recognize two charts as similar even when one contains a small additional oscillation. An event extractor, by contrast, may encode the oscillation as an additional Peak–Valley pair. An exact symbolic search then sees different words and may miss a useful occurrence.

Consider a target sequence `P V P V P` and a candidate sequence `P V P V P V P`. The middle pair in the candidate might be a minor oscillation, rather than an indispensable part of the pattern. The search engine needs a controlled way to ignore that pair without losing the underlying observations.

The objective is not to declare small events universally irrelevant. It is to decide whether a particular event must participate in a particular localization operation.

## 2. Computational responsibility allocation

MCPMA-2027 divides the recognition task into three stages:

| Stage | Responsibility | Filler-related concern |
|---|---|---|
| Phase 1 | Event sequence localization | Which words must participate in search? |
| Phase 2 | Anchor-relative geometric filtering | Which VIPs define the geometric frame? |
| Phase 3 | Structural fine matching | Which correspondences, omissions and residuals matter? |

A Phase-1 filler is not necessarily a Phase-2 or Phase-3 filler. Each stage may apply its own qualification policy to shared event evidence. This avoids imposing the information needs of fine matching on the inexpensive localization stage.

The proposed decomposition is **Stable Merge Engine + Learnable Qualification Plugin + Evolving Control Plane**. The engine owns traversal and candidate enumeration; the plugin owns event eligibility; the Control Plane owns policy selection, budgets, protected roles and versions.

## 3. Static fillers versus dynamic fillers

A static filler is encoded as `F` by the extraction or encoding process. A dynamic filler is an event originally encoded as another type, such as `P`, `V`, or `C`, that is qualified as skippable for a particular operation.

Let an event record be `e_i = (id, t, y, type, CCC, provenance)`. Let `Q(e_i; θ, p, r)` denote its qualification under policy parameters θ, perspective p, and operation role r. The effective search token is:

```text
w_eff(e_i) = F          if Q(e_i; θ,p,r) = SKIPPABLE
             type(e_i) otherwise
```

The mapping is many-to-one and lossy as a search representation. It is not destructive because the original event record and qualification trace are retained separately. A protected event cannot be skipped even if a quality score is low.

## 4. The plugin contract

A minimal engine-facing interface is:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

A richer internal qualification result is recommended:

```text
QualificationResult {
  event_id, original_type, effective_type,
  decision: KEEP | SKIPPABLE | UNDETERMINED,
  quality_score, reason_codes, protected_role,
  perspective_id, policy_version, evidence_refs
}
```

The Boolean adapter returns true only for an authorized `SKIPPABLE` decision. An undetermined event is retained by default. The plugin must be deterministic for fixed inputs and policy versions, must not modify the source event, and must not access observations unavailable at the declared decision time.

For a reusable global index, qualification must be independent of the target and candidate anchor. Target-specific qualification may instead run in a candidate-local view, with a distinct policy identifier. A target-dependent policy must not silently invalidate the completeness assumptions of an index built under another policy.

## 5. Qualification evidence and Control Plane settings

Useful evidence includes prominence, local amplitude, duration, slope, extraction confidence, sampling quality, noise estimates, event type and structural role. A simple MVP may use threshold rules rather than a trained model.

```text
if protected(event): KEEP
else if evidence_insufficient(event): UNDETERMINED
else if event.type == F: SKIPPABLE
else if prominence < min_prominence
        and duration <= max_minor_duration: SKIPPABLE
else: KEEP
```

This is an illustrative policy, not a recommended universal trading threshold. Prominence and duration must be defined in compatible units and under a declared extraction perspective. A low recognition confidence alone should not be interpreted as proof of low structural importance.

The Control Plane records the price basis, time scale, normalization, extraction version, thresholds, eligible types, protected roles, budget limits, missing-evidence behavior and policy version. A fixed policy snapshot is required for reproducible replay.

## 6. Reversible projection and Delta consistency

Phase 1 operates on an effective sequence, but the raw observations and original VIP records remain authoritative. For original adjacent VIP deltas `d_i = y_i - y_(i-1)`, if retained indices are `j < k`, the new adjacent delta is:

```text
D(j,k) = y_k - y_j = sum(d_i, i=j+1,...,k)
```

Thus removing a token from the effective view also changes the adjacency relation. Reusing an old delta attached to the next retained event is incorrect. Time deltas must be updated similarly. Prefix sums or direct access to retained endpoint values can support this operation.

The identity applies to additive price differences. Percentage returns require compounding, and log returns require a consistent positive price basis. Quantized delta tokens cannot generally reconstruct exact prices; retain numeric CCC evidence for recomputation.

## 7. Worked example: a minor oscillation

The canonical six-price dataset used throughout MCPMA-2027 is `[100, 110, 103, 112, 106, 115]`. Its adjacent deltas are `[10, -7, 9, -6, 9]`. For this paper, a separate synthetic variant inserts a minor oscillation between 103 and 112:

| Time | Price | Original role/type | Effective view |
|---:|---:|---|---|
| 0 | 100 | Start boundary | Retain boundary |
| 1 | 110 | P | P |
| 2 | 103 | V | V |
| 3 | 106 | P | F |
| 4 | 105 | V | F |
| 5 | 112 | P | P |
| 6 | 106 | V | V |
| 7 | 115 | P / designated terminal anchor | P |

Endpoint roles are explicitly assigned for this synthetic example; an endpoint is not automatically a confirmed local extremum. Assume the qualification policy recognizes the inserted 106–105 oscillation as minor and permits both skips. The original VIP word sequence `P V P V P V P` projects to `P V P V P`, matching the target word sequence.

The effective delta from 103 to 112 is +9, not +7 (the last original step). Indeed, +3 − 1 + 7 = +9. The inserted events remain available for later scoring. If the frame includes all original VIPs, its Half-Magnitude may differ from a frame using only retained VIPs; the Phase-2 policy must explicitly choose its own membership convention.

## 8. Merge Engine integration

The recommended first MVP uses deterministic prequalification, followed by exact matching over the projected stream. This is easier to test than a greedy mismatch-only skip rule.

```text
qualify and project events under a frozen policy
retain original indices and qualification traces
for each candidate start produced by the compatible index:
    compare required target words with projected words
    check delta predicates and protected roles
    check skipped-event budgets over the original span
    if all checks pass:
        emit candidate, correspondence, anchor, trace
```

An index hit is not a final match. Candidate enumeration must include every start permitted by the declared search semantics. Boundary handling must specify whether leading or trailing fillers belong to the occurrence; an MVP may define the occurrence span by its first and last matched required event.

A mismatch-only greedy implementation can fail when an optional word has the same type as the next required word but the correct alignment requires skipping it. For example, target `P V` and candidate `P_weak P_strong V` may require the second P as the match start. Prequalification resolves this example if the weak P is consistently downgraded. Where both interpretations are legitimate, bounded alternative alignments or a suitable dynamic program are needed. A single greedy path is not a completeness guarantee.

## 9. Filler budgets and protected structural roles

Without constraints, a search may connect unrelated events across long periods. The Control Plane therefore limits skipped-event count, consecutive skips, skipped time span, and optionally accumulated absolute movement associated with skipped events. The precise movement accounting must avoid double-counting shared intervals.

Protected roles may include the designated triggering anchor, required target landmarks, mandatory cliff events and explicit boundaries. The candidate anchor is protected once designated; if designation is not yet available, the search must retain potential anchor events or enumerate anchor hypotheses rather than assuming a known reference.

Budgets are evaluated over original event indices, not merely over the projected stream. A budget violation is a localization rejection under the current policy, not evidence that the underlying market pattern is absent.

## 10. Multiple perspectives and uncertainty

An event can be essential at an intraday perspective and negligible at a weekly perspective. Even within one time scale, a reversal pattern and a continuation pattern may assign different importance to the same event.

Maintain a shared event store and separate qualification views keyed by perspective and policy. Parallel policies can be evaluated where uncertainty justifies the additional cost. Deduplicate equivalent occurrences while preserving the evidence of which policies discovered them.

Dynamic filler qualification addresses extra or optional observed events. It does not reconstruct a genuinely missing observation or an unrecognized indispensable VIP. Observation Missing, Recognition Missing, Perspective Missing and Structural Missing require different remedies. A downstream residual may request local re-extraction or a perspective change; unresolved evidence should remain explicitly uncertain.

## 11. Complexity and computational economics

For a fixed candidate span of n events and a target of m words, deterministic qualification and a single sequential comparison can be implemented in O(n+m) time when each plugin call and delta lookup is bounded constant time. This is a per-span statement, not a bound on the total search across a database. Index construction, overlapping candidates, policy variants, expensive feature extraction and alternative alignments add costs.

Let N be the number of baseline candidates, N' the number under dynamic qualification, c_q the additional qualification cost, and c_d the average downstream cost. The extra downstream burden is approximately `(N' - N) c_d` if downstream costs are otherwise comparable. Increased recall may justify this burden, but it is not automatically an efficiency gain. Evaluate the complete cascade, including reusable preprocessing and memory costs.

## 12. Feedback and growing qualification intelligence

The proposed learning loop is:

```text
Policy proposal → localization → frame filtering → fine matching
      ↑                                      ↓
      └── validated residuals and counterexamples ──┘
```

Store the original events, qualification decisions, correspondence, downstream residuals, policy version and independent labels where available. Useful counterexamples include a correct occurrence lost by a downgrade, a useful occurrence recovered by a downgrade, and a false candidate introduced by excessive skipping.

A downstream rejection is diagnostic evidence, not necessarily a ground-truth negative. A downstream acceptance is likewise not proof of market profitability. Method generation, execution and validation remain separate responsibilities. Compare candidate policies on development data and promote them only after independent validation; retain prior versions and rollback capability.

## 13. Benchmark design

Compare exact matching, static filler removal, deterministic dynamic qualification, mismatch-only greedy skipping, and a bounded edit-alignment baseline under comparable extraction and candidate definitions.

| Metric | Purpose |
|---|---|
| Localization recall | Fraction of labeled occurrences recovered |
| Candidate precision | Fraction of emitted candidates corresponding to labeled occurrences |
| Candidate expansion | Candidate count relative to the exact-search baseline |
| Incorrect downgrade rate | Fraction of independently labeled indispensable events skipped |
| Budget violation rate | Frequency of rejected overextended matches |
| End-to-end cost | Index, qualification, localization and downstream time and memory |
| Policy stability | Sensitivity to threshold, scale and sampling changes |

Use synthetic insertion, noise, missing-event, protected-anchor and equal-type ambiguity cases first. Then use chronologically separated market replay, with confirmation times and decision-available times recorded. Report uncertainty and results by instrument, regime and perspective. Avoid tuning on the final test period.

## 14. Acceptance criteria and failure handling

The initial implementation should reproduce the worked example, preserve every original event, recompute effective adjacent deltas, enforce protected roles and budgets, and reproduce identical results under a frozen policy. A brute-force reference enumerator over the same deterministic projected representation should agree with the optimized engine on small test cases.

Test no fillers, all eligible fillers, unknown evidence, zero budget, repeated identical words, overlapping candidates, missing observations, policy changes and endpoint anchors. Reject invalid configurations explicitly. A policy with insufficient evidence should retain the event or route the case for review, rather than silently discard it.

Performance and recall targets should be established against measured baselines, not asserted in advance.

## 15. Generalization: from stop words to contextual structural nodes

The wider SI hypothesis is that structural membership and operational importance are distinct. A generalized interface might be `isSkippable(node, controlPlane)`. It could apply to event sequences, trajectory channels, generic containers and calling paths.

The analogy is not a license to delete arbitrary nodes. Graph connectivity, causal dependencies, required operations and safety constraints must remain valid. A skipped calling-path node may still be indispensable to execution. Each domain requires its own qualification semantics and invariants.

This extension connects Language Scaling, stable learnable interfaces, Flow Intelligence Units and growing method learning. It is a proposed research direction, not a demonstrated universal algorithm.

## 16. Claims, limitations and research status

- **Mathematical identity:** retained adjacent price differences equal the sum of intervening original additive differences.
- **Engineering proposal:** separate a stable Merge Engine from a versioned qualification plugin and Control Plane.
- **Testable hypothesis:** controlled dynamic qualification can improve localization recall at an acceptable candidate-expansion and total-computation cost relative to fixed exact search.
- **Boundary:** the method does not solve arbitrary unaligned matching, missing evidence recovery, causal inference or market prediction.
- **Evidence status:** the examples are constructed illustrations. No implementation benchmark or historical profitability result is reported here.

## 17. Repository connections and conclusion

- [MCPMA-003 — VIP Events and Market Curve Event Language](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)
- [MCPMA-004 — Reference Decoupling](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-005 — Event Sequence Search](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
- [SPEC-006 — Dynamic Filler Plugin and Qualification Control](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md)
- [EX-005 — Dynamic Filler Downgrade Lab](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md)
- [EXT-002 — Missing VIP Intelligence](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md)
- [EXT-003 — Contextual Structural Nodes](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md)
- [Research hypotheses](../research/TESTABLE-HYPOTHESES.md)

These links follow the planned repository structure; companion assets may still be under preparation.

Dynamic filler qualification is a small interface with potentially substantial architectural consequences. Rather than forcing a generic search engine to solve every domain-specific alignment problem, it assigns contextual importance to a dedicated, evolvable computational unit. The result is a testable path from exact symbolic localization toward controlled near-aligned search, while preserving the evidence required for downstream qualification and future method learning.
