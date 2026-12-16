# DISC-002 — Algorithm Review, Extensions and Critical Synthesis

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Discussion date:** 2026-12-15  
**Status:** Reconstructed discussion archive; proposed architecture, not an empirical result.

## 1. Purpose and provenance

This archive reconstructs the conceptual development following the original PRD in [DISC-001](DISC-001-Original-PRD-and-Core-Algorithm-Proposal.md). It is an editorial synthesis of the available discussion context, not a verbatim transcript. The mathematical formalizations and engineering contracts below distinguish subsequent refinements from the original proposal. The purpose is to preserve not only the resulting methods but also the reasoning by which their responsibilities, limitations and relationships were identified.

The original proposal asked how to locate all occurrences of a target market curve pattern, measure their impacts and assess their effectiveness, then extend the computation to multiple targets, multiple curves and per-event interference. Its musical analogy suggested progressively examining pitch sequence, timbre and fine sound quality. The analogy motivates a cascade; it does not establish mathematical equivalence between music and financial markets.

## 2. Review: the central architectural insight

The most important feature of the proposal is not any individual descriptor. It is the allocation of different computational responsibilities to different representations and stages.

| Stage | Representation | Primary responsibility | Output |
|---|---|---|---|
| 1 | VIP event language and adjacent deltas | High-recall localization | Candidate windows and anchor hypotheses |
| 2 | Qualified anchor and geometric frame | Low-cost qualification or exclusion | Retained, excluded or unresolved candidates |
| 3 | Correspondence and structural scoring tree | Fine structural qualification | Scores, evidence, residuals and decisions |
| Downstream | Point-in-time context and mature outcomes | Impact and effectiveness evaluation | Independent market evidence |

The upstream stage need not solve the downstream problem. The downstream stage should reuse qualified upstream evidence rather than repeat its work. Nevertheless, every irreversible exclusion must be justified by the intended final acceptance contract, or explicitly identified as heuristic with measured recall loss.

A useful distinction is between mathematical closure (the computations are well-defined), computational-economic closure (the organization is beneficial under equivalent quality), and method-learning closure (the system can propose, execute, validate and inherit improvements). The present release designs these closures; it does not demonstrate all three.

## 3. Extension: event language and reference formation

Peak, Valley, Cliff and Filler (P/V/C/F) form a compact event vocabulary. The event word is a searchable representation, while its CCC retains time, value, prominence, slope, duration, confidence, provenance and extraction settings. A cliff may occupy an interval, whereas a peak or valley is represented by a point under the chosen extraction contract. Overlaps and boundaries require explicit rules.

This separation permits existing exact sequence search, inverted indexes, n-grams and multi-pattern automata to become candidate method resources. Fuzzy matching and bounded alignment can be evaluated when strict event sequences are insufficient. A symbol match is not a guarantee of geometric similarity.

The later discussion identified two complementary reference systems:

- Adjacent delta: `d_i = y_i - y_(i-1)`, available locally before a target occurrence has been established.
- Anchor delta: `D_i = y_i - y_a`, available after the triggering anchor has been qualified.

For an unchanged ordered sequence and `i < a`, `D_i = -sum(d_k, k=i+1..a)`. The representations are mathematically convertible; the engineering issue is when the reference becomes available. Prefix sums or original observations can support the transformation. Phase 1 proposes a reference; Phase 2 qualifies and uses it. This is Progressive Reference Formation, rather than an assertion that the two representations are mathematically incompatible.

The subsequent dynamic filler proposal makes event qualification a Control Plane responsibility. A stable merge engine can call `isFiller(w, cp)` on resolved evidence. Preserve the original event and its CCC, effective role, reason, policy version and protected-anchor status. Recompute adjacent deltas between retained events. A deterministic no-backtracking scan is linear in the lengths scanned per candidate under constant-time qualification; this is not a global search complexity guarantee. Budget limits and unknown evidence must remain visible. See [DISC-003](DISC-003-Missing-VIP-and-Dynamic-Filler-Qualification.md) and [DISC-004](DISC-004-Delta-Reference-Decoupling-and-Responsibility-Sharing.md) for the dedicated planned archives.

## 4. Extension and critique: Half-Magnitude framing

The original descriptor is the signed difference between the triggering anchor value and the mean of the selected VIP frame:

