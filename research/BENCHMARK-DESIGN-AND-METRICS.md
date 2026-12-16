# Benchmark Design and Metrics

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Release:** v0.1.0  
**Status:** Proposed experimental protocol; no measured performance or market advantage is asserted.

## 1. Purpose and evidence boundaries

The benchmark is designed to localize comparative advantage to a computational responsibility, not merely rank whole systems. Separate mathematical correctness, implementation correctness, computational economics and empirical market usefulness. A synthetic fixture is a regression test, not evidence of predictive power. A structural oracle establishes agreement with a declared predicate, not independent semantic truth.

Companion documents: [claims](CLAIMS-AND-EVIDENCE.md), [hypotheses](TESTABLE-HYPOTHESES.md), [baselines](BASELINES-AND-RELATED-WORK.md), [metric registry](../registry/METRIC-REGISTRY.json), [fixtures](../registry/CANONICAL-EXAMPLE-DATA.json), [control defaults](../registry/CONTROL-PLANE-DEFAULTS.json). The planned market protocol and roadmap refine this design without silently changing frozen experiments.

## 2. Benchmark families and comparison contracts

| Family | Question | Reference | Primary gate |
|---|---|---|---|
| A | Is the computation correct? | Exact arithmetic, exhaustive predicate, independent labels | No invalid certificate; correct decisions and explicit unresolved evidence |
| B | Is it cheaper at equivalent quality? | Matched workloads and competitive implementations | Same output in exact mode, or preregistered quality margin; lower full cost |
| C | Does it have independent market usefulness? | Point-in-time replay and locked reference policies | Positive economic and statistical advantage on independent data |
| D (exploratory extension) | Can method and collaborative intelligence grow? | Equal-budget fixed methods and independent teams | Independent qualification and lifecycle cost advantage |

D supplements rather than replaces A/B/C. For exact comparisons freeze the universe, predicate, normalization, correspondence, missingness, threshold, overlap and availability rules. For different predicates use independent labels, equal tuning budgets and quality-cost frontiers; do not demand that DTW reproduce a different score. Nearest-neighbor retrieval is not an all-occurrence range join. Distinguish native algorithm results from adapters and count adapter costs. Report unsupported tasks as NOT_APPLICABLE rather than assigning a loss.

## 3. Workload construction

### A: correctness and stress

Run FIX-001 through FIX-016 as development regression checks. Generate independent seeded families of curves, with exact planted occurrence identities and separately labeled distractors. Include translation, positive scaling, time stretching, noise, plateaus, cliff intervals, weak VIP insertion, observation gaps, recognition misses, perspective changes, structural absence, ambiguous anchors, threshold equality, overlapping occurrences and descriptor collisions. Keep event and manually designated frame membership distinct. Test constant curves, empty frames, missing anchors, zero denominators and incompatible units. For general unaligned sequences distinguish L1, L2 and L3; never inherit L1 certificates without proof.

Suggested development grid: lengths 6, 16, 64, 256; noise relative to amplitude 0, 0.01, 0.05, 0.2; missing fraction 0, 0.01, 0.1, 0.3; weak insertion counts 0, 1, 2, 4. These are proposed design levels, not observations. Use separate random seeds and entire generator families for holdout; publish generator revision and seeds. Stratify positive and negative cases; include adversarial collisions and report strata rather than averaging away failures. For floating point certificates use outward rounding or exact rational reference and test values immediately on both sides of the boundary.

### B: scale and economics

Use candidate counts 10^3, 10^4, 10^5, 10^6 and target counts 1, 10, 100, 1000 as a proposed staged grid; cap by resources and report incomplete cells. Vary curve count, event density, pattern overlap, candidate retention, descriptor collision, group separation, missing frontier, query reuse count and update fraction. Include both favorable separated groups and adversarial overlapping groups where tree pruning may offer no benefit. Run cold build, warm query, append, historical correction, membership change, settings revision and mixed update workloads. Use the same input snapshot and pair keys for every arm. Separate index build, maintenance, query, materialization, output, validation and storage cost. Include single-query and amortized regimes; no universal subquadratic claim.

### C: market data

