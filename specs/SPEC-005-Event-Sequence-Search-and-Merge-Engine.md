# SPEC-005 — Event Sequence Search and Merge Engine

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

## 1. Purpose and scope

Phase 1 localizes candidate occurrences of a target pattern in one or more market curves. Its primary responsibility is high-recall symbolic localization, not final morphological qualification or prediction of market outcomes. It shall produce candidate windows, ordered event correspondence hypotheses, anchor hypotheses, and search coverage evidence for Phase 2.

The engine operates on ordered event words and typed attributes rather than assuming that every input is a stock price. Market-specific extraction and qualification remain external methods. The MVP supports exact aligned matching and bounded candidate-side filler skipping. General unaligned matching, missing required target members, and unrestricted substitutions are explicitly outside the deterministic merge contract.

Normative terms SHALL, SHOULD and MAY indicate requirements, recommendations and optional behavior respectively.

## 2. Dependencies and responsibility boundaries

- [SPEC-001](SPEC-001-Market-Curve-Data-and-CCC-Schema.md): observation, CCC, provenance and revision contracts.
- [SPEC-002](SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md): P/V/C/F encoding, deterministic event ordering and confirmation.
- [SPEC-003](SPEC-003-Target-Pattern-and-Occurrence-Data-Model.md): pattern, candidate and occurrence identity.
- [SPEC-004](SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md): effective adjacency and coordinate compatibility.
- [SPEC-006](SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md): planned qualification plugin contract.

Phase 1 SHALL NOT treat a symbolic match as an accepted occurrence, compute a final structural score, or use future market outcomes to select candidates in a historical replay. Phase 2 independently qualifies the anchor and frame. Phase 3 independently establishes fine correspondence and structural qualification.

![Event sequence search and merge localization](../figures/Fig-006-Event-Sequence-Search-and-Merge-Localization.png)

## 3. Input contracts

A search request SHALL identify the target revision, curve/index snapshot, resolved search perspective, method revision, settings revision, observation cutoff and search domain. The domain defines curves, time intervals and eligible segment boundaries. The index SHALL declare the extraction and encoding revisions used to build it.

Each event word SHALL expose an immutable event reference, original token, effective token where qualified, ordered position, event time, available_at, coordinate contract, and references to supporting CCC. Cliff intervals SHALL have a deterministic ordering position and representative coordinate under the encoding contract. A missing coordinate is not zero.

A target contains an ordered required token sequence, optional adjacent-delta constraints, a designated anchor role, and a declared policy for optional members. The MVP requires a nonempty effective target and exactly one designated anchor member. Target qualification is resolved before search. Required members SHALL NOT be silently skipped.

## 4. Control Plane settings

Illustrative settings, not calibrated defaults:

```yaml
search:
  method_id: deterministic-merge
  method_revision: '0.1.0'
  mode: bounded_candidate_filler
  qualification_mode: prequalified
  max_consecutive_skips: 2
  max_total_skips: 4
  max_skip_span_seconds: 120
  max_skipped_abs_path: 10.0
  coordinate_unit: price_unit
  adjacent_delta:
    mode: disabled
    absolute_tolerance: 2.0
    missing_policy: unresolved
  anchor_policy: preserve_required_role
  gap_policy: split
  overlap_policy: retain
  candidate_budget: null
  unresolved_policy: retain_for_review
```

Settings SHALL resolve to an immutable snapshot before execution. A null candidate budget means no administrative truncation. Limits on skipped members define the admitted search language; they are not claims of safe pruning relative to unrestricted structural similarity. The skipped path budget is the sum of absolute original adjacent deltas along each maximal skipped run, including its connecting edges when available; runs SHALL NOT double count edges. Missing budget evidence yields unresolved status when that budget is enabled.

## 5. Stable engine and qualification plugin

The minimal plugin interface is:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

The production contract SHOULD additionally return effective type, reason, evidence references, policy revision and qualification status. A Boolean result is sufficient only for fully resolved inputs. Unresolved qualification SHALL NOT be silently converted to true.