`H = y_a - sum(y_i)/n = -mean(D_i)`.

Frame membership, anchor inclusion, normalization, weights and observation availability are part of the contract. H is invariant under a common additive translation. Under `y' = alpha*y + beta`, H becomes `alpha*H`; it is not generally scale invariant. Relative-price, log-price, volatility and range normalization are alternative Perspectives, not interchangeable defaults.

### 4.1 Canonical collision

Use manually designated six-member frames, with the final member as anchor:

| Frame | Prices | H |
|---|---|---|
| T | 100, 110, 103, 112, 106, 115 | 22/3 |
| A | 120, 130, 123, 132, 126, 135 | 22/3 |
| B | 100, 112, 101, 112, 106, 115 | 22/3 |
| C | 200, 220, 206, 224, 212, 230 | 44/3 |

A is a translation of T. B has the same H but different internal geometry. These frames are not claims about automatic VIP extraction. Equal H is insufficient for final qualification.

### 4.2 From heuristic to certified exclusion

Under fixed equal-weight aligned membership, let `e_i = D_C,i - D_T,i`. Then `abs(H_T-H_C) = abs(mean(e)) <= mean(abs(e)) = MAE` by the triangle inequality. A fixed partition into blocks gives the complementary bound `L_split = sum_b (n_b/n)*abs(mean_b(e))`, so `abs(H_T-H_C) <= L_split <= MAE`.

For the canonical root score with geometry weight 0.6, geometry scale 2, and other scores bounded above by one, a valid upper bound is `U = 0.4 + 0.6*max(0,1-L/2)`, where L is a certified lower bound on MAE. If U is strictly below the acceptance threshold 0.85, exclusion is safe under this contract. Equality is retained. The original H-filter fixture additionally requires H distance greater than its configured tolerance 2. A complementary split-frame filter requires its own explicit contract.

For B, the residual vector is `[0,2,-2,0,0,0]`. H distance is zero, MAE is 2/3, and the partition `[0,1] | [2,3,4,5]` yields L_split = 2/3. The resulting score upper bound is 0.8. A different partition can yield zero. Descriptor selection and partition design are therefore research tasks; the example does not establish their general performance.

Missing membership can change H. Removing member k while retaining the anchor changes H by `(y_k-mean(y))/(n-1)` for n > 1. Unknown membership or correspondence must not be treated as a certified exclusion. An interval descriptor can support PASS, REJECT or UNDETERMINED decisions, with unresolved evidence forwarded for further computation.

## 5. Extension and critique: structural scoring

The original pairwise comparison idea is extended into three separate responsibilities: establish correspondence, evaluate local CCC differences, and aggregate qualified evidence. A proposed MVP tree separates event structure, geometry and temporal structure. Market context is a distinct sibling evaluation, not a hidden component of morphology.

The first implementation should emphasize aligned L1 matching, with bounded near-aligned L2 alternatives. General L3 unaligned matching remains open. Missing observations, recognition failures, Perspective-dependent omission and genuine structural absence are distinct diagnoses. Downstream residuals can request limited upstream recomputation rather than forcing global reprocessing.

A fixed weighted score is a useful reference implementation, but not a probability. Mandatory gates, vetoes and unresolved evidence must be represented separately. For normalized nonnegative weights, observed weighted score L and observed weight c, the total score is bounded by `[L,L+1-c]` if missing local scores lie in [0,1]. Do not silently renormalize missing evidence. Learn weights and structures only through independent qualification.

The output should preserve correspondence, local scores, residuals, coverage, method versions and decision status. Similarity is the current result; residual is a resource for future growth.

## 6. Organizational extensions and computational economics

### 6.1 Multiple patterns and curves

A sparse relation between target IDs and occurrence IDs is the underlying comparison object. Pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric trees are different views of this relation. They must not create duplicate evidence. Mother-child FIUs can encapsulate preparation, localization, framing, matching and publication. Shared observations and intermediate results are reusable only under compatible dependency contracts.

### 6.2 Dual differential trees and Mountain-Echo

Organize targets and occurrence candidates in separate differential trees. Historical computations supply group CCCs, descriptors, evidence and residuals. For certified H intervals `[l_T,u_T]` and `[l_C,u_C]`, the minimum possible distance is `max(0,l_T-u_C,l_C-u_T)`. If this bound exceeds the relevant tolerance and satisfies the final exclusion contract, the corresponding Cartesian region can be excluded. Unknown members must be separately routed or enclosed conservatively.

