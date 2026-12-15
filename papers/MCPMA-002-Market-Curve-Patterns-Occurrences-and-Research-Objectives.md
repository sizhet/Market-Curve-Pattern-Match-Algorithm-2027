# Market Curve Patterns, Occurrences, and Research Objectives

## From a visual market hypothesis to a reproducible research contract

**Research series:** MCPMA-2027 · **Paper:** MCPMA-002 · **Version:** v0.1.0\
**Status:** Mathematical definitions and proposed engineering contract; empirical validation pending.

![Target patterns and market curve occurrences](../figures/Fig-002-Target-Patterns-and-Market-Curve-Occurrences.png)

## Abstract

A market curve pattern is useful for systematic research only when its structural definition, occurrence criteria, observation conditions, and evaluation objectives are explicit. This paper defines the principal objects of the Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027): market curves, target patterns, candidates, qualified occurrences, triggering anchors, market outcomes, and effectiveness evidence. It separates the search for similar historical structures from the measurement of subsequent outcomes and the independent validation of market hypotheses. A versioned research contract connects the three-phase matching architecture to practical market investigations across instruments, time scales, and event conditions. Particular attention is given to reference systems, occurrence identity, temporal availability, overlapping matches, and the meaning of completeness and accuracy. The objective is to enable market practitioners to express research questions and model engineers to implement and test them without confusing structural resemblance with predictive evidence.

**Keywords:** market curve, target pattern, occurrence, triggering anchor, pattern recognition, market impact, effectiveness, accuracy, research contract.

## 1. The practical research question

A practitioner observes a sequence of rallies and pullbacks followed by a triggering movement. The immediate question is not necessarily whether to buy or sell. It is whether similar configurations have appeared before, under what conditions, and with what subsequent outcomes.

The proposed research workflow answers five questions:

1.  What exactly constitutes the target pattern?
2.  Where does it occur in the declared market data universe?
3.  How closely does each occurrence resemble the target?
4.  What happened after each occurrence became observable?
5.  Does the resulting market hypothesis survive independent validation?

The first three questions concern structural recognition. The fourth concerns outcome measurement. The fifth concerns empirical effectiveness. A system that answers only the first three can still be valuable as a search and research tool, even if no predictive advantage is established.

## 2. Market curve as an evidence object

Represent a market curve as an ordered sequence:

$$
C = ((t_0,y_0),\ldots,(t_m,y_m)),\qquad t_0<\cdots<t_m.
$$

Here $t_i$ is the observation timestamp and $y_i$ is a declared price or other market measure. A curve is not merely an array of numbers. Its evidence contract includes instrument identity, venue, currency, sampling frequency, session calendar, price convention, data source, adjustment policy, and data version.

A close-price curve, an intraday trade-price curve, and a total-return series are different research objects. They must not be silently interchanged. Corporate actions, trading halts, missing observations, and stale quotes require explicit handling. Adjusted historical data must be appropriate to the research purpose and must not introduce information unavailable at the simulated decision time.

A perspective specifies how the curve is observed: time resolution, smoothing, VIP extraction, normalization, and structural qualification. Multiple perspectives may coexist over the same underlying evidence.

## 3. Target pattern as a versioned structural hypothesis

A target pattern is a reusable specification of a structure to be searched for, rather than merely a screenshot or a fixed array of prices. Define a proposed target object as

$$
T=(E,A,R,Q,M,V),
$$

where:

  ---------------------------------------------------------------------------------------------------------
  Member                              Meaning
  ----------------------------------- ---------------------------------------------------------------------
  E                                   Ordered event structure and associated CCC evidence

  A                                   Triggering-anchor role and admissible anchor rules

  R                                   Reference and normalization policies

  Q                                   Qualification constraints, including optional events and tolerances

  M                                   Matching and scoring method references

  V                                   Pattern identity and version
  ---------------------------------------------------------------------------------------------------------

A target may originate from a historical example, a practitioner-defined configuration, a synthetic construction, or a later pattern discovery method. Its origin must be recorded. A historical example used to design the target belongs to the development evidence, not an independent test set.