Use licensed point-in-time price and event histories with recorded source, instrument universe, delistings, corporate actions, trading calendars, liquidity and availability timestamps. Freeze sampling, price adjustment, pattern extraction and outcome horizon before final test. Split chronologically by development, validation and untouched test; purge overlapping outcome windows and apply an embargo chosen before testing. Use rolling replay with only matured training outcomes. Distinguish anchor, confirmation, decision, executable entry and outcome availability. Missing outcomes remain unresolved. Include spread, fees, slippage, turnover, liquidity and exposure constraints. Compare no-trade, matched controls, simple momentum/reversal and eligible tuned pattern policies. Report net per eligible opportunity as well as per trade, coverage and uncertainty; no causal interpretation of event-conditioned associations.

### D: learning and transfer

Freeze proposal, execution and independent validation roles. Compare equal proposal budgets, compute, human time and information access. Reserve exploration capacity and independent test tasks. Record failed proposals, duplicated evidence, reviewer independence, method lineage and qualification scope. For human-AI experiments obtain consent and use blinded assessment; do not require publication of private conversations. For sensor/trajectory transfer report each domain separately and preserve domain-specific observation semantics.

## 4. Hypothesis-to-experiment traceability

The table imports the existing hypothesis gates verbatim from the hypothesis register. Baseline and ablation assignments are proposed experimental mappings, not evidence of completed runs. D is the exploratory learning extension.

| Family | Hypothesis | Baselines | Ablations | Acceptance gate | Registered metrics |
|---|---|---|---|---|---|
| A/B | TH-001: Cascade economics | BL-001 | AB-01, AB-02, AB-04 | Exact-mode accepted pair sets equal; median end-to-end cost at least 20% lower. | `localization-recall`, `recognition-recall`, `total-cost`. |
| A/B | TH-002: Event language localization | BL-006, BL-005 | AB-02 | Identical candidate sets under exact token contract; at least 20% lower amortized latency. | `localization-recall`, `localization-precision`, `wall-clock-latency`. |
| A/B | TH-003: Dynamic filler qualification | BL-008, BL-006 | AB-03 | At least 5 percentage points recall gain over strict search with candidate count at most twice strict count; report DP comparison. | `localization-recall`, `candidate-expansion`, `total-cost`. |
| A/B | TH-004: Progressive reference formation | BL-001 | AB-01 | Identical qualified frames and final decisions; at least 20% lower total cost. | `total-cost`, `recognition-recall`, `reuse-consistency`. |
| A/B | TH-005: Half-Magnitude filtering | BL-001, BL-002 | AB-04 | Zero certified false exclusions; at least 15% fewer fine calls on designated workload. | `false-rejection-rate`, `certified-exclusion-rate`, `fine-call-reduction`. |
| A/B | TH-006: Complementary split-frame bounds | BL-009, BL-001 | AB-04 | Bounds never exceed full MAE; at least 10% lower total cost than H-only on collision-rich held-out workload. | `split-frame-bound`, `false-rejection-rate`, `total-cost`. |
| A/B | TH-007: Missing VIP routing | BL-003, BL-008 | AB-03 | No unsupported certified exclusion; at least 20% lower cost than global recovery at recall within 1 percentage point. | `recognition-recall`, `evidence-coverage`, `total-cost`. |
| A | TH-008: Structural scoring tree | BL-002, BL-003, BL-011 | AB-05 | Held-out F1 improves at least 0.03 versus strongest tuned baseline; report precision and recall. | `recognition-f1`, `recognition-precision`, `recognition-recall`. |
| A/B | TH-009: Multi-pattern organization | BL-001, BL-010 | AB-07 | Identical pair decisions and coverage; at least 20% lower total cost. | `pair-coverage`, `total-cost`, `reuse-consistency`. |
| A/B | TH-010: Mountain-Echo group exclusion | BL-009 | AB-06 | Zero invalid certificates; same terminal decisions; at least 20% lower amortized cost on separated workload. | `pair-coverage`, `group-pruning-leverage`, `total-cost`. |
| A/B | TH-011: Dependency-aware reuse | BL-010 | AB-07 | Exact decision agreement after every update; at least 20% lower cumulative cost. | `reuse-rate`, `reuse-consistency`, `total-cost`. |
| A/B | TH-012: Filter ordering learning | BL-013 | AB-08 | No decision changes in certified mode; at least 10% lower cost than best fixed order on heterogeneous test. | `total-cost`, `false-rejection-rate`, `recognition-recall`. |
| A/C | TH-013: Market evaluation separation | BL-012 | — | Exact rational fixture agreement and zero future-evidence violations. | `gross-return`, `mfe`, `mae-market`, `net-return`. |
| C | TH-014: Conditional market branching | BL-012 | AB-09 | Positive lower confidence bound for net-per-opportunity improvement after multiplicity adjustment; predeclared economic minimum. | `net-per-opportunity`, `matched-control-lift`, `conditional-lift-contrast`. |
| A/B | TH-015: Endogenous pattern discovery | BL-007, BL-013 | AB-08 | Positive independent gain after complexity penalty; no loss of protected baseline coverage. | `recognition-f1`, `complexity-adjusted-gain`, `independent-gain`. |
| B/D | TH-016: LLM-assisted method distillation | BL-013, BL-014 | AB-08 | Positive independent gain and positive amortized savings at preregistered call volume. | `promotion-rate`, `independent-gain`, `distillation-net-savings`. |
| D | TH-017: Human-AI collective learning | BL-014 | — | At least 15% lower cost per independently qualified result without lower blinded quality. | `independent-gain`, `total-cost`, `reuse-consistency`. |
| A/B | TH-018: General time-series transfer | BL-002, BL-003, BL-008 | AB-03 | Within 0.02 F1 of strongest baseline and at least 15% lower cost on each claimed domain. | `recognition-f1`, `total-cost`, `evidence-coverage`. |
| C | TH-019: Independent market advantage | BL-012, BL-011 | AB-09 | Positive multiplicity-adjusted lower confidence bound versus strongest eligible baseline and predeclared economic minimum. | `net-per-opportunity`, `trade-coverage`, `matched-control-lift`. |

