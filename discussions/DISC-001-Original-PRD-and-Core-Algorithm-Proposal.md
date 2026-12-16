# DISC-001 — Original PRD and Core Algorithm Proposal

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Discussion date:** 2026-12-15  
**Document role:** Reconstructed discussion archive  
**Evidence status:** Research proposal; not an implementation or empirical validation report.

## 1. Archival purpose and provenance

This document preserves the initial problem formulation and algorithmic intuition that initiated MCPMA-2027. It is an English reconstruction from the available discussion context, not a verbatim transcript. The ordering below follows the original three-part proposal: product requirements, core algorithm, and extensions. Later clarifications are explicitly separated in Section 6. No reconstructed wording should be treated as a direct quotation of either participant.

The original research objective was to turn a familiar market-analysis task into a concrete engineering exercise for Structural Intelligence (SI): given a target curve pattern, locate its occurrences in historical market curves, characterize their subsequent impacts, and evaluate their effectiveness. The proposal deliberately distributes this task among several specialized computational perspectives rather than demanding that one matching operation solve every aspect of it.

The final project title uses **Matching**, not Math. The year 2027 identifies the research program, not a claim about future market performance.

## 2. Part I — Original product requirements

### I.1 Single target, single market curve

Given a Target Market Curve Pattern and a Market Curve, search the curve for all occurrences of the target under a defined matching criterion. Return their locations and relevant measurements. The initial ambition is exhaustive occurrence discovery, not merely the nearest neighbor or the highest-scoring window.

The intended product should support:

- locating candidate occurrences and their triggering points;
- measuring structural similarity and relevant differences;
- recording the subsequent market impacts of each occurrence;
- evaluating pattern effectiveness and recognition accuracy;
- retaining historical computation results for later use.

The word *all* is a product requirement. Its computational meaning must ultimately be restricted to an explicitly enumerated search universe and a frozen matching contract. Approximate search must not silently claim exhaustive coverage.

### I.2 Multiple targets and multiple curves

Extend the same capability to a collection of Target Market Curve Patterns and a collection of Market Curves. The system should organize the resulting comparisons rather than treat them as unrelated one-off computations.

A natural conceptual result is a relation between target patterns and candidate occurrences, supporting both pattern-centric and curve-centric exploration. The original proposal did not require a particular database schema or index implementation.

### I.3 Per-event interference

Investigate whether particular market events interfere with pattern occurrence, shape, or subsequent impact. Preserve the ability to distinguish otherwise similar patterns under different event conditions. This is an opening for conditional pattern organization and eventually for learning different methods under different conditions.

The original proposal asks for a computational capability to study interference. It does not establish a causal effect of any event, nor a profitable trading rule.

### I.4 Intended product boundary

The initial product is a historical pattern-search and evaluation system. Data vendors, asset universe, sampling frequency, transaction model, deployment environment, and live trading integration were not fixed in the initial proposal. These remain engineering decisions subject to later qualification.

## 3. Part II — Original three-stage core algorithm

The central intuition was expressed through a musical analogy: first match the basic pitch sequence, then the key timbre characteristics, and finally the finer sound quality. The analogy motivates progressive discrimination; it is not a mathematical equivalence between music and market curves.

### II.11 Event Sequence Search for First-Phase Localization

Represent a curve using a sequence of important structural events. The initial vocabulary consists of Peak, Valley, Cliff, and Filler (P/V/C/F). The discussion used VIP for important curve points or events; the informal original expansion was “vary important points.” The acronym is retained as a project term rather than a standardized financial term.

The event representation makes it possible to reuse word-based search techniques for market curve localization. A target event sequence can be searched over a much longer market event sequence, with candidate locations passed to the next computational stage.

The initial objective is rapid localization. This stage need not decide all geometric details or market implications. Event extraction and the interpretation of Filler require explicit settings; the original proposal did not settle all of these details.

### II.12 Triggering-Point-Based Half-Magnitude Frame Match for Secondary-Phase Filtering

Once a candidate has been localized, use its triggering point as a reference for the relative geometry of the curve. Compare the target and candidate using a compact frame descriptor derived from the triggering-point value and the average Y value of selected VIP members.

