# EXT-002 — Missing VIP Intelligence and Upstream Responsibility Routing

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Research extension; proposed architecture and executable synthetic fixture  
**Companion:** [EXT-001](EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md)

## Abstract

An unmatched Very Important Point (VIP) is not necessarily an absent structural member. It may reflect unavailable observations, an inadequate recognition method, an incompatible Perspective, or a genuine structural difference. Treating these conditions as equivalent introduces false exclusions, misleading similarity scores, and unnecessary alignment complexity. This extension proposes Missing VIP Intelligence as an explicit computational responsibility: discover a correspondence residual, localize its possible causes, call the appropriate upstream intelligence units, and requalify the affected result under a versioned contract. The approach preserves observed evidence, separates inference from observation, bounds recursive computation, and opens a path from meaningful structural absence to conditional differential branching. The architecture is proposed rather than empirically established; the mathematical identities and synthetic reference checks are separately identified.

## 1. Research motivation

MCPMA-2027 separates symbolic localization, anchor-based geometric filtering, and structural fine matching. Its initial market MVP favors aligned and near-aligned VIP sequences. Regular trading-bar observations and a shared extraction Perspective may make such a fast path useful, but this is a hypothesis requiring measurement. Trading halts, gaps, illiquidity, smoothing and threshold crossings can still produce missing members. Complete raw observations do not guarantee complete structural recognition.

General time series amplify the problem. A robot may temporarily lose sight of an object; a geological survey may sample only a small portion of a trajectory; an industrial sensor may fail during a transition. The observed sequence is not necessarily the complete underlying process.

The central proposal is to avoid assigning every such uncertainty to a general alignment algorithm. A downstream unit should identify the residual and request the smallest qualified upstream computation that could resolve it.

## 2. Four types of Missing VIP

| Type | Meaning | Candidate responsibility | Evidence needed |
|---|---|---|---|
| Observation Missing | Required raw observations are unavailable or invalid | Observation acquisition or quality FIU | Sampling manifest, gap boundaries, availability timestamps |
| Recognition Missing | Available observations support a member not emitted by the configured extractor | VIP recognition FIU | Local raw evidence and reproducible extraction comparison |
| Perspective Missing | A member is not qualified under the current scale or Perspective but may qualify under another | Perspective and Control Plane FIU | Explicit alternative Perspective and compatibility assessment |
| Structural Missing | The expected member is absent within an adequately observed and qualified structural scope | Correspondence and structural interpretation FIU | Coverage, detection capability and explicit absence criterion |

These are explanatory hypotheses, not mutually exclusive ground-truth labels. Observation gaps can coexist with recognition errors. An unqualified absence claim remains UNKNOWN. Even a qualified structural absence is relative to a specified detection contract, not proof that no underlying event occurred.

Extra VIP, ambiguous anchors, one-to-many correspondence and temporal distortion are related residuals but are not automatically Missing VIP cases.

## 3. Missing VIP as a first-class CCC object

A Missing VIP record should retain:

```json
{
  "residual_id": "R-001",
  "target_member_id": "T1-M2",
  "candidate_id": "W1",
  "candidate_interval": [60, 180],
  "expected_type": "V",
  "observed_member_ids": [],
  "hypotheses": ["OBSERVATION_MISSING", "RECOGNITION_MISSING"],
  "evidence_status": "UNRESOLVED",
  "observation_revision": "obs-v1",
  "perspective_id": "P-base",
  "method_version": "extract-v1",
  "decision_cutoff": 300,
  "remaining_calls": 2
}
```

This illustrative schema distinguishes a target expectation from an observed candidate member. It must not insert the expected target value into the candidate's raw observations. Production records additionally require units, time conventions, evidence references, dependency digests, uncertainty bounds and an audit trail.

A candidate hypothesis may inherit type, role or plausible range from a target or historical neighbor through NCII-style conditional inheritance. Such inherited information is guidance or inferred evidence, never a replacement for observation. A hypothesis may be useful for choosing the next call without being qualified for final scoring.

## 4. Three-phase responsibility allocation

| Phase | Discovery and responsibility | Boundary |
|---|---|---|
| 1 — Event Sequence Search | Detect local sequence gaps; allow bounded near-aligned alternatives and dynamic filler qualification | Strict token search alone can miss candidates before later phases see them |
| 2 — Anchor and Frame Qualification | Detect uncertain membership, anchor ambiguity and unstable Half-Magnitude | Do not certify exclusion using incompatible or incomplete frames |
| 3 — Structural Matching | Localize unmatched members, coverage deficits and correspondence residuals | Do not silently infer observations or force one-to-one alignment |

Phase 3 may call Phase 2 to revise a frame, Phase 1 to reconsider a local sequence, or the observation layer to recover available evidence. Phase 2 may likewise request local recognition. Calls are explicit, bounded and auditable, not unrestricted backward execution.

