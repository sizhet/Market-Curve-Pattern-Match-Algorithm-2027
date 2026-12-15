# MCPMA-005 — Event Sequence Search and First-Phase Localization

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
Version: v0.1.0 | Core paper 005 | Status: proposed engineering architecture

![Event sequence search and merge localization](../figures/Fig-006-Event-Sequence-Search-and-Merge-Localization.png)

*Figure 006. Planned illustration of event encoding, reusable indexing, candidate generation, merge verification and downstream handoff.*

## Abstract

Searching a historical market curve for every occurrence of a target pattern is not necessarily a problem that should be solved by repeatedly comparing complete numerical curves. A market curve can first be expressed as a sequence of structurally important events: Peak, Valley, Cliff and Filler. This representation enables reusable symbolic indexes and sequence-search algorithms to localize plausible occurrences before expensive geometric and structural comparison. Adjacent-event deltas provide an anchor-independent numerical description; the triggering anchor is established through localization and becomes a reference for the second phase. A stable merge engine with a Control Plane-driven filler qualification plugin extends exact matching toward bounded near-aligned matching without erasing original evidence. This paper specifies the responsibility, algorithms, completeness conditions, complexity boundaries and validation requirements of this first phase. It proposes an engineering design, not a demonstrated trading advantage or measured search-speed result.

## 1. The practical problem

A market practitioner may recognize a familiar sequence of rises, retreats and renewed advances in a chart and ask where comparable formations occurred historically. The engineering task is to locate all plausible occurrences under an explicitly declared pattern definition, across one or many instruments, without manually inspecting every window.

A full numerical comparison at every possible starting point can be expensive and can prematurely impose a particular alignment, normalization or reference system. Conversely, searching only for a few symbolic letters can produce many accidental matches. MCPMA-2027 distributes these responsibilities:

| Phase | Responsibility | Principal output |
|---|---|---|
| 1 | Symbolic and local-delta localization | Candidate windows and anchor hypotheses |
| 2 | Anchor-based geometric qualification | Frame-qualified candidates |
| 3 | Pairwise structural fine matching | Qualified occurrences, scores and residuals |
| Evaluation | Historical impact and effectiveness | Separately validated market statistics |

Phase 1 is deliberately recall-oriented. It should not attempt to establish complete shape equivalence or predict future returns.

## 2. From curves to searchable event sequences

Let a curve be an ordered collection of observations `(t_i, y_i)`, with strictly ordered timestamps after an explicit duplicate-handling policy. An extraction method under Perspective `p` produces an ordered event stream `E_p = (e_0, ..., e_(n-1))`.

Each event has a stable identifier, original type, time or interval, representative price, source observation references, extraction version and associated CCC evidence. The basic alphabet is `P` (Peak), `V` (Valley), `C` (Cliff), `F` (Filler). A cliff may be an interval; its representative point and ordering relative to overlapping point events must be declared. Filler is a search qualification, not necessarily a distinct physical market phenomenon.

The searchable projection may contain a type token alone or a composite token such as `(type, direction, delta_bin, duration_bin)`. Rich numerical evidence remains accessible through the event identifier. Tokenization is a lossy projection, not a replacement for the original curve.

The target pattern is an ordered sequence of event requirements, with a designated anchor role and optional local constraints. The anchor is not a fifth alphabet symbol. It is a role assigned to a particular target event and mapped to a candidate event.

See [MCPMA-003](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md) for extraction and encoding semantics.

## 3. Adjacent delta: a reusable local reference

For consecutive extracted events with representative prices `z_j`, define

`d_j = z_j - z_(j-1)` for `j >= 1`.

The first event has no incoming delta within a standalone target; an external predecessor must not be silently imposed. Adjacent raw-sample deltas and adjacent extracted-event deltas are distinct objects. The latter may span many observations.

The adjacent-event delta is available before a target is submitted and does not require a candidate triggering anchor. It can therefore be indexed, cached and updated incrementally. Absolute differences are translation invariant but not scale invariant. Relative changes, log returns (positive prices only), volatility-normalized changes and quantized bins are alternative declared Perspectives, not interchangeable units.

A numerical bin boundary can separate otherwise similar events. If a tolerance-based delta constraint is used, the index must retrieve every intersecting bin, or the resulting recall limitation must be declared. Direction-only or type-only retrieval is a useful broad fallback.

Once a candidate anchor `a` is localized, the downstream reference becomes `D_j = z_j - z_a`. The two references are mathematically convertible; their availability and computational responsibilities differ. See [MCPMA-004](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md).

