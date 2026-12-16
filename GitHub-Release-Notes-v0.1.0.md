# MCPMA-2027 v0.1.0 — Initial Research Release

**Market Curve Pattern Matching Algorithm 2027**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*

> Release candidate text. Publish after repository integration, figure correction, metadata confirmation, and release qualification. This is a research-design release, not a validated trading system or production software release.

## 1. Research overview

MCPMA-2027 proposes a modular architecture for locating occurrences of specified patterns in market curves, qualifying their structural similarity, and independently investigating their subsequent market impacts and effectiveness. The project uses market curve matching as a concrete engineering laboratory for Structural Intelligence (SI), with particular emphasis on the allocation, cooperation, and evolution of computational responsibilities.

Rather than requiring one expensive matching operation to solve every problem, the architecture separates symbolic localization, geometric filtering, and structural qualification. Each phase has its own computational contract, reference system, evidence requirements, and Control Plane. Historical computations and residuals are intended to become reusable resources for subsequent generations of pattern and method learning.

Start with [README](README.md), [START-HERE](START-HERE.md), and the [complete asset index](CONTENTS.md).

## 2. Three-phase core algorithm

| Phase | Computational responsibility | Principal mechanisms | Output |
|---|---|---|---|
| 1 | Candidate localization | VIP Event Language, adjacent deltas, sequence search, Merge Engine, dynamic filler qualification | Candidate windows and anchor hypotheses |
| 2 | Low-cost geometric filtering | Qualified triggering anchor, anchor-relative deltas, VIP frames, Half-Magnitude, complementary bounds | Retained, safely excluded, or unresolved candidates |
| 3 | Structural fine matching | Correspondence, pairwise comparison, similarity scoring trees, residual analysis | Qualified or rejected occurrences, or unresolved evidence |

Market impact measurement and effectiveness validation are downstream responsibilities, not substitutes for structural matching. A candidate surviving Phase 2 is not yet a qualified occurrence.

```mermaid
flowchart TD
    A[Target patterns and market curves] --> B[Phase 1: Event sequence localization]
    B --> C[Anchor qualification and reference formation]
    C --> D[Phase 2: Geometric filtering]
    D -->|Retain or supplement evidence| E[Phase 3: Structural fine matching]
    D -->|Certified exclusion| X[Exclusion ledger]
    E --> F[Independent market evaluation]
    E --> G[Residual and historical evidence]
    F --> G
    G --> H[Method proposal, execution and verification]
    H -->|Qualified versioned methods| B
```

## 3. Six proposed research contributions

1. **Multi-Perspective Computational Responsibility Sharing.** Assign specialized responsibilities to cooperating phases rather than duplicating expensive computations at every stage. Learn the allocation and ordering of those responsibilities as a separate engineering problem.
2. **VIP Event Language and Dynamic Filler Qualification.** Represent Peak, Valley, Cliff and Filler events using symbolic words linked to richer CCC evidence. Preserve original event identities when a Control Plane qualifies a weak event as a contextual filler. A stable Merge Engine can accommodate evolving qualification policies without treating downgraded events as deleted observations.
3. **Reference-Decoupled Computational Responsibility and Progressive Reference Formation.** Use adjacent deltas for local sequence representation and qualified anchor-relative deltas for geometric comparison. The references are mathematically convertible; their separation is motivated by computational responsibility and reference availability, not mathematical incompatibility.
4. **Anchor-Based Framing and Half-Magnitude Filtering.** Investigate a simple signed geometric descriptor and complementary low-cost filters. Explicitly distinguish heuristic rejection from certified exclusion under compatible scoring contracts.
5. **Structural Similarity Scoring Trees.** Separate correspondence, local comparison, aggregation, and qualification. Preserve node-level evidence, confidence, residuals, and method versions. Extend the fixed-alignment baseline toward bounded near-alignment and, eventually, general unaligned structures.
6. **Dual Differential Trees and Mountain-Echo Search.** Organize target patterns and occurrence candidates independently, investigate group-level bounds and distributed refinement, and reuse compatible historical computations. Extend this organization toward multiple patterns, multiple curves, conditional event interference, and growing method intelligence.

