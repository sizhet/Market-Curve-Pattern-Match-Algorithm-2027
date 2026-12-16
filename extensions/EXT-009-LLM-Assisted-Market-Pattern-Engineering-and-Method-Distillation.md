# EXT-009 — LLM-Assisted Market Pattern Engineering and Method Distillation

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Research extension and proposed engineering architecture; synthetic reference experiment only.

## 1. Research objective

MCPMA-2027 decomposes market curve matching into symbolic localization, anchor-based geometric filtering, and structural fine matching. EXT-008 extends this pipeline toward endogenous pattern discovery. This extension asks whether large language models (LLMs) can assist the generation of the methods themselves, and whether useful methods can be extracted into independently executable Flow Intelligence Units (FIUs).

The central hypothesis is that an LLM may exhibit useful implicit problem-solving regularities without exposing a reliable, explicit algorithm for those regularities. Active method distillation attempts to reconstruct useful executable methods from observable behavior, controlled tasks, and counterexamples. It does not assume access to hidden model computations, nor does it establish that a reconstructed method is the mechanism actually used inside the model.

The intended result is a growing engineering system rather than an LLM that autonomously trades. Pattern recognition, economic interpretation, and market effectiveness remain separate qualification responsibilities.

![From pattern search to growing method intelligence](../figures/Fig-021-From-Pattern-Search-to-Growing-Method-Intelligence.png)

## 2. Three levels of LLM assistance

| Level | Responsibility | Output |
|---|---|---|
| L1: Engineering assistance | Explain requirements, suggest algorithms, draft tests and code | Candidate engineering artifact |
| L2: Active method distillation | Compare observable solutions across controlled problem families | Explicit method proposal and applicability contract |
| L3: Growing method production | Organize, test, inherit, branch and distribute qualified methods | Versioned FIU family and method lineage |

L1 can be useful without L2. L2 requires reproducible behavioral evidence, not merely a plausible explanation. L3 additionally requires persistent governance, independent validation, resource accounting and lifecycle management. These are proposed maturity levels, not demonstrated capabilities of the present repository.

A method is more than source code: it includes the problem contract, assumptions, reference systems, required evidence, algorithm, failure behavior, validation procedure and conditions under which it can be reused.

## 3. Two-level method intelligence

First-order methods perform VIP extraction, Event Language encoding, localization, framing, filtering, correspondence and scoring. Second-order methods propose, select, combine, validate and allocate these first-order methods.

For example, an LLM might propose a split-frame descriptor after observing repeated Half-Magnitude collisions. A second-order proposal might instead specify how to identify collision families, generate partitions, compare their costs, and promote only independently qualified partitions.

The second-order proposal is not automatically superior. Its own computational expense, reliability and generalization must be measured. A stable deterministic baseline should remain available throughout experimentation.

## 4. Bidirectional LLM–SI architecture

```mermaid
flowchart TD
    A[Immutable market observations] --> B[SI search and scoring FIUs]
    B --> C[Typed residual and evidence package]
    C --> D[LLM method proposal]
    D --> E[Contract and dependency checks]
    E --> F[Sandboxed execution]
    F --> G[Independent validation]
    G -->|Qualified| H[Versioned method registry]
    G -->|Failed or unresolved| C
    H --> B
```

SI-to-LLM transfer supplies structured evidence: Event CCC, anchor and frame contracts, candidate identities, correspondence maps, scoring-tree residuals, coverage ledgers and cost measurements. LLM-to-SI transfer supplies candidate schemas, descriptors, search policies, test cases and method compositions. Neither direction confers automatic qualification.

The data plane preserves observations and provenance. The computation plane executes approved methods. The control plane governs settings, budgets, dependencies, permissions and promotion. An LLM proposal must not silently modify the active control plane or overwrite original evidence.

## 5. Active method distillation protocol

