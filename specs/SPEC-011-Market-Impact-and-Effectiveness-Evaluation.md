# SPEC-011 — Market Impact and Effectiveness Evaluation

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

This specification defines the transition from qualified market curve occurrences to measurable subsequent outcomes and independently evaluated predictive and economic effectiveness. It implements the separation proposed in [MCPMA-011](../papers/MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md) and [MCPMA-012](../papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md).

![Recognition, impact and effectiveness](../figures/Fig-013-Pattern-Recognition-Impact-and-Effectiveness.png)

The system SHALL support descriptive outcome measurement without requiring a trading strategy. Trading evaluation is an optional, separately versioned computational responsibility. No market profitability, causal effect, or predictive advantage is asserted by this specification.

The words SHALL, SHOULD and MAY denote required, recommended and optional behavior for the proposed implementation.

## 2. Computational responsibility and FIU organization

| FIU | Input | Output |
|---|---|---|
| Recognition FIU | Target, market curve, matching contract | Qualified occurrence and comparison evidence |
| Outcome Measurement FIU | Occurrence, horizon, market observations | Outcome CCC and maturity status |
| Effectiveness Evaluation FIU | Frozen occurrence cohort, outcomes, baselines | Statistical and economic evaluation |
| Execution Simulation FIU | Decision-time signal, execution policy | Simulated fills, costs and portfolio returns |
| Learning FIU | Development evidence and residuals | Candidate pattern or method revisions |

The Market Evaluation Mother FIU orchestrates the latter four responsibilities. Recognition results remain immutable when outcomes arrive. A profitable outcome SHALL NOT retroactively increase a morphological similarity score. An unfavorable outcome SHALL NOT erase a valid occurrence.

## 3. Point-in-time temporal contract

For each occurrence, record:

- `anchor_time` (t_a): reference event time, not necessarily the time of recognition.
- `confirmation_time` (t_c): time at which required structural observations have occurred.
- `decision_available_time` (t_d): earliest time at which the full decision evidence and computation are available.
- `entry_time` (t_e): actual or simulated executable entry time under the execution policy.
- `horizon_end_time` (t_h): outcome endpoint under the selected horizon policy.
- `outcome_available_at`: time at which the outcome and all required evidence become available.

For the baseline forward-looking execution experiment, t_a <= t_c <= t_d <= t_e <= t_h. Decision-time inputs SHALL have `available_at <= t_d`, including revised observations, event calendars, extraction confirmation, model versions and feature transformations. Historical replay SHALL reproduce the information set available at that time rather than substitute later corrections silently.

A peak confirmed by a later observation cannot be traded at its earlier peak price merely because that price is known retrospectively. Descriptive anchor-relative outcomes MAY be calculated, but SHALL be labeled retrospective and excluded from executable performance claims.

## 4. Input and cohort contract

An evaluation request SHALL identify the target pattern revision, comparison contract, qualified occurrence set, search coverage, curve and instrument revisions, observation snapshot, outcome definition, horizon, benchmark, and evaluation protocol. A trading request additionally requires a direction, signal policy, execution policy, capital allocation policy and cost model.

The eligible cohort is frozen before inspecting its future outcomes. Preserve all eligible occurrence identifiers, including pending, censored and unresolved outcomes. An incomplete search coverage report SHALL accompany any effectiveness report; it cannot be interpreted as exhaustive historical coverage.

Distinct overlapping occurrences may be retained for descriptive research. Deduplication, dependence handling and position overlap are separate policies. A candidate rejected by the matching contract is not a qualified occurrence; it may nevertheless enter a separately labeled control cohort.

## 5. Outcome horizons and market data

The MVP supports a fixed positive number of trading bars after a specified executable reference, using an explicit exchange calendar and bar convention. For example, horizon 4 means four completed bars after the entry reference, not four calendar days. The reference price and four subsequent bar observations form five observations in the example in Section 8.

