# SPEC-002 — VIP Extraction and Event Word Encoding

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Proposed engineering specification  
**Dependencies:** [SPEC-001](SPEC-001-Market-Curve-Data-and-CCC-Schema.md), [MCPMA-003](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)

![VIP Events and Market Curve Event Language](../figures/Fig-003-VIP-Events-and-Market-Curve-Event-Language.png)

## 1. Purpose and scope

This specification defines a deterministic baseline for extracting Very Important Points (VIPs; termed “vary important points” in the original research discussion) and encoding market-curve events as searchable words. It separates structural observation, event recognition, symbolic encoding and purpose-specific qualification. The MVP targets regularly sampled market curves with explicit gaps and a fixed Perspective. General unaligned time series, learned extraction and adaptive Perspectives remain extensions. No predictive effectiveness is implied by extraction quality.

Normative MUST requirements below define the proposed implementation contract, not claims about an existing implementation.

## 2. Input contract

The extractor MUST consume a versioned curve snapshot under SPEC-001, with ordered samples, stable sample identifiers, observation and availability times, units, adjustment policy and missingness indicators. The selected price field and time coordinate MUST be declared. Duplicate timestamps require a declared aggregation or tie-breaking policy. Nonfinite values MUST NOT silently become zero. Missing observations and session boundaries partition the curve unless an explicit bridging method is qualified. No interpolation is permitted by default.

The caller supplies a resolved immutable extraction Perspective and observation cutoff. Only evidence available at that cutoff may enter a decision-time result. Retrospective extraction is permitted but MUST be labeled separately.

## 3. Four-layer representation

| Layer | Object | Responsibility |
|---|---|---|
| Observation | Curve samples | Preserve measured evidence |
| Structural | VIP events | Identify points and intervals |
| Language | Event words | Provide compact searchable symbols |
| Qualification | Effective event view | Apply purpose-specific eligibility |

Each word references its original structural event and associated CCC records. A word is not a substitute for its evidence. Qualification MUST NOT overwrite the original event type. Different Perspectives may produce different event sets from the same snapshot.

## 4. Event vocabulary and semantics

| Token | Meaning | Geometry |
|---|---|---|
| P | Peak | Local maximum point or plateau representative |
| V | Valley | Local minimum point or plateau representative |
| C | Cliff | Qualified rapid directional change over an interval |
| F | Filler | Optional non-VIP structural or contextual word |

C MUST carry direction (UP or DOWN) in CCC even when the coarse token is simply C. F may represent a deliberately encoded non-VIP interval; dynamic downgrading of P/V/C to effective F is a separate operation governed by SPEC-006. The baseline need not emit native F words for every ordinary sample. A triggering anchor is a role referencing an event or sample, not a fifth token. Endpoint membership in a frame does not imply that an endpoint is a confirmed extremum.

## 5. Extraction Perspective and settings closure

The following illustrative configuration is for synthetic data only; it is not a market-calibrated default or a registry commitment.

```yaml
perspective_id: vip-baseline
revision: 0.1.0
price_field: close
price_unit: price_unit
time_coordinate: elapsed_seconds
smoothing: {method: none}
extrema:
  left_samples: 1
  right_samples: 1
  min_local_prominence: 1.0
  plateau_policy: last_sample
  endpoint_policy: unconfirmed
cliff:
  max_duration_seconds: 60
  min_abs_delta: 8.0
  min_abs_rate: 0.1
  overlap_policy: retain_distinct_intervals
encoding:
  native_filler: none
  order: [reference_time, type_priority, stable_event_id]
  type_priority: [P, V, C, F]
gap_policy: split
```

All defaults, units, comparison inclusivity, smoothing alignment, tie rules and implementation versions MUST be resolved before execution. Invalid thresholds, negative durations or unknown policies MUST fail validation. Different sampling intervals require separately qualified settings; sample counts and elapsed durations are not interchangeable.

## 6. Preprocessing and temporal integrity

Maintain raw price y and optional analysis price z as distinct fields. The baseline uses z=y. A smoothing method MUST declare its support, edge behavior and availability delay. Centered smoothing and right-hand extrema confirmation use future samples relative to the event timestamp; they MUST NOT be treated as available at that timestamp. Corporate-action adjustments require point-in-time provenance where used in historical decision simulation.

Split at missing or disallowed gaps before computing local extrema or cliffs. The implementation MUST retain the mapping from analysis coordinates to original samples. Any normalization or resampling requires a versioned method and explicit units.

## 7. Peak and valley extraction

For an interior point i with complete left and right neighborhoods L and R, a strict peak satisfies z_i > max(z_j for j in L union R); a strict valley satisfies z_i < min(z_j for j in L union R). For a peak define local prominence p=min(z_i-min(L), z_i-min(R)); for a valley define p=min(max(L)-z_i, max(R)-z_i). Here min/max operate on analysis values. This is a local contrast descriptor, not the standard global topographic prominence algorithm.