1. Define a narrow task family and a deterministic baseline.
2. Construct controlled examples varying one factor at a time: translation, scaling, missing VIP, anchor ambiguity, local collision or event context.
3. Request observable outputs, executable proposals, assumptions and concise testable explanations. Do not require hidden reasoning traces.
4. Compare outputs across repeated trials and, where appropriate, multiple models or independently designed methods.
5. Abstract common useful operations into a typed candidate method.
6. Generate adversarial and boundary cases independently of the proposal generator.
7. Execute the method in a restricted environment and record correctness, coverage, costs and unresolved cases.
8. Freeze the method before independent evaluation; promote only within its validated scope.

Behavioral imitation is not proof of internal mechanism. An explicit method can be useful even if it differs from the model's internal computation. Conversely, a persuasive model explanation is not evidence of algorithmic correctness.

## 6. Method proposal contract

The following illustrative record is a proposal envelope, not a registered or active method:

```json
{
  "proposal_id": "EXT009-PROP-001",
  "parent_method": "whole-frame-H",
  "operation": "geometric-distance-lower-bound",
  "perspective": "raw-anchor-delta",
  "applicability": "fixed aligned equal-weight six-member frames",
  "partition": [[0, 1], [2, 3, 4, 5]],
  "required_evidence": ["qualified-anchor", "fixed-correspondence", "complete-frame"],
  "failure_behavior": "UNRESOLVED",
  "qualification": "PROPOSED",
  "provenance": "illustrative authored proposal; not an observed LLM experiment"
}
```

Production records additionally require actual model and prompt versions, input evidence hashes, output hashes, source and license information, execution environment, method version, validator identity, test-set identity and resource usage. A model's self-reported confidence is not a calibrated probability of correctness.

## 7. Bottom-up example: distilling a complementary filter

Use the canonical manually designated frames T = [100,110,103,112,106,115] and B = [100,112,101,112,106,115]. The terminal member is the anchor and is included in both frames. The correspondence is fixed and all weights are equal.

Both frames have signed Half-Magnitude H = 22/3. Their anchor-relative residuals (candidate minus target) are [0,2,-2,0,0,0]. Thus the whole-frame descriptor collides although the mean absolute error E is 2/3.

For a partition P of the aligned members, define L(P) as the sum of the absolute residual sums in each block, divided by n. The triangle inequality gives:

`abs(H_T - H_B) <= L(P) <= E`.

A candidate partition [[0,1],[2,3,4,5]] yields L = 2/3. The alternative partition [[0,1,2],[3,4,5]] yields zero. The residual suggests a useful proposal but does not guarantee that the chosen partition generalizes.

Under the fixed scoring contract Q = 0.2 q_event + 0.6 max(0,1-E/2) + 0.2 q_time, with all component scores bounded by one, a certified lower bound L implies Q <= 0.4 + 0.6 max(0,1-L/2). For L = 2/3 the upper bound is 0.8, below the final threshold 0.85. This permits safe exclusion under that contract, provided no other mandatory pipeline rule requires forwarding the pair. It does not justify exclusion under a different normalization, correspondence or scoring contract. In particular, the original two-gate H filter need not reject this collision; the proposed complementary filter has its own qualification.

The mathematical result is independent of whether an LLM, a human or a deterministic search proposed the partition. The experiment below tests this result, not LLM capability.

## 8. From proposal to FIU

A distilled filter can expose a stable interface:

```text
proposeMethod(residualPackage, proposalControl) -> MethodProposal
validateContract(proposal, downstreamContract) -> ContractDecision
executeFilter(qualifiedMethod, framePair) -> FilterEvidence
validateMethod(method, frozenEvaluationSet) -> ValidationReport
promoteMethod(report, authorizedPolicy) -> RegistryRevision
```

FilterEvidence includes a distance bound, its proof conditions, a decision, dependencies and computational usage. Decisions are PASS (forward), REJECT (certified under the active contract), or UNDETERMINED (forward or request evidence). Invalid contracts are execution errors, not negative matches.

