# MCPMA-011 — From Pattern Occurrences to Market Impact Measurement

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Engineering research proposal; mathematical definitions and synthetic examples, not empirical investment results.

![From pattern recognition to market impact and effectiveness](../figures/Fig-013-Pattern-Recognition-Impact-and-Effectiveness.png)

*Figure 13 (planned). Recognition, outcome measurement, and effectiveness validation are distinct computational responsibilities.*

## Abstract

A market curve pattern matching engine can locate historical structures without establishing whether those structures have predictive or economic value. This paper defines an independent Market Impact Measurement layer that consumes qualified pattern occurrences and produces reproducible, time-aware outcome records. It separates the triggering anchor from the time at which a pattern becomes recognizable and actionable; defines directional, magnitude, duration, excursion, benchmark-relative and execution-aware measurements; and organizes the resulting evidence for conditional comparison and growing method intelligence. The objective is to transform historical occurrences into research assets without confusing observed association with causal impact or profitable trading. A synthetic walkthrough illustrates the proposed measurement contract.

## 1. Research motivation and scope

A practitioner may recognize a familiar sequence of peaks and valleys and ask what happened next. An engineer must turn that question into a repeatable computation across instruments, periods and pattern versions. A visually convincing match is only the beginning of that process.

MCPMA-2027 first locates candidates using an event language, then applies anchor-based geometric filtering, and finally qualifies structural similarity through correspondence and scoring trees. The next responsibility is not to improve the shape score but to measure what followed each qualified occurrence.

Throughout this paper, **market impact** means an observed market outcome associated with a pattern occurrence. It does not mean that the pattern caused the outcome, nor does it mean the price impact caused by executing an order. Execution-induced price impact is a separate transaction-cost component.

The proposed system supports descriptive research, hypothesis generation and subsequent empirical evaluation. It is not a trading recommendation or a claim of investment performance.

## 2. Three independent research responsibilities

| Responsibility | Question | Principal output |
|---|---|---|
| Pattern recognition | Where did the target structure occur? | Qualified occurrence, correspondence, similarity, evidence |
| Impact measurement | What happened after the occurrence? | Time-indexed outcome and excursion measures |
| Effectiveness validation | Is the relationship reliable and economically useful outside the discovery sample? | Comparative statistics, uncertainty and validation report |

The first layer can be tested using labeled synthetic curves without any market prediction. The second can compute accurate returns even for a pattern with no predictive value. The third requires an independent evaluation protocol, appropriate baselines and temporal separation.

A high structural score must not automatically produce a high effectiveness score. Likewise, an unusually profitable historical outcome must not retroactively improve the recognition score of that occurrence.

## 3. The occurrence as a measurement contract

A qualified occurrence should carry a stable identity and references to its source evidence. A proposed minimum contract includes:

- Instrument, venue, currency, sampling interval and data snapshot.
- Target pattern identifier and version; occurrence interval and triggering anchor.
- VIP correspondence, frame and similarity evidence, qualification state and coverage.
- Search, framing and matching policy versions.
- Anchor time, confirmation time, decision-available time and their provenance.

An outcome record adds a measurement policy version, horizon definition, entry reference, observation coverage, benchmark and cost assumptions. The occurrence and outcome identifiers remain distinct: one occurrence may support many outcome measurements without repeating structural matching.

For historical research, a retrospective occurrence that could not have been recognized in real time must be labeled accordingly. It may support descriptive analysis but cannot silently enter a decision-time backtest.

## 4. Three clocks and the prevention of look-ahead

Let $t_a$ denote the triggering anchor, $t_c$ the earliest time at which the required structural evidence is confirmed, and $t_d$ the time at which the complete decision input is available. For the proposed causal-in-time pipeline, $t_a\leq t_c\leq t_d$. Here causal-in-time means information availability, not causal inference about prices.

A peak detected by comparing a point with later observations is not confirmed at the peak itself. A symmetric smoothing window, revised economic release or delayed data feed can similarly move the availability time forward. Offline labels must preserve this distinction.

Let $t_e\geq t_d$ be the first eligible execution or measurement entry time under a specified convention. An entry at the same closing price used to confirm a signal is not automatically feasible. A next-bar entry, with explicitly modeled latency and executable quotes where available, is a conservative starting convention.

Two measurement views are useful:

