# EXT-007 — Learning Filtering Methods and Computational Responsibility Allocation

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research extension; proposed architecture and synthetic executable fixtures, not an empirical market benchmark.  
**Related:** MCPMA-010, MCPMA-018, MCPMA-019, SPEC-008, SPEC-010, SPEC-013, SPEC-014, EXT-003–006.

![Three-phase integration](../figures/Fig-012-Three-Phase-Integration-and-Computational-Economics.png)

## Abstract

A computational pipeline can improve not only by improving its individual algorithms but also by learning how to distribute computational responsibilities among them. MCPMA-2027 separates symbolic localization, anchor-based geometric filtering, and structural fine matching. This extension proposes a second-order learning architecture in which filter selection, ordering, granularity, reference formation, evidence acquisition, and escalation become explicit method-learning objects. Certified exclusion is separated from heuristic guidance; the latter must not silently reduce exhaustive-search coverage. Historical computations, residuals, differential trees, and versioned Flow Intelligence Units (FIUs) provide resources for generating and qualifying new allocation methods. A small exact-arithmetic experiment demonstrates filter ordering and a complementary geometric bound. The architecture remains a research proposal pending independent performance and coverage validation.

## 1. From algorithm intelligence to allocation intelligence

The original three-phase architecture allocates different responsibilities to different computational spaces:

| Phase | Responsibility | Typical resource |
|---|---|---|
| 1 | High-recall symbolic localization | Event language, index, Merge engine |
| 2 | Low-cost geometric qualification | Anchor, Half-Magnitude, block descriptors |
| 3 | Structural qualification | Correspondence and scoring tree |
| Downstream | Market impact and effectiveness | Point-in-time outcome evidence |

These boundaries are useful engineering defaults, not a proof of optimality. A descriptor may become cheaper when cached at a tree node; an expensive reference may become available through another FIU; a filter may lose selectivity after a change of Perspective. Consequently, a fixed allocation can become suboptimal even when every constituent algorithm remains correct.

We distinguish first-order method intelligence (how to compute a result) from second-order allocation intelligence (which qualified method should compute which part, when, and at what granularity). Neither implies autonomous improvement without evidence.

## 2. Filtering contracts and evidence semantics

A filter consumes a candidate or a region, an immutable evidence revision, and a resolved Control Plane contract. Its output is PASS, REJECT, or UNDETERMINED. PASS means only that the tested condition is satisfied; it does not establish final structural similarity. Invalid input contracts are execution errors, not negative evidence.

Three operational modes are proposed:

- **Certified exclusion:** a verifiable necessary condition of the actual downstream acceptance contract fails. The candidate can be excluded within that contract.
- **Heuristic guidance:** a learned or empirical signal prioritizes work or proposes exclusion. In exhaustive mode, proposed exclusions are forwarded or independently checked; a budget-limited mode must disclose incomplete coverage.
- **Evidence acquisition:** an unresolved result requests a bounded upstream computation or remains on the unresolved frontier.

The certificate must identify the acceptance contract, method version, evidence revision, region membership, correspondence assumptions, numeric enclosure and threshold. A change in any dependency requires requalification. A confidence score is not a mathematical certificate.

## 3. Filter ordering: a restricted mathematical result

Consider two deterministic filters A and B acting on the same population, with fixed per-attempt costs c_A and c_B and marginal forwarding fractions r_A and r_B. Assume both orders produce the same terminal decisions, neither changes the other's evidence, and unresolved items are forwarded. For N candidates:

$$C_{AB}=N(c_A+r_Ac_B),\qquad C_{BA}=N(c_B+r_Bc_A).$$

A should precede B precisely when

$$c_A(1-r_B)\le c_B(1-r_A).$$

For positive exclusion fractions, this is equivalent to ordering by cost per excluded fraction, c/(1-r). A filter that excludes nothing has no direct exclusion advantage, but may still generate reusable evidence. Independence is not required for this two-filter comparison: the final intersection is identical under the assumptions. Independence must not be assumed when predicting conditional retention in longer chains.

