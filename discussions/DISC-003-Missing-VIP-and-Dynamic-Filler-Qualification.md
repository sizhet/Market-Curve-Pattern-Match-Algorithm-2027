# DISC-003 — Missing VIP and Dynamic Filler Qualification

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Discussion date:** 2026-12-15  
**Status:** Reconstructed discussion archive; proposed methods and synthetic illustrations, not empirical market results.

## 1. Purpose and provenance

This archive preserves the conceptual transition from missing VIP events and unaligned matching to a control-plane-driven qualification interface. It follows [DISC-001](DISC-001-Original-PRD-and-Core-Algorithm-Proposal.md) and [DISC-002](DISC-002-Algorithm-Review-Extensions-and-Critical-Synthesis.md). It is an editorial reconstruction of the available discussion context, not a verbatim transcript. The motivating observations and proposed plugin originated in the research discussion; the formal contracts, counterexamples and qualification requirements represent subsequent engineering refinements.

The central insight is that a search engine need not internalize every domain-specific judgment about the importance of a structural member. Some of that responsibility can be assigned to a replaceable qualification method governed by a Control Plane. This is a restricted but potentially valuable way to simplify near-aligned matching while preserving the evidence required for more general structural intelligence.

## 2. The initial observation: market curves versus general time series

The discussion began with the observation that missing VIP events may be relatively uncommon in well-observed stock-market curves, while missing structural members can be a substantial problem in general time-series applications. This motivates an aligned-first MVP, not a universal empirical assertion about financial data.

Liquid instruments observed at consistent sampling intervals may provide comparatively regular input. Nevertheless, trading halts, gaps, illiquidity, corporate actions, sampling choices, smoothing and extrema thresholds can all change the recognized event sequence. Complete raw observations do not guarantee complete structural recognition. The actual frequency of missing or extra VIPs must be measured under declared extraction and observation contracts.

General time series may represent incomplete projections of a physical or organizational state. Geological measurements, robot sensors and business reporting can have different observation frequencies, inaccessible regions, delayed evidence and measurement failures. A structural member that appears absent may be unobserved, unrecognized, unqualified under a Perspective, or genuinely absent.

| Missing VIP category | Interpretation | Appropriate computational responsibility |
|---|---|---|
| Observation Missing | Required raw evidence is unavailable | Acquire evidence, or explicitly qualify conditional inference |
| Recognition Missing | Evidence exists but extraction did not identify the member | Local re-extraction and recognition-method comparison |
| Perspective Missing | Member is not qualified at the current scale or threshold | Evaluate an alternative compatible Perspective |
| Structural Missing | Expected member is genuinely absent under the declared contract | Record structural difference and evaluate partial correspondence |
| Unresolved cause | Available evidence cannot distinguish the alternatives | Preserve competing explanations and request bounded evidence |

Missing evidence is not evidence of absence. The categories are diagnostic hypotheses until evidence supports a particular classification. A missing member must not automatically be converted into a filler.

## 3. Matching maturity and responsibility routing

Three levels were distinguished during the discussion:

- **L1 — Aligned:** declared one-to-one correspondence with compatible structural roles and frame membership.
- **L2 — Near-Aligned:** bounded extra or missing members, local granularity differences and explicitly qualified partial correspondence. The initial filler plugin addresses candidate-side extras, not arbitrary target-side omissions.
- **L3 — General Unaligned:** partial, one-to-many or uncertain correspondence across potentially incomplete structures. Multiple hypotheses and weak evidence may be necessary.

The initial market MVP should emphasize L1 and a restricted L2. L3 is a research frontier, not a capability implied by a successful sequence merge.

A downstream scoring tree may detect an alignment residual and issue a localized request to an upstream extraction or observation FIU. The request should carry the affected interval, expected role, evidence references, competing explanations, budget and original contract revision. The response may provide newly qualified evidence, an alternative Perspective, a structural difference or an unresolved status. Requalification creates a new result revision rather than silently changing the original decision.

However, downstream routing cannot recover candidates that were never localized. Phase 1 must therefore expose its coverage limitations and reserve a bounded near-aligned search or exploration route. A strict token index cannot claim completeness for a more permissive matching contract merely because Phase 3 supports partial correspondence.

## 4. The proposed engineering shift: dynamic filler qualification

The user proposed that the Event Sequence Search Engine's Merge Algorithm accept a Control Plane and use a small plugin to determine whether a low-quality VIP may be treated as a filler or stop word. The motivating interface was:

```cpp
bool isFiller(const EventWord& w, const ControlPlane& cp);
```