- **Anchor-relative descriptive view:** describes the trajectory around the geometric anchor, including retrospective context.
- **Decision-relative prospective view:** measures outcomes using only information available by the decision time and a feasible entry convention.

The views must not be pooled as if they were interchangeable. A historical anchor-relative return may be informative about geometry while being impossible to capture in a live strategy.

## 5. Return and direction measurements

For a positive, consistently defined price series $p(t)$, an entry reference $p_e=p(t_e)$ and horizon endpoint $t_h$, define

$$r_h=\frac{p(t_h)}{p_e}-1,\qquad \ell_h=\log\frac{p(t_h)}{p_e}.$$

Simple returns are convenient for practitioner interpretation; log returns are additive across contiguous intervals. Price differences may also be retained, but cross-instrument comparisons generally require normalization.

For a predeclared directional hypothesis $s\in\{-1,+1\}$, the directional outcome is $z_h=s r_h$. A neutral band $\epsilon\geq0$ defines favorable ($z_h>\epsilon$), adverse ($z_h<-\epsilon$), and neutral outcomes. Direction must be assigned before the outcome is observed. A pattern without a directional hypothesis should retain unsigned or two-sided descriptive measurements rather than selecting the better direction afterward.

The directional outcome is a signed price-change statistic, not necessarily a realized short-position return. Borrowing, financing, margin and position sizing belong to a separately specified execution model.

## 6. Path-dependent measurements

Endpoint return alone hides the trajectory between entry and exit. Define $z(t)=s[p(t)/p_e-1]$ over observed times in $[t_e,t_h]$, including the entry with value zero.

$$\mathrm{MFE}_h=\max_t z(t),\qquad \mathrm{MAE}_h=-\min_t z(t).$$

Maximum favorable excursion (MFE) and maximum adverse excursion (MAE) are nonnegative magnitudes under this convention. They describe the best and worst observed directional price changes, not necessarily executable exits.

Additional measures include time to first threshold crossing, time to maximum excursion (earliest tie by convention), time spent above a threshold, and post-entry realized volatility. A path drawdown can be defined separately as $\max_{u\leq v}[z(u)-z(v)]$; it is not the same as MAE from entry.

With bar data, an intrabar high and low may both cross different barriers without revealing which happened first. Such cases require finer observations, a declared conservative ordering rule, or an ambiguous label. Missing observations cannot be treated as evidence that a barrier was not crossed.

## 7. Horizon and benchmark perspectives

A measurement policy may define fixed trading-bar horizons, elapsed clock time, session boundaries, or event-based exits. Five trading bars and five calendar days are different horizons. Store the calendar and endpoint selection rule, including overnight gaps and market holidays.

For a benchmark return $r_{b,h}$ measured over the same interval, a simple excess-return statistic is

$$e_h=r_h-r_{b,h}.$$

This is an arithmetic difference, not a compounded relative-wealth return. The latter is $(1+r_h)/(1+r_{b,h})-1$ when the denominator is positive. A risk-adjusted residual such as $r_h-\beta r_{b,h}$ requires a beta estimated from information available before entry and a documented estimation window. None of these adjustments alone establishes causality.

For cross-instrument studies, a pre-entry volatility estimate can provide an additional perspective, for example $r_h/\hat\sigma_h$, where the denominator is a positive, horizon-compatible forecast. Keep raw returns alongside normalized measurements and mark undefined denominators rather than substituting arbitrary values.

## 8. Canonical synthetic walkthrough

Reuse the canonical pre-anchor prices from the core papers: 100, 110, 103, 112, 106, 115. The last point is the triggering anchor. With all six points included in the frame, the signed Half-Magnitude is $115-646/6=7.3333\ldots$ (price units).

For this paper only, append a synthetic continuation. The additional values are illustrative outcome data, not observations from a real market or a change to the canonical matching dataset.

| Bar | Price | Role |
|---:|---:|---|
| 5 | 115 | Triggering anchor |
| 6 | 114 | Assumed confirmation and decision availability |
| 7 | 116 | Assumed eligible entry |
| 8 | 119 | Post-entry observation |
| 9 | 113 | Post-entry observation |
| 10 | 121 | Post-entry observation |
| 11 | 118 | Four-bar horizon endpoint |

Assume a positive directional hypothesis, entry at bar 7, and no missing observations. The four-bar outcome is $(118-116)/116=1.7241\%$. MFE is $(121-116)/116=4.3103\%$, and MAE is $(116-113)/116=2.5862\%$. The first observed favorable crossing of 2% occurs at bar 8; the maximum favorable excursion occurs at bar 10.

