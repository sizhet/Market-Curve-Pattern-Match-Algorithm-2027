# EXT-006 — Progressive Reference Formation and General Structural Matching

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Date:** 2026-12-15  
**Status:** Research extension; mathematical identities and synthetic reference checks; empirical claims remain open.

## Abstract

A structural matching task may require several reference systems whose availability differs across computational stages. In MCPMA-2027, adjacent price differences can be prepared before a target occurrence is localized, whereas triggering-anchor differences depend on a candidate-specific anchor. Fine matching may require still more references, including member correspondence, local geometry and contextual baselines. Attempting to establish all references before localization can introduce unnecessary search and circular dependencies in this architecture. Progressive Reference Formation (PRF) is proposed as a method of organizing reference discovery, qualification, transformation and use across computational responsibilities. This extension develops a general reference contract, exact transformation identities, uncertainty propagation, dependency-aware reuse, FIU interfaces and a research roadmap. It distinguishes mathematical equivalence from operational availability and does not claim that staged reference formation is universally optimal or historically novel.

![Adjacent and anchor delta references](../figures/Fig-004-Adjacent-Delta-and-Triggering-Anchor-Delta.png)

## 1. Motivation: reference availability is a computational constraint

A price difference is not fully specified until its reference is specified. A local difference between consecutive observations can be evaluated as soon as both observations are available. A difference relative to the triggering point of an unknown occurrence cannot be evaluated under that occurrence's qualified reference until the point is identified.

This is not a mathematical incompatibility between the two representations. It is a difference in information availability, computational responsibility and reuse scope. One could enumerate all possible anchors or use an anchor-invariant search; whether that is economical depends on the task. The proposed cascade avoids committing to a candidate-specific reference before the candidate exists.

The original market-curve insight therefore generalizes: **an upstream result may establish the reference required by a downstream operation.** Reference formation is itself a computational result, rather than merely a static input setting.

## 2. Three phases and their reference contracts

| Phase | Reference | Availability | Responsibility |
|---|---|---|---|
| 1: Event localization | Adjacent retained event, local observation support | Before candidate-specific anchor qualification | High-recall symbolic search and candidate localization |
| 2: Frame qualification | Qualified triggering anchor and explicit frame membership | After localization and anchor qualification | Low-cost geometric comparison and certified filtering where possible |
| 3: Fine matching | Qualified correspondence, anchor and local member references | After candidate evidence and correspondence generation | Structural comparison, scoring, residual discovery |
| Downstream evaluation | Decision-time baseline, entry price, benchmark and horizon | According to point-in-time availability | Impact measurement and independent effectiveness evaluation |

Phase 1 may return several anchor hypotheses. Phase 2 must not treat a hypothesis as an observed and qualified anchor without checking its role, support and availability. Phase 3 may discover a residual that invalidates a reference assumption and requests bounded upstream computation. Downstream outcome references must never be used to retroactively improve decision-time recognition.

![Progressive reference formation](../figures/Fig-005-Reference-Availability-and-Progressive-Reference-Formation.png)

## 3. Exact reference transformation

For an ordered, complete sequence of values `y[0..n-1]`, define adjacent differences `d[i] = y[i] - y[i-1]` for `i >= 1`, and prefix differences `p[0] = 0`, `p[i] = sum(d[1..i])`.

For a selected anchor index `a`, the anchor-relative difference is

$$D_i^{(a)}=y_i-y_a=p_i-p_a.$$

For `i < a`, this equals the negative sum of adjacent differences from `i+1` through `a`; for `i > a`, it equals the positive sum from `a+1` through `i`. These are telescoping identities, not empirical hypotheses.

A change of anchor from `a` to `b` yields

$$D_i^{(b)}=D_i^{(a)}-D_b^{(a)}.$$

For fixed frame membership and normalized nonnegative weights `w[i]`, the signed Half-Magnitude is

