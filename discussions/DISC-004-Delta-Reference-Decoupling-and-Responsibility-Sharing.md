# DISC-004 — Delta Reference Decoupling and Responsibility Sharing

**Project:** Market Curve Pattern Matching Algorithm 2027 (MCPMA-2027)  
**Version:** v0.1.0  
**Discussion date:** 2026-12-15  
**Status:** Reconstructed discussion archive; mathematical identities, proposed architecture and open research hypotheses.

## 1. Purpose and provenance

This archive preserves the transition from a practical question about price differences to a more general principle of structural computation. It follows [DISC-003](DISC-003-Missing-VIP-and-Dynamic-Filler-Qualification.md) and complements [DISC-002](DISC-002-Algorithm-Review-Extensions-and-Critical-Synthesis.md). It is an English editorial reconstruction of the available discussion, not a verbatim transcript. The original observation is distinguished from the subsequent mathematical and engineering synthesis.

The important question was not merely how to calculate Delta Price. It was how to organize two computational responsibilities whose preferred reference systems become available at different moments in a search process. This question led to Reference-Decoupled Computational Responsibility and Progressive Reference Formation (PRF).

## 2. Original observation: two apparently conflicting reference requirements

The researcher proposed replacing absolute price Y with Delta Price in market-curve comparison. For generic Event Sequence Search, the natural reference is the preceding member. For Half-Magnitude Frame Match, the natural reference is the triggering point of the candidate occurrence. The first supports reusable local descriptions; the second supports a common geometric frame.

The difficulty is that the triggering point is ordinarily not yet qualified when generic localization begins. Requiring an anchor-specific representation for every possible occurrence before localization can create a large enumeration problem or a dependency cycle in the proposed architecture. Conversely, insisting that all downstream comparisons use only local adjacent differences may obscure the common geometry needed for frame qualification.

The original insight was that hierarchical computational responsibility sharing resolves this tension. The first phase can search with a locally available reference, establish candidate occurrences and propose anchors. The second phase can then use the candidate-specific reference. Neither phase needs to solve the entire matching problem.

This is a claim about architectural suitability, not mathematical incompatibility. An exhaustive anchor enumeration or an anchor-invariant search may also be feasible. Their relative cost and quality must be compared experimentally. No historical claim that reference choice was the principal obstacle in earlier market-pattern research is established here.

![Adjacent and anchor delta references](../figures/Fig-004-Adjacent-Delta-and-Triggering-Anchor-Delta.png)

## 3. Mathematical clarification: shared information, different computational roles

Let `y[0..n-1]` be a finite, ordered, connected sequence in a declared price coordinate. Define the signed adjacent difference for `i >= 1`:

$$d_i=y_i-y_{i-1}.$$

The first difference is undefined within the sequence, not zero. Define the prefix difference `p[0]=0` and `p[i]=sum(d[1..i])`. For a qualified anchor at index `a`,

$$D_i^{(a)}=y_i-y_a=p_i-p_a.$$

For a member preceding the anchor, this is the negative sum of the intervening adjacent differences. For a member following the anchor, it is the positive sum. The reverse transform is equally simple: `d[i]=D[i]-D[i-1]`.

These are exact telescoping identities under compatible membership, order, units and exact arithmetic. Adjacent differences alone do not recover the absolute price level without an additional reference value. Quantized tokens, omitted members and incompatible transformations cannot be assumed to preserve all information.

### Canonical reference experiment

Use the manually designated six-member frame from EX-003. Time is in seconds, the final member is the designated anchor, and all six members participate with equal weight. This fixture is not the automatically extracted strict P/V event sequence.

| Member | Time | Price | Adjacent delta | Prefix delta | Anchor delta |
|---|---:|---:|---:|---:|---:|
| 0 | 0 | 100 | null | 0 | -15 |
| 1 | 60 | 110 | 10 | 10 | -5 |
| 2 | 120 | 103 | -7 | 3 | -12 |
| 3 | 180 | 112 | 9 | 12 | -3 |
| 4 | 240 | 106 | -6 | 6 | -9 |
| 5 | 300 | 115 | 9 | 15 | 0 |

The signed Half-Magnitude is

$$H_a=y_a-\frac{1}{n}\sum_i y_i=-\frac{1}{n}\sum_i D_i^{(a)}=\frac{22}{3}.$$

The anchor-included convention is explicit. Excluding the anchor gives `44/5`, not `22/3`. Neither convention is universally preferable; a target and candidate must use compatible contracts. Under `y'=k*y+b` with positive k, adjacent differences, anchor differences and H all scale by k; translation b cancels. Translation invariance does not imply scale invariance.