The anchor-relative endpoint return is $(118-115)/115=2.6087\%$. It differs from the prospective outcome because it uses an earlier reference. The difference illustrates why anchor geometry cannot define an executable entry automatically.

If the benchmark rises 1% over the same entry-to-endpoint interval, arithmetic excess return is 0.7241 percentage points. Under a purely illustrative round-trip cost of 0.20% of entry notional, the simple net long outcome is 1.5241%. These calculations are hand-checkable demonstrations, not measured strategy results.

## 9. Execution-aware outcome perspectives

An observed price return and a realizable trading outcome are separate objects. For a simple long trade with quantity $q>0$, executable entry and exit prices $p_{buy}$ and $p_{sell}$, and total explicit costs $K$, define

$$\mathrm{PnL}=q(p_{sell}-p_{buy})-K.$$

A return on entry notional divides this by $q p_{buy}$. A portfolio return instead requires a capital allocation and accounting convention. Bid-ask spread, slippage, fees, financing, borrowing and execution-induced market impact should be modeled without double counting costs already embedded in executable prices.

The MVP should produce descriptive outcomes first, then a clearly labeled execution scenario. A signal at an unavailable price, an unfilled order, a halted instrument or an infeasible short must not be recorded as a completed trade. Actual execution feasibility requires data and assumptions beyond curve matching.

## 10. Outcome data quality and censoring

Corporate actions, dividends, splits, symbol changes and delistings can distort naive price comparisons. Specify whether the outcome is a price return or total return, use consistent adjustments, and preserve point-in-time availability for recognition inputs. A later adjustment must not introduce information into an earlier decision.

A horizon that extends beyond the available dataset is right-censored. A missing benchmark can invalidate excess return while leaving raw return available. A trading halt may make an execution scenario unavailable even when descriptive prices exist. These are different states, not zero returns.

Recommended statuses are COMPLETE, PARTIAL, CENSORED, UNAVAILABLE and AMBIGUOUS, with metric-level reasons. Report denominators and coverage for every aggregation. Retain delisted instruments where the data permit; otherwise disclose the resulting selection limitations.

## 11. Outcome CCC and structural organization

The proposed outcome CCC record organizes computed attributes and their provenance around an occurrence. It can contain the horizon, entry reference, raw and directional returns, MFE, MAE, threshold crossing times, benchmark-relative measures, cost scenario and coverage.

A useful separation is between immutable source observations, derived measurement values and qualification decisions. Each derived value identifies its method and input versions. The same occurrence can then be viewed through multiple measurement perspectives without overwriting the original evidence.

An impact scoring tree may organize direction, magnitude, persistence, adverse excursion and execution feasibility for a declared research purpose. Its weights and thresholds are policy choices, not universal measures of market quality. Keep the vector of underlying measurements accessible, and do not merge this tree with the morphological scoring tree of MCPMA-009.

## 12. Multiple occurrences and conditional comparisons

For a pattern version and horizon, aggregate the outcome records using sample count, coverage, mean, median, quantiles, dispersion and favorable/adverse/neutral proportions. Report the number of distinct instruments and time periods. Tail behavior and adverse excursion can matter even when the average return is positive.

Overlapping occurrences may share the same future price observations. Multiple patterns may also identify the same market episode. These are legitimate research relationships but not independent statistical samples. Preserve all occurrence identities and separately define clustering, deduplication or weighting policies for analysis.

A useful comparison is between high and low morphological similarity bands, or between different predeclared event contexts. Such comparisons can generate hypotheses about whether shape similarity carries information about future outcomes. They do not establish that the pattern caused the difference. Use time-aware uncertainty estimation and matched or otherwise appropriate baselines in subsequent validation.

## 13. Per-event interference and differential branching

A structurally similar pattern may be followed by different outcomes under different market conditions. Examples include scheduled earnings announcements, changes in liquidity, broad-market moves and macroeconomic releases.

Separate context known by decision time from events observed only afterward. The latter can support retrospective explanation and new hypotheses, but must not become a historical decision feature without a valid availability rule.

A proposed growing workflow is: measure outcomes, locate systematic residual differences, propose a context-conditioned branch, validate it on independent evidence, and retain or reject the branch. This is the market application of finding interference and branching. Avoid creating a new branch for every unusual outcome; require adequate evidence, stability and a complexity budget. See [MCPMA-014](MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md).

