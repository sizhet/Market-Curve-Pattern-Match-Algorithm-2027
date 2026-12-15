# VIP Events and Market Curve Event Language

## From continuous-looking price curves to searchable structural words

**Research series:** MCPMA-2027 · **Paper:** MCPMA-003 · **Version:** v0.1.0  
**Status:** Mathematical definitions and proposed engineering methods; implementation and empirical validation pending.

<figure>
<img src="../figures/Fig-003-VIP-Events-and-Market-Curve-Event-Language.png" alt="VIP events and market curve event language" />
<figcaption aria-hidden="true">VIP events and market curve event language</figcaption>
</figure>

## Abstract

Market curves contain many observations but relatively few events that are important to a particular structural search. This paper proposes a compact Market Curve Event Language based on qualified important points and intervals (VIP Events): Peak (P), Valley (V), Cliff (C), and Filler (F). A searchable word represents an event’s structural type, while its associated CCC retains numerical evidence, temporal information, qualification, and provenance. This separation permits generic sequence localization without requiring a triggering anchor to be known in advance. Adjacent-point differences provide local geometric evidence; anchor-relative geometry is reserved for subsequent framing. Perspective-dependent extraction, reversible filler qualification, and explicit missing-evidence handling enable a controlled transition from aligned market patterns to more general time-series matching. The objective is a practical language and data contract for practitioners and engineers, not a claim of predictive profitability.

**Keywords:** VIP, event language, peak, valley, cliff, filler, adjacent delta, CCC, perspective, sequence search, language scaling.

## 1. Why a curve needs a language

A practitioner may describe a pattern as two rallies separated by pullbacks, followed by a triggering rise. A computer receiving thousands of prices does not automatically possess this description. It must establish which changes matter, encode their relationships, and preserve enough evidence to check whether the description is appropriate.

The proposed language is a bridge between visual market experience and generic sequence search. It does not replace the curve. It creates a searchable view over it. A compact alphabet reduces the amount of information needed for first-phase localization, while richer evidence remains available for later qualification.

This is an application of Language Scaling in the Structural Intelligence (SI) research program: a domain-specific vocabulary and its associated evidence can make additional classes of computation accessible to reusable language-processing machinery. The benefit must be measured rather than assumed.

## 2. Four representation layers

| Layer         | Object                         | Responsibility                                               |
|---------------|--------------------------------|--------------------------------------------------------------|
| Evidence      | Raw market curve               | Preserve observations and provenance                         |
| Extraction    | VIP events                     | Identify meaningful points and intervals under a perspective |
| Language      | Event words                    | Provide compact searchable structural symbols                |
| Qualification | Event CCC and control settings | Preserve geometry, quality, uncertainty and policy decisions |

The four layers are related but not interchangeable. A word is not a complete event, and an event is not a complete market observation. The original evidence remains authoritative when a downstream residual requires re-examination.

Let the curve be $C=((t_0,y_0),\ldots,(t_m,y_m))$, with strictly increasing timestamps. A versioned extraction method $E_\pi$ produces an ordered event collection under perspective $\pi$. A language projection $L_\pi$ maps that collection to a sequence of words. Neither operation is necessarily invertible.

## 3. Initial event vocabulary

| Symbol | Meaning | Structural interpretation                                               |
|--------|---------|-------------------------------------------------------------------------|
| P      | Peak    | Qualified local high or reversal from rising to falling                 |
| V      | Valley  | Qualified local low or reversal from falling to rising                  |
| C      | Cliff   | Qualified rapid or abrupt directional movement over a declared interval |
| F      | Filler  | Evidence not required as a primary structural word under a given policy |

VIP is used here as the project’s label for important curve points and events; the event abstraction deliberately includes intervals as well as points. F is a language qualification, not necessarily an intrinsic geometric class. A triggering anchor is a role assigned to a qualified event or declared observation, not a fifth compulsory event type.

A cliff carries direction (up or down) in its CCC. A future vocabulary may expose direction as separate tokens, but the MVP alphabet remains P/V/C/F. External news and macroeconomic events are separate contextual objects, not automatically C tokens.

## 4. Peak and valley extraction

For a simple strict three-point detector, an interior sample is a peak candidate if $y_{i-1}<y_i>y_{i+1}$, and a valley candidate if $y_{i-1}>y_i<y_{i+1}$. These tests identify candidates, not necessarily important events.