The significance of this proposal is the separation of mechanism from qualification. The merge engine handles ordered traversal and matching. The plugin determines which observed members may be skipped for the current purpose. The Control Plane supplies the applicable Perspective, quality criteria, protected roles, budgets and method versions.

**Stable Merge Engine + Learnable Qualification Plugin + Evolving Control Plane.**

The Boolean interface is appropriate only for resolved decisions. The richer authoritative contract in [SPEC-006](../specs/SPEC-006-Dynamic-Filler-Plugin-and-Qualification-Control.md) distinguishes RETAIN, FILLER and UNRESOLVED, with evidence references, reason codes and dependency versions. Unknown quality is not zero quality. Protected members remain retained when the resolved policy requires it; retention does not itself qualify a triggering anchor.

A dynamic filler is not necessarily a native filler token. It can be an observed P, V or C whose importance is insufficient for a specific localization task. The original token and CCC remain immutable. Different tasks can legitimately produce different effective views of the same observations. Phase 1 qualification must not silently dictate Phase 2 frame membership or Phase 3 correspondence.

![Control Plane and Dynamic Filler Qualification](../figures/Fig-007-Control-Plane-and-Dynamic-Filler-Qualification.png)

## 5. Canonical discussion example and subsequent refinement

The following manually labeled fixture is inherited from [EX-005](../examples/EX-005-Dynamic-Filler-Downgrade-Lab.md). Prominence values are supplied CCCs rather than automatically extracted measurements. All evidence is assumed available at the fixture cutoff.

| ID | Time (s) | Price | Original token | Prominence | Effective token |
|---:|---:|---:|:---:|---:|:---:|
| 0 | 0 | 110 | P | 7 | P |
| 1 | 60 | 103 | V | 7 | V |
| 2 | 120 | 104 | P | 0.5 | F |
| 3 | 180 | 103.5 | V | 0.5 | F |
| 4 | 240 | 112 | P | 6 | P |
| 5 | 300 | 106 | V | 6 | V |
| 6 | 360 | 115 | P | 9 | P |

The target is `P V P V P`. The illustrative policy downgrades eligible P/V members strictly below prominence 1 and protects the final member. The original sequence `P V P V P V P` becomes `P V F F P V P`, yielding effective sequence `P V P V P`. The matched IDs are `[0,1,4,5,6]`; the skipped IDs are `[2,3]`. ID 6 is an anchor hypothesis, subject to independent Phase 2 qualification.

The original adjacent deltas are `[undefined,-7,1,-0.5,8.5,-6,9]`. After projection the effective deltas are `[undefined,-7,9,-6,9]`. In particular, the new delta from ID 1 to ID 4 is the telescoping sum `1 - 0.5 + 8.5 = 9`. The absolute connecting path is 10, not 9. The excess variation is 1. These distinct quantities allow the Control Plane to constrain hidden variation rather than merely count skipped words.

The example uses a maximum consecutive filler count of 2, total count of 4, skipped-member span of 120 seconds and absolute connecting path of 10. The actual skipped-member span is 60 seconds. Equality at the path budget is permitted. These are synthetic settings, not calibrated market recommendations.

### Why prequalification matters

A mismatch-only plugin is insufficient for the intended deterministic policy. At ID 2, the weak P already matches the next target P. A greedy engine that asks whether a word is filler only after a mismatch may consume IDs 2 and 3 and finish at ID 4, rather than obtaining the intended anchor hypothesis at ID 6. Prequalification makes the policy explicit before consumption. Alternative interpretations may still be explored through separate versioned policies; prequalification does not prove that one interpretation is universally correct.

### Complexity boundary

For a fixed candidate start, a deterministic monotone merge with constant-time qualification and no backtracking takes O(m+s) work, where m is the number of required target members and s is the number of traversed fillers. This excludes preparation and output costs. Searching K eligible starts can require O(K(m+s)) work in addition to index construction and qualification. Expensive neighborhood policies, alternative alignments or branching change this bound. Generic dynamic-programming alignment may require O(mn) work for sequences of lengths m and n, but it solves a broader problem. The comparison is not evidence of universal superiority.

## 6. Missing VIP and Half-Magnitude sensitivity

The discussion also exposed a separate geometric responsibility. For a fixed anchor y_a and an equal-weight frame of n members, H = y_a - mean(y). If one non-anchor member y_k is omitted, with n > 1 and the anchor unchanged, then:

`H_new - H = (y_k - mean(y))/(n - 1)`.

An extreme missing member or small frame can produce a large descriptor change. For the canonical six-member frame `[100,110,103,112,106,115]`, the original H is 22/3. Omitting the first member gives H = 29/5 and a change of -23/15. This is a mathematical sensitivity example, not permission to alter frame membership. The anchor-included frame is manually designated; it is not the output of automatic VIP extraction.