## 4. Canonical walkthrough

Use the common illustrative event-price sequence:

| Event index | Price | Incoming adjacent delta |
|---:|---:|---:|
| 0 | 100 | — |
| 1 | 110 | +10 |
| 2 | 103 | -7 |
| 3 | 112 | +9 |
| 4 | 106 | -6 |
| 5 | 115 | +9 |

For this teaching example, assume an explicitly supplied boundary policy qualifies the first and last points as V and P respectively. The event word is `V P V P V P`. In live extraction, endpoints are not automatically confirmed extrema; additional evidence or a provisional boundary status is required.

A translated candidate with prices `120,130,123,132,126,135` has the same adjacent deltas and symbolic word. A scaled candidate may retain the word while changing absolute deltas. A type-only search retains both; an absolute-delta search may exclude the scaled candidate. This is a deliberate Perspective choice, not an intrinsic property of pattern identity.

With the final event as anchor, the original anchor-relative deltas are `-15,-5,-12,-3,-9,0`. Including all six designated frame points, the signed Half-Magnitude is `44/6 = 7.3333...`. Phase 1 need not calculate this quantity to retrieve the candidate.

## 5. Index organization and candidate generation

The MVP should first establish a brute-force symbolic oracle, then introduce reusable indexes. Useful alternatives include:

- Inverted postings for individual event types or composite tokens.
- Contiguous q-gram postings for selective target fragments.
- Exact substring search using a linear-time string algorithm.
- A multi-pattern automaton for batches of exact symbolic targets.

An inverted posting is keyed by instrument, Perspective, extraction version and token, with sorted event positions. For a fixed-length contiguous target, a posting at position `j` for target offset `k` proposes start `j-k`. Intersect shifted posting lists or verify candidates from the rarest required token. Every candidate must be checked against the full target requirements and valid stream boundaries.

For exact matching, any mandatory contiguous fragment is a safe seed if its index is complete. For near-aligned matching, contiguous seeds may disappear due to allowed insertions. A seed must be proven mandatory under the selected matching semantics; otherwise use a broader seed or a fallback scan. With a protected anchor and only candidate-side filler skips, the anchor-type postings can enumerate anchor hypotheses, followed by bounded verification on both sides. Do not assume the rarest arbitrary q-gram remains safe after dynamic qualification.

Indexes must never join events across instruments, incompatible Perspectives, prohibited session boundaries or data discontinuities. Index freshness and coverage belong to the search result metadata.

## 6. Exact localization baseline

Let `T` be a target of length `m` and `E` a stream of length `n`. For a contiguous exact match, find every start `s` such that all `T[k]` satisfy the token predicate on `E[s+k]`, for `0 <= k < m`.

```text
for s in candidate_starts:
    if s < 0 or s + m > n: continue
    if any prohibited boundary in E[s:s+m]: continue
    if all required token and local-delta predicates hold:
        emit mapping(k -> s+k), anchor = s+target.anchor_index
```

The direct scan is an oracle for this exact definition, with worst-case O(nm) comparisons. For literal token equality, KMP can search in O(n+m) time; arbitrary tolerance predicates do not automatically satisfy the assumptions of its prefix-function construction. An index may reduce the number of candidate verifications, but its benefit depends on selectivity and data distribution.

Overlapping occurrences must be retained unless a separate, explicit deduplication policy applies. Returning only the first occurrence is insufficient for historical pattern research.

## 7. Merge engine and dynamic filler qualification

A stable merge engine advances ordered target and candidate cursors. The proposed extension is a plugin:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

The plugin determines whether an event is skippable for the current search Perspective and target context. It can consider prominence, magnitude, duration, extraction confidence, local noise, event type and protected roles. A downgrade preserves the original event and records the reason, method version and effective qualification.

For the initial deterministic MVP, prequalify candidate events under a frozen policy before verifying a window. Mandatory target events remain mandatory; optional target events, if supported later, require separate semantics. The protected anchor cannot be skipped. Construct the effective candidate sequence by skipping qualified fillers, subject to count, consecutive-count, elapsed-time and magnitude budgets. Match the effective sequence contiguously against the mandatory target sequence.