A more useful MVP uses a declared neighborhood, minimum prominence, minimum separation, and optional smoothing. For a peak candidate at index $i$, a simple local prominence proxy is

$$p_i=y_i-\max(\min_{j\in W_L}y_j,\min_{j\in W_R}y_j).$$

For a valley, use the same formula on the negated curve. The left and right windows must be nonempty and defined in the perspective. This is a local proxy, not a universal definition of topographic prominence. Retain a candidate when its proxy meets a declared threshold and other quality conditions.

Flat extrema require deterministic plateau rules: for example, use the last sample of a plateau as its representative, record the full interval, and confirm only after the subsequent directional observation. Endpoints require explicit roles or boundary rules; they cannot be certified as two-sided extrema without additional evidence.

A causal implementation records the right-window confirmation delay. A retrospective extractor may use future observations for labeling, but its outputs must not be treated as available earlier in a market replay.

## 5. Cliff extraction and interval semantics

For an interval $[i,j]$ with $j>i$, define displacement $d=y_j-y_i$, duration $h=t_j-t_i$, and average slope $s=d/h$. A candidate cliff may be qualified by minimum absolute displacement, maximum duration, minimum absolute slope, and a direction-consistency criterion. For example, directional efficiency can be measured by

$$\eta=\frac{|y_j-y_i|}{\sum_{k=i+1}^{j}|y_k-y_{k-1}|}$$

when the denominator is positive. This lies between zero and one. A high value indicates relatively direct movement, not economic causation.

Thresholds depend on price units, sampling frequency, volatility and perspective. A discontinuity caused by a split, data outage or session gap must not silently become a market cliff. Preserve the gap or adjustment evidence.

Cliffs can overlap peaks and valleys. The MVP should preserve both in the evidence layer and use a deterministic language projection: for example, attach a cliff interval to its terminal point and emit C before the terminal P or V when both are retained. Equal-time words require a stable secondary order. For point-to-point delta calculations use declared point representatives; do not count overlapping interval endpoints twice in a VIP frame. Alternative interval-aware matching is a later method.

## 6. Filler as a contextual qualification

Not every local extremum deserves equal search responsibility. A small fluctuation may be a meaningful P or V in a fine perspective but F in a coarser search. Distinguish intrinsic event type from effective search type.

The proposed interface is:

``` cpp
bool isFiller(const EventWord& w, const SearchControlPlane& cp);
```

A policy can use prominence, local noise, confidence, duration, target constraints, and protected anchor roles. It must record its version and reason for downgrade. The search engine must enforce sequence-level budgets separately (or through explicit search state): maximum skipped events, consecutive skips, elapsed time and optionally skipped variation. A pure word predicate alone cannot enforce a cumulative budget.

A downgrade is reversible. Preserve the original P/V/C, CCC and source reference. Filler qualification for Phase 1 does not automatically remove the event from Phase 2 framing or Phase 3 comparison.

If weak events are skipped, the effective adjacent difference between retained points is recomputed from their prices or by summing the original differences. For example, 110 → 109 → 111 → 103 has local differences −1, +2, −8; skipping the middle two points yields 110 → 103 and difference −7, not −8.

Prequalification is a simple deterministic MVP. A mismatch-only greedy skip rule may consume a weak same-type word prematurely; bounded alternative alignments should be tested where optional events are ambiguous. See [MCPMA-006](MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md).

## 7. Event CCC and searchable words

CCC is used here as the SI evidence representation associated with a structural object. This paper specifies the required event fields without assuming a particular storage engine.

| Field                                              | Purpose                                                  |
|----------------------------------------------------|----------------------------------------------------------|
| event_id, curve_id                                 | Stable identity and source linkage                       |
| original_type, effective_type                      | Geometry versus search qualification                     |
| start_time, end_time, representative_time          | Point or interval geometry                               |
| representative_price, start_price, end_price       | Numerical evidence                                       |
| prominence, displacement, duration, slope          | Declared structural measures; nullable when inapplicable |
| quality, confidence, quality_reason                | Evidence and qualification state                         |
| occurrence_time, confirmation_time, available_time | Temporal availability                                    |
| perspective_id, extraction_version, policy_version | Reproducibility                                          |
| source_indices, data_version                       | Drill-down to original observations                      |
| anchor_role, protected                             | Candidate-specific role and protection                   |

