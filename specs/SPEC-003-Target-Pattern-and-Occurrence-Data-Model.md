# SPEC-003 — Target Pattern and Occurrence Data Model

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and acceptance tests pending.

## 1. Purpose and scope

This specification defines the identity, structure, lifecycle and relationships of target patterns, candidate windows, observed occurrences and comparison records. It operationalizes MCPMA-002 and MCPMA-013 and provides the object contracts required by the three-phase search pipeline, dual differential trees and growing pattern learning.

The keywords MUST, SHOULD and MAY indicate required, recommended and optional behavior within the proposed MVP contract. They do not imply an existing implementation.

A target describes what is being sought. An occurrence describes observed evidence. A comparison describes how one target qualifies against one occurrence under a particular computational contract. These are three independently versioned objects, not three fields of a single mutable result.

## 2. Dependencies and shared conventions

The model inherits the evidence, revision, snapshot, provenance and CCC conventions of [SPEC-001](SPEC-001-Market-Curve-Data-and-CCC-Schema.md) and the event extraction conventions of [SPEC-002](SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md).

Every reference to a computational input MUST resolve to an immutable revision. Stable logical identifiers identify entities across revisions; revision identifiers identify exact content. Timestamps MUST carry an explicit time basis; production timestamps use UTC. Synthetic examples MAY use integer sample indices with a declared synthetic clock. Intervals use half-open semantics `[start, end)`; an endpoint member is included when its position lies inside that interval.

Prices MUST declare units, adjustment policy and instrument context. No comparison may silently mix raw prices, adjusted prices, returns or volatility-normalized quantities.

## 3. Entity and relationship model

```mermaid
erDiagram
    TARGET_PATTERN ||--o{ PATTERN_REVISION : versions
    MARKET_CURVE ||--o{ OCCURRENCE : contains
    OCCURRENCE ||--o{ OCCURRENCE_REVISION : versions
    PATTERN_REVISION ||--o{ COMPARISON_RECORD : participates
    OCCURRENCE_REVISION ||--o{ COMPARISON_RECORD : participates
    COMPARISON_RECORD ||--o{ OUTCOME_RECORD : evaluated_by
    PATTERN_REVISION ||--o{ PATTERN_LINEAGE_EDGE : parent
```

A candidate window is a provisional search object. An occurrence revision is a materialized observation of a window with explicit structural evidence. Neither implies a successful match. The term qualified pattern occurrence denotes the relationship between an occurrence and a target after qualification, not an intrinsic property of the observed window.

A single occurrence MAY qualify against multiple patterns. A pattern MAY qualify against multiple occurrences in multiple curves. The underlying relation is many-to-many; pattern-centric and occurrence-centric trees are organizational views over this relation.

## 4. Target pattern contract

| Field | Requirement and semantics |
|---|---|
| `pattern_id` | Stable logical identity |
| `revision_id` | Immutable pattern revision |
| `name` | Human-readable name; not an identity key |
| `origin` | Manual, observed exemplar, derived or learned |
| `member_refs` | Ordered structural member revisions |
| `event_sequence_ref` | Original encoded sequence |
| `anchor_role` | Rule identifying the triggering member |
| `frame_member_refs` | Explicit ordered frame membership |
| `perspective_ref` | Structural interpretation contract |
| `settings_ref` | Resolved extraction and encoding settings |
| `descriptor_refs` | Derived CCC records, including units |
| `source_evidence_refs` | Observations or synthetic fixture provenance |
| `lineage_refs` | Parent or derivation relationships |
| `available_at` | Earliest time this revision could be used |
| `status` | Lifecycle state, not market effectiveness |

A pattern can originate from a manually specified template without an observed market source. Such a template MUST be labeled synthetic or manually authored. An observed exemplar MUST retain its source interval and point-in-time provenance. Learned patterns MUST record their discovery dataset and proposal method.

## 5. Structural members and anchor semantics

A member is an explicit reference to a point or interval event, or to a declared frame-only sample. Peak and Valley are point events in the baseline; Cliff is an interval. Filler is a language or qualification role, not a license to erase source evidence.

