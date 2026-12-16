# EX-012 — Event Interference and Pattern Branching Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0 | **Status:** Synthetic teaching experiment; not empirical market evidence  
**Prerequisites:** EX-009, EX-010, EX-011; SPEC-011, SPEC-012, SPEC-014

## 1. Objective

Turn a qualified morphological pattern into a candidate family of context-conditioned methods without confusing recognition, association, prediction, and causation. The experiment implements a small counterexample-driven branching loop: observe a pooled residual, localize it by event context, propose a branch, freeze the proposal, and evaluate it on a separate synthetic partition.

![Conditional branching architecture](../figures/Fig-015-Per-Event-Interference-and-Conditional-Branching.png)

The figure is a planned repository asset. This lab does not require it to execute.

## 2. Four interference perspectives

| Perspective | Question | Responsible computation |
|---|---|---|
| Morphological | Does an event coincide with altered curve geometry? | VIP and structural matching |
| Contextual | Does the same morphology occur under different conditions? | Event CCC and context qualification |
| Outcome | Do conditional outcome distributions differ? | Market evaluation |
| Method | Does a method lose qualification in a particular context? | CDE and method learning |

These are diagnostic categories, not causal conclusions. A market event is not automatically the cause of a price movement. The lab holds morphology fixed and investigates contextual and outcome differences; it does not simulate intervention or establish causality.

## 3. Resolved control plane

Use one target pattern T1, a frozen recognition threshold of 0.85, a long directional outcome, four trading bars after entry, and a round-trip cost of 0.20 percentage points (pp). All supplied occurrence scores are 0.90 and all mandatory structural gates pass. Outcomes are complete and expressed as percentage returns, not decimal fractions. Controls use the same horizon and cost convention.

Define context E as a specified scheduled announcement within the outcome horizon whose schedule was available at decision time. N means a verified absence of such announcements within that horizon under a specified complete calendar. U means unknown or insufficient calendar evidence. N does not mean absence of all market events. A later surprise cannot retrospectively become a decision-time feature.

The event calendar, universe, matching method, horizon, price convention and branch policy must be versioned. In this synthetic fixture each row represents a separate nonoverlapping episode; no real security or calendar is implied.

## 4. Canonical development data

| Occurrence | Context | Morphology score | Gross return (%) | Matched control (%) |
|---|---|---:|---:|---:|
| O1 | N | 0.90 | 2.0 | 0.25 |
| O2 | N | 0.90 | 1.0 | 0.25 |
| O3 | N | 0.90 | -0.5 | 0.25 |
| O4 | N | 0.90 | 1.5 | 0.25 |
| O5 | E | 0.90 | -2.0 | -0.50 |
| O6 | E | 0.90 | 0.5 | -0.50 |
| O7 | E | 0.90 | -1.0 | -0.50 |
| O8 | E | 0.90 | -1.5 | -0.50 |

This extends the conditional means in EX-011. Controls are illustrative paired observations, not a validated matching design. All eight occurrences are recognized; none is removed because of its realized outcome.

## 5. Conditional outcome CCC

For context g, let n_g be the number of mature observations, R_i the gross directional return, B_i the matched control return and k the cost in pp.

- Mean gross: mu_g = sum(R_i)/n_g.
- Mean net: nu_g = mu_g - k.
- Conditional lift: ell_g = sum(R_i - B_i)/n_g.
- Hit rate: count(R_i > 0)/n_g; zero is not a hit.
- Contrast: delta = mu_E - mu_N.

| Group | Count | Gross mean (%) | Net mean (%) | Hit rate | Control mean (%) | Lift (pp) |
|---|---:|---:|---:|---:|---:|---:|
| N | 4 | 1.00 | 0.80 | 75% | 0.25 | 0.75 |
| E | 4 | -1.00 | -1.20 | 25% | -0.50 | -0.50 |
| Pooled | 8 | 0.00 | -0.20 | 50% | -0.125 | 0.125 |

The gross contrast E minus N is -2 pp; the lift contrast is -1.25 pp. Equal costs cancel in paired lift but not in absolute net return. The pooled mean hides the conditional difference. The parent pattern remains morphologically qualified.

## 6. Residual localization and branch proposal

Use squared prediction error as an illustrative development objective. The parent predicts the pooled gross mean, zero. The proposed children predict their development context means, +1 and -1 percent. Define L as mean squared error in squared percentage points, and K as the number of additional fitted mean parameters (one here).

    gain = L_parent - L_branch - lambda * K

The development parent MSE is 1.875; child MSE is 0.875. With lambda = 0.25 squared pp, gain = 0.75 squared pp. Both children have four observations, satisfying the illustrative minimum of four. This licenses a proposal, not deployment. The penalty and sample minimum are teaching settings, not statistically justified market thresholds.

```text
T1: shared morphological recognition
  |-- N: conditional outcome model +1%
  |-- E: conditional outcome model -1%
  `-- U: unresolved context; parent descriptive fallback only