```text
verify(target, candidate_window, cp):
    effective = []
    skipped = []
    for event in candidate_window:
        if protected(event, cp): effective.append(event)
        else if isFiller(event, cp): skipped.append(event)
        else: effective.append(event)
    if not budgets_ok(skipped, candidate_window, cp): return REJECT
    if length(effective) != length(target.required): return REJECT
    for k in range(length(effective)):
        if not token_compatible(target[k], effective[k]): return REJECT
        if k > 0 and not delta_compatible(target, effective, k): return REJECT
    return candidate_with_mapping_and_skip_evidence
```

Window generation must enumerate admissible boundaries and anchor hypotheses, or state its restricted coverage. For fixed prequalification, an effective-stream index can locate contiguous matches and map them back to original event positions; target-dependent qualification may require per-target verification instead.

A mismatch-only greedy skip rule is not generally complete: a low-quality event of the same type as the next target event can be consumed when skipping it would yield a valid alignment. Prequalification avoids that ambiguity for its own deterministic semantics. If both retain and skip are permitted, use bounded alternative states or dynamic programming; a greedy scan alone is not an exhaustive verifier.

## 8. Delta consistency after skipping

Consider the candidate fragment `P(110), V(109), P(112), V(106)`. If the weak valley at 109 is skipped, the effective transition from 110 to 112 is +2, not the original incoming +3 at 112. If a policy also downgrades the preceding peak, a different effective sequence results. Alternation is not automatically restored by deleting one event; it must be an explicit constraint or qualification method.

For retained indices `u < v`, the effective adjacent delta is

`z_v - z_u = sum(d_j, j=u+1,...,v)`.

This identity holds for additive price differences. Log differences also telescope for positive prices; simple percentage returns compound rather than add. Quantized bins cannot generally be summed to recover exact differences. Use original prices or exact cached quantities.

This is an important example of sharing evidence while preserving phase-specific computational responsibilities.

## 9. Aligned, near-aligned and unaligned coverage

| Level | Semantics | Release scope |
|---|---|---|
| L1 | One-to-one ordered correspondence | Core MVP |
| L2 | Bounded candidate-side filler skips; later limited target omissions | Controlled extension |
| L3 | Partial, ambiguous or many-to-one correspondence | Research direction |

Missing observation, missed recognition, Perspective-dependent omission and genuine structural absence require different responses. A filler plugin cannot reconstruct a genuinely unobserved mandatory VIP. A strict symbolic search can lose such candidates before Phase 3. A broader retrieval path, explicit unknown-event state or localized re-extraction may be required.

For liquid, consistently sampled market series, L1 and limited L2 are reasonable starting assumptions, not established empirical coverage guarantees. General time series may require substantially richer alignment and uncertainty handling.

## 10. Candidate handoff contract

Each emitted candidate should include:

```text
CandidateLocalization {
  pattern_id, pattern_version, curve_id, data_version,
  perspective_id, extraction_version, search_policy_version,
  start_event_id, end_event_id, anchor_event_id,
  target_to_candidate_mapping, skipped_event_ids,
  original_evidence_refs, effective_delta_refs,
  event_time, confirmation_time, decision_available_time,
  localization_status, coverage_mode, residuals
}
```

A candidate is not a qualified occurrence. The anchor may remain a hypothesis if several mappings survive. Preserve distinct hypotheses until a declared downstream qualification or deduplication rule resolves them. A stable identity must include the pattern and relevant data/method versions; overlapping windows are not automatically duplicates.

Phase 2 receives original CCC references and its own frame policy. Phase 1 filler decisions do not automatically determine the frame point set or Phase 3 correspondence. A rejected candidate may be retained in a diagnostic audit stream without being forwarded as a normal candidate.

## 11. Online availability and incremental search

Historical extraction often uses observations after a peak or valley to confirm it. Record event time separately from confirmation time and the earliest decision-available time. In an online replay, an event must not participate in a search before its evidence becomes available. Provisional events may be searched only under an explicit provisional policy and must support revision or retraction.

Append-only confirmed events permit incremental postings and automaton state updates. If smoothing, corporate-action adjustments, late observations or revised extraction alter historical events, invalidate affected index ranges and dependent candidates. The dependency range must reflect the actual extraction method; a globally fitted method may require broad invalidation.

Store data adjustment policy and point-in-time availability. Do not use future-adjusted or revised information in a historical decision simulation unless its availability is explicitly justified.

## 12. Computational economics

Let `K` be the number of candidate windows generated, `L` their maximum event length, and `c_f` the bounded cost of a filler predicate. A deterministic fixed-window merge or prequalification scan costs O(L + m) when the predicate is constant-time, or O(L*c_f + m) otherwise. This is a per-window statement, not a global search bound.