Alternative horizons include elapsed time, session boundaries and event-relative intervals. Outcome-dependent exits are strategy rules, not interchangeable fixed-horizon measurements. All horizon choices SHALL be versioned.

Specify price field, currency, adjustment basis, corporate-action treatment, timezone, session, instrument universe and missing-data policy. Price-only returns SHALL NOT be labeled total returns. Point-in-time universe membership and delisted instruments SHOULD be included to mitigate survivorship bias. Missing terminal prices, halts and delistings require explicit policies; forward filling or silently dropping them is prohibited by the baseline.

## 6. Market Outcome CCC metrics

For a positive reference price p_0 and observed prices p_j at horizon positions j=0,...,h, define raw price return R_j = p_j/p_0 - 1. Let s be a direction fixed before outcome observation: +1 for long and -1 for short. Define directional price change G_j = s R_j.

| Metric ID (proposed) | Definition | Interpretation |
|---|---|---|
| endpoint_return | R_h | Unsigned-by-strategy market return (may be negative) |
| directional_return | G_h | Direction-adjusted price change |
| mfe | max(0, max_j G_j) | Maximum favorable excursion |
| mae | max(0, max_j (-G_j)) | Maximum adverse excursion, nonnegative magnitude |
| time_to_mfe | earliest j attaining max_j G_j | Time to best observed excursion |
| positive_persistence | count(j=1..h: G_j > 0)/h | Fraction of subsequent observations favorable |
| excess_return | R_h - B_h | Arithmetic benchmark-relative return |
| directional_excess | s(R_h - B_h) | Direction-adjusted benchmark-relative change |

B_h is a compatible benchmark return over the same interval and adjustment basis. These metrics are decimal fractions internally; display percentages explicitly. Excess return is a difference, not causal attribution. Directional short price change is not a full short-position accounting model.

Excursions based on closes are close-observed excursions, not intrabar extremes or executable profits. OHLC-based excursions MAY be added with an explicit intrabar ordering limitation. MAE here means Maximum Adverse Excursion; use `anchor_delta_mean_absolute_error` for the distinct fine-matching metric in SPEC-009.

## 7. Outcome maturity and evidence status

| Status | Meaning |
|---|---|
| PENDING | Horizon has not matured at the evaluation cutoff |
| COMPLETE | Required outcome observations are available and valid |
| CENSORED | Observation terminates before the required endpoint under a documented rule |
| UNRESOLVED | Required data or compatible measurement contract is unavailable |
| INVALID_CONTRACT | Request violates metric, horizon or temporal requirements |

Statuses are not prediction labels. A pending outcome is not a zero return or a loss. A censored outcome is not automatically a complete fixed-horizon outcome. Partial metrics MAY be published with their own observation extent and status, but SHALL NOT enter complete-case metrics as though complete.

Report counts and reasons for every status. Complete-case estimates can be biased when missingness depends on outcomes; report sensitivity analysis and coverage rather than implying unbiasedness. New observations create a new outcome revision linked to the previous one.

## 8. Canonical synthetic outcome example

Assume an independently qualified occurrence with anchor price 115. Its decision is available later, and the first eligible simulated entry is 116. The subsequent close-observed path is [116, 119, 113, 121, 118]. Direction is long, horizon is four bars, and benchmark return is +1.00%.

| Position | Price | Return from 116 |
|---:|---:|---:|
| 0 | 116 | 0.0000% |
| 1 | 119 | +2.5862% |
| 2 | 113 | -2.5862% |
| 3 | 121 | +4.3103% |
| 4 | 118 | +1.7241% |

Endpoint return = 2/116 = 1.7241%; MFE = 5/116 = 4.3103%; MAE = 3/116 = 2.5862%; time to MFE = 3 bars; positive persistence = 3/4 = 75%; excess return = 0.7241 percentage points.

