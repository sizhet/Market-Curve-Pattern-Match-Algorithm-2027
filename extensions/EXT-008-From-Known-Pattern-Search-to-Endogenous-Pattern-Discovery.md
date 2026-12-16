# EXT-008 — From Known Pattern Search to Endogenous Pattern Discovery

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research extension; proposed architecture and synthetic reference experiment, not an empirically validated market strategy.

## Abstract

Known-pattern search begins with an externally supplied target. Endogenous pattern discovery instead uses accumulated observations, qualified occurrences, unexplained residuals and conditional differences to propose new targets and new methods for finding them. This extension develops a controlled transition between these capabilities. It retains the three-phase MCPMA architecture as a reusable recognition service while adding proposal generation, independent structural qualification, market evaluation, differential organization and method learning. Endogenous means that proposals can arise from the system's own accumulated computational resources under explicit objectives and constraints; it does not imply autonomous scientific validity or profitable trading.

## 1. From a supplied target to a growing research object

The original problem is to locate occurrences of a target pattern in market curves, qualify their structural similarity and separately measure their subsequent impact. Its output is more than a list of matches: it includes correspondence maps, rejected candidates, unresolved evidence, frame descriptors, scoring residuals, event context and method lineage.

These outputs can become inputs to another intelligence unit. A discovery unit asks which recurring structures are poorly represented by existing targets, which accepted occurrences contain stable subgroups, and which methods systematically miss meaningful evidence. The resulting pattern proposals return to the recognition service as candidate targets. Search therefore becomes a reusable component of discovery rather than its replacement.

![From pattern search to growing method intelligence](../figures/Fig-021-From-Pattern-Search-to-Growing-Method-Intelligence.png)

The figure is a planned companion asset in the release structure.

## 2. Two coupled learning loops

**Pattern learning** changes the objects being recognized: prototypes, membership, anchors, permissible variations, contextual conditions and family relationships.

**Method learning** changes the procedures used to generate, localize, filter, align, qualify and organize those objects. A method that proposes a useful pattern is not necessarily a generally useful discovery method. Its transfer capability must be evaluated separately on other families or time periods.

A mother FIU may coordinate proposal, recognition, validation and organization child FIUs. The proposal unit must not grant its own proposals active status. The execution unit records reproducible results; the validation unit applies frozen qualification contracts to independent evidence. The organizational unit maintains lineage and dependencies.

## 3. Five sources of endogenous proposals

| Source | Candidate proposal | Necessary safeguard |
|---|---|---|
| Recurrent unexplained windows | New prototype | Sample outside known matches to avoid closed-world bias |
| Within-family residuals | Structural child pattern | Demonstrate stable structural separation |
| Repeated missing or extra VIP | Alternative membership contract | Diagnose observation and recognition errors first |
| Event-conditioned differences | Contextual child method or pattern | Separate morphology from outcome and causal claims |
| Method disagreement | New representation or discovery method | Compare under a common reference universe |

Unvisited windows, heuristic exclusions and unresolved observations must remain visible in the discovery coverage ledger. A system trained exclusively on its own accepted matches can reinforce its existing vocabulary while overlooking genuinely new structures.

## 4. Discovery pipeline and computational responsibilities

1. **Observe:** create point-in-time curve windows and immutable evidence references, including an explicit exploration sample from outside the accepted occurrence set.
2. **Localize:** organize windows using P/V/C/F Event Language, adjacent deltas and multiple qualified Perspectives.
3. **Propose:** group compatible descriptors, inspect residuals and select representative observed prototypes or explicitly synthetic prototypes.
4. **Recognize:** use the existing three-phase MCPMA search service against a frozen candidate pattern definition.
5. **Qualify structure:** test support, stability, correspondence, distinctness, coverage and sensitivity to settings.
6. **Evaluate impact:** use a separate point-in-time outcome protocol with costs, matched controls and independent chronological partitions.
7. **Organize:** register qualified patterns and conditional methods, preserving parent-child relationships and rejected alternatives.
8. **Learn:** use failures and costs to propose changes to discovery methods and responsibility allocation.