Example: A costs 2 and forwards 40%; B costs 8 and forwards 50%. For 10,000 candidates, A→B costs 52,000 units, while B→A costs 90,000. These are assumed costs, not measurements. If both forward 25% jointly, downstream cost is identical in either order. The joint fraction must be measured, not inferred as 0.4×0.5.

For a longer ordered chain, let r_j be the forwarding fraction conditional on reaching stage j. With final matching cost c_F:

$$C=B+N\sum_{j=1}^k c_j\prod_{i<j}r_i+Nc_F\prod_{i=1}^k r_i+M.$$

B includes preparation; M includes storage, maintenance, coordination and evidence recovery. Costs may depend on candidate class and cache state. Greedy ordering by marginal selectivity is not generally optimal for correlated filters or dependency-constrained methods.

## 4. Learning complementary filters from residuals

A filter collision is a useful research resource. Consider the canonical manually designated six-member frame T=[100,110,103,112,106,115], with terminal anchor 115, and C=[100,112,101,112,106,115]. Both have H=22/3. Their signed anchor-coordinate residuals (candidate minus target) are [0,2,-2,0,0,0].

For fixed equal-weight correspondence, define E as the mean absolute coordinate error. For a partition P of member positions, define L_P as the weighted sum of absolute block mean residuals. The triangle inequality gives:

$$|H_T-H_C|\le L_P\le E.$$

Refining a partition cannot decrease L_P. The whole-frame bound is zero; partition [0,1] and [2,3,4,5] gives 2/3, equal to E in this fixture. This demonstrates complementary descriptor construction, not a universal optimal partition.

For the canonical scoring contract, Q=0.2q_event+0.6 max(0,1-E/2)+0.2q_time, with component scores in [0,1] and acceptance Q≥0.85. A valid lower bound L on E yields U=0.4+0.6 max(0,1-L/2). Exclude only when U<0.85. The collision yields U=0.8, so it is safely excluded under this contract. Equality must be retained. The proof does not transfer automatically to variable alignment, independently normalized blocks or changed weights.

The proposal layer can generate alternative partitions from historical cancellation residuals, but must qualify the bound mathematically and test selectivity on independent data. A mathematically valid filter may still be economically useless.

## 5. Multi-granularity computational responsibility

A descriptor can be evaluated at a member, frame, group, or tree-region level. For compatible block-mean enclosures I_T and I_C, the minimum interval separation is max(0, lower_T−upper_C, lower_C−upper_T). The weighted sum of these separations is a lower bound on every pair's error in the region, provided the same partition, weights, coordinate contract and correspondence apply.

This connects the descriptor family in EXT-005 to the dual differential trees and Mountain-Echo Search. A group-level certificate may eliminate a Cartesian region without evaluating its leaves. Unknown or stale bounds must not be treated as zero-width observations. An unresolved member can be routed to a separate frontier or represented by a sound enclosure.

The allocation policy chooses between group summary computation, refinement, leaf computation and upstream evidence acquisition. It must account for summary construction and update costs. In the worst case every leaf pair may still require evaluation.

## 6. Method registry and dependency-aware scheduling

Each registered method should expose a typed interface with:

| Field | Purpose |
|---|---|
| method_id, version | Stable identity and lineage |
| input_contract | Required evidence, units, Perspective |
| prerequisites | Anchor, membership, index or other results |
| output_contract | Descriptor, bound, qualification or guidance |
| proof_scope | Conditions under which exclusion is certified |
| cost_profile | Measured cost distribution and cache state |
| applicability | Qualified pattern families and operating conditions |
| validation_ref | Independent evidence and limitations |
| invalidation_keys | Dependencies requiring recomputation |

The scheduler constructs a dependency DAG. Only methods with satisfied prerequisites are eligible. A symbolic filter may run before anchor formation; an anchor-based filter cannot. A Phase 1 filler policy cannot silently alter Phase 2 membership. Independent filters may be reordered; dependent ones require a topological order. Parallel execution is possible but must account for wasted work, synchronization and resource contention.

Suggested interfaces (conceptual, not an implemented API):