The MVP SHALL prequalify words under a fixed search contract before deterministic merge. A weak event can be classified as F for this search without changing its original P/V/C identity. Protected anchor roles and mandatory constraints override downgrade permissions. A target-dependent plugin requires a target-specific qualification view or a conservative index that covers all eligible views.

A mismatch-only greedy plugin is not equivalent to prequalification: a weak P may consume a required P before a later stronger P is considered. Such alternative matching policies require their own method identity and coverage evaluation.

## 6. Effective sequence and adjacency

Let the original sequence be W=(w0,...,wN-1), and let retained original indices be j0<...<jk. The effective sequence is E=(w_j0,...,w_jk). Each retained word keeps its original event reference and position. Skipped words remain accessible through the qualification report.

For compatible scalar coordinates, the effective adjacent delta is

`d_eff[r] = y[j_r] - y[j_(r-1)] = sum(d[q], q=j_(r-1)+1,...,j_r)`.

The first effective member has no predecessor within its candidate window. No delta constraint is evaluated for that first member unless an explicit external predecessor contract exists. A missing observation or forbidden session boundary SHALL NOT be bridged by treating it as filler. Segment boundaries are hard barriers in the MVP.

## 7. Candidate generation and index strategy

The reference baseline enumerates every eligible retained start position in every eligible segment. It is the coverage oracle for the declared deterministic search language.

An optimized implementation MAY use first-token postings, q-gram postings, tries or multi-pattern automata. For exact effective-token matching, first-token postings are complete when all eligible starts are indexed. A required contiguous q-gram can safely restrict starts only when it is guaranteed to occur contiguously in the same effective representation, with correct offset recovery. Original-sequence q-grams are not generally complete under filler skipping.

For target-specific qualification, use a compatible effective index or enumerate a conservative superset and verify each candidate. A heuristic index SHALL report its coverage limitation. No candidate may be discarded solely because it has not appeared in historical occurrence records.

## 8. Deterministic merge algorithm

For a fixed start, merge the required target sequence against the candidate sequence. Prequalified filler words may be skipped only within the declared budgets. Retained incompatible words cause failure under this strict method. The candidate ends at the last matched required word; leading and trailing filler are excluded from its minimal window. Alternative padded windows require an explicit window policy.

```text
mergeAt(target, segment, start, cp):
    require start is a retained word
    i = 0; j = start; pairs = []; skipped = []
    while i < len(target.required):
        if j == len(segment): return NO_MATCH
        w = segment[j]
        if w crosses forbidden boundary: return NO_MATCH
        if w.qualification is unresolved: return UNRESOLVED
        if w.effective_type == F:
            if w.protected: return UNRESOLVED
            if skipBudgetWouldFail(skipped, w, cp):
                return NO_MATCH_WITHIN_CONTRACT
            if skipBudgetEvidenceMissing(w, cp): return UNRESOLVED
            skipped.append(w.ref); j += 1; continue
        if not tokenCompatible(target[i], w): return NO_MATCH
        if i > 0:
            result = checkEffectiveDelta(target, i, pairs[-1], w, cp)
            if result == FAIL: return NO_MATCH_WITHIN_CONTRACT
            if result == UNKNOWN: return UNRESOLVED
        pairs.append((target[i].ref, w.ref))
        i += 1; j += 1
    return candidate(start, j, pairs, skipped,
                     anchorHypothesis(pairs, target.anchor_role))
```

The pseudocode assumes constant-time access to resolved qualification, coordinates and incremental budget state. Skip-run span and path checks SHALL be finalized when the next retained member is reached. An unresolved prefix SHALL be recorded with its possible continuation domain, not counted as a completed match. A protected filler indicates inconsistent qualification and requires diagnostic routing.

## 9. Delta constraints and qualification semantics

Token compatibility is equality in the baseline. Optional compatibility tables SHALL be versioned and declare whether they enlarge or narrow the search language.

For a target effective delta dT and candidate effective delta dC, an optional test is `abs(dT-dC) <= tau`, with nonnegative tolerance and identical units and coordinate transformations. Equality at the boundary passes. Translation preserves raw deltas; scaling generally does not. Relative, log-price or volatility-normalized deltas require separate perspectives and valid denominators or domains.

