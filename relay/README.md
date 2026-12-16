# MCPMA-2027 — Research Relay

**Market Curve Pattern Matching Algorithm 2027**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*  
Research baseline: v0.1.0 | Status: proposed relay program

[Project README](../README.md) · [Start here](../START-HERE.md) · [Research invitation](../RELAY-INVITATION.md) · [Future directions](../FUTURE-DIRECTIONS.md)

## 1. Purpose and scope

This directory is the operational entry point for incremental research on MCPMA-2027. A Relay Piece is a bounded, independently inspectable research contribution that inherits a declared baseline, investigates a specific question, and returns methods, evidence, counterexamples and remaining residuals to the wider research community.

The objective is not to require every contributor to implement the entire market intelligence system. A contributor may improve a single computational responsibility, challenge a mathematical assumption, reproduce a fixture, or establish a better experimental protocol. Negative results are legitimate contributions.

The initial release is a research architecture and specification package, not a validated trading system. The six relay directions below are proposed, not completed or commissioned projects. No performance, profitability or novelty claim follows from their inclusion.

## 2. Proposed relay portfolio

| ID | Proposed directory | Responsibility | Dependency |
|---|---|---|---|
| RP-001 | `RP-001-High-Performance-Event-Sequence-Search-Engine/` | Symbolic localization | Data and event contracts |
| RP-002 | `RP-002-Adaptive-VIP-Extraction-and-Dynamic-Filler-Learning/` | Event qualification | Event contracts and reference search |
| RP-003 | `RP-003-Alternative-Framing-and-Geometric-Filtering-Methods/` | Low-cost filtering | Anchor and frame contracts |
| RP-004 | `RP-004-Structural-Scoring-Tree-and-Correspondence-Intelligence/` | Fine matching | Correspondence and scoring contracts |
| RP-005 | `RP-005-Dual-Differential-Trees-and-Mountain-Echo-Scaling/` | Organization and reuse | Qualified pairwise reference computations |
| RP-006 | `RP-006-Empirical-Market-Validation-and-Growing-Pattern-Discovery/` | Market evidence and learning | Time-safe recognition and evaluation contracts |

These names reserve a research namespace. Create a directory only when its contribution begins; empty placeholders are unnecessary. Dependencies describe evidence requirements, not a prohibition on parallel exploration.

### RP-001 — High-Performance Event Sequence Search Engine

**Question:** Can a generic event search engine preserve localization recall while reducing computational cost?

Inherit [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md) and [EX-004](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md). Begin with exhaustive enumeration of eligible starts and compare an indexed or merge-based implementation against it. Preserve overlapping occurrences, hard segment boundaries, effective event deltas, anchor hypotheses and coverage status.

Deliver a reference implementation, optimized method, candidate-set comparison and cost ledger. Measure recall against the same candidate universe, index construction and maintenance, memory and query latency. A linear single-candidate scan is not a claim of linear global search. Budget-limited or heuristic coverage must remain explicit.

### RP-002 — Adaptive VIP Extraction and Dynamic Filler Learning

**Question:** Can contextual event qualification accommodate weak or extra VIPs without discarding meaningful evidence?

Inherit [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md) and [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md). Compare fixed and adaptive qualification policies using the same raw observations. Keep original event identity, effective type, reason, perspective and policy version. Recompute effective adjacent deltas after downgrading; enforce protected anchors, filler budgets and hard boundaries.

Deliver a qualification plugin, policy registry entries and counterexamples. Evaluate missed matches, candidate expansion and meaningful VIPs incorrectly downgraded. Distinguish observation, recognition, perspective and structural missingness. Unknown evidence is not a filler by default. Phase-one downgrade does not automatically change downstream frame membership.

### RP-003 — Alternative Framing and Geometric Filtering Methods

**Question:** Which inexpensive descriptors provide complementary exclusion power under explicit contracts?

Inherit [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) and [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md). Start from the canonical equal-H collision. Compare signed H, split-frame descriptors, dispersion and alternative normalization perspectives. Separate heuristic rejection from certified exclusion.

Deliver mathematical derivations, executable fixtures, filter-order experiments and a false-rejection ledger. For certified exclusion, prove the necessary condition under the declared downstream scoring contract; otherwise retain or shadow-test the candidate. Include equality boundaries, missing evidence and normalization changes. Measure end-to-end cost rather than descriptor cost alone.