Mountain-Echo adds calling, echoing, grouping, refinement and stopping responsibilities to the trees. A tree alone is not a search algorithm. Echoes should carry region IDs, bounds, coverage, versions and certificate dependencies. Refinement must partition the remaining pair universe without omissions or double counting. Historical changes invalidate affected certificates. Worst-case pairwise work remains possible.

### 6.3 Economics and learning

For N initial candidates, stage costs c1,c2,c3 and conditional retention rates r1,r2, the simplified cascade cost is `N*c1 + N*r1*c2 + N*r1*r2*c3`. With N=1,000,000, c1=1, c2=8, c3=100, r1=.05 and r2=.20, the modeled cost is 2.4 million units versus 100 million for exhaustive fine matching. This is illustrative arithmetic, not a measured speedup. Index construction, maintenance, memory, communication, output and evidence acquisition must be included in real comparisons. Quality and coverage must be equivalent for an exact-mode speed claim.

The research object is not merely the fastest filter, but the allocation of responsibilities, order of methods, and conditions under which each method is qualified. Existing SAX, DTW, Matrix Profile, exact search and hierarchical indexing should be inherited and compared rather than reinvented. See [Baselines](../research/BASELINES-AND-RELATED-WORK.md).

## 7. Market meaning, interference and independent validation

Recognition, impact measurement and effectiveness are separate computational responsibilities. A structurally similar occurrence need not predict a similar outcome. Impact includes direction, horizon return, favorable/adverse excursions, persistence and benchmark-relative outcomes. Market effectiveness additionally requires point-in-time availability, executable prices, transaction costs, independent samples and statistical uncertainty.

Per-event interference can affect morphology, context, outcomes or the suitability of a method. Preserve a shared morphological parent where appropriate and propose conditional branches only when evidence supports them. Distinguish known relevant events, verified absence of specified events, and unknown context. A conditional association is not causal identification. A branch must earn its added complexity through independent validation.

The future Principle Learning and Growing Market Intelligence (PL-GMI) direction can study public accounts of systematic investment research, including Ray Dalio's historical case-based approach. This is a conceptual research connection, not a claim about Bridgewater's internal algorithms. The present project focuses on curve morphology and interfaces to events and context; economic mechanisms and principle-generation methods remain a separate research window.

## 8. Critical synthesis: from matching to growing intelligence

The proposed progression is known-pattern search, qualified occurrence organization, residual localization, candidate pattern discovery, method proposal, controlled execution, independent validation and conditional inheritance. Preserve exploration budgets so the current pattern library does not suppress all novel evidence. A new pattern or method must not become active merely because it explains development data.

Five learning objects emerge: patterns, recognition methods, filtering methods, fine qualification methods, and organizational methods. Each can have its own Perspective, Control Plane and FIU lifecycle. This connects the project to prior SI work on Language Scaling, method learning, residual-directed intelligence, Mountain-Echo, conditional inheritance and evolutionary freedom. These connections are research design lineage, not evidence of comparative superiority.

The general architectural proposition is that intelligence may grow through better allocation, organization, cooperation and evolution of computational responsibilities, without requiring every individual computational unit to become more intelligent. This proposition is testable through ablation and independent quality-constrained benchmarks.

## 9. Traceability and relay

| Research asset | Role |
|---|---|
| [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md) | Distinguishes identities, guarantees, fixtures, proposals and hypotheses |
| [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md) | Independent experimental gates |
| [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md) | Quality-constrained comparison and ablations |
| [Market protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md) | Temporal and empirical qualification |
| [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) | Six proposed Relay Pieces and unresolved tasks |
| [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) | Bottom-up implementation and evidence gates |
| [High-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md) | Portable research understanding and boundaries |

The immediate engineering priority is an exhaustive reference matcher, followed by high-recall event localization, certified geometric filtering and structural scoring. Market data auditing may proceed in parallel. Neither full implementation nor empirical market advantage has been established by this discussion.

**Relay principle:** preserve the reasoning that produced the method, the counterexamples that constrained it, and the evidence required to improve it. A research archive should transmit the next research starting point, not only the final design.