The strict fast path remains available. A bounded alternative search must be deliberately enabled when recall requirements warrant it. Candidates excluded by an incomplete heuristic search cannot be recovered merely by adding a Phase 3 router.

## 5. Mathematical sensitivity of Half-Magnitude

For a fixed frame of n members including an observed anchor a, define

$$H=y_a-\bar y,\qquad \bar y=\frac{1}{n}\sum_i y_i.$$

Removing a non-anchor member k while keeping the anchor unchanged gives, for n > 1,

$$H'-H=\frac{y_k-\bar y}{n-1}.$$

For the canonical manually designated frame `[100,110,103,112,106,115]`, H = 22/3. Removing 100 gives H' = 29/5 = 5.8, a signed residual of -23/15. Removing 103 gives H' = 32/5 = 6.4, a residual of -14/15. A tolerance of 1 would flag the first case but not the second. Neither flag alone establishes structural absence or final rejection.

If a known slot is missing and its value is bounded by [l,u], with fixed cardinality n, observed sum S and known anchor, then

$$H\in[y_a-(S+u)/n,\;y_a-(S+l)/n].$$

For the first slot bounded by [99,101], S = 546, n = 6, anchor = 115, the resulting interval is [43/6,45/6]. This is a conditional enclosure, not a recovered observation. Unknown cardinality, uncertain anchor or dependent slot constraints require a different enclosure or an unresolved result.

For intervals [a,b] and [c,d], the distance lower bound is max(0,a-d,c-b); the upper bound is max(|a-d|,|b-c|). Against a tolerance tau, upper <= tau establishes the H condition, lower > tau establishes its violation, and intermediate cases remain unresolved. A violation becomes a safe final exclusion only if a compatible downstream necessary-condition proof exists. The fixed aligned MAE bound from SPEC-008 cannot be transferred automatically to arbitrary unaligned correspondence.

## 6. Missing evidence in a scoring tree

For a fixed nonnegative normalized weight vector and leaf scores in [0,1], let L be the weighted sum of observed scores and c the observed weight. The possible root score lies in [L,L+1-c]. For example, a known score 0.9 at weight 0.7 and an unknown leaf at weight 0.3 give [0.63,0.93]. At threshold 0.8, the result is unresolved. Renormalizing the known leaf to 0.9 would conceal uncertainty.

A score interval is not a probability or statistical confidence interval. Mandatory evidence gates, anchor validity and structural vetoes remain separate. The bound assumes a fixed additive scoring contract; a learned or nonlinear aggregator requires its own proof.

## 7. Upstream responsibility routing protocol

1. **Discover:** emit a residual with target role, candidate interval and failed correspondence condition.
2. **Localize:** inspect observation coverage, extractor trace, Perspective and anchor evidence.
3. **Propose:** generate one or more explanation hypotheses with explicit evidence requirements.
4. **Route:** call the smallest relevant upstream FIU under a bounded budget.
5. **Echo:** return observed or inferred evidence, changed dependencies, unresolved hypotheses and cost.
6. **Requalify:** recompute only affected descendants under a compatible contract.
7. **Publish:** retain old and new results, qualification status and remaining residuals.

Suggested interfaces:

```text
localizeMissing(residual, evidenceSnapshot, controlPlane) -> HypothesisSet
routeMissing(hypotheses, dependencyGraph, budget) -> CallPlan
executeCall(call, pointInTimeSnapshot) -> EvidenceEcho
requalify(affectedRegion, echo, resolvedContract) -> QualificationRecord
```

The router is a method proposal unit; the called FIU executes; the qualification unit verifies. This separation follows the method-learning architecture rather than letting the proposing unit certify its own success.

## 8. Control Plane and bounded recursion

The resolved Control Plane specifies eligible Perspective transitions, protected anchors, minimum observation coverage, local search radius, maximum calls, maximum depth, evidence cutoff, allowed inference methods and qualification thresholds. Values are versioned and frozen per task.

A call identity includes residual identity, requested method, evidence revision, Perspective and affected interval. Repeating an identical call without new evidence is prohibited. A dependency graph and visited-call set prevent cycles. A new evidence revision may justify another call, subject to the remaining budget. Budget exhaustion returns UNRESOLVED or PARTIAL, never a fabricated rejection.

A changed Perspective is a new computational contract. Its scores cannot be silently mixed with the original scores. The system must requalify both target and candidate where required. Preserve original events, effective event words and all alternate recognition results separately.

## 9. Four Bottom-Up routing scenarios