## 5. Execution matrix and ablation discipline

Use all fourteen BL identifiers from the companion baseline register. First run BL-001 as the exhaustive contract oracle. BL-002–007 establish competitive numeric, symbolic and motif retrieval alternatives. BL-008 addresses dynamic filler and alignment; BL-009 isolates tree organization; BL-010 isolates historical reuse. BL-011/012 address independent market recognition and policy evaluation; BL-013/014 address learning and collaboration. Record implementation version, optimization level, threads, hardware, memory cap and tuning effort. A missing implementation is a blocker, not a zero-cost baseline.

| Ablation | Intervention | Diagnostic question |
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

Change one factor at a time, then test preregistered interactions (event localization × H filtering; grouping × reuse; filler × alignment). Removing a stage must not silently redefine the reference predicate. If a change alters the predicate, use independent labels and report it as a quality comparison. Use the same candidate universe and seeds for paired arms. Log all attempted configurations, including failures.

## 6. Metric contracts

The registry is authoritative for the 46 metric definitions; the following inventory prevents silent omission. Ratios are fractions internally. Report percentage points only for differences in percentage-valued quantities. Undefined denominators produce null with reason. Pool counts before ratios unless a macro-average is explicitly chosen. Never treat unresolved evidence as a negative or a zero return.

| Category | Metric ID | Unit | Definition |
|---|---|---|---|
| localization | localization-recall | ratio | \|G ∩ L\| / \|G\| |
| localization | localization-precision | ratio | \|G ∩ L\| / \|L\| |
| localization | candidate-retention | ratio | N_forward / N_input |
| localization | candidate-expansion | ratio | N_variant / N_baseline |
| filtering | half-magnitude | price units | y_anchor - sum(y_i)/n |
| filtering | half-magnitude-distance | price units | abs(H_T-H_C) |
| filtering | false-rejection-rate | ratio | \|G ∩ R\| / \|G\| |
| filtering | rejection-rate | ratio | N_rejected / N_input |
| filtering | certified-exclusion-rate | ratio | N_valid_certificate_pairs / N_input |
| filtering | split-frame-bound | price units | sum_b abs(sum_{i in b} residual_i)/n |
| structural_matching | pairwise-mae | price units | sum_i abs(D_C_i-D_T_i)/n |
| structural_matching | geometry-score | ratio | max(0,1-MAE/sY) |
| structural_matching | root-similarity | ratio | sum_j w_j*q_j |
| structural_matching | score-upper-bound | ratio | 1-wG+wG*max(0,1-L/sY) |
| structural_matching | evidence-coverage | ratio | sum_{j observed} w_j |
| structural_matching | recognition-precision | ratio | TP/(TP+FP) |
| structural_matching | recognition-recall | ratio | TP/(TP+FN) |
| structural_matching | recognition-f1 | ratio | 2*TP/(2*TP+FP+FN) |
| market_impact | gross-return | ratio | s*(p_h/p_0-1) |
| market_impact | mfe | ratio | max(0,max_j s*(p_j/p_0-1)) |
| market_impact | mae-market | ratio | max(0,max_j -s*(p_j/p_0-1)) |
| market_impact | time-to-mfe | bars | min{j:G_j=MFE}, including j=0 |
| market_impact | positive-persistence | ratio | count(j=1..h:G_j>0)/h |
| market_impact | directional-excess | ratio | s*(p_h/p_0-1-B_h) |
| market_impact | net-return | ratio | gross_return - total_cost_fraction |
| market_effectiveness | gross-hit-rate | ratio | count(gross_return>0)/N_trades |
| market_effectiveness | mean-net-return | ratio | sum(net_return)/N_trades |
| market_effectiveness | net-per-opportunity | ratio | sum(net_return for executed trades)/N_eligible |
| market_effectiveness | trade-coverage | ratio | N_executed/N_eligible |
| market_effectiveness | profit-factor | ratio | sum(max(G,0))/sum(max(-G,0)) |
| market_effectiveness | matched-control-lift | ratio | mean(pattern outcome)-mean(matched control outcome) |
| market_effectiveness | conditional-lift-contrast | ratio | lift_E-lift_N |
| organization | pair-coverage | ratio | (N_evaluated_pass+N_evaluated_reject+N_certified_excluded)/N_universe |
| organization | unresolved-rate | ratio | N_unresolved/N_universe |
| organization | group-pruning-leverage | pairs/certificate | N_distinct_certified_pairs/N_certificates |
| computational_economics | total-cost | declared cost units | sum(stage costs)+index_build+maintenance+validation+coordination |
| computational_economics | cost-reduction | ratio | 1-C_new/C_baseline |
| computational_economics | fine-call-reduction | ratio | 1-N_fine_new/N_fine_baseline |
| computational_economics | wall-clock-latency | seconds | finish_time-start_time |
| historical_reuse | reuse-rate | ratio | N_reused_valid/N_required |
| historical_reuse | recomputation-rate | ratio | N_recomputed/N_required |
| historical_reuse | reuse-consistency | ratio | N_equal_to_fresh/N_compared |
| method_learning | complexity-adjusted-gain | declared loss units | L_parent-L_child-lambda*delta_K |
| method_learning | independent-gain | declared loss units | loss_baseline-loss_candidate |
| method_learning | promotion-rate | ratio | N_independently_qualified/N_proposals_evaluated |
| method_learning | distillation-net-savings | declared cost units | N*(c0-c1)-(P+V+M) |