$$H_a=y_a-\sum_i w_i y_i=-\sum_i w_iD_i^{(a)}.$$

Consequently `H_b - H_a = y_b - y_a` if membership and weights remain fixed. If the anchor change also changes the causal frame boundary, this identity cannot be applied without recomputing membership. An anchor need not be a frame member, but inclusion must be explicit.

For a complete contiguous equal-weight frame, prefix sums of prices permit constant-time evaluation of the mean and H after preparation. Arbitrary sparse VIP membership requires a compatible aggregate or explicit accumulation. No constant-time guarantee is implied for arbitrary membership changes.

## 4. Canonical numerical experiment

Use the manually designated six-member frame from EX-003 and EX-006, not an assertion that all six raw samples are automatically detected VIPs. Times are 0, 60, 120, 180, 240 and 300 seconds; prices are 100, 110, 103, 112, 106 and 115. The terminal member is the designated anchor, included in the equal-weight frame.

| Member | Price | Adjacent delta | Prefix delta | Anchor delta |
|---:|---:|---:|---:|---:|
| 0 | 100 | undefined | 0 | -15 |
| 1 | 110 | 10 | 10 | -5 |
| 2 | 103 | -7 | 3 | -12 |
| 3 | 112 | 9 | 12 | -3 |
| 4 | 106 | -6 | 6 | -9 |
| 5 | 115 | 9 | 15 | 0 |

The sum is 646, so `H = 115 - 646/6 = 22/3`. A translation by 20 leaves all differences unchanged; scaling by two doubles the raw differences and H. Relative-anchor normalization is invariant to positive multiplicative scaling for positive prices, not to arbitrary translation.

Re-anchoring at member 3 while retaining all six members gives `H = 13/3`. This is an algebraic retrospective frame. A causal frame ending at member 3 contains only the first four members and gives `H = 23/4`. These two operations must not share a cache key or be confused in a market replay.

If members 2 and 3 are omitted from a qualified symbolic projection, retained IDs are `[0,1,4,5]` and effective adjacent differences are `[undefined,10,-4,9]`. The connecting difference from member 1 to member 4 equals `-7+9-6=-4`. The original observations remain intact. If Phase 2 independently approves the same reduced membership, H becomes `29/4`; Phase 1 omission alone does not authorize this change.

## 5. General reference object and lifecycle

A reference is a typed, versioned object that establishes the interpretation of an operation. It may be a point, interval, set, coordinate frame, baseline, role, correspondence map or qualified historical method. These types are not interchangeable.

```yaml
reference_id: ref:example:anchor-5
reference_type: TRIGGERING_ANCHOR
subject_id: frame:canonical-6
support_ids: [member-5]
coordinate_system: raw-price-and-seconds
units: [price-unit, second]
perspective_id: perspective:raw-anchor
method_version: anchor-policy-v1
observation_revision: fixture-v1
available_at: 300
qualification: QUALIFIED
membership_contract: equal-weight-anchor-included
provenance: synthetic-designated-anchor
```

The lifecycle is PROPOSED → QUALIFIED → ACTIVE → SUPERSEDED or INVALIDATED. UNRESOLVED and REJECTED are explicit qualification outcomes. Active means usable for the declared operation, not universally correct. A reference record must identify its scope, dependencies, evidence, availability time, uncertainty and permitted transformations. A change creates a new revision; it does not silently rewrite earlier results.

## 6. Reference dependency graph and FIU interfaces

A Mother FIU can organize child FIUs for preparation, localization, anchor qualification, frame construction, correspondence, scoring and residual routing. The data plane preserves observations and CCC; the control plane resolves reference policies and budgets; the execution plane invokes the qualified operations.

```text
Immutable evidence → Local reference preparation → Candidate localization
                                                     ↓
                                              Anchor hypotheses
                                                     ↓
                                              Reference qualification
                                                     ↓
                                              Frame construction
                                                     ↓
                                              Correspondence and scoring
                                                     ↓
                                              Residual diagnosis
                                                     ↳ bounded upstream calling
```

