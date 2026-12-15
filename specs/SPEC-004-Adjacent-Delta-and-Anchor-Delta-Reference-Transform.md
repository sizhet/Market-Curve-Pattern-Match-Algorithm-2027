# SPEC-004 — Adjacent Delta and Anchor Delta Reference Transform

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification defines the reference transformations used by the three-phase MCPMA search architecture. Phase 1 uses locally available adjacent differences to support generic event-sequence localization. Phase 2 uses a common triggering anchor to construct a geometric frame. Phase 3 consumes qualified frame descriptors and explicit structural correspondence.

The specification separates mathematical equivalence from computational responsibility. Adjacent and anchor differences encode related information, but their availability, indexing opportunities, dependencies and qualification purposes differ. Neither representation should overwrite the original observations.

Normative terms MUST, SHOULD and MAY describe requirements, recommendations and optional behavior for the proposed MVP, not capabilities of an existing implementation.

## 2. Reference-decoupled responsibility

| Contract | Reference | Availability | Responsibility |
|---|---|---|---|
| Sample adjacent delta | Previous raw sample | After both samples are available | Local observation change |
| Event adjacent delta | Previous ordered event | After event confirmation | Structural sequence description |
| Effective adjacent delta | Previous retained event | After filler qualification | Generic search |
| Anchor delta | Selected triggering anchor | After anchor qualification | Frame comparison |
| Pairwise residual | Corresponding target and candidate members | After correspondence | Fine qualification |

The engine MUST distinguish these contracts even when their numerical values coincide. In particular, sample adjacency is not event adjacency. An anchor role is not a new event token.

## 3. Input contract and ordered membership

Let an ordered member sequence be `M = [(id_i, x_i, y_i)]` for `i = 0,...,n-1`, where x is a declared time coordinate and y is a finite price or a declared transformed price. Each member MUST reference its source observation or event revision. The sequence MUST identify its curve snapshot, perspective, membership policy, unit, adjustment policy and observation cutoff.

For point events, x and y refer to the representative sample. For interval events such as Cliff, the projection to a representative point MUST be explicitly configured; the original interval and its CCC remain available. The baseline transform uses point members only unless a compatible projection is declared.

Members MUST have a deterministic total order. Equal timestamps require an explicit tie-break rule; they do not justify division by zero in rate metrics. A gap splits the sequence unless a separately qualified gap policy permits a bridge. Missing or nonfinite values MUST NOT be silently replaced by zero.

## 4. Adjacent delta contract

For `i >= 1`, define:

```math
 d_i = y_i-y_{i-1},\qquad e_i=x_i-x_{i-1}.
```

The first member has no predecessor within the declared sequence; its adjacent deltas are null, not zero. A predecessor outside the window MAY be represented by a distinct boundary descriptor but MUST NOT silently change this convention.

Adjacent differences are signed. Positive price delta means an increase in the declared y coordinate. Time differences use the declared time unit and calendar. The sequence may be indexed using quantized descriptors, but exact differences and quantization settings MUST be retained separately. Quantized differences are not a lossless basis for reconstruction.

For a fixed ordered sequence, computing all adjacent deltas takes O(n) time and O(n) output storage. An individual value revision affects at most its two adjacent edges if membership and order remain unchanged. Extraction or membership changes can have a wider dependency footprint.

## 5. Effective adjacency after filler qualification

Let retained member indices be `j_0 < j_1 < ... < j_k`. The effective adjacent price delta is:

```math
 d^{eff}_r=y_{j_r}-y_{j_{r-1}}=\sum_{i=j_{r-1}+1}^{j_r}d_i.
```

The same identity holds for time differences. It applies only to exact differences over a connected sequence in a compatible coordinate system.

For example, in the canonical sequence `[100,110,103,112,106,115]`, retaining indices `[0,1,4,5]` yields `[100,110,106,115]` and effective deltas `[null,10,-4,9]`. The -4 edge combines -7, +9 and -6. Copying the original delta -6 at index 4 would be incorrect.

The example is a membership-transform test, not a claim that those particular members are valid filler events. SPEC-006 governs qualification. The original event records and downgrade reasons MUST be preserved. Phase 1 effective membership MUST NOT automatically determine Phase 2 frame membership.