The anchor is a computational role, not a fifth event token. The MVP requires one resolved, observed anchor for geometric qualification. A target MAY specify a deterministic anchor-selection rule, but the selected candidate anchor MUST be recorded. Ambiguous anchors produce separate hypotheses or an unresolved result; the engine MUST NOT silently choose the best anchor using future outcomes.

Frame membership is independent of effective search-word membership. An endpoint may belong to a frame without being a confirmed Peak or Valley. A Phase 1 filler downgrade MUST NOT automatically remove the corresponding member from a Phase 2 frame or Phase 3 comparison.

## 6. Candidate window contract

Phase 1 produces a candidate rather than a final match. Required fields are `candidate_id`, `target_revision_ref`, `curve_snapshot_ref`, `interval`, `effective_sequence_ref`, `alignment_hint`, `anchor_hypotheses`, `search_contract_ref`, `evidence_refs`, `observation_cutoff`, and `available_at`.

The candidate interval MUST cover the structural evidence required by the search contract. Confirmation evidence outside the interval MUST be referenced separately and included in availability calculations. Candidate identifiers are deterministic within a search run; repeated discovery through multiple index paths MUST NOT inflate occurrence counts.

A candidate can be rejected, retained or unresolved by later stages. A rejected candidate remains a useful historical computation record but is not a qualified match.

## 7. Occurrence contract

| Field | Requirement and semantics |
|---|---|
| `occurrence_id` | Stable observation identity |
| `revision_id` | Immutable observation revision |
| `curve_ref` | Logical curve identity |
| `curve_snapshot_ref` | Exact observed data revision |
| `interval` | Half-open observation window |
| `member_refs` | Observed structural members |
| `event_sequence_ref` | Original event language |
| `perspective_ref` | Extraction interpretation |
| `descriptor_refs` | Observation-derived CCC |
| `evidence_refs` | Source samples and confirmation evidence |
| `coverage` | Known, missing and unresolved evidence |
| `observation_cutoff` | Latest observation allowed in this record |
| `available_at` | Earliest availability of all required evidence |
| `provenance` | Extraction and materialization method |

The occurrence MUST NOT embed a target-specific score as an intrinsic attribute. Target-dependent anchors, effective sequences, correspondences and qualification results belong to comparison records or their referenced derived CCC. An occurrence MAY cache a target-independent frame when its anchor and membership contract are fully specified.

## 8. Comparison and qualification contract

A comparison record links exact target and occurrence revisions. Its contract includes the resolved search, frame and matching Perspectives, method revisions, policy revisions, normalization, observation cutoff and anchor hypothesis.

Required outputs include phase-specific statuses, anchor references, frame references, correspondence references, morphology score or score interval, coverage, residuals, evidence and decision availability. Use `NOT_RUN`, `PASS`, `REJECT`, and `UNRESOLVED` for stage status. A heuristic rejection MUST be distinguishable from certified exclusion. A skipped stage MUST NOT be represented as a passing stage.

The final morphology decision is independent of market impact. An unresolved comparison MUST NOT be counted as a confirmed match or silently discarded from recall accounting.

## 9. Canonical fixture and JSON examples

The canonical synthetic frame is `[100,110,103,112,106,115]` at sample indices 0 through 5. Its anchor is index 5. Strict local extrema produce `P V P V` at indices 1 through 4 with Cliff extraction disabled. The two endpoints are frame-only members, not confirmed extrema.

```json
{
  "pattern_id": "pattern:canonical",
  "revision_id": "pattern:canonical@1",
  "origin": "manual_synthetic",
  "perspective_ref": "vip-baseline@1",
  "settings_ref": "fixture-settings@1",
  "event_sequence_ref": "sequence:T@1",
  "member_refs": ["T:1", "T:2", "T:3", "T:4"],
  "frame_member_refs": ["T:0", "T:1", "T:2", "T:3", "T:4", "T:5"],
  "anchor_role": {"kind": "frame_endpoint", "member_ref": "T:5"},
  "source_evidence_refs": ["fixture:T@1"],
  "status": "candidate"
}
```

