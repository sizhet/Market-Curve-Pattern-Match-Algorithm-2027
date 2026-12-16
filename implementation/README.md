# MCPMA-2027 — Implementation Guide

**Market Curve Pattern Matching Algorithm 2027**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*  
Research baseline: v0.1.0 | Status: proposed implementation architecture

## 1. Purpose and implementation boundary

This directory is the engineering entry point for MCPMA-2027. The research package defines mathematical relationships, algorithm contracts, synthetic fixtures and validation protocols. It does not yet establish a working production implementation, measured performance advantage or profitable market strategy.

Begin with [START-HERE](../START-HERE.md), the [repository index](../CONTENTS.md), the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) and the [benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md). Treat the specifications as the source of computational contracts; this guide proposes an implementation organization rather than replacing those contracts.

The engineering objective is to preserve the simplicity of individual computations while improving their cooperation, qualification, reuse and evolution. Implement the aligned case first, limited near-aligned matching second, and general unaligned intelligence only after the preceding contracts mature.

## 2. Proposed module organization

The following is a planned layout, not a claim that these directories or executable modules already exist. Create modules as their first tests are implemented. A Python reference implementation is a suggested starting point; optimized engines may subsequently use C++, Rust, SQL or other suitable substrates behind compatible interfaces.

| Module | Responsibility | Primary specification |
|---|---|---|
| `data-model/` | Immutable observations, CCC, identifiers and availability | [SPEC-001](../specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md), [SPEC-003](../specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md) |
| `vip-extraction/` | Versioned P/V/C detection and evidence | [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md) |
| `event-encoding/` | Symbolic event language and rich event CCC | SPEC-002 |
| `sequence-search/` | Candidate localization and merge engine | [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) |
| `filler-qualification/` | Context-dependent reversible downgrade | [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) |
| `reference-transform/` | Adjacent and anchor delta conversion | [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md) |
| `anchor-framing/` | Anchor qualification and frame membership | [SPEC-007](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) |
| `geometric-filtering/` | Half-Magnitude and exclusion certificates | [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) |
| `structural-matching/` | Correspondence, node scoring and root qualification | [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md) |
| `market-evaluation/` | Causal availability, impact and independent effectiveness evaluation | [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md) |
| `differential-trees/` | Pattern and occurrence trees; group CCC | [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md) |
| `mountain-echo/` | Group calling, echoing, refinement and coverage | SPEC-013 |
| `control-plane/` | Settings resolution, versioning and dependency invalidation | [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md) |
| `benchmarks/` | Baselines, cost accounting and experimental manifests | [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md) |
| `tests/` | Unit, property, regression and integration tests | [Canonical fixtures](../registry/CANONICAL-EXAMPLE-DATA.json) |

## 3. Three-phase FIU composition

```mermaid
flowchart TD
 A[Versioned observations and target patterns] --> B[VIP extraction and event encoding]
 B --> C[Phase 1: sequence localization]
 C --> D[Candidate and anchor qualification]
 D --> E[Phase 2: geometric filtering]
 E -->|Pass or unresolved| F[Phase 3: structural fine matching]
 E -->|Certified exclusion| G[Coverage ledger]
 F --> G
 F --> H[Independent market evaluation]
 F --> I[Residual localization and method proposals]
 H --> I
 I --> J[Independent verification and promotion]
 J --> K[Next-generation control plane]
 K --> B
```

The parent FIU coordinates three child FIUs. Each child exposes inputs, outputs, evidence dependencies, cost and residuals. Upstream computation establishes the references required downstream; downstream computation does not silently repeat or override upstream work. A residual may initiate a bounded upstream call under a new, traceable task contract.

