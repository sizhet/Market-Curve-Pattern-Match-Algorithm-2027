# EX-016 — Historical Market Replay and Out-of-Sample Lab

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Status:** Synthetic executable teaching fixture; empirical validation pending.

## 1. Purpose

Close the engineering loop from three-phase structural search to temporally qualified market evaluation. A replay must reconstruct what was knowable at each historical decision, rather than apply today's knowledge to yesterday's market. The lab separates recognition, prediction, execution and validation responsibilities. It does not establish profitability.

Related: [SPEC-011](../specs/SPEC-011-Market-Impact-and-Effectiveness-Evaluation.md), [SPEC-014](../specs/SPEC-014-Control-Plane-Settings-and-Method-Versioning.md), [EX-011](EX-011-Pattern-Impact-and-Effectiveness-Lab.md), [EX-012](EX-012-Event-Interference-and-Pattern-Branching-Lab.md), [EX-015](EX-015-Incremental-Search-and-Method-Learning-Lab.md).

## 2. Computational responsibility

| FIU | Input | Output |
|---|---|---|
| Replay | Versioned observations and availability times | As-of snapshot |
| Recognition | Snapshot and frozen search contract | Occurrence, score, correspondence, residual |
| Decision | Qualified occurrence and context | Direction or abstention |
| Execution | Decision and eligible future quote | Simulated entry |
| Outcome | Mature observation window | Outcome CCC |
| Validation | Frozen method and held-out outcomes | Evaluation evidence |
| Learning | Authorized development residuals | Proposed method revision |

The replay scheduler must not expose future observations to recognition or decision FIUs. Outcome measurement is a separate delayed computation. Learning may propose new methods but cannot retroactively replace a frozen decision.

## 3. Point-in-time contract

For every occurrence require anchor <= confirmation <= decision <= entry <= horizon end. Every feature must have `available_at <= decision`; every training label must have `outcome_available_at <= fit_cutoff`. Event time alone is insufficient. Preserve original publication timestamps, corrections, instrument identifiers, corporate-action versions, calendar and universe membership. Use the latest revision actually available at the requested cutoff, not the latest revision today.

For the toy replay, the anchor is one bar before decision, confirmation equals decision, entry is one bar after decision, and the outcome ends two bars after entry. Returns are synthetic percentages, not downloaded quotes. The structural search outputs are supplied fixtures, not recomputed from raw prices. An entry price of 100 and endpoint of 100 + return can reproduce each gross return; intermediate prices are deliberately unspecified, so MFE and MAE cannot be computed.

## 4. Chronological partitions and purging

Use half-open decision-time partitions: development [0,40), validation [40,70), locked test [70,100). Require the complete outcome to become available strictly before the partition end. Exclude crossing labels from that partition's fitting and evaluation, record them in the coverage ledger, and never silently move them to another partition. An illustrative two-bar embargo after each boundary excludes decisions at 40–41 and 70–71. This is a teaching choice, not a calibrated market setting.

| ID | Decision | Context | Gross long return (%) | Score |
|---|---:|---|---:|---:|
| D1 | 5 | N | 2 | .90 |
| D2 | 12 | N | 1 | .90 |
| D3 | 20 | E | -2 | .90 |
| D4 | 28 | E | -1 | .90 |
| DX | 38 | N | 3 | .90 |
| V1 | 45 | N | 1 | .90 |
| V2 | 51 | N | .5 | .90 |
| V3 | 58 | E | -1 | .90 |
| V4 | 63 | E | -.5 | .90 |
| T1 | 75 | N | 1.5 | .90 |
| T2 | 81 | N | -.5 | .90 |
| T3 | 87 | E | -2 | .90 |
| T4 | 93 | E | 1 | .90 |
| T5 | 95 | U | .8 | .90 |
| TX | 98 | N | 4 | .90 |

N means verified absence of a specified scheduled event in a complete calendar; E means a relevant scheduled event known at decision; U means unknown. DX and TX cross partition boundaries. T5 has unknown context, not a verified negative. All retained labels mature at decision + 3 in this fixture. All context labels are assumed available at decision, except U which explicitly records insufficient evidence.

## 5. Frozen method candidates

M0: take a long position for every structurally qualified occurrence (score >= .85). M1: take a long position only in context N; abstain in E and U. Both use identical recognition evidence and a fixed round-trip cost of .2 percentage points per executed trade. No shorting, compounding, leverage or portfolio allocation is modeled.

Propose M1 using development only. The selection objective is mean net return per eligible decision opportunity, assigning zero to abstentions. Require strictly positive improvement on both development and validation, with at least two executed trades in each. This objective avoids comparing only the selected trades while ignoring reduced coverage. It is a simplified equal-notional opportunity model, not a portfolio return.

