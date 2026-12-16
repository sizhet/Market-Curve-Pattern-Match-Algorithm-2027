# EXT-004 — Multi-Scale VIP Perspectives and Adaptive Event Languages

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Date:** 2026-12-15  
**Status:** Research extension; proposed architecture with executable synthetic fixture, not empirical market validation.

## Abstract

A market curve does not possess a unique event sequence independent of observation scale, extraction method, and computational purpose. The same observations can support several qualified descriptions using Peak (P), Valley (V), Cliff (C), and Filler (F) events. This extension proposes a multi-scale VIP (very important point) architecture in which Event Languages are versioned structural projections rather than immutable descriptions of reality. It separates observation, event extraction, contextual qualification, encoding, cross-perspective correspondence, and method validation. The objective is to retain the efficiency of symbolic localization while allowing the language and its generating methods to evolve through residual-driven learning. The architecture extends MCPMA-2027 without requiring its initial aligned MVP to implement general adaptive extraction.

## 1. Motivation and scope

The three-phase MCPMA pipeline assigns symbolic localization, anchor-based geometric filtering, and structural fine matching different responsibilities. A single event vocabulary can serve an initial implementation, but a single extraction threshold cannot be presumed suitable for all instruments, sampling intervals, volatility regimes, or target patterns.

A short oscillation may be a meaningful event for a short-horizon pattern and a filler for a longer-horizon pattern. A sharp movement may qualify as a cliff in one normalization but not another. These are differences in computational qualification, not necessarily contradictions in the underlying observations.

The extension distinguishes three questions:

- What observations are available and at what time?
- Which structures are recognized under a particular Perspective?
- Which recognized structures are useful for a particular operation?

The first is an evidence question, the second an extraction question, and the third a contextual qualification question. EXT-003 addresses the third through dynamic filler qualification. EXT-004 additionally makes the second and the language-generating process explicit learning objects.

## 2. Perspective as a versioned computational contract

Define a Perspective contract as

`p = (sampling, smoothing, normalization, extraction, qualification, vocabulary, availability, version)`.

Each component must identify a reproducible method and resolved settings. Sampling scale, extraction scale, and search scale are separate axes. Changing a prominence threshold does not necessarily change sampling; changing sampling may alter both observed extrema and confirmation times.

| Axis | Illustrative settings | Principal risk |
|---|---|---|
| Observation | tick, minute, daily bars | aliasing, missing observations |
| Temporal support | local neighborhood, causal window | future information leakage |
| Y reference | raw price, relative price, volatility units | incompatible units |
| VIP extraction | prominence, duration, slope | false or missed events |
| Qualification | protected role, filler budget | excessive omission |
| Vocabulary | P/V/C/F, qualified subtypes | semantic fragmentation |
| Operation | localization, framing, fine matching | inappropriate reuse |

A Perspective ID alone is insufficient for cache reuse. Its resolved contract digest, data revision, availability cutoff, and dependencies must accompany every derived artifact.

## 3. Layered Event Language

The proposed language has three layers:

1. **Stable symbolic core:** P, V, C, F for generic sequence operations.
2. **Event CCC:** original observations, support interval, time, value, prominence, duration, slope, confidence, role, provenance, and confirmation time.
3. **Qualified extensions:** typed attributes or subtypes that have explicit definitions, parent mappings, applicability, and version history.

A cliff is an interval event, whereas a peak or valley can be represented by a point with supporting observations. Overlap and ordering rules must be explicit. A triggering anchor is a role, not necessarily a new token type. An unconfirmed endpoint is not automatically a peak or valley.

The symbolic core remains compact for indexing. Rich CCC remains available to later phases. A new subtype should initially project to a stable parent token, but this projection is lossy and cannot establish subtype equivalence. Unknown types must be represented explicitly rather than silently mapped to filler.

This is a concrete research direction for Language Scaling: increase the useful expressive and organizational capacity of the language without assuming that a larger vocabulary necessarily improves intelligence.

## 4. Multi-scale extraction versus dynamic qualification

Let X denote immutable observations and E_p(X) the event extraction under Perspective p. Let Q_{p,o} be contextual qualification for operation o. The effective language is

`L_{p,o}(X) = Encode_p(Q_{p,o}(E_p(X)))`.

