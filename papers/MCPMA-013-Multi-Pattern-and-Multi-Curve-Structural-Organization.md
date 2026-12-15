# MCPMA-013 — Multi-Pattern and Multi-Curve Structural Organization

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering architecture; empirical and performance validation pending.  
**Audience:** Market practitioners, quantitative researchers, and model engineers.

## Abstract

A market researcher rarely searches for only one pattern in one price series. A practical system must search many patterns across many curves, preserve all qualified occurrences, compare their outcomes, and reuse the computations that support those results. This paper extends the three-phase MCPMA matching pipeline into a multi-pattern, multi-curve organizational architecture. It separates the underlying many-to-many evidence relations from the hierarchical views used to organize computation and research. Pattern-centric, curve-centric, occurrence-centric, event-centric, and method-centric perspectives can be constructed over shared evidence without requiring five independent matching systems. Recursive Flow Intelligence Units (FIUs), versioned Control Planes, sparse result relations, and differential trees provide proposed engineering mechanisms for scaling and growing the system. Morphological qualification remains independent of empirical market effectiveness.

![Multi-pattern and multi-curve organization](../figures/Fig-014-Multi-Pattern-and-Multi-Curve-Organization.png)

*Figure 14. Proposed shared matching substrate and multiple organizational perspectives. The illustration is a planned repository asset, not evidence of an implemented system.*

## 1. From a matching algorithm to a research system

The preceding papers establish a reusable matching procedure: locate candidate occurrences using Event Language, filter candidates using anchor-based geometric measurements, and qualify survivors through structural correspondence and scoring trees. A single invocation answers a narrow question: where does a specified pattern occur in a specified curve under a specified policy?

A practitioner typically asks broader questions. Which securities currently exhibit a particular pattern? Which patterns have occurred in a security during a historical interval? Which variants of a pattern family have different subsequent outcomes? Does a new recognition method recover occurrences missed by an older method?

These questions do not require a new matching algorithm for each research perspective. They require an organization of reusable matching computations, their results, and their evidence. The proposed architecture treats the three-phase matcher as a basic FIU and makes its composition a separate engineering responsibility.

## 2. Mathematical research objects

Let the versioned target library be $\mathcal P=\{P_1,\ldots,P_m\}$ and the curve collection be $\mathcal C=\{C_1,\ldots,C_n\}$. Each curve identifies an instrument, venue or data source, sampling interval, adjustment convention, observation window, and data revision. Multiple curves may describe the same instrument; they must not be assumed to be independent observations.

Let $\theta$ identify the complete matching policy, including extraction, encoding, framing, correspondence, scoring, and qualification versions. Define

$$\mathcal O_{ij}^{\theta}=\operatorname{Match}(P_i,C_j;\theta).$$

The result is a set of qualified occurrences, not merely a Boolean or a single best score. Each occurrence carries an interval, anchor, correspondence, evidence, score, and availability time. Candidate and rejected records may be retained separately for audit and learning.

A conceptual matrix $M_{ij}=\mathcal O_{ij}^{\theta}$ is useful for reasoning, but dense materialization is unnecessary. Sparse relations are preferable when most pairs have no qualified occurrences. An absent row is not automatically a negative result: it may indicate an unsearched pair, incomplete data, or a completed search with no match.

## 3. Shared evidence substrate

The underlying structure is a bipartite pattern–curve relation with occurrence records as edge instances. It is not inherently a tree. A single pair can have many occurrences, and a physical interval may qualify against several patterns or versions.

A proposed relational decomposition is:

| Relation | Key and principal content |
|---|---|
| Pattern | Pattern ID, version, source evidence, roles, settings |
| Curve | Curve ID, revision, instrument, resolution, adjustment |
| SearchRun | Pattern and curve scope, policy, coverage, completion status |
| Occurrence | Occurrence ID, pattern version, curve revision, interval, anchor, match evidence |
| EventAssociation | Occurrence ID, event ID, availability, relation and provenance |
| Outcome | Occurrence ID, outcome policy, horizon, benchmark, observed measurements |
| MethodEvidence | Method version, experiment ID, metrics, residuals, validation split |

A canonical occurrence identity may be derived from the pattern version, curve revision, interval, anchor and matching policy, with a correspondence discriminator when distinct correspondences are retained. A separate physical-episode identity can link overlapping or equivalent observations without erasing distinct pattern interpretations. Identity rules must be explicit and versioned.

## 4. Five organizational perspectives