### RP-004 — Structural Scoring Tree and Correspondence Intelligence

**Question:** How can structural matching grow from fixed correspondence to bounded edits and partial evidence?

Inherit [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md) and [EXT-001](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md). Establish L1 fixed correspondence first, then L2 bounded edits. Treat L3 general partial correspondence as a separate research extension, not a score threshold.

Deliver correspondence maps, local scores, root scores, residuals, uncertainty bounds and method versions. Compare fixed alignment, edit-distance and DTW baselines where compatible. Do not treat absent evidence as a zero score or silently renormalize missing weights. Route missing-VIP residuals upstream for targeted evidence recovery, re-extraction or perspective changes.

### RP-005 — Dual Differential Trees and Mountain-Echo Scaling

**Question:** Can historical computation and group-level CCC reduce pairwise search while preserving qualified coverage?

Inherit [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EX-013](../examples/EX-013-Dual-Differential-Tree-Construction-Lab.md), [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md) and [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md). Construct independent target and occurrence trees, with explicit group membership, compatible bounds and unknown frontiers. Use Calling, Echoing and Grouping to progressively refine Cartesian regions.

Deliver tree construction, typed echo responses (EXCLUDE, REFINE, LEAF_READY, UNRESOLVED), certificate records and coverage ledgers. Compare against exhaustive pairwise decisions. Check disjoint child coverage, deduplication, stale certificates, incremental revisions and dependency-aware reuse. Report worst-case behavior, build costs and memory. Grouping alone does not establish a speedup.

### RP-006 — Empirical Market Validation and Growing Pattern Discovery

**Question:** Can independently qualified structural occurrences support useful, stable market hypotheses and new pattern proposals?

Inherit [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md) and the [market validation protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md). Separate recognition, impact measurement and effectiveness. Preserve occurrence, confirmation, decision and execution times. Freeze development-selected methods before evaluating held-out periods.

Deliver reproducible historical replay, benchmark comparisons, cost assumptions, event-context evidence and uncertainty estimates. Include abstention coverage, multiple-testing controls, overlapping outcome handling and sensitivity to transaction costs. Distinguish verified absence of a specified event from unknown context. Conditional branches require independent validation; association is not causality. Synthetic examples are not empirical market evidence.

## 3. Modular Relay Piece organization

Use the following suggested layout, retaining only directories needed by the contribution:

```text
relay/
  RP-NNN-Descriptive-Name/
    README.md
    papers/
    specs/
    examples/
    extensions/
    research/
      CLAIMS-AND-EVIDENCE.md
      TESTABLE-HYPOTHESES.md
      OPEN-RESIDUALS-AND-RELAY.md
      MVP-VALIDATION-ROADMAP.md
    figures/
    implementation/
```

The local README states the inherited release, question, scope, dependencies, evidence status, reproduction commands and integration proposal. Preserve stable identifiers and relative links. Use local namespaces for new assets rather than renumbering the parent repository. A relay may remain a standalone research result without merging into the core algorithm.

## 4. Contribution record

The following YAML is an illustrative record, not an additional mandatory schema. Replace placeholders with actual values and preserve provenance.

```yaml
relay_id: RP-003
baseline_version: '0.1.0'
baseline_revision: null
status: PROPOSED
question: 'Can split-frame bounds safely reject the canonical H collision?'
claim_refs: []
hypothesis_refs: []
residual_refs: []
method_id: null
method_version: null
perspective_id: null
contract_digest: null
inheritance: GUIDANCE
evidence:
  mathematical_proof: null
  synthetic_fixture: null
  independent_validation: null
  reproduction_command: null
limitations: []
open_residuals: []
integration_proposal: null
```

Null values mean not supplied, not zero or validated. Use existing registry identifiers where applicable. Do not assign a new method an ACTIVE status merely because its proposal is documented.

## 5. Conditional inheritance and integration

| Qualification | Meaning | Required action |
|---|---|---|
| EXACT | Relevant contracts and dependencies match | Reuse with provenance |
| CONDITIONAL | Reuse is valid under stated conditions | Check conditions and record proof |
| GUIDANCE | Prior result informs a new proposal | Recompute or independently validate |
| INVALID | Relevant dependencies or contracts conflict | Do not reuse the result |