## 14. Measurement algorithm and FIU interface

The measurement layer can be implemented as a separately versioned Flow Intelligence Unit (FIU), with a stable input/output contract and replaceable measurement methods.

```text
measureImpact(occurrence, marketSnapshot, policy):
    validate occurrence identity and evidence provenance
    resolve anchor, confirmation and decision clocks
    resolve eligible entry under policy
    for each declared horizon:
        resolve endpoint and observation coverage
        compute available raw and directional outcomes
        compute path measures if coverage permits
        align benchmark if requested
        evaluate execution scenario if requested and feasible
        emit metric values, status, reasons and method versions
    return outcome records linked to occurrence
```

The function must not read outcome data to revise the occurrence's historical qualification. Any later learning process proposes a new method version and evaluates it separately. An outcome record can be recomputed when data corrections or measurement policies change; preserve lineage and invalidate only dependent results.

## 15. From outcome evidence to growing method intelligence

Historical outcome records support more than a report of average returns. They can help localize residuals between expected and observed behavior, identify candidate context distinctions, compare measurement methods and propose new pattern families.

For example, two patterns may have similar endpoint returns but different adverse excursions. A researcher may propose a path-sensitive qualification or a conditional method. The proposal is not automatically accepted: it must be tested against independent data and an explicit research objective.

The proposed architecture separates method proposal, execution and validation. Outcome measurements feed proposal generation; they do not grant validation authority. This separation is especially important for LLM-assisted research, where plausible explanations can be generated much faster than they can be verified.

A growing repository may retain successful, unsuccessful and inconclusive experiments, including the settings and evidence that produced them. Negative evidence is useful for avoiding repeated failures and for locating method boundaries.

## 16. MVP acceptance and empirical handoff

The first implementation should be small enough to audit by hand. Begin with one instrument, one pattern version, fixed trading-bar horizons, a deterministic entry convention, simple returns and observed-path excursions. Add benchmark and cost scenarios only when the corresponding data and assumptions are explicit.

| Test | Acceptance criterion |
|---|---|
| Canonical synthetic continuation | Reproduce Section 8 within declared numerical tolerance |
| Clock separation | No prospective entry before decision availability |
| Future-data mutation | Changing post-decision prices changes outcomes, not the frozen occurrence |
| Missing horizon | Emit censored or unavailable status, never a fabricated zero |
| Direction reversal | Signed endpoint outcome reverses; favorable/adverse excursions exchange |
| Benchmark alignment | Use identical interval and compatible return convention |
| Overlapping occurrences | Preserve identity and expose dependence to aggregation |
| Policy revision | Recompute affected outcomes with traceable version lineage |

These are proposed acceptance tests, not completed test results. Market effectiveness requires a separate protocol with chronological discovery and evaluation partitions, baseline comparisons, transaction-cost sensitivity, uncertainty and multiple-testing controls. A descriptive outcome table is not a backtest validation report.

## 17. Conclusion and repository connections

Market Impact Measurement turns a qualified occurrence into a reusable, evidence-bearing market research object. The essential design principle is to preserve the distinction between geometric reference, information availability, observed outcome and validated economic usefulness. A matching engine may be mathematically correct while the matched patterns have no useful predictive relationship. Conversely, careful outcome measurement can reveal promising hypotheses without establishing their reliability.

The proposed layer creates an engineering bridge from the three-phase matching pipeline to independent market validation, conditional pattern branching and growing research intelligence. Its contribution is a measurement contract and research architecture; empirical performance remains open.

Related repository assets (planned relative paths):

- [MCPMA-002 — Research objects and objectives](MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md)
- [MCPMA-009 — Structural similarity scoring](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md)
- [MCPMA-010 — Three-phase integration](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [MCPMA-012 — Effectiveness and empirical validation](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md)
- [SPEC-011 — Market impact and effectiveness evaluation](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md)
- [EX-011 — Pattern impact and effectiveness lab](../examples/EX-011-Pattern-Impact-and-Effectiveness-Lab.md)
- [Market validation and backtest protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md)

**Evidence boundary:** mathematical identities and synthetic calculations are distinguished from proposed engineering policies and empirical hypotheses. No live market dataset, execution simulation or performance benchmark was used in this paper.
