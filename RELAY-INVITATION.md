# Relay Invitation

## Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)

**Release target:** v0.1.0  
**Document role:** Open research invitation and contribution protocol  
**Evidence status:** Proposed research architecture; synthetic reference experiments; implementation and independent empirical validation remain open.

## 1. An invitation to continue the research

We invite market researchers, algorithm engineers, Structural Intelligence (SI) researchers, students, and Human-AI Collaborative Units to continue this work through bounded, independently testable research contributions.

MCPMA-2027 begins with a practical question: given a target market curve pattern and a collection of market curves, how can we locate occurrences, qualify their structural similarity, measure their subsequent impact, and learn better patterns and methods from accumulated evidence?

The proposed answer distributes computational responsibility across three phases: symbolic event-sequence localization, triggering-anchor-based geometric filtering, and pairwise structural fine matching. Independent market evaluation follows recognition. Historical computation, differential trees, and method learning provide a proposed path toward growing intelligence.

The invitation is not to accept the architecture as proven. It is to examine its assumptions, reproduce its mathematical fixtures, challenge its algorithms, compare alternative methods, and preserve both successful and unsuccessful experiments as research assets.

A small counterexample can be as valuable as a large implementation. A relay participant need not implement the entire system or agree with every research hypothesis.

Start with [START-HERE.md](START-HERE.md), the [asset index](CONTENTS.md), the [glossary](GLOSSARY.md), and the [future directions](FUTURE-DIRECTIONS.md). For the evidence boundaries, consult [claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](research/TESTABLE-HYPOTHESES.md), and [open residuals](research/OPEN-RESIDUALS-AND-RELAY.md).

## 2. What may be inherited — and what must be tested

| Research asset | Responsible inheritance |
|---|---|
| Mathematical identities | Reuse under their stated assumptions; check conventions and numerical precision. |
| Canonical examples | Reproduce the expected outputs; do not interpret authored fixtures as market evidence. |
| Specifications | Implement against a frozen version and report deviations. |
| Proposed methods | Compare with alternatives under the same task and evidence contract. |
| Historical results | Reuse only with compatible dependencies, provenance and qualification. |
| Market hypotheses | Test on temporally separated data with costs and appropriate controls. |
| Research residuals | Preserve unresolved evidence and failed assumptions; propose bounded next steps. |

The project distinguishes candidate localization, alignment qualification, structural similarity qualification, and market effectiveness. A successful result in one layer does not establish success in another.

## 3. Six proposed Relay Pieces

The following identifiers reserve research directions, not completed modules or assigned ownership. Each can be developed independently, with shared contracts and explicit interfaces to neighboring responsibilities.

### RP-001 — High-Performance Event Sequence Search Engine

**Question:** Can a reusable symbolic search engine locate candidate windows with high recall and lower total cost than direct structural comparison?

**First experiment:** Implement exhaustive enumeration of eligible starts and a deterministic merge matcher on the same event stream. Reproduce the dynamic-filler fixture and compare exact output sets. Then introduce a compatible index, such as an inverted index or q-gram index, and test whether it preserves the declared candidate universe.

**Deliverables:** Event-stream generator, reference matcher, indexed matcher, candidate ledger, runtime and memory measurements, and counterexamples involving overlap, hard boundaries, and filler budgets.

**Qualification:** Report recall against exhaustive localization under the same contract, candidate expansion, preprocessing and query cost, and incomplete coverage. Do not generalize a linear single-attempt scan to linear global search.

