# EX-011 — Pattern Impact and Effectiveness Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic, executable teaching experiment; not empirical market validation  
**Prerequisites:** [EX-009](EX-009-End-to-End-Three-Phase-Search-Lab.md), [EX-010](EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md), [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md)

## 1. Research objective

A structurally qualified occurrence is a research object, not automatically a trading signal. This lab connects the three-phase search pipeline to a separate Market Evaluation FIU. It distinguishes recognition accuracy, subsequent observed market impact, predictive effectiveness and executable economic performance.

The term impact here denotes measured subsequent movement, not a causal effect of the pattern. All prices, returns and timing assumptions below are synthetic. No profitability claim follows from them.

## 2. Computational responsibility and interfaces

```text
Qualified occurrence + decision evidence
  -> Outcome Measurement FIU
  -> Effectiveness Evaluation FIU
  -> Execution Simulation FIU
  -> Residual and Method Learning FIU
```

The occurrence retains its original morphological score, correspondence and method revision. Outcome records reference the occurrence rather than modifying it. A later adverse outcome does not retroactively make a correctly recognized shape incorrect.

Suggested interfaces:

```text
measureOutcome(occurrenceRef, priceSnapshot, outcomeContract)
    -> OutcomeCCC
simulateExecution(occurrenceRef, executionContract, marketSnapshot)
    -> ExecutionRecord
evaluateEffectiveness(outcomeRefs, controlRefs, evaluationContract)
    -> EffectivenessReport
```

See the planned illustration `../figures/Fig-013-Pattern-Recognition-Impact-and-Effectiveness.png`.

## 3. Canonical occurrence and temporal contract

Use the six-member frame from earlier labs: `[100, 110, 103, 112, 106, 115]`, with final anchor price 115 and morphology score 1 under the illustrative aligned contract. The frame membership is manually specified; the anchor is not assumed to be an automatically confirmed endpoint extremum.

| Event | Synthetic bar | Price or meaning |
|---|---:|---|
| Anchor time | 5 | 115 |
| Confirmation time | 6 | Required recognition evidence available |
| Decision time | 6 | Frozen signal and method revision |
| Entry time | 7 | 116, assumed executable close |
| Horizon end | 11 | 118 |

Require `anchor_time <= confirmation_time <= decision_time <= entry_time <= horizon_end`. Every decision input must have `available_at <= decision_time`. Entry at the next eligible close is an explicit simulation assumption, not a guaranteed fill. A four-bar horizon counts four trading bars after entry, not four calendar days. A real implementation must specify exchange calendar, price adjustments, currency, trading halts and fill rules.

The post-entry close path is `[116, 119, 113, 121, 118]`. None of the future closes may be used to select or qualify the occurrence at decision time.

## 4. Outcome measurement

Let p0 be the positive entry price, pj the close at offset j, and s the direction (+1 long, -1 short). Define:

- Raw return: Rj = pj/p0 - 1.
- Directional return: Gj = s * Rj.
- MFE (maximum favorable excursion): max(0, max Gj).
- MAE (maximum adverse excursion): max(0, max -Gj).
- Persistence: fraction of post-entry observations with Gj > 0.
- Time to MFE: earliest offset achieving the maximum, including offset zero.

Here MAE means maximum adverse excursion, not the mean absolute error used in structural matching. These are close-observed excursions, not intrabar extrema. Short returns use fixed entry notional, excluding borrow and financing until the cost model is applied.

| Offset | Close | Long return |
|---:|---:|---:|
| 0 | 116 | 0% |
| 1 | 119 | 2.5862% |
| 2 | 113 | -2.5862% |
| 3 | 121 | 4.3103% |
| 4 | 118 | 1.7241% |

Expected results: endpoint return 1.7241%, MFE 4.3103%, MAE 2.5862%, time to MFE 3 bars, persistence 75%. With a compatible benchmark return of 1%, raw excess return is 0.7241 percentage points. Directional excess is s times raw excess. With a fixed round-trip cost of 0.2% of entry notional, net directional return is 1.5241%.

A benchmark must cover the same entry-to-horizon interval and compatible currency and return conventions. Benchmark excess is descriptive, not risk-adjusted alpha.