Emit the event when p >= the configured threshold. For a plateau, first identify a maximal contiguous equal-value run, compare its value against complete neighborhoods outside both ends, then use the declared representative (last sample in the baseline). The confirmation time includes the required right neighborhood. Equality is exact under the declared numeric representation; a tolerance-based plateau method is a separate version. Endpoints without sufficient evidence remain unconfirmed. No forced alternation of P and V is required.

## 8. Cliff extraction

A simple baseline examines adjacent valid samples i-1 and i within a segment. Let d=z_i-z_(i-1), dt=t_i-t_(i-1). Emit C when 0 < dt <= max_duration, |d| >= min_abs_delta and |d|/dt >= min_abs_rate. Store both endpoints, signed delta, duration and rate. The reference sample is the end sample for this baseline. Availability is the maximum availability of all dependencies, including preprocessing support.

Multi-sample cliffs, cumulative change and merging adjacent same-direction cliffs are optional separately versioned methods. A cliff may overlap a peak or valley; the baseline preserves both and orders them deterministically. This avoids deleting legitimate evidence merely to force a single symbolic sequence. Overlap-aware search is a future extension.

## 9. VIP event and CCC contract

```json
{
  "event_id": "curve-A:peak:sample-1:vip-baseline",
  "revision_id": "event-rev-1",
  "original_type": "P",
  "curve_ref": "curve-A@1",
  "reference_sample_ref": "sample-1@1",
  "support_sample_refs": ["sample-0@1", "sample-1@1", "sample-2@1"],
  "perspective_ref": "vip-baseline@0.1.0",
  "method_ref": "local-extrema@0.1.0",
  "settings_ref": "resolved-settings-1",
  "snapshot_id": "snapshot-1",
  "event_time": "2026-01-05T14:31:00Z",
  "confirmation_time": "2026-01-05T14:32:00Z",
  "available_at": "2026-01-05T14:32:01Z",
  "quality_status": "CONFIRMED",
  "ccc_refs": ["local-prominence-1@1", "reference-price-1@1"]
}
```

This is an illustrative payload, not a replacement for SPEC-001. Event identity and revision identity are distinct. CCC may include raw and analysis price, local prominence, direction, duration, slope, support coverage and uncertainty. Cliff events additionally require start/end references. Unknown CCC values carry explicit status rather than fabricated numeric values. Recognition quality is not a calibrated probability unless calibration evidence exists.

## 10. Event word encoding and ordering

The encoder maps each confirmed eligible event to its original token. Sort by reference time, configured type priority and stable event ID. Preserve segment boundaries; search MUST NOT cross them by default. Each word stores event reference, token, reference coordinate, ordinal, Perspective and encoding revision. The first word of a segment has no adjacent delta. For successive words j-1 and j, compute dY=y_j-y_(j-1) and dX=t_j-t_(j-1) using the declared reference price field. Co-located words may have dX=0; no rate may be derived by dividing by zero.

These are adjacent EVENT deltas, not necessarily adjacent SAMPLE deltas. The compact token stream may be indexed independently of the richer CCC stream. Optional quantized delta symbols require explicit bins, boundary rules and versioning. Anchor-relative deltas are not required at this stage; see SPEC-004.

## 11. Dynamic filler and effective sequence

The encoder exposes original words to a qualification plugin, conceptually `isFiller(word, controlPlane)`. The original sequence remains immutable. An effective view records original token, effective token, decision reason, evidence and policy revision. Protected anchors cannot be downgraded by a policy that declares them mandatory. Filler budgets and unknown qualification handling are specified in SPEC-006.

For retained indices j and k, the effective adjacent delta is y_k-y_j, equal to the sum of original adjacent deltas between them when the coordinate system is unchanged. The effective time delta follows the same rule. Merely copying the last original delta is incorrect. Phase-1 downgrading does not automatically change Phase-2 frame membership or Phase-3 correspondence.

## 12. Canonical mathematical fixture

Use six synthetic samples at equally spaced times with prices [100,110,103,112,106,115]. Under strict one-neighbor extrema, no smoothing and a local prominence threshold of 1, the confirmed interior extrema are P at index 1, V at 2, P at 3, V at 4. Their local prominences are respectively 7, 7, 6, 6. Disable cliff emission for this isolated extrema fixture. The symbolic sequence is P V P V; its adjacent event deltas are undefined, -7, +9, -6. The final sample is not a confirmed peak under this extractor.

For the separate canonical six-member frame fixture, all six samples are explicitly designated frame members, with anchor index 5. Sample adjacent deltas are [undefined,10,-7,9,-6,9]; anchor deltas are [-15,-5,-12,-3,-9,0]. The sum is 646 and H=115-646/6=22/3. This fixture tests framing, not automatic VIP detection. Keeping these fixtures distinct prevents an endpoint convention from silently changing recognition semantics.