This sequence is a proposed FIU composition. Some steps may run in parallel, but dependencies and evidence availability constrain execution order. A budget-limited search must report incomplete coverage rather than assert that no new patterns exist.

## 5. Pattern proposal contract

A proposal is a versioned research object, not a trading instruction. Its minimum fields are:

```json
{
  "proposal_id": "PP-EXAMPLE-001",
  "parent_pattern_id": "T1",
  "proposal_kind": "STRUCTURAL_CHILD",
  "prototype_source": "OBSERVED_DEVELOPMENT_WINDOW",
  "perspective_id": "RAW_ANCHOR_DELTA",
  "membership_contract": "FIXED_SIX_MEMBER_FRAME",
  "anchor_role": "TERMINAL_MEMBER",
  "discovery_method_version": "D0",
  "recognition_contract_version": "R0",
  "evidence_partition": "DEVELOPMENT",
  "status": "PROPOSED"
}
```

Production records additionally require immutable observation IDs, support intervals, availability timestamps, dependency digests, proposal rationale, alternative hypotheses, complexity and validation results. A synthetic centroid must be labeled as constructed; it is not an observed occurrence. A medoid can preserve observed provenance but is not necessarily the best generalizing representative.

## 6. Canonical example: discovery beyond Half-Magnitude

Consider manually designated six-member frames, with the final member as anchor and equal weights:

- T = [100, 110, 103, 112, 106, 115]
- B = [100, 112, 101, 112, 106, 115]

Both have H = 22/3. Their signed anchor-coordinate residual is [0, 2, -2, 0, 0, 0] when B is compared with T. Their mean absolute error is 2/3. Under the fixed canonical scoring contract with event and temporal scores equal to one, geometric scale 2, and weights 0.2, 0.6, 0.2, their root score is 0.8. At threshold 0.85, B does not qualify as T.

A recurring family of B-like windows may therefore be a discovery resource rather than disposable noise. The collision alone does not establish a new family: it motivates a proposal. A split-frame descriptor using blocks {0,1} and {2,3,4,5} provides a lower bound of 2/3 on the aligned geometric MAE. This illustrates how a single residual can generate both a candidate pattern and a candidate filtering method.

## 7. Structural qualification and controlled branching

Let a frozen prototype P define an aligned distance d(P,W). For a development group G, a simple descriptive loss is the mean of d(P,W) over its members. A proposed partition into groups G_j with prototypes P_j can be evaluated using

    gain = loss_parent - loss_children - lambda * additional_complexity.

The child loss is support-weighted, not an unweighted average of unequal groups. Positive development gain is only a proposal gate. Require minimum support, a frozen assignment rule, independent structural validation and sensitivity analysis. Overlapping windows and repeated observations of the same market episode must not be counted as independent evidence.

Distinguish three branching operations:

- Structural branching: a reproducible morphological difference warrants a child prototype or membership contract.
- Contextual branching: similar morphology has different qualified event conditions; the shared structural parent can remain intact.
- Method branching: a recognition, filtering or evaluation method works differently under identifiable conditions.

These operations may coexist but should not be conflated. Meaningful structural absence is a candidate branching resource only after missing-evidence diagnosis under EXT-002. Event interference is an association hypothesis unless stronger causal evidence is available.

## 8. Dual differential trees as discovery resources

The pattern tree organizes existing prototypes and method-qualified families. The occurrence tree organizes historical windows and their evidence. Mountain-Echo Calling, Echoing and Grouping can localize dense unexplained regions, compare groups, and refine promising proposals at lower granularity.

Group summaries may include counts, signed H bounds, compatible block means, residual distributions and coverage. Bounds used for certified exclusion must enclose every represented member under the actual downstream contract. Statistical summaries and cluster centers can guide discovery but cannot automatically certify exclusions. Unknown or incompatible members require separate routing.

