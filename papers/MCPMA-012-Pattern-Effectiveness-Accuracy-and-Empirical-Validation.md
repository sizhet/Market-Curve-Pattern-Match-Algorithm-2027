# MCPMA-012 — Pattern Effectiveness, Accuracy, and Empirical Validation

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Engineering research proposal; synthetic calculations and proposed validation protocol, not empirical investment results.

![Pattern recognition, impact and effectiveness](../figures/Fig-013-Pattern-Recognition-Impact-and-Effectiveness.png)

*Figure 13 (planned). Recognition, impact measurement and effectiveness validation are separate responsibilities.*

## Abstract

A market curve matching system is not validated merely because it finds convincing historical shapes. MCPMA-2027 separates the accuracy of localization and structural qualification from the reliability of subsequent market outcomes and the economic usefulness of an executable decision policy. This paper defines a layered evaluation framework, chronological replay, independent baselines, uncertainty estimation, multiple-testing control and conditional method evolution. It proposes a reproducible evidence contract through which market practitioners can inspect the scope of a pattern's effectiveness and engineers can localize failures to the appropriate computational unit. Synthetic examples illustrate why high recognition accuracy, high directional hit rate and positive net economic value are not interchangeable. No empirical market advantage is claimed.

## 1. Research objective: from an occurrence to a qualified claim

The first three phases of MCPMA-2027 answer whether a target structure occurs in a market curve. MCPMA-011 measures what happens afterward. Neither operation establishes that the observed relationship will persist in unseen data.

A practitioner needs to know whether a pattern is useful, under which conditions, at what horizon, and with what risk. An engineer needs a precise definition of usefulness, a reproducible dataset and a decision rule that cannot access future evidence. The evaluation system must support negative findings as readily as positive ones.

The proposed research unit is not simply a pattern name. It is a versioned claim consisting of a pattern, matching policy, market population, information cutoff, outcome definition, comparator and evaluation protocol. Changing any of these can change the claim.

## 2. Four distinct meanings of accuracy and effectiveness

| Layer | Question | Reference evidence | Example metric |
|---|---|---|---|
| Localization | Did Phase 1 find the relevant candidate? | Independently labeled occurrences | Recall, candidates per bar |
| Structural qualification | Did the pipeline accept the intended shapes? | Morphological labels or exhaustive reference matcher | Precision, recall, correspondence error |
| Predictive effectiveness | Does the occurrence convey information about a future outcome? | Unseen, time-aligned outcomes | Hit rate, excess return, calibration |
| Economic effectiveness | Can a specified policy use that information after costs and constraints? | Executable chronological replay | Net return, drawdown, turnover |

A structural label is not a profitable-trade label. A baseline matcher can establish agreement with its own distance definition but is not necessarily ground truth for practitioner judgments. Use synthetic transformations, independent annotations and reference algorithms as complementary evidence sources.

The evaluation layer should preserve all four reports rather than collapsing them into one score. A fast, accurate matching engine can remain valuable for descriptive research even when its patterns fail predictive validation.

## 3. Recognition accuracy and error localization

Define a matching protocol before counting true positives (TP), false positives (FP) and false negatives (FN). It must specify instrument, pattern version, anchor tolerance, interval overlap, and one-to-one assignment between predictions and labeled occurrences. Duplicate detections cannot each receive credit for the same reference occurrence.

$$
P=\frac{TP}{TP+FP},\qquad R=\frac{TP}{TP+FN},\qquad F_1=\frac{2PR}{P+R}.
$$

Undefined denominators produce an unavailable metric, not an invented perfect score. Overall accuracy including true negatives can be misleading when valid occurrences are rare; the universe of negative positions must be defined explicitly.

For example, suppose 100 independently labeled occurrences exist, Phase 1 finds 98, Phase 2 retains 95 of those, and Phase 3 accepts 92 true occurrences plus 8 false occurrences. End-to-end recall and precision are both 92%, and F1 is 92%. The stage-conditional recalls are 98/100, 95/98 and 92/95. Their product is 92%; no independence assumption is required because the denominators are nested.

Record each missed reference occurrence at the earliest stage where it is lost. A missed VIP, an inappropriate filler downgrade, an unsafe geometric threshold and a poor correspondence method are different engineering failures. The evaluation system should route these residuals to different owners.

## 4. Defining a prospective market prediction

A prediction must be frozen at decision-available time. Let the declared direction be $s_i\in\{-1,+1\}$, the eligible entry price be $p_{e,i}$, and the exit price at a predeclared horizon be $p_{h,i}$. A simple signed underlying return is

