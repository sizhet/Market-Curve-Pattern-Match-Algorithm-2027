# MVP Validation Roadmap — MCPMA-2027

**Version:** v0.1.0  
**Status:** Proposed implementation and qualification plan; no completed MVP or empirical advantage claimed.  
**Scope:** Market Curve Pattern Matching Algorithm 2027

## 1. Purpose and engineering doctrine

The roadmap converts the research architecture into six incremental engineering generations. Each generation must produce a runnable minimum viable product, a minimum viable evidence package, and an explicit residual frontier. A working program is not necessarily a qualified method. A qualified structural method is not necessarily an economically useful market method.

The primary development path is aligned market curves (L1), followed by bounded near-aligned matching (L2). General unaligned time series (L3) is a research extension, not a prerequisite for the first working system. Use simple exhaustive reference implementations before optimizing. The reference matcher is required before any upstream filter can claim completeness relative to final qualification.

Read [claims](CLAIMS-AND-EVIDENCE.md), [hypotheses](TESTABLE-HYPOTHESES.md), [baselines](BASELINES-AND-RELATED-WORK.md), [benchmark design](BENCHMARK-DESIGN-AND-METRICS.md), [market protocol](MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md), and [open residuals](OPEN-RESIDUALS-AND-RELAY.md) as normative companions. This roadmap does not replace their contracts or lower their acceptance thresholds.

## 2. Generation plan and dependency structure

| Generation | Deliverable | Prerequisite | Evidence track |
|---|---|---|---|
| MVP-0 | Canonical data and exhaustive reference | Frozen fixture contracts | A |
| MVP-1 | Event language and localization | MVP-0 | A/B |
| MVP-2 | Anchor framing and certified filtering | MVP-0 reference, MVP-1 candidate interface | A/B |
| MVP-3 | Structural matcher and integrated cascade | MVP-1 and MVP-2 | A/B |
| MVP-4 | Multi-pattern organization and market replay | MVP-3 | A/B/C |
| MVP-5 | Dual trees, reuse and growing methods | Qualified component interfaces from MVP-3/4 | A/B/D; C for market methods |

MVP-2 and MVP-3 reference work can proceed concurrently. Market data auditing can start at MVP-0. MVP-5 scaling experiments may proceed on synthetic data even if market superiority is not established. No downstream generation may inherit an unsupported claim from an upstream generation. Separate implementation completion, computational qualification and empirical qualification in every release record.

## 3. Common engineering contract

Use immutable observation IDs, point-in-time availability, explicit units and normalization, stable event IDs, versioned perspectives and method IDs. Freeze the resolved Control Plane before execution. Keep original VIP evidence separate from effective filler qualification and independently authorized frame membership. Distinguish execution failure, unresolved evidence and qualified rejection. Record candidate universe, coverage, and reasons for every exclusion.

Proposed interfaces (language-neutral):

```text
prepare(observations, resolvedContract) -> EvidenceSnapshot
localize(target, index, SearchControlPlane) -> CandidateLedger
qualifyFrame(target, candidate, FrameControlPlane) -> FrameDecision
fineMatch(target, candidate, MatchingControlPlane) -> MatchEvidence
measureOutcome(occurrence, maturedEvidence, MarketContract) -> OutcomeCCC
validate(method, frozenBenchmark, independentEvidence) -> QualificationRecord
```

The Mother FIU coordinates child FIUs; each child owns its input/output contract, provenance, failure modes and residual routing. Data, control and execution responsibilities remain separable. A change of extraction, anchor, weights, or membership invalidates dependent artifacts according to the dependency graph, not simply according to file modification time.

## 4. Bottom-up implementation and acceptance

### MVP-0 — Canonical data and reference computation

**Implementation:** Implement schema validation, immutable snapshots, rational reference arithmetic, manual frames, strict aligned correspondence and exhaustive enumeration. Load all six registries and all sixteen fixtures; distinguish raw observations from manually designated frame members.