For an anchor value `y_a` and a selected frame of `n > 0` members, a formalization of the original intuition is:

```text
H = y_a - (sum(y_i) / n)
Delta_H = abs(H_target - H_candidate)
```

The proposed filter rejects or deprioritizes candidates with sufficiently different Half-Magnitude values, reducing the number of expensive fine comparisons. Other low-cost VIP-based rejection methods may be explored alongside this descriptor.

The original idea is a low-cost geometric discriminator, not a complete shape representation. The precise frame membership, anchor inclusion, normalization, threshold, and rejection semantics require subsequent qualification.

### II.13 Pairwise-Comparison-Based Similarity Scoring Tree for Final-Phase Fine Matching

Perform more detailed comparisons between the target and each surviving occurrence. The original proposal treats this as a familiar SI generic-container-to-generic-container comparison problem: compare corresponding structural members, organize their local comparison results, and aggregate them through a Similarity Scoring Tree.

The fine stage should be able to distinguish candidates that appear similar at the event-language and frame-descriptor levels but differ in detailed geometry or temporal structure. A tree also provides an opportunity to expose which component contributed to a difference, rather than returning only a scalar score.

The original proposal did not prescribe a unique correspondence algorithm, score calibration, tree topology, or learned weighting scheme. These are method-learning resources rather than fixed assumptions.

### II.14 Original responsibility allocation

| Stage | Primary responsibility | Output to next stage |
|---|---|---|
| 1 | Symbolic localization | Candidate occurrence and triggering-point hypothesis |
| 2 | Low-cost geometric discrimination | Retained candidates and frame evidence |
| 3 | Detailed structural comparison | Similarity, correspondence and local differences |
| Downstream evaluation | Impact and effectiveness | Outcome evidence and validation records |

The distinctive design intention is that the upstream stage does not have to perform all downstream computation, and the downstream stage should not unnecessarily repeat qualified upstream work. This is a proposed organizational advantage, not yet a measured speedup.

## 4. Part III — Original extension proposals

### III.1 Multiple patterns and multiple market curves

Organize the three-stage matching algorithm as a reusable computational unit. Multiple such units may themselves be organized through higher-level scoring or organizational structures. This opens a recursive view: a scoring tree of comparison results, or a tree of specialized computational units.

Later engineering should distinguish the underlying many-to-many comparison relation from the trees used to present or compute over it. An occurrence may belong to several pattern perspectives without requiring duplicate evidence records.

### III.2 Per-event interference in the fine comparison structure

Introduce event-related comparison or qualification into the final-stage scoring organization. The original intuition is that two geometrically similar occurrences may differ in relevant market conditions, and that these differences should be available for further study.

The proposed placement in the fine stage is an initial engineering choice, not a requirement to combine morphology and market context into one scalar. Subsequent work separates structural recognition, contextual qualification, and outcome validation.

### III.3 Performance improvement through Mountain-Echo Search

Use historical computations to construct Differential Trees for both Target Market Curve Patterns and Market Curve Pattern Occurrences. Apply Mountain-Echo Search (Calling, Echoing, and Grouping) to progressively localize relevant regions and avoid unnecessary individual comparisons where justified.

The initial proposal identifies two reusable organizational resources:

1. A target-side organization of known patterns and their structural differences.
2. An occurrence-side organization of historical candidate windows and their computed evidence.

The proposal leaves open the grouping algorithm, group summaries, message contracts, exclusion certificates, and incremental maintenance strategy. A tree alone does not establish a search algorithm or a performance guarantee.

## 5. Research logic preserved from the initial proposal

The original proposal can be expressed as a chain of computational questions:

```text
Where might the pattern occur?
    -> Event sequence localization
Which candidates merit detailed computation?
    -> Triggering-anchor frame comparison
How closely do the structures correspond?
    -> Pairwise scoring tree
What happened after the occurrence?
    -> Market impact measurement
Under what conditions is the method useful?
    -> Independent effectiveness validation
How can accumulated computations improve future search?
    -> Differential organization and method learning
```