### Reference change and membership change

For a second anchor b, with membership fixed,

$$D_i^{(b)}=D_i^{(a)}-D_b^{(a)},\qquad H_b-H_a=y_b-y_a.$$

Reanchoring the six-member frame at index 3 gives `H=13/3`. This is a retrospective algebraic calculation because members 4 and 5 follow that anchor. A frame ending at index 3 instead gives `H=23/4`. The latter still requires a separate confirmation-time check before use in a decision. A change in membership is not merely a change in reference.

## 4. Responsibility sharing across the three phases

| Responsibility | Reference | Output | Prohibited shortcut |
|---|---|---|---|
| Phase 1: localization | Previous retained event and local observation support | Candidate windows, anchor hypotheses, coverage | Treat symbolic agreement as final similarity |
| Phase 2: geometric qualification | Qualified triggering anchor and explicit frame membership | Frame CCC, H, bounds and filter decision | Treat a proposed anchor as qualified or equal H as proof of a match |
| Phase 3: structural qualification | Explicit correspondence, common frame and local member references | Score tree, evidence coverage, residuals | Treat similarity as market probability |
| Market evaluation | Decision-time evidence, executable entry, benchmark and horizon | Impact and independent effectiveness evidence | Use future outcomes to alter historical recognition |

Phase 1 may index exact or quantized adjacent event descriptors together with P/V/C/F tokens. The generic search engine can be shared across candidate windows. Phase 2 resolves the anchor role, membership, time coordinate and normalization before evaluating a geometric descriptor. Phase 3 may require additional references, such as corresponding members, local slopes or context-specific baselines. These references are qualified for their own responsibilities.

The architecture is not a rigid one-way pipeline. A downstream residual may request bounded upstream work, such as local re-extraction or alternative anchor qualification. Such requests must carry their evidence, scope, budget and dependency version. They must not silently rewrite earlier observations or bypass coverage accounting.

![Progressive reference formation](../figures/Fig-005-Reference-Availability-and-Progressive-Reference-Formation.png)

## 5. Dynamic filler and effective reference formation

DISC-003 introduced a qualification plugin that may downgrade a low-importance VIP to Filler under a declared Control Plane. This also changes the meaning of adjacency. Raw sample adjacency, original event adjacency and effective retained-event adjacency are separate contracts.

For retained indices `j[r-1]` and `j[r]`, the effective difference is the sum of the intervening exact adjacent differences, or equivalently the difference of their endpoint values. In the six-member fixture, retaining `[0,1,4,5]` produces prices `[100,110,106,115]` and effective differences `[null,10,-4,9]`. Copying the original edge -6 at member 4 would be incorrect.

This is an algebraic membership example, not a qualification decision about those VIPs. The original members and their evidence remain intact. If an independently authorized Phase 2 frame uses the same four retained members, its H is `29/4`; Phase 1 filler qualification alone does not authorize that frame.

The engineering consequence is that a reference contract should include the membership revision, order, source evidence, Perspective, coordinate units and availability cutoff. A cached delta without this context is not a reliable reusable intelligence asset.

## 6. Progressive Reference Formation as a general SI proposal

The subsequent synthesis identified a general pattern: a reference may be a qualified intermediate computational result rather than a fixed input to the entire system.

A proposed lifecycle is `PROPOSED -> QUALIFIED -> ACTIVE -> SUPERSEDED/INVALIDATED`, with unresolved and rejected hypotheses retained separately. The active reference is scoped to a task and contract, not globally authoritative. A minimal reference record includes identity, role, coordinates or transformation, evidence references, membership, availability time, uncertainty, method version and qualification status.

The proposed FIU interface separates reference proposal, qualification, transformation, consumption and residual routing. Multiple anchor hypotheses may be retained where evidence is insufficient. A certified exclusion across alternative anchors requires exclusion of every admissible hypothesis under a complete declared hypothesis set; otherwise the result remains unresolved.

For example, with the first five prices fixed at sum 531 and the sixth, anchor-included price uncertain in `[114,116]`, the signed H is `(5*a-531)/6`, giving `[13/2,49/6]`. Relative to the canonical target `22/3`, the maximum distance is `5/6`. A tolerance of 1 is satisfied throughout the interval; a tolerance of 1/2 leaves the geometric gate unresolved. Neither result alone establishes final structural qualification.

Potential transfer domains include trajectory localization followed by local coordinate construction, generic-container matching followed by correspondence formation, Calling Path comparison followed by role alignment, and distributed structural search followed by group-specific reference refinement. Each requires its own reference semantics and evidence qualification; these are research proposals rather than demonstrated transfers.