**Entry assets:** [SPEC-005](specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [EX-004](examples/EX-004-Event-Sequence-Merge-Search-Lab.md).

### RP-002 — Adaptive VIP Extraction and Dynamic Filler Learning

**Question:** Can a stable merge engine cooperate with an evolving qualification plugin without losing meaningful structural evidence?

**First experiment:** Compare fixed prominence thresholds with a versioned context-dependent policy on synthetic curves containing weak oscillations, protected anchors, plateaus and missing observations. Preserve original event identities and recompute effective adjacent deltas after downgrading.

**Deliverables:** Extraction and qualification policies, original and effective event views, reason codes, unresolved-evidence records, ablations and failure fixtures.

**Qualification:** Measure localization recall, candidate expansion, incorrect downgrades and cost. Distinguish observation, recognition, perspective and structural missingness. A missing critical observation cannot be recovered merely by skipping an event.

**Entry assets:** [SPEC-002](specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md), [SPEC-006](specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md), [EX-005](examples/EX-005-Dynamic-Filler-Downgrade-Lab.md), [EXT-002](extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md).

### RP-003 — Alternative Framing and Geometric Filtering Methods

**Question:** Which low-cost descriptors provide complementary exclusion power under explicit frame and correspondence contracts?

**First experiment:** Reproduce the equal-H collision, then compare signed Half-Magnitude with split-frame means, dispersion, temporal spans and alternative normalization perspectives. Separate heuristic rejection from certified exclusion.

For a declared frame F of n equally weighted members and anchor price y_a, use H = y_a − sum(y_i)/n. Under compatible fixed alignment, the absolute difference of target and candidate H is bounded by the mean absolute anchor-delta residual. A bound on the final score must also respect the actual scoring contract.

**Deliverables:** Descriptor definitions, proof or counterexample for each proposed bound, filter cost and selectivity measurements, and uncertainty handling for missing members.

**Qualification:** Certified exclusions must not remove any qualified reference match within the declared universe. Heuristic filters must report false rejection separately; unresolved evidence is not a rejection certificate.

**Entry assets:** [SPEC-008](specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md), [EX-007](examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md), [EXT-005](extensions/EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md).

### RP-004 — Structural Scoring Tree and Correspondence Intelligence

**Question:** How should correspondence, local comparison, aggregation, uncertainty and residual routing cooperate in structural matching?

**First experiment:** Reproduce the fixed aligned scoring fixture, then introduce controlled insertions, deletions and temporal distortions. Compare fixed correspondence, bounded edit alignment and appropriate alternative baselines.

**Deliverables:** Correspondence maps, per-node scores, root scores, evidence coverage, residual records, explicit veto rules and versioned scoring contracts.

**Qualification:** Evaluate alignment accuracy separately from similarity decisions. Do not silently assign zero to missing evidence or renormalize away unobserved nodes. Report uncertainty and compare learned weights on independent data.

**Entry assets:** [SPEC-009](specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [EX-008](examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md), [EXT-001](extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md).

### RP-005 — Dual Differential Trees and Mountain-Echo Scaling

**Question:** Can historical pattern and occurrence computations be organized into compatible group summaries that reduce repeated pairwise work without compromising coverage?

**First experiment:** Reproduce the dual-tree and group-bound fixtures, including unknown-H members. Compare exhaustive pair evaluation with a group traversal that records EXCLUDE, REFINE, LEAF_READY and UNRESOLVED responses. Append or revise observations and test certificate invalidation.

**Deliverables:** Tree construction and traversal code, group CCC summaries, exclusion certificates, coverage ledger, dependency graph, update experiments and resource measurements.

**Qualification:** Every pair in the declared universe must be accounted for. A group certificate requires compatible contracts, valid enclosure and a sound bound. Report unresolved and unvisited regions separately. Include tree construction, maintenance and worst-case behavior in performance comparisons.

**Entry assets:** [SPEC-013](specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [EX-013](examples/EX-013-Dual-Differential-Tree-Construction-Lab.md), [EX-014](examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md), [EX-015](examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

### RP-006 — Empirical Market Validation and Growing Pattern Discovery

**Question:** Do qualified structural patterns have reproducible conditional market effects, and can those effects and residuals support better pattern and method proposals?

**First experiment:** Reproduce the synthetic historical replay, then preregister a small real-data study with point-in-time inputs, chronological partitions, a frozen decision rule, benchmark and transaction-cost assumptions. Compare a parent pattern with a proposed event-conditioned branch.

**Deliverables:** Data provenance, temporal availability records, frozen protocol, recognition and outcome ledgers, cost-sensitive results, uncertainty estimates and documented negative findings.

**Qualification:** Separate recognition quality from predictive effectiveness and trading profitability. Account for selection bias, overlapping outcomes, multiple testing, survivorship, execution feasibility and costs. Association is not causation. An independently tested null result is a valid contribution.

**Entry assets:** [SPEC-011](specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [EX-016](examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md), [market validation protocol](research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md), [EXT-008](extensions/EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md).

## 4. A small first contribution

A useful starting point is the canonical collision. Take target prices [100, 110, 103, 112, 106, 115] and candidate prices [100, 112, 101, 112, 106, 115]. Use all six manually designated frame members, equal weights, and the final member as anchor. Both sums are 646, both anchors are 115, and both H values are 22/3. The anchor-delta MAE is 2/3. With event and temporal scores of one, geometric score 2/3, weights 0.2/0.6/0.2 and threshold 0.85, the root score is 0.80: reject at fine matching, despite equal H.

A participant can reproduce this fixture, propose another collision, or test a complementary descriptor. The experiment requires no proprietary market data. It illustrates why computational responsibilities are complementary, not proof of empirical market advantage.

## 5. Contribution protocol

1. Select one research question, residual or hypothesis. State its scope and what is outside scope.
2. Freeze the inherited contracts: data revision, Perspective, method, Control Plane, candidate universe, frame and scoring conventions.
3. Establish a reference method and acceptance criteria before evaluating the proposed improvement.
4. Generate and execute the experiment; preserve inputs, outputs, environment, seeds and resource measurements where applicable.
5. Verify independently where feasible. Report failures, uncertainty, negative results and untested assumptions.
6. Package the result as a Relay Piece, with explicit dependencies and a proposed next question.
7. Submit a repository issue or pull request if the repository is accepting contributions; otherwise publish a separately attributable research artifact referencing the relevant release.

Do not overwrite inherited assets silently. Proposed changes to a core contract should include a compatibility analysis and migration or versioning plan. Follow the repository's actual license and applicable data permissions; this invitation does not grant additional rights.

## 6. Recommended Relay Piece organization

The following is a suggested future directory pattern, not a claim that these directories already exist:

```text
relay/RP-NNN-Descriptive-Name/
  README.md
  papers/
  specs/
  examples/
  research/
  figures/
  implementation/
```

Use only directories needed by the contribution. The README should explain the question, inherited assets, new contribution, reproduction procedure, evidence status, limitations and next relay. Research records should include claims, hypotheses, baselines, results and open residuals. A compact contribution may consist of a single README and a reproducible fixture.

### Minimum contribution record

```yaml
relay_id: RP-NNN
status: PROPOSED
parent_release: v0.1.0
research_question: "State one bounded question"
inherited_contracts: []
method_version: "Specify the actual version"
data_provenance: "Specify source and revision"
baselines: []
acceptance_criteria: []
reproduction_steps: []
results: []
limitations: []
open_residuals: []
independent_validation: NOT_PERFORMED
```

This illustrative template is not a new mandatory machine-readable schema. Align actual identifiers and metrics with the [method registry](registry/METHOD-REGISTRY.json), [perspective registry](registry/PERSPECTIVE-REGISTRY.json), and [metric registry](registry/METRIC-REGISTRY.json).

## 7. Method learning and qualification

A relay should distinguish method proposal, execution and verification. A successful development experiment may justify further investigation, but not automatic promotion to an active method. Follow the lifecycle and dependency rules in [SPEC-014](specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

Preserve five learning objects: patterns, recognition methods, filtering methods, qualification methods and organizational methods. A residual may suggest a new Perspective, a local extraction repair, a complementary descriptor, a scoring revision or a conditional pattern branch. Route the residual to the responsible unit instead of forcing every unit to solve every problem.

For historical reuse, distinguish EXACT, CONDITIONAL, GUIDANCE and INVALID. A prior result can guide a new experiment without qualifying as a reusable decision. Changes to observations, membership, methods or settings may invalidate dependent evidence.

## 8. Human-AI collaboration and collective learning

Human-AI Collaborative Units are welcome to contribute. Long-term collaboration may develop shared language, lower mutual localization costs, more fluent method invocation, mutual inspiration and mature collaborative methods. These are research hypotheses and observable dimensions, not established laws or claims of machine consciousness.

An AI messenger can help reconstruct research context, explain inherited methods and locate open residuals. It must not replace source provenance, reproducible experiments or independent verification. Record substantive AI assistance and human review where relevant; do not assume persistent access to a particular assistant or its private conversation history.

UTN-based semantic alignment, FIU encapsulation, NCII conditional inheritance, and counterexample-driven method learning offer proposed organizational mechanisms for connecting contributions. Multiple collaborative units should be able to compare results without inheriting each other's untested assumptions. Shared errors, duplicated work, incompatible terminology and correlated validation are risks to investigate rather than benefits to presume.

See [EXT-010](extensions/EXT-010-Human-AI-Collaborative-Market-Research-and-Collective-Learning.md) and [DISC-005](discussions/DISC-005-Collaborative-Familiarity-and-Collective-Learning.md).

## 9. Beyond the present MVP

Two prospective independent research directions are preserved in [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md):

- **PL-GMI — Principle Learning and Growing Market Intelligence:** study the transition from computational investment experience to computational investment methods and ultimately computational method learning. Public systematic investment research, including Ray Dalio's published work, may provide material for future method distillation; no claim is made about proprietary internal systems.
- **HACI-CL — Growing Human-AI Collaborative Intelligence and Collective Learning:** investigate whether qualified organization and inheritance across collaborative units can produce measurable improvements in collective learning.

These directions are not prerequisites for implementing the core matcher. Cross-domain transfers to general time series, trajectory channels, calling paths and other structures must establish their own semantics and validation contracts.

## 10. Research integrity and release boundaries

Use the [benchmark design](research/BENCHMARK-DESIGN-AND-METRICS.md) and [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) to select a bounded evaluation. Compare methods on equivalent workloads and report indexing, preprocessing, maintenance and execution costs. Label mathematical results, synthetic results, measured implementation results and empirical market results distinctly.

Do not present unreviewed illustrations as evidence. Consult [FIGURE-INDEX.md](FIGURE-INDEX.md) for the figure correction and integration plan. Cite the actual release and DOI once available; do not invent identifiers. Respect privacy, intellectual property and market-data redistribution restrictions. This research invitation is not investment advice or a promise of trading performance.

## 11. Closing invitation

We welcome implementations, alternative architectures, proofs, counterexamples, replications, negative findings, documentation improvements and carefully qualified extensions.

The aim is not simply to accumulate more files or more researchers. It is to make each contribution understandable, comparable, independently testable and conditionally inheritable by the next participant.

> Preserve the evidence, expose the residual, qualify the inheritance, and leave a clear opening for the next relay.

A research system can grow not only through more intelligent individual computational units, but also through better organization, cooperation and evolution of their responsibilities. Let each relay test a part of that proposition.