A failed delta tolerance rejects only within the declared Phase 1 contract unless a necessary-condition proof connects it to final qualification. To measure false rejection, compare against independently labeled or exhaustively fine-matched reference windows. A disabled delta test SHALL impose no numeric rejection.

## 10. Worked synthetic example

Consider an explicitly labeled event sequence, not a claim about automatic extrema extraction:

| Original index | Token | Price | Effective token |
|---:|:---:|---:|:---:|
| 0 | P | 110 | P |
| 1 | V | 103 | V |
| 2 | P | 104 | F |
| 3 | V | 103.5 | F |
| 4 | P | 112 | P |
| 5 | V | 106 | V |
| 6 | P | 115 | P |

Target: `P V P V P`, with its last member designated as anchor. Assume the two weak events have qualified for downgrade, all timestamps satisfy the skip-span budget, and the delta test is disabled.

The merge pairs target indices 0..4 with original indices [0,1,4,5,6]. Skipped indices are [2,3]. The first member has no predecessor, so the original adjacent delta vector is [null,-7,1,-0.5,8.5,-6,9]. The effective vector is [null,-7,9,-6,9]. The connecting absolute path across the skipped run is 1+0.5+8.5=10, exactly the illustrative budget. The candidate anchor hypothesis refers to index 6, price 115. With a consecutive skip limit of one, the same start fails within that narrower contract.

This example uses synthetic labels and is separate from the six-member canonical framing dataset. It establishes neither extraction accuracy nor market effectiveness.

## 11. Output and coverage contract

Each completed candidate SHALL include target revision, curve snapshot, segment reference, half-open window, original member references, ordered correspondence hypotheses, skipped references and qualification evidence, anchor hypothesis, method/perspective/settings references, and decision availability time.

```json
{
  "status": "LOCALIZED",
  "target_revision": "pattern-demo@1",
  "curve_snapshot": "curve-demo@1",
  "segment_ref": "segment-demo",
  "index_window": [0, 7],
  "matched_indices": [0, 1, 4, 5, 6],
  "skipped_indices": [2, 3],
  "anchor_hypothesis_index": 6,
  "effective_delta": [null, -7, 9, -6, 9],
  "settings_ref": "search-demo@1"
}
```

This compact fixture omits production provenance fields listed above. Search-level coverage SHALL distinguish COMPLETE_WITHIN_CONTRACT, PARTIAL_BUDGET, PARTIAL_HEURISTIC and UNRESOLVED_EVIDENCE, with affected domains and reason codes. Multiple limitations may coexist. COMPLETE_WITHIN_CONTRACT does not imply completeness for all possible morphological matches.

## 12. Identity, overlap and multiple targets

Candidate identity SHALL be derived from the target revision, curve snapshot, window, correspondence hypothesis and resolved search contract. Repeated discovery of the same candidate is idempotent. Distinct hypotheses and overlapping windows SHALL remain distinguishable. Non-overlap selection is a separate downstream policy, not an implicit search rule.

Multiple target patterns MAY share compatible event extraction, qualification views, postings and prefix sums. A multi-pattern engine SHALL return target-specific candidate relations and coverage. Different perspectives may produce different effective sequences; their results cannot be merged without retaining their provenance. The union of candidate sets can increase coverage but also increases downstream workload.

## 13. Complexity and computational economics

For target length m and at most s skipped candidate members, one deterministic merge attempt costs O(m+s) time with constant-time plugin and budget operations. Its correspondence output requires O(m+s) space. This is not the complexity of global search.

For K candidate starts, verification costs O(K(m+s)), plus extraction, qualification, indexing, retrieval, output and maintenance costs. The exhaustive baseline has K at most N retained positions. Exact matching of a fixed token sequence can use linear-time string algorithms; the merge method is not claimed to outperform them. Bounded edit-distance or branching alignment has different complexity and requires a separate contract.