Confidence is not a calibrated probability unless calibration has been demonstrated. Unknown fields must be represented explicitly rather than replaced with zero. Candidate-specific roles and effective types should be stored as views or qualification records, not overwrite shared event evidence.

A compact token can be just P/V/C/F. Optional quantized local magnitude or duration bins can be added in a versioned composite encoding. Such bins introduce boundary effects; neighboring-bin search or tolerance-aware comparison may be needed to protect recall. A stable alphabet and explicit token schema permit inverted indexes, n-gram indexes and generic sequence-search implementations.

## 8. Adjacent Delta and anchor-independent localization

For ordered point representatives $q_0,\ldots,q_n$ with prices $z_i$, define

$$d_i=z_i-z_{i-1},\qquad i=1,\ldots,n.$$

The first point has no preceding in-pattern delta. An index may retain its preceding external edge, but a query must not require that edge unless the target explicitly includes it.

Adjacent differences are invariant to additive price translation. They are not invariant to multiplicative scaling. Relative returns, log differences and volatility-normalized differences are alternative perspectives with distinct semantics; they must not be mixed silently. Phase 1 can use type-only search or tolerant local-delta qualification, depending on recall requirements.

The important property is that local differences can be computed before any candidate triggering anchor is identified. Phase 2 uses a different reference: $z_i-z_a$. For $i<a$, this equals $-\sum_{k=i+1}^{a}d_k$. The shared evidence is compatible with both representations, but their computational responsibilities differ. See [MCPMA-004](MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md).

## 9. Canonical example

Use the shared synthetic dataset, with equally spaced event representatives for illustration. The initial V is a declared boundary role and the terminal anchor is a declared triggering observation, not automatically a confirmed two-sided peak.

| Event | Price | Adjacent delta | Anchor-relative delta |
|-------|------:|---------------:|----------------------:|
| V0    |   100 |              — |                   −15 |
| P1    |   110 |            +10 |                    −5 |
| V2    |   103 |             −7 |                   −12 |
| P3    |   112 |             +9 |                    −3 |
| V4    |   106 |             −6 |                    −9 |
| A     |   115 |             +9 |                     0 |

The anchor’s language type is assigned by the declared extraction rule; A is a display role, not a new vocabulary symbol. If a later observation confirms a peak, the full word sequence may be V P V P V P with the final P carrying the anchor role. If the trigger is a qualified rising cliff, its token may instead be C under a declared interval rule. Without either qualification, retain the trigger as an explicit candidate boundary rather than inventing a VIP label.

The six prices sum to 646. Under the canonical frame convention including the anchor, the mean is $646/6=107.6667$ and Half-Magnitude is $115-646/6=7.3333$. These values belong to Phase 2, not the language search requirement.

A translated candidate with all prices increased by 20 has the same adjacent and anchor differences. A candidate with all displacements doubled has the same directional sequence but doubled differences. This illustrates why symbolic resemblance is not sufficient for geometric qualification.

## 10. Perspective and Control Plane

A perspective is a versioned observation and representation contract. It may specify sampling, smoothing, prominence window, threshold, minimum separation, cliff duration, normalization, overlap projection, and token quantization. A search policy adds target-specific qualification and filler budgets.

A fine perspective may reveal small alternating extrema that a coarse perspective suppresses. Neither is universally correct. Preserve links between representations and source intervals; do not assume that events in different perspectives correspond one-to-one.

The proposed MVP uses fixed, human-defined perspectives and deterministic settings. Later method learning can propose and compare alternative perspectives using independent validation. Changes to extraction or encoding may require index rebuilding or versioned coexistence. Search-time filler changes need not rebuild the raw evidence index if the index supports the relevant candidate retrieval policy.

## 11. Extraction-to-search workflow

``` text
validate curve and data version
select extraction perspective
identify point and interval candidates
qualify candidates and record confirmation times
resolve overlap and boundary representation
attach CCC and source references
emit stable base event words
build or update versioned sequence index
apply target-specific filler qualification during search
return candidates, correspondence hints and evidence references
```

A naive fixed-width neighborhood scan costs O(mw) for m samples and window width w; suitable rolling extrema structures can reduce this for fixed-window policies. Cliff enumeration can be expensive if all intervals are considered; constrain duration and candidate generation in the MVP. The compact word stream does not guarantee fast search by itself. Index selectivity, repeated tokens, optional events and candidate expansion determine actual performance.