| Scenario | Initial evidence | Upstream call | Expected result |
|---|---|---|---|
| A | Gap in required interval | Recover observations available at cutoff | Recompute if recovered; otherwise unresolved |
| B | Complete observations; local valley suppressed by extractor | Local re-extraction | Candidate recognition hypothesis, then qualification |
| C | Member below current scale threshold | Alternative Perspective | New versioned comparison; no automatic equivalence |
| D | Complete coverage and qualified detection of absence | Correspondence/absence assessment | Explicit structural gap under current contract |

Scenario D is not automatically a market signal. It is an opportunity to test whether the structural difference has reproducible conditional consequences. Dynamic filler qualification addresses low-quality extra members but cannot reconstruct a genuinely unobserved critical member.

## 10. Historical computation reuse and Mountain-Echo

An evidence echo may invalidate VIP extraction, event words, candidate localization, anchor frames, H descriptors, pair scores or group certificates. Dependency localization determines the affected region. A group bound containing unresolved members must either enclose them conservatively or route them to a separately accounted frontier. It must not represent only known members while claiming full coverage.

Historical CCC and prior explanations may guide Calling priority. Exact reuse requires compatible evidence and method versions; conditional reuse requires a new proof; guidance may influence search order only. A certificate valid for an immutable old region is not automatically valid for an expanded or revised region.

This connects Missing VIP Intelligence to dual differential trees and Mountain-Echo Calling–Echoing–Grouping. The proposed router can learn which local calls are most informative without compromising certified exclusion boundaries.

## 11. From meaningful absence to differential branching

A candidate research pathway is:

**Missing → Residual → Localization → Explanation Hypothesis → Validation → Differential Branching.**

Consider a recurring target with a final valley before its triggering anchor. Some occurrences lack that valley under a qualified observation and detection contract. A child pattern may represent this conditional structural variant while inheriting compatible event language, search and framing methods from the parent. The child must have an explicit predicate, coverage requirements, method version and evidence lineage.

Do not branch merely because a missing member coincides with a profitable historical outcome. Compare against the parent and appropriate controls, penalize complexity, account for multiple testing and dependence, freeze the proposal, and evaluate on fresh chronological evidence. Separate morphology, context and outcome. Association does not establish causal interference.

The lifecycle is PROPOSED → DEVELOPMENT_QUALIFIED → INDEPENDENTLY_VALIDATED → ACTIVE, with revision and retirement paths. Unknown cases remain unresolved or use a separately qualified fallback; they do not silently enter the absence branch.

## 12. Computational economics and method learning

For N residuals, suppose a direct general alignment costs c_g per residual. A routed strategy costs N c_d + sum_j K_j c_j + R, where c_d is diagnosis cost, K_j counts calls to responsibility j, c_j is its cost and R covers coordination and maintenance. Savings require this total to be less than N c_g under comparable coverage and qualification requirements.

Illustratively, N=1000, c_g=100, c_d=2, 300 local calls at 10, 100 general calls at 100, and R=500 give 15,500 versus 100,000 hypothetical cost units. This is not a measured speedup. Failed diagnoses, repeated calls and poor coverage may erase the advantage.

Learning objects include residual classifiers, call priority, local interval selection, Perspective selection, evidence acquisition, stopping rules and branching criteria. CDE counterexamples should include wrong diagnoses, false exclusions, repeated ineffective calls and incorrectly inherited evidence. Method learning must preserve safety and coverage constraints independently of cost optimization.

## 13. Executable synthetic reference checks

The following standard-library fixture checks mathematical identities, uncertainty qualification and a deliberately simplified deterministic router. It is not a VIP detector, a learned classifier or a production replay engine.