Suggested interfaces (conceptual, not an implemented API):

```text
proposeReference(subject, evidence, control) -> HypothesisSet
qualifyReference(hypothesis, evidence, contract) -> QualificationRecord
transformReference(source, destination, support, contract) -> TransformResult
computeWithReference(subject, qualifiedReference, operation) -> Result
routeReferenceResidual(residual, dependencyGraph, budget) -> CallPlan
```

Each operation returns evidence dependencies and coverage. A dependency graph must be acyclic for a frozen forward execution. Feedback creates a new bounded attempt with an explicit revision, visited-call set and stopping rule. Exhausted budgets produce unresolved coverage, not a fabricated reference.

## 7. Uncertain references and safe qualification

An unknown anchor must not be replaced silently by the nearest available observation. For a fixed member set with independent enclosing intervals `y_i in [l_i,u_i]` and anchor interval `[l_a,u_a]`, a conservative enclosure is

$$H\in[l_a-\sum_iw_i u_i,\;u_a-\sum_iw_i l_i].$$

If the anchor is itself a member, the dependence can be retained algebraically: its coefficient is `1-w[a]`, while all other coefficients are `-w[i]`. This produces a tighter enclosure under the same box assumptions. Unknown membership or correlated constraints require a different bound or explicit hypotheses.

For target and candidate H intervals, minimum possible distance is `max(0, L_T-U_C, L_C-U_T)`; maximum possible distance is `max(abs(L_T-U_C), abs(U_T-L_C))`. A tolerance condition is satisfied if the maximum is at most the tolerance, violated if the minimum is strictly greater, and unresolved otherwise. A violated descriptor condition permits final safe exclusion only if the actual downstream contract proves it necessary.

Multiple anchor hypotheses should retain separate identities and evidence. A union envelope may support conservative filtering; it must not be interpreted as a single observed anchor. A candidate is safely excluded across hypotheses only when every admissible hypothesis is covered by a valid exclusion proof. Incomplete hypothesis enumeration prevents that conclusion.

## 8. General structural matching beyond curves

| Domain | Early reference | Progressively formed reference | Boundary |
|---|---|---|---|
| Text | Local token context | Entity, discourse or semantic correspondence | Preserve negation and scope |
| Trajectory | Adjacent displacement | Qualified waypoint or local coordinate frame | Respect geometry and feasibility |
| Robotics | Local sensor coordinates | Registered object or task frame | Calibration and uncertainty required |
| Calling Path / FIU | Local operation and typed links | Matched role or subflow boundary | Preserve execution dependencies |
| Graph | Local neighborhood | Qualified node mapping or subgraph alignment | No assumption of unique correspondence |
| AI Geometrics | Local measurements | Geological feature or spatial registration hypothesis | Sparse evidence is not confirmed absence |

These are research analogies, not demonstrated cross-domain implementations. In a graph, edge differences may not define a globally consistent potential: path independence requires cycle consistency. In rigid spatial registration, transformations must be composed in the correct order; the scalar additive identity cannot simply be copied. In a Calling Path, a reference may be a semantic role rather than a numeric coordinate. The transferable mechanism is the typed lifecycle and allocation of responsibility, not a universal delta formula.

## 9. Reference formation as method learning

Separate proposal, execution and validation. A proposal method can suggest an anchor rule, reference family, normalization, correspondence seed or escalation policy. Execution applies the frozen contract. Validation compares the result with an independent reference standard, including missed candidates, ambiguity, cost and stability.

Potential learning signals include anchor ambiguity, repeated re-anchoring, false rejection, reference-induced collisions, missing evidence and unnecessary downstream calls. A CDE counterexample should preserve the original reference, alternative reference, evidence and affected results. A new method may be organized as a conditional child in a differential method tree only after qualification; a market outcome difference alone does not establish a better recognition reference.