For a hypothetical round-trip cost of 0.20% of entry notional, a simple fixed-notional long trade has net return 1.5241%. This illustrative cost is not a broker quote or a calibrated cost model. The entry at 116 rather than the historical anchor at 115 prevents a retrospective reference from being mistaken for an executable price. No empirical observation is represented by this fixture.

## 9. Four independent effectiveness layers

| Layer | Example metrics | Required reference |
|---|---|---|
| Localization | Recall, candidate expansion | Labeled or exhaustive search universe |
| Structural qualification | Precision, recall, F1, score distribution | Independent structural labels |
| Predictive effectiveness | Directional hit rate, mean return, conditional lift | Predeclared outcome label and baseline |
| Economic effectiveness | Net return, turnover, drawdown, risk-adjusted return | Executable strategy and portfolio accounting |

For binary labels, precision = TP/(TP+FP), recall = TP/(TP+FN), and F1 = 2PR/(P+R). Zero denominators yield undefined metrics with reasons. Structural similarity scores are not calibrated probabilities unless a separate calibration method has been validated.

For a frozen complete-outcome cohort of size n, directional hit rate is count(G_h > 0)/n, with zero returns counted as non-hits under this illustrative policy. Mean directional return is sum(G_h)/n. Always report n, horizon, tie policy, coverage and uncertainty. Alternative label thresholds require separate revisions.

## 10. Baselines and conditional effectiveness

Compare patterns against at least a compatible unconditional market baseline and a decision-time matched non-pattern control cohort. Candidate controls SHOULD match instrument eligibility, time period, horizon, direction and pre-decision context where feasible. Control selection SHALL NOT depend on subsequent outcomes.

For context z, define conditional lift as mean(Y | pattern, z) - mean(Y | control, z), with Y explicitly defined. Report group sizes, uncertainty, common-support limitations and selection rules. A difference in observed means is associational; it is not evidence of causal market impact without an appropriate identification design.

A context record MAY contain known scheduled announcements, volatility regime and other available-at-decision CCC. Future realized events can support retrospective analysis only. Unknown context SHALL NOT be treated as verified absence. Conditional branching is delegated to SPEC-012.

## 11. Execution simulation and economic accounting

A strategy contract SHALL define signal direction, decision threshold, earliest executable entry, exit, order type, position sizing, overlapping signal policy, liquidity constraints, and cost assumptions. No fill may precede decision availability. Same-bar fills require an explicit, defensible event ordering; the baseline uses the next eligible execution opportunity.

For a simplified fixed-notional long trade, net return = gross price return - total costs / entry notional. Avoid double counting spread or slippage already reflected in fill prices. A complete portfolio simulator SHALL account for cash, positions, commissions, spread, slippage, financing, borrow costs where applicable, corporate actions and capacity constraints. Short and leveraged strategies require their own accounting and risk rules.

Portfolio return is derived from marked-to-market equity, not the arithmetic sum of overlapping trade returns. Maximum drawdown is max_t(1 - equity_t / running_peak_t) for positive equity. Report turnover, exposure, cost sensitivity and the return sampling frequency. Annualized Sharpe ratio is optional and requires explicit risk-free rate, frequency and assumptions; serial dependence can invalidate naive annualization.

A synthetic ten-trade example illustrates why hit rate is insufficient: seven gross gains of 0.5% and three gross losses of 2% give mean gross return -0.25%. Subtracting 0.20 percentage points per trade gives mean net return -0.45%, despite a 70% hit rate. These are equal-notional trade statistics, not a portfolio equity curve.

## 12. Chronological validation and statistical uncertainty

Use chronological development, validation and locked out-of-sample partitions. Fit extraction settings, normalization, matching thresholds, pattern discovery, direction, context branches and execution policies only on permitted development data. Select models on validation data. Evaluate the locked specification on the untouched test period.