The discovery process can modify both trees: new qualified patterns extend the pattern organization; newly acquired windows and revised observations update the occurrence organization. Certificates and dependent results must be invalidated when their support or contracts change. Tree topology is an organizational resource, not evidence that the discovered categories are true.

## 9. Recognition, impact and effectiveness are separate

A recurring shape can be structurally valid without predictive utility. Market evaluation must distinguish anchor time, confirmation time, decision time, executable entry time, horizon end and outcome availability. Only information available at the decision time may enter the executable recognition or decision contract.

Report structural precision and recall against an explicitly defined reference set independently of market returns, excursion measures and economic costs. Market comparisons should include matched controls, simple baselines, transaction costs, chronological development/validation/test splits, purging of overlapping outcome horizons and dependence-aware uncertainty. Record all tried patterns and methods to address multiple testing and selection bias. A test partition used to revise a proposal is no longer an untouched test for that revision.

No market effectiveness conclusion follows from the synthetic example in this extension.

## 10. Endogenous discovery and principle learning

A possible longer-term research direction is to move from curve morphology to event structures, economic context, mechanism hypotheses and eventually qualified investment principles. Ray Dalio's publicly described systematic investment research provides a potential comparative research subject for a separate Principle Learning and Growing Market Intelligence (PL-GMI) study.

The proposed comparison concerns how historical cases become explicit rules and how rule-generation procedures might themselves be learned. It does not claim knowledge of Bridgewater's proprietary methods, nor that its internal architecture is equivalent to SI. Public-source verification and domain expertise are required before making substantive historical comparisons.

MCPMA currently concentrates on curve morphology with interfaces to event and contextual evidence. A curve pattern is not an economic mechanism, and a profitable historical association is not a causal principle. The future research opportunity is to industrialize the controlled generation, execution, validation, organization and inheritance of methods, rather than merely automate existing calculations.

## 11. Computational economics and exploration

Discovery introduces costs absent from known-target search: exploration, proposal generation, repeated recognition, validation, storage and organizational maintenance. A proposed objective is to maximize independently qualified discovery value subject to a resource budget and coverage constraints. Discovery value must be defined explicitly, for example stable structural coverage gained per unit cost, not retrospectively selected trading returns.

Allocate a protected exploration budget to underrepresented and unvisited regions. Exploit known families through efficient certified filtering while preserving an independent exploration route. Compare fixed allocation, residual-prioritized allocation and randomized exploration under identical budgets. Record proposal counts, duplicate rates, qualified novelty, false discoveries, runtime, memory and unresolved coverage. An adaptive policy must be compared against simpler baselines rather than assumed superior.

## 12. Reference experiment (Python 3)

The following deterministic synthetic fixture illustrates proposal generation and a frozen structural qualification rule. Development and validation windows are authored translations of two prototypes; they are not independent real market samples. All frames are manually specified, not automatically extracted VIPs. The candidate B is deliberately selected from a development residual. The experiment demonstrates contract mechanics only.

```python
from fractions import Fraction as F

T = (100, 110, 103, 112, 106, 115)
B = (100, 112, 101, 112, 106, 115)

def shift(p, k):
    return tuple(v + k for v in p)

def coords(p):
    return tuple(v - p[-1] for v in p)

def h(p):
    return -F(sum(coords(p)), len(p))

def distance(p, q):
    assert len(p) == len(q) and len(p) > 0
    return F(sum(abs(a-b) for a,b in zip(coords(p), coords(q))), len(p))

def score(p, q):
    # Event and temporal scores fixed at one in this fixture.
    return F(2,5) + F(3,5)*max(F(0), 1-distance(p,q)/2)

threshold = F(85,100)
dev = [T, shift(T,20), B, shift(B,30)]
validation = [shift(T,40), shift(T,50), shift(B,60), shift(B,70)]
assert h(T) == h(B) == F(22,3)
assert distance(T,B) == F(2,3)
assert score(T,B) == F(4,5)
residual_pool = [w for w in dev if score(T,w) < threshold]
assert len(residual_pool) == 2
# Deterministic observed medoid; ties resolved by original order.
proposal = min(residual_pool, key=lambda p: sum(distance(p,w) for w in residual_pool))
assert proposal == B

def assign(w, prototypes):
    i = min(range(len(prototypes)), key=lambda j: (distance(prototypes[j],w),j))
    return i if score(prototypes[i],w) >= threshold else None

def loss(windows, prototypes):
    return sum(min(distance(p,w) for p in prototypes) for w in windows)/len(windows)

parent_loss = loss(dev,[T])
child_loss = loss(dev,[T,proposal])
gain = parent_loss-child_loss-F(1,10)
assert parent_loss == F(1,3) and child_loss == 0
assert gain == F(7,30)
assert [assign(w,[T]) for w in validation] == [0,0,None,None]
assert [assign(w,[T,proposal]) for w in validation] == [0,0,1,1]
assert loss(validation,[T,proposal]) == 0
print('All fixture assertions passed.')
```