### 6.1 Coverage and correctness

For a fixed pair universe U, retain disjoint terminal states: evaluated pass, evaluated reject, certified excluded, heuristic excluded, unresolved and unvisited. Exact completeness requires all pairs to have valid terminal decisions, not merely a high coverage percentage. Keep oracle agreement distinct from recognition precision/recall against independent labels. For filtering, report false rejection among reference positives entering the filter and also end-to-end lost positives. Conditional recall factors multiply only when denominators are nested and compatible. A zero observed false-exclusion count does not prove safety beyond the mathematical contract.

### 6.2 Computational economics

For a simplified cascade, C = N c1 + N r1 c2 + N r1 r2 c3, where r2 is conditional retention among phase-1 survivors. This is an operation-cost model, not elapsed time. Full cost includes preparation, index maintenance, memory/storage, communication, output, validation and retries. Report stage calls, CPU time, wall-clock latency, peak memory, bytes read/written and resource failures as supplemental telemetry. Do not add unlike units without a declared conversion. Compare amortized cost over a declared query/update horizon; report break-even volume. For reuse, verify each reused result against full recomputation on the same revision; distinguish exact reuse, conditional reuse, guidance and invalid reuse.

### 6.3 Market and learning metrics

Keep morphology MAE separate from market adverse excursion. Report gross and net returns, direction, horizon, benchmark, trade coverage and missing outcome counts. Abstention contributes zero to net-per-opportunity only under an explicit eligible-opportunity contract, not to per-trade returns. Report uncertainty for matched-control lift and conditional contrasts. For method learning, count proposal, verification, maintenance and failed exploration costs; do not optimize promotion rate in isolation. A method that changes score weights must requalify dependent bounds and certificates.

## 7. Statistical and operational protocol

