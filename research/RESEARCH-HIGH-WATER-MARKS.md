# MCPMA-2027 — Research High-Water Marks

**Version:** v0.1.0  
**Status:** Research synthesis and relay baseline; not an empirical validation report.  
**Scope:** Market Curve Pattern Matching Algorithm 2027 — Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence.

## 1. Purpose and reading contract

A research high-water mark records the strongest presently articulated understanding, including the conditions under which it holds and the unresolved frontier. It is not a maturity rating or a claim of priority. This document preserves the conceptual and engineering advances of the December 2026 research discussion so that a later researcher or AI messenger can recover the reasoning without repeating the entire exploration.

The central design principle is that structural intelligence can grow through the allocation, organization, cooperation and evolution of computational responsibilities, not only through improving individual computational units. The present repository defines a proposed architecture, mathematical identities, conditional guarantees and synthetic examples. It does not establish empirical market advantage or an implemented growing intelligence system.

Read [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) for evidence categories, [Testable Hypotheses](TESTABLE-HYPOTHESES.md) for acceptance gates, [Baselines](BASELINES-AND-RELATED-WORK.md) for inheritance and novelty boundaries, and [MVP Roadmap](MVP-VALIDATION-ROADMAP.md) for implementation order. These documents govern qualification; this synthesis does not supersede them.

## 2. Ten principal high-water marks

### HWM-01 — Multi-phase, multi-perspective computational responsibility

**Current understanding.** A market pattern search need not be solved by one universal distance. The first phase localizes candidates in a symbolic space; the second uses anchor-relative geometry for inexpensive rejection; the third qualifies structural similarity through correspondence and a scoring tree. Each phase owns a different question, representation and error budget.

**Engineering consequence.** Freeze a common candidate universe and a final qualification contract. Compare the cascade with exhaustive qualification, accounting for preparation, index maintenance, unresolved candidates and output costs. An upstream gate may not silently eliminate a downstream-qualified candidate in exact mode.

**Evidence boundary and next frontier.** The cascade is an architectural proposal, not a measured speedup. A symbolic predicate that is not necessary for final qualification is heuristic unless the target contract explicitly requires it.