| Perspective | Hierarchical view | Primary question |
|---|---|---|
| Pattern-centric | Pattern family → pattern → curve → occurrence | Where has this pattern appeared? |
| Curve-centric | Market → instrument → curve → pattern → occurrence | What structures appear in this market? |
| Occurrence-centric | Episode → pattern interpretation → correspondence → evidence | How should this episode be interpreted? |
| Event-centric | Event family → event → associated occurrences | How do outcomes vary with context? |
| Method-centric | Method family → version → run → residual | Which methods work, fail, or deserve revision? |

These are projections over shared records. They can be implemented as materialized views, query plans, or hierarchical indexes. A view should reference the canonical occurrence rather than silently creating a new observation. Cross-links are expected; forcing every entity into one exclusive parent would discard important relationships.

The choice of hierarchy is a Perspective controlled by the research question. A Pattern-centric view is convenient for screening, while a Method-centric view is useful for engineering validation. Neither is universally superior.

## 5. Recursive scoring trees and aggregation semantics

A pairwise scoring tree qualifies one candidate, as described in [MCPMA-009](MCPMA-009-Pairwise-Comparison-and-Structural-Similarity-Scoring-Trees.md). Higher-level trees can organize those results, but their nodes must declare what they aggregate.

For a group $G$ of qualified occurrences, a descriptive weighted similarity is

$$\bar s_G=\frac{\sum_{o\in G}w_o s_o}{\sum_{o\in G}w_o},\qquad w_o\ge0,\quad \sum w_o>0.$$

This is a mean of qualified similarity scores, not a probability of future profit or a measure of search completeness. A maximum score answers a different question from a mean, and neither substitutes for occurrence count or coverage. Scores should only be pooled across compatible scoring policies or after a validated calibration.

An aggregation node should retain its denominator, weighting rule, missingness, policy version, evidence references and aggregation semantics. A group with zero qualified occurrences has an undefined mean, not a mean of zero. Outcome trees and morphology trees must remain separately identifiable.

## 6. A canonical multi-pattern example

Use the established synthetic price sequence $A=[100,110,103,112,106,115]$ with the last point as anchor. For this arithmetic illustration all six points are included in the frame; actual VIP membership follows the extraction policy. Its adjacent deltas are $[10,-7,9,-6,9]$, and its signed Half-Magnitude is $115-646/6=22/3$.

Define a translated target variant $B=A+20$ and a scaled variant $D=2A$. Consider three synthetic curves containing exactly these respective windows. The following table gives the absolute Half-Magnitude difference, in price units, for every pair.

| Target / curve window | A | B | D |
|---|---:|---:|---:|
| A | 0 | 0 | 7.3333 |
| B | 0 | 0 | 7.3333 |
| D | 7.3333 | 7.3333 | 0 |

With an illustrative absolute threshold of 1, five pairs survive this particular scalar filter. Under anchor-relative normalization the results can differ: proportional scaling is removed, but additive translation generally is not. No final structural qualification follows from this table alone.

A and B have identical adjacent and anchor-relative price differences in absolute units. If their policies are otherwise compatible, they may share geometric computations. They should retain distinct target identities if their intended market context differs. This example demonstrates why computation reuse and research identity are separate responsibilities.

## 7. Multi-pattern search and shared localization

For compatible Event Language versions, a common index over a curve can serve many targets. Exact token patterns can be searched using a multi-pattern automaton or shared prefix structure. Inverted postings and q-grams can support candidate retrieval. Dynamic Filler Qualification requires care: a target-dependent projection cannot automatically reuse an index built for another policy.

The proposed MVP groups requests by compatible extraction and encoding signatures, builds or retrieves an index once per curve revision and signature, and dispatches pattern queries to it. Candidate generation must preserve recall relative to the declared search semantics. A heuristic index that omits admissible near-aligned candidates must be evaluated as such.

Phase 2 may share anchor-frame summaries when the interval, anchor, membership and normalization are identical. Phase 3 may reuse pairwise CCC comparisons only when the correspondence and comparison policy are compatible. Shared intermediate results do not imply shared final decisions.

## 8. Recursive FIU organization

A proposed FIU hierarchy is:

```text
MarketResearchFIU
  ScopeAndPolicyFIU
  SharedCurvePreparationFIU
  MultiPatternLocalizationFIU
    EventSequenceSearchFIU
  CandidateQualificationFIU
    AnchorFrameFIU
    GeometricFilteringFIU
    StructuralMatchingFIU
  OccurrenceOrganizationFIU
  OutcomeMeasurementFIU
  EffectivenessValidationFIU
  MethodLearningFIU
```

This is a logical composition, not a requirement to instantiate a separate process for every node. A scheduler may batch tasks, share indexes, or execute independent curves in parallel. The parent FIU defines completion, coverage, and resource constraints; child FIUs return versioned evidence and explicit failure states.

