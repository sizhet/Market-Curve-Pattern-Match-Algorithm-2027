# Testable Hypotheses — MCPMA-2027

**Version:** v0.1.0  
**Status:** Proposed research protocol; no empirical results claimed  
**Scope:** Market Curve Pattern Matching Algorithm 2027

## 1. Research purpose

This document converts the [claims ledger](CLAIMS-AND-EVIDENCE.md) into falsifiable experimental tasks. Mathematical identities require proof and implementation checks, not statistical confirmation. Conditional guarantees require their assumptions to be verified for every execution. Empirical advantages require independent comparisons. A synthetic fixture establishes neither market predictability nor production readiness.

The numerical acceptance targets below are proposed engineering design choices, not measured results or optimized market settings. Freeze them before collecting confirmatory results. If revised, create a new protocol revision and reserve fresh test evidence.

## 2. Common experimental contract

- **Track A — correctness:** exact rational fixtures, exhaustive small cases, property tests, boundary equality, malformed input and missing evidence. Any certified false exclusion is a blocking defect.
- **Track B — computational economics:** compare identical candidate universes, output contracts, hardware, concurrency and resource budgets. Include preparation, index construction, maintenance, I/O, memory and validation costs; report cold and warm runs separately.
- **Track C — empirical markets:** point-in-time universe, corporate-action policy, executable entry, transaction costs, outcome maturity, chronological development/validation/test partitions, purging and embargo. No future information or test-driven tuning.
- **Track D — growing intelligence:** equal proposal budgets, frozen independent validation, provenance, complexity penalties, method lineage and human authorization. Reused evidence is not independent evidence.

Use [metric definitions](../registry/METRIC-REGISTRY.json), [canonical fixtures](../registry/CANONICAL-EXAMPLE-DATA.json), and [default settings](../registry/CONTROL-PLANE-DEFAULTS.json). Canonical fixtures are development checks only. Generate new randomized cases using recorded seeds; reserve disjoint seeds and curve families for testing. For real markets, freeze data snapshots and record availability timestamps.

For each comparison record the unit of analysis, paired baseline, primary endpoint, minimum meaningful effect, sample size/power plan, uncertainty method and multiplicity family before testing. Use paired workload repetitions for runtime and dependence-aware block or cluster resampling for overlapping market windows. Report effect sizes and intervals, not just p-values. A suggested confirmatory familywise alpha is 0.05; use Holm adjustment for prespecified comparisons. Inadequate power or missing evidence yields INCONCLUSIVE, not PASS. Do not interpret a failed superiority test as equivalence.

## 3. Hypothesis register

### TH-001 — Cascade economics