Separate mandatory structure from optional structure. For example, a practitioner may require two qualified valleys and a triggering rise, while allowing a minor intervening fluctuation. This distinction becomes an engineering input to the dynamic filler policy rather than an informal visual judgment.

## 4. VIP events and the event language

VIPs are qualified structural events extracted under a declared perspective. The initial vocabulary is P (Peak), V (Valley), C (Cliff), and F (Filler). A cliff may be an interval; the extraction contract must define its relation to point events. The anchor is a role assigned to an event, not an additional mandatory event type.

The searchable event word is deliberately compact. Its associated CCC retains the underlying price, time, prominence, direction, duration, quality, and provenance. A word can be downgraded to Filler for one search without deleting its evidence or changing its original type.

This distinction enables the practitioner to specify a structural idea and the engineer to implement an efficient search representation. See [MCPMA-003](MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md) and [MCPMA-006](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md).

## 5. Two reference systems, one underlying curve

Phase 1 uses adjacent-point differences $d_i=y_i-y_{i-1}$ to describe local transitions independently of the eventual anchor. Phase 2 uses anchor-relative differences $z_i=y_i-y_a$ after a candidate anchor $a$ has been established. These representations share underlying evidence but serve different responsibilities.

For a retained sequence after filler qualification, adjacent differences must be computed between retained neighbors, not copied blindly from the original sequence. Anchor-relative geometry may be recovered from cumulative adjacent differences or directly from original prices.

Both representations are invariant to additive price translation; neither raw difference representation is invariant to multiplicative scaling. Cross-instrument comparison therefore requires an explicit choice of absolute, relative-price, log-price, volatility-adjusted, or other qualified measurement policy. Such policies must be tested rather than assumed interchangeable.

See [MCPMA-004](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md).

## 6. Candidate versus qualified occurrence

A candidate is an interval and anchor hypothesis returned by localization. It is not yet a recognized occurrence. Phase 2 may pass, reject, or leave it undetermined; Phase 3 then establishes structural correspondence and fine qualification where sufficient evidence exists.

A proposed occurrence record contains:

  -------------------------------------------------------------------------------------------------
  Field                               Responsibility
  ----------------------------------- -------------------------------------------------------------
  occurrence_id                       Stable identity within a declared versioned search contract

  target_id, target_version           Target specification used

  curve_id, data_version              Source evidence

  start_time, end_time                Matched structural interval

  anchor_time                         Triggering-anchor event time

  available_time                      Earliest time all required matching evidence is available

  correspondence                      Mapping between target and observed members

  similarity, confidence              Structural score and evidence qualification, separately

  residuals                           Unexplained or mismatched structure

  status                              Candidate, rejected, undetermined, or qualified

  method_versions                     Extraction, search, filter, and matching policies
  -------------------------------------------------------------------------------------------------

Similarity is not a probability unless explicitly calibrated as such. Confidence is not a substitute for similarity. Missing evidence must not automatically be treated as evidence of absence.

## 7. Occurrence identity and overlap

Two search paths may identify the same interval and anchor. Conversely, overlapping intervals can represent distinct legitimate occurrences. The MVP should deduplicate identical target-version, curve-version, interval, and anchor combinations while retaining provenance. If multiple correspondences exist for the same key, retain alternatives or apply a declared deterministic selection policy.

Do not automatically discard overlapping occurrences. A separate evaluation policy may cluster them, choose non-overlapping observations, or account for dependence statistically. Recognition and statistical sampling have different responsibilities.

A change in target version, extraction settings, or source data can change the occurrence population. Preserve historical result versions rather than silently overwriting them.

## 8. Triggering time and evidence availability

Distinguish three times:

-   **Event time:** when the triggering movement occurred.
-   **Confirmation time:** when the event or required VIP structure can be confirmed.
-   **Decision-available time:** when all required evidence and processing results are available to the intended decision process.

For example, a peak at day 10 may require observations through day 12 to qualify as a peak. A retrospective occurrence can be located at day 10, but a simulated actionable outcome must not assume that the confirmation was available on day 10.

If a target uses a structural interval extending beyond its anchor, its decision-available time must reflect that fact. The anchor is a geometric reference, not automatically an executable trading timestamp.