The same matching FIU can be called for a single pair, a pattern family, a curve collection, or a historical replay. Recursive composition allows scale to change without rewriting the mathematical core.

## 9. Execution algorithm and interface

```python
def search_collection(patterns, curves, control):
    run = begin_run(patterns, curves, control.signature)
    for curve in curves:
        for group in compatible_policy_groups(patterns, control):
            index = get_or_build_index(curve, group.encoding_signature)
            candidates = localize_many(group.patterns, index, group.search)
            for candidate in candidates:
                frame = get_or_build_frame(candidate, group.frame)
                gate = qualify_frame(candidate.pattern, frame, group.frame)
                if gate.is_authorized_rejection():
                    record_rejection(run, candidate, gate)
                    continue
                result = fine_match(candidate.pattern, candidate, group.match)
                record_evidence(run, candidate, gate, result)
                if result.status == 'PASS':
                    upsert_occurrence(run, candidate, result)
            record_scope_coverage(run, curve, group, candidates)
    return finalize_run(run)
```

This pseudocode is illustrative. An undetermined frame should be routed to additional evidence or conservative downstream evaluation; an unresolved fine match must not be silently promoted to a qualified occurrence. Production implementations need cancellation, retry, deterministic deduplication, and explicit partial completion semantics.

## 10. Computational economics and reuse

Suppose $m$ patterns search $n$ curves under one compatible preparation policy. Let $B_j$ be curve preparation cost and $L_{ij},F_{ij},S_{ij}$ be the total localization, filtering, and fine matching costs for a pair. Rebuilding preparation for each pair costs

$$C_{repeat}=m\sum_j B_j+\sum_{ij}(L_{ij}+F_{ij}+S_{ij}).$$

Sharing preparation reduces the first term to $\sum_j B_j$, yielding a theoretical saving of $(m-1)\sum_j B_j$ before cache, scheduling, storage, and maintenance overhead. With ten patterns, three curves, and 100 preparation units per curve, this component falls from 3,000 to 300 units. This is not a tenfold claim for the entire pipeline.

Worst-case pair coverage remains $mn$ when every pair requires evaluation. Shared automata, group summaries and differential trees may reduce work, but their advantage depends on selectivity, policy compatibility, and workload. Measure cold and warm runs separately, including memory, index maintenance and result materialization.

## 11. Delta-aware reuse and incremental updates

A cache key should include data revision, interval, extraction policy, encoding version, frame membership, anchor, normalization, correspondence and method version as applicable. Dependencies should be recorded at the granularity of the cached computation rather than invalidating everything on every change.

New bars may change the confirmation of recent peaks or valleys. A streaming implementation therefore needs a provisional tail, a finalized prefix under the chosen extraction contract, and a recomputation halo determined by the algorithm's dependency range. A historical correction can invalidate earlier evidence as well. For an extraction method with unbounded dependencies, a fixed halo cannot be assumed safe.

New target patterns can query existing compatible indexes. New scoring policies may reuse raw correspondence evidence while recomputing scores. All reused results must retain lineage. A cache hit is not evidence that a method is valid; it is evidence that a computation with matching dependencies was previously performed.

## 12. Event associations and market outcomes

An occurrence may be associated with multiple market events, including earnings announcements, macroeconomic releases, and changes in liquidity. Conversely, a single event may be associated with many curves and occurrences. Store these as many-to-many relations with event occurrence and information-availability timestamps.

For a conditional group $G_z$ defined by context $z$, report sample size, distinct episode count, outcome distribution, benchmark-relative results and uncertainty. Do not interpret an event-conditioned difference as a causal effect without an appropriate identification design.

A portfolio simulation is distinct from a collection of occurrence-level returns. Overlapping positions, shared capital, correlated securities, execution costs and simultaneous signals must be modeled explicitly. Multiple pattern labels for the same physical episode must not be counted as independent trades by default.

## 13. Dual differential trees and distributed localization

The pattern library and the occurrence collection can each be organized into differential trees. Pattern nodes may summarize shared Event Language prefixes, frame ranges, or structural characteristics. Occurrence nodes may summarize compatible historical candidate or qualified-occurrence evidence.

For a node containing comparable Half-Magnitude values in $[h_{min},h_{max}]$, a query interval $[H_T-\tau,H_T+\tau]$ that does not intersect this range permits rejection of the entire node under that scalar gate. The summary must conservatively cover all descendants; missing or incompatible values prevent unconditional rejection. A scalar gate is safe for final qualification only under the relevant downstream bound or mandatory qualification contract.