```

The children inherit the parent's recognition method and evidence references. They specialize the outcome model, not the VIP extraction or shape score. A future morphology branch would require separate structural evidence and validation. A negative predicted long return is not automatically a validated short strategy.

## 7. Decision-time context qualification

Store event ID, calendar revision, scheduled time, availability time, scope, source reference and coverage interval. Preserve the distinction between scheduled and realized event properties. A scheduled event known before decision can qualify E even if its outcome is unknown. A schedule first observed after decision cannot qualify E for that decision. If the calendar is incomplete, use U rather than N.

Unknown context, pending outcomes and censored outcomes remain explicit ledger states. Do not silently discard them or assign zero return. Report both mature sample counts and total eligible counts. Retrospective event annotations may guide research proposals but must not leak into historical decisions.

## 8. Frozen independent synthetic test

The following disjoint teaching partition is supplied to demonstrate the protocol. It is not a real independent market sample. Freeze the two predictions and the parent prediction before evaluating it.

| Occurrence | Context | Gross return (%) | Control (%) |
|---|---|---:|---:|
| V1 | N | 1.5 | 0.25 |
| V2 | N | 0.5 | 0.25 |
| V3 | N | 1.0 | 0.25 |
| V4 | N | 0.0 | 0.25 |
| V5 | E | -1.5 | -0.50 |
| V6 | E | -0.5 | -0.50 |
| V7 | E | -1.0 | -0.50 |
| V8 | E | 0.0 | -0.50 |

Parent MSE = 0.875; frozen branch MSE = 0.375; improvement = 0.5 squared pp. Test means are +0.75 and -0.75 percent, with net means +0.55 and -0.95 percent. Test lifts are +0.50 and -0.25 pp. The illustrative gate requires at least four mature records per child, positive MSE improvement, and preserved contrast direction. The fixture passes that gate. This is a protocol demonstration only, not empirical qualification.

A second stress fixture reverses the context labels while keeping returns fixed. Parent MSE stays 0.875, but frozen branch MSE becomes 3.375. The proposal fails. This demonstrates why development success cannot guarantee transfer.

## 9. Branch lifecycle and evidence ledger

PROPOSED -> DEVELOPMENT_QUALIFIED -> INDEPENDENTLY_VALIDATED -> ACTIVE -> RETIRED or REVISED.

The synthetic lab may report FIXTURE_GATE_PASS but must not promote a real method to INDEPENDENTLY_VALIDATED or ACTIVE. Actual promotion requires a frozen chronological protocol, sufficient effective sample size, independent evidence, uncertainty estimates, multiplicity control and an authorized promotion decision.

Each branch record stores parent ID, predicate, inherited method revision, specialized method revision, evidence partition IDs, calendar revision, coverage, objective, penalty, validation results and residual references. Keep failed proposals and negative evidence. Do not overwrite the parent or historical observations.

## 10. Recursive FIU and multi-perspective organization

```text
Mother FIU: Conditional Pattern Research
  Preparation: immutable observations and event CCC
  Recognition FIU: shared qualified occurrences
  Context FIU: N / E / U qualification
  Outcome FIU: mature return and benchmark CCC
  Proposal FIU: residual localization and candidate branches
  Validation FIU: frozen independent comparison
  Governance FIU: versioning and promotion gate
```

Pattern-centric and event-centric views reference the same occurrence ledger. A new event-calendar revision invalidates dependent context labels and conditional summaries, but not necessarily raw morphology scores. A new cost changes net metrics, not gross observations. A changed recognition threshold changes the eligible population and requires re-evaluation of conditional results. Reuse is conditional on compatible dependencies.

## 11. Executable Python reference implementation

Python 3 standard library only. Exact rational arithmetic is used for the fixtures. This is an evaluation and branching lab, not a trading engine.

```python
from fractions import Fraction as F
from collections import defaultdict

cost = F('0.2')

def rows(n, e):
    return [(g, F(str(x)), F('0.25') if g == 'N' else F('-0.5'))
            for g, values in [('N', n), ('E', e)] for x in values]

dev = rows([2, 1, -.5, 1.5], [-2, .5, -1, -1.5])
test = rows([1.5, .5, 1, 0], [-1.5, -.5, -1, 0])

def mean(xs):
    if not xs:
        return None
    return sum(xs, F(0)) / len(xs)

def metrics(rs):
    if not rs:
        return None
    gross = mean([r for _, r, _ in rs])
    return dict(n=len(rs), gross=gross, net=gross-cost,
                hit=F(sum(r > 0 for _, r, _ in rs), len(rs)),
                lift=mean([r-b for _, r, b in rs]))

def group(rs):
    out = defaultdict(list)
    for row in rs:
        out[row[0]].append(row)
    return out

def context(decision, start, end, events, complete):
    # events: (scheduled_bar, available_bar), already scope-filtered
    if any(start <= t <= end and a <= decision for t, a in events):
        return 'E'
    return 'N' if complete else 'U'