This chain is useful because the questions require different information and may favor different computational methods. The initial proposal thus provides a concrete setting in which to study the allocation of computational responsibilities, not merely a new distance function.

## 6. Later engineering refinements — not part of the original PRD

The following refinements arose through subsequent discussion and should not be retrospectively attributed to the initial proposal.

| Initial opening | Subsequent refinement |
|---|---|
| Event sequence search | High-recall localization, explicit coverage and deterministic merge contracts |
| Filler vocabulary | Control-plane-driven dynamic qualification, protected anchors and skip budgets |
| Triggering-point framing | Adjacent versus anchor delta reference decoupling and progressive reference formation |
| Half-Magnitude rejection | Certified versus heuristic exclusion, uncertainty intervals and complementary split-frame bounds |
| Pairwise scoring | Explicit correspondence, score intervals, missing evidence and residual routing |
| Multiple curves and patterns | Sparse comparison relation, multiple views and recursive FIUs |
| Event interference | Separate morphology and context, conditional branching with independent validation |
| Historical differential trees | Group enclosure certificates, pair-coverage ledger and dependency-aware reuse |
| Effectiveness and accuracy | Point-in-time evidence, chronological splits, transaction costs and independent market tests |

### 6.1 A small retrospective mathematical illustration

For a manually designated six-member frame `[100, 110, 103, 112, 106, 115]` with terminal anchor 115 and anchor included in the mean, `H = 22/3`. A translated frame has the same H. The distinct frame `[100, 112, 101, 112, 106, 115]` also has the same H, yet its aligned anchor-relative mean absolute error is `2/3`.

This example, developed after the initial proposal, illustrates why the second stage cannot replace the third. It is synthetic evidence, not a market observation. The frame is manually designated and is not the output of automatic VIP extraction.

For compatible fixed alignment and equal weights, the triangle inequality yields `abs(H_T - H_C) <= MAE`. Whether that lower bound certifies exclusion depends on the final score contract. A descriptor threshold alone is not generally a safe rejection certificate.

### 6.2 Open research questions inherited from the proposal

- Can event encoding preserve sufficient recall while reducing search cost?
- Under which matching contracts can Half-Magnitude and other descriptors safely exclude candidates?
- Which structural correspondence methods and scoring organizations provide independently useful recognition quality?
- Can dual-tree search reduce total cost after accounting for indexing, maintenance and unresolved regions?
- Do conditional market methods demonstrate independent economic value after costs and temporal controls?

These questions remain open until appropriate experiments are executed.

## 7. Traceability and continuation

| Research asset | Role |
|---|---|
| [MCPMA-001](../papers/MCPMA-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.md) | Mature architecture overview |
| [MCPMA-002](../papers/MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md) | Product objects and research objectives |
| [MCPMA-005](../papers/MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md) | Phase 1 |
| [MCPMA-008](../papers/MCPMA-008-Half-Magnitude-and-Low-Cost-Geometric-Filtering.md) | Phase 2 |
| [MCPMA-009](../papers/MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md) | Phase 3 |
| [MCPMA-014](../papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md) | Event interference |
| [MCPMA-016](../papers/MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md) | Mountain-Echo extension |
| [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md) | Synthetic integrated experiment |
| [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) | Evidence classification |
| [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) | Experimental qualification |
| [Research High-Water Marks](../research/RESEARCH-HIGH-WATER-MARKS.md) | Mature research understanding |

The next discussion archive, DISC-002, is intended to preserve the algorithm review, extensions, and critical synthesis. DISC-003 and DISC-004 will focus on missing VIP and reference decoupling respectively; DISC-005 will preserve the collaborative-learning discussion. These are planned continuation documents at the time of this archive's preparation.

## 8. Archival conclusion

The initial PRD supplies a practical research entry point: search, filter, compare, evaluate, and reuse. Its enduring value lies in the deliberate separation of computational responsibilities and the possibility of learning their organization over time. Preserve the initial proposal as a historical research resource; use the later specifications for implementation, and the research protocols for qualification. Do not confuse the clarity of an initial design with demonstrated computational or market advantage.