Freeze M1 and all settings before opening the locked test. The candidate set, selection rule, score threshold, cost, context definition, partition policy and test metrics must be recorded in a real immutable method manifest. The toy manifest below is illustrative; it is not a cryptographic attestation that the authored fixture was unseen.

## 6. Expected replay results

| Partition | Eligible | M0 trades | M0 net/opportunity (%) | M1 trades | M1 net/opportunity (%) |
|---|---:|---:|---:|---:|---:|
| Development | 4 | 4 | -.20 | 2 | .65 |
| Validation | 4 | 4 | -.20 | 2 | .275 |
| Locked test | 5 | 5 | -.04 | 2 | .12 |

On the locked test, M1 has net executed-trade mean .30%, coverage 40%, gross hit rate 50%, and opportunity mean .12%. M0 has gross hit rate 60%, coverage 100%, and net mean -.04%. The improvement in opportunity mean is .16 percentage points. These are arithmetic properties of authored data, not evidence of market predictability. The unknown-context abstention remains visible in the ledger.

## 7. Outcome and coverage ledger

Record separately: eligible opportunity, structural rejection, executed, abstained, pending, censored, unresolved, purged and embargoed. A pending label is not a zero return. An abstention is zero only under the explicit opportunity objective, not an observed trade return. If a required executed outcome is missing, the aggregate is unresolved unless a predeclared missingness policy supplies a defensible bound. Do not drop losing or unavailable records to improve metrics.

Maintain occurrence ID, observation revision, feature availability, decision time, method digest, entry and horizon, outcome availability, gross/net return, benchmark reference and status. Preserve all versions for audit. Outcome CCC must not overwrite structural CCC.

## 8. Executable reference implementation

Python 3 standard library only. Save the following block as `replay_lab.py` and run `python replay_lab.py`. The implementation exercises the fixed fixture and temporal guards, not a production replay engine.

```python
from fractions import Fraction as F
from dataclasses import dataclass

@dataclass(frozen=True)
class Row:
    id: str
    decision: int
    context: str
    gross: F
    score: F = F(9,10)
    @property
    def mature(self): return self.decision + 3

raw = [('D1',5,'N','2'),('D2',12,'N','1'),('D3',20,'E','-2'),
       ('D4',28,'E','-1'),('DX',38,'N','3'),('V1',45,'N','1'),
       ('V2',51,'N','.5'),('V3',58,'E','-1'),('V4',63,'E','-.5'),
       ('T1',75,'N','1.5'),('T2',81,'N','-.5'),('T3',87,'E','-2'),
       ('T4',93,'E','1'),('T5',95,'U','.8'),('TX',98,'N','4')]
rows = [Row(i,t,c,F(r)) for i,t,c,r in raw]
COST = F(1,5)
THRESHOLD = F(85,100)

def available(revisions, cutoff):
    eligible = [(t,v) for t,v in revisions if t <= cutoff]
    return max(eligible, key=lambda x:x[0])[1] if eligible else None

def partition(lo, hi):
    ledger = {}
    for r in rows:
        if lo <= r.decision < hi:
            ledger[r.id] = ('EMBARGOED' if lo and r.decision < lo+2 else
                            'PURGED' if r.mature >= hi else 'ELIGIBLE')
    return [r for r in rows if ledger.get(r.id)=='ELIGIBLE'], ledger

def evaluate(data, method, cutoff):
    if method not in ('M0','M1'): raise ValueError('unknown method')
    if not data: raise ValueError('empty opportunity set')
    trades = []
    for r in data:
        if r.score < THRESHOLD: continue
        if method == 'M1' and r.context != 'N': continue
        if r.mature > cutoff: raise ValueError('pending outcome')
        trades.append(r.gross)
    net = sum((x-COST for x in trades), F(0))
    return {'n':len(data), 'trades':len(trades), 'opportunity':net/len(data),
            'trade_mean':net/len(trades) if trades else None,
            'hit':F(sum(x>0 for x in trades),len(trades)) if trades else None}

dev, dl = partition(0,40)
val, vl = partition(40,70)
assert dl['DX']=='PURGED'
assert available([(5,100),(9,101)],7)==100
assert available([(5,100),(9,101)],9)==101
assert available([(5,100)],4) is None
for data, cutoff, expected in [(dev,39,F(65,100)),(val,69,F(275,1000))]:
    base, child = evaluate(data,'M0',cutoff), evaluate(data,'M1',cutoff)
    assert base['opportunity']==-F(1,5)
    assert child['opportunity']==expected
    assert child['trades']>=2 and child['opportunity']>base['opportunity']
# Freeze selection before evaluating test outcomes.
frozen_method = 'M1'
test, tl = partition(70,100)
assert tl['TX']=='PURGED'
base, child = evaluate(test,'M0',99), evaluate(test,frozen_method,99)
assert base['opportunity']==-F(4,100)
assert child['opportunity']==F(12,100)
assert child['trade_mean']==F(3,10)
assert child['hit']==F(1,2) and base['hit']==F(3,5)
assert child['trades']==2 and child['n']==5
assert child['opportunity']-base['opportunity']==F(16,100)
try:
    evaluate(test,'M0',75)
except ValueError as e:
    assert str(e)=='pending outcome'
else:
    raise AssertionError('future label accepted')
print('Locked test:', base, child)
print('All fixture assertions passed.')
```