## 9. Canonical example

Use the shared synthetic six-VIP sequence, with equal illustrative time spacing:

  Event               Price   Adjacent delta   Anchor delta
  ----------------- ------- ---------------- --------------
  V0                    100              ---            -15
  P1                    110              +10             -5
  V2                    103               -7            -12
  P3                    112               +9             -3
  V4                    106               -6             -9
  A (anchor role)       115               +9              0

The final event carries the anchor role; its event type must be determined by the extraction policy. With all six VIPs included, the average is $646/6=107.666\ldots$ and the Half-Magnitude is $115-646/6=7.333\ldots$.

Consider three synthetic candidates:

  ------------------------------------------------------------------------------------------------------------------------------
  Candidate               Prices                         Interpretation
  ----------------------- ------------------------------ -----------------------------------------------------------------------
  A                       120, 130, 123, 132, 126, 135   Exact additive translation; same deltas and Half-Magnitude

  B                       200, 220, 206, 224, 212, 230   Multiplicative scaling; raw deltas and Half-Magnitude double

  C                       100, 108, 105, 111, 107, 115   Same sum and anchor; same Half-Magnitude but different local geometry
  ------------------------------------------------------------------------------------------------------------------------------

Candidate C illustrates why a frame statistic cannot establish fine structural equivalence. Candidate B illustrates why normalization is a research setting rather than an implicit assumption. None of these synthetic sequences supplies evidence of market profitability.

## 10. Three independent research objectives

### 10.1 Recognition and matching accuracy

Given a declared reference population of labeled occurrences, measure localization recall, final precision, and final recall. For example, precision is TP/(TP+FP) and recall is TP/(TP+FN), when denominators are nonzero. Define the matching rule between predicted and labeled intervals and anchors before computing these metrics. Synthetic ground truth and independently adjudicated real-market labels serve different purposes.

Phase 2 false rejection should be measured among candidates that satisfy the declared reference qualification. A high rejection rate alone is not a success criterion. Heuristic pruning may sacrifice completeness; exact pruning requires a valid necessary condition.

### 10.2 Market impact measurement

For a positive reference price and a declared horizon h, a simple descriptive forward return is

$$
R_h=\frac{y(t_d+h)}{y(t_d)}-1,
$$

where $t_d$ is the decision-available reference time and the sampling policy defines the endpoint. Other measures include direction, benchmark-relative return, maximum favorable and adverse excursion, volatility, and persistence. Specify handling of unavailable endpoints, delistings, session boundaries, and corporate actions.

In this repository, market impact initially means observed subsequent market behavior, not a proven causal effect of the pattern or the effect of placing an order. A causal claim requires a separate identification design.

### 10.3 Effectiveness and predictive accuracy

An effectiveness hypothesis specifies an outcome, horizon, comparison baseline, eligible population, and evaluation rule. For example, a directional hypothesis might predict positive benchmark-relative return over a fixed horizon. Directional accuracy is then the fraction of eligible predictions meeting that predeclared outcome rule, with ties and abstentions explicitly handled.

Report effect sizes, uncertainty, sample counts, and coverage alongside accuracy. A strategy-level evaluation additionally requires execution assumptions, transaction costs, risk constraints, and portfolio rules. A high directional accuracy can coexist with negative economic returns.

## 11. Multi-pattern and multi-curve research

For target set $\mathcal{T}$ and curve set $\mathcal{C}$, the research object is a collection of qualified target--curve--occurrence relationships. A sparse relation is preferable to assuming that every target has an occurrence in every curve.

The same evidence may be organized by target, instrument, occurrence, event condition, or method. Scoring trees can provide hierarchical views of these relationships, but shared occurrences should retain stable identifiers to prevent accidental duplication. This supports both practitioner queries and reusable engineering computations.

## 12. Per-event interference and conditional hypotheses

A structurally similar occurrence may arise under different market conditions. Earnings announcements, macroeconomic releases, liquidity conditions, or other recorded events can be attached as contextual evidence. Separate morphological differences, contextual differences, and outcome differences.