def mse(rs, predict):
    return mean([(r-predict(g))**2 for g, r, _ in rs])

parent = metrics(dev)['gross']
children = {g: metrics(rs)['gross'] for g, rs in group(dev).items()}
base = lambda g: parent
branch = lambda g: children.get(g, parent)
penalty = F('0.25')
gain = mse(dev, base)-mse(dev, branch)-penalty

def fixture_gate(rs):
    gs = group(rs)
    if any(len(gs[g]) < 4 for g in ('N', 'E')):
        return False
    return (mse(rs, base) > mse(rs, branch)
            and metrics(gs['N'])['gross'] > metrics(gs['E'])['gross'])

assert metrics(dev)['gross'] == 0
assert metrics(dev)['net'] == -F(1,5)
assert metrics(dev)['lift'] == F(1,8)
assert metrics(group(dev)['N'])['hit'] == F(3,4)
assert metrics(group(dev)['E'])['lift'] == -F(1,2)
assert children == {'N': F(1), 'E': F(-1)}
assert mse(dev, base) == F(15,8)
assert mse(dev, branch) == F(7,8)
assert gain == F(3,4)
assert mse(test, base) == F(7,8)
assert mse(test, branch) == F(3,8)
assert fixture_gate(test)
reverse = [('E' if g == 'N' else 'N', r, b) for g,r,b in test]
assert mse(reverse, branch) == F(27,8)
assert not fixture_gate(reverse)
assert not fixture_gate(test[:4])
assert context(6,7,11,[(9,5)],False) == 'E'
assert context(6,7,11,[(9,8)],False) == 'U'
assert context(6,7,11,[],True) == 'N'
assert context(6,7,11,[],False) == 'U'
assert branch('U') == parent  # descriptive fallback, not execution approval
assert metrics([]) is None
for g, rs in group(dev).items():
    print(g, metrics(rs))
print('Development gain:', gain)
print('Test MSE:', mse(test, base), '->', mse(test, branch))
print('Reversal stress MSE:', mse(reverse, branch))
print('All fixture assertions passed.')
```

The calendar completeness flag must refer to the decision-time snapshot, not a retrospectively completed calendar. The compact function assumes scope and horizon are already validated. Production code must reject invalid contracts and retain provenance.

## 12. Empirical validation roadmap

Use chronological development, validation and locked test periods. Purge overlapping outcome windows across boundaries and apply an appropriate embargo. Use point-in-time calendars, historical universe membership, consistent corporate-action handling and matched nonpattern controls. Estimate conditional lift with dependence-aware uncertainty, e.g. time-block resampling, and account for multiple event types, horizons and branch proposals. Report unknown context, censored outcomes, coverage, costs, turnover and regime sensitivity. A causal claim requires a separate identification design and assumptions; matching alone does not establish causation.

Bound branching by depth, minimum support, complexity penalties and a proposal budget. Multiple binary predicates can produce up to 2^k combinations; do not materialize unsupported branches. Compare parent-only, fixed-context, and learned-branch baselines under identical evidence and cost contracts. A failed branch is a residual resource, not a reason to tune the locked test.

## 13. Exercises and expected results

| Exercise | Expected result |
|---|---|
| E01 Pool contexts | Gross mean 0%, net -0.20% |
| E02 Compute conditional contrast | E minus N = -2 pp |
| E03 Compare matched controls | Lift contrast -1.25 pp |
| E04 Raise cost to 1 pp | N development net becomes 0%; gross predictions unchanged |
| E05 Set penalty to 1 | Development gain becomes zero; strict positive-gain gate fails |
| E06 Delay event availability beyond decision | E cannot qualify; U if coverage insufficient |
| E07 Remove a test child | Minimum support gate fails |
| E08 Reverse test context labels | Branch MSE 3.375; gate fails |
| E09 Add unknown context | Preserve U and coverage; do not assign N or authorize trading |
| E10 Change morphology threshold to 0.95 | All fixture occurrences fail recognition; conditional estimates become undefined, not zero |

## 14. Research boundaries and relay

The lab proves arithmetic identities and checks deterministic fixture behavior. It does not demonstrate market predictability, statistical significance, causal interference, or a profitable strategy. The chosen event predicate, penalty, sample minimum and validation gate are illustrative design decisions. The next research step is to learn candidate predicates and branch methods under controlled independent validation, while preserving negative evidence and inherited structural resources.

Related assets: [MCPMA-014](../papers/MCPMA-014-Per-Event-Interference-and-Conditional-Pattern-Branching.md), [SPEC-012](../specs/SPEC-012-Multi-Pattern-Multi-Curve-and-Event-Interference.md), [EX-011](EX-011-Pattern-Impact-and-Effectiveness-Lab.md), [EX-013](EX-013-Dual-Differential-Tree-Construction-Lab.md).

**Engineering principle:** Discover interference through residuals, propose conditional branches through explicit evidence, and promote branches only through independent qualification. Preserve shared structural intelligence while allowing context-dependent methods to evolve.