```text
proposeAllocation(task, registry, historicalEvidence) -> PolicyProposal
resolvePolicy(proposal, controlPlane) -> ImmutableExecutionContract
executeFilter(task, method, contract) -> QualificationAndEvidence
validateAllocation(policy, referencePolicy, heldOutTasks) -> ValidationReport
```

The stable engine executes the resolved contract; the proposal layer cannot bypass its hard constraints.

## 7. Residual-driven learning loop

The proposed loop is: observe → localize residual → propose method or allocation delta → execute controlled experiment → verify safety → independently validate → promote or retain as research candidate.

Useful residual categories include false rejection, excessive candidate expansion, descriptor collision, expensive low-selectivity filter, repeated reference construction, unresolved evidence, stale reuse, and expensive tree refinement. Each residual must retain the original candidate identity, evidence revision, decision trace and method version.

Three learning objects are distinct: a new filter, a new ordering of existing filters, and a new allocation of responsibility across FIUs. Change one object at a time where possible, then test interactions. A successful combination need not imply that every component improved independently.

Method generation, execution and validation are separate responsibilities. A proposal can come from a human, an LLM or a deterministic search; promotion depends on evidence, not its origin.

## 8. Conditional policies and controlled proliferation

A single global ordering may be inferior to a small family of policies conditioned on qualified context: pattern length, available anchor, cache state, observation quality, Perspective, or group size. Context must be available at decision time. Future market returns are not valid scheduling features for historical replay.

A proposed objective is expected end-to-end cost plus a complexity penalty, subject to a required coverage contract, resource budgets and latency constraints. Certified exclusion remains a hard constraint rather than a penalty that can be traded away. For heuristic search, explicitly specify permitted recall loss and report it separately.

Use a parent policy as fallback for unsupported contexts. Branch only when development evidence suggests stable incremental benefit and independent validation supports it. Limit the number of branches, retain method lineage, and retire unsupported policies. This is conditional method inheritance, not unconditional transfer of learned thresholds.

## 9. Historical computation reuse

Store candidate-level and group-level descriptors independently from final decisions where possible. Reuse the descriptor when its evidence and reference dependencies remain unchanged; recompute qualification when thresholds or weights change. A change in normalization or correspondence can invalidate the bound itself. A new group member can invalidate an old group certificate even when all existing leaf descriptors remain valid.

Distinguish exact reuse, conditional reuse with proof, guidance-only reuse, and invalid reuse. Historical traces collected only from surviving candidates are selection-biased. Maintain a shadow evaluation sample of excluded and unresolved candidates, or an exhaustive reference universe for small experiments. Record sampling probabilities when estimating population metrics from sampled audits.

## 10. Control Plane and FIU organization

A Mother FIU owns the task, coverage ledger, resource budget and immutable execution contract. Child FIUs own symbolic localization, reference formation, geometric descriptors, correspondence, and residual diagnosis. The allocation policy chooses among qualified child methods. It does not redefine their semantics during execution.

The data plane preserves original observations and derived evidence; the computational plane executes methods; the control plane resolves policies, constraints and versioning. A separate validation workflow compares proposed policies against the reference contract. A budget exhaustion produces a partial result with an explicit frontier, not a completed search.

## 11. Computational economics and benchmark protocol

Compare at least: exhaustive fine matching; fixed three-phase pipeline; fixed complementary filters; reordered filters; dependency-aware conditional policies; and group-level filtering. Use identical candidate universes and final acceptance contracts for certified comparisons. Report index build, descriptor construction, query latency, throughput, peak memory, update costs, cache hits, final calls, unresolved coverage and certificate audit failures.

For a reference accepted set G and excluded set R, false rejection is |G∩R|/|G| when G is nonempty. Report the denominator and unresolved count. If G is empty, the rate is undefined. Candidate recall and market effectiveness are different metrics. A faster morphology search does not demonstrate trading profitability.

Separate synthetic mathematical fixtures, historical performance replay and market effectiveness evaluation. Freeze policies before independent testing; use point-in-time data, chronological splits, purging of overlapping outcome horizons, and dependence-aware uncertainty. Repeated tuning against the test set converts it into development evidence.

## 12. Testable hypotheses

