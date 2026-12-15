# SPEC-001 — Market Curve Data and CCC Schema

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not an implemented or empirically validated standard  
**Scope:** Shared market observations, structural evidence, CCC records, provenance and dependency contracts

## 1. Purpose and normative language

This specification establishes the shared data substrate for the three-phase matching pipeline, market evaluation, dual differential trees, Mountain-Echo search and growing method intelligence. It separates observation from interpretation and makes every derived computation traceable to its inputs.

MUST and MUST NOT denote required behavior for a conforming MVP. SHOULD denotes a recommended behavior with documented exceptions. MAY denotes an optional extension. The examples are illustrative fixtures, not market observations or validated registry defaults.

## 2. Architectural responsibility

The data and evidence plane stores observations and versioned computational resources. The computational plane derives CCC and performs qualification. The control plane resolves Perspectives, methods, thresholds and resource policies. No data record may silently substitute one Perspective for another.

| Layer | Objects | Responsibility |
|---|---|---|
| Observation | Curve, Sample, MarketEvent | Preserve source evidence |
| Structural | VIPEvent, EventWord | Represent detected structure |
| Derived CCC | Delta, Frame, Descriptor | Express purpose-specific characteristics |
| Qualification | Correspondence, Score, Decision | Evaluate candidates under explicit policies |
| Organization | Group, Envelope, Dependency | Support search, inheritance and reuse |

The layers are logical, not a requirement for separate databases. A single-process MVP MAY use immutable records and indexed local storage.

## 3. Identity, time and numeric conventions

Every persistent object MUST have a stable logical identifier and immutable revision identifier. References MUST resolve to a specific revision, not an implicit latest version. A snapshot identifies the revisions visible to a computation. IDs are opaque strings; display names are not identifiers.

Production timestamps MUST use UTC RFC 3339 strings with explicit offsets (canonical output uses Z). Exchange calendar, session and source timezone MUST be retained separately. Event time, observation availability, ingestion time and decision availability are distinct. Ingestion time alone does not establish historical availability. Synthetic fixtures MAY use integer time coordinates explicitly identified as synthetic steps.

Prices MUST carry currency, unit, adjustment basis and numeric representation. Decimal strings are recommended for persisted price values; calculations MAY use floating point with declared tolerances. NaN and infinity MUST NOT be serialized as numeric evidence. Missing values are null with an explicit reason, never zero by default. Comparisons MUST use compatible units, scales and adjustment bases or a documented conversion.

## 4. Market curve and observation schema

| Field | Type | Requirement |
|---|---|---|
| curve_id, revision_id | string | Required |
| instrument_id, venue_id | string | Required; synthetic identifiers permitted |
| currency, price_unit | string | Required |
| price_basis | enum | RAW, SPLIT_ADJUSTED, TOTAL_RETURN, OTHER |
| adjustment_ref | reference or null | Required for adjusted data |
| sampling | object | Interval, calendar, session, bar convention |
| source_ref | reference | Source and acquisition provenance |
| snapshot_id | string | Immutable visible data snapshot |
| samples | ordered references | Sample revisions |

A sample contains sample_id, revision_id, curve_id, event_time, available_at, ingested_at, value, quality_status and source_ref. OHLCV fields MAY be supplied; the selected price field MUST be specified by the Perspective. A bar's time label MUST NOT be treated as the time its closing value became known.

```json
{
  "sample_id": "sample-006",
  "revision_id": "sample-006-r1",
  "curve_id": "curve-demo",
  "event_time": "2026-12-15T15:35:00Z",
  "available_at": "2026-12-15T15:35:01Z",
  "ingested_at": "2026-12-15T15:35:02Z",
  "value": "115.00",
  "quality_status": "OBSERVED",
  "source_ref": "synthetic-fixture-v1"
}
```

This record is synthetic. For a selected series, sample ordering MUST be deterministic. Duplicate timestamps require an explicit sequence or aggregation policy. Revisions MUST preserve previous evidence. Session gaps, halts and absent observations MUST NOT be silently interpolated.

## 5. Quality and missing evidence