**Specifications:** [SPEC-001](../specs/SPEC-001-Market-Curve-Data-and-CCC-Schema.md), [SPEC-003](../specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md), [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

**Development fixtures:** [EX-001](../examples/EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md), [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md), [EX-006](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md), [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Mandatory regression and qualification boundary:** Check H=22/3, translation invariance, scale response, collision MAE=2/3 and score=4/5. Check missing evidence and equality at threshold. Reject invalid units, duplicate IDs and inconsistent membership. Produce a slow exhaustive oracle independently of optimized code. All applicable fixture assertions must pass; unresolved inputs must not become zeros.

**Deliverables:** Reference implementation, schema tests, fixture manifest, exact arithmetic report.

**Residual routing:** OR-06 OR-09.

### MVP-1 — Event language and sequence localization

**Implementation:** Implement strict P/V extraction first, then optional cliff and native filler encoding. Implement adjacent deltas, direct scan, deterministic merge, dynamic qualification plugin, protected anchors, skip budgets and compatible index. Preserve overlapping candidates and hard segment boundaries.

**Specifications:** [SPEC-002](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md), [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md), [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md).

**Development fixtures:** [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md), [EX-004](../examples/EX-004-Event-Sequence-Merge-Search-Lab.md), [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

**Mandatory regression and qualification boundary:** Compare indexed search with direct token scan. Test plateau handling, endpoint confirmation, unknown quality, weak VIP downgrade, effective delta recomputation and budget equality. The seven-member merge fixture must retain IDs 0,1,4,5,6 under the designated policy. Exact token completeness is not automatically completeness relative to morphology; audit against the oracle and label heuristic coverage.

**Deliverables:** Event encoder, scan and merge implementations, index manifest, candidate ledger, recall/cost report.

**Residual routing:** OR-01 OR-02 OR-03 OR-05.

**Comparative research gates (inherited verbatim):**

- TH-002: Identical candidate sets under exact token contract; at least 20% lower amortized latency.
- TH-003: At least 5 percentage points recall gain over strict search with candidate count at most twice strict count; report DP comparison.

### MVP-2 — Anchor framing and geometric filtering

**Implementation:** Qualify anchor hypotheses; build explicit frame membership and common reference coordinates. Implement signed H, interval bounds, score upper bound and optional split-frame bound. Keep heuristic filters in shadow mode until separately qualified.

**Specifications:** [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md), [SPEC-007](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md), [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md).

**Development fixtures:** [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md), [EX-006](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md), [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Mandatory regression and qualification boundary:** Use fixed aligned common weights and scales for the MAE bound. The canonical two-gate filter rejects only when H distance exceeds tau and certified score upper bound is strictly below theta. Equality and unresolved evidence remain eligible. A collision is not a match. Test translation, scale, anchor changes, missing members and alternative partitions. Compare every exclusion with exhaustive reference; zero invalid certificates is mandatory.

**Deliverables:** Frame builder, certificate generator and verifier, shadow ledger, false-rejection and cost report.

**Residual routing:** OR-06 OR-07 OR-08.

**Comparative research gates (inherited verbatim):**

- TH-004: Identical qualified frames and final decisions; at least 20% lower total cost.
- TH-005: Zero certified false exclusions; at least 15% fewer fine calls on designated workload.
- TH-006: Bounds never exceed full MAE; at least 10% lower total cost than H-only on collision-rich held-out workload.

### MVP-3 — Structural matching and three-phase integration

**Implementation:** Implement correspondence, per-node scores, missing-score intervals, vetoes and separate context outputs. Integrate preparation, localization, framing, filtering, matching and publication FIUs. Add bounded L2 and typed missing-VIP routing as separately qualified extensions.

**Specifications:** [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

**Development fixtures:** [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md), [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Mandatory regression and qualification boundary:** Canonical six-window pipeline yields 6→5→4→3, accepting I/A/E; B fails fine matching, C is certified excluded, D fails the event contract. Verify the event gate is part of the reference contract or retain it as heuristic. Test independent labels for F1, not labels generated by the score being tested. Compare full accepted sets, unresolved frontier and total cost. L3 remains optional research.

**Deliverables:** Integrated CLI or library, exhaustive comparison report, per-node evidence, residual router and reproducible benchmark bundle.

**Residual routing:** OR-04 OR-09 OR-10 OR-11.

**Comparative research gates (inherited verbatim):**

- TH-001: Exact-mode accepted pair sets equal; median end-to-end cost at least 20% lower.
- TH-007: No unsupported certified exclusion; at least 20% lower cost than global recovery at recall within 1 percentage point.
- TH-008: Held-out F1 improves at least 0.03 versus strongest tuned baseline; report precision and recall.

### MVP-4 — Multi-pattern organization and market validation

**Implementation:** Implement sparse pair relation, pattern/curve/occurrence/event/method views, shared preparation and context qualification. Implement point-in-time replay, outcome CCC, executable decision policies, costs and independent market evaluation.

**Specifications:** [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

**Development fixtures:** [EX-010](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md), [EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md), [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md), [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Mandatory regression and qualification boundary:** EX-010: 12 pairs, 10 localized, 8 fine evaluations, 4 accepted. EX-016: synthetic test net-per-opportunity M0=-0.04%, M1=+0.12%, coverage 40%. Enforce anchor ≤ confirmation ≤ decision ≤ entry ≤ horizon and availability at decision. Freeze universe, corporate actions, cost model, chronological partitions, purge/embargo and multiplicity plan. Independent market data and power analysis are required for market claims; synthetic replay cannot qualify them.

**Deliverables:** Sparse relation and replay engine, data audit, cost ledger, locked-test manifest, independent market report or explicit inconclusive status.

**Residual routing:** OR-12 OR-16 OR-17 OR-18.

**Comparative research gates (inherited verbatim):**

- TH-009: Identical pair decisions and coverage; at least 20% lower total cost.
- TH-013: Exact rational fixture agreement and zero future-evidence violations.
- TH-014: Positive lower confidence bound for net-per-opportunity improvement after multiplicity adjustment; predeclared economic minimum.
- TH-019: Positive multiplicity-adjusted lower confidence bound versus strongest eligible baseline and predeclared economic minimum.

### MVP-5 — Mountain-Echo scaling and growing method intelligence

**Implementation:** Implement dual differential trees, certified group envelopes, Calling/Echoing/Grouping, pair-region ledger, dependency-aware cache and atomic revisions. Add method proposals, filter-order experiments, pattern discovery, LLM-assisted distillation and collaborative relay under independent validation.

**Specifications:** [SPEC-013](../specs/SPEC-013-Dual-Differential-Tree-and-Mountain-Echo-Interfaces.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md).

**Development fixtures:** [EX-013](../examples/EX-013-Dual-Differential-Tree-Construction-Lab.md), [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md), [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Mandatory regression and qualification boundary:** EX-014: 32 pairs, 14 certified exclusions, 7 evaluated passes, 7 evaluated rejects, 4 unresolved; coverage 7/8. Compare full recomputation after every update, including stale certificates and corrected historical evidence. Unknown groups cannot be silently pruned. Measure build, maintenance, communication and validation costs. Discovery and method learning must preserve protected baseline coverage; transfer and collaborative gains need separate evidence.

**Deliverables:** Dual-tree engine, certificate verifier, revision and reuse ledger, method lineage, independent qualification reports and relay bundles.

**Residual routing:** OR-13 OR-14 OR-15 OR-19 OR-20 OR-21 OR-22.

**Comparative research gates (inherited verbatim):**

- TH-010: Zero invalid certificates; same terminal decisions; at least 20% lower amortized cost on separated workload.
- TH-011: Exact decision agreement after every update; at least 20% lower cumulative cost.
- TH-012: No decision changes in certified mode; at least 10% lower cost than best fixed order on heterogeneous test.
- TH-015: Positive independent gain after complexity penalty; no loss of protected baseline coverage.
- TH-016: Positive independent gain and positive amortized savings at preregistered call volume.
- TH-017: At least 15% lower cost per independently qualified result without lower blinded quality.
- TH-018: Within 0.02 F1 of strongest baseline and at least 15% lower cost on each claimed domain.

## 5. Benchmark execution sequence

1. Track A: run exact fixture checks, boundary tests, exhaustive small universes and seeded property tests. Include negative cases and malformed contracts. Freeze the reference oracle before evaluating optimized methods.
2. Track B: compare equivalent-contract workloads against BL-001 through BL-010 as applicable. Run cold and warm trials, separate preparation from query cost, record peak memory and I/O, and report paired uncertainty. Apply AB-01 through AB-08 where applicable; use AB-09 for context branching. Never count omitted unresolved pairs as successful pruning.
3. Track C: audit market evidence before fitting. Use the market protocol and BL-011/BL-012 as appropriate. Freeze development, validation and test intervals; evaluate executable decisions and realistic costs. Report abstention coverage, net-per-opportunity and portfolio results separately. A test used for tuning becomes development evidence.
4. Track D: compare fixed methods against learning and collaborative alternatives with equal proposal budgets and independent qualification. Account for failed proposals, human review, inference, integration and validation costs. Use BL-013/BL-014 as applicable. Cross-domain transfer requires a domain-specific oracle and separate qualification.

All numerical comparative gates above are inherited proposed targets, not measurements. Record the predeclared primary endpoint, meaningful effect, uncertainty procedure, sample size and multiplicity family. A correct implementation that fails an economic target remains a valid reference method, but its advantage claim is not qualified.

## 6. Release and evidence gates

| Gate | Required evidence | Blocking condition |
|---|---|---|
| G0 Contract readiness | Resolved settings, schema and fixture manifest | Missing mandatory definitions |
| G1 Implementation | Reproducible executable and unit tests | Invalid inputs silently accepted |
| G2 Computational qualification | Oracle agreement, certificates and coverage | Any invalid certified exclusion |
| G3 Comparative qualification | Frozen baseline and independent benchmark | Unequal contracts or unsupported advantage |
| G4 Scoped deployment qualification | Domain-specific evidence and authorization | Leakage, unqualified market claim or unresolved critical risk |

These are proposed roadmap gates, not the Control Plane maturity levels of SPEC-014. Record each gate independently as NOT_RUN, PASS, FAIL, INCONCLUSIVE or NOT_APPLICABLE with justification. No gate is passed merely because its document exists. Market deployment is outside the initial research release; any later deployment requires additional operational and risk review.

A minimum viable evidence package contains: run ID, generation, source commit, environment, dependency lock, data digest, availability policy, resolved contract digest, method and perspective revisions, baseline revision, seed, universe and coverage, metric records, certificates, counterexamples, cost breakdown, uncertainty, gate status and reviewer. Preserve failed runs. Evidence reuse must be marked and must not be counted as independent replication.

## 7. Proposed implementation organization

Under `implementation/`, create modules only when work begins: `data-model`, `vip-extraction`, `event-encoding`, `sequence-search`, `filler-qualification`, `reference-transform`, `anchor-framing`, `geometric-filtering`, `structural-matching`, `market-evaluation`, `differential-trees`, `mountain-echo`, `control-plane`, `benchmarks`, and `tests`. These names are planned responsibilities, not existing directories. A small reference implementation may initially use one language and fewer packages. Split modules when independent contracts and tests justify it.

Use the six registries as versioned inputs, not as proof of active methods. All proposed methods require qualification before promotion. Store run outputs separately from canonical fixtures; do not overwrite expected values to make a failing test pass. Prefer append-only evidence and explicit migrations.

## 8. Relay and growth strategy

RP-001 and RP-002 support MVP-1; RP-003 supports MVP-2; RP-004 provides the reference matcher and MVP-3; RP-005 supports scaling and reuse in MVP-5; RP-006 supports MVP-4 market validation and subsequent pattern discovery. These are proposed work packages, not completed projects. Their dependency graph is not a strict calendar: reference matching and market data audit can begin early.

On failure, localize the earliest divergent responsibility, preserve the minimal counterexample, identify affected contracts and route to the corresponding OR record. Propose a bounded revision, execute a controlled comparison, then independently requalify. Keep the parent method and its evidence available. A new method may be inherited only within its qualified scope. A rejected proposal remains a research resource, not an active method.

Future PL-GMI and HACI-CL research can inherit qualified interfaces and evidence packages, but neither economic principle learning nor collective intelligence scaling is established by the initial curve matcher.

## 9. Reference arithmetic smoke test

The following standalone Python snippet checks selected canonical relationships. It is not an implementation of the pipeline or a benchmark result.

```python
from fractions import Fraction as F
T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
def H(a): return F(a[-1]) - F(sum(a),len(a))
def delta(a): return [x-a[-1] for x in a]
r = [b-a for a,b in zip(delta(T),delta(B))]
e = F(sum(map(abs,r)),len(r))
L = F(abs(sum(r[:2]))+abs(sum(r[2:])),len(r))
assert H(T)==H(B)==F(22,3)
assert H([x+20 for x in T])==H(T)
assert H([2*x for x in T])==2*H(T)
assert abs(H(T)-H(B))<=L<=e==F(2,3)
assert 1-F(3,5)*e/2==F(4,5)
assert F(14+7+7,32)==F(7,8)
assert F(12,100)-F(-4,100)==F(16,100)
print('Selected roadmap arithmetic checks passed')
```

## 10. Initial status and guiding principle

All six generations are PLANNED at v0.1.0. No runtime, resource estimate, delivery date or market result is asserted. Assign owners, resources and schedules after implementation scope and data access are established. The first practical milestone is a reproducible exhaustive reference with immutable canonical evidence; optimization follows, not precedes, this foundation.

> Build the smallest runnable intelligence, qualify its evidence independently, preserve its residuals, and let the next generation inherit only what has earned its scope.