## 12. Missing VIPs and near-aligned search

| Missing type | Interpretation                                   | Proposed response                           |
|--------------|--------------------------------------------------|---------------------------------------------|
| Observation  | Underlying samples unavailable                   | Recover evidence or mark unknown            |
| Recognition  | Evidence exists but detector missed event        | Local re-extraction                         |
| Perspective  | Event not qualified at current scale             | Compare another perspective                 |
| Structural   | Event genuinely absent under declared comparison | Record difference and use partial alignment |

Liquid, regularly sampled market curves may provide a favorable starting domain for aligned matching, but data completeness does not guarantee event correspondence. Gaps, threshold sensitivity and local fluctuations can change event sequences. The MVP should support strict aligned and bounded near-aligned matching; general unaligned matching remains a research extension.

Filler qualification handles some surplus events, not truly absent required events. If a strict Phase 1 query loses a candidate, later phases cannot recover it. Test bounded optional-token search or parallel perspectives where appropriate. Distinguish missing evidence from evidence of absence.

## 13. Temporal and market evidence safeguards

Store occurrence, confirmation and decision-available times separately. A valley requiring two future bars for confirmation cannot be used as a known valley at its occurrence time. Historical replay must reconstruct the information actually available at each decision point, including data revisions and adjustment policies.

Do not conflate VIP quality with market predictive power. A well-defined peak may be geometrically important but economically irrelevant. External events, outcomes and effectiveness evidence belong to separate evaluation objects and must not leak into historical search qualification unless the research protocol explicitly permits information available at that time.

## 14. Validation and acceptance criteria

| Test                 | Expected result or measured quantity                                  |
|----------------------|-----------------------------------------------------------------------|
| Translation          | Identical absolute adjacent deltas under additive shift               |
| Scaling              | Deltas scale; type stability only under compatible thresholds         |
| Plateau and boundary | Deterministic labels and explicit confirmation                        |
| Cliff overlap        | Stable order, no accidental duplicate frame representatives           |
| Filler downgrade     | Original evidence preserved; effective deltas recomputed              |
| Protected anchor     | Cannot be skipped by ordinary filler policy                           |
| Missing data         | Unknown evidence distinguished from structural absence                |
| Replay               | No token available before its confirmation and data availability      |
| Search quality       | Recall against declared ground truth, candidate expansion and latency |

Compare type-only, type-plus-delta, static filler and dynamic filler policies using the same data and candidate definitions. Report extraction cost, index size, update cost, search latency, recall and downstream workload. Evaluate robustness to sampling, noise, threshold changes and missing observations. Do not claim superiority before these tests.

## 15. Growing event language and research relay

Historical residuals may reveal that a vocabulary is too coarse, that a threshold is unstable, or that a filler policy discards important structure. The method-learning loop proposes alternatives, executes controlled comparisons, validates them and retains qualified versions. Candidate vocabulary extensions should remain compatible with existing evidence and carry explicit migration rules.

Market practitioners can contribute annotated patterns, counterexamples and meaningful event distinctions. Engineers can contribute extractors, token schemas, indexes and benchmark results. This division of responsibility supports collective learning without requiring every contributor to implement the entire system.

## 16. Related repository assets

- [MCPMA-002 — Patterns, occurrences and objectives](MCPMA-002-Market-Curve-Patterns-Occurrences-and-Research-Objectives.md)
- [MCPMA-005 — Event sequence search](MCPMA-005-Event-Sequence-Search-and-First-Phase-Localization.md)
- [SPEC-002 — VIP extraction and encoding](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)
- [EX-002 — Encoding lab](../examples/EX-002-Peak-Valley-Cliff-and-Filler-Encoding-Lab.md)
- [EXT-004 — Multi-scale perspectives](../extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md)
- [LMSI — Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)

Repository-relative links anticipate the planned v0.1.0 assets. Related-work and novelty comparisons are reserved for the research baseline document.

## 17. Conclusion

The Market Curve Event Language separates searchable structural words from their numerical and historical evidence. Its purpose is to make generic localization inexpensive and reusable while preserving the information needed for anchor-based framing and fine structural matching. A stable vocabulary, versioned perspectives, reversible qualification and explicit temporal availability form the initial engineering contract. The mathematical identities are directly checkable; the extraction quality, computational advantage and market usefulness remain empirical questions. The language is intended to grow through evidence, not through uncontrolled vocabulary expansion.