Before execution, freeze a manifest with primary endpoint, minimum meaningful effect, quality margin, workload strata, sample size/power plan, seeds, baseline tuning budget, multiplicity family and stopping rule. Existing numerical gates in Section 4 are proposed targets; any revision must be made before holdout access and versioned. Use paired repeated workloads for runtime; a proposed pilot uses five warmups and ten measured repetitions, then adjusts sample size from pilot variance before confirmatory testing. Randomize execution order and isolate competing processes. Report median, tail latency and paired confidence intervals. Use cluster/block resampling for correlated curves and overlapping market windows; choose blocks on development data. For confirmatory comparisons use the prespecified familywise alpha (suggested 0.05) and Holm adjustment where appropriate. Noninferiority requires a prespecified margin and suitable interval, not a nonsignificant superiority test. Inadequate power, missing baselines or incomplete coverage yields INCONCLUSIVE. Safety violations fail immediately and trigger certificate quarantine.

## 8. Reproducible run record

```json
{
  "run_id": null,
  "status": "PROPOSED",
  "hypothesis_id": "TH-001",
  "baseline_ids": ["BL-001"],
  "ablation_ids": ["AB-01"],
  "dataset_digest": null,
  "generator_revision": null,
  "seed": null,
  "partition": null,
  "contract_digest": null,
  "method_revisions": [],
  "perspective_revisions": [],
  "settings_snapshot_ref": null,
  "environment_ref": null,
  "pair_ledger_ref": null,
  "metric_records": [],
  "raw_measurements_ref": null,
  "failure_records": [],
  "independent_review_ref": null
}
```

Store raw measurements separately from summaries. Each metric record follows the registry template, including numerator, denominator, coverage, uncertainty and provenance. Archive baseline code/configuration, hardware, dependency versions, data permissions and logs. Proposed future output layout: `benchmarks/manifests/`, `benchmarks/runs/`, `benchmarks/reports/`, `benchmarks/counterexamples/`. These paths are plans, not existing implementation assets.

## 9. Reference arithmetic smoke test

The following standalone Python code checks selected canonical relations and illustrative cost arithmetic. It does not execute the search engine, measure runtime or backtest a market strategy.

```python
from fractions import Fraction as F
T = [100, 110, 103, 112, 106, 115]
B = [100, 112, 101, 112, 106, 115]
C = [2*x for x in T]
def H(v):
    return F(v[-1]) - F(sum(v), len(v))
def residual(t, c):
    return [(y-c[-1])-(x-t[-1]) for x,y in zip(t,c)]
r = residual(T,B)
mae = F(sum(map(abs,r)),len(r))
split = F(sum(abs(sum(r[i] for i in g)) for g in [[0,1],[2,3,4,5]]),len(r))
assert H(T) == H(B) == F(22,3)
assert abs(H(T)-H(B)) <= split == mae == F(2,3)
assert 1-F(3,5)*min(F(1),mae/2) == F(4,5)
assert abs(H(T)-H(C)) > 2
assert 1-F(3,5)*min(F(1),abs(H(T)-H(C))/2) == F(2,5)
assert F(99,100)*F(98,100)*F(97,100) == F(470547,500000)
N=1_000_000
cascade=N+50_000*8+10_000*100
assert cascade == 2_400_000
assert 1-F(cascade,N*100) == F(122,125)
assert F(28,32)==F(7,8) and F(8,10)==F(4,5)
print('Selected benchmark arithmetic checks passed')
```

The cost example assumes one million initial windows, 50,000 localized windows and 10,000 fine calls, with illustrative costs 1, 8 and 100. Its 97.6% modeled reduction excludes build and maintenance and is not a measured speedup.

## 10. Qualification, residual routing and relay

Execute in dependency order: fixture and oracle correctness; localization; certified framing/filtering; structural scoring; end-to-end equivalence; multi-pattern organization; market replay; scaling/reuse; learning and transfer. Market effectiveness requires its own independent gate regardless of engineering success. Classify each experiment as SUPPORTED_WITHIN_SCOPE, NOT_SUPPORTED_WITHIN_SCOPE, INCONCLUSIVE or INVALID_RUN. Archive negative results. Route first divergence to extraction, reference formation, correspondence, scoring, certificate construction, dependency invalidation or evaluation as appropriate. A failed market hypothesis is not a reason to tune the final test. A failed efficiency hypothesis may motivate a new method or narrower applicability contract. Promote only after independent qualification and explicit authorization.

**Research principle:** Measure each responsibility independently, preserve end-to-end quality, and learn organizational advantage from qualified comparative evidence.