$$
z_i=s_i\left(\frac{p_{h,i}}{p_{e,i}}-1\right).
$$

This is a directional exposure measure, not a complete short-selling portfolio return model. Borrow fees, collateral and leverage require additional accounting.

Define success, for example, as $z_i>\epsilon$ for a fixed nonnegative threshold $\epsilon$. Ties and unavailable outcomes must have declared treatment. If the system predicts probabilities, freeze those probabilities as well as the class labels. A pattern without a prospective directional or distributional prediction has descriptive outcomes but no directional prediction accuracy.

Separate anchor time $t_a$, confirmation time $t_c$, decision-available time $t_d$ and eligible entry time $t_e$, with $t_a\le t_c\le t_d\le t_e$. A historical peak that becomes identifiable only after later observations cannot justify an earlier trade.

## 5. Outcome distributions rather than isolated success rates

For $n$ evaluable occurrences, the empirical hit rate is $\hat p=\sum_i\mathbf{1}(z_i>\epsilon)/n$. Report its denominator and the number of censored or unavailable outcomes. Also report mean, median, quantiles, dispersion, downside tail, MFE, MAE and horizon-specific results. A single average may hide a mixture of very different market contexts.

For binary probabilistic predictions $q_i$ and observed outcomes $b_i\in\{0,1\}$, the Brier score is $n^{-1}\sum_i(q_i-b_i)^2$. Lower is better; compare with a base-rate forecast estimated without test data. Reliability diagrams should expose calibration and sample counts, not just discrimination.

A pattern's predictive relationship may be weak, unstable, reversed in another regime, or redundant with simpler information. These are meaningful research findings rather than reasons to silently change the outcome definition.

## 6. Canonical example: accurate direction does not imply economic value

MCPMA-011 extends the canonical price sequence [100, 110, 103, 112, 106, 115] with a synthetic eligible entry at 116 and subsequent prices [119, 113, 121, 118]. The four-bar endpoint return is 2/116 = 1.7241%. The favorable excursion is 5/116 = 4.3103%, and adverse excursion magnitude is 3/116 = 2.5862%. A benchmark return of 1% yields an arithmetic excess return of 0.7241 percentage points.

That single observation establishes no effectiveness. Consider a separate synthetic set of ten equal-notional, nonoverlapping long trades, with gross returns expressed in percent:

| Outcome | Count | Gross return per trade | Net return per trade with 0.20 pp cost |
|---|---:|---:|---:|
| Small gain | 7 | +0.50% | +0.30% |
| Large loss | 3 | -2.00% | -2.20% |

The gross directional hit rate is 70%, but the mean gross return is $(7\times0.5-3\times2)/10=-0.25\%$. Mean net return is -0.45%. This is an arithmetic per-trade average, not a compounded portfolio return. A high hit rate can coexist with negative expectancy. Conversely, a lower hit rate can coexist with positive expectancy if gains outweigh losses and costs.

## 7. Independent baselines and incremental information

A useful evaluation asks what the pattern adds beyond simpler alternatives. Candidate baselines include:

- Unconditional or training-period base-rate prediction.
- Time- and instrument-matched non-pattern windows, selected without future outcomes.
- Simple momentum, reversal or volatility-conditioned rules with comparable information and horizons.
- Exhaustive structural matching for algorithmic fidelity and cost comparisons.
- A benchmark exposure or no-trade policy for economic evaluation.

For paired, comparable outcome records, define $\Delta_i=z_i-z_i^{(B)}$ and estimate its mean and uncertainty. Baseline matching should control relevant observable context without conditioning on future outcomes. A benchmark-relative association is not a causal effect. A no-trade baseline has zero trading return but different exposure and risk; report these differences rather than treating all baselines as interchangeable.

## 8. Chronological discovery, qualification and locked evaluation

A proposed minimum protocol has three ordered partitions:

| Partition | Permitted responsibility |
|---|---|
| Discovery | Propose patterns, VIP settings, features and hypotheses |
| Validation | Compare methods, choose thresholds, horizons and policy versions |
| Locked test | Evaluate frozen claims and report results without retuning |

Training and validation records whose outcome windows cross a partition boundary must be purged or otherwise excluded from fitting. Use a predeclared gap where dependence, feature lookback or overlapping labels warrants it. Historical context before a test boundary may be used for a test prediction if it was genuinely available at that time; future context may not.

