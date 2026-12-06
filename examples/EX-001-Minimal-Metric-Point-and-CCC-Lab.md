# EX-001 — Minimal Metric Point and CCC Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Release:** v0.1.0  
**Stage:** MVP-0  
**Status:** Synthetic reference lab; implementation-independent

## 1. Purpose

This lab establishes a small, inspectable structural computing loop. It demonstrates how historical observations become metric points, how differences organize those points into a differential tree, and how commonality is computed at different structural scopes. A partial observation is then compared with the resulting CCCs.

The experiment asks whether local commonality preserves useful distinctions that a global summary obscures. It does not establish predictive effectiveness on real-world data, causal relationships, or autonomous method learning.

![Differential trees and multi-granularity CCC](../figures/Fig-003-Differential-Trees-and-Multi-Granularity-CCC.png)

## 2. Prerequisites and contracts

- [Historical experience and metric spaces](../papers/RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [Differential trees and multi-granularity CCC](../papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [Observation schema](../specs/SPEC-001-Metric-Observation-and-Experience-Schema.md)
- [Perspective and metric interfaces](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md)
- [Tree and CCC interfaces](../specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md)
- [Localization interfaces](../specs/SPEC-004-Localization-and-Candidate-CCC-Interfaces.md)

Python 3 is sufficient for the executable reference calculation. No database, external packages, LLM, or network connection is required.

## 3. Historical observation fixture

All features are synthetic dimensionless numeric quantities. Each row represents a distinct historical observation with equal weight. All historical values are OBSERVED.

| Observation | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The query observation q1 is `(2, 3, UNKNOWN)`. Its C value is not zero, not observed absent, and not a negative observation. The historical fixture must remain unchanged during query evaluation.

For a production implementation, each row must reference an immutable observation revision and evidence record. Here the fixture identifiers serve as local synthetic evidence references.

## 4. Perspective and metric definition

Use fixed perspective `P1@1`, metric `M1@1`, feature order `(A,B,C)`, identity encoding and equal weights. The feature domains and scaling are stipulated for this synthetic lab; no fitted normalization is necessary.

For jointly comparable coordinates J, use masked RMS dissimilarity:

`d(x,y) = sqrt(sum((x_i-y_i)^2 for i in J) / |J|)`.

Coverage is `|J| / 3`. With no comparable coordinate, distance is undefined and coverage is zero. This pair-dependent dissimilarity is not asserted to satisfy metric axioms. Use a minimum comparison coverage of 2/3 for this lab, with no individually mandatory feature for preliminary comparison. Qualification for a particular intended use may require C.

## 5. Differential organization

Use a fixed reference split on A at 5. This is an explicit lab policy, not an automatically learned optimal split.

```text
Root: h1,h2,h3,h4,h5,h6
  A < 5  -> L: h1,h2,h3
  A >= 5 -> R: h4,h5,h6
```

L and R are terminal nodes of the reference partition tree; their members are evidence references, not additional tree nodes. The children must be disjoint and their union must equal the parent membership. Record the split feature, threshold, predicate and tree revision. The split is an Organizational Delta, not an observation residual.

## 6. Multi-granularity CCC

For this reference profile a CCC contains membership, feature counts, coordinate ranges and arithmetic means. These summaries are descriptive, not a universal definition of CCC. In particular, a Cartesian product of ranges may include combinations never observed together.

| Scope | n | A range | B range | C range | Mean vector |
|---|---:|---|---|---|---|---|
| Root | 6 | [2,9] | [3,8] | [2,9] | (16/3,16/3,16/3) |
| L | 3 | [2,3] | [3,4] | [8,9] | (7/3,10/3,25/3) |
| R | 3 | [8,9] | [7,8] | [2,3] | (25/3,22/3,7/3) |

The root C range is broad. The local C ranges are disjoint and narrower. The root mean is not a historical observation. Neither a local range nor a mean is a guaranteed future outcome.

## 7. Partial observation comparison

Compare q1 against the CCC mean vectors using A and B only. All three comparisons have coverage 2/3.

| Scope | Masked RMS distance | Coverage |
|---|---:|---:|
| Root | sqrt(149/18) = 2.8771 | 2/3 |
| L | 1/3 = 0.3333 | 2/3 |
| R | sqrt(530/18) = 5.4263 | 2/3 |

The L CCC is the closest among the terminal candidates. The root is reported separately as a broader context; it is not independent corroborating evidence. The split also routes q1 to L. This lab nevertheless evaluates both terminal candidates exhaustively to provide a baseline and avoids asserting that routing alone proves nearest-neighbor correctness.

The L CCC provides a conditional descriptive expectation that C may be in [8,9]. This is a candidate for further investigation, not an imputed measurement. The missing C value remains UNKNOWN.

## 8. Follow-up observation and residual

Create two independent alternative query revisions, not successive events:

- q2 = (2,3,8): C is observed and consistent with the L range. Distance to the L mean is 1/3, coverage 1.
- q3 = (2,3,1): C is observed and outside the L range. Distance to the L mean is sqrt(486/27) = sqrt(18), coverage 1.

For the C range [8,9], define a signed range residual as `c - clamp(c,8,9)`. q2 has residual 0; q3 has residual -7. A zero range residual is not proof of full structural compatibility. q3 is a counterexample candidate requiring evidence checking, re-localization and possible structural revision; it must not automatically modify the historical tree.

For q1 the numeric C residual is undefined. The appropriate preliminary guidance is to obtain C if relevant and authorized. This lab does not execute a measurement or grant qualification.

## 9. Executable reference implementation

Save the following as `ex001.py` and run `python3 ex001.py`. It implements a small reference profile rather than the complete SI-SQL API.

```python
from math import sqrt, isclose

H = {
    'h1': (2,3,8), 'h2': (2,4,8), 'h3': (3,3,9),
    'h4': (8,7,2), 'h5': (9,7,3), 'h6': (8,8,2),
}

def ccc(ids):
    ids = tuple(sorted(ids))
    if not ids:
        raise ValueError('empty CCC scope')
    cols = list(zip(*(H[i] for i in ids)))
    return dict(ids=ids, n=len(ids),
                counts=tuple(len(c) for c in cols),
                ranges=tuple((min(c),max(c)) for c in cols),
                mean=tuple(sum(c)/len(c) for c in cols))

def distance(x,y):
    pairs = [(a,b) for a,b in zip(x,y)
             if a is not None and b is not None]
    return (sqrt(sum((a-b)**2 for a,b in pairs)/len(pairs))
            if pairs else None, len(pairs)/3)

def range_residual(value, bounds):
    if value is None:
        return None
    lo,hi = bounds
    return value - min(max(value,lo),hi)

L = {i for i,v in H.items() if v[0] < 5}
R = set(H)-L
assert not L & R and L | R == set(H)
S = {name:ccc(ids) for name,ids in
     [('Root',H),('L',L),('R',R)]}
q1 = (2,3,None)
for name,s in S.items():
    print(name, s, distance(q1,s['mean']))
assert S['L']['ranges'][2] == (8,9)
assert S['R']['ranges'][2] == (2,3)
assert isclose(distance(q1,S['L']['mean'])[0],1/3)
assert isclose(distance(q1,S['L']['mean'])[1],2/3)
assert distance((None,None,None),S['L']['mean']) == (None,0)
assert min(('L','R'),key=lambda k:distance(q1,S[k]['mean'])[0]) == 'L'
for q,expected in [(q1,None),((2,3,8),0),((2,3,1),-7)]:
    residual = range_residual(q[2],S['L']['ranges'][2])
    assert residual == expected
    print('query',q,'distance',distance(q,S['L']['mean']),
          'C residual',residual)
assert len(H)==6 and H['h1']==(2,3,8)
print('PASS: reference assertions')
```

`None` is used only as a local encoding of UNKNOWN in this restricted fixture. It is not a replacement for the five-state observation contract in SPEC-001.

## 10. SQL reference experiment

The following standard-style SQL demonstrates data-local aggregation of the fixture. It does not implement the full CCC object or the SI-SQL API. Execute in a scratch database; numeric casts may need dialect-specific adaptation.

```sql
CREATE TABLE ex001_history (
  id VARCHAR(8) PRIMARY KEY,
  a DECIMAL(10,4) NOT NULL,
  b DECIMAL(10,4) NOT NULL,
  c DECIMAL(10,4) NOT NULL
);
INSERT INTO ex001_history VALUES
 ('h1',2,3,8), ('h2',2,4,8), ('h3',3,3,9),
 ('h4',8,7,2), ('h5',9,7,3), ('h6',8,8,2);
WITH scoped AS (
 SELECT 'Root' AS scope, a,b,c FROM ex001_history
 UNION ALL
 SELECT CASE WHEN a<5 THEN 'L' ELSE 'R' END, a,b,c
 FROM ex001_history
)
SELECT scope, COUNT(*) AS n,
 MIN(a), MAX(a), AVG(a),
 MIN(b), MAX(b), AVG(b),
 MIN(c), MAX(c), AVG(c)
FROM scoped GROUP BY scope ORDER BY scope;
```

A future SI-SQL adapter should expose equivalent semantics through SI_METRIC_ENCODE, SI_BUILD_DIFF_TREE, SI_CCC and SI_DISTANCE, with typed revision references and result envelopes as defined in SPEC-008. The SQL query alone does not establish a performance advantage or provide full evidence provenance.

## 11. Baselines and experimental variations

Compare the global-only range, exhaustive terminal-CCC comparison and fixed-tree routing. Record candidate coverage, comparisons performed and whether the observed distinction is preserved. Global-only C range width is 7; local range widths are 1 each. This descriptive contrast is not a measured generalization improvement.

Suggested variations: permute row order; remove C from the query; remove all query coordinates; place A exactly at 5; add a new historical point only in a separate revision; replace the fixed split with a candidate learned split and evaluate on held-out data. Do not tune a split using the held-out query outcome and then claim independent validation.

## 12. Acceptance checklist

| ID | Required result |
|---|---|
| EX001-T01 | Six unique historical members and three features |
| EX001-T02 | Identity encoding preserves observed values |
| EX001-T03 | Unknown C remains distinct from zero |
| EX001-T04 | Child memberships partition root exactly |
| EX001-T05 | Root and local counts, means and ranges match fixture |
| EX001-T06 | Partial comparison coverage is 2/3 |
| EX001-T07 | L ranks first among terminal CCCs |
| EX001-T08 | All-unknown comparison returns undefined distance |
| EX001-T09 | q2 C residual is zero; q3 C residual is -7 |
| EX001-T10 | Query processing leaves historical fixture unchanged |
| EX001-T11 | SQL aggregate results match reference summaries |
| EX001-T12 | Output identifies scope, policy and evidence references; no qualification or authorization is implied |

Record actual versus expected results, runtime version, fixture revision and any discrepancies. Numeric comparisons should use an absolute tolerance of 1e-9 for the Python reference. SQL decimal rounding should be declared separately. The full production conformance suite remains in the specifications.

## 13. Relay and next lab

The key result is a reproducible distinction between global commonality and local commonality under a declared organization policy. The next lab, [EX-002](EX-002-Missing-Observation-and-Residual-Discovery-Lab.md), extends this fixture into explicit Structural Residual objects and missing-observation discovery.

Open research questions include adaptive split selection, correlated CCC expressions, missing-aware historical aggregation, multi-perspective organization, safe pruning, and whether local structures improve held-out guidance relative to simpler baselines.