Measure candidate starts, comparisons, skipped members, unresolved cases, output volume, wall time, memory and downstream candidate retention. Report build and update costs separately and in amortized lifecycle totals.

## 14. Incremental search and historical reuse

An append or correction SHALL invalidate affected extraction and qualification dependencies, including events whose confirmation uses right-side evidence. Index updates SHALL reflect additions, removals and changed effective tokens. Re-search all starts whose admitted windows can intersect changed evidence; a bounded maximum window length permits a finite lookback. Without a justified bound, use a conservative larger domain or full re-search.

Historical candidates and exclusion certificates MAY be reused only under compatible snapshots, target revisions, coordinate contracts, settings and evidence dependencies. A changed filler policy may change adjacency, candidate boundaries and index completeness. A threshold relaxation can invalidate earlier exclusions even when raw data is unchanged. Preserve prior revisions for reproducible replay.

## 15. FIU interfaces and method learning

```text
buildSearchIndex(eventSequences, resolvedContract)
    -> IndexRevision + CoverageMetadata
localize(targetRevision, indexRevision, searchControlPlane)
    -> CandidateSet + SearchCoverageReport
mergeAt(targetSequence, candidateSegment, start, resolvedContract)
    -> Candidate | NoMatch | Unresolved
updateSearchIndex(indexRevision, eventDelta, resolvedContract)
    -> IndexRevision + AffectedSearchDomain
```

A Search FIU orchestrates these interfaces. Phase 2 receives candidate and anchor hypotheses rather than guaranteed anchors. Phase 3 residuals can request localized re-extraction, alternative qualification or a bounded near-aligned method. Retries SHALL have explicit budgets and retain lineage. Missing required target events cannot be recovered merely by skipping candidate fillers.

Method learning may propose new token compatibility, filler qualification, delta thresholds, indexing and filter order. Proposal, execution and independent validation remain separate. Promotion requires recall and cost evidence against a locked baseline, not merely reduced candidate count.

## 16. Acceptance tests

All tests below are planned, not executed implementation results.

| ID | Test | Expected result |
|---|---|---|
| A01 | Exact aligned sequence | All required members matched in order |
| A02 | Incompatible retained token | No match within strict contract |
| A03 | Section 10 filler example | Pairs [0,1,4,5,6], skips [2,3] |
| A04 | Consecutive skip limit one | Example rejected within contract |
| A05 | Effective delta recomputation | Delta across skipped run equals +9 |
| A06 | Protected anchor downgrade | Diagnostic unresolved; no silent skip |
| A07 | Unknown qualification | Unresolved evidence recorded |
| A08 | Missing sample boundary | No cross-boundary candidate |
| A09 | Delta exactly at tolerance | Pass |
| A10 | Translated prices | Same raw delta decisions |
| A11 | Incompatible coordinate units | Reject contract or unresolved |
| A12 | Overlapping exact matches | All distinct eligible windows retained |
| A13 | Indexed vs exhaustive search | Identical candidates under complete index contract |
| A14 | Administrative budget exhausted | Partial coverage, not complete |
| A15 | Append/correction replay | Incremental result equals full recomputation |
| A16 | Point-in-time cutoff | No event used before available_at |
| A17 | Multiple targets and perspectives | Independent provenance and coverage |
| A18 | Missing required target event | No fabricated correspondence; route to future method |

## 17. Research boundaries and relay

The immediate MVP is a deterministic, single-process, versioned search engine with explicit candidate-side filler budgets and a complete reference enumeration. Optimized indexing shall be compared against that baseline. The planned SPEC-006 refines qualification semantics; SPEC-007 and SPEC-008 consume anchor and frame hypotheses; SPEC-009 handles fine correspondence.

Open research includes bounded alternative alignments, missing-VIP diagnosis, adaptive event languages, target-dependent qualification indexes, multi-pattern automata, Mountain-Echo organization and learned responsibility allocation. Benchmark symbolic localization separately from structural matching and market outcomes. No speedup, novelty or predictive advantage is asserted without evidence.

> Keep the search mechanism stable, make qualification explicit and evolvable, and preserve the evidence needed to verify every localization decision.