For rolling or expanding walk-forward evaluation, each fold freezes its methods using only data available before its evaluation interval. Record every fold, including unfavorable ones. If the final test influences a revised method, it becomes development evidence for that revision; obtain new untouched evaluation evidence. Randomly shuffling market bars is not a substitute for chronological replay.

## 9. Point-in-time data and executable replay

Store data snapshot, adjustment convention, instrument universe membership, corporate actions, delistings, exchange calendar and publication timestamps. Avoid survivorship bias by including instruments that were eligible at the historical decision time, not merely those surviving today. Revised economic data and retrospectively adjusted price levels must not introduce information unavailable at the decision time.

A replay should reveal observations sequentially, update VIP recognition, freeze candidates at decision availability, and apply the execution rule only at an eligible price. A bar's high and low do not reveal their intrabar order. If both a stop and a target are touched in one bar, use higher-resolution evidence or a declared conservative ambiguity policy.

Market closures, missing observations, liquidity limits, delayed fills and rejected orders are explicit states. They are not silently converted into successful executions or zero returns. Recompute the full pipeline under realistic latency and cost scenarios.

## 10. Economic effectiveness and portfolio constraints

For a simple fixed-notional long trade, net return can be approximated by gross return minus round-trip costs expressed in the same return units. A production simulator must account for commissions, spread, slippage, execution-induced impact, borrow costs where relevant, cash, position sizing and concurrent exposure. Avoid double-counting spread or slippage already embedded in simulated fill prices.

Overlapping occurrences cannot each deploy the same capital independently unless the portfolio policy permits that exposure. Construct a marked-to-market equity series from the actual allocation policy. For positive equity $V_t$, maximum drawdown magnitude is

$$
\mathrm{MDD}=\max_t\left(1-\frac{V_t}{\max_{u\le t}V_u}\right).
$$

Report turnover, exposure, drawdown, net returns and cost sensitivity. Risk-adjusted measures require a declared return frequency and risk-free convention; annualization assumptions must be justified in the presence of serial dependence. A statistically detectable relationship need not survive costs, capacity constraints or risk limits.

## 11. Uncertainty, dependence and effective evidence

Market occurrences are rarely independent: overlapping horizons, repeated patterns on one instrument and common market shocks create dependence. An ordinary binomial confidence interval or independent-trade standard error can therefore be overconfident.

For illustration only, under independent Bernoulli sampling, 70 successes out of 100 yield a Wilson 95% interval of approximately [60.4%, 78.1%]. This interval is not justified for clustered market observations merely because there are 100 records.

Use dependence-aware uncertainty methods appropriate to the sampling design, such as time-block resampling of the joint instrument panel, or cluster-aware inference where sufficient clusters exist. Predeclare block length or selection procedure and perform sensitivity checks. Resampling does not repair look-ahead bias, nonstationarity or a contaminated test set. When evidence is too sparse, report the claim as undetermined rather than forcing a conclusion.

## 12. Multiple testing and research proliferation

Searching many patterns, thresholds, horizons, instruments and context branches creates many opportunities to find apparent success by chance. The research registry must retain failed experiments, candidate versions and selection decisions, not just winners.

Define the hypothesis family and primary metric before confirmatory testing. For $m$ valid individual tests, a Bonferroni threshold $\alpha/m$ controls family-wise error at most $\alpha$ by the union bound, even under dependence. It can be conservative; alternative false-discovery procedures require their own assumptions. For 20 tests at family-wise level 0.05, the illustrative threshold is 0.0025. No correction makes an adaptively reused holdout independent again.

Separate exploratory discovery from confirmatory evidence. An AI-generated method proposal enters the same validation queue as a human-generated proposal. Automated proliferation increases the need for governance, not the strength of the evidence.

## 13. Conditional effectiveness and inheritance boundaries

A pattern may have different outcome distributions across volatility regimes, liquidity conditions, sectors or observable events. Per-Event Interference is a research hypothesis about such conditional differences, not automatic evidence of causality.

Organize outcome CCCs by declared Perspectives and compare a parent pattern with candidate conditional branches. Require point-in-time context, sufficient evidence, a simpler parent baseline, complexity control and independent validation. A branch discovered from a residual remains a candidate until qualified. Preserve the parent and record the scope of any inheritance.

For example, a pattern that appears useful in a high-liquidity subset must not be automatically promoted to all instruments. Conditional inheritance may be partial, absent or uncertain. The goal is to learn the boundary of effectiveness, not to manufacture a profitable subgroup after observing its returns.