Extraction changes which events are recognized. Qualification changes how already recognized events participate in an operation. These transformations need not commute. Smoothing before extraction can move or remove extrema; downgrading a recognized event preserves its original identity and evidence.

A threshold-only projection of a fixed event list can be nested when thresholds are ordered and all other rules remain fixed. General multi-scale extraction does not guarantee nested event sets. A coarse event may summarize multiple fine events, shift its representative time, or have no qualified correspondence at all.

## 5. Canonical Bottom-Up fixture

Use the manually designated event list inherited from EX-004/005. Times are 60 seconds apart. Quality is supplied for this fixture, not inferred by a production prominence algorithm.

| ID | Time (s) | Price | Original type | Quality |
|---|---:|---:|---|---:|
| 0 | 0 | 110 | P | 7 |
| 1 | 60 | 103 | V | 7 |
| 2 | 120 | 104 | P | 0.5 |
| 3 | 180 | 103.5 | V | 0.5 |
| 4 | 240 | 112 | P | 6 |
| 5 | 300 | 106 | V | 6 |
| 6 | 360 | 115 | P | 9 |

Protect IDs 0 and 6; ID 6 is the designated anchor role. Use strict quality-below-threshold downgrade. Three qualification Perspectives are illustrative:

| Perspective | Threshold | Effective retained IDs | Language |
|---|---:|---|---|
| Fine | 0.5 | 0,1,2,3,4,5,6 | P V P V P V P |
| Medium | 1 | 0,1,4,5,6 | P V P V P |
| Coarse | 7 | 0,1,6 | P V P |

The coarse projection is proposed but fails the common maximum consecutive skip budget of two: IDs 2–5 form a run of four. It must not be published as a qualified search view under that contract. The medium projection skips two members and bridges prices 103 to 112 with total original path variation 10 and net delta 9. Equality at a path budget of 10 is permitted.

The fixture demonstrates qualification scales, not genuine resampling or smoothing. A separate extraction benchmark must test those mechanisms.

## 6. Reference decoupling across Perspectives

For retained members i and j, the effective adjacent delta is y_j - y_i, equal to the sum of original adjacent deltas across the intervening interval. Preserve both net displacement and total variation; they describe different aspects of the path.

For a frame F with designated anchor a, define signed Half-Magnitude as H(F) = y_a - mean(F). If the retained members are independently authorized as frame members, the fixture gives:

- Fine frame: the exact sum is 753.5, hence H = 115 - 753.5/7 = 103/14.
- Medium frame: H = 115 - 546/5 = 29/5.

The numerical change reflects membership, not a change in the underlying observations. A Phase 1 projection must never silently redefine Phase 2 membership. The fixed-alignment Half-Magnitude lower bound used by MCPMA requires compatible correspondence, weights, and normalization. Cross-perspective H differences alone do not justify safe exclusion.

## 7. Cross-perspective correspondence and inheritance

Store a typed relation between event revisions rather than assuming a universal event ID across extraction methods:

- SAME_SUPPORT: same qualified underlying support and semantics.
- SUMMARIZES: coarse member summarizes a set of fine members.
- OVERLAPS: supports intersect without established equivalence.
- UNMATCHED: no qualified correspondence under the current contract.
- UNRESOLVED: insufficient evidence to decide.

These relations carry support intervals, provenance, method versions, evidence status, and qualification. SUMMARIZES is directional and not generally invertible. OVERLAPS is not transitive equivalence. A coarse event can guide fine localization but cannot reconstruct omitted detail without additional evidence.

NCII-style conditional inheritance is proposed for transferring compatible CCC and method guidance. Exact reuse requires matching dependencies; partial inheritance requires a stated proof or qualification; otherwise the result is guidance only.

## 8. Multi-perspective search organization

A Mother FIU may call several Perspective-specific Child FIUs over shared immutable observations. Each child extracts or retrieves a qualified event view, searches the compatible index, and returns candidate identities, coverage, and residuals.

A candidate identity includes instrument, observation revision, interval, anchor hypothesis, and target revision. Multiple Perspective hits are linked to a canonical occurrence hypothesis, not counted as independent market outcomes. Distinct anchors or intervals remain separate until a declared reconciliation rule qualifies their merger.