The observation quality vocabulary is OBSERVED, ESTIMATED, MISSING, INVALID and UNKNOWN. An estimate MUST reference its generating method and evidence. An invalid observation is retained for audit but excluded from ordinary numerical computation. UNKNOWN means that quality cannot yet be established.

Structural missingness is a separate classification: OBSERVATION_MISSING, RECOGNITION_MISSING, PERSPECTIVE_MISSING, STRUCTURAL_MISSING or UNDETERMINED. A diagnosis is itself a derived assertion with evidence and confidence semantics. Absence of evidence is not evidence of absence. A downstream FIU MAY request additional evidence or re-extraction rather than manufacture a VIP.

## 6. VIP and event language records

VIPEvent is a detected structural object, not a raw sample. Its fields include event_id, revision_id, curve_ref, original_type, support_sample_refs, start_time, end_time, representative_sample_ref, detection_method_ref, perspective_ref, confirmation_time, available_at, quality and CCC references.

The initial event vocabulary is P (Peak), V (Valley), C (Cliff), F (Filler). P and V typically identify point roles; C may describe an interval. The extraction method MUST declare interval representation and overlap rules. An anchor is a role assigned within a target or occurrence, not a fifth event token.

EventWord references its source VIP and carries original_type, effective_type, qualification_ref, sequence_position and effective adjacent delta reference. Dynamic Filler Qualification MUST preserve original_type and source evidence. It MUST record the reason, policy revision and protected-role checks. Phase-1 downgrading MUST NOT implicitly remove a member from a Phase-2 frame or Phase-3 correspondence.

## 7. General CCC record contract

CCC is used here as the SI research vocabulary for explicit, purpose-qualified structural descriptors. This specification defines a local interoperability envelope rather than imposing a universal expansion or ontology for CCC.

| Field | Meaning |
|---|---|
| ccc_id, revision_id | Immutable descriptor identity |
| subject_ref | Object or group being described |
| metric_id | Registered metric definition |
| value, unit | Typed scalar, vector, interval or structured value |
| perspective_ref, method_ref | Exact computation contract |
| settings_ref | Resolved immutable settings |
| reference_ref | Reference system or anchor, if applicable |
| evidence_refs, dependency_refs | Supporting evidence and computational inputs |
| snapshot_id, available_at | Data visibility and result availability |
| quality_status | KNOWN, PARTIAL, UNKNOWN, INVALID |
| uncertainty | Optional typed interval or calibrated uncertainty |
| provenance | Producer, computation ID and creation time |

A metric definition MUST specify value type, unit, domain, formula or method, missing-value behavior and comparison semantics. Confidence scores MUST NOT be called probabilities without calibration. A group interval MUST identify whether it is a conservative envelope, empirical range or heuristic summary.

```json
{
  "ccc_id": "frame-demo-h",
  "revision_id": "frame-demo-h-r1",
  "subject_ref": "frame-demo-r1",
  "metric_id": "half_magnitude_signed",
  "value": "7.333333333333333",
  "unit": "synthetic_price_unit",
  "perspective_ref": "anchor-frame-demo-v1",
  "method_ref": "half-magnitude-v1",
  "settings_ref": "demo-settings-v1",
  "reference_ref": "sample-006-r1",
  "evidence_refs": ["frame-demo-r1"],
  "dependency_refs": ["frame-demo-r1", "sample-006-r1"],
  "snapshot_id": "demo-snapshot-v1",
  "available_at": "2026-12-15T15:35:03Z",
  "quality_status": "KNOWN",
  "uncertainty": null,
  "provenance": {"producer": "synthetic-lab", "computation_id": "demo-run-1", "created_at": "2026-12-15T15:35:03Z"}
}
```

References in this example are illustrative identifiers, not assertions that a production registry already exists.

## 8. Reference systems and derived descriptors

For ordered retained VIP values y_i, the effective adjacent delta is d_i = y_i - y_(i-1). The first retained member has no preceding delta. When intermediate VIPs are downgraded, recompute the effective delta between retained members, or sum the compatible original adjacent deltas over the intervening path.