Expected results: development loss decreases from 1/3 to zero; complexity-adjusted gain is 7/30. Frozen structural coverage on the authored validation fixture increases from 2/4 to 4/4. This is not a statistical estimate of generalization. A production test must include novel distractors, near matches, missing VIPs, anchor ambiguity, independent time blocks and realistic candidate enumeration.

## 13. Testable hypotheses and falsification

| ID | Hypothesis | Suggested test / failure criterion |
|---|---|---|
| H1 | Residual-guided proposals improve qualified structural coverage | Compare random and residual-guided proposals at equal budget; fail if independent coverage does not improve |
| H2 | Differential branching improves family representation | Compare parent and penalized child models on held-out episodes; fail if gains vanish or complexity dominates |
| H3 | Complementary descriptors improve discovery economics | Compare H-only and block-descriptor pipelines at equal coverage; fail if total cost does not improve |
| H4 | Protected exploration reduces closed-world bias | Seed novel synthetic families and test unseen market windows; fail if novel-family recall does not improve |
| H5 | Conditional method inheritance improves transfer | Freeze methods and test unrelated families; fail if adaptation costs or errors increase |
| H6 | Separate structural and outcome qualification reduces selection bias | Compare preregistered protocols with outcome-selected discovery on fresh chronological data; fail if robustness does not improve |

Report uncertainty and negative results. These hypotheses are proposed, not established by the fixture.

## 14. Bottom-up roadmap and open residuals

- G0: manually supplied patterns and exhaustive reference recognition.
- G1: residual-driven candidate prototypes with human review.
- G2: controlled structural grouping, branching and independent qualification.
- G3: differential organization, budgeted exploration and versioned discovery methods.
- G4: qualified method transfer and growing pattern/method intelligence across domains.

Open research includes discovery under general unalignment, automatic anchor proposal, nonconvex family representations, regime drift, correlated evidence, discovery coverage estimation, causal mechanism testing and governance of automated method promotion. Human approval remains appropriate for deployment decisions; no trading automation is specified here.

## 15. Related project assets and engineering principle

- [MCPMA-018 — From Pattern Search to Growing Pattern and Method Learning](../papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md)
- [EXT-002 — Missing VIP Intelligence](EXT-002-Missing-VIP-Intelligence-and-Upstream-Responsibility-Routing.md)
- [EXT-005 — Alternative VIP Framing](EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md)
- [EXT-007 — Learning Filtering Methods](EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md)
- [EX-015 — Incremental Search and Method Learning](../examples/EX-015-Incremental-Search-and-Method-Learning-Lab.md)
- [EX-016 — Historical Market Replay and Out-of-Sample Lab](../examples/EX-016-Historical-Market-Replay-and-Out-of-Sample-Lab.md)

These are relative references to the planned repository assets. Their existence in the assembled release should be checked during release review.

> Let qualified search results and unexplained residuals generate new research objects, but separate proposal from validation, preserve exploration beyond known families, and allow patterns and discovery methods to grow only through qualified evidence.