```json
{
  "occurrence_id": "occurrence:translated",
  "revision_id": "occurrence:translated@1",
  "curve_ref": "curve:synthetic-B",
  "curve_snapshot_ref": "curve:synthetic-B@1",
  "interval": {"start": 0, "end": 6, "clock": "sample_index"},
  "member_refs": ["B:1", "B:2", "B:3", "B:4"],
  "event_sequence_ref": "sequence:B@1",
  "perspective_ref": "vip-baseline@1",
  "observation_cutoff": 5,
  "available_at": 5,
  "coverage": "complete"
}
```

These are illustrative projections, not complete serialized production records. The translated fixture B is `[120,130,123,132,126,135]`. Both frames have adjacent sample deltas `[10,-7,9,-6,9]`, anchor deltas `[-15,-5,-12,-3,-9,0]`, and signed Half-Magnitude `22/3`. The effective event deltas are `[null,-7,9,-6]`. The equal H values follow from translation invariance, not market effectiveness.

A second candidate `[100,112,101,112,106,115]` has the same H but a different geometry. Therefore neither a shared event sequence nor a shared H is a unique pattern or occurrence identity.

## 10. Identity, deduplication and overlap

The MVP uses a canonical occurrence key consisting of logical curve identity, interval and extraction Perspective identity. Snapshot and exact extraction settings are revision dependencies. A changed interpretation that alters the logical Perspective creates a separate occurrence view; a corrected snapshot creates a new revision. This convention is a proposed identity policy, not a universal definition of occurrence equivalence.

A comparison key includes target revision, occurrence revision, resolved contract and anchor hypothesis. Repeated identical computation is idempotent. Different methods or anchor hypotheses remain distinct comparison records.

Overlapping intervals are not automatically duplicates. A reporting policy MAY cluster overlapping qualified matches using intersection-over-union, anchor proximity or a declared non-maximum suppression rule. The original records MUST remain accessible. Statistical evaluation MUST account for overlapping outcomes and dependence.

## 11. Point-in-time and outcome separation

Distinguish anchor time, structural confirmation time, decision availability time and eligible entry time. A local extremum may require observations after its event time. A decision MUST NOT be available before all evidence required by its method is available. For a prospective evaluation, eligible entry cannot precede decision availability.

An outcome record references a comparison revision and a separate evaluation contract, including horizon, entry rule, benchmark, cost model and outcome maturity. Future observations MAY be used to evaluate a historical decision only after the outcome matures. They MUST NOT be fed into that decision's historical feature extraction or qualification.

A pattern discovered using later data cannot be retrospectively treated as an already available target. Historical replay MUST enforce the pattern revision's own availability.

## 12. Lifecycle and lineage

Pattern lifecycle states are `CANDIDATE`, `DEVELOPMENT_QUALIFIED`, `INDEPENDENTLY_VALIDATED`, `ACTIVE`, and `RETIRED`. Revisions and state transitions MUST retain evidence and timestamps. Structural qualification alone does not imply predictive or economic validation. Activation requires the explicitly declared use-specific gate.

Lineage edges record parent revision, child revision, derivation method, changed components, inherited components, conditions and validation evidence. Multiple parents MAY contribute to a child; lineage MUST remain acyclic. A differential tree is a selected organizational view of lineage and similarity, not a replacement for provenance.

Occurrence evidence is revised when observations or extraction change; it is not promoted through the pattern-learning lifecycle. Comparison and outcome revisions preserve their own independent histories.

## 13. Dual-tree organization and reuse

The target tree groups target revisions; the occurrence tree groups observed windows under a compatible Perspective. Group CCC MUST identify membership, snapshot, metric, coverage and conservative bounds. Representatives support guidance but do not certify exclusion.

The occurrence tree is not necessarily the complete candidate universe. New and previously unmaterialized windows MUST remain discoverable through the curve search index or another complete enumeration route. Historical matches alone cannot establish search completeness.