Mountain-Echo Search can use these summaries to call relevant groups, receive evidence-bearing echoes, and progressively refine the search. The tree is an organizational substrate, not by itself a guarantee of efficient or complete search. See [MCPMA-015](MCPMA-015-Dual-Differential-Trees-for-Patterns-and-Occurrences.md) and [MCPMA-016](MCPMA-016-Mountain-Echo-Search-and-Group-Level-Filtering.md).

## 14. Control Plane and reproducibility

The Control Plane should distinguish collection scope, curve preparation, pattern-specific search, frame qualification, structural scoring, outcome measurement and empirical validation. A shared default can be overridden by a pattern family or a research perspective, but the resolved policy must be stored with every run.

A collection result should expose completed and pending pairs, rejected and undetermined candidates, data gaps, policy signatures, resource use and occurrence provenance. Queries must distinguish no match from not searched. Deterministic ordering and stable IDs allow reproducible comparison of runs even when parallel execution changes completion order.

For practitioners, a useful output is a table of qualified occurrences with score, anchor, confirmation time, evidence coverage and outcome availability. For engineers, the same records support diagnostics of candidate retention, cost, cache reuse and residual distribution.

## 15. Growing organizational and method intelligence

Historical results can reveal families of similar patterns, groups of curves with different matching behavior, repeated residuals, and redundant computations. These are candidate resources for learning, not automatically validated conclusions.

A method-learning loop proposes a change, executes it against controlled evidence, compares it with a baseline, localizes failures, and qualifies or rejects the new version. Potential learning objects include pattern grouping, index selection, filtering order, frame membership, scoring methods, cache promotion and scheduling.

The organization itself becomes a learning object: which computations should be shared, which should be specialized, and which should be delegated to a different FIU? A new grouping must demonstrate either improved research utility or lower cost at an acceptable quality level. Market effectiveness requires independent chronological validation, as specified in [MCPMA-012](MCPMA-012-Pattern-Effectiveness-Accuracy-and-Empirical-Validation.md).

## 16. MVP acceptance and benchmark design

The proposed first implementation uses fixed pattern definitions, fixed compatible Event Language policies, sparse occurrence storage, and deterministic matching. Advanced distributed execution and learned organization remain optional extensions.

| Test | Acceptance condition |
|---|---|
| Pair equivalence | Collection results equal the union of independent pair runs under identical semantics |
| View consistency | All perspectives resolve to the same canonical occurrence evidence |
| Coverage | Unsearched, incomplete and completed-empty pairs are distinguishable |
| Reuse correctness | Warm-cache and cold-cache outputs agree |
| Policy isolation | Incompatible versions cannot silently share derived evidence |
| Incremental update | Updated results agree with full recomputation for the affected scope |
| Episode overlap | Distinct interpretations remain linked without accidental trade duplication |
| Group pruning | No admissible result is lost under declared safe-pruning conditions |
| Temporal integrity | No unavailable event or outcome evidence enters recognition or decision replay |
| Economics | Report total cost, memory, latency and recall against independent pair execution |

Synthetic cases establish mathematical and implementation correctness. Historical replay evaluates operational behavior and empirical market claims separately. No benchmark result is asserted in this paper.

## 17. Conclusion and relay directions

Multi-pattern and multi-curve matching is not merely a larger loop around a single algorithm. It is an opportunity to organize reusable computations, shared evidence, multiple research perspectives and independently evolving methods. The many-to-many evidence substrate preserves research relationships; recursive trees and FIUs provide purpose-specific computational organization. Their separation allows the same evidence to support screening, comparison, empirical validation and method learning without conflating these responsibilities.

The immediate relay task is to implement and compare a sparse collection matcher with independent pair execution. Subsequent work can introduce dual differential trees, Mountain-Echo localization, event-conditioned branching and learned responsibility allocation. These are proposed engineering directions rather than established performance or investment claims.

### Repository connections

- [Three-phase integration](MCPMA-010-Three-Phase-Integration-and-Computational-Economics.md)
- [Market impact measurement](MCPMA-011-From-Pattern-Occurrences-to-Market-Impact-Measurement.md)
- [Per-event interference](MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md)
- [Multi-pattern specification](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md)
- [Multi-pattern laboratory](../examples/EX-010-Multi-Pattern-Multi-Curve-Search-Lab.md)
- [Benchmark design](../research/BENCHMARK-DESIGN-AND-METRICS.md)

*Related SI concepts: CCC, Perspective, FIU, differential trees, Mountain-Echo Search, and delta-aware method learning. These are architectural connections; comparative advantages remain subject to validation.*