Total cost includes extraction, index construction, postings retrieval, candidate enumeration, verification, deduplication and maintenance. A common symbolic word can generate O(n) or more window hypotheses depending on allowed boundaries. Alternative alignments may increase state space; bounded dynamic programming or explicit budgets control it, but pruning can reduce completeness.

For a cascade with N possible windows, phase costs c1, c2, c3 and conditional survival fractions r1, r2, an illustrative query cost is `N*c1 + N*r1*c2 + N*r1*r2*c3`. Index setup and maintenance are additional. This model is useful for planning experiments, not a measured speedup.

## 13. Search Control Plane

A versioned Search Control Plane should declare alphabet and extraction Perspective, delta units and tolerance, seed/index strategy, mandatory roles, filler method, skip budgets, allowed boundaries, missing-evidence behavior, overlap policy, candidate cap and coverage mode. Candidate caps and heuristic pruning must mark results as incomplete when they truncate the defined search space.

Settings should be frozen during a reproducible run. Adaptive settings may be learned on training data, but must be evaluated on independent data. Separate stable engine logic from replaceable qualification methods. A target-specific plugin should not silently mutate a shared global index.

## 14. Validation and acceptance tests

Use synthetic ground truth and an exhaustive oracle for each declared search semantics before market experiments. For exact matching, require equality of occurrence mappings between optimized search and the oracle. For deterministic filler matching, compare against exhaustive admissible-window enumeration using the same policy. For optional skip semantics, compare against an exhaustive or dynamic-programming alignment oracle on small cases.

Measure localization recall as retrieved ground-truth occurrences divided by all eligible ground-truth occurrences, using a declared mapping/window equivalence rule. Also report candidate expansion, candidate precision, latency, memory, build time, update cost and downstream survival. Report undefined ratios explicitly when denominators are zero.

Test translation, scale, bin boundaries, repeated words, overlapping occurrences, weak VIP insertions, same-type ambiguous skips, protected anchors, missing mandatory VIPs, session boundaries and late data. Compare type-only retrieval, composite tokens, exact scan, indexed retrieval and bounded filler qualification. Use chronological splits and point-in-time replay for market data. Recognition accuracy is not trading effectiveness.

## 15. Growing search-method intelligence

Historical localization results can become method-learning resources. A downstream false rejection may expose an inappropriate delta tolerance; a missed occurrence may expose an unsafe seed; a candidate explosion may expose a weak alphabet or overly permissive filler policy. Preserve the responsible stage, evidence and method version rather than treating all failures as generic search errors.

A proposed learning loop is: collect residuals → localize responsible method → propose alternatives → replay against frozen evidence → compare recall and cost → qualify or reject the alternative → version and distribute the method. Retain independent validation and rollback. Differential trees and Mountain-Echo search may later organize historical computations and group-level evidence, but their performance and completeness require separate experiments.

## 16. Generalization and boundaries

The central idea extends beyond financial curves: a stable sequence-search engine can operate on a domain-specific event language with context-dependent qualification. The analogous structural node in a workflow or trajectory is not necessarily safe to skip; dependencies, physical constraints and semantic roles must be preserved. This is a proposed transfer of engineering responsibility, not a claim that one merge algorithm solves arbitrary graph matching.

The research contribution is the integration of reusable local-reference encoding, recall-oriented localization, dynamic filler qualification and explicit downstream responsibility. Symbolic time-series search, inverted indexes, automata and sequence alignment are established technique families; novelty and comparative advantage of this particular integration remain to be evaluated.

## 17. Related repository assets and relay

- [MCPMA-006 — Dynamic Filler Qualification](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
- [SPEC-005 — Event Sequence Search and Merge Engine](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md)
- [SPEC-006 — Dynamic Filler Plugin](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md)
- [EX-004 — Merge Search Lab](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md)
- [EX-005 — Dynamic Filler Downgrade Lab](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md)
- [EXT-001 — General Unaligned Time Series](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md)
- [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md)
- [Baselines and related work](../research/BASELINES-AND-RELATED-WORK.md)

These are planned repository cross-references. Implementation, literature comparison and measured results remain open relay work.

## Conclusion

Phase 1 should locate broadly, preserve evidence and establish the reference required by downstream computation. Its strength is not that a symbolic word fully describes a market curve, but that a reusable event language can reduce the search space while leaving geometric and structural qualification to the appropriate stages. A stable merge engine, explicit coverage semantics and a learnable Control Plane provide a practical starting point for progressively growing search intelligence.
