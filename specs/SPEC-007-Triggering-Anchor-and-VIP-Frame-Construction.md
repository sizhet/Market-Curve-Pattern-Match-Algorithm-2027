# SPEC-007 — Triggering Anchor and VIP Frame Construction

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.  
**Dependencies:** SPEC-001 through SPEC-006; MCPMA-007 and MCPMA-008.  
**Companion figure:** [Fig-008 — Triggering Anchor-Based VIP Framing](../figures/Fig-008-Triggering-Anchor-Based-VIP-Framing.png) (planned repository asset).

## 1. Purpose and scope

Phase 1 locates candidate structures using an event language and adjacent references. Phase 2 establishes a common reference for each candidate and constructs a geometric frame suitable for inexpensive qualification. This specification defines the handoff, anchor qualification, frame membership, coordinate transforms, summary resources, failure semantics and acceptance criteria.

The normative words MUST, SHOULD and MAY describe requirements of the proposed implementation, not claims about an existing implementation. The MVP uses one observed anchor per frame, deterministic membership, a fixed coordinate perspective and immutable evidence revisions. Multi-anchor hypotheses, learned framing and general unaligned matching remain extensions.

## 2. Computational responsibility

The search engine supplies candidate intervals and anchor hypotheses. The anchor qualifier verifies whether a hypothesis satisfies the target role and evidence contract. The frame constructor selects members under its own perspective and derives coordinates and descriptors. SPEC-008 owns the subsequent geometric filtering decision; SPEC-009 owns fine correspondence and structural scoring.

An anchor is a computational role, not a fifth event token. A qualified anchor does not imply a qualified occurrence, a trading signal or a profitable outcome. The same observation can serve as an anchor in one perspective and an ordinary member in another.

Phase 1 filler decisions MUST NOT silently determine Phase 2 membership. A skipped event may remain valuable geometric evidence. Conversely, a search-required member need not belong to every descriptor's member set. Explicit role constraints govern both cases.

## 3. Input contract

The constructor consumes a target revision, candidate localization record, curve snapshot and resolved frame settings. The candidate record MUST identify the original interval, effective sequence, matched and skipped member references, proposed anchor role bindings, extraction perspective, search policy and observation cutoff.

All references MUST resolve to compatible immutable revisions. The target template may be synthetic or historically observed; its coordinate basis and role definitions MUST be declared. A historical target used in replay must have been available at the simulated decision time.

Use half-open source intervals `[start, end)` with explicit endpoint member references. An anchor at the last included observation is valid; an anchor at the exclusive boundary is not. No implicit crossing of a gap, session boundary or missing-data segment is permitted unless the resolved contract explicitly supports it.

## 4. Anchor qualification

For each proposed anchor, verify:

1. The referenced observation exists within the candidate interval and snapshot.
2. The required target role is bound to that observation or event representative.
3. Its original structural type and role are compatible with the anchor policy.
4. Required observation and event-confirmation evidence is available at the cutoff.
5. Its coordinate values are finite and compatible with the frame basis.
6. It is protected against disallowed skipping and lies in an admissible segment.

The MVP requires a unique qualifying binding. No eligible binding with complete evidence yields `REJECT`; insufficient evidence or ambiguous eligible bindings yields `UNRESOLVED`; one eligible binding with no unresolved competing binding yields `QUALIFIED`. An invalid contract yields `INVALID_CONTRACT`, not a structural rejection. Never select the highest price merely because the role is called a triggering anchor.

A cliff is an interval event. If used as an anchor, its start, end or other observed representative MUST be specified by the role contract. The MVP does not invent an interpolated anchor. An endpoint can serve as an observed anchor without being falsely labeled a confirmed peak or valley.

## 5. Temporal evidence and reference availability

Keep `event_time`, `confirmation_time`, `available_at` and `decision_available_time` distinct. A local extremum requiring right-hand samples is not confirmed at its extremum time. A plateau representative likewise may require later observations.

For a frame constructed at cutoff T, every required evidence revision MUST satisfy `available_at <= T`. The earliest frame availability is the maximum availability of all required dependencies, including anchor qualification, member extraction and settings. Actual decision availability also includes processing and publication latency.

Retrospective frames MAY be built for research, but MUST be labeled retrospective and excluded from point-in-time decision replay when their evidence was unavailable. A frame may include observations after the anchor only if the role policy allows them and the decision time reflects their availability. The default MVP uses pre-anchor and anchor observations only.