These are proposed research contributions and integration choices. Their novelty relative to existing literature, empirical advantages, and scalability remain subjects of investigation.

## 4. Mathematical illustration: why multiple phases matter

For an explicitly defined equal-weight frame F with n members and anchor value y_a:

$$H=y_a-\frac{1}{n}\sum_{i\in F}y_i.$$

The following manually designated six-member frames include their terminal anchor. They are mathematical fixtures, not automatically extracted VIP sequences.

| Frame | Values | H |
|---|---|---:|
| Target | 100, 110, 103, 112, 106, 115 | 22/3 |
| Translation | 120, 130, 123, 132, 126, 135 | 22/3 |
| Collision | 100, 112, 101, 112, 106, 115 | 22/3 |
| Scaling | 200, 220, 206, 224, 212, 230 | 44/3 |

Half-Magnitude is translation invariant, but not generally scale invariant. Equal H does not establish structural equivalence.

For the collision fixture, the aligned anchor-relative mean absolute error is 2/3. Under the canonical illustrative scoring contract, event and temporal scores are both 1, geometric score is 2/3, and weights are 0.2, 0.6 and 0.2 respectively. The resulting root score is 0.80, below the qualification threshold of 0.85. The candidate survives the H-distance filter but fails fine matching.

For compatible fixed aligned frames with equal weights, the absolute H difference is bounded by the mean absolute error of anchor-relative coordinates. This enables a conditional score upper bound, not a universal exclusion theorem for arbitrary matching methods.