## 6. Anchor delta contract

Given a qualified anchor `a` with coordinates `(x_a,y_a)`, define:

```math
 D_i=y_i-y_a,\qquad E_i=x_i-x_a.
```

The anchor may be a member of the frame or a separately referenced observed point. The MVP uses a single observed, protected anchor and explicitly records whether it belongs to the frame. If it belongs, its own deltas are zero. If it does not, no artificial zero-valued member is inserted.

The anchor MUST have a stable revision reference, a role, an availability timestamp and compatible units. An unconfirmed or ambiguous anchor produces UNRESOLVED, unless a declared alternative-anchor method returns separate candidate hypotheses. Future observations MUST NOT be used to qualify an anchor for an earlier decision.

## 7. Exact reference transformation

Define the prefix array `P_0=0`, `P_i=sum(d_k, k=1..i)`. For an anchor that belongs to the same connected sequence:

```math
 D_i=P_i-P_a.
```

Equivalently:

```math
 D_i=\begin{cases}
 -\sum_{k=i+1}^{a}d_k & i<a,\\
 0 & i=a,\\
 \sum_{k=a+1}^{i}d_k & i>a.
 \end{cases}
```

The inverse is `d_i=D_i-D_(i-1)`. The corresponding time identities hold for E and e. Absolute prices can be recovered as `y_i=y_a+D_i` only when the anchor price is known. Adjacent deltas alone do not identify the absolute price level.

An external anchor requires a compatible absolute reference or a qualified connecting difference. Disconnected segments MUST NOT be joined by prefix subtraction. For different memberships, transform by stable member references or exact source coordinates, never by assuming identical array positions.

Prefix construction costs O(n); each connected reference query costs O(1). Materializing n anchor deltas still costs O(n). Direct subtraction from stored coordinates is equally valid and is the recommended numerical reference implementation.

## 8. Progressive reference formation

![Adjacent and anchor delta references](../figures/Fig-004-Adjacent-Delta-and-Triggering-Anchor-Delta.png)

The phase boundary MUST carry the candidate interval, member references, anchor hypothesis, confirmation time, evidence coverage and the resolved search contract. Phase 2 qualifies the anchor before constructing its frame. Phase 3 establishes correspondence before computing pairwise residuals.

![Progressive reference formation](../figures/Fig-005-Reference-Availability-and-Progressive-Reference-Formation.png)

```text
Raw evidence -> Adjacent descriptors -> Event localization
             -> Candidate + anchor hypothesis
             -> Qualified anchor -> Anchor frame
             -> Correspondence -> Pairwise residuals
```

A downstream reference is progressively established by upstream results. This does not imply that anchor-based indexing is universally impossible: pre-enumerated anchors or alternative architectures may support it. The baseline avoids requiring a candidate-specific anchor before its localization.

## 9. Canonical mathematical fixture

Use six synthetic frame members at times 0 through 5, with the final member as anchor. These are frame members, not an assertion that all six are confirmed P/V events under SPEC-002.

| i | x | y | Adjacent price delta | Anchor price delta | Anchor time delta |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 100 | null | -15 | -5 |
| 1 | 1 | 110 | 10 | -5 | -4 |
| 2 | 2 | 103 | -7 | -12 | -3 |
| 3 | 3 | 112 | 9 | -3 | -2 |
| 4 | 4 | 106 | -6 | -9 | -1 |
| 5 | 5 | 115 | 9 | 0 | 0 |

The prefix array is `[0,10,3,12,6,15]`. Subtracting 15 gives the anchor delta array. The price sum is 646, and the anchor delta sum is -44. Half-Magnitude is therefore `115-646/6 = 22/3`.

Changing the anchor to index 3 while retaining the same frame yields `[-12,-2,-9,0,-6,3]`. The new H is `13/3`. This is a reference-change test, not a recommendation to select index 3 as a market trigger.

## 10. Half-Magnitude and reusable statistics

For a nonempty frame F with n members and sum S:

```math
 H=y_a-S/n=-\frac{1}{n}\sum_{i\in F}D_i.
```