## 6. VIP frame membership

Define a frame as an ordered set of member references M, a qualified anchor a, a coordinate perspective and a membership policy. The anchor and the membership set are distinct objects; whether the anchor contributes to a descriptor is explicit.

The baseline policy includes qualified P/V representatives and explicitly declared boundary members; it includes the anchor exactly once. Cliff representatives MAY be included under a separate declared policy. Preserve interval geometry and original event identities even when a point projection is used. Multiple events at the same observation MUST NOT silently duplicate its weight: the baseline point frame deduplicates by observation reference and retains all contributing role references.

Membership is selected from original evidence, not merely from the effective search token stream. Record excluded members and reasons. A required member with missing coordinates yields unresolved evidence, not a zero-valued coordinate. Optional exclusions are permitted only under a declared, compatible policy.

The target and candidate MUST use equivalent membership semantics for direct descriptor comparison. Equal counts alone do not establish equivalent roles or correspondence. A nonempty frame is required; minimum count and required roles are additional configurable constraints.

## 7. X/Y reference formation

Let each member have observed time x_i and value y_i, and let the anchor have coordinates (x_a, y_a). Define raw anchor-relative coordinates:

```text
X_i = x_i - x_a
Y_i = y_i - y_a
```

Time differences use a declared unit and clock basis (elapsed seconds, trading-session time or sample index). Price differences use a declared price basis and currency. A sample index is not interchangeable with elapsed time. Adjusted and unadjusted prices MUST NOT be mixed implicitly.

Under the raw perspective, adding a constant to all prices preserves Y_i; multiplying prices by a positive constant multiplies Y_i by that constant. The analogous translation identity holds for time. Raw coordinates are not scale invariant.

Optional normalized perspectives may use `Y_i/s_y` and `X_i/s_x` with finite positive scales, or log-price differences for strictly positive prices. Scale definition, fitting interval and availability MUST be recorded. The MVP uses raw price differences and one declared time basis. Normalized descriptors have separate metric identifiers; they are not silently substituted for raw descriptors.

## 8. Canonical mathematical fixture

Use the shared six-member fixture with sample-index time. These are explicitly declared frame members, not a claim that all six are confirmed local extrema.

| Index | Price | X relative to anchor | Y relative to anchor |
|---:|---:|---:|---:|
| 0 | 100 | -5 | -15 |
| 1 | 110 | -4 | -5 |
| 2 | 103 | -3 | -12 |
| 3 | 112 | -2 | -3 |
| 4 | 106 | -1 | -9 |
| 5 | 115 | 0 | 0 |

Anchor index = 5; member count n = 6; price sum S = 646; mean price = 646/6. The signed Half-Magnitude descriptor is:

```text
H = y_a - S/n = -mean(Y_i) = 22/3 = 7.333333...
```

If the anchor is excluded from membership, n = 5 and S = 531, giving H = 8.8. Both are mathematically valid but belong to different membership contracts. They MUST NOT be compared as if identical metrics.

A translated fixture `[120,130,123,132,126,135]` has the same raw Y coordinates and H. A scaled fixture obtained by multiplying all original prices by two has H = 44/3. A collision fixture `[100,112,101,112,106,115]` has the same H as the target but different Y coordinates. Thus frame summaries do not establish structural equivalence.

## 9. Frame descriptors and lazy construction

A frame may expose count, sum, mean, minimum, maximum, anchor value, time span, signed Half-Magnitude, upper/lower extent and dispersion. Each descriptor MUST identify its member set, metric, unit and reference. Signed H is not half of the peak-to-peak range and can be negative or zero.

For fixed membership and a compatible prefix-sum resource, count and sum over a contiguous range can be retrieved in constant time after preprocessing. Arbitrary sparse or target-dependent membership requires a compatible index or explicit aggregation. Do not claim constant-time construction for arbitrary frames.

A lazy frame MAY publish qualified anchor and sufficient summary statistics before materializing all member coordinates. It MUST retain a reproducible membership reference and dependency closure. Full coordinate materialization costs O(n) time and output space. The Phase 2 filter may consume the summary first; Phase 3 may request the full frame later.

## 10. Data contract

Illustrative JSON record (identifiers refer to synthetic fixture resources; not a complete executable JSON Schema):

