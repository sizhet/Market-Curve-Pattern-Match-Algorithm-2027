# Changelog

**Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)**  
*Multi-Perspective Localization, Anchor-Based Framing, Structural Matching, and Growing Market Intelligence*

This document records changes to the research architecture, computational contracts, evidence assets and release packaging. Versions describe the research repository, not the maturity of a deployed trading system. The initial baseline is v0.1.0; the research date is 2026-12-15. The year 2027 belongs to the project title and is not a publication date.

## [Unreleased]

### Release preparation

- Complete the figure corrections and reviews listed in [FIGURE-INDEX.md](FIGURE-INDEX.md). No draft figure is considered release-qualified solely because it has been generated.
- Reconcile the final repository against [CONTENTS.md](CONTENTS.md), including exact case-sensitive paths and relative links.
- Complete citation metadata, Zenodo metadata, release notes, ResearchGate description and overview PDF, and the implementation and relay entry documents.
- Copy the intended LICENSE from the author's approved local source; verify that its terms agree with citation and repository metadata.
- Verify all registry JSON files, canonical calculations, figure labels, method identifiers, and evidence-status statements against the final specifications.
- Optimize PNG assets toward the project target of less than 300 KB per image without sacrificing mathematical legibility.
- Regenerate the ResearchGate overview after substantive figure corrections; verify its page layout and references.
- Rename the distributed `zenodo.json` to `.zenodo.json` locally for the final GitHub/Zenodo integration, if that integration requires the hidden filename.
- Record the actual release date, immutable Git tag, archive identifier and DOI only after they are confirmed. Do not treat the research date as the publication date.

## [0.1.0] — Initial research baseline (release pending)

### Added — Research scope and architecture

- Defined the known-pattern search problem: locate occurrences of a target market curve pattern, compare structural similarity, and separately measure subsequent market impact and effectiveness.
- Organized the computation into three complementary phases: Event Sequence Localization, Anchor-Based Geometric Filtering, and Structural Fine Matching.
- Established Multi-Perspective Computational Responsibility Sharing: each phase has its own input, output, reference, qualification boundary and cost responsibility. Upstream computation need not reproduce downstream fine matching; downstream computation should inherit compatible upstream evidence.
- Introduced Reference-Decoupled Computational Responsibility and Progressive Reference Formation. Adjacent-event deltas support generic localization; candidate localization establishes an anchor hypothesis for downstream anchor-relative framing. The representations are mathematically convertible, but their operational availability differs.
- Separated recognition, impact measurement and empirical effectiveness. Structural similarity alone establishes neither predictive value nor trading profitability.

### Added — Event language and localization

- Defined Peak, Valley, Cliff and Filler event types, with compact event words and richer Event CCC records. Point events and interval events retain distinct semantics.
- Specified a generic merge-based sequence search with explicit coverage, segment boundaries, candidate identity, overlap handling and optional delta constraints.
- Introduced Control-Plane-Driven Dynamic Filler Qualification through a replaceable qualification plugin (`isFiller`). Preserve original evidence, effective type, reason, policy version and protected roles; a downgrade is not deletion.
- Defined bounded filler budgets and deterministic prequalification for the initial MVP. Recompute effective adjacent deltas across skipped members. Do not bridge hard data gaps.
- Distinguished per-attempt merge complexity from whole-search complexity. A linear scan under fixed-order, constant-time qualification assumptions does not imply linear global search or a general solution to unaligned matching.

### Added — Reference transforms and geometric filtering

- Specified anchor qualification, explicit frame membership, units, normalization, and evidence availability.
- Defined signed Half-Magnitude as `H = y_anchor - mean(y_i for i in F)` with the frame membership and weighting convention fixed by the contract.
- Established translation invariance and affine scaling behavior for compatible frames; no general scale invariance is claimed.
- Introduced Half-Magnitude distance `h = abs(H_T - H_C)`, interval-valued evidence and complementary frame descriptors.
- Distinguished heuristic rejection from certified exclusion. The canonical two-gate policy requires both a strict distance-threshold violation and a certified structural-score upper bound below the final qualification threshold. Equality is retained.
- Preserved PASS, REJECT and UNDETERMINED outcomes; invalid contracts are execution errors, not evidence of dissimilarity. Unknown evidence must not silently become zero.