Three execution policies are proposed:

- Parallel search: union candidates from authorized views, then reconcile identities.
- Progressive search: start with a low-cost view and call additional views when residuals or coverage requirements justify it.
- Conditional search: choose a view using only decision-time context and a frozen selection method.

A coarse view may guide search priority. It may not suppress finer views in an exhaustive contract unless a valid coverage proof exists. A failed search in one Perspective is not evidence of absence in every Perspective.

## 9. Adaptive language generation

Language evolution should be separated into proposal, execution, and validation responsibilities. Candidate changes include threshold revision, new event subtype, different temporal support, alternative normalization, and revised filler qualification.

A collision residual may motivate a subtype distinguishing sharp from gradual peaks. A missed occurrence may motivate a different extraction scale. Repeated false candidates may motivate a duration attribute. These are proposals, not automatic promotions.

Prefer adding typed CCC attributes before expanding the symbolic alphabet when the additional information is only needed downstream. Introduce a new token when it demonstrably improves localization or another declared operation enough to justify index and compatibility costs.

A proposed subtype must have an operational definition, stable parent mapping, positive and negative fixtures, unknown-evidence behavior, and a migration plan. A vocabulary registry should use UTN-compatible identifiers and preserve aliases without treating similar names as semantic equivalence.

## 10. Perspective lifecycle and control plane

| State | Required evidence |
|---|---|
| PROPOSED | residual, definition, expected benefit |
| DEVELOPMENT_QUALIFIED | reproducible fixtures, failure cases, compatibility checks |
| INDEPENDENTLY_VALIDATED | frozen contract, independent evaluation |
| ACTIVE | authorized promotion and operational monitoring |
| RETIRED / REVISED | preserved history, migration or rollback plan |

The Control Plane resolves scale, extraction settings, vocabulary, protected roles, budgets, allowed operations, and fallback policies before execution. Hard constraints cannot be overridden by a learned preference. Every change creates a new immutable contract revision.

An extraction change invalidates dependent event words and indexes. A qualification change may reuse original Event CCC but requires new effective sequences. A vocabulary change requires explicit index compatibility or rebuilding. A Phase 1 change does not automatically invalidate independent raw observations or compatible Phase 3 evidence.

## 11. Residual-driven responsibility routing

A downstream mismatch should return a typed residual and bounded evidence request. For example, an unmatched valley may trigger local extraction at a finer support scale, while a missing observation requires evidence recovery rather than threshold adjustment. EXT-002 supplies the missing-VIP diagnosis framework.

Calls carry interval, Perspective revision, requested evidence, availability cutoff, budget, and parent task identity. Returned evidence creates a new revision; prior results remain auditable. Repeated calls with identical dependencies are deduplicated. Exhausted budgets produce unresolved coverage, not negative evidence.

The learning loop is: residual discovery -> localize responsible method -> propose controlled delta -> execute on development evidence -> validate independently -> promote or reject -> preserve lineage.

## 12. Computational economics and evaluation

For P authorized Perspectives, let B_p be construction cost, S_p search cost, R reconciliation cost, and F downstream fine-matching cost. Total cost is sum(B_p + S_p) + R + F, including maintenance and invalidation where relevant.

Illustrative costs: a single view costs 100 units to build/search and forwards 100 candidates at 10 units each (1,100 total). Two views cost 180 units, reconciliation costs 40, and 60 unique candidates reach fine matching (820 total). The hypothetical saving is 280 units (25.45%). This is only a meaningful advantage if the candidate coverage and final qualification contract are comparable. Union alone cannot reduce a fixed view's candidate set; the illustration assumes a separately qualified cross-view filtering policy or a different localization configuration.

Benchmark exact and fuzzy sequence search, fixed versus adaptive extraction, constrained DTW, and multi-scale representations under a common candidate universe. Measure localization recall, candidate expansion, false exclusions, final precision/recall, unresolved coverage, index size, latency, maintenance, and adaptation cost. Separate synthetic structural truth from real-market outcome evaluation. Use chronological partitions and point-in-time availability; freeze selection methods before locked tests.

## 13. Executable synthetic reference fixture