## 5. Outcome CCC and evidence availability

```yaml
occurrence_ref: synthetic-I@1
morphology_score: 1
outcome_method: close-path@0.1.0
anchor_bar: 5
confirmation_bar: 6
decision_bar: 6
entry_bar: 7
horizon_bar: 11
outcome_available_at_bar: 11
horizon_trading_bars: 4
direction: long
entry_price: 116
endpoint_price: 118
status: COMPLETE
price_snapshot_ref: synthetic-close-path@1
execution_contract_ref: next-eligible-close@1
cost_fraction: 0.002
```

In production, availability timestamps may be later than observation timestamps. Store actual publication/ingestion time, benchmark references, price adjustment revision, method and settings revisions, coverage and evidence references. The example assumes immediate availability at each close.

Use PENDING for an immature horizon, CENSORED for a known interrupted observation horizon, UNRESOLVED for missing required evidence, INVALID_CONTRACT for invalid settings, and COMPLETE only for a fully supported outcome. Never silently replace missing outcomes with zero or remove them from coverage reports.

## 6. Effectiveness is not hit rate alone

Consider ten independent teaching records of equal entry notional, not a portfolio equity curve. Seven have gross directional returns +0.5%; three have -2%. Round-trip cost is 0.2% for every record.

| Metric | Result |
|---|---:|
| Gross directional hit rate | 70% |
| Gross mean return | -0.25% |
| Net mean return | -0.45% |
| Mean net winner | +0.30% |
| Mean net loser | -2.20% |
| Net profit factor | 2.1/6.6 = 0.3182 |

A zero return is a non-hit under this contract. Hit rate has no value when its denominator is zero. Profit factor is undefined when there are no losses (report the component totals separately). A high hit rate can coexist with negative expectancy. The mean above is an equal-notional per-record statistic, not a compounded investment return.

## 7. Four independent evaluation layers

| Layer | Reference | Metrics |
|---|---|---|
| Localization | Exhaustive admitted candidate universe | Recall, coverage, candidate expansion |
| Structural qualification | Labeled or contract-defined structural matches | Precision, recall, score residuals |
| Predictive effectiveness | Mature future outcomes and matched controls | Directional hit rate, mean return, conditional lift |
| Economic effectiveness | Explicit execution and portfolio contract | Net return, turnover, drawdown, exposure, costs |

For a fixed reference set G of qualifying occurrences and predicted set P, precision is |P intersect G|/|P| and recall is |P intersect G|/|G|. Undefined denominators must be reported. These recognition metrics must not be confused with directional hit rate.

For example, if four qualified predictions contain three reference matches and there are five reference matches in the admitted universe, precision is 75% and recall is 60%. This is a separate synthetic recognition fixture, not the ten-outcome experiment.

## 8. Matched controls and event perspectives

For each context z, estimate descriptive incremental lift:

`lift(z) = mean(outcome | pattern, z) - mean(outcome | control, z)`.

Controls should be selected using predecision information, compatible horizons, direction, instrument eligibility, market regime and sampling rules. Do not select controls because their realized returns are convenient.

Illustrative matched-control fixture (percentage points):

| Context | Pattern outcomes | Control outcomes | Lift |
|---|---|---|---:|
| N: verified absence of specified scheduled event | 2, 1, -0.5, 1.5 | 0.5, 0.5, 0, 0 | +0.75 |
| E: known scheduled event within horizon | -2, 0.5, -1, -1.5 | -1, 0, -0.5, -0.5 | -0.50 |

The pattern means are +1% and -1%; control means are +0.25% and -0.5%. Pooled pattern mean is zero. Unknown event context U is a separate category, not N. These deliberately constructed examples motivate EX-012; they establish neither causality nor a validated event-conditioned strategy.

## 9. Point-in-time replay and independent validation

Use chronological development, validation and locked test partitions. Fit extraction, filler, framing, scoring, direction, horizon and trading rules using only authorized development data. Select revisions on validation data and freeze them before test evaluation.