Comparison records form shared cross-tree evidence. Changes to target templates, curve snapshots, extraction policies or scoring methods invalidate only records whose dependencies are affected, provided dependency coverage is complete. Otherwise use conservative recomputation. A changed threshold MAY reuse compatible distances but MUST reconsider prior exclusions when their certificates no longer apply.

## 14. Proposed interfaces

```text
publishPattern(draft, provenance, resolvedSettings)
    -> PatternRevisionRef | ValidationReport

materializeOccurrence(candidate, curveSnapshot, extractionContract)
    -> OccurrenceRevisionRef | Unresolved

publishComparison(targetRevision, occurrenceRevision,
                  resolvedContract, phaseEvidence)
    -> ComparisonRevisionRef | ValidationReport

queryOccurrences(targetRevision, qualificationPolicy, snapshot)
    -> QualifiedRelations + CoverageReport

revisePattern(parentRefs, differentialProposal, evidence)
    -> CandidatePatternRevisionRef
```

All interfaces MUST preserve revision identity, validate references and distinguish unavailable evidence from negative evidence. Publication MUST be atomic or provide equivalent consistency guarantees. The query returns relations rather than duplicating occurrence objects for every matching target.

## 15. Validation and failure behavior

Reject malformed intervals, unresolved required references, incompatible units and invalid anchor membership. Return unresolved when evidence is insufficient to establish a required qualification. A budget-limited search MUST report incomplete coverage rather than an empty complete result.

Missing observations, recognition omissions, Perspective-dependent omissions and genuine structural absence are different conditions. Record the known type or an unresolved diagnostic hypothesis. Do not fabricate missing VIP values. Alternative anchor or correspondence hypotheses require separate provenance.

The MVP MAY use relational tables, immutable JSON records or another storage substrate. Storage layout is not prescribed; logical contracts and referential integrity are mandatory.

## 16. Acceptance tests

| ID | Test and expected behavior |
|---|---|
| A01 | Canonical fixture resolves four strict extrema and six frame members. |
| A02 | Translation fixture yields identical anchor deltas and H. |
| A03 | H collision retains distinct identities and distinct geometry. |
| A04 | One occurrence matches two targets without duplicating observation evidence. |
| A05 | One target matches occurrences on two curves with separate provenance. |
| A06 | Repeated discovery of an identical window is idempotent. |
| A07 | Overlapping nonidentical windows remain separately addressable. |
| A08 | A filler downgrade preserves original members and independent frame membership. |
| A09 | Ambiguous anchor produces distinct hypotheses or unresolved status. |
| A10 | A revised snapshot preserves prior immutable records and invalidates affected dependencies. |
| A11 | Future confirmation evidence prevents premature decision availability. |
| A12 | A future-discovered target is excluded from earlier prospective replay. |
| A13 | Outcome maturity cannot alter historical morphology qualification. |
| A14 | Unresolved and budget-limited searches expose incomplete coverage. |
| A15 | New windows outside the historical occurrence tree remain searchable. |
| A16 | Lineage cycles and incompatible metric units fail validation. |

These tests define expected behavior; no implementation or execution result is claimed.

## 17. Integration and research outlook

This specification supports [MCPMA-002](../papers/MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md), [MCPMA-013](../papers/MCPMA-013-Multi-Pattern-and-Multi-Curve-Structural-Organization.md), [MCPMA-015](../papers/MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md) and [MCPMA-018](../papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md). The planned illustration is [Fig-002](../figures/Fig-002-Target-Patterns-and-Market-Curve-Occurrences.png). Subsequent contracts are SPEC-004, SPEC-009, SPEC-011, SPEC-012 and SPEC-013. Registry identifiers and fixture references will be reconciled with the planned machine-readable registries before release.

Future extensions include multi-anchor templates, partially observed structures, probabilistic correspondence, cross-Perspective equivalence and learned occurrence grouping. The MVP deliberately retains deterministic identity and explicit evidence boundaries before introducing these freedoms.

**Engineering principle:** Preserve observations independently, qualify relationships explicitly, and evolve patterns without rewriting their evidence history.