NCII-style conditional inheritance may transfer a reference-selection rule to a compatible subject, but the actual reference instance must be requalified. GSTFI-style stable interfaces may allow the selection plugin to evolve without replacing the whole engine. FIU composition provides a candidate organization for the proposal/execution/validation responsibilities. These links are architectural research directions, not claims of completed integration.

## 10. Historical reuse and computational economics

Adjacent differences can be shared across target patterns when the observation revision, extraction and effective sequence contracts agree. Anchor-relative coordinates can be lazily materialized after candidate localization. Frame aggregates and correspondence results have narrower reuse scopes.

A cache key must include evidence revision, reference identity and revision, membership, normalization, perspective, method version and operation contract. Changing an anchor invalidates dependent coordinates and scores but need not invalidate compatible local differences. Changing extraction or filler policy may invalidate the effective sequence and candidate universe. Changing only a final threshold may permit reuse of a compatible score.

Illustrative cost model: for N possible windows, local preparation and search cost `B`, retained fraction `r`, anchor/frame cost `c_a` and conditional fine-match fraction `s` with cost `c_f`, the staged cost is `B + Nr c_a + Nrs c_f`. Compare with `N(c_a+c_f)` only when the direct baseline uses comparable operations and coverage. For N=10,000, B=20,000, r=0.1, s=0.2, c_a=10 and c_f=100, staged cost is 50,000 versus 1,100,000 hypothetical units. This is arithmetic, not a measured speedup; include indexing, updates, uncertainty resolution and output costs in real benchmarks.

## 11. Failure modes and safeguards

- A strict symbolic search can miss candidates before reference formation; retain a bounded near-aligned route and measure localization recall.
- An incorrect anchor can systematically distort every frame member; preserve alternative hypotheses and support evidence.
- A normalized representation can hide meaningful amplitude or duration; retain original CCC and qualify the perspective independently.
- A future-confirmed anchor may introduce look-ahead; distinguish occurrence, confirmation, decision and outcome availability times.
- A stale reference can invalidate cached exclusions; use revision-aware dependencies and atomic publication.
- Reference proliferation can overwhelm the engine; constrain hypothesis counts, cost and complexity, and preserve unresolved frontiers.
- A local difference cannot bridge a missing observation segment without an explicit compatible contract; do not invent intermediate evidence.

## 12. Testable hypotheses and benchmark design

| ID | Hypothesis | Experiment and falsification criterion |
|---|---|---|
| H1 | Staged references reduce total search cost | Compare exhaustive anchor enumeration and staged search at equal recall; falsified if total cost is not reduced in the declared workload |
| H2 | Explicit reference contracts reduce incorrect reuse | Inject anchor, membership and revision changes; compare stale-result rates with an unversioned baseline |
| H3 | Multiple anchor hypotheses improve coverage | Use labeled ambiguous anchors; compare single-anchor and bounded multi-anchor recall at matched cost |
| H4 | Interval references reduce false exclusions | Compare point imputation with certified interval filtering on controlled missingness; measure false rejection and unresolved rate |
| H5 | Residual-driven reference selection generalizes | Freeze learned and fixed policies before held-out evaluation; compare recognition and cost, not only training fit |
| H6 | Typed interfaces transfer across structural families | Implement two distinct domains; compare adapter effort and correctness with domain-specific baselines |

Use synthetic transformations for mathematical checks, independent labeled sequences for recognition, and chronological point-in-time market replay for effectiveness. Compare with direct subsequence search, normalized matching and constrained DTW where applicable. Report recall, precision, false rejection, unresolved coverage, anchor error, latency, memory, update cost and reference hypothesis count. No market return claim follows from a geometric match.

## 13. Executable synthetic reference lab

The following standard-library Python fixture uses exact rational arithmetic. It tests identities and selected contract boundaries, not a complete matching engine.