Purge records whose outcome windows cross partition boundaries; add an embargo where dependency or overlapping information requires it. For example, a development decision at bar 18 with outcome end 22 cannot enter a development partition ending at bar 20. The same rule applies to validation/test boundaries. Use historical universe membership and point-in-time corporate action data to avoid survivorship and revision leakage.

Walk-forward evaluation may repeat training and frozen forward tests according to a predeclared schedule. Repeated tuning on a locked test converts it into development evidence; a new independent test is then required. Account for multiple patterns, horizons and parameter trials. For dependent observations, use suitable time-block or clustered uncertainty estimates rather than assuming independent trades. Report sample counts and missingness by context and time partition.

## 10. Execution and portfolio boundary

The simple cost model is net = directional endpoint return - round-trip cost fraction. Realistic simulation may require bid/ask spreads, commissions, slippage, market impact, financing, borrow availability, liquidity and participation limits. Define order timing and fill assumptions explicitly. Do not use a favorable future price as the entry price.

Overlapping occurrences may share the same market exposure. Portfolio evaluation must enforce position sizing, capital and exposure constraints and use a time-indexed equity ledger. Summing overlapping per-occurrence returns is not a valid portfolio backtest. Drawdown is measured relative to the running equity peak. Sharpe-like measures require a declared return frequency, risk-free convention and dependence assumptions.

## 11. Resolved control plane

```yaml
method: outcome-baseline@0.1.0
horizon:
  unit: trading_bars
  length: 4
price_basis: close_price_only
direction: long
hit_rule: strictly_positive
missing_policy: explicit_status
benchmark: compatible-benchmark@1
execution: next-eligible-close@1
cost:
  type: fixed_round_trip_notional_fraction
  value: 0.002
validation: chronological-locked-test@1
```

These are lab settings, not recommended trading parameters. Changing horizon or direction creates a new outcome contract. Changing only cost can reuse compatible gross return evidence. Changing morphology weights may alter the admitted occurrence set and require renewed effectiveness evaluation. Outcome revisions must preserve earlier records and dependencies.

## 12. Executable Python reference implementation

Python 3, standard library only. Exact rational arithmetic is used to test boundaries and expected values. The example is a teaching implementation, not an exchange simulator.

```python
from fractions import Fraction as F
from dataclasses import dataclass

@dataclass(frozen=True)
class Contract:
    horizon: int = 4
    direction: int = 1
    cost: F = F(2, 1000)

def measure(path, contract, mature=True, interrupted=False):
    h, s, cost = contract.horizon, contract.direction, contract.cost
    if h <= 0 or s not in (-1, 1) or cost < 0:
        return {'status': 'INVALID_CONTRACT'}
    if not mature:
        return {'status': 'PENDING'}
    if interrupted:
        return {'status': 'CENSORED'}
    if len(path) != h + 1 or any(p is None for p in path):
        return {'status': 'UNRESOLVED'}
    if any(p <= 0 for p in path):
        return {'status': 'INVALID_CONTRACT'}
    raw = [F(p) / F(path[0]) - 1 for p in path]
    g = [s * r for r in raw]
    mfe = max(g)
    return dict(status='COMPLETE', raw=raw[-1], gross=g[-1],
                net=g[-1]-cost, mfe=mfe, mae=-min(g),
                time_to_mfe=g.index(mfe),
                persistence=F(sum(r > 0 for r in g[1:]), h))

def mean(xs):
    return sum(xs, F(0)) / len(xs) if xs else None

def effectiveness(gross, cost):
    net = [r-cost for r in gross]
    wins = sum((r for r in net if r > 0), F(0))
    losses = -sum((r for r in net if r < 0), F(0))
    return dict(count=len(net), hit=mean([F(r > 0) for r in gross]),
                gross_mean=mean(gross), net_mean=mean(net),
                profit_factor=wins/losses if losses else None)

def available(anchor, confirmation, decision, entry, end, inputs):
    return (anchor <= confirmation <= decision <= entry <= end
            and all(t <= decision for t in inputs))

def within_partition(decision, outcome_end, start, end):
    return start <= decision <= outcome_end <= end

p = [116,119,113,121,118]
c = Contract()
o = measure(p,c)
assert o['gross'] == F(2,116)
assert o['mfe'] == F(5,116)
assert o['mae'] == F(3,116)
assert o['time_to_mfe'] == 3
assert o['persistence'] == F(3,4)
assert o['net'] == F(2,116)-F(2,1000)
assert measure(p,Contract(direction=-1))['mfe'] == F(3,116)
assert measure(p,Contract(direction=-1))['mae'] == F(5,116)
assert measure(p,c,mature=False)['status'] == 'PENDING'
assert measure(p,c,interrupted=True)['status'] == 'CENSORED'
assert measure([116,119,None,121,118],c)['status'] == 'UNRESOLVED'
assert measure(p,Contract(horizon=0))['status'] == 'INVALID_CONTRACT'
assert available(5,6,6,7,11,[5,6])
assert not available(5,6,6,7,11,[5,8])
assert not within_partition(18,22,0,20)
assert within_partition(21,25,21,30)
e = effectiveness([F(5,1000)]*7 + [F(-2,100)]*3,c.cost)
assert e['hit'] == F(7,10)
assert e['gross_mean'] == F(-25,10000)
assert e['net_mean'] == F(-45,10000)
assert e['profit_factor'] == F(7,22)
assert effectiveness([],c.cost)['hit'] is None
assert effectiveness([F(0)],F(0))['hit'] == 0
assert mean([F(2),F(1),F(-1,2),F(3,2)])-mean([F(1,2),F(1,2),F(0),F(0)]) == F(3,4)
assert mean([F(-2),F(1,2),F(-1),F(-3,2)])-mean([F(-1),F(0),F(-1,2),F(-1,2)]) == F(-1,2)
for k in ('gross','mfe','mae','net','persistence'):
    print(f'{k}: {float(o[k])*100:.4f}%')
print(f'benchmark excess: {float(o["raw"]-F(1,100))*100:.4f} pp')
print(f'hit rate: {float(e["hit"])*100:.1f}%')
print(f'net mean: {float(e["net_mean"])*100:.2f}%')
print('All fixture assertions passed.')
```