## 9. Walk-forward evaluation

For each fold, freeze a method using only labels matured before the fold's fit cutoff. Apply it to the next chronological block without changing settings during that block unless an online adaptation policy was itself frozen in advance. Purge overlapping label windows and use an embargo where dependence or feature construction requires it. Store fold-level predictions before outcome access. Aggregate disjoint test decisions once; do not count the same occurrence multiple times merely because it appears in overlapping folds.

After a test block is opened, its results may become development evidence for a later method generation, but cannot serve again as independent evidence for that revision. Reserve a fresh future block. Keep the original method and its test results unchanged.

## 10. Real-market validation protocol

Before acquiring data, predeclare the instrument universe, historical membership, sampling interval, calendar, adjustment policy, decision and execution rules, horizon, costs, baseline methods and evaluation objective. Include delisted instruments where relevant. Audit stale quotes, halts, missing observations, corporate actions and timestamp precision. Use feasible execution quotes and liquidity constraints; a signal close is not automatically an executable price.

Compare with matched nonpattern opportunities and simple baselines, using only decision-time covariates. Report conditional lift, uncertainty, coverage, turnover, drawdown and net performance under a specified capital allocation policy. Use dependence-aware time-block resampling where justified; account for multiple pattern, horizon and method searches. No significance claim is appropriate for this tiny authored fixture.

## 11. Stress tests and residual routing

A reversal of conditional outcomes can make M1 inferior to M0. Preserve that counterexample rather than retune on the locked test. Route recognition residuals to VIP and correspondence FIUs; context residuals to event qualification; prediction residuals to conditional method learning; execution residuals to execution modeling; temporal leakage to replay governance. Unknown context must not be converted to N. A data correction creates a new evidence revision and may require a new evaluation, not silent historical replacement.

## 12. Acceptance gates

- Every decision uses only qualified as-of evidence.
- Every fitting label is mature at its fit cutoff.
- Crossing labels and embargoed decisions remain accounted for.
- Frozen methods use the same eligible opportunity universe and execution assumptions.
- Abstentions and missing outcomes remain distinct.
- Test results cannot promote a method to real-market ACTIVE status without independent empirical evidence and authorization.
- Repeated execution under the same immutable inputs reproduces the fixture outputs.

## 13. Exercises

| Exercise | Expected investigation |
|---|---|
| E01 | Move DX to decision 36: its label matures at 39 and becomes eligible. |
| E02 | Insert a decision at 70: embargo excludes it. |
| E03 | Delay a feature publication until after decision: as-of lookup must not return it. |
| E04 | Raise cost to .5 pp: test M1 opportunity mean becomes zero. |
| E05 | Change T5 to verified N using timely evidence: M1 executes one additional trade; never infer N from missing data. |
| E06 | Remove an executed endpoint: mark evaluation unresolved, not zero. |
| E07 | Reverse test N returns: retain the resulting method failure as a residual. |
| E08 | Change score threshold after test access: require a fresh independent test. |
| E09 | Add overlapping occurrences: define capital and dependence accounting before portfolio aggregation. |
| E10 | Replace synthetic outcomes with point-in-time market data and benchmark runtime, coverage and net effectiveness separately. |

## 14. Research relay

The next implementation stage should integrate the three-phase search FIU, dual-tree search, versioned replay snapshots and delayed Outcome CCC into a single auditable workflow. Search acceleration must preserve the reference match set under compatible contracts; market evaluation must preserve temporal validity. Method learning can improve both, but their validation objectives are distinct.

Related figure: [Fig-013](../figures/Fig-013-Pattern-Recognition-Impact-and-Effectiveness.png). See [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [backtest protocol](../research/MARKET-VALIDATION-AND-BACKTEST-PROTOCOL.md).

> Learn from the past using only evidence available at the time, freeze the method before independent evaluation, and preserve every residual as a resource for the next qualified generation.