H is signed, not an absolute magnitude. The frame membership and anchor inclusion policy MUST accompany the result. With a qualified sum and count, H is an O(1) query. Building or updating those statistics is a separate cost. An arbitrary filtered subset cannot be assumed to have an available prefix sum.

For fixed membership and an anchor change from y_a to y_b, `H_b=H_a+y_b-y_a`. For revisions to member values, `H'=H+Delta_anchor-Delta_sum/n`. If the anchor is itself a changed member, its change contributes to both terms. For insertions or deletions, update both sum and count and recompute the quotient; an empty frame is unresolved.

See SPEC-007 and SPEC-008 for framing and filtering qualification. Equality of H is not sufficient evidence of structural equivalence.

## 11. Normalization and coordinate compatibility

For a common affine transform `y'=alpha*y+beta` with positive alpha, adjacent deltas, anchor deltas and H are multiplied by alpha. Translation alone leaves them unchanged. Scaling is not automatically removed. Negative alpha reverses signed directions and may invalidate P/V roles; it is outside the baseline price transform.

Alternative perspectives include raw price difference, anchor-relative difference (divide by nonzero anchor price), log-price difference (positive prices only), and volatility-adjusted difference (positive, point-in-time scale). These are distinct metric contracts. Nonlinear transforms MUST be applied to coordinates before differencing, or implemented by a mathematically equivalent qualified method. Raw adjacent differences cannot simply be summed to obtain log differences.

Target and candidate comparisons MUST use compatible normalization, units, time coordinates and corporate-action adjustment conventions. Cross-instrument absolute price comparisons require explicit qualification. Scale estimates MUST be available at the decision cutoff.

## 12. CCC data contract

The following illustrative JSON record extends the general CCC contract in SPEC-001. References are synthetic placeholders, not published registry entries.

```json
{
  "ccc_id": "canonical-anchor-delta-2",
  "revision_id": "r1",
  "subject_ref": "fixture:T:member:2@r1",
  "metric_id": "anchor_delta_price",
  "value": -12,
  "unit": "synthetic_price_unit",
  "perspective_ref": "anchor-frame@0.1.0",
  "method_ref": "direct-subtraction@0.1.0",
  "settings_ref": "canonical-transform@r1",
  "reference_ref": "fixture:T:member:5@r1",
  "snapshot_id": "fixture-T@r1",
  "available_at": "2026-01-01T00:00:05Z",
  "quality_status": "QUALIFIED",
  "uncertainty": null,
  "evidence_refs": ["fixture:T:member:2@r1", "fixture:T:member:5@r1"],
  "dependency_refs": ["fixture:T:membership@r1", "canonical-transform@r1"],
  "provenance": {"kind": "synthetic_fixture"}
}
```

Production records MUST resolve all dependencies and use a declared availability convention. Null uncertainty is not proof of exact observation; it indicates no separate uncertainty estimate in this fixture.

## 13. Interfaces and reference algorithm

```text
computeAdjacent(members, resolvedContract)
    -> DeltaSequence | Unresolved

projectEffective(originalSequence, qualificationReport)
    -> EffectiveSequence + DeltaSequence | Unresolved

transformToAnchor(members, anchorRef, frameContract)
    -> AnchorDeltaFrame | Unresolved

transformToAdjacent(anchorFrame, adjacencyContract)
    -> DeltaSequence | Unresolved
```

```text
transformToAnchor(M, anchor, C):
    validate snapshot, units, membership, ordering and cutoff
    resolve anchor and verify role, availability and compatibility
    if required evidence missing: return UNRESOLVED(reason)
    for member in M:
        emit (member.ref, member.x-anchor.x, member.y-anchor.y)
    attach method, settings, reference and dependency revisions
    return frame
```

The inverse requires a common anchor, compatible coordinates and declared adjacency. It cannot restore skipped members from an effective sequence alone. These interfaces are language-neutral design contracts, not implemented APIs.

## 14. Control plane and numerical policy

Suggested fixture settings:

```yaml
reference_transform:
  version: 0.1.0
  price_coordinate: raw_price
  time_coordinate: elapsed_seconds
  adjacency: ordered_members
  first_delta: null
  gap_policy: split
  anchor_policy: single_observed_protected
  anchor_in_frame: true
  numeric_policy:
    arithmetic: decimal_or_float64
    absolute_tolerance: 1.0e-9
    relative_tolerance: 1.0e-12
```