```python
from fractions import Fraction as F

frame = list(map(F, [100, 110, 103, 112, 106, 115]))
def h(xs):
    return xs[-1] - sum(xs) / len(xs)

assert h(frame) == F(22, 3)
for k in range(5):
    reduced = frame[:k] + frame[k+1:]
    assert h(reduced) - h(frame) == (frame[k] - sum(frame)/6)/5
assert h(frame[1:]) == F(29, 5)
assert h(frame[:2] + frame[3:]) == F(32, 5)

S = sum(frame[1:])
interval = (115-(S+101)/6, 115-(S+99)/6)
assert interval == (F(43,6), F(45,6))

def distance_bounds(A, B):
    a,b = A; c,d = B
    assert a <= b and c <= d
    return max(0,a-d,c-b), max(abs(a-d),abs(b-c))

def condition(A,B,tau):
    lo,hi = distance_bounds(A,B)
    return 'SATISFIED' if hi <= tau else 'VIOLATED' if lo > tau else 'UNRESOLVED'

assert condition(interval,(h(frame),h(frame)),F(1,6)) == 'SATISFIED'
assert condition((7,8),(9,10),2) == 'UNRESOLVED'
assert condition((7,8),(11,12),2) == 'VIOLATED'
assert condition((7,7),(9,9),2) == 'SATISFIED'
L = F(7,10)*F(9,10)
assert (L,L+F(3,10)) == (F(63,100),F(93,100))
assert L < F(4,5) < L+F(3,10)

# Explicit fixture evidence flags, not inferred diagnoses.
def route(coverage, recognition_trace, alternative, absence_qualified):
    if coverage != 'COMPLETE':
        return 'OBSERVATION_FIU'
    if recognition_trace == 'SUPPORTED_UNEMITTED':
        return 'RECOGNITION_FIU'
    if alternative == 'SUPPORTED':
        return 'PERSPECTIVE_FIU'
    if absence_qualified:
        return 'CORRESPONDENCE_FIU'
    return 'UNRESOLVED'

assert route('GAP',None,None,False) == 'OBSERVATION_FIU'
assert route('COMPLETE','SUPPORTED_UNEMITTED',None,False) == 'RECOGNITION_FIU'
assert route('COMPLETE',None,'SUPPORTED',False) == 'PERSPECTIVE_FIU'
assert route('COMPLETE',None,None,True) == 'CORRESPONDENCE_FIU'
assert route('COMPLETE',None,None,False) == 'UNRESOLVED'
assert route('UNKNOWN',None,None,True) == 'OBSERVATION_FIU'

class Budget:
    def __init__(self,n):
        self.remaining=n
        self.seen=set()
    def call(self,key):
        if key in self.seen or self.remaining <= 0:
            return 'UNRESOLVED'
        self.seen.add(key)
        self.remaining-=1
        return 'CALL'

b=Budget(2)
assert b.call(('R1','extract-v1','obs-v1')) == 'CALL'
assert b.call(('R1','extract-v1','obs-v1')) == 'UNRESOLVED'
assert b.call(('R1','extract-v1','obs-v2')) == 'CALL'
assert b.call(('R1','extract-v2','obs-v2')) == 'UNRESOLVED'
assert 1000*2+300*10+100*100+500 == 15500
print('All fixture assertions passed.')
```

## 14. Validation roadmap and research hypotheses

| ID | Testable hypothesis | Suggested experiment |
|---|---|---|
| H1 | Aligned fast-path coverage is sufficient for a useful market MVP | Measure coverage by instrument, sampling scale and market regime |
| H2 | Typed diagnosis reduces incorrect missing-member treatment | Inject known observation, recognition, Perspective and structural perturbations |
| H3 | Local upstream calls reduce cost at matched recall | Compare against direct constrained alignment and exhaustive reference |
| H4 | Uncertain frame bounds reduce false exclusions | Compare complete-frame oracle, naive deletion and interval-aware filtering |
| H5 | Dependency-aware reuse preserves results after revisions | Compare incremental outputs with full recomputation under identical contracts |
| H6 | Qualified structural absence can support useful branches | Freeze branch predicates and evaluate on fresh chronological market data |

Report diagnosis confusion matrices, unresolved rates, candidate recall, false exclusion rates, evidence acquisition cost, latency, repeated calls, coverage and branch stability. Ground-truth structural absence may itself be uncertain; retain annotation disagreement. Synthetic injections establish controlled behavior, not real-world prevalence. Market outcomes require point-in-time replay, costs, chronological partitions and independent validation as in EX-016.

## 15. Cross-domain relay and open residuals

Robotics may route occlusion to observation or sensor fusion; AI Geometrics may route sparse observations to survey evidence or uncertainty-aware spatial correspondence; industrial processes may route a missing step to event logging, optional-path qualification or fault diagnosis. In each case, the generic interface may transfer, while detection criteria and safety requirements remain domain-specific.

Open research includes calibrated multi-hypothesis diagnosis, joint anchor/member uncertainty, safe bounds under variable cardinality, learned call planning, distributed FIU scheduling, and evidence-aware structural absence detection. A production implementation must address late data, corrections, access constraints and immutable decision-time snapshots.

## 16. Integration and conclusion

- [EXT-001](EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md): correspondence levels and progressive escalation.
- [EXT-003](EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md): contextual qualification of extra or low-value members.
- [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md): certified filtering boundaries.
- [SPEC-009](../specs/SPEC-009-VIP-Correspondence-and-Scoring-Tree-Algorithm.md): correspondence and scoring contracts.
- [EX-012](../examples/EX-012-Event-Interference-and-Pattern-Branching-Lab.md): conditional branching.
- [EX-015](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md): dependency-aware reuse.
- [EX-016](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md): independent validation.
- Planned figure: `../figures/Fig-020-Missing-VIP-Types-and-Responsibility-Routing.png`.

> Missing evidence is not evidence of absence. Localize the residual, call the responsible intelligence unit, preserve the distinction between observation and inference, and requalify before branching.

The proposed extension turns missing-member handling into a potential resource for growing structural intelligence. Its value must be established by controlled experiments and independent evidence rather than by architectural plausibility alone.