Purge training or validation records whose outcome intervals overlap a subsequent evaluation partition. Apply an explicit embargo where required by feature dependencies or protocol. Historical observations preceding a test decision may be used as legitimate lookback context if available then; test outcomes cannot influence fitted methods. Walk-forward experiments SHALL record each training cutoff and frozen method revision.

Overlapping horizons, repeated instruments and common market shocks violate naive independence assumptions. Use dependence-aware uncertainty estimates, such as time-block bootstrap with a documented block selection policy, and report limitations for small cohorts. Record the full family of tested patterns, horizons and thresholds; use a predeclared multiple-testing procedure where inferential claims are made. Repeated inspection of a test set converts it into development evidence; a fresh independent test is required for revised methods.

## 13. Data contracts and Control Plane

The following illustrative configuration is not a calibrated market default:

```yaml
market_evaluation:
  method_ref: outcome-baseline@0.1.0
  reference: executable_entry
  horizon: {kind: trading_bars, count: 4}
  price_basis: close_price_only
  direction: long
  tie_policy: non_hit
  missing_policy: explicit_status
  benchmark_ref: compatible-benchmark@1
  execution_policy_ref: next-eligible-opportunity@1
  cost_model: {kind: fixed_round_trip_notional_fraction, value: 0.002}
  validation_protocol_ref: chronological-locked-test@1
```

Production settings SHALL additionally resolve the calendar, data source, adjustment basis, universe, observation cutoff, portfolio policy, baseline selection, uncertainty and multiplicity procedures. Unresolved required settings prevent formal evaluation.

```json
{
  "outcome_id": "synthetic-occurrence-1:four-bars",
  "revision_id": "outcome-rev-1",
  "occurrence_ref": "synthetic-occurrence-1@1",
  "comparison_ref": "comparison-1@1",
  "status": "COMPLETE",
  "reference_price": 116,
  "horizon_bars": 4,
  "direction": 1,
  "endpoint_return": 0.01724137931,
  "mfe": 0.04310344828,
  "mae": 0.02586206897,
  "time_to_mfe_bars": 3,
  "positive_persistence": 0.75,
  "benchmark_return": 0.01,
  "excess_return": 0.00724137931,
  "unit": "decimal_fraction",
  "method_ref": "outcome-baseline@0.1.0",
  "settings_ref": "synthetic-settings@1",
  "snapshot_ref": "synthetic-snapshot@1",
  "evidence_refs": ["synthetic-price-path@1"],
  "dependency_refs": ["synthetic-occurrence-1@1"],
  "evidence_class": "SYNTHETIC_FIXTURE"
}
```

The example is a compact payload, not a complete production schema. Production records SHALL include the temporal fields in Section 3, metric-specific units, provenance, availability and all data dependencies. Evaluation reports additionally contain cohort and split identifiers, status counts, coverage, baseline results, uncertainty, cost assumptions, method revisions and evidence references.

## 14. Interfaces and execution algorithm

```text
measureOutcome(occurrenceRef, snapshotRef, outcomeContract)
  -> OutcomeRecord | InvalidContract

simulateExecution(signalSetRef, marketSnapshotRef, executionContract)
  -> ExecutionLedger + PortfolioReport | Unresolved

evaluateEffectiveness(cohortRef, outcomeRefs, baselineRefs, validationContract)
  -> EvaluationReport | Unresolved | InvalidContract

updateOutcomes(previousOutcomeRefs, observationDelta, resolvedContract)
  -> NewOutcomeRevisions + AffectedEvaluationRefs
```

Baseline orchestration:

```text
freeze cohort, methods, settings, partitions and cutoff
validate decision-time evidence and search coverage
for each eligible occurrence:
    resolve horizon and reference under the outcome contract
    classify maturity and evidence status
    compute available metrics without inventing missing observations
    publish immutable outcome revision
construct predeclared control cohort
compute descriptive and predictive metrics with coverage
if execution contract exists:
    simulate eligible signals in chronological order
    compute net portfolio statistics
apply uncertainty and multiplicity protocol
publish report and residuals with dependency references
```