For anchor a, D_i = y_i - y_a. The signed Half-Magnitude is H = y_a - S/n = -mean(D_i), where S is the sum of the declared frame members and n is their count. The frame MUST specify whether the anchor belongs to the member set. Empty frames are invalid for H. The anchor MUST be available and qualified before the descriptor is used.

The adjacent reference is local and moving; the anchor reference is common within the frame. Both derive from shared evidence but have separate metric IDs. Normalized descriptors MUST identify the normalization method and its parameters. Raw, relative, logarithmic and volatility-adjusted values MUST NOT be mixed silently.

## 9. Canonical mathematical fixture

Use synthetic values [100, 110, 103, 112, 106, 115] with time coordinates [0, 1, 2, 3, 4, 5]. The final member is the anchor, and all six members belong to the illustrative frame. This fixture tests reference arithmetic; it does not assert that every endpoint is a confirmed peak or valley under a production detector.

| i | y | Adjacent delta | Anchor delta |
|---:|---:|---:|---:|
| 0 | 100 | null | -15 |
| 1 | 110 | 10 | -5 |
| 2 | 103 | -7 | -12 |
| 3 | 112 | 9 | -3 |
| 4 | 106 | -6 | -9 |
| 5 | 115 | 9 | 0 |

S = 646; n = 6; H = 22/3. Translation by +20 leaves both delta systems and H unchanged. Scaling by a positive factor of 2 doubles these raw descriptors. The collision fixture [100, 112, 101, 112, 106, 115] has the same H but different anchor deltas. Equal H is not structural equivalence.

If members 1 and 2 (zero-based) are downgraded for Phase 1, the effective delta from member 0 to member 3 is 12 = 10 - 7 + 9. This does not change the original frame unless its own policy explicitly changes membership.

## 10. Pattern, occurrence and qualification references

A target pattern references an ordered structural template, its source or generation lineage, anchor role, applicable Perspectives and method revisions. An occurrence references a curve interval, candidate anchor, target revision, correspondence and qualification records. Candidate identity MUST be distinct from qualified occurrence identity or status.

An occurrence record MUST distinguish localization status, frame qualification, morphology qualification and market evaluation. A score MUST identify its scoring tree and aggregation method. A partial score or unresolved qualification MUST NOT be stored as a confirmed match. Overlapping occurrences require an explicit deduplication policy; they MUST NOT be discarded merely because they overlap.

## 11. Market event and outcome evidence

MarketEvent records carry event_id, revision_id, event_type, affected_subject_refs, event_time, announced_at (if known), available_at, source_ref and quality. Market events are distinct from VIP events. A known scheduled announcement and an observed realized announcement are different assertions.

Outcome records reference occurrence, decision time, eligible entry, horizon, price basis, benchmark and cost policy. Outcome maturity and availability MUST be recorded. Recognition, impact measurement and effectiveness validation remain separate. A decision-time feature MUST use only evidence available by that decision time. Later revisions and realized outcomes MUST NOT leak into historical feature construction.

## 12. Group-level CCC and search certificates

A group record references member revisions or child groups, membership policy, snapshot and organization Perspective. The MVP SHOULD use disjoint membership within each tree snapshot. Alternative overlapping views require explicit deduplication.

A conservative Half-Magnitude envelope stores lower and upper bounds, member count, coverage status, metric compatibility key and dependency references. Every eligible member must be covered for certified exclusion. Unknown members prevent unconditional exclusion unless a valid conservative bound covers them.

For compatible intervals [a,b] and [c,d], the minimum possible absolute difference is max(0,a-d,c-b). A certified rejection requires this bound to exceed the applicable maximum mandatory tolerance. A representative or average is not a conservative envelope. Search certificates MUST identify the covered member-pair domain, policy and snapshot; new members are not automatically covered by an old certificate.

## 13. Provenance, revisions and incremental invalidation

A computation record MUST include input revisions, method revision, resolved settings revision, output references, execution status and dependency edges. Cache keys SHOULD include the complete semantic input closure. A change in source data, membership, reference, method or settings invalidates dependent results unless a documented equivalence or conditional reuse proof applies.