## 13. Residual-driven method learning

Keep separate residual paths for recognition error, unexpected outcome, execution shortfall and evidence availability. A low return despite a correct match may motivate a context branch, alternative horizon, or rejection of the predictive hypothesis. It does not by itself justify changing the geometric matcher.

CDE workflow: discover residual -> localize responsible contract -> propose alternatives -> controlled execution -> independent validation -> qualified promotion. Record failed alternatives as well as successful ones. A method may be retained for a particular context only after sufficient independent evidence. Do not promote a policy based solely on the synthetic fixtures.

## 14. Exercises and expected results

| Exercise | Expected result |
|---|---|
| E01: Change direction to short | Gross -1.7241%, MFE 2.5862%, MAE 4.3103%. |
| E02: Remove cost | Canonical net equals gross 1.7241%. |
| E03: Raise cost to 0.5% | Ten-record mean becomes -0.75%. |
| E04: Change horizon to two bars | Use path [116,119,113]; endpoint -2.5862%, persistence 50%. |
| E05: Remove a required close | UNRESOLVED, not a zero return. |
| E06: Evaluate before horizon maturity | PENDING. |
| E07: Use future evidence at decision | Availability check fails. |
| E08: Compare benchmark of 2% | Raw excess -0.2759 percentage points. |
| E09: Cross a partition boundary | Purge the record from that partition. |
| E10: Change morphology threshold | Recompute the admitted population and evaluation; do not overwrite outcomes. |

## 15. Acceptance and relay

The lab passes when all executable assertions succeed, the temporal contract is explicit, unknown outcomes remain visible, and structural scores are not interpreted as probabilities or causal effects. Real-market calibration, transaction-level simulation, uncertainty estimation, independent validation and portfolio accounting remain future work.

Related papers: [MCPMA-011](../papers/MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md), [MCPMA-012](../papers/MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md). Continue with [EX-012](EX-012-Event-Interference-and-Pattern-Branching-Lab.md) and [EX-016](EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md).

**Engineering principle:** Recognize structure with structural evidence, measure outcomes with temporally qualified observations, and promote predictive or economic methods only through independent validation.