Execution status and qualification status follow SPEC-010. A failed evaluation is not a negative market result. Independent validation evidence SHALL be distinguishable from development evidence.

## 15. Historical reuse and computational economics

Cache outcome paths by instrument, reference, horizon, price basis and snapshot. Reuse only when dependency and availability contracts are compatible. Different patterns sharing the same outcome interval may reuse the path without merging their occurrence identities. Changes in benchmark or costs invalidate only dependent metrics; a revised entry policy can invalidate the entire execution path.

Direct measurement of n occurrences with h observations costs O(nh) time in the baseline, excluding data retrieval and portfolio simulation. Shared paths and suitable range indexes may reduce repeated work, but index construction, maintenance, overlap and output costs must be measured. Incremental maturity updates SHOULD revisit pending or affected outcomes rather than recompute every historical result. No speedup is asserted without benchmarking.

## 16. Residual-driven method learning

Preserve structural residuals separately from outcome residuals. A forecast residual may be defined as realized outcome minus a forecast frozen at decision time. Unexpected outcomes can motivate hypotheses about context, pattern definition, execution, or measurement quality; they do not establish which explanation is correct.

The learning loop is proposal -> controlled execution -> independent validation -> qualified promotion. Candidate revisions may change pattern structure, context branches, forecast mapping or evaluation policy, but SHALL preserve parent revisions and prior evidence. Never optimize a morphology score against the locked test outcomes and report the resulting test as independent. Two-Ways CCC may propose conditions from historical outcome residuals; forward validation determines whether they deserve inheritance.

## 17. Acceptance tests and research boundaries

All tests below are proposed, not executed implementation results.

| ID | Required behavior |
|---|---|
| A01 | Reproduce the Section 8 endpoint return within declared numeric tolerance. |
| A02 | Reproduce MFE and nonnegative MAE. |
| A03 | Reproduce earliest time to MFE and positive persistence. |
| A04 | Reproduce benchmark excess return with compatible units. |
| A05 | Reproduce illustrative fixed-notional net return. |
| A06 | Distinguish anchor price from executable entry price. |
| A07 | Reject a simulated fill preceding decision availability. |
| A08 | Exclude a feature whose availability exceeds decision time. |
| A09 | Preserve pending outcomes without imputing zero. |
| A10 | Preserve censored outcomes and their reasons. |
| A11 | Report missing terminal price as unresolved under baseline policy. |
| A12 | Reject incompatible benchmark interval or adjustment basis. |
| A13 | Preserve morphology score when outcome changes. |
| A14 | Report undefined precision or recall for zero denominators. |
| A15 | Reproduce 70% hit rate and -0.45% mean net trade return in Section 11. |
| A16 | Prevent double counting of costs embedded in simulated fills. |
| A17 | Account for overlapping positions through portfolio equity. |
| A18 | Detect outcome overlap across chronological partitions. |
| A19 | Prevent test outcomes from changing frozen method settings. |
| A20 | Preserve tested hypothesis family and multiplicity policy. |
| A21 | Distinguish unknown context from verified absence. |
| A22 | Publish search coverage and all outcome status counts. |
| A23 | Invalidate dependent outcomes after a relevant data revision. |
| A24 | Match incremental outcome updates to full recomputation under the same snapshot. |
| A25 | Keep synthetic evidence separate from empirical market results. |
| A26 | Preserve old evaluation revisions after method promotion. |

Open research includes adaptive horizons, event interference, causal identification, dependence-aware evaluation, execution realism, cross-market transfer and learning economically meaningful patterns. None is a prerequisite for the initial descriptive outcome MVP.

**Related assets:** [SPEC-010](SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md), [SPEC-012](SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), [EX-011](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md), [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md), [Market Validation Protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md).

> Recognize structure independently, measure outcomes under explicit temporal contracts, and qualify market effectiveness only through independent evidence.