Historical resources MAY be qualified as EXACT, CONDITIONAL, GUIDANCE or INVALID for a new request. Guidance is not a substitute for verified computation. A corrected observation creates a new revision; previous results remain auditable. Incremental recomputation MUST produce equivalent results to full recomputation under the same snapshot and contract, within declared numerical tolerances.

## 14. Interface and validation behavior

```text
validateCurve(curve, snapshot) -> ValidationReport
resolveCCC(subjectRef, metricId, perspectiveRef, snapshot) -> CCCRecord | Unresolved
publishDerived(record, dependencyRefs) -> RevisionRef
qualifyReuse(recordRef, requestedContract) -> ReuseDecision
invalidate(delta, dependencyGraph) -> AffectedRevisionSet
```

These are language-neutral proposed interfaces, not implemented APIs. Validation reports contain error code, severity, object reference, field path and supporting evidence. Required errors include INVALID_TIME, DUPLICATE_ID, MISSING_REFERENCE, INCOMPATIBLE_METRIC, INVALID_FRAME, FUTURE_EVIDENCE, STALE_DEPENDENCY and INCOMPLETE_ENVELOPE. Unresolved evidence is not equivalent to an execution error or a negative match.

## 15. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| A01 | Round-trip sample and CCC records | Identity, units and provenance preserved |
| A02 | Missing price versus zero price | Distinct representations |
| A03 | Duplicate timestamp without policy | Validation failure |
| A04 | Correct historical sample | New revision; old revision retained |
| A05 | Canonical reference arithmetic | Deltas and H match Section 9 |
| A06 | Translation and scaling | Declared invariance and scaling behavior |
| A07 | Dynamic filler downgrade | Original evidence retained; effective delta 12 |
| A08 | Empty frame or unavailable anchor | Invalid or unresolved H |
| A09 | Mixed currency or normalization | Reject comparison absent conversion |
| A10 | Feature available after decision | Point-in-time validation failure |
| A11 | Incomplete group envelope | No unconditional certified rejection |
| A12 | Change settings or source revision | Affected descendants invalidated |
| A13 | Incremental versus full recomputation | Equivalent qualified results |
| A14 | Equal-H collision | No automatic structural qualification |

These tests are proposed acceptance criteria, not executed test results. Numeric tolerances, storage limits and throughput targets must be set in the implementation benchmark protocol.

## 16. Implementation choices and open extensions

The initial design favors immutable revisions, explicit dependencies, a single selected price series per Perspective, deterministic ordering and aligned VIP matching. Near-aligned matching, probabilistic missingness, distributed storage, multi-source reconciliation and learned metric schemas remain extensions. Production market-data licensing, corporate-action history, calendar accuracy and point-in-time availability require separate engineering verification.

The tables define a conceptual schema and JSON examples. A machine-enforced JSON Schema, migration tooling and registry validation are future implementation deliverables. Registry files should become the canonical machine-readable definitions once generated and reconciled; this document does not claim that those files already exist.

## 17. Related specifications and research assets

- [MCPMA-003 — VIP Events and Market Curve Event Language](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)
- [MCPMA-004 — Reference Decoupling](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [MCPMA-017 — Historical Computation Reuse](../papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md)
- [SPEC-002 — VIP Extraction and Event Word Encoding](SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)
- [SPEC-003 — Target Pattern and Occurrence Data Model](SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md)
- [SPEC-004 — Reference Transform](SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md)
- [SPEC-014 — Control Plane Settings and Method Versioning](SPEC-014-Control-Plane-Settings-and-Method-Versioning.md)
- [Canonical example data](../registry/CANONICAL-EXAMPLE-DATA.json) and [metric registry](../registry/METRIC-REGISTRY.json) (planned).
- [Fig-003 — VIP Events and Market Curve Event Language](../figures/Fig-003-VIP-Events-and-Market-Curve-Event-Language.png) (planned).

**Design principle:** Preserve evidence once, derive purpose-specific CCC explicitly, and reuse only what remains qualified.