## 14. Effectiveness evidence as a structured research asset

An evaluation record should contain claim ID, pattern and method versions, data snapshot, universe, partitions, prediction and outcome definitions, comparator, execution assumptions, occurrence counts, missingness, metrics, uncertainty method, hypothesis family, result status and reproducibility references.

Keep recognition, predictive and economic evidence in separate subtrees. A proposed qualification policy can use mandatory gates for data integrity, temporal integrity and independent evaluation, followed by domain-specific evidence requirements. Missing mandatory evidence yields Undetermined; it is not compensated by a high score elsewhere.

The statuses Proposed, Exploratory, Supported within Scope, Not Supported within Scope and Undetermined describe evidence under a specific protocol. They do not imply universal validity or permanent profitability. Store negative results and version lineage alongside supported claims.

## 15. Evaluation FIU and growing method intelligence

```text
validate(claim, frozen_policy, data_snapshot, protocol):
    assert version_and_partition_contracts(claim, protocol)
    occurrences = chronological_replay(frozen_policy, data_snapshot)
    recognition = compare_to_independent_shape_labels(occurrences)
    outcomes = measure_eligible_outcomes(occurrences, protocol)
    comparisons = evaluate_frozen_baselines(outcomes, protocol)
    portfolio = simulate_declared_execution(occurrences, protocol)
    uncertainty = dependence_aware_inference(comparisons, protocol)
    evidence = organize_separate_reports(recognition, comparisons,
                                        portfolio, uncertainty)
    return qualify_claim(evidence, protocol), evidence, residuals
```

This is a proposed FIU interface, not implemented software. Residuals route to VIP extraction, localization, framing, correspondence, outcome measurement or policy design according to the failure type. A new proposal receives a new version and new evaluation evidence. Test outcomes must not silently alter the frozen policy.

This architecture supports future AI-assisted principle learning: historical cases become evidence for proposing, comparing and revising methods. Public systematic-investment research, including Ray Dalio's work, is a possible comparative research direction, not evidence that this architecture reproduces a proprietary investment process.

## 16. MVP acceptance tests and research handoff

| Test | Proposed acceptance criterion |
|---|---|
| Synthetic recognition | Reproduce the 92% precision and recall example |
| Duplicate occurrence | One reference occurrence receives at most one TP credit |
| Synthetic economic outcome | Reproduce 70% hit rate and -0.45% mean net return |
| Future mutation | Post-decision data cannot change frozen predictions |
| Partition crossing | Exclude training labels whose outcomes enter evaluation |
| Point-in-time universe | Historical eligibility is not based on present survival |
| Missing outcome | Preserve unavailable/censored state and denominator |
| Overlap and capital | Enforce declared concurrent exposure and allocation |
| Test-set revision | Revised policy cannot retain the old test as untouched evidence |
| Reproducibility | Same snapshots, versions and settings reproduce the report |

Start with one instrument, one frozen pattern, one horizon and a simple baseline. Expand to chronological multi-instrument replay only after the measurement and information contracts pass deterministic tests. No universal minimum sample size, threshold or return target is prescribed; these depend on the claim, dependence and intended decision. Benchmark algorithmic speed separately from predictive and economic performance.

## 17. Conclusion and repository connections

Pattern effectiveness is a conditional, evidence-bearing research claim rather than an intrinsic property of a curve shape. A mature market research system must distinguish recognition fidelity, predictive information and executable economic value. It must also learn from failures without allowing its learning process to contaminate independent evaluation. This is the bridge from a mathematically specified matching algorithm to a growing, auditable market research system.

Related repository assets (planned relative paths):

- [MCPMA-010 — Three-phase integration](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [MCPMA-011 — Market impact measurement](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md)
- [MCPMA-014 — Event interference and branching](MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md)
- [SPEC-011 — Market impact and effectiveness evaluation](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md)
- [EX-011 — Pattern impact and effectiveness lab](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md)
- [EX-016 — Historical market replay](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md)
- [Market validation and backtest protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md)
- [Benchmark design and metrics](../research/BENCHMARK-DESIGN-AND-METRICS.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)

**Evidence boundary:** all numerical examples are synthetic. Mathematical identities are conditional on their stated definitions; proposed validation policies and FIU interfaces are not empirical findings. No live market dataset, backtest, execution simulation or performance benchmark was used. This paper is a research and engineering design, not an investment recommendation.