```python
from fractions import Fraction as F

y = list(map(F, [100, 110, 103, 112, 106, 115]))
d = [None] + [b-a for a,b in zip(y,y[1:])]
p = [F(0)]
for v in d[1:]:
    p.append(p[-1]+v)

def coords(values, anchor):
    return [v-values[anchor] for v in values]

def h(values, anchor, members):
    assert members and len(set(members)) == len(members)
    return values[anchor]-sum(values[i] for i in members)/len(members)

ids = list(range(6))
assert d == [None,10,-7,9,-6,9]
assert p == [0,10,3,12,6,15]
for a in ids:
    assert coords(y,a) == [v-p[a] for v in p]
    for b in ids:
        da = coords(y,a)
        assert coords(y,b) == [v-da[b] for v in da]
        assert h(y,b,ids)-h(y,a,ids) == y[b]-y[a]
assert h(y,5,ids) == F(22,3)
assert h(y,3,ids) == F(13,3)
assert h(y,3,[0,1,2,3]) == F(23,4)
assert coords([v+20 for v in y],5) == coords(y,5)
assert h([2*v for v in y],5,ids) == F(44,3)
assert h(y,5,[0,1,4,5]) == F(29,4)
assert sum(d[2:5]) == -4

def interval_distance(t,c):
    l,u=t; a,b=c
    assert l<=u and a<=b
    return max(0,l-b,a-u), max(abs(l-b),abs(u-a))

def condition(t,c,tau):
    lo,hi=interval_distance(t,c)
    return 'SATISFIED' if hi<=tau else 'VIOLATED' if lo>tau else 'UNRESOLVED'

# Anchor included: coefficient 5/6; other five values sum to 531.
lo,hi = (F(5,6)*a-F(531,6) for a in [114,116])
assert (lo,hi)==(F(13,2),F(49,6))
assert condition((F(22,3),F(22,3)),(lo,hi),F(1))=='SATISFIED'
assert condition((F(22,3),F(22,3)),(lo,hi),F(1,2))=='UNRESOLVED'
assert condition((7,8),(10,11),2)=='UNRESOLVED'
assert condition((7,8),(11,12),2)=='VIOLATED'
assert 20000+1000*10+200*100==50000
print('All fixture assertions passed.')
```

## 14. Bottom-Up roadmap and Relay opportunities

G0: fixed local and anchor references with exact transformations. G1: versioned reference objects, explicit membership and point-in-time qualification. G2: bounded alternative anchors, interval descriptors and dependency-aware reuse. G3: controlled reference-selection method learning and conditional method distribution. G4: cross-domain reference formation, correspondence and adaptive FIU organization.

Advance only after the preceding contract is testable. The initial MVP should not require general graph registration, automatic reference invention or unrestricted recursive feedback. Preserve these as Relay opportunities. A useful first Relay experiment is to compare candidate-specific anchor enumeration against staged localization on a controlled synthetic dataset with known ground truth and ambiguous anchors.

## 15. Related project assets and conclusion

- [MCPMA-004 — Reference Decoupling](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md)
- [SPEC-004 — Reference Transform](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md)
- [SPEC-007 — Anchor and Frame Construction](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md)
- [EX-003 — Two Delta Reference Systems](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md)
- [EXT-002 — Missing VIP and Responsibility Routing](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md)
- [EXT-005 — Alternative Framing and Normalization](EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md)
- [EXT-007 — Learning Filtering Methods](EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md) (planned companion).

The principal contribution proposed here is a separation of reference availability, reference qualification and computational responsibility. The mathematical identities are established under their stated assumptions; the general architecture and its economic advantages require empirical validation. The terminology PRF is a project research label, not a claim of exclusive novelty.

> Do not require every reference to exist before computation begins. Let qualified upstream results establish downstream references, preserve their dependencies, and learn when reference formation is worth its computational cost.