These tolerances are illustrative test settings, not universal market defaults. Use exact integer ticks or decimal arithmetic when required by the data contract. Floating-point comparisons SHOULD use a declared combined absolute/relative tolerance; conservative filtering bounds require outward rounding or an explicit error allowance. Quantization, rounding and normalization MUST be versioned. Tolerances for numerical equality are distinct from pattern qualification thresholds.

## 15. Incremental computation and reuse

Maintain exact source coordinates, ordered membership and optionally prefix or group statistics. A value change invalidates affected adjacent edges and anchor deltas that depend on the changed member. An anchor value revision can invalidate every materialized anchor delta in its frame. A change of anchor role invalidates anchor-dependent descriptors even if the raw prices remain unchanged.

A filler-policy change invalidates effective adjacency and affected search results, but does not automatically invalidate original observation CCC or an independently defined frame. A coordinate-policy change invalidates incompatible descriptors. Prefix arrays may require suffix updates; dynamic sum structures can reduce update costs but do not remove output materialization costs.

Reuse MUST be qualified by exact revision dependencies or a documented equivalent transformation. Historical snapshots remain immutable. Compare incremental results with full recomputation under identical settings. A stale result is not a valid negative search certificate.

## 16. Acceptance tests

| ID | Test | Expected result |
|---|---|---|
| A01 | Canonical adjacent sequence | null, 10, -7, 9, -6, 9 |
| A02 | Canonical anchor sequence | -15, -5, -12, -3, -9, 0 |
| A03 | Prefix versus direct subtraction | Equal within declared numerical tolerance |
| A04 | Inverse transform | Recovers original adjacent sequence |
| A05 | Translation by +20 | Both delta arrays and H unchanged |
| A06 | Positive scaling by 2 | Both price delta arrays and H doubled |
| A07 | Effective indices 0,1,4,5 | null, 10, -4, 9 |
| A08 | Anchor changed to index 3 | H = 13/3; original frame unchanged |
| A09 | Anchor outside frame | No artificial member; explicit reference |
| A10 | Missing sample or disconnected segment | No unqualified cross-gap transform |
| A11 | Unavailable anchor | UNRESOLVED; no future evidence |
| A12 | Mixed coordinate or adjustment policy | Reject incompatible contract |
| A13 | Quantized-only input | No claim of exact reconstruction |
| A14 | Empty frame | H unresolved; no division by zero |
| A15 | Anchor revised by +6, included in frame | H increases by 5 if other members fixed |
| A16 | Incremental update versus full rebuild | Equivalent results and dependency coverage |

All tests are proposed acceptance criteria. No execution or measured performance is claimed by this specification.

## 17. Research boundaries and related assets

The baseline fixes a deterministic point-member projection, single observed anchor, explicit coordinate system and immutable settings. Future work includes multiple anchors, uncertainty intervals, alternative time coordinates, missing VIP hypotheses, adaptive normalization and reference selection learning. Each extension must preserve evidence and independently qualify its computational semantics.

The general research hypothesis is that separating reference availability from downstream qualification can improve computational organization. This is not a claim of mathematical novelty for differencing or prefix sums, nor a guarantee of faster search. Benchmark against direct normalized subsequence matching and alternative indexing approaches under equivalent coverage and quality constraints.

Related assets:

- [MCPMA-004 — Reference Decoupling](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-007 — Anchor-Based Framing](../papers/MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md)
- [SPEC-001 — Data and CCC Schema](SPEC-001-Market-Curve-Data-and-CCC-Schema.md)
- [SPEC-002 — VIP Extraction](SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)
- [SPEC-003 — Pattern and Occurrence Model](SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md)
- [SPEC-005 — Sequence Search](SPEC-005-Event-Sequence-Search-and-Merge-Engine.md)
- [EX-003 — Two Delta Reference Systems Lab](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md)
- [EXT-006 — Progressive Reference Formation](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md)

**Engineering principle:** Preserve shared evidence, establish references when they become available, and assign each reference system its qualified computational responsibility.