See [Half-Magnitude filtering specification](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md) and [collision lab](examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

## 5. Computational economics and scaling

A simplified cascade cost model is:

$$C=Nc_1+Nr_1c_2+Nr_1r_2c_3.$$

Here r_1 is the fraction retained by Phase 1, and r_2 is the conditional fraction retained by Phase 2. With one million initial candidates, 50,000 localized candidates, 10,000 fine-match candidates, and hypothetical unit costs of 1, 8 and 100, the cascade costs 2.4 million units versus 100 million units for direct fine matching.

This is an arithmetic illustration, **not a measured speedup**. Index construction, maintenance, evidence recovery, memory, output materialization, and coverage must be included in empirical comparisons. Worst-case pairwise computation may remain necessary.

The proposed dual-tree extension uses compatible group-level CCC summaries and Mountain-Echo responses: EXCLUDE, REFINE, LEAF_READY, and UNRESOLVED. Exclusion requires a valid certificate covering the entire region; unknown evidence must not silently disappear. Historical reuse requires compatible dependencies and explicit EXACT, CONDITIONAL, GUIDANCE, or INVALID qualification.

## 6. Market research and growing intelligence

The project distinguishes structural recognition, market impact, predictive effectiveness, and economic profitability. These are different research questions with different denominators, baselines, and validation requirements.

Market evaluation must preserve observation, confirmation, decision and execution times; avoid look-ahead leakage; use chronological development and independent evaluation partitions; account for transaction costs and multiple testing; and report coverage, uncertainty, and abstentions. Conditional event branching must distinguish morphological, contextual, outcome, and method interference. Association is not causation.

Five proposed learning objects extend the architecture beyond fixed-pattern search: patterns, recognition methods, filtering methods, qualification methods, and organizational methods. Residuals and counterexamples motivate new proposals, while independent verification governs promotion into active methods.

Missing VIP evidence is treated as a diagnostic problem. Observation missing, recognition missing, perspective missing, and structural missing require different responses. Unknown causes remain unresolved or generate competing hypotheses; absence of evidence is not evidence of absence.

## 7. Research package

The planned release inventory contains 118 assets, including the locally supplied LICENSE:

| Layer | Count | Responsibility |
|---|---:|---|
| Core papers | 20 | Theory and algorithm architecture |
| Specifications | 14 | Computational contracts and interfaces |
| Examples | 16 | Canonical mathematical and synthetic labs |
| Extensions | 10 | Generalization and research openings |
| Registries | 6 | Machine-readable research assets |
| Research | 8 | Claims, hypotheses, baselines, benchmarks, residuals and roadmap |
| Discussions | 5 | Reconstructed research discussions and intellectual lineage |
| Figures | 22 | Research visualization |
| Root and release assets, including implementation and relay entry points | 17 | Navigation, metadata and publication |
| **Total** | **118** | Planned integrated inventory |

The [figure index](FIGURE-INDEX.md) documents illustration responsibilities and pre-release review items. The [glossary](GLOSSARY.md) establishes project-specific semantic definitions. The [changelog](CHANGELOG.md) records the initial research baseline and pending corrections.

## 8. Proposed engineering and validation roadmap

| Stage | Target |
|---|---|
| MVP-0 | Data contracts and canonical mathematical fixtures |
| MVP-1 | Event sequence localization and recall |
| MVP-2 | Geometric filtering and certified exclusion |
| MVP-3 | Correspondence and structural fine matching |
| MVP-4 | Multi-pattern organization and independent market validation |
| MVP-5 | Dual trees, incremental search and method learning |

Validation separates mathematical/synthetic correctness, computational performance, empirical market effectiveness, and exploratory method-learning or collaboration studies. Compare against exhaustive matching and appropriate established alternatives, including DTW, SAX and Matrix Profile methods, using compatible tasks and contracts. Report negative results and unresolved coverage as well as successes.

See [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md), [claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [benchmark design](research/BENCHMARK-DESIGN-AND-METRICS.md), and [implementation entry point](implementation/README.md).

## 9. Open research relay

Researchers can contribute a bounded experiment without implementing the entire architecture.

| Proposed relay | Research responsibility |
|---|---|
| RP-001 | High-Performance Event Sequence Search Engine |
| RP-002 | Adaptive VIP Extraction and Dynamic Filler Learning |
| RP-003 | Alternative Framing and Geometric Filtering Methods |
| RP-004 | Structural Scoring Tree and Correspondence Intelligence |
| RP-005 | Dual Differential Trees and Mountain-Echo Scaling |
| RP-006 | Empirical Market Validation and Growing Pattern Discovery |

A useful contribution includes a question, baseline, versioned contract, reproducible experiment, evidence, counterexamples, and remaining residuals. Method proposal, execution and verification should remain distinguishable. Preserve conditional inheritance rather than transferring unsupported assumptions.

Two longer-term research openings are **PL-GMI — Principle Learning and Growing Market Intelligence**, including prospective study of Ray Dalio's public investment research, and **HACI-CL — Growing Human-AI Collaborative Intelligence and Collective Learning**. Both are proposed independent research directions, not completed components of this release.

See [future directions](FUTURE-DIRECTIONS.md), [relay invitation](RELAY-INVITATION.md), [relay entry point](relay/README.md), and [authors' reflection](AUTHORS-REFLECTION.md).

## 10. Evidence status and citation

This initial research package documents mathematical identities, conditional bounds, authored synthetic fixtures, proposed algorithms, specifications, and testable hypotheses. It does not establish production readiness, measured performance superiority, predictive market advantage, trading profitability, or validated general intelligence scaling. No investment recommendation is made.

Suggested citation (provisional metadata):

> Tan, Sizhe. *Market Curve Pattern Matching Algorithm 2027*. Version 0.1.0. Research-design repository.

Use [CITATION.cff](CITATION.cff) for machine-readable citation information. Confirm author metadata, license, release date and DOI before publication. No DOI is asserted here. Consult the repository LICENSE for applicable terms once supplied.

---

**Research invitation:** Preserve the evidence, expose the residual, qualify the inheritance, and leave a clear opening for the next relay.

Structural Intelligence can grow not only by improving individual computational units, but also by improving the allocation, organization, cooperation and evolution of their computational responsibilities.
