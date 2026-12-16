# Market Validation and Backtest Protocol

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Release:** v0.1.0  
**Status:** Proposed research protocol; synthetic regression evidence only; no empirical market qualification.

## 1. Purpose and evidence boundaries

Benchmark C tests whether structurally recognized occurrences provide independently reproducible market information and economically useful decisions. It does not assume that similar curves have similar futures. Benchmark A establishes computational correctness; Benchmark B measures quality-constrained computational economics. Neither substitutes for Benchmark C.

The protocol operationalizes CE-21–23 and CE-28, TH-013, TH-014 and TH-019 in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). It follows [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md) and [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

Separate four responsibilities: recognition (morphological qualification), descriptive impact (subsequent observations), predictive validation (conditional distributions relative to controls), and execution/economic validation (feasible decisions net of costs). An unfavorable outcome never erases a valid morphological occurrence. A favorable outcome never retroactively raises its similarity score. An association is not evidence of causal intervention.

## 2. Freeze the experiment before execution

The investigator SHALL publish or archive an immutable manifest before opening held-out outcomes. A proposed default is not a calibrated production parameter. Unresolved required parameters block execution rather than silently taking arbitrary values.

| Manifest component | Required content |
|---|---|
| Identity | Run ID, code commit, data snapshot and digest, environment, seeds, investigator and independent reviewer |
| Universe | Instruments, listing and delisting history, eligibility at decision, venue, currency, session and calendar |
| Recognition | Pattern revisions, method and Perspective revisions, resolved Control Plane digest, alignment and occurrence deduplication rules |
| Timing | Sampling, confirmation, compute latency, decision schedule, entry rule, horizon, label maturity and cutoff |
| Context | Event taxonomy, publication-time policy, N/E/U definitions, matching covariates and branch eligibility |
| Decision | Direction, abstention, position size, overlap policy, risk limits, order type and fill rules |
| Costs | Fees, spread, slippage, impact, borrow and financing assumptions; sensitivity grid |
| Validation | Development/validation/test boundaries, purge and embargo, baseline family, primary metric, economic minimum, power, inference and multiplicity plan |
| Governance | Authorized learning inputs, trial ledger, promotion gate, failure and residual routing |

Use the six machine-readable registries as versioned design resources. PC-001 is a synthetic structural fixture contract, not a market strategy. Real-market horizons, budgets and cost parameters must be explicitly resolved. Record changes as new experiments, never overwrite an earlier manifest.

## 3. Point-in-time evidence and data quality

Each observation carries instrument ID, event time, available_at, source, revision, value, unit and quality status. Reconstruct the latest revision actually available at the requested cutoff. Do not use a corrected historical series as though the correction had been available originally. Store original prices and separately qualified adjustment factors. Corporate actions, splits, dividends, delistings, symbol changes and currency conversions require consistent point-in-time treatment. Total-return and price-return conventions must not be mixed.

Use historical membership rather than today's surviving instruments. Document missing securities, stale quotes, halts, gaps, duplicate timestamps, time zones, session boundaries and feed outages. A gap is not a zero return. Do not bridge an unqualified gap with interpolation. Retain rejected and unresolved records in a coverage ledger. Data access and licensing must permit reproducibility or an independently auditable reconstruction.

For occurrence anchor, confirmation, decision, entry and horizon times require:

`t_anchor <= t_confirmation <= t_decision <= t_entry <= t_horizon`.

Every decision feature must satisfy `available_at <= t_decision`; every fitting label must satisfy `outcome_available_at <= fit_cutoff`. A peak or valley needing right-hand support is not confirmed at its extremum time. Smoothing, normalization, threshold fitting and event qualification must respect the same cutoff. Retrospective anchor selection is allowed for descriptive studies only when labeled as such. Same-timestamp execution requires explicit ordering and a demonstrably executable quote; otherwise use the next eligible quote after decision and latency.

## 4. Historical replay and FIU boundaries

1. Replay FIU reconstructs an as-of snapshot, including the historical universe and event calendar.
2. Recognition FIU executes the frozen three-phase pipeline; emits occurrence identity, anchor hypothesis/qualification, score, correspondence, residual, coverage and availability.
3. Context FIU classifies only available evidence; preserves unknown context.
4. Decision FIU maps qualified occurrences to long, short or abstain under a frozen policy.
5. Execution FIU simulates eligible orders, fills, partial fills, rejected orders and costs; it cannot see future outcome labels.
6. Outcome FIU measures the mature horizon and emits Outcome CCC with maturity and missingness.
7. Validation FIU evaluates frozen methods and controls; Learning FIU receives only authorized development residuals.

Keep immutable recognition, decision, fill and outcome records linked by IDs. Deduplicate overlapping search windows representing the same occurrence according to a predeclared anchor/support rule. Retain separate target identities when multiple patterns match the same window, but avoid counting the same economic exposure as independent evidence. Define whether concurrent signals are ignored, combined or allocated capital. Report both occurrence-level and portfolio-level results when applicable.

## 5. Outcome and execution contracts

For entry price p0 > 0, horizon h > 0 trading bars, direction s in {-1,+1}, define R_j = p_j/p0 - 1 and G_j = s R_j. Gross directional return is G_h. MFE = max(0,max_j G_j), market MAE = max(0,max_j(-G_j)), with j=1..h. Time to MFE is the earliest attaining index including entry at j=0. Positive persistence is count(G_j>0)/h. Close-observed excursions are not intrabar excursions. Directional benchmark excess is s(R_h-B_h), with B_h aligned in time, currency and return convention.

For the simplified equal-notional fixture, net return is G_h minus round-trip cost as a fraction of entry notional. Real execution requires a cash-flow ledger with quantity, bid/ask or executable quote, commissions, taxes where applicable, slippage, market impact, financing and borrow availability. Avoid double-counting spread in both fills and explicit costs. No short fill without borrow qualification. Missing fills are not successful trades. Predeclare liquidity and participation limits; test cost and latency stress scenarios. Stops and targets within a bar require finer evidence or conservative ambiguity handling; do not assume favorable intrabar ordering.

The primary opportunity-level metric is sum of net returns divided by eligible decision opportunities under a common equal-notional contract. Intentional abstentions contribute zero; missing or immature outcomes do not. Disclose unresolved coverage and use a common resolved cohort for paired comparisons, with sensitivity bounds or an inconclusive result if missingness can change conclusions. Report trade coverage and per-trade returns separately. A portfolio simulation additionally requires capital constraints, simultaneous exposures, cash, mark-to-market, turnover, leverage and drawdown. Opportunity averages are not compounded portfolio returns.

## 6. Event interference and conditional branching

Use N for verified absence of a specified relevant scheduled event within the declared window, E for an event known at decision, U for unknown/incomplete evidence. N is not absence of all market events. Unexpected events observed after decision may explain outcomes retrospectively but cannot become decision-time features. Separate morphological interference, context interference, outcome interference and method interference.

Compare a frozen parent method with a candidate branch using the same opportunity universe, recognition contract and execution assumptions. Match controls on predecision covariates such as instrument, time of day, volatility, liquidity, market regime and prior trend; document overlap, balance and unmatched observations. Do not match on future returns or post-event variables. For context k, lift L_k = mean(pattern outcomes in k) - mean(control outcomes in k); contrast L_E-L_N. This is observational association, not a causal effect. Unknown context remains separate; abstention or parent fallback must be specified before testing.

Branch proposal and complexity penalty use development only. Validation selects among recorded candidates. Lock branch definitions and minimum support before final testing. A branch requires independently supported improvement net of costs and complexity; unstable sign, sparse support or failed economic threshold prevents promotion. Preserve shared morphology in the parent and version only the conditional method where appropriate.

## 7. Chronological validation and leakage control

Use chronological half-open decision partitions for development, validation and untouched test. Within each, require outcomes available strictly before its end. Purge labels crossing boundaries; record excluded IDs. Embargo duration is chosen before evaluation based on feature support, label horizon, overlapping exposures and dependence; two bars in EX-016 is illustrative only. Historical feature lookback may use earlier available observations, but training must not consume later labels. Fit scalers, VIP thresholds, pattern discovery, scoring weights and event rules on authorized training data only.

Walk-forward folds use expanding or rolling training windows with fixed update schedule. At each fit cutoff, admit only matured labels; freeze the method before the next evaluation interval. Nested validation handles hyperparameter selection. Final test is opened once for the predeclared decision. A failed test may generate a research residual, but any revision requires a new genuinely independent test period. Track every trial, including failed patterns, horizons, contexts and settings. Repeated test inspection is development, not independent validation.

## 8. Baselines, metrics and statistical qualification

Use [BL-012 and related baselines](BASELINES-AND-RELATED-WORK.md): no-trade, simple momentum/reversal, frozen parent, matched non-pattern controls and tuned pattern baseline. Give trainable baselines comparable data, tuning budgets and execution constraints. Freeze the baseline family and selection rule; if selecting the strongest comparator on test, use simultaneous inference over the full family rather than an unadjusted comparison.

| Responsibility | Registered metric IDs |
|---|---|
| Recognition | `recognition-precision`, `recognition-recall`, `root-similarity` |
| Impact | `gross-return`, `mfe`, `mae-market`, `time-to-mfe`, `positive-persistence`, `directional-excess`, `net-return` |
| Effectiveness | `gross-hit-rate`, `mean-net-return`, `net-per-opportunity`, `trade-coverage`, `profit-factor`, `matched-control-lift`, `conditional-lift-contrast` |
| Learning | `complexity-adjusted-gain`, `independent-gain` |

Definitions and units follow [METRIC-REGISTRY](../registry/METRIC-REGISTRY.json): fractions internally, percentages for display. Gross profit factor is positive gross sum divided by absolute negative gross sum; zero denominator is undefined with reason, not silently zero. Report counts, eligible and unresolved opportunities, weighting, intervals and contract digest. Additional portfolio diagnostics require separate definitions.

Primary endpoint: paired improvement in net-per-opportunity against the predeclared baseline family. Predeclare a positive economic minimum delta, significance level (proposed 0.05), desired power, minimum effective support and inference method before test. Use dependence-aware paired block bootstrap or suitable clustered inference across time and instruments; block length and clustering must reflect overlapping horizons and common market shocks. Do not treat overlapping occurrences as IID. Report effect size and confidence interval, not merely p-values. Use a prespecified multiplicity adjustment (e.g., Holm for a fixed family of valid tests, or simultaneous bootstrap bounds); account for all tested patterns, branches and horizons. Development trial counts and selection bias diagnostics supplement, not replace, untouched testing.

TH-013 requires exact fixture agreement and zero future-evidence violations. TH-014 and TH-019 require a positive multiplicity-adjusted lower confidence bound and the predeclared economic minimum; this protocol proposes the stricter gate lower bound > delta. Insufficient power or material unresolved coverage yields INCONCLUSIVE, not success. Failure under realistic costs blocks economic qualification. Report null and negative findings alongside positive ones.

## 9. Canonical replay regression

[EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md) validates outcome arithmetic; [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md) validates conditional comparison; [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md) validates temporal partitioning. These authored synthetic fixtures are not unseen empirical samples.

EX-016 uses development [0,40), validation [40,70), test [70,100), outcome maturity decision+3 and two-bar embargo after boundaries. DX and TX are purged. M0 takes all qualified long signals; M1 takes only N. Cost is 0.2 percentage points per trade. All scores are supplied as .90; threshold .85. Intermediate prices are unspecified, so excursions cannot be inferred.

| Partition | Eligible | M0 net/opportunity (%) | M1 net/opportunity (%) |
|---|---:|---:|---:|
| Development | 4 | -0.20 | 0.65 |
| Validation | 4 | -0.20 | 0.275 |
| Test | 5 | -0.04 | 0.12 |

Test M1 coverage = 2/5; improvement = 0.16 percentage points. This checks arithmetic, not statistical significance or profitability.

```python
from fractions import Fraction as F
rows = [(5,'N','2'),(12,'N','1'),(20,'E','-2'),(28,'E','-1'),(38,'N','3'),
        (45,'N','1'),(51,'N','.5'),(58,'E','-1'),(63,'E','-.5'),
        (75,'N','1.5'),(81,'N','-.5'),(87,'E','-2'),(93,'E','1'),(95,'U','.8'),(98,'N','4')]
expected = [(4,F('-.2'),F('.65')),(4,F('-.2'),F('.275')),(5,F('-.04'),F('.12'))]
for (lo,hi), exp in zip([(0,40),(40,70),(70,100)], expected):
    cohort = [(c,F(r)) for t,c,r in rows if lo+(2 if lo else 0)<=t<hi and t+3<hi]
    n = len(cohort)
    m0 = sum(r-F('.2') for c,r in cohort)/n
    m1 = sum(r-F('.2') for c,r in cohort if c=='N')/n
    assert (n,m0,m1)==exp
assert expected[-1][2]-expected[-1][1]==F('.16')
path = [116,119,113,121,118]
g = [F(p,116)-1 for p in path]
assert (g[-1],max(g),-min(g))==(F(2,116),F(5,116),F(3,116))
assert sum(v>0 for v in g[1:])/4==.75
print('Selected synthetic replay and outcome assertions passed')
```

## 10. Evidence publication, residual routing and promotion

Publish manifest, data provenance, code revision, coverage ledger, per-opportunity records (subject to license), baseline results, uncertainty, cost sensitivity, trial ledger and failure cases. Record each measurement using the Metric Registry template. Distinguish computational execution status from research qualification status: SUPPORTED_WITHIN_SCOPE, NOT_SUPPORTED, INCONCLUSIVE, INVALID_PROTOCOL. Leakage or invalid execution quarantines the run; repair and rerun on authorized data. Missing evidence routes to data qualification; recognition residuals to matching; unstable context to branch research; cost failure to execution research. Do not optimize the same held-out evidence repeatedly.

Method promotion requires independent reviewer approval, reproducible evidence, explicit scope and revision, and documented limitations. No automatic promotion or live deployment follows from a synthetic fixture or a single favorable backtest. Shadow/paper execution and separate operational risk qualification are subsequent research gates. Preserve rejected methods and counterexamples for Collective Learning without transferring unqualified claims.

**Guiding principle:** Recognize structures with qualified evidence, measure outcomes without hindsight, and learn market methods only from independently qualified comparative results.