A qualified child FIU may be reused by multiple mother FIUs. Reuse requires compatible evidence, settings and downstream obligations. Changed frame membership, anchor, scoring weights or normalization invalidates dependent certificates unless a new proof establishes compatibility. Historical proposals and failed methods remain available as research evidence but are not active executable defaults.

## 9. Counterexample-driven learning and controlled proliferation

DGML-IFL-style residual localization can help distinguish failure of a descriptor from failure of extraction, alignment, reference formation or data availability. Missing observations must not be fabricated to complete a model-generated explanation. A missing VIP may require local re-extraction, a different Perspective or an unresolved result.

A method family may branch when a stable condition explains different performance. Candidate branches should have explicit predicates, support counts, complexity penalties, fallback behavior and independent tests. Method disagreement can guide exploration, but majority voting among correlated LLMs is not independent evidence.

Preserve a protected exploration budget for alternatives outside the currently successful method family. Otherwise the proposal system can amplify its own blind spots. Retire redundant or consistently inferior branches while retaining their provenance and counterexamples.

## 10. Method production economics

Let P denote proposal cost, V independent validation cost, M maintenance cost, N eligible future calls, and c0 and c1 baseline and new per-call costs. A simplified amortization condition is:

`N * (c0 - c1) > P + V + M`.

For illustrative cost units P=1200, V=1800, M=1000, c0=50 and c1=30, strict break-even requires at least 201 calls. This assumes equivalent qualified results and fixed costs. Include LLM inference, human review, failed proposals, data preparation, cache invalidation, security review and opportunity cost in real measurements.

The industrialization hypothesis is that reusable qualified FIUs can amortize the cost of method generation over many tasks. It is not a claim that LLM-generated methods are generally cheaper or more accurate than conventional engineering.

## 11. Market research and principle learning

The project distinguishes five research levels: curve morphology, event relationships, economic context, mechanism hypotheses, and principles or method learning. MCPMA-2027 primarily addresses morphology, with interfaces for event and contextual evidence.

A future Principle Learning and Growing Market Intelligence (PL-GMI) study may examine publicly documented systematic investment research associated with Ray Dalio and Bridgewater, focusing on how historical comparisons become explicit principles and how those principles are tested and revised. This is a proposed research direction, not an assertion about proprietary internal systems. A dedicated study should verify primary public sources before making historical or architectural claims.

LLMs can propose economic explanations and candidate principles, but narrative coherence is not causal identification. Market outcomes require point-in-time evidence, chronological separation, realistic costs, multiple-testing controls and appropriate uncertainty estimates. The model's knowledge of later market history is itself a potential leakage channel; historical prompts and model outputs must be audited accordingly. No trading recommendation or profitability claim follows from the synthetic examples.

## 12. Validation design and research hypotheses

| ID | Hypothesis | Baseline and falsification criterion |
|---|---|---|
| H1 | LLM-assisted proposals improve useful method discovery per unit cost | Compare with human-only and deterministic enumeration under equal budgets; reject if no reproducible gain |
| H2 | Typed SI residuals improve proposal correctness | Compare raw narrative prompts with matched structured evidence; reject if held-out contract compliance does not improve |
| H3 | Distilled FIUs reproduce qualified behavior at lower amortized cost | Compare direct LLM calls with frozen FIUs on independent tasks; reject if quality falls beyond a predeclared tolerance or total cost increases |
| H4 | Counterexample-guided proposals generalize better | Compare random and residual-guided proposals; reject if gains vanish on untouched families |
| H5 | Conditional inheritance improves cross-family adaptation | Compare reuse against fresh method construction; reject if transfer failures offset saved effort |
| H6 | Independent validation reduces unsafe promotion | Compare proposal-only and gated promotion in shadow mode; reject if false promotions are not reduced at acceptable cost |

Use synthetic mathematical fixtures first, then independent structural datasets, then chronological market replay. Record model versions, prompts, seeds where supported, repeated-trial variability and all attempted proposals. Pre-register primary metrics: valid-proposal rate, qualified-method yield, structural recall, false exclusion, total cost and maintenance burden. Evaluate market effectiveness separately. Avoid tuning against the final test set; a revised method needs a fresh evaluation.