The following standard-library Python code tests nested threshold projections, joint skip constraints, effective deltas, frame membership sensitivity, and protected roles. It is not an extraction engine or a market backtest.

```python
from fractions import Fraction as F

Y = list(map(F, ['110','103','104','103.5','112','106','115']))
Q = list(map(F, ['7','7','.5','.5','6','6','9']))
T = 'PVPVPVP'
protected = {0, 6}

def project(threshold):
    return [i for i, q in enumerate(Q) if i in protected or q >= threshold]

def validate(ids, max_skip=2, max_path=F(10)):
    if not protected.issubset(ids):
        return False
    for i, j in zip(ids, ids[1:]):
        if j-i-1 > max_skip:
            return False
        if j-i > 1 and sum(abs(Y[k]-Y[k-1]) for k in range(i+1,j+1)) > max_path:
            return False
    return True

def half(ids):
    assert 6 in ids
    return Y[6] - sum(Y[i] for i in ids)/len(ids)

fine, medium, coarse = [project(F(t)) for t in ('.5','1','7')]
assert fine == list(range(7))
assert medium == [0,1,4,5,6]
assert coarse == [0,1,6]
assert set(coarse) <= set(medium) <= set(fine)
assert validate(fine) and validate(medium) and not validate(coarse)
assert not validate(medium, max_path=F(9))
assert ''.join(T[i] for i in medium) == 'PVPVP'
assert [Y[j]-Y[i] for i,j in zip(medium,medium[1:])] == [-7,9,-6,9]
assert sum(abs(Y[k]-Y[k-1]) for k in range(2,5)) == 10
assert half(fine) == F(103,14)
assert half(medium) == F(29,5)
print('All fixture assertions passed.')
```

## 14. Testable hypotheses and relay opportunities

| ID | Hypothesis | Falsification-oriented experiment |
|---|---|---|
| H1 | Multiple scales improve localization coverage | Compare recall at matched candidate budget against best frozen single view |
| H2 | Adaptive vocabulary improves useful discrimination | Ablate new tokens versus CCC-only attributes; measure index and recall costs |
| H3 | Progressive calling reduces total cost | Compare against parallel search at matched coverage and qualification |
| H4 | Cross-perspective inheritance reduces recomputation | Compare reused results with clean recomputation after revisions |
| H5 | Residual-driven proposals generalize | Freeze proposals before independent chronological tests; compare fixed baselines |
| H6 | Stable core interfaces reduce adaptation effort | Measure code changes, regression failures, and maintenance across domains |

Open residuals include non-nested extraction, aliasing, irregular sampling, ambiguous cliff overlap, anchor migration, cross-scale score calibration, vocabulary proliferation, and regime instability. Relay work should begin with a fixed two-view MVP and explicit coverage accounting before automated Perspective generation. Robotics, trajectory channels, and geological observations are potential transfer domains, not validated applications.

## 15. Research connections and conclusion

Internal reading paths:

- [MCPMA-003 — VIP Events and Event Language](../papers/MCPMA-003-VIP-Events-and-Market-Curve-Event-Language.md)
- [SPEC-002 — VIP Extraction and Encoding](../specs/SPEC-002-VIP-Extraction-and-Event-Word-Encoding.md)
- [SPEC-014 — Control Plane and Versioning](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md)
- [EX-005 — Dynamic Filler Lab](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md)
- [EXT-002 — Missing VIP](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md)
- [EXT-003 — Contextual Structural Nodes](EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md)

Related SI research directions include Language-Mediated Structural Intelligence (LMSI), Market Curve Normalization and Method Learning Proliferation (MCN-MLP), FIU, NCII, GSTFI, and DGML-IFL. These are conceptual connections, not independent empirical evidence for the proposed architecture.

Planned figure: `../figures/Fig-003-VIP-Events-and-Market-Curve-Event-Language.png` (shared vocabulary foundation; no new figure required).

**Guiding principle:** Preserve the observations, qualify each Perspective independently, maintain stable language interfaces, and learn new representations only through controlled evidence and independent validation.

The long-term research objective is not merely to search using a given Event Language, but to learn which languages, scales, and computational responsibilities are appropriate for different structural problems. This is a proposed path from fixed symbolic search toward growing structural language intelligence.
