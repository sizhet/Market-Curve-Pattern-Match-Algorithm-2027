# Start Here — MCPMA-2027

**Market Curve Pattern Matching Algorithm 2027**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*  
Version: v0.1.0 | Research architecture and validation roadmap

## 1. What this repository is for

MCPMA-2027 investigates how to locate occurrences of given market curve patterns, qualify their structural similarity, measure subsequent market impact, and learn better patterns and computational methods over time. Its central engineering proposition is that different stages should specialize in different computational responsibilities while sharing evidence and versioned interfaces.

This is a research repository, not a production trading system. Mathematical identities and authored synthetic examples support the design; they do not establish market profitability, measured speedup, or general matching completeness. Start with the [README](README.md) for the overall architecture. Use the routes below according to your research objective rather than reading every asset sequentially.

## 2. A ten-minute orientation

| Stage | Responsibility | Output |
|---|---|---|
| Preparation | Extract VIPs and encode P/V/C/F event words with CCC evidence | Versioned event representation |
| Phase 1 | Event sequence search, adjacent deltas, dynamic filler qualification | Candidate windows and anchor hypotheses |
| Phase 2 | Qualify anchor, construct frame, compute Half-Magnitude and complementary bounds | Retained, safely excluded, or unresolved candidates |
| Phase 3 | Establish correspondence and compute structural scoring tree | Score, qualification, evidence and residuals |
| Market evaluation | Measure subsequent outcomes and test economic effectiveness | Time-qualified impact and independent evaluation records |
| Method learning | Generate, execute and verify alternative methods | Versioned candidate or qualified research assets |

Phase 1 should favor recall; Phase 2 should reduce expensive comparisons without silently sacrificing required coverage; Phase 3 should resolve structural qualification. A candidate retained by a filter is not yet a qualified match. A qualified structural match is not a validated trading signal.

Adjacent delta uses a moving local reference; anchor delta uses a common reference established after localization. This is progressive reference formation, not mathematical incompatibility. Control Plane settings specify the contract at each stage.

## 3. Route A — Market researchers

**Question:** Can historical structural occurrences be located and their subsequent outcomes evaluated under realistic information and execution constraints?

Read in this order:

1. [MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives](papers/MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md)
2. [MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement](papers/MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md)
3. [MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation](papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md)
4. [MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching](papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md)

Then work through:

1. [EX-001-A-Simple-Market-Curve-Pattern-Walkthrough](examples/EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md)
2. [EX-011-Pattern-Impact-and-Effectiveness-Lab](examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md)
3. [EX-012-Event-Interference-and-Pattern-Branching-Lab](examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md)
4. [EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab](examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md)

Use the [market validation protocol](research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md) before testing real data. Freeze the universe, adjustment convention, decision clock, horizon, benchmark, costs and eligibility rules. Distinguish event occurrence, confirmation, decision, execution and outcome maturity. Compare against exposure-matched and simple predeclared baselines. Preserve unknown event context instead of labeling it as absence.

**First contribution:** a reproducible, time-separated historical replay with explicit costs, uncertainty, and negative results. Do not optimize on the final test period. The synthetic examples are arithmetic exercises, not evidence of investment effectiveness.

## 4. Route B — Algorithm and system engineers

**Question:** Can a staged search system deliver equivalent qualified results at lower total computational cost under a declared contract?

Read:

1. [MCPMA-003-VIP-Events-and-Market-Curve-Event-Language](papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)
2. [MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility](papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
3. [MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization](papers/MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
4. [MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification](papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md)
5. [MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering](papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md)
6. [MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees](papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
7. [MCPMA-010-Three-Phase-Integration-and-Computational-Economics](papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)

Implementation contracts:

1. [SPEC-001-Market-Curve-Data-and-CCC-Schema](specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md)
2. [SPEC-005-Event-Sequence-Search-and-Merge-Engine](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md)
3. [SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md)
4. [SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md)
5. [SPEC-008-Half-Magnitude-Filtering-Algorithm](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md)
6. [SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md)
7. [SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces](specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md)
8. [SPEC-014-Control-Plane-Settings-and-Method-Versioning](specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md)

Start with EX-003 through EX-009, then EX-013 through EX-015 for tree search and incremental reuse. The [canonical fixture registry](registry/CANONICAL-EXAMPLE-DATA.json) supplies authored input and expected results. Consult the [benchmark design](research/BENCHMARK-DESIGN-AND-METRICS.md) for correctness and computational economics tracks.

Implement a brute-force reference before optimization. Keep original observations immutable, preserve event qualification history, and make coverage status explicit. Use deterministic pair keys, frozen contracts and versioned dependencies. A Boolean `isFiller` interface is appropriate only for resolved qualification; unknown evidence needs an explicit unresolved state. Fixed-policy single-attempt merge complexity does not establish global search complexity.

**First contribution:** a small executable reference pipeline with fixture assertions, exhaustive comparison and a cost ledger including preparation, indexing, verification and maintenance.

## 5. Route C — Structural Intelligence researchers

**Question:** Which computational responsibilities can be decoupled, independently learned, and recombined into growing intelligence?

Read:

1. [MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility](papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
2. [MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences](papers/MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md)
3. [MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering](papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md)
4. [MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search](papers/MCPMA-017-Historical-Computation-Reuse-and-Incremental-Market-Search.md)
5. [MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning](papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md)
6. [MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units](papers/MCPMA-019-Multi-Perspective-Control-Plane-and-Flow-Intelligence-Units.md)
7. [MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook](papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md)

Explore:

1. [EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md)
2. [EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md)
3. [EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes](extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md)
4. [EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching](extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md)
5. [EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation](extensions/EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md)
6. [EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md)
7. [EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation](extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md)

The central research objects include progressive reference formation, contextual structural-node qualification, dual differential trees, group-level CCC, FIU interfaces and residual-driven method learning. L1 fixed correspondence is the initial scope; bounded L2 correspondence is an extension; L3 general unaligned matching remains open. Alignment is not a similarity-score category.

Read the [research high-water marks](research/RESEARCH-HIGH-WATER-MARKS.md) and [open residuals](research/OPEN-RESIDUALS-AND-RELAY.md). Investigate the mathematical, computational-economic and method-growth layers separately. Cross-domain transfer is a hypothesis requiring its own contracts and evidence.

**First contribution:** a counterexample-driven method proposal, with an explicit failure case, compatibility conditions, alternative method, executable test and independent qualification plan.

## 6. Route D — Collective Learning participants

**Question:** How can research reasoning, evidence and methods be inherited across human-AI collaborative units without inheriting unqualified conclusions?

Read:

1. [DISC-001-Original-PRD-and-Core-Algorithm-Proposal](discussions/DISC-001-Original-PRD-and-Core-Algorithm-Proposal.md)
2. [DISC-002-Algorithm-Review-Extensions-and-Critical-Synthesis](discussions/DISC-002-Algorithm-Review-Extensions-and-Critical-Synthesis.md)
3. [DISC-003-Missing-VIP-and-Dynamic-Filler-Qualification](discussions/DISC-003-Missing-VIP-and-Dynamic-Filler-Qualification.md)
4. [DISC-004-Delta-Reference-Decoupling-and-Responsibility-Sharing](discussions/DISC-004-Delta-Reference-Decoupling-and-Responsibility-Sharing.md)
5. [DISC-005-Collaborative-Familiarity-and-Collective-Learning](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md)

[EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md)

The discussion archives are English reconstructions of research reasoning, not verbatim transcripts. Compare original proposals with subsequent refinements and final specifications. Preserve the distinction between proposal, execution and independent validation. Collaborative familiarity may reduce coordination costs but may also reinforce shared errors.

A useful relay package contains a stable identifier, parent research references, the problem and residual, proposed method, frozen settings, input provenance, reproducible execution instructions, results (including failures), qualification boundaries and remaining questions. Distinguish independent evidence from repeated reports of the same experiment. Respect data rights and privacy.

**First contribution:** reproduce an existing example independently or submit a bounded Relay Piece that resolves one open residual. The future HACI-CL direction is a research proposal, not evidence of established collective intelligence scaling.

## 7. First hands-on mathematical check

Use the manually designated six-member frame T = [100, 110, 103, 112, 106, 115] and collision candidate B = [100, 112, 101, 112, 106, 115]. Both use the final member as anchor and equal weights, including the anchor. These frame members are not a claim that all six samples are automatically extracted VIPs.

The adjacent deltas of T are [10, -7, 9, -6, 9]. Its anchor deltas are [-15, -5, -12, -3, -9, 0]. Both T and B have sum 646 and signed Half-Magnitude H = 115 - 646/6 = 22/3. Yet their aligned anchor-delta MAE is 2/3.

Under the canonical fixed correspondence contract, geometric score is max(0, 1 - MAE/2), event and temporal scores are 1, and weights are 0.2, 0.6, 0.2. B therefore scores 0.80 and fails the 0.85 threshold. Equal H does not establish structural equality.

```python
from fractions import Fraction as F
T = [100, 110, 103, 112, 106, 115]
B = [100, 112, 101, 112, 106, 115]
def H(v): return v[-1] - F(sum(v), len(v))
def D(v): return [x-v[-1] for x in v]
e = F(sum(abs(x-y) for x,y in zip(D(T),D(B))), len(T))
q = F(1,5) + F(3,5)*max(0,1-e/2) + F(1,5)
assert H(T) == H(B) == F(22,3)
assert e == F(2,3) and q == F(4,5)
assert q < F(85,100)
```

For compatible fixed aligned frames, the triangle inequality gives |H(T)-H(B)| <= MAE. This can support a certified score upper bound under the stated scoring contract. A heuristic H threshold alone is not a general proof of safe final exclusion. Missing or incompatible evidence must be retained for resolution when exhaustive coverage is required.

## 8. Validation gates and implementation sequence

| Milestone | Minimum objective |
|---|---|
| MVP-0 | Freeze data and event semantics; reproduce mathematical fixtures |
| MVP-1 | Verify event localization recall against an exhaustive reference |
| MVP-2 | Measure filter retention and false rejection; certify applicable bounds |
| MVP-3 | Verify correspondence, scoring, missing-evidence and pipeline decisions |
| MVP-4 | Evaluate multi-pattern organization, contextual branching and time-safe market outcomes |
| MVP-5 | Evaluate dual-tree search, incremental reuse and independently qualified method learning |

Use the [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md), [claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](research/TESTABLE-HYPOTHESES.md) and [baselines](research/BASELINES-AND-RELATED-WORK.md). The milestones are proposed work, not completed implementation stages.

Maintain separate correctness, computational economics, market effectiveness and exploratory learning records. Report coverage, uncertainty, unresolved cases and failure modes alongside favorable results. Promotion of a method requires independent qualification; a successful authored fixture alone is insufficient.

## 9. Navigation and next steps

- [Contents](CONTENTS.md): complete asset navigation.
- [Glossary](GLOSSARY.md): terminology and shared semantics.
- [Figure index](FIGURE-INDEX.md): architecture illustrations; consult specifications for normative definitions.
- [Future directions](FUTURE-DIRECTIONS.md): open research windows.
- [Relay invitation](RELAY-INVITATION.md): contribution and research inheritance.
- [Implementation guide](implementation/README.md): planned engineering organization.
- [Relay guide](relay/README.md): planned incremental research organization.

These links target the final repository layout; companion root guides are prepared separately. Figures are explanatory assets and require release review. Where an illustration conflicts with a mathematical contract, use the specification and record the discrepancy.

Begin with one bounded question, one reproducible example and one explicit qualification contract. Preserve the evidence and residuals so that the next researcher can inherit the method without inheriting its untested assumptions.