### Added — Structural fine matching and residual routing

- Separated correspondence construction, local pairwise scoring, aggregation and final qualification.
- Defined aligned, near-aligned and general unaligned matching as correspondence regimes, not score bands. Initial MVP emphasizes aligned and bounded near-aligned cases.
- Introduced structural scoring trees with event, geometric and temporal components, explicit weights, local residuals, evidence coverage and versioned thresholds. Market context remains distinguishable from morphology.
- Distinguished four Missing VIP causes: observation missing, recognition missing, perspective missing and structural missing. Unknown causes may require parallel hypotheses.
- Introduced residual-driven responsibility routing: downstream alignment residuals may call upstream evidence recovery, local re-extraction or perspective switching, followed by requalification. Missing evidence is not evidence of absence.
- Reserved general unaligned time-series intelligence and contextual structural nodes as extensions rather than completed capabilities.

### Added — Market evidence and conditional branching

- Specified occurrence, confirmation, decision-availability, entry and outcome times to prevent look-ahead leakage.
- Defined endpoint return, favorable/adverse excursion, time-to-extreme, persistence, benchmark-relative impact and cost-adjusted outcomes under explicit conventions.
- Distinguished structural recognition precision/recall from market hit rate, return, economic value and strategy coverage.
- Introduced per-event interference analysis across morphological, contextual, outcome and method effects. Preserve unknown context separately from verified absence of a specified event.
- Proposed conditional differential branching when residual evidence supports a stable distinction; require complexity control and independent validation. Association does not establish causality.
- Defined chronological development, validation and test partitions, outcome maturity, purge/embargo policies and cost-sensitive comparisons. Synthetic replay is not independent market evidence.

### Added — Multi-pattern organization and historical computation

- Organized shared pairwise evidence through pattern-centric, curve-centric, occurrence-centric, event-centric and method-centric perspectives. Trees are views over shared relations, not independent copies of every result.
- Introduced recursive Flow Intelligence Units (FIUs), explicit interfaces and shared intermediate computation.
- Proposed dual differential trees over target patterns and occurrence candidates, with compatible group-level CCC summaries, unknown frontiers and versioned membership.
- Specified Mountain-Echo Calling, Echoing and Grouping with EXCLUDE, REFINE, LEAF_READY and UNRESOLVED responses, evidence references and Cartesian coverage accounting.
- Defined safe group distance bounds for compatible intervals: `d_min = max(0, L_T-U_C, L_C-U_T)`. Unknown or stale bounds cannot certify exclusion.
- Introduced historical computation reuse qualifications EXACT, CONDITIONAL, GUIDANCE and INVALID, dependency-aware invalidation and atomic revision changes. Append-only observations do not guarantee unchanged VIPs or logarithmic tree updates.
- Proposed computational-economics comparisons including preprocessing, indexing, candidate expansion, refinement, maintenance and memory costs. Worst-case pairwise computation remains possible.

### Added — Growing pattern and method intelligence

- Identified five learning objects: patterns, recognition methods, filtering methods, qualification methods and organizational methods.
- Separated method proposal, execution and verification; proposed counterexample-driven learning, versioned control settings, independent validation and authorized promotion.
- Preserved a stable merge engine with a learnable qualification interface and an evolving Control Plane as a concrete engineering pattern.
- Introduced a research pathway from known-pattern search to endogenous pattern discovery, conditional branching and method distribution.
- Reserved PL-GMI (Principle Learning and Growing Market Intelligence) for future study of public systematic investment research, including Ray Dalio's published work, and the computational learning of investment methods. No claim is made about proprietary Bridgewater methods.
- Reserved HACI-CL (Growing Human-AI Collaborative Intelligence and Collective Learning) as a future research direction. Collaborative Familiarity, interaction intelligence, accumulated research assets and qualified inheritance are hypotheses and research constructs, not established scaling laws.