| ID | Hypothesis | Suggested test and falsifier |
|---|---|---|
| H1 | Reordering reduces end-to-end cost | Paired replay against fixed order; falsified by no net savings at equal coverage |
| H2 | Complementary bounds reduce fine calls | Exhaustive reference plus collision fixtures; falsified by unsafe exclusion or no reduction |
| H3 | Conditional policies outperform global order | Held-out pattern families, complexity penalty; falsified by unstable or negative gains |
| H4 | Group-level allocation reduces total work | Dual-tree versus leaf-only replay including updates; falsified by overhead dominating savings |
| H5 | Dependency-aware reuse preserves correctness | Incremental updates versus full rebuild; falsified by any unexplained result divergence |
| H6 | Residual-driven proposals improve method families | Frozen baseline versus qualified proposals on fresh data; falsified by lack of independent improvement |

## 13. Executable synthetic reference experiment

The following Python 3 example uses exact rational arithmetic. It tests the ordering identity, complementary bounds, threshold equality, and contract-dependent exclusion. It is not a production scheduler.

```python
from fractions import Fraction as F

N = 10_000
cA, cB = 2, 8
rA, rB = F(2, 5), F(1, 2)
assert N * (cA + rA*cB) == 52_000
assert N * (cB + rB*cA) == 90_000
assert cA*(1-rB) <= cB*(1-rA)

T = [100, 110, 103, 112, 106, 115]
C = [100, 112, 101, 112, 106, 115]

def anchor_delta(y):
    return [v-y[-1] for v in y]

def half_magnitude(y):
    return -F(sum(anchor_delta(y)), len(y))

def lower_bound(residual, blocks):
    ids = [i for block in blocks for i in block]
    assert sorted(ids) == list(range(len(residual)))
    assert all(block for block in blocks)
    return F(sum(abs(sum(residual[i] for i in b))
                 for b in blocks), len(residual))

def upper_score(bound, wG=F(3, 5)):
    return 1-wG+wG*max(F(0), 1-bound/2)

r = [b-a for a,b in zip(anchor_delta(T), anchor_delta(C))]
assert half_magnitude(T) == half_magnitude(C) == F(22, 3)
whole = lower_bound(r, [list(range(6))])
split = lower_bound(r, [[0,1], [2,3,4,5]])
fine = lower_bound(r, [[i] for i in range(6)])
assert whole == 0 and split == fine == F(2,3)
assert whole <= split <= fine
threshold = F(85,100)
assert upper_score(split) == F(4,5) < threshold
assert upper_score(F(1,2)) == threshold  # retain equality
assert upper_score(split, F(2,5)) == F(13,15) > threshold

# Correlated forwarding sets: do not multiply marginal rates.
a = {0,1,2,3}
b = {0,1,2,4,5}
assert len(a & b) == 3
assert F(len(a & b),10) != F(len(a),10)*F(len(b),10)
print('All fixture assertions passed.')
```

## 14. Bottom-up implementation roadmap

G0: instrument fixed pipeline and establish exhaustive reference fixtures. G1: register versioned certified filters and compare legal orderings. G2: add dependency-aware cost profiles, shadow evaluation and reuse. G3: qualify small conditional policy families and group-level allocation. G4: generate complementary descriptors and allocation proposals from residuals, with independent validation and controlled promotion.

Each generation must preserve rollback, evidence lineage and coverage accounting. No generation is claimed implemented by this extension beyond the illustrative fixture.

## 15. Research boundaries and relay

Open questions include learning sound bounds for unaligned correspondence, cost estimation under cache contention, adaptive tree summaries, policy drift, multi-objective scheduling, and transfer between structural domains. Related established baselines include query optimization, predicate ordering, cascade classifiers, branch-and-bound and adaptive scheduling. The proposed integration should be compared against these rather than presented as established novelty.

Relay candidates: RP-003 (alternative framing), RP-005 (dual trees and Mountain-Echo scaling), and RP-006 (empirical validation). See [EXT-005](EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md), [EXT-006](EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md), and [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md).

**Guiding principle:** Learn not only how to compute, but also which qualified computation should be performed, at which stage and granularity, by which intelligence unit, and at what cost. Preserve evidence and coverage while allowing computational responsibilities to evolve.