A conditional pattern variant is a hypothesis that a particular condition changes recognition requirements or outcome behavior. Discovering such a difference may motivate a differential branch, but branch creation must be qualified by evidence quality, sample sufficiency, independent validation, and complexity cost. Event association is not proof of causality. Context used for a prediction must be available at the decision time.

## 13. Search completeness and computational responsibility

"All occurrences" is a contract-relative objective. Define the instrument universe, date range, perspective, candidate interval rules, anchor policy, and final qualification predicate. Exhaustive completeness means recovering every occurrence satisfying that predicate in the declared universe. A heuristic pipeline should report measured recall and limitations instead of claiming exhaustive completeness.

  ---------------------------------------------------------------------------------------------------------------
  Stage                   Research responsibility                Principal evidence
  ----------------------- -------------------------------------- ------------------------------------------------
  Phase 1                 Locate plausible candidates            Event words, adjacent deltas, filler decisions

  Phase 2                 Qualify geometry at low cost           Anchor, VIP frame, Half-Magnitude

  Phase 3                 Establish fine structural similarity   Correspondence, scoring tree, residuals

  Evaluation              Investigate market outcomes            Time-qualified outcome and context evidence
  ---------------------------------------------------------------------------------------------------------------

A downstream stage may request upstream evidence when a residual cannot be resolved locally. This does not require every stage to use the same metric or settings.

## 14. Research contract for a practitioner query

Before running a study, record the following minimal contract:

``` yaml
study_id: synthetic-walkthrough-v1
target_id: canonical-six-vip
target_version: 0.1.0
universe: synthetic-curves
perspective: fixed-vip-example
reference_policy: raw-price-deltas
anchor_policy: designated-final-event
filler_policy: disabled-for-baseline
frame_policy: six-vip-inclusive
matching_policy: versioned-structural-score
outcome_horizon: null
purpose: mathematical-recognition-only
```

This is illustrative metadata, not an implemented configuration schema. A real-market study must additionally declare date ranges, point-in-time universe membership, data provenance, outcome horizon, baseline, development and test partitions, and execution assumptions where relevant.

## 15. Validation and acceptance criteria

The first engineering release should demonstrate that target and occurrence records are reproducible; synthetic translations and scaling behave as mathematically specified; candidate and qualified statuses remain distinct; duplicate search paths do not inflate counts; and event, confirmation, and availability times are preserved.

Subsequent market studies should use chronological development and independent evaluation partitions, account for overlapping outcome windows, avoid survivorship and look-ahead bias, and control repeated hypothesis testing. Report failed hypotheses as well as successful ones. Numerical performance thresholds should be predeclared for each experiment, not invented after inspecting results.

## 16. Open research and relay

Open questions include the best normalization across instruments, the stability of VIP extraction across perspectives, occurrence equivalence under alternative correspondences, the appropriate treatment of overlapping events, and the conditions under which contextual branching improves out-of-sample results.

Market practitioners can contribute explicit target definitions, contextual hypotheses, and counterexamples. Engineers can contribute extraction methods, search implementations, scoring policies, and reproducible validation protocols. Both can contribute versioned evidence without claiming that a proposed pattern is a trading recommendation.

## 17. Related repository assets

-   [MCPMA-001 --- Overview](MCPMA-001-Market-Curve-Pattern-Matching-Algorithm-2027-Overview.md)
-   [MCPMA-011 --- Market impact measurement](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md)
-   [MCPMA-012 --- Effectiveness and empirical validation](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md)
-   [SPEC-003 --- Target and occurrence data model](../specs/SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md)
-   [EX-001 --- Simple pattern walkthrough](../examples/EX-001-A-Simple-Market-Curve-Pattern-Walkthrough.md)
-   [Market validation protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md)

These links refer to planned repository assets; some may not yet exist during staged generation.

## Conclusion

A market pattern becomes an engineering research object when its definition, evidence, qualification, identity, and evaluation contract are explicit. MCPMA-2027 separates locating a structure, qualifying its resemblance, measuring subsequent market behavior, and validating a market hypothesis. This separation enables practitioners and engineers to collaborate on reproducible research while preserving the boundary between mathematical recognition and empirical market effectiveness.