If the V at index 2 is downgraded for search, the effective sequence becomes P P V and its adjacent price deltas become undefined, +2, -6. This demonstrates arithmetic only; it does not assert that the downgrade is desirable.

## 13. Interfaces and reference pseudocode

```text
extractVIP(curveSnapshot, extractionPerspective, cutoff)
  -> EventSet + ExtractionReport
encodeEvents(eventSet, encodingPerspective)
  -> OriginalEventSequence
qualifyWords(originalSequence, searchControlPlane)
  -> EffectiveEventSequence + QualificationReport
updateExtraction(previousRevision, curveDelta, resolvedSettings)
  -> NewRevision + AffectedEventRefs
```

```text
validate(snapshot, settings, cutoff)
for segment in eligible_segments(snapshot, cutoff):
    analysis = preprocess(segment, settings)
    for plateau_or_point in extrema_candidates(analysis):
        if complete_support and qualifies_local_extremum:
            emit_point_event_with_dependencies()
    for adjacent_pair in analysis:
        if qualifies_cliff:
            emit_interval_event_with_dependencies()
    sort_events_by_declared_key()
    encode_original_words_and_adjacent_deltas()
publish_versioned_results_and_unresolved_boundary_report()
```

The report distinguishes invalid input, insufficient support, missing evidence, successful empty extraction and successful nonempty extraction. A missing observation is not evidence that a VIP is absent.

## 14. Incremental extraction and computational economics

For bounded local support, an appended or corrected sample affects only events whose support intersects the changed region, plus any new or changed segment boundaries and neighboring encoded deltas. Plateaus can extend beyond a fixed window; invalidation MUST follow their full dependency extent. Unbounded preprocessing or globally normalized settings may require full recomputation. Revisions MUST invalidate affected index entries, frames and downstream qualification records. Previously confirmed events may be reused only when their evidence and settings remain qualified.

For N samples and fixed neighborhood width w, a direct extrema scan costs O(Nw), adjacent cliff scanning O(N), and sorting E emitted events O(E log E). Ordered emission or merging may reduce ordering cost. Sliding-window extrema can improve the baseline under suitable policies. These are algorithmic bounds, not measured throughput. Report extraction, indexing, storage and update costs separately.

## 15. Multi-Perspective growth and learning

Multiple Perspectives may differ in smoothing, prominence, time scale, cliff definition or event vocabulary granularity. Each is independently versioned; correspondence between Perspectives is an evidence-bearing relation rather than assumed identity. A Phase-3 residual may request local re-extraction under a different Perspective, but the original result remains reproducible. Candidate methods may be generated from missed occurrences, noisy over-segmentation, unstable events or costly candidate expansion. Proposal, execution and independent validation remain separate FIU responsibilities.

Evaluate extraction stability, localization recall, candidate expansion, downstream false rejection and total cost. A more compact vocabulary is not automatically better. Learned policies require chronological validation and controlled promotion; no autonomous learning capability is claimed here.

## 16. Acceptance tests

| ID | Test | Expected result |
|---|---|---|
| A01 | Canonical strict extrema | P,V,P,V at indices 1–4 |
| A02 | Monotone segment | No confirmed interior extrema |
| A03 | Flat plateau with lower neighbors | One P at declared representative |
| A04 | Flat entire segment | No confirmed extremum |
| A05 | Missing sample | Segment split; no implicit bridge |
| A06 | Right support unavailable | Event remains unconfirmed |
| A07 | Cliff threshold equality | Inclusive qualification under declared policy |
| A08 | Cliff and peak overlap | Both retained, deterministic order |
| A09 | Co-located events | Zero time delta; no division by zero |
| A10 | Dynamic filler | Original event unchanged; effective delta recomputed |
| A11 | Identical input and settings | Identical semantic output and ordering |
| A12 | Historical correction | Incremental result equals full recomputation |
| A13 | Perspective revision | Distinct derived revision; raw evidence unchanged |
| A14 | Invalid settings or nonfinite input | Explicit failure or declared gap handling |
| A15 | Point-in-time replay | No event available before all dependencies |
| A16 | Protected anchor | No unauthorized downgrade |

These are proposed acceptance criteria. Implementations must publish actual test results and numerical tolerances before claiming conformance.

## 17. Integration and open residuals

Next: [SPEC-003 — Target Pattern and Occurrence Data Model](SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md). Related contracts: [SPEC-004](SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [SPEC-005](SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-006](SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [SPEC-014](SPEC-014-Control-Plane-Settings-and-Method-Versioning.md). Worked example: [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md). Research extension: [EXT-004](../extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md).

Open residuals include market-calibrated VIP thresholds, irregular sampling, multi-scale correspondence, missing VIP diagnosis, interval overlap semantics and adaptive extraction. Referenced future assets follow the planned repository structure and may not yet exist. This specification proposes a reproducible baseline; it does not establish novelty, market effectiveness or measured performance.

**Engineering principle:** Encode compactly for search, preserve richly for structural intelligence, and qualify explicitly for each computational purpose.