### Added — Research assets

The planned release inventory is 118 files. See [CONTENTS.md](CONTENTS.md) for the authoritative path inventory.

| Layer | Planned count | Responsibility |
|---|---:|---|
| Core papers | 20 | MCPMA-001–020: theory and algorithm architecture |
| Specifications | 14 | SPEC-001–014: computational contracts and interfaces |
| Examples | 16 | EX-001–016: canonical fixtures and reproducible labs |
| Extensions | 10 | EXT-001–010: generalization and research openings |
| Registries | 6 | Machine-readable patterns, methods, perspectives, settings, examples and metrics |
| Research | 8 | Claims, hypotheses, baselines, benchmarks, market protocol, residuals, roadmap and high-water marks |
| Discussions | 5 | English reconstructions of research discussions, not verbatim transcripts |
| Figures | 22 | Visual explanations; initial drafts subject to qualification |
| Root and release assets, including implementation/relay entry documents | 17 | Navigation, metadata, license and release packaging |
| Total | 118 | Planned release inventory |

The six registries are `PATTERN-REGISTRY.json`, `METHOD-REGISTRY.json`, `PERSPECTIVE-REGISTRY.json`, `CONTROL-PLANE-DEFAULTS.json`, `CANONICAL-EXAMPLE-DATA.json`, and `METRIC-REGISTRY.json`, under `registry/`. Their entries are research contracts or proposed methods unless explicitly supported by stronger evidence.

### Added — Validation roadmap and open relay

- MVP-0: canonical data and mathematical fixtures.
- MVP-1: localization recall and coverage.
- MVP-2: frame filtering and certified exclusion.
- MVP-3: correspondence and structural fine qualification.
- MVP-4: multi-pattern organization and independent market evaluation.
- MVP-5: dual trees, incremental computation and growing methods.

Four benchmark tracks distinguish mathematical correctness, computational performance, empirical market effectiveness and exploratory learning/collaboration. The roadmap is proposed, not a record of completed implementation.

Six proposed relay directions are documented in [RELAY-INVITATION.md](RELAY-INVITATION.md): high-performance sequence search; adaptive VIP/filler learning; alternative framing; structural correspondence and scoring; dual-tree/Mountain-Echo scaling; and empirical validation with growing pattern discovery. Relay modules are not claimed to exist yet.

### Clarified — Canonical evidence and numerical contracts

The following fixtures provide regression anchors for subsequent releases. They are authored synthetic examples, not observed market results.

| Fixture | Expected result |
|---|---|
| Six-member target `[100,110,103,112,106,115]`, anchor 115 included | H = 22/3 |
| Target translated by +20 | H = 22/3 |
| Target scaled by 2 | H = 44/3 |
| Collision `[100,112,101,112,106,115]` | H = 22/3; distance = 0; pairwise anchor-relative MAE = 2/3 |
| Collision score with weights .2/.6/.2, event and temporal scores 1, geometric scale 2 | Q = .80; reject at .85 |
| Group intervals [6,8] and [12,16] | Minimum distance = 4 |
| Hypothetical cascade with N=1,000,000, r1=.05, r2=.20, c1=1, c2=8, c3=100 | 2,400,000 cost units vs 100,000,000 direct fine-match units |

The last row is an illustrative cost model, excluding index construction, maintenance and other overheads; it is not a measured speedup. The six-member frame is manually designated, not an assertion that all six observations are automatically confirmed VIPs. The MAE in the collision row means mean absolute error, not maximum adverse excursion.

### Known issues — Figure qualification before release

The following are pending corrections, not completed fixes. The detailed requirements and insertion locations are in [FIGURE-INDEX.md](FIGURE-INDEX.md).