**Traceability:** CE-01, CE-15, CE-25; OR-02, OR-15; [MCPMA-010](../papers/MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

### HWM-02 — Reference-decoupled computational responsibility

**Current understanding.** Adjacent-event differences support generic search before a candidate anchor is known. Anchor-relative differences support geometric qualification after localization. These reference systems are mathematically convertible but have different computational responsibilities and availability conditions.

**Engineering consequence.** For ordered members define d_i = y_i - y_(i-1), S_i = sum of d_k through i, and D_i = S_i - S_a. Preserve source CCC, member identities, units and normalization. Do not confuse adjacent raw samples with adjacent retained events.

**Evidence boundary and next frontier.** The telescoping identity is exact for compatible ordered observations. The claim that decoupling improves cost or design simplicity requires comparison; it is not a claim that earlier algorithms could not use both references.

**Traceability:** CE-05, CE-06; OR-06; [MCPMA-004](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md), [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md).

### HWM-03 — Progressive reference formation

**Current understanding.** A reference may be a result of an upstream computation rather than a fixed input to the entire system. Localization proposes an anchor; qualification establishes its role and availability; downstream framing consumes the qualified reference.

**Engineering consequence.** Represent anchor hypotheses and qualified anchors separately, with support, time, membership and version. Route ambiguous anchors to evidence acquisition or parallel hypotheses. Reject safely only if every admissible reference is excluded under a complete contract.

**Evidence boundary and next frontier.** Retrospective re-anchoring is algebraically valid but may not be causally available. No historical decision may use a reference that was confirmed later.

**Traceability:** CE-06, CE-11; OR-06; [MCPMA-007](../papers/MCPMA-007-Triggering-Anchor-Based-Delta-Curve-and-Framing.md), [SPEC-007](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md), [EX-006](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md).

### HWM-04 — Event Language as a computational interface

**Current understanding.** Peak, Valley, Cliff and Filler form a compact vocabulary for search; rich Event CCC retains time, price, prominence, duration, confidence and provenance. This is a concrete Language Scaling proposal: a domain language supports a specialized computational responsibility rather than replacing all underlying evidence.

**Engineering consequence.** Use a stable token alphabet and versioned extraction and encoding policies. Distinguish point events from interval events, preserve overlaps and segment boundaries, and use exact or bounded approximate retrieval as declared. A deterministic merge may be linear per candidate attempt under constant-time qualification; global search includes starts, indexing and output.

**Evidence boundary and next frontier.** Symbolization is lossy. Mature symbolic and multi-pattern search methods are related work; novelty and retrieval advantage are not established.

**Traceability:** CE-02, CE-03; OR-01, OR-02, OR-05; [MCPMA-003](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md), [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [EX-004](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md).

### HWM-05 — Dynamic filler qualification and contextual structural nodes

**Current understanding.** A weak VIP need not retain its original importance for every task. A Control Plane can qualify it as an effective filler without deleting the observed event. A stable Merge Engine can call a learnable isFiller(w, cp) plugin. This suggests a broader isSkippable(node, cp) interface for structural members.

**Engineering consequence.** Prequalify deterministically in the MVP; preserve original and effective type, reason, policy version and evidence. Protect anchors, enforce skip budgets and hard boundaries, recompute adjacent deltas between retained events. Treat unresolved quality separately from false. Phase 2 and Phase 3 membership remain independently qualified.

**Evidence boundary and next frontier.** Downgrading an observed weak event cannot recover a genuinely unobserved critical event. General graph or Calling Path skipping must respect dependency semantics. Recall improvement and candidate expansion require independent tests.

**Traceability:** CE-04, CE-12, CE-27; OR-03, OR-04, OR-10, OR-22; [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

### HWM-06 — Anchor-based Half-Magnitude and complementary geometric bounds

**Current understanding.** A signed anchor-relative aggregate provides a cheap geometric descriptor. H = y_a - mean(y_i) = -mean(D_i). Translation cancels; scaling generally does not. Equal H does not imply equal shape. Complementary fixed partitions can tighten the lower bound without computing every local residual.

**Engineering consequence.** Under fixed aligned equal-weight membership, h = abs(H_T-H_C) <= L_split <= MAE. For geometry score max(0,1-MAE/sY), root upper bound U = 1-wG+wG*max(0,1-h/sY). The canonical two-gate H policy rejects only when h > tau and U < theta; equality is retained. Distinguish safe exclusion, heuristic guidance and unresolved evidence.

**Evidence boundary and next frontier.** Different alignment, weights, membership or normalization invalidate an unqualified transfer of the bound. A heuristic tolerance is not itself a proof of safe rejection.

**Traceability:** CE-07, CE-08, CE-09, CE-10, CE-11; OR-07, OR-08; [MCPMA-008](../papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md), [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

### HWM-07 — Structural scoring trees and residual-directed qualification

**Current understanding.** Fine matching is a generic-container comparison: correspondence first, local comparisons second, aggregation and qualification third. Event, geometric and temporal structures have separate responsibilities; market context is a separate evidence branch. A score is a result, while its residual decomposition is a resource for future growth.

**Engineering consequence.** Record correspondence, node scores, weights, coverage, vetoes and residuals. For normalized nonnegative weights and missing leaf scores in [0,1], observed weighted sum L and observed weight c imply root interval [L,L+1-c]. Route missing VIP evidence by observation, recognition, perspective or structural absence.

**Evidence boundary and next frontier.** A similarity score is not a calibrated probability. Fixed aligned L1 is the first implementation scope; bounded L2 is optional and general L3 remains open. Missing evidence is not evidence of absence.

**Traceability:** CE-12, CE-13, CE-14; OR-09, OR-10, OR-11; [MCPMA-009](../papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md), [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

### HWM-08 — Recognition, impact and effectiveness are separate intelligences

**Current understanding.** Correct shape recognition does not imply predictive or economic value. Measure the post-occurrence trajectory separately and qualify any decision method independently. Event interference may motivate conditional branching while preserving shared parent morphology.

**Engineering consequence.** Enforce anchor <= confirmation <= decision <= entry <= horizon, point-in-time evidence and outcome maturity. Use matched controls, costs, chronological partitions, purging and independent tests. Distinguish verified absence of a specified event, known event and unknown context.

**Evidence boundary and next frontier.** Synthetic replay is a demonstration, not market evidence. Association is not causation. Branches must earn independent qualification; no live trading or profitability claim follows.

**Traceability:** CE-21, CE-22, CE-23, CE-28; OR-11, OR-16, OR-17, OR-18; [MCPMA-011](../papers/MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md), [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

### HWM-09 — Dual differential trees, Mountain-Echo and historical reuse

**Current understanding.** Organize target patterns and occurrence candidates in independent differential trees. Calling, Echoing and Grouping progressively localize relevant pair regions. Historical leaf and group CCC may be reusable under compatible contracts. Multi-pattern results form a sparse comparison relation with multiple organizational views, not duplicate independent facts.

**Engineering consequence.** For enclosing H intervals, dmin=max(0,LT-UC,LC-UT). A group may be excluded only under a certified final-score bound and the declared gate. Maintain disjoint pair-region coverage, unknown frontier, dependency versions, and invalidation after corrections.

**Evidence boundary and next frontier.** Trees alone do not guarantee acceleration. Worst-case pairwise work remains possible; topology changes can invalidate group certificates. Compare with flat filtering and conventional indexing, including build and maintenance costs.

**Traceability:** CE-16, CE-17, CE-18, CE-19; OR-12, OR-13, OR-14; [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md), [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

### HWM-10 — From pattern search to growing pattern and method intelligence

**Current understanding.** The system may learn not only patterns but also recognition, filtering, qualification and organizational methods. A Mother FIU can compose specialized Child FIUs; versioned Control Planes determine their responsibilities. Residuals and counterexamples can motivate new methods, and qualified methods can be inherited conditionally.

**Engineering consequence.** Separate proposal, execution and validation. Preserve exploration budgets for unexplained or rejected windows. Freeze method versions and independent validation data; measure cost and quality jointly. LLMs may propose methods or reconstruct observable behavior, not certify their own proposals or reveal inaccessible internal mechanisms.

**Evidence boundary and next frontier.** Growing intelligence is a research hypothesis, not an implemented autonomous capability. Promotion, transfer and collective learning require independent evidence and governance.

**Traceability:** CE-20, CE-24, CE-25, CE-26, CE-27; OR-15, OR-19, OR-20, OR-21, OR-22; [MCPMA-018](../papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

## 3. Canonical numerical anchors

The following authored fixtures are compact reasoning anchors, not observed market data. They use the manual six-member frame, raw prices, equal weights, terminal anchor included, and fixed aligned correspondence unless otherwise specified.

| Quantity | Reference value | Interpretation |
|---|---:|---|
| Target T | [100, 110, 103, 112, 106, 115] | Manual frame, not automatic VIP extraction |
| Adjacent differences | [10, -7, 9, -6, 9] | Moving reference |
| Anchor differences | [-15, -5, -12, -3, -9, 0] | Common reference |
| H(T) | 22/3 | Signed descriptor |
| H(T+20) | 22/3 | Translation invariance |
| H(2T) | 44/3 | Scale sensitivity |
| Collision B | [100, 112, 101, 112, 106, 115] | Same H, different geometry |
| H distance T/B | 0 | Descriptor collision |
| MAE T/B | 2/3 | Fixed correspondence |
| Split bound T/B | 2/3 | Partition [0,1], [2,3,4,5] |
| Root score T/B | 4/5 | Weights .2/.6/.2, geometry scale 2 |
| H after removing first member | 29/5 | Membership sensitivity |
| EX-009 cascade | 6 → 5 → 4 → 3 | Predeclared synthetic windows |
| EX-014 pair coverage | 28/32 = 7/8 | 14 certified exclusions, 14 evaluated, 4 unresolved |
| EX-016 test improvement | 0.16 percentage points | Synthetic net return per eligible opportunity |

The strict P/V extraction fixture instead identifies interior indices 1–4; endpoints are unconfirmed. The manual six-member frame is an independent contract. Never merge these two membership definitions implicitly.

### Executable arithmetic checkpoint

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
def H(v): return F(v[-1])-F(sum(v),len(v))
def D(v): return [x-v[-1] for x in v]
r = [b-a for a,b in zip(D(T),D(B))]
e = F(sum(map(abs,r)),len(r))
l = F(abs(sum(r[:2]))+abs(sum(r[2:])),len(r))
assert H(T)==H(B)==H([x+20 for x in T])==F(22,3)
assert H([2*x for x in T])==F(44,3)
assert abs(H(T)-H(B))<=l==e==F(2,3)
assert F(2,5)+F(3,5)*(1-e/2)==F(4,5)
assert H(T[1:])==F(29,5)
assert F(14+14,32)==F(7,8)
assert F(12,100)-F(-4,100)==F(16,100)
```

These assertions check selected arithmetic only; they do not execute the search pipeline, tree traversal or market replay.

## 4. Cross-cutting high-water marks and transfer boundaries

### 4.1 Missing VIP as a typed residual

Observation Missing, Recognition Missing, Perspective Missing and Structural Missing require different responses. The downstream unit can identify a residual and call the appropriate upstream responsibility on a restricted interval. Unknown causes remain competing hypotheses. The working expectation that aligned VIPs are more common in liquid stock curves than in general time series is unverified. Strict localization can lose candidates before downstream diagnosis; preserve a bounded near-aligned retrieval interface. See EXT-001 and EXT-002.

### 4.2 Stable interfaces with evolving qualification

The separation of a stable merge engine from a learnable qualification plugin is a concrete instance of stable adaptation. The same principle applies to framing, scoring, and group summaries. Versioned interfaces and dependency-aware invalidation are prerequisites for safe reuse. The three-plane organization separates computational evidence, control settings and organizational responsibilities; it does not authorize unrestricted method mutation.

### 4.3 Computational economics as a learning object

For N candidate windows, unit costs c1,c2,c3 and conditional retentions r1,r2, the simplified cascade cost is N*c1 + N*r1*c2 + N*r1*r2*c3. At N=1,000,000, costs 1,8,100 and retentions .05,.20, this is 2.4 million modeled units versus 100 million for direct fine matching. This is arithmetic, not a runtime benchmark. Quality equivalence, index costs, memory, update costs and uncertainty must be measured. For two compatible commutative filters with fixed costs and retentions, A-first is cheaper or equal when cA*(1-rB) <= cB*(1-rA); dependencies and conditional retentions require a more general model.

### 4.4 Inheritance from the SI research lineage

The project is a concrete application of ideas from MI-SESI (market context and branching), MCN-MLP (curve normalization), LMSI (Language Scaling), CICWE (CCC and word encoding), TCI (trajectory channels), MET and DGML-IFL (method learning), MES-SI (Mountain-Echo), FIU (flow organization), NCII (conditional inheritance), GSTFI (stable interfaces), EFI (open evolution), and SI-CARO (comparative research outlook). These are conceptual connections, not evidence that their proposed methods have been independently validated. Use the related-work document for bibliographic verification and scope.

## 5. Two future research windows

**PL-GMI — Principle Learning and Growing Market Intelligence.** Study the generation of investment principles and methods, not merely their execution. Ray Dalio's publicly described historical case-study approach is a motivation for studying method formation. Curve morphology, event structure, economic context, economic mechanisms and principles form distinct research levels. MCPMA primarily addresses the first with interfaces to the next two. Do not infer proprietary Bridgewater workflows or causal economic mechanisms from curve similarity. Future work should verify public sources and compare method-generation protocols.

**HACI-CL — Growing Human-AI Collaborative Intelligence and Collective Learning.** Long-term collaboration suggests a hypothesis of collaborative familiarity: shared semantic vocabulary, reduced localization cost, method-call fluency, mutual inspiration and accumulated research assets. The discussion itself illustrates a possible research workflow, not a controlled experiment or evidence of subjective consciousness. Across multiple Human-AI Collaborative Units, UTN alignment, conditional inheritance, method transfer, FIU packaging and independent validation may convert parallel work into collective learning. Evaluate quality-adjusted cost, duplication, provenance, error correlation and transfer success. Scale alone is not intelligence. Preserve consent, attribution and intellectual-property boundaries. See EXT-010.

## 6. Relay map and next-generation starting points

| Relay | High-water marks primarily inherited | Next evidence target |
|---|---|---|
| RP-001 | HWM-01, HWM-04 | Complete event retrieval and fair search benchmarks |
| RP-002 | HWM-04, HWM-05, HWM-07 | Qualification, missing VIP and multiscale recall |
| RP-003 | HWM-02, HWM-03, HWM-06 | Certified framing and complementary bounds |
| RP-004 | HWM-07, HWM-08 | Exhaustive structural reference and correspondence |
| RP-005 | HWM-01, HWM-09, HWM-10 | Coverage certificates, reuse and scaling |
| RP-006 | HWM-08, HWM-10 | Independent market evidence and pattern discovery |

These are proposed responsibilities, not completed Relay Pieces. The detailed residual ownership in [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) remains authoritative. Begin with MVP-0 reference computation, then qualify localization, framing and matching before asserting end-to-end advantage. Market data auditing and independent component experiments can proceed in parallel.

## 7. AI messenger and portable research inheritance

A relay package should contain the repository revision, high-water mark IDs, claim and hypothesis IDs, frozen contracts, source CCC and fixture references, evidence status, counterexamples, open residuals and the next proposed experiment. Include what was tried and rejected, not just the preferred solution. A receiving researcher or AI should reconstruct the claim, reproduce its available evidence, identify changed assumptions and explicitly qualify any transfer. Do not assume access to the original conversation or to a persistent AI identity.

The high-water mark is a starting point, not an authority. When new evidence contradicts it, retain the earlier revision and record the correction, affected dependencies and revised scope. Use [Benchmark Design](BENCHMARK-DESIGN-AND-METRICS.md) and [Market Validation Protocol](MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md) for independent qualification.

## 8. Closing research principle

> Preserve the highest articulated understanding together with its evidence boundary; turn unresolved differences into addressable research resources; allow the next generation to inherit, challenge and improve the method.

The intended progression is mathematical closure, computational-economics closure, and method-learning closure. The first is partial and contract-specific; the latter two remain research objectives. The v0.1.0 release is a research and engineering design baseline, not a claim of completed implementation, established novelty, market profitability or autonomous intelligence.