See [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

### 3.1 Suggested interface signatures

```python
# Interface sketch only; not executable implementation.
def localize(target, index, search_control_plane): ...
def qualifyFrame(target, candidate, frame_control_plane): ...
def fineMatch(target, candidate, matching_control_plane): ...
def evaluate_market(qualified_occurrence, market_evidence, evaluation_contract): ...
```

A localization result carries candidate identity, source interval, effective event sequence, correspondence hints, skipped events, anchor hypothesis, availability time and coverage status. A frame result carries qualified anchor, membership, normalization, H or an uncertainty interval, decision and any exclusion certificate. A fine-match result carries correspondence, node scores, root score or bounds, confidence, residuals and qualification. Market evaluation is a separate computation with a separate outcome horizon and evidence contract.

Never convert an unresolved result into a rejection merely to simplify orchestration. Preserve execution errors separately from valid negative decisions.

## 4. Data plane and reference formation

Keep raw observations immutable. Each derived event references its source observations, extraction method, Perspective, confidence and availability time. Distinguish P/V point events from C interval events. An anchor is a role, not an additional event token. Missing observations split eligible segments unless a separately qualified recovery method applies.

Adjacent deltas use successive retained members; anchor deltas use a common qualified anchor. For a compatible sequence, prefix sums transform between the references. The first adjacent delta is undefined, not zero. After filler downgrade, recompute the effective connecting delta from the original path. Do not reuse the old adjacent delta as if the skipped member never existed.

For a fixed equal-weight frame F with n members and anchor price y_a:

```
H = y_a - sum(y_i for i in F) / n
D_i = y_i - y_a
H = -mean(D_i)
```

Frame membership, anchor inclusion, price units, normalization and availability must be explicit. Translation invariance does not imply scale invariance. A frame containing future observations cannot be used at an earlier decision time.

## 5. Stable engine and learnable qualification plugin

Phase 1 should initially use a deterministic reference merge engine and exhaustive eligible starts. Index optimization comes after coverage equivalence is demonstrated. Dynamic filler qualification belongs in a versioned plugin, not an irreversible mutation of the event store.

```cpp
// Resolved Boolean adapter; unresolved evidence must be handled before use.
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

The underlying qualification should distinguish RETAIN, FILLER and UNRESOLVED. Preserve original and effective types, reason, policy version and evidence. Protect designated anchor roles and hard boundaries. Enforce consecutive and total filler budgets, time span and connecting path constraints. Phase 1 downgrade does not automatically determine Phase 2 or Phase 3 membership.

A fixed-order, non-backtracking merge attempt can be linear in target and scanned candidate length with constant-time qualification. This is not a global search complexity claim. Account for all eligible starts, index construction, output size and alternative hypotheses.

## 6. Filtering and structural qualification

Start with fixed aligned correspondence and compatible frame contracts. For anchor-delta residuals r_i, let e = mean(abs(r_i)) and h = abs(H_T - H_C). Then h <= e under the same membership and equal weights. With geometric score max(0, 1-e/s_Y), positive s_Y and normalized nonnegative root weights, a root upper bound is:

```
U_Q = 1 - w_G + w_G * max(0, 1 - h/s_Y)
```

The canonical two-gate policy excludes only when h > tau and U_Q < theta, with valid evidence and compatible contracts. Equality is retained. A heuristic filter without a certificate must be reported separately; in exhaustive mode retain it for downstream evaluation. Missing evidence may require interval bounds or an UNDETERMINED decision.

Phase 3 establishes correspondence before local scoring and aggregation. L1 is fixed aligned correspondence; L2 permits bounded edits; L3 explores partial correspondence and multiple hypotheses. These are alignment classes, not similarity score bands. Missing VIP diagnosis distinguishes observation, recognition, Perspective and structural absence. Route residuals to evidence recovery, local re-extraction, Perspective switching or unaligned matching respectively; unknown causes remain hypotheses.

## 7. Canonical regression tests

Use the registry fixtures as the authoritative data source. The following standalone Python standard-library check illustrates the mathematical baseline; it is not the matching engine.

```python
from fractions import Fraction as F
T = [100, 110, 103, 112, 106, 115]
B = [100, 112, 101, 112, 106, 115]
def H(x): return F(x[-1]) - F(sum(x), len(x))
def anchor_delta(x): return [v-x[-1] for v in x]
assert H(T) == H(B) == F(22, 3)
assert H([v+20 for v in T]) == H(T)
assert H([2*v for v in T]) == F(44, 3)
e = F(sum(abs(a-b) for a,b in zip(anchor_delta(T), anchor_delta(B))), len(T))
assert e == F(2, 3)
q = F(1,5) + F(3,5)*max(0, 1-e/2) + F(1,5)
assert q == F(4,5) < F(85,100)
```

These are manually designated six-member frames, including the anchor. They are not a claim that all six samples are automatically recognized VIPs. The collision passes the H comparison but fails the specified fine-match contract.

Additional tests should cover translation, scale, equal-threshold retention, missing anchor, missing VIP, protected filler, hard segment boundary, stale evidence, interval uncertainty, and exact versus heuristic exclusion. Use [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md) for the six-window 6 → 5 → 4 → 3 integration fixture.

## 8. Multi-pattern organization, group search and reuse

Store shared pairwise evidence once under stable target, occurrence and contract identifiers. Expose pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric views without duplicating the underlying evidence. See [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md).

Build independent differential trees for patterns and occurrences. Group CCC includes compatible membership, enclosing H bounds, known and unknown counts, revision and evidence dependencies. For intervals [LT, UT] and [LC, UC], the minimum distance is max(0, LT-UC, LC-UT). Substitute this bound into the compatible score upper bound for certified group exclusion. Unknown members must remain covered by a separate frontier or conservative bounds.

Mountain-Echo responses are EXCLUDE, REFINE, LEAF_READY and UNRESOLVED. Refinement partitions the Cartesian region without overlap or omission. Priority controls order, not eligibility. Keep a coverage ledger for certified exclusions, evaluated pairs, unresolved pairs, heuristic exclusions and unvisited regions. An exhaustive result requires complete valid terminal decisions.

Reuse historical evidence only under EXACT, CONDITIONAL, GUIDANCE or INVALID qualification. A changed tree topology need not invalidate compatible leaf evidence, but changed membership or bounds invalidates dependent certificates unless a new proof establishes reuse. Append operations can change unconfirmed VIPs. Do not promise logarithmic updates or a subquadratic worst case without proof and measurement.

## 9. Control plane and method lifecycle

Resolve settings in the order project defaults, Perspective, method, parent-child FIU and authorized task overrides, subject to hard constraints. Freeze the resolved contract, version references, source trace and digest before execution. Use [CONTROL-PLANE-DEFAULTS](../registry/CONTROL-PLANE-DEFAULTS.json), [METHOD-REGISTRY](../registry/METHOD-REGISTRY.json) and [PERSPECTIVE-REGISTRY](../registry/PERSPECTIVE-REGISTRY.json) as research inputs, not as evidence of production qualification.

| Changed dependency | Recompute or requalify |
|---|---|
| VIP extraction | Events, indexes and dependent candidates |
| Filler policy | Effective sequence and localization |
| Anchor or frame membership | H, correspondence and dependent scores |
| Filter threshold | Filter decisions and coverage |
| Score weights or threshold | Aggregation or qualification as applicable |
| Outcome horizon or cost model | Market evaluation |
| Group membership | Group CCC and exclusion certificates |

Method lifecycle: PROPOSED → DEVELOPMENT_QUALIFIED → INDEPENDENTLY_VALIDATED → ACTIVE → RETIRED. Promotion requires independent verification and authorized review. Keep proposal, execution and verification separate. Preserve counterexamples and failed experiments. Do not let a method promote itself on the evidence used to generate it.

## 10. Bottom-up MVP implementation sequence

| Stage | First implementation | Exit evidence |
|---|---|---|
| MVP-0 | Immutable data model and canonical fixtures | Schema, availability and arithmetic tests pass |
| MVP-1 | Exhaustive reference sequence search; then index | Coverage and recall against enumerated reference |
| MVP-2 | Anchor framing, H and safe exclusion | No certified false rejection within tested contract; proof obligations documented |
| MVP-3 | L1 correspondence, scoring tree and residuals | Reference score equivalence; bounded L2 extension separately tested |
| MVP-4 | Multi-pattern organization and market replay | Shared evidence consistency; time-separated market evaluation |
| MVP-5 | Dual trees, Mountain-Echo, incremental reuse and method learning | Exhaustive equivalence, dependency invalidation and independent promotion tests |

These are proposed engineering gates, not completed milestones. A failed gate returns a residual to the responsible module rather than advancing by schedule alone.

## 11. Benchmark and market validation

Use four distinct experimental tracks: mathematical correctness (A), computational performance (B), market effectiveness (C), and exploratory method learning/collaboration (D). Consult [METRIC-REGISTRY](../registry/METRIC-REGISTRY.json), [baselines](../research/BASELINES-AND-RELATED-WORK.md) and the [backtest protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md).

Compare with exhaustive matching and appropriate DTW, SAX and Matrix Profile baselines under declared task equivalence. Record preprocessing, indexing, maintenance, memory, query cost, coverage, candidate expansion and false rejection. Report hardware, data version, seeds, contracts and repetitions. The illustrative cascade cost of 2.4 million versus 100 million units is hypothetical, not measured throughput.

Market evaluation must distinguish recognition, impact and effectiveness. Record event time, confirmation time, decision availability, executable entry, outcome maturity, benchmark and transaction costs. Separate development, validation and held-out time periods; purge overlapping outcome horizons and apply appropriate embargoes. Avoid survivorship bias and multiple-testing leakage. Unknown event context is not verified absence. Conditional branching requires independent evidence and complexity control; association does not establish causality. No trading deployment is authorized by these research examples.

## 12. Contribution and reproducibility

For each implementation contribution, preserve the source revision, environment, input provenance, resolved contract, method version, test command, expected and actual outputs, coverage, failures and open residuals. A minimal reproducible experiment is preferable to a large undocumented system. Never commit private credentials or unlicensed market data.

Use [RELAY-INVITATION](../RELAY-INVITATION.md) and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) to select bounded contributions. Six proposed Relay Pieces cover sequence search, VIP and filler learning, alternative framing, structural correspondence, dual trees and empirical market validation. Follow the repository license once confirmed.

The long-term goal is not simply to execute a fixed pattern-matching algorithm. It is to learn, qualify, organize and inherit better patterns, recognition methods, filtering methods, qualification methods and organizational methods. Preserve the evidence required for the next generation to improve each responsibility without inheriting unsupported assumptions.