A missing member can therefore create false rejection in a heuristic geometric filter. A compatible uncertainty interval may support PASS, REJECT or UNDETERMINED, but certified exclusion requires a valid bound under the final acceptance contract. Unresolved evidence should be forwarded or routed for supplementation, not silently converted into a definite rejection. See [EXT-002](../extensions/EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md) and [SPEC-008](../specs/SPEC-008-Half-Magnitude-Filtering-Algorithm.md).

## 7. From dynamic stop words to contextual structural nodes

The discussion generalized the interface to structural members:

```cpp
bool isSkippable(const StructuralNode& node, const ControlPlane& cp);
```

This is a proposed abstraction, not a claim that all structures share sequence semantics. Text tokens, time-series events, trajectory-channel members, calling-path nodes and graph vertices may each have purpose-dependent importance. A calling-path operation with required side effects cannot be omitted merely because its local score is low. Graph projection must preserve declared connectivity and dependency constraints. A skipped observation remains available for later evidence review.

The transferable idea is that structural existence and computational qualification are separate attributes. Qualification is relative to purpose, Perspective, evidence and constraints. The stable interface can support specialized methods without requiring a generic engine to implement all domain semantics. This is the research connection to learnable interfaces, FIU responsibility sharing and conditional inheritance.

## 8. Method learning, validation and open residuals

Candidate qualification methods may vary prominence thresholds, duration criteria, confidence, local noise, target roles and skip budgets. Their learning resources include successful downgrades, false candidate expansion, missed correct occurrences, wrongly downgraded meaningful VIPs and downstream residuals. The learning process should separate method proposal, controlled execution and independent validation.

A comparative experiment should freeze the candidate universe and final acceptance contract, compare strict search, static filler, dynamic filler and bounded alignment, and report localization recall, candidate expansion, false rejection, coverage and end-to-end cost. Use independently adjudicated correspondence or exhaustive reference qualification where appropriate. Include unknown quality, protected members, hard boundaries, same-token ambiguity and genuinely missing required target events. A faster policy with unacceptable recall loss must not be promoted as an equivalent replacement.

Missing structure may itself be informative. The proposed research path is Missing → Residual → Localization → Explanation Hypothesis → Validation → Differential Branching. A branch should be considered only after distinguishing observation and recognition artifacts from meaningful structural absence and independently qualifying the resulting method. Market associations do not establish causality.

The proposed relay belongs principally to RP-002, with dependencies on RP-001 search, RP-003 framing and RP-004 correspondence. See [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md), particularly OR-03 through OR-05 and OR-10, and [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md). No autonomous learning, market advantage or general unaligned matching capability has been demonstrated by this archive.

## 9. Research inheritance and traceability

- [MCPMA-006](../papers/MCPMA-006-Control-Plane-Driven-Dynamic-Filler-Qualification.md): core architecture.
- [SPEC-005](../specs/SPEC-005-Event-Sequence-Search-and-Merge-Engine.md): merge and coverage contract.
- [EXT-001](../extensions/EXT-001-From-Aligned-Market-Curve-Matching-to-General-Unaligned-Time-Series-Intelligence.md): matching maturity.
- [EXT-003](../extensions/EXT-003-From-Dynamic-Filler-Words-to-Contextual-Structural-Nodes.md): generalization.
- [EXT-004](../extensions/EXT-004-Multi-Scale-VIP-Perspectives-and-Adaptive-Event-Languages.md): multi-scale qualification.
- [RESEARCH-HIGH-WATER-MARKS](../research/RESEARCH-HIGH-WATER-MARKS.md): HWM-05 and related architectural insights.

The following executable arithmetic checks preserve the synthetic examples independently of any proposed search implementation:

```python
from fractions import Fraction as F
p = list(map(F, ['110','103','104','103.5','112','106','115']))
ids = [0,1,4,5,6]
assert [p[b]-p[a] for a,b in zip(ids,ids[1:])] == [-7,9,-6,9]
path = sum(abs(p[i+1]-p[i]) for i in range(1,4))
assert path == 10 and path-abs(p[4]-p[1]) == 1
y = list(map(F, [100,110,103,112,106,115]))
h = y[-1]-sum(y)/len(y)
h_new = y[-1]-sum(y[1:])/(len(y)-1)
assert h == F(22,3) and h_new == F(29,5)
assert h_new-h == (y[0]-sum(y)/len(y))/(len(y)-1) == F(-23,15)
```

**Research principle:** Preserve structural evidence; qualify its computational role in context; learn the qualification method without unnecessarily destabilizing the execution mechanism.