## 13. Executable reference experiment

The following standard-library Python fixture simulates a proposed partition and independently checks its mathematical contract. It makes no LLM or market-data calls.

```python
from fractions import Fraction as F
from itertools import product

T = [100, 110, 103, 112, 106, 115]
B = [100, 112, 101, 112, 106, 115]
P = [[0, 1], [2, 3, 4, 5]]

def delta(y):
    return [F(v-y[-1]) for v in y]

def bound(residual, partition):
    n = len(residual)
    assert n and all(partition)
    assert sorted(i for block in partition for i in block) == list(range(n))
    return sum(abs(sum(residual[i] for i in block))
               for block in partition) / F(n)

def upper_score(lower, w=F(3,5)):
    return 1-w+w*max(F(0),1-lower/2)

r = [b-a for a,b in zip(delta(T),delta(B))]
assert -sum(delta(T))/6 == -sum(delta(B))/6 == F(22,3)
assert bound(r,[list(range(6))]) == 0
assert bound(r,P) == F(2,3)
assert bound(r,[[0,1,2],[3,4,5]]) == 0
assert upper_score(bound(r,P)) == F(4,5)
assert upper_score(bound(r,P)) < F(85,100)
assert upper_score(bound(r,P),F(2,5)) > F(85,100)
assert upper_score(F(1,2)) == F(85,100)  # equality is retained
# Exhaustive small residual grid: bound correctness, not generalization.
for values in product(range(-2,3), repeat=6):
    mae = sum(map(abs,values))/F(6)
    assert abs(sum(values))/F(6) <= bound(values,P) <= mae
assert 200*(50-30) == 4000
assert 201*(50-30) > 4000
print('All fixture assertions passed.')
```

## 14. MVP and relay roadmap

- MVP-0: human-authored proposals and deterministic tests; establish baseline contracts.
- MVP-1: LLM proposal generation from typed residual packages; no automatic promotion.
- MVP-2: sandboxed execution and independent counterexample generation; compare against deterministic search.
- MVP-3: frozen FIU distillation, versioned registries and dependency-aware reuse.
- MVP-4: conditional method families, controlled proliferation and cost-aware scheduling.
- MVP-5: cross-domain transfer and collective method learning, subject to evidence and governance.

Use read-only market datasets, least-privilege execution, resource limits and explicit human authorization for deployment. Treat generated code and retrieved text as untrusted inputs. Keep secrets and proprietary data out of prompts unless authorized. No live trading execution is part of this roadmap's initial MVP.

Related repository assets: [EXT-005](EXT-005-Alternative-VIP-Framing-and-Normalization-Methods.md), [EXT-007](EXT-007-Learning-Filtering-Methods-and-Computational-Responsibility-Allocation.md), [EXT-008](EXT-008-From-Known-Pattern-Search-to-Endogenous-Pattern-Discovery.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), and [MCPMA-018](../papers/MCPMA-018-From-Pattern-Search-to-Growing-Pattern-and-Method-Learning.md). The proposed architecture conceptually connects MET, DGML-IFL, IBMT, FIU, EFI and GSTFI; these connections are research lineage, not empirical validation.

## 15. Research synthesis and open boundaries

The proposed transition is from LLM-assisted engineering to active method distillation, qualified FIU production and eventually growing method organization. Its most important distinction is between producing a plausible method and producing a qualified computational asset.

Open questions include how much useful behavior is distillable, how to select informative tasks, how to measure independent validation when models share training sources, how to control method proliferation, and how to preserve semantic compatibility as interfaces evolve. Real LLM experiments, comparative benchmarks, market validation and automatic method production remain future work.

> Let LLMs propose methods, let structural evidence localize their residuals, let independent computation qualify their claims, and let only qualified methods enter the growing intelligence organization.
