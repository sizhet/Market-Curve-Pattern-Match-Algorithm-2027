# Baselines and Related Work

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
**Release:** v0.1.0 | **Status:** Research design; comparative experiments pending  
**Literature review date:** 2026-12-15

## 1. Purpose and evidence boundary

MCPMA-2027 proposes a cascade of symbolic localization, triggering-anchor geometric filtering, and structural fine matching, followed by independent market evaluation. This document identifies existing methods to inherit, competitive baselines to implement, and differences that deserve controlled experiments. It is a selected literature review, not an exhaustive systematic review or a priority determination. No speed, accuracy, investment performance, or novelty advantage has yet been established by this document.

Read with [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and the [Metric Registry](../registry/METRIC-REGISTRY.json). External references below were checked against accessible publication records, abstracts or author-hosted material; not every full paper was reviewed.

## 2. External algorithmic foundations

### 2.1 Sequence alignment and symbolic search

Dynamic time warping (DTW) provides a mature approach to time-axis alignment under a specified local cost and admissible path constraints [R1]. It is a strong candidate for near-aligned matching. MCPMA's L1 fixed correspondence is simpler but less expressive; L2 bounded alignment may inherit DTW or edit-distance machinery. Neither DTW nor fixed alignment is universally preferable. Report path constraints, normalization, local costs, endpoint policy and treatment of missing observations.

Aho–Corasick [R2] provides multi-keyword exact search using an automaton. Once a compatible effective event stream is materialized, this is a natural Phase 1 engine candidate. A target-dependent filler policy may require separate streams or a richer automaton; a single shared scan is not automatically valid. Include automaton construction, stream preparation and output enumeration costs.

SAX [R3] converts numeric series into symbolic representations, enabling discrete sequence processing. Its piecewise aggregate representation and quantization differ from MCPMA's typed Peak/Valley/Cliff/Filler vocabulary. Both exploit symbolic compression. Compare representation cost, event timing, sensitivity to noise and recall against independent labels. SAX distance guarantees apply only under their own representation and distance contracts, not automatically to a VIP scoring tree.

### 2.2 Lower bounds and exact subsequence search

Keogh and Ratanamahatana [R4] establish an exact DTW indexing approach using lower bounds. The UCR Suite [R5] is an essential optimized subsequence-search comparator, not merely a naive DTW implementation. These works establish that staged pruning and exact verification are existing techniques. MCPMA should investigate its particular signed anchor descriptor, compatible block bounds, and responsibility allocation, rather than claim invention of filtering cascades.

For a fixed equal-weight correspondence, define residuals r_i = D_C,i - D_T,i, where D is anchor-relative price. The signed Half-Magnitude difference is the absolute mean residual. For a partition B of the same members,

$$
|H_T-H_C| \leq \sum_{b\in B}\frac{|b|}{n}|\overline r_b| \leq \frac1n\sum_i|r_i|.
$$

These inequalities follow from the triangle inequality. They are not a general lower bound on DTW, SAX distance, or z-normalized Euclidean distance. Under the canonical score contract, geometry score is max(0, 1 - MAE/s), and other normalized components are at most one. A valid MAE lower bound L yields root upper bound U = 1 - w_G + w_G max(0, 1 - L/s). Reject only when the applicable certificate and mandatory gates hold; equality at the acceptance threshold is retained. The original H filter uses both h > tau and U < theta. A complementary split-frame filter requires its own qualified contract.

### 2.3 Matrix Profile and discovery

Matrix Profile I [R6] studies scalable subsequence similarity joins and supports motif and discord discovery. It is a strong comparator for repeated-pattern discovery and all-pairs workloads. A nearest-neighbor profile alone does not enumerate every occurrence below a threshold; use an appropriate range-join implementation or explicitly label the retrieval task as top-k. Standard fixed-length normalized-distance experiments should be separated from variable-duration event-based structural tasks. Do not treat the two objectives as identical.

MCPMA proposes independent pattern and occurrence trees, with typed evidence, group summaries, and residual-driven organization. Hierarchical indexing, branch-and-bound, caching and incremental computation are established general ideas. The proposed Mountain-Echo protocol must demonstrate benefits beyond a conventional interval tree or flat cached scan. Worst-case Cartesian evaluation remains possible.

## 3. Market research and method learning

Lo, Mamaysky and Wang [R7] provide a particularly relevant precedent for algorithmic chart-pattern recognition and statistical analysis of conditional returns. Their nonparametric approach is a candidate market-pattern baseline. Their historical findings do not establish the effectiveness of MCPMA or of any current trading rule.

Bailey et al. [R8] address the risk of selecting strategies that perform well in backtests but generalize poorly. Record all tested patterns, parameter variants, branch proposals and selection decisions. Freeze development, validation and final chronological test partitions; account for overlapping outcomes, dependence, costs and multiple comparisons. Their proposed overfitting diagnostic is complementary to chronological replay, not a replacement for it.

Ray Dalio's *Principles for Navigating Big Debt Crises* [R9] describes historical case analysis and replay-like learning from past economic episodes. This motivates a future Principle Learning and Growing Market Intelligence (PL-GMI) research direction. The analogy concerns method discovery from historical cases, not evidence that Bridgewater uses MCPMA or SI internally. Systematic investment research already employs computation; a manual-versus-AI dichotomy would be misleading.

| Research layer | MCPMA scope | Future PL-GMI scope |
|---|---|---|
| Curve morphology | Core | Input evidence |
| Event structure | Core and contextual interface | Extended event analysis |
| Economic context | Conditional evaluation | Multi-source economic evidence |
| Mechanisms | Not established by matching | Competing explanatory hypotheses |
| Principles and methods | Initial learning interface | Discovery, qualification and inheritance |

The long-term question is how to computationally organize not only investment rules and their execution, but also the process by which those rules are proposed, tested, revised and inherited. No causal conclusion follows merely from shape similarity or conditional return differences.

## 4. Proposed baseline registry

All IDs below are local research-design identifiers, not registered implementations. P0 is the minimum comparison set; P1 extends it; P2 is exploratory. External methods must be implemented or integrated with pinned versions, license checks and reproducible configuration.

| ID | Baseline | Priority | Contract and purpose |
|---|---|---|---|
| BL-001 | Exhaustive structural oracle | P0 | Enumerate the same declared candidate universe; evaluate the final MCPMA contract without optional pruning. |
| BL-002 | Raw/anchor-aligned L1 and L2 distance | P0 | Fixed equal-length windows, explicit normalization; simple numeric competitor. |
| BL-003 | Exhaustive constrained DTW | P0 | Fixed local cost and path constraints; compare alignment quality and runtime. |
| BL-004 | UCR Suite / optimized exact DTW or ED | P0 | Competitive implementation for supported fixed-length tasks. |
| BL-005 | SAX retrieval | P0 | Freeze PAA length, alphabet, breakpoints, normalization and retrieval rule. |
| BL-006 | Exact event scan / Aho–Corasick | P0 | Same event stream, vocabulary and exact matching semantics. |
| BL-007 | Matrix Profile / range join | P0 | Fixed-length motif or join tasks; separate nearest-neighbor and all-occurrence outputs. |
| BL-008 | Static filler and bounded edit alignment | P1 | Same evidence; compare fixed policy, dynamic qualification and general alignment. |
| BL-009 | Flat descriptor filter and conventional interval tree | P0 | Same H summaries, bounds and pair universe as Mountain-Echo. |
| BL-010 | Full recomputation and version-keyed cache | P0 | Same revision sequence; distinguish reuse from organization overhead. |
| BL-011 | Kernel-smoothed chart recognition | P1 | Inspired by R7; label adaptations, avoid claiming exact reproduction without verification. |
| BL-012 | Market reference policies | P0 | No trade, exposure-matched unconditional policy, matched controls and simple predeclared signal. |
| BL-013 | Fixed method selection | P1 | Compare fixed settings with learned selection under equal search and validation budgets. |
| BL-014 | Independent research / human-only / AI-assisted | P2 | Compare collaboration with equal resources, task difficulty and independent qualification. |

BL-001 is an implementation oracle for a declared structural predicate, not independent semantic ground truth. Independent human or synthetic labels are required for recognition precision and recall. Market outcomes must never serve as retrospective labels for morphological correctness.

## 5. Fair comparison protocol

### 5.1 Separate three benchmark families

**A — Mathematical and structural correctness.** Use canonical fixtures and independently generated perturbations: translation, scaling, temporal warping, noise, extra and missing VIPs, gaps, anchor ambiguity, descriptor collisions and threshold equality. Include negative examples. Verify certificates against exhaustive evaluation under the same predicate.

**B — Computational economics.** Vary series length, window length, pattern count, event density, selectivity, group heterogeneity, missingness and update frequency. Measure preprocessing, indexing, query, verification, memory, maintenance and output costs. Include cold and warm runs, repeated trials and hardware/software details. Report amortization break-even rather than excluding index construction. Compare exact results first; report approximate methods on a quality-cost frontier.

**C — Empirical market evaluation.** Use point-in-time universe membership, corporate-action treatment and timestamped event availability. Freeze matching and trading rules before final evaluation. Include costs, slippage, execution timing, abstention coverage, dependence-aware uncertainty and matched controls. A structural algorithm may succeed in A and B while failing C.

### 5.2 Contract equivalence checklist

Before comparing methods, freeze candidate universe, sampling, segment boundaries, missing-data rules, normalization, anchor policy, correspondence, acceptance threshold, overlap handling, output cardinality, evidence cutoff and resource budget. If a method cannot support the contract, mark it NOT_APPLICABLE and define a separate common task. Do not count unsupported cases as successful exclusions. Distinguish exact within-contract coverage, heuristic coverage, unresolved evidence and budget-limited execution.

For end-to-end search, count reference positives lost at each stage, including candidates never generated by Phase 1. A Phase 2 certificate cannot recover a missed Phase 1 occurrence. Report conditional and unconditional recall. A zero observed false-rejection count is not a proof of a general guarantee.

### 5.3 Ablation design

| Experiment | Change from full proposal | Main question |
|---|---|---|
| AB-01 | Exhaustive final predicate, no optional cascade | Does the cascade preserve the intended output? |
| AB-02 | Remove event localization | What work and recall effects are attributable to Event Language? |
| AB-03 | Disable dynamic filler | Does adaptive qualification improve recall without excessive expansion? |
| AB-04 | Remove H and split-frame filters separately | What is each descriptor's marginal benefit? |
| AB-05 | Replace tree score with flat score using identical features | Does organization itself improve diagnosis or qualification? |
| AB-06 | Replace dual trees with flat or conventional tree search | Is Mountain-Echo worth its overhead? |
| AB-07 | Disable historical reuse | What work is saved across revisions? |
| AB-08 | Freeze method and perspective selection | Does learning generalize under equal tuning budgets? |
| AB-09 | Remove contextual branching | Does conditional organization improve independent net outcomes? |

When a removed component changes the final predicate, report the experiment as a quality comparison, not an exact acceleration test. Use paired workloads and uncertainty intervals; preregister the primary metric and practical effect threshold. The numerical targets in TESTABLE-HYPOTHESES are proposed engineering gates, not measurements.

## 6. Internal Structural Intelligence lineage

The following is an internal conceptual lineage map based on the project design history, not an independently audited bibliography. Repository URLs are navigation pointers; verify release tags, DOI metadata and availability before publication. These assets are candidate inheritance resources, not independent evidence for MCPMA's performance.

| SI research | Proposed inheritance |
|---|---|
| [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence) | Market event localization, intervention and conditional branching |
| [MCN-MLP](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) | Curve normalization, P/V/C anchors, method proliferation |
| [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) | Language Scaling and event-mediated search |
| [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding) | Word encoding and rich CCC evidence |
| [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence) | Trajectory frames and channel-based structural organization |
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer) | Proposal, execution and independent validation |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) | Counterexample-driven residual localization |
| [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence) | Calling, Echoing, Grouping and progressive search |
| [FIU](https://github.com/sizhet/Flow-Intelligence-Units) | Recursive flow units and dependency-aware reuse |
| [NCII](https://github.com/sizhet) | Conditional inheritance and weak-evidence qualification; exact repository reference pending |
| EFI / GSTFI / SI-CARO | Open method evolution, structural scoring and stable interfaces; exact release references pending |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer) / [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) | Active transfer and growing rule/method organization |

Inheritance must preserve source version, applicability, qualification and counterexamples. A shared term does not imply an equivalent computational contract.

## 7. Candidate contributions and open novelty questions

| Candidate contribution | Established neighboring idea | Required evidence |
|---|---|---|
| VIP event language with dynamic filler | Symbolic representations, sequence filtering | Independent recall/cost comparison against SAX and static policies |
| Progressive Reference Formation | Differencing, anchoring, normalization | Demonstrate reduced dependency and computation without quality loss |
| Signed Half-Magnitude and split frames | Aggregate descriptors and lower bounds | Prove scoped bounds; compare selectivity and cost against stronger descriptors |
| Structural scoring tree | Weighted features and hierarchical aggregation | Ablate hierarchy and validate residual usefulness |
| Dual trees and Mountain-Echo | Hierarchical joins and branch-and-bound | Compare conventional trees, flat scans and maintenance costs |
| Growing method and perspective intelligence | Algorithm selection, adaptive pipelines, learning to optimize | Independent generalization and lifecycle-cost tests |

The defensible present contribution is a specified integration and research program with reproducible illustrative mathematics. Whether individual formulations or their integration are novel requires broader prior-art review, including perceptually important points, turning-point segmentation, shapelets, elastic distances, subsequence indexing, adaptive algorithm selection and incremental joins. These are explicit literature-review residuals, not claims that such work is absent.

## 8. Canonical comparison sanity check

The following executable illustration checks a descriptor collision, not benchmark performance. It uses the same fixed six-member, anchor-included contract as PC-001.

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
def H(y): return F(y[-1]) - F(sum(y),len(y))
r = [(b-B[-1])-(t-T[-1]) for t,b in zip(T,B)]
mae = F(sum(map(abs,r)),len(r))
blocks = [[0,1],[2,3,4,5]]
lower = sum(F(abs(sum(r[i] for i in block)),len(r)) for block in blocks)
assert H(T) == H(B) == F(22,3)
assert abs(H(T)-H(B)) <= lower <= mae == F(2,3)
U = 1-F(3,5)+F(3,5)*max(0,1-lower/2)
assert U == F(4,5) < F(17,20)
print('Canonical comparison assertions passed')
```

The whole-frame H descriptor cannot distinguish these curves. The specified split-frame bound can certify exclusion under this score contract. A different correspondence, normalization or weight revision requires requalification. No timing or market advantage is inferred.

## 9. Selected external references

- **R1.** Sakoe, H., & Chiba, S. (1978). Dynamic programming algorithm optimization for spoken word recognition. *IEEE Transactions on Acoustics, Speech, and Signal Processing*, 26(1), 43–49. https://doi.org/10.1109/TASSP.1978.1163055
- **R2.** Aho, A. V., & Corasick, M. J. (1975). Efficient string matching: An aid to bibliographic search. *Communications of the ACM*, 18(6), 333–340. https://doi.org/10.1145/360825.360855
- **R3.** Lin, J., Keogh, E., Lonardi, S., & Chiu, B. (2003). A symbolic representation of time series, with implications for streaming algorithms. *DMKD 2003*. Author-hosted paper: https://www.cs.ucr.edu/~eamonn/SAX.pdf
- **R4.** Keogh, E., & Ratanamahatana, C. A. (2005). Exact indexing of dynamic time warping. *Knowledge and Information Systems*, 7(3), 358–386. https://doi.org/10.1007/s10115-004-0154-9
- **R5.** Rakthanmanon, T., et al. (2012). UCR Suite for time series subsequence search (SIGKDD research and associated software). Author-maintained resource: https://www.cs.ucr.edu/~eamonn/UCRsuite.html
- **R6.** Yeh, C.-C. M., et al. (2016). Matrix Profile I: All pairs similarity joins for time series: A unifying view that includes motifs, discords and shapelets. *IEEE ICDM*. https://doi.org/10.1109/ICDM.2016.0179
- **R7.** Lo, A. W., Mamaysky, H., & Wang, J. (2000). Foundations of technical analysis: Computational algorithms, statistical inference, and empirical implementation. *Journal of Finance*, 55(4), 1705–1765. https://doi.org/10.1111/0022-1082.00265 ; working paper https://doi.org/10.3386/w7613
- **R8.** Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015 revision). The probability of backtest overfitting. Accessible manuscript: https://escholarship.org/uc/item/4w1110bb
- **R9.** Dalio, R. (2018). *Principles for Navigating Big Debt Crises*. Public book: https://www.bridgewater.com/big-debt-crises/principles-for-navigating-big-debt-crises-by-ray-dalio.pdf

## 10. Relay and release gates

Prioritize BL-001 through BL-007 and BL-009/010 for the engineering MVP; introduce market baselines before any effectiveness claim. Archive baseline configuration, implementation revision, workload digest, raw measurements, unresolved cases and negative results. Route failed guarantees to correctness repair; failed efficiency hypotheses to selectivity and cost localization; failed market hypotheses to independent market evaluation, not retrospective threshold tuning.

Before release, verify external bibliographic metadata (including conflicting SAX DOI records), exact internal DOI/version links, baseline licenses and the correspondence between proposed benchmark IDs and the forthcoming benchmark protocol. Keep proposed methods distinct from measured results.

**Guiding principle:** Inherit mature methods where their contracts fit; compare alternatives fairly; learn the allocation of computational responsibilities only from qualified evidence.