```json
{
  "frame_id": "frame:canonical",
  "revision_id": "frame:canonical@1",
  "subject_ref": "occurrence:canonical@1",
  "snapshot_id": "synthetic:canonical@1",
  "anchor_ref": "sample:5@1",
  "anchor_role": "trigger",
  "anchor_status": "QUALIFIED",
  "membership_ref": "members:canonical-six@1",
  "member_refs": ["sample:0@1", "sample:1@1", "sample:2@1", "sample:3@1", "sample:4@1", "sample:5@1"],
  "anchor_in_membership": true,
  "perspective_ref": "raw-anchor-frame@0.1.0",
  "method_ref": "frame-constructor@0.1.0",
  "settings_ref": "canonical-frame-settings@1",
  "coordinate_basis": {"x_unit": "sample_index", "y_unit": "price_unit"},
  "summary": {"count": 6, "sum_y": 646, "anchor_y": 115},
  "descriptor_refs": ["ccc:canonical-half-magnitude@1"],
  "evidence_refs": ["evidence:canonical-anchor@1", "evidence:canonical-members@1"],
  "dependency_refs": ["synthetic:canonical@1", "canonical-frame-settings@1"],
  "quality_status": "COMPLETE"
}
```

Production records additionally MUST carry actual cutoff and availability timestamps, provenance and complete transitive dependency references under SPEC-001. Descriptor CCC records use the common CCC contract rather than treating the summary object as a substitute for provenance.

## 11. Control Plane settings

Illustrative baseline configuration; values are engineering choices, not calibrated market defaults:

```yaml
frame:
  method_ref: frame-constructor@0.1.0
  anchor:
    role: trigger
    source: observed_role_binding
    cardinality: one
    ambiguity_policy: unresolved
    protect: true
  membership:
    source: original_structural_evidence
    include_tokens: [P, V]
    include_declared_boundary_members: true
    include_anchor: true
    cliff_projection: disabled
    deduplicate_by: observation_ref
    min_count: 2
    post_anchor_members: false
    missing_required_member: unresolved
  coordinates:
    x_basis: sample_index
    y_basis: raw_price_difference
    normalization: none
  evidence:
    gap_policy: split
    require_point_in_time: true
  materialization: lazy
```

A resolved settings closure MUST include inherited settings, explicit overrides, metric revisions and numerical tolerance policy. Changing a frame policy creates a new revision. Thresholds for accepting H belong to SPEC-008, not the frame constructor.

## 12. Construction algorithm and interfaces

```text
qualifyAnchor(targetRevision, candidate, snapshot, contract)
    -> AnchorDecision

selectFrameMembers(candidate, anchorDecision, snapshot, contract)
    -> MembershipRecord | Unresolved

constructFrame(subjectRevision, anchorDecision, membership, contract)
    -> FrameRevision | Unresolved | InvalidContract

materializeFrame(frameRevision, requestedDescriptors)
    -> CoordinateFrame + CCCRecords | Unresolved
```

Baseline orchestration:

```text
buildFrame(target, candidate, snapshot, settings, cutoff):
    cp = resolveAndValidate(settings, snapshot, cutoff)
    if invalid(cp): return INVALID_CONTRACT
    a = qualifyAnchor(target, candidate, snapshot, cp)
    if a.status != QUALIFIED: return a.status with evidence
    M = selectFrameMembers(candidate, a, snapshot, cp)
    if incompleteRequiredEvidence(M): return UNRESOLVED with residuals
    if violatesMembershipContract(M): return REJECT with evidence
    stats = summarize(M, a, cp)
    return publishImmutableFrame(a, M, stats, cp, dependencies)
```

The target frame is constructed under the same semantic contract using its declared anchor binding. All failure results carry reasons and evidence references. No partial frame may masquerade as complete.

## 13. Numerical and qualification semantics

Use exact integer ticks or decimal arithmetic where supported; otherwise declare floating-point precision and tolerances. Validate finite values and positive scales. Use stable accumulation for long sequences and avoid catastrophic cancellation where practical, for example by summing anchor-relative differences directly. Never clamp signed H to zero.

For uncertain or missing required evidence, retain an unresolved result. Future interval-valued frames may provide conservative descriptor bounds if the uncertainty model is explicit. Such bounds must not be fabricated from missing data. A frame's successful construction certifies its data contract, not geometric similarity.

## 14. Incremental updates and reuse