| Priority | Figure | Required correction or review |
|---|---|---|
| P0 | Fig-009 | Correct H definition and target-candidate distance |
| P0 | Fig-010 | Restore canonical collision and distinguish filter passage from final qualification |
| P0 | Fig-011 | Restore canonical weights, local scores and root score .80 |
| P0 | Fig-012 | Correct phase responsibilities and hypothetical cost arithmetic; remove unsupported performance claims |
| P0 | Fig-013 | Separate recognition, impact and effectiveness; remove unsupported empirical/ablation results |
| P0 | Fig-017 | Correct interval distance, score bound, safe exclusion and Echo response semantics |
| P0 | Fig-019 | Define alignment levels by correspondence, not score thresholds |
| P0 | Fig-020 | Restore four missing-VIP causes and residual-driven responsibility routing |
| P1 | Fig-003, Fig-006 | Review event encoding and merge-search contracts |
| P1 | Fig-014, Fig-015 | Clarify shared multi-perspective relations and conditional interference branching |
| P1 | Fig-016, Fig-018 | Clarify group summaries, unknowns, dependency-aware reuse and hypothetical reuse rates |
| P1 | Fig-021, Fig-022 | Clarify five learning objects, collaborative familiarity and independent qualification |
| Review | Fig-001, Fig-002, Fig-004, Fig-005, Fig-007, Fig-008 | Recheck labels, formulas, evidence status and insertion context; use the correct six-member H value in Fig-004 |

P0 issues block figure release qualification. P1 issues require review and a recorded disposition. A reviewed figure may still require correction. Do not mark any item fixed until the replacement image has been inspected against the source contract.

### Evidence status and limitations

- Mathematical identities and conditional bounds are scoped to their stated assumptions.
- Synthetic examples demonstrate specified behavior, not empirical market effectiveness.
- Proposed algorithms and interfaces are not claims of production implementation.
- Comparative advantages, novelty, market profitability, generalization and collaborative intelligence scaling remain research questions.
- No measured performance benchmark, independently validated trading strategy, assigned DOI or production deployment is asserted by this initial baseline.

See [CLAIMS-AND-EVIDENCE.md](research/CLAIMS-AND-EVIDENCE.md), [TESTABLE-HYPOTHESES.md](research/TESTABLE-HYPOTHESES.md), and [MVP-VALIDATION-ROADMAP.md](research/MVP-VALIDATION-ROADMAP.md).

## Versioning and research inheritance policy

Use semantic-versioning-inspired repository versions: patch for compatible corrections and documentation; minor for compatible research additions or new relay assets; major for incompatible computational-contract or organizational changes. This is a proposed repository convention, not a guarantee of software API compatibility.

Keep stable paper, specification, example, figure and registry identifiers. Do not silently renumber published assets. Record changed formulas, assumptions, evidence status, method versions, dependency invalidations and migration requirements. A change that alters candidate coverage, frame membership, score semantics or outcome timing requires explicit requalification, even if the file edit is small.

Each future entry should distinguish Added, Changed, Fixed, Deprecated, Removed, Evidence and Known Issues where applicable. Record negative results and counterexamples as research assets. Preserve immutable release archives and link later relay work to its parent version. Use actual dates and identifiers, not placeholders presented as facts.

For future corrections, record the affected asset, old and new contract, reason, evidence, compatibility impact and validation result. A proposed correction belongs in Unreleased until verified. Independent validation must not be inferred from author-generated fixtures.

## Related navigation

- [README.md](README.md) — architecture and research scope.
- [START-HERE.md](START-HERE.md) — reading routes.
- [CONTENTS.md](CONTENTS.md) — complete inventory.
- [GLOSSARY.md](GLOSSARY.md) — shared semantics.
- [FIGURE-INDEX.md](FIGURE-INDEX.md) — figure contracts and corrections.
- [AUTHORS-REFLECTION.md](AUTHORS-REFLECTION.md) — research evolution.
- [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) — future research horizons.
- [RELAY-INVITATION.md](RELAY-INVITATION.md) — open research participation.

---

Preserve the research baseline, expose the residuals, qualify the changes, and make each generation of research inheritable without inheriting unsupported assumptions.
