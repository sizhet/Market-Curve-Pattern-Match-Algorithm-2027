# Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)

### Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence

![Version](https://img.shields.io/badge/version-v0.1.0-blue) ![Research status](https://img.shields.io/badge/status-research%20proposal-lightgrey)

**Structural Intelligence (SI) Research Series · Initial research release · December 2026**

MCPMA-2027 proposes an engineering architecture for finding occurrences of target market curve patterns across historical and streaming market curves, qualifying their structural similarity, measuring subsequent market outcomes, and progressively learning better patterns and computational methods.

The central idea is **multi-phase, multi-perspective computational responsibility sharing**: use a generic event language for localization, a progressively qualified reference for inexpensive geometric filtering, and a structural scoring tree for fine matching. Preserve common evidence while allowing each computational responsibility to use its own appropriate representation, reference and method.

**Research status:** This repository contains mathematical derivations, proposed algorithms, specifications, synthetic examples, machine-readable registries and a validation roadmap. It does not establish a completed production implementation, measured computational superiority, predictive market advantage or trading profitability. The year 2027 identifies the research program, not a claim of future market performance.

## 1. Start here

| Reader | Recommended route |
|---|---|
| Market researcher | [Overview](papers/MCPMA-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.md) → [Walkthrough](examples/EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md) → [Market impact lab](examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md) → [Market validation protocol](research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md) |
| Algorithm engineer | [Reference decoupling](papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md) → [Pipeline specification](specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md) → [End-to-end lab](examples/EX-009-End-to-End-Three-Phase-Search-Lab.md) → [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| SI researcher | [Engineering synthesis](papers/MCPMA-020-Structural-Intelligence-Engineering-Synthesis-and-Research-Outlook.md) → [High-water marks](research/RESEARCH-HIGH-WATER-MARKS.md) → [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md) |
| Research collaborator | [Discussion synthesis](discussions/DISC-002-Algorithm-Review-Extensions-and-Critical-Synthesis.md) → [Collective learning](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md) → [Relay invitation](RELAY-INVITATION.md) |

Additional navigation: [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [FIGURE-INDEX](FIGURE-INDEX.md).

## 2. Research problem and scope

Given a target pattern and a collection of market curves, identify all occurrences satisfying a declared matching contract, including overlapping occurrences where permitted. Return their locations, anchor hypotheses, qualified anchors, structural correspondence, scores, residuals and evidence quality. Investigate their subsequent market outcomes under a separate point-in-time evaluation contract.

The research extends from one pattern and one curve to multiple patterns, multiple curves, event-conditioned branches and historical computation reuse. Exhaustiveness is relative to the declared universe, extraction policy, candidate enumeration and certified exclusions. Heuristic pruning or incomplete evidence must be disclosed in the coverage ledger.

Three questions must remain separate:

1. **Recognition:** Does the candidate structurally resemble the target?
2. **Impact:** What happened after the occurrence?
3. **Effectiveness:** Does a declared relationship or decision method generalize under independent evaluation, after relevant costs and constraints?

Structural match is not predictive effectiveness, and predictive effectiveness is not necessarily trading profitability.

## 3. Core architecture

```mermaid
flowchart TD
    A[Market curves and target patterns] --> B[Prepare observations and VIP Event CCC]
    B --> C[Phase 1: Event sequence localization]
    C --> D[Candidate interval and anchor hypothesis]
    D --> E[Phase 2: Anchor qualification and geometric filtering]
    E -->|Retain or unresolved| F[Phase 3: Correspondence and structural scoring]
    E -->|Certified exclusion| X[Coverage ledger]
    F --> G[Qualified occurrences and residuals]
    G --> H[Separate market impact and effectiveness evaluation]
    F -->|Evidence request| B
    G --> I[Historical assets and method proposals]
    H --> I
    I --> J[Independent qualification and versioned Control Plane]
    J --> B
```

| Responsibility | Representation | Principal output |
|---|---|---|
| Phase 1 — Localization | P/V/C/F event words, adjacent deltas | Candidate intervals and anchor hypotheses |
| Phase 2 — Geometric filtering | Qualified anchor, VIP frame, Half-Magnitude | PASS, REJECT or UNDETERMINED |
| Phase 3 — Fine matching | Correspondence and pairwise scoring tree | Structural qualification, confidence and residuals |
| Downstream evaluation | Point-in-time market evidence | Impact measures and effectiveness evidence |

PASS at Phase 2 means retain for further matching, not final acceptance. UNDETERMINED requires evidence supplementation or an explicitly unresolved result. Execution failure is distinct from qualified rejection.

## 4. Event language and dynamic qualification

The compact vocabulary is **P** (Peak), **V** (Valley), **C** (Cliff), and **F** (Filler). Rich Event CCC records preserve time, price, prominence, direction, duration, confidence, extraction settings and provenance. Cliff events may be intervals; their ordering and overlap with point events require explicit policies. An anchor is a qualified role, not an additional token type.

Phase 1 uses generic sequence search and a stable Merge Engine. A Control Plane can dynamically qualify weak VIP events as fillers:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

This Boolean interface is appropriate only for resolved qualifications; unresolved evidence requires a richer decision contract. Protected anchors, skip budgets, hard boundaries and policy versions constrain the operation. Original events remain immutable. Effective adjacent deltas are recomputed between retained members. Phase 1 filler decisions do not automatically determine Phase 2 frame membership.

**Stable Merge Engine + Learnable Qualification Plugin + Evolving Control Plane.**

See [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), and [EX-005](examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

## 5. Reference decoupling and mathematical foundation

For ordered members with prices $y_i$, the adjacent delta is

$$d_i=y_i-y_{i-1}.$$

Once a candidate-specific anchor $a$ is qualified, define

$$D_i=y_i-y_a,\qquad X_i=t_i-t_a.$$

For $i<a$, $D_i=-\sum_{k=i+1}^{a}d_k$. The representations are mathematically convertible for compatible ordered evidence, but have different availability and computational responsibilities. Phase 1 can operate before the anchor is known; Phase 2 uses the reference established through localization and qualification. This is **Progressive Reference Formation**.

For an explicitly defined nonempty frame $F$ of $n$ equally weighted members, define the signed Half-Magnitude:

$$H=y_a-\frac{1}{n}\sum_{i\in F}y_i=-\frac{1}{n}\sum_{i\in F}D_i.$$

The anchor inclusion convention must be declared. Translation leaves H unchanged; under $y'=sy+b$, H becomes $sH$. Raw H is not scale invariant. Compare only compatible units, normalization, membership and reference contracts.

The target-candidate descriptor distance is $h=|H_T-H_C|$. H is a lossy descriptor. Under fixed one-to-one correspondence and compatible equal weights, $h\leq e$, where $e$ is the mean absolute anchor-delta residual. With a fixed geometric score $q_G=\max(0,1-e/s_Y)$, positive scale $s_Y$, normalized nonnegative root weights and other scores bounded by one, a root upper bound is

$$U_Q=1-w_G+w_G\max(0,1-h/s_Y).$$

The canonical two-gate exclusion contract requires both $h>\tau_H$ and $U_Q<\theta$. Equality is retained. Outside the assumptions, the bound must be requalified; a heuristic rejection is not a completeness certificate. Missing or uncertain evidence must not be silently treated as zero.

See [SPEC-004](specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [SPEC-007](specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md), and [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md).

## 6. Canonical counterexample: equal H, unequal structure

Use two manually designated six-member frames, with the final member as anchor, equal weights and anchor inclusion. These are synthetic fixtures, not automatically extracted VIP sets or real market observations.

| Frame | Prices | H |
|---|---|---:|
| Target T | 100, 110, 103, 112, 106, 115 | 22/3 |
| Candidate B | 100, 112, 101, 112, 106, 115 | 22/3 |

Both sums are 646. Their anchor-delta residuals (candidate minus target) are `[0, 2, -2, 0, 0, 0]`. Thus $h=0$ but $e=2/3$. With $s_Y=2$, event and temporal scores of one, and root weights 0.20, 0.60, 0.20, the geometric score is 2/3 and the root score is 0.80. At threshold 0.85, B fails fine matching despite passing the H filter.

This collision motivates complementary descriptors. For a fixed partition of corresponding members into blocks, the weighted sum of absolute block-mean residuals lies between h and e. Refinement can tighten the bound under the same contract. The partition `[0,1]`, `[2,3,4,5]` yields 2/3 in this example.

See [EX-007](examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md) and [EX-008](examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

## 7. Structural matching and missing VIP intelligence

Phase 3 establishes correspondence before computing local scores and aggregating them. The morphology tree separates event, geometric and temporal evidence; market context is a separate responsibility. Scores are not probabilities. Mandatory gates, missing-evidence intervals, residuals and confidence remain explicit.

| Level | Correspondence contract | Research scope |
|---|---|---|
| L1 — Aligned | Fixed one-to-one | Core MVP |
| L2 — Near-aligned | Bounded insertions, deletions or correspondence adjustments | Limited extension |
| L3 — General unaligned | Partial correspondence, competing hypotheses, weak evidence | Open research |

Alignment level is not determined by similarity score. A low-scoring pair may be fully aligned. Missing VIP diagnosis distinguishes observation missing, recognition missing, perspective missing and structural missing. Route residuals to evidence recovery, local re-extraction, perspective switching or partial correspondence respectively. Unknown causes retain competing hypotheses. Missing evidence is not evidence of absence.

See [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md), and [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

## 8. Multi-pattern organization and Mountain-Echo search

A shared sparse comparison relation connects target patterns and candidate windows. Pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric perspectives are views of that relation, not five independent recomputations. Recursive Flow Intelligence Units (FIUs) coordinate professional responsibilities and reusable intermediate results.

Two independently versioned differential trees organize target patterns and candidate occurrences. Group-level CCC includes certified descriptor enclosures, membership, coverage and provenance. For compatible H intervals $[L_T,U_T]$ and $[L_C,U_C]$, their minimum separation is

$$d_{\min}=\max(0,L_T-U_C,L_C-U_T).$$

Mountain-Echo uses Calling, Echoing and Grouping to localize group-pair regions progressively. Responses are EXCLUDE, REFINE, LEAF_READY or UNRESOLVED. Certified group exclusion requires the relevant H gate and a compatible final-score upper bound; unknown members cannot be silently omitted. The ledger tracks Cartesian pair coverage. Worst-case pairwise work remains possible.

Historical reuse is qualified as EXACT, CONDITIONAL, GUIDANCE or INVALID. Data revisions, extraction settings, anchors, frame membership, weights and tree revisions invalidate dependent assets. Appended observations may alter previously unconfirmed events, not just the tail.

See [SPEC-012](specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EX-014](examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md), and [EX-015](examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

## 9. Computational economics: a testable hypothesis

For N candidate attempts, conditional retention fractions r1 and r2, and unit costs c1, c2 and c3, a simplified cascade cost is

$$C=Nc_1+Nr_1c_2+Nr_1r_2c_3.$$

An illustrative model with 1,000,000 attempts, 50,000 Phase 1 survivors, 10,000 Phase 2 survivors and unit costs 1, 8 and 100 yields 2,400,000 cost units versus 100,000,000 for direct fine matching (97.6% modeled reduction). These are hypothetical inputs, not measured performance. Index construction, maintenance, output, communication and evidence acquisition must be included in actual comparisons. Coverage and false rejection must be assessed alongside cost.

## 10. Market impact, interference and effectiveness

Record anchor time, confirmation time, decision time, entry time and outcome maturity separately. Only evidence available at decision time may influence a historical decision. Measure returns, maximum favorable/adverse excursion (MFE/MAE), duration, persistence, benchmark-relative returns and net outcomes after costs. Here market MAE means adverse excursion, not the geometric mean absolute error used above.

Per-event interference may be morphological, contextual, outcome-related or method-related. Retain common morphology while proposing conditional branches for reproducible differences. Distinguish known event presence, verified absence under a declared event scope, and unknown context. Association is not causation. Branch promotion requires independent evidence, support and complexity controls.

Use chronological development, validation and test partitions, purge overlapping outcome horizons, control leakage and multiple testing, and compare against eligible baselines. Synthetic examples demonstrate contracts, not investment returns.

See [Market validation protocol](research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md) and [EX-016](examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

## 11. From pattern search to growing method intelligence

Five learning objects are proposed: patterns, recognition methods, filtering methods, qualification methods and organizational methods. Residuals and counterexamples motivate candidate methods; Generate–Execute–Verify responsibilities remain separate. Preserve rejected proposals, evidence and lineage. Protect exploration resources so existing patterns do not suppress discovery of new ones. Promotion is versioned and requires independent qualification.

Long-term human–AI collaboration is itself a research object: shared language, collaborative familiarity, mutual inspiration, method maturation and portable research assets may improve research economics. AI Messenger and Relay Pieces are proposed mechanisms for transferring qualified knowledge and open residuals across collaborative units. Independent validation and semantic alignment are essential to prevent shared errors from scaling.

See [EXT-008](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md), [EXT-009](extensions/EXT-009-LLM-Assisted-Market-Pattern-Engineering-and-Method-Distillation.md), and [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md).

## 12. Repository map

| Directory | Release contents |
|---|---|
| `papers/` | 20 core research papers |
| `specs/` | 14 engineering specifications |
| `examples/` | 16 canonical synthetic labs |
| `extensions/` | 10 research extensions |
| `registry/` | 6 machine-readable registries |
| `research/` | 8 evidence, benchmark and roadmap documents |
| `discussions/` | 5 reconstructed research discussion archives |
| `figures/` | 22 research illustrations, subject to final review |
| `implementation/` | [Implementation entry](implementation/README.md); planned modules, not a completed runtime |
| `relay/` | [Relay entry](relay/README.md); proposed research relays |

The registries are [patterns](registry/PATTERN-REGISTRY.json), [methods](registry/METHOD-REGISTRY.json), [perspectives](registry/PERSPECTIVE-REGISTRY.json), [Control Plane defaults](registry/CONTROL-PLANE-DEFAULTS.json), [canonical fixtures](registry/CANONICAL-EXAMPLE-DATA.json), and [metrics](registry/METRIC-REGISTRY.json). Proposed entries are not independently validated active methods.

## 13. MVP and evidence roadmap

| Generation | Deliverable |
|---|---|
| MVP-0 | Canonical data and exhaustive reference computation |
| MVP-1 | Event language and localization |
| MVP-2 | Anchor framing and certified filtering |
| MVP-3 | Structural matcher and integrated cascade |
| MVP-4 | Multi-pattern organization and market replay |
| MVP-5 | Dual trees, incremental reuse and growing methods |

Four evidence tracks separate mathematical/algorithmic correctness (A), computational economics (B), market effectiveness (C), and exploratory learning (D). Start with exhaustive reference computations and synthetic counterexamples before optimization. No generation inherits unsupported claims from an earlier one.

Research controls: [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md) · [Testable hypotheses](research/TESTABLE-HYPOTHESES.md) · [Baselines](research/BASELINES-AND-RELATED-WORK.md) · [Benchmark design](research/BENCHMARK-DESIGN-AND-METRICS.md) · [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 14. Research lineage and open relay

MCPMA-2027 builds on the SI research program, especially [Market Informetrics](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence), [Market Curve Normalization and Method Learning Proliferation](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation), [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [Trajectory Channel Intelligence](https://github.com/sizhet/Trajectory-Channel-Intelligence), [Mountain-Echo Search](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence), [Flow Intelligence Units](https://github.com/sizhet/Flow-Intelligence-Units), and [Dynamic Growing Method Learning](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization). These links identify conceptual lineage, not independent evidence of novelty or superiority.

Proposed relay directions include high-performance event search, adaptive VIP extraction and filler learning, alternative framing, correspondence and scoring trees, dual-tree scaling, and empirical market validation with growing pattern discovery. Future independent research windows include principle learning in systematic investment research (PL-GMI) and growing human–AI collaborative intelligence (HACI-CL).

Contributions are welcome in the form of reproducible counterexamples, reference implementations, baseline comparisons, qualified method proposals and clearly scoped Relay Pieces. See [Future directions](FUTURE-DIRECTIONS.md), [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md), and [Relay invitation](RELAY-INVITATION.md).

## 15. Citation, release and responsible use

Use the release-specific metadata in [CITATION.cff](CITATION.cff) and the archived DOI once assigned. Consult [CHANGELOG](CHANGELOG.md) and [release notes](GitHub-Release-Notes-v0.1.0.md) for version history. The repository [LICENSE](LICENSE) governs reuse. No DOI or license identifier is asserted here before the release metadata is finalized.

The repository is intended for research and engineering education, not personalized investment advice. Market data rights, point-in-time integrity, transaction costs and independent evaluation remain the responsibility of any implementation or empirical study.

DOI: 10.5281/zenodo.25311768

---

## DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Research guiding principle:** Structural Intelligence can grow not only by improving individual computational units, but also by improving the allocation, organization, cooperation and evolution of their computational responsibilities.