Cache keys include subject revision, anchor binding, membership revision, coordinate basis, perspective, method, resolved settings and snapshot dependencies. Reuse only when SPEC-001 compatibility checks succeed.

For unchanged membership and n, if the anchor changes by delta_a and the member sum changes by delta_S:

```text
H_new = H_old + delta_a - delta_S/n
```

If the anchor is also a member and its observed price changes, include that change in delta_S. If membership changes, recompute count and sum or update both exactly. A new anchor role may change membership, so the fixed-membership identity alone is insufficient.

Corrections to source samples, extraction revisions, anchor confirmation or normalization scales invalidate affected frames and downstream descriptors. Appending data does not invalidate a sealed historical frame unless its dependencies or evidence eligibility change. Preserve old revisions for replay.

## 15. Residual routing and method learning

An ambiguous anchor routes a role-binding residual to Phase 1 or a qualified anchor-selection method. Missing observations route to evidence recovery; recognition residuals route to local VIP re-extraction; perspective mismatches route to an alternative extraction or framing perspective. Structural absence remains a structural residual. Do not silently substitute a nearby point.

Bound retries by an explicit budget and preserve attempted methods. A failed recovery remains unresolved. Alternative frames are separate hypotheses with their own provenance; they are not overwritten into a single apparently certain frame.

Future method learning may propose anchor-selection policies, membership rules, normalization and descriptor families. Compare proposals using fixed data partitions, localization recall, false rejection, computational cost and independent structural labels. Market outcomes are a separate validation layer. Promote only qualified revisions; retain baseline methods and rollback capability.

## 16. Acceptance tests

The following tests are proposed and have not been executed.

| ID | Fixture or condition | Expected result |
|---|---|---|
| A01 | Canonical six-member fixture | X and Y vectors exactly as in Section 8 |
| A02 | Canonical summary | n=6, S=646, H=22/3 within declared tolerance |
| A03 | Anchor excluded explicitly | n=5, S=531, H=8.8; distinct metric contract |
| A04 | All prices translated by +20 | Raw Y and H unchanged |
| A05 | All prices multiplied by 2 | Raw Y and H doubled |
| A06 | H-collision fixture | Same H, distinct coordinate frame |
| A07 | Anchor outside half-open interval | Reject with role/interval evidence |
| A08 | Two unresolved competing anchor bindings | UNRESOLVED, no arbitrary selection |
| A09 | Anchor confirmation after cutoff | No point-in-time qualified frame |
| A10 | Required coordinate missing | UNRESOLVED, no zero imputation |
| A11 | Phase 1 filler retained by frame policy | Original member included with provenance |
| A12 | P and cliff share representative | No duplicate observation weight under baseline |
| A13 | Different price or time bases | Incompatible comparison contract |
| A14 | Zero normalization scale | INVALID_CONTRACT |
| A15 | Anchor price +6, also included in fixed membership | H increases by 5 for n=6 |
| A16 | Lazy versus eager construction | Identical descriptors and member identities |
| A17 | Source correction | Affected frame and downstream CCC invalidated |
| A18 | Identical immutable inputs | Deterministic equivalent output and dependencies |
| A19 | Required post-anchor member under default policy | Contract violation, not silent inclusion |
| A20 | Signed H below zero | Negative value preserved |

Acceptance requires reproducible fixtures, deterministic decisions, provenance completeness and point-in-time replay checks. Performance and market effectiveness require separate benchmarks; no numerical speedup or predictive claim is made here.

## 17. Integration and research boundary

SPEC-004 supplies reference transforms; SPEC-005 and SPEC-006 supply candidate and qualification evidence. SPEC-008 consumes compatible frame descriptors for low-cost filtering. SPEC-009 consumes materialized frames and role correspondences for fine matching. SPEC-010 orchestrates these responsibilities as FIUs. SPEC-013 may organize compatible summaries into conservative group bounds; SPEC-014 governs settings revisions.

Related extensions include EXT-002 (missing VIP intelligence), EXT-004 (multi-scale perspectives), EXT-005 (alternative framing) and EXT-006 (progressive reference formation). The planned EX-006 laboratory exercises the canonical calculations. This specification defines an engineering baseline rather than a validated optimal framing method.

> Establish the reference only when its evidence is qualified; construct the frame under an explicit membership contract; preserve the resources needed for downstream comparison and future method evolution.