A changed perspective, extraction policy, frame membership, correspondence, score weight or data revision can invalidate downstream evidence. Consult [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md) before integration. Preserve immutable raw observations and versioned derived evidence. A narrower group may inherit an exclusion certificate only when the proof remains valid for the subset.

Use the method lifecycle PROPOSED → DEVELOPMENT_QUALIFIED → INDEPENDENTLY_VALIDATED → ACTIVE, with RETIRED available when a method is superseded or invalidated. Promotion requires evidence appropriate to the method's scope and authorized review. Research publication and operational promotion are distinct decisions.

## 6. A small first relay: the H collision

A useful starting experiment requires no market data. Use the manually designated, six-member, equal-weight frame with the final member as anchor:

```python
from fractions import Fraction as F
T = [100, 110, 103, 112, 106, 115]
C = [100, 112, 101, 112, 106, 115]
def H(x):
    return F(x[-1]) - F(sum(x), len(x))
residual = [(c-C[-1])-(t-T[-1]) for t,c in zip(T,C)]
e = F(sum(map(abs,residual)),len(T))
q = F(1,5) + F(3,5)*max(0,1-e/2) + F(1,5)
assert H(T) == H(C) == F(22,3)
assert e == F(2,3) and q == F(4,5)
assert q < F(85,100)
```

Here event and temporal component scores are fixed at one by the fixture contract. H cannot distinguish the pair, but the declared structural score rejects it. This is not a claim about automatically extracted VIP membership or market prediction.

For a follow-up, partition the aligned residuals into index groups [0,1] and [2,3,4,5]. The weighted absolute group-mean residual is 2/3. By the triangle inequality this is a lower bound on pairwise MAE, and it yields a structural score upper bound of 0.80 under this fixed contract. A relay may investigate whether the additional descriptor is economical across a broader independent corpus.

## 7. Research qualification gates

Before proposing integration, identify which gates apply:

- Mathematical: definitions, assumptions, boundary conditions, counterexamples and numerical tolerance.
- Algorithmic: reference equivalence or explicit approximation, candidate coverage, failure and unresolved states.
- Engineering: reproducibility, dependency versions, resource accounting, incremental invalidation and interface compatibility.
- Market: temporal availability, independent evaluation, benchmark and costs, uncertainty and limitations.
- Learning: separate proposal, execution and verification; compare alternatives and retain failed methods as evidence rather than promoting them.

Use [claims and evidence](../research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](../research/TESTABLE-HYPOTHESES.md), [benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md) and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) as the parent research map. A gate may be inapplicable to a narrow contribution; state why. A mathematical proof does not establish economic usefulness, and a synthetic fixture does not establish generalization.

## 8. Collective learning and research inheritance

A Human-AI Collaborative Unit can contribute a local method, experiment or critique. Multiple units can exchange qualified evidence through common semantic identifiers (UTN), conditional inheritance (NCII), composable FIU interfaces and explicit relay records. AI-assisted interpretation can help recover context and research high-water marks, but the original evidence remains authoritative. Preserve human review, provenance, data permissions and independent verification. Agreement among models is not independent empirical confirmation.

The proposed HACI-CL direction investigates whether collaborative familiarity and structured exchange can improve collective research capability. The proposed PL-GMI direction extends market research toward principle and method learning. Both remain separate future research openings; neither is a prerequisite for the current MVP. See [authors' reflection](../AUTHORS-REFLECTION.md) and [future directions](../FUTURE-DIRECTIONS.md).

## 9. Returning a contribution to the parent project

Submit a bounded proposal through the repository's available contribution channel, with baseline revision, reproduction instructions, changed contracts, evidence and residuals. A maintainer may accept a documentation-only relay, request further evidence, preserve an alternative method in parallel, or integrate a qualified implementation. No review turnaround or acceptance is promised.

Update relevant registries only after identifiers and semantics are reconciled. Record accepted changes in [CHANGELOG](../CHANGELOG.md), including invalidated dependencies and required regression tests. Keep the original release reproducible. Follow the repository license and applicable data rights; do not publish restricted market data, credentials or private research records.

## 10. Closing principle

A growing research system should preserve not only what has been learned, but also the conditions under which it was learned, the methods by which it was verified, and the residuals that make the next generation of learning possible.

**Preserve evidence. Expose residuals. Qualify inheritance. Enable the next relay.**