**Status:** PROPOSED. **Claim references:** CE-01, CE-14, CE-15. **Development fixture:** [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Exhaustive fine matching over the identical window universe.

**Experimental variables:** Enable phases 1 and 2 separately and jointly; sweep window count and pattern count.

**Metrics:** `localization-recall`, `recognition-recall`, `total-cost`.

**Acceptance gate:** Exact-mode accepted pair sets equal; median end-to-end cost at least 20% lower.

**Failure or falsification condition:** Any lost reference match in exact mode, or cost advantage fails on held-out workloads. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Inspect first divergent phase; separate index build from query cost.

### TH-002 — Event language localization

**Status:** PROPOSED. **Claim references:** CE-02, CE-03. **Development fixture:** [EX-002](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Direct sliding-window token comparison.

**Experimental variables:** Compare indexed P/V/C/F search and deterministic merge; vary vocabulary, sequence length and selectivity.

**Metrics:** `localization-recall`, `localization-precision`, `wall-clock-latency`.

**Acceptance gate:** Identical candidate sets under exact token contract; at least 20% lower amortized latency.

**Failure or falsification condition:** Mismatch or no amortized advantage. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Inspect token boundaries, overlap policy and index coverage.

### TH-003 — Dynamic filler qualification

**Status:** PROPOSED. **Claim references:** CE-04. **Development fixture:** [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Strict P/V search and bounded edit-distance search.

**Experimental variables:** Inject weak VIP pairs; vary prominence, protected roles and filler budgets.

**Metrics:** `localization-recall`, `candidate-expansion`, `total-cost`.

**Acceptance gate:** At least 5 percentage points recall gain over strict search with candidate count at most twice strict count; report DP comparison.

**Failure or falsification condition:** Gain below target or protected anchor lost. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Route to extraction or joint projection validator; preserve original evidence.

### TH-004 — Progressive reference formation

**Status:** PROPOSED. **Claim references:** CE-05, CE-06. **Development fixture:** [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Eager anchor-frame computation for every eligible window.

**Experimental variables:** Compare lazy anchor qualification and eager frames; vary anchor ambiguity and candidate selectivity.

**Metrics:** `total-cost`, `recognition-recall`, `reuse-consistency`.

**Acceptance gate:** Identical qualified frames and final decisions; at least 20% lower total cost.

**Failure or falsification condition:** Reference mismatch or no cost gain. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Check membership, cutoff and reference revision.

### TH-005 — Half-Magnitude filtering

**Status:** PROPOSED. **Claim references:** CE-07, CE-08, CE-09. **Development fixture:** [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** No geometric prefilter; exhaustive fixed-correspondence scoring.

**Experimental variables:** Compare certified two-gate filter and shadow heuristic; vary tolerance, scale and collision rate.

**Metrics:** `false-rejection-rate`, `certified-exclusion-rate`, `fine-call-reduction`.

**Acceptance gate:** Zero certified false exclusions; at least 15% fewer fine calls on designated workload.

**Failure or falsification condition:** Any certified false exclusion or insufficient call reduction. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Retain counterexample; invalidate certificate and check assumptions.

### TH-006 — Complementary split-frame bounds

**Status:** PROPOSED. **Claim references:** CE-10. **Development fixture:** [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Whole-frame H bound only.

**Experimental variables:** Compare fixed partitions, including singleton limit; freeze partitions before test.

**Metrics:** `split-frame-bound`, `false-rejection-rate`, `total-cost`.

**Acceptance gate:** Bounds never exceed full MAE; at least 10% lower total cost than H-only on collision-rich held-out workload.

**Failure or falsification condition:** Bound violation or no cost benefit. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Check correspondence and partition; retire unhelpful descriptor.

### TH-007 — Missing VIP routing

**Status:** PROPOSED. **Claim references:** CE-11, CE-12, CE-13, CE-27. **Development fixture:** [EX-006](../examples/EX-006-Triggering-Anchor-and-Half-Magnitude-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Global bounded alignment and no-recovery baseline.

**Experimental variables:** Inject observation gaps, recognition misses, perspective misses and structural absence separately; vary severity.

**Metrics:** `recognition-recall`, `evidence-coverage`, `total-cost`.

**Acceptance gate:** No unsupported certified exclusion; at least 20% lower cost than global recovery at recall within 1 percentage point.

**Failure or falsification condition:** False exclusion or quality/cost target fails. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Retain unresolved evidence; diagnose type and route locally.

### TH-008 — Structural scoring tree

**Status:** PROPOSED. **Claim references:** CE-09, CE-13, CE-14. **Development fixture:** [EX-008](../examples/EX-008-Pairwise-Scoring-Tree-Fine-Matching-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Aligned MAE and bounded DTW with matched tuning budget.

**Experimental variables:** Compare fixed tree and learned weights; vary shape, timing, missingness and noise.

**Metrics:** `recognition-f1`, `recognition-precision`, `recognition-recall`.

**Acceptance gate:** Held-out F1 improves at least 0.03 versus strongest tuned baseline; report precision and recall.

**Failure or falsification condition:** No gain or unacceptable recall loss. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Localize node residuals and test ablations.

### TH-009 — Multi-pattern organization

**Status:** PROPOSED. **Claim references:** CE-16, CE-25. **Development fixture:** [EX-010](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Independent per-pattern/per-curve execution.

**Experimental variables:** Compare shared preparation and sparse pair ledger; vary pattern overlap and curve count.

**Metrics:** `pair-coverage`, `total-cost`, `reuse-consistency`.

**Acceptance gate:** Identical pair decisions and coverage; at least 20% lower total cost.

**Failure or falsification condition:** Lost/duplicated pairs or no cost advantage. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Inspect canonical pair identity and shared dependencies.

### TH-010 — Mountain-Echo group exclusion

**Status:** PROPOSED. **Claim references:** CE-17, CE-18. **Development fixture:** [EX-014](../examples/EX-014-Mountain-Echo-Group-Level-Rejection-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Flat exhaustive evaluation and flat H filter.

**Experimental variables:** Compare dual trees and flat filter; vary H separation, group size and unknown frontier.

**Metrics:** `pair-coverage`, `group-pruning-leverage`, `total-cost`.

**Acceptance gate:** Zero invalid certificates; same terminal decisions; at least 20% lower amortized cost on separated workload.

**Failure or falsification condition:** Any unsafe exclusion or cost advantage absent. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Check group enclosure and stale certificates; report adversarial overlap.

### TH-011 — Dependency-aware reuse

**Status:** PROPOSED. **Claim references:** CE-19. **Development fixture:** [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Full recomputation after each update.

**Experimental variables:** Append, correct observations, revise weights and change membership separately.

**Metrics:** `reuse-rate`, `reuse-consistency`, `total-cost`.

**Acceptance gate:** Exact decision agreement after every update; at least 20% lower cumulative cost.

**Failure or falsification condition:** Any stale result or no savings. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Trace dependency closure and invalidate affected revisions.

### TH-012 — Filter ordering learning

**Status:** PROPOSED. **Claim references:** CE-20, CE-24. **Development fixture:** [EX-009](../examples/EX-009-End-to-End-Three-Phase-Search-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Fixed H-first order and best fixed order selected on development.

**Experimental variables:** Vary filter cost, conditional retention and dependencies; learn order only on development.

**Metrics:** `total-cost`, `false-rejection-rate`, `recognition-recall`.

**Acceptance gate:** No decision changes in certified mode; at least 10% lower cost than best fixed order on heterogeneous test.

**Failure or falsification condition:** Coverage loss or no cost improvement. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Re-estimate conditional retention; reject incompatible reorderings.

### TH-013 — Market evaluation separation

**Status:** PROPOSED. **Claim references:** CE-21, CE-22. **Development fixture:** [EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Independent hand-calculated outcome oracle.

**Experimental variables:** Replay decision, entry, horizon and evidence availability; inject missing outcomes and revisions.

**Metrics:** `gross-return`, `mfe`, `mae-market`, `net-return`.

**Acceptance gate:** Exact rational fixture agreement and zero future-evidence violations.

**Failure or falsification condition:** Any lookahead or denominator mismatch. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Quarantine evaluation run and repair temporal contract.

### TH-014 — Conditional market branching

**Status:** PROPOSED. **Claim references:** CE-23, CE-28. **Development fixture:** [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Frozen parent method and matched non-pattern controls.

**Experimental variables:** Learn event-conditioned branches on development; compare locked branches on later test.

**Metrics:** `net-per-opportunity`, `matched-control-lift`, `conditional-lift-contrast`.

**Acceptance gate:** Positive lower confidence bound for net-per-opportunity improvement after multiplicity adjustment; predeclared economic minimum.

**Failure or falsification condition:** Nonpositive bound, insufficient support or unstable sign. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Retain parent; classify context residual without claiming causality.

### TH-015 — Endogenous pattern discovery

**Status:** PROPOSED. **Claim references:** CE-24. **Development fixture:** [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Frozen pattern library with equal exploration budget.

**Experimental variables:** Compare residual-driven proposals against random or clustering proposals; hold out entire curve blocks.

**Metrics:** `recognition-f1`, `complexity-adjusted-gain`, `independent-gain`.

**Acceptance gate:** Positive independent gain after complexity penalty; no loss of protected baseline coverage.

**Failure or falsification condition:** No independent gain or uncontrolled proliferation. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Reject or merge candidate; retain lineage and counterexamples.

### TH-016 — LLM-assisted method distillation

**Status:** PROPOSED. **Claim references:** CE-24, CE-25. **Development fixture:** [EX-007](../examples/EX-007-Half-Magnitude-Collision-and-False-Rejection-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Human-only and unstructured LLM proposal workflows with matched resources.

**Experimental variables:** Compare typed residual packages, proposal diversity and independent qualification.

**Metrics:** `promotion-rate`, `independent-gain`, `distillation-net-savings`.

**Acceptance gate:** Positive independent gain and positive amortized savings at preregistered call volume.

**Failure or falsification condition:** Unsafe promoted method or nonpositive savings. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Archive proposal and failure; revise contract or prompt, not test labels.

### TH-017 — Human-AI collective learning

**Status:** PROPOSED. **Claim references:** CE-26. **Development fixture:** [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Isolated teams and document-only relay with equal task budgets.

**Experimental variables:** Randomize teams to structured relay or controls; vary familiarity separately; deduplicate evidence.

**Metrics:** `independent-gain`, `total-cost`, `reuse-consistency`.

**Acceptance gate:** At least 15% lower cost per independently qualified result without lower blinded quality.

**Failure or falsification condition:** Quality loss, no savings or shared-error amplification. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Audit lineage, permission, shared evidence and reviewer independence.

### TH-018 — General time-series transfer

**Status:** PROPOSED. **Claim references:** CE-27. **Development fixture:** [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** Domain-specific aligned and bounded alignment baselines.

**Experimental variables:** Test separately on sensor and trajectory datasets with missingness and irregular sampling.

**Metrics:** `recognition-f1`, `total-cost`, `evidence-coverage`.

**Acceptance gate:** Within 0.02 F1 of strongest baseline and at least 15% lower cost on each claimed domain.

**Failure or falsification condition:** Any domain fails its declared scope. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Restrict transfer claim; create domain adapter and new qualification.

### TH-019 — Independent market advantage

**Status:** PROPOSED. **Claim references:** CE-28. **Development fixture:** [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Hypothesis:** The proposed mechanism can satisfy the qualification gate below relative to the stated baseline within the frozen scope.

**Baseline:** No-trade, matched controls, simple momentum/reversal and tuned pattern baseline.

**Experimental variables:** Freeze universe, horizon, costs and decision policy; chronological walk-forward and untouched final test.

**Metrics:** `net-per-opportunity`, `trade-coverage`, `matched-control-lift`.

**Acceptance gate:** Positive multiplicity-adjusted lower confidence bound versus strongest eligible baseline and predeclared economic minimum.

**Failure or falsification condition:** Nonpositive bound, insufficient power or failure under realistic costs. A failed engineering target rejects the specified advantage claim for this protocol, not every possible variant.

**Residual routing:** Report null/negative result; no live deployment or test-set retuning.

## 4. Priority and execution dependencies

| Stage | Hypotheses | Gate |
|---|---|---|
| MVP-0/1 | TH-002–003 | Event extraction and localization correctness |
| MVP-2 | TH-004–006 | Reference and certified filtering correctness |
| MVP-3 | TH-007–008, TH-001 | Structural oracle and end-to-end equivalence |
| MVP-4 | TH-009, TH-013–014, TH-019 | Organization and point-in-time market evaluation |
| MVP-5 | TH-010–012, TH-015–018 | Scaling, reuse, learning and transfer |

These are dependencies rather than a promise of implementation dates. TH-019 requires a separately locked empirical protocol even if all preceding engineering tests pass. TH-017 requires consent, access controls and independent blinded review; no private conversations need be published.

## 5. Exact reference checks

The following standard-library example checks selected mathematical relations used by the hypotheses. It is not a search engine or a benchmark.

```python
from fractions import Fraction as F
from itertools import product

def H(y):
    return F(y[-1]) - sum(map(F, y))/len(y)

T = [100,110,103,112,106,115]
B = [100,112,101,112,106,115]
assert H(T) == H(B) == F(22,3)
assert H([2*y for y in T]) == F(44,3)
assert H([y+20 for y in T]) == H(T)
assert H(T[1:])-H(T) == -F(23,15)
for r in product(range(-2,3), repeat=6):
    h = abs(F(sum(r),6))
    split = F(abs(sum(r[:2]))+abs(sum(r[2:])),6)
    mae = F(sum(map(abs,r)),6)
    assert h <= split <= mae
    upper = F(2,5)+F(3,5)*max(0,1-split/2)
    score = F(2,5)+F(3,5)*max(0,1-mae/2)
    assert score <= upper
assert F(99,100)*F(98,100)*F(97,100) == F(470547,500000)
print("Selected mathematical assertions passed")
```

## 6. Experiment record and promotion

Every run should publish a stable hypothesis ID and revision, claim IDs, data and split digests, code and settings digests, method and perspective revisions, seed, resource budget, baseline identity, eligible and missing counts, primary and secondary metric records, uncertainty intervals, counterexamples, and reviewer identity or role. Keep execution status separate from qualification status.

Allowed conclusions: SUPPORTED_WITHIN_SCOPE, NOT_SUPPORTED, INCONCLUSIVE, INVALID_PROTOCOL. Preserve negative results. A new method remains PROPOSED until development qualification, independent validation and authorized promotion. A change in scoring weights, reference, membership or data availability may invalidate earlier certificates; follow SPEC-014 and dependency-aware reuse rules.

## 7. Relay and open research

Send failed cases to [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md) with the smallest reproducible counterexample and affected contract. Record qualified findings in the claims ledger without erasing earlier revisions. The planned [benchmark design](BENCHMARK-DESIGN-AND-METRICS.md), [market validation protocol](MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md), and [MVP roadmap](MVP-VALIDATION-ROADMAP.md) will refine execution details. No empirical claim is promoted by this document alone.

The goal is not to maximize the number of supported hypotheses, but to discover where specialized computational responsibilities, their organization and their evolution deliver reproducible comparative advantages.