## 7. Computational economics and critical boundaries

For a fixed ordered sequence, adjacent differences and prefix sums can be prepared in O(n) time. With exact prefix values, a single anchor-relative coordinate can be computed in O(1). A complete n-member frame still requires O(n) output work if all coordinates are materialized. H can be evaluated in O(1) when a compatible frame sum and count are already available; arbitrary sparse membership may require additional aggregation or indexing.

The proposed cascade has an illustrative cost `N*c1 + N*r1*c2 + N*r1*r2*c3`, where N is the initial candidate count, c denotes per-stage cost and r denotes conditional retention. This expression excludes preparation, index maintenance, anchor alternatives, residual routing, output and coordination. The comparison with exhaustive fine matching must include those costs and preserve equivalent qualification semantics and coverage.

The research hypothesis is that decoupling references according to availability and responsibility can improve computational economics without unacceptable loss of matching quality. It is not a proof of universal speedup. Alternative anchor-invariant descriptors, direct normalized subsequence search and exhaustive reference matching remain necessary baselines.

The following boundaries must remain visible: reference availability is distinct from mathematical convertibility; normalization changes may invalidate distance bounds; missing observations cannot be silently bridged; retrospective anchors cannot be treated as decision-time evidence; a reference change can invalidate dependent scores and group certificates. Phase-specific learning must preserve end-to-end coverage and independent validation.

## 8. Reproducible arithmetic illustration

The following standalone Python 3 code checks exact arithmetic for the canonical examples. It does not implement the search engine or establish market effectiveness.

```python
from fractions import Fraction as F

y = list(map(F, [100, 110, 103, 112, 106, 115]))
d = [None] + [b-a for a,b in zip(y,y[1:])]
p = [v-y[0] for v in y]
D = [v-y[-1] for v in y]
assert d == [None, 10, -7, 9, -6, 9]
assert D == [v-p[-1] for v in p]
assert D == [-15,-5,-12,-3,-9,0]
def H(values, anchor):
    return anchor-sum(values)/len(values)
assert H(y,y[-1]) == F(22,3)
assert H(y[:-1],y[-1]) == F(44,5)
assert H(y,y[3]) == F(13,3)
assert H(y[:4],y[3]) == F(23,4)
z = [y[i] for i in [0,1,4,5]]
assert [b-a for a,b in zip(z,z[1:])] == [10,-4,9]
assert H(z,z[-1]) == F(29,4)
assert H([v+20 for v in y],y[-1]+20) == F(22,3)
assert H([2*v for v in y],2*y[-1]) == F(44,3)
lo,hi = [(5*F(a)-531)/6 for a in [114,116]]
assert (lo,hi) == (F(13,2),F(49,6))
assert max(abs(lo-F(22,3)),abs(hi-F(22,3))) == F(5,6)
```

## 9. Research inheritance and next relay

The original proposal established a division of responsibility between adjacent-delta search and triggering-anchor frame matching. The review clarified that the representations are mathematically related but operationally different. The extension introduced progressive reference formation, qualified reference lifecycles and bounded residual routing. The critical synthesis retained alternative architectures and independent validation requirements.

The principal engineering relay is to implement both a reference oracle and the staged architecture under the same contracts, compare coverage and total cost, and record counterexamples where reference decoupling fails to deliver an advantage. Preserve the exact transform separately from the method-selection hypothesis. The research assets below provide the detailed contracts and validation entry points:

- [MCPMA-004](../papers/MCPMA-004-Reference-Decoupling-and-Multi-Phase-Computational-Responsibility.md) — architectural principle.
- [SPEC-004](../specs/SPEC-004-Adjacent-Delta-and-Anchor-Delta-Reference-Transform.md) — exact reference transforms.
- [SPEC-007](../specs/SPEC-007-Triggering-Anchor-and-VIP-Frame-Construction.md) — anchor qualification.
- [SPEC-010](../specs/SPEC-010-Three-Phase-Search-Pipeline-and-FIU-Interfaces.md) — FIU integration.
- [EX-003](../examples/EX-003-Two-Delta-Reference-Systems-Lab.md) — canonical reference experiment.
- [EXT-006](../extensions/EXT-006-Progressive-Reference-Formation-and-General-Structural-Matching.md) — generalization.
- [Research high-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md) — HWM-02 and HWM-03.
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md) — OR-06 and proposed RP-003.
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) — staged engineering qualification.

**Research principle:** Do not force every computational responsibility to share a reference that is unavailable or unsuitable at its stage. Preserve shared evidence, qualify references progressively, and let independent experiments determine the value of the resulting organization.
