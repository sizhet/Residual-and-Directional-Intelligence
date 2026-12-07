# EX-008 — Multi-Perspective Active Observation Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Synthetic reference experiment; advanced MVP-3 research lab

![Multi-perspective and cross-plane intelligence](../figures/Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png)

## 1. Objective

Extend EX-001–EX-007 from residual discovery within a fixed perspective to active observation across multiple perspectives. The system should learn not only what to observe, but also which perspective is useful under which conditions. This lab separates perspective selection, observation selection, qualification, authorization, and feedback. It does not establish autonomous perspective learning or physical causation.

## 2. Historical experience and controlled ambiguity

Use synthetic dimensionless engineering observations. A and B describe an operating signature; C and D represent two independent measurement channels. The regime labels are externally supplied synthetic labels, not conclusions inferred from the measurements.

| ID | A | B | C | D | Regime |
|---|---:|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | 2 | L |
| h2 | 2 | 4 | 9 | 3 | L |
| h3 | 3 | 3 | 8 | 2 | L |
| h4 | 2 | 3 | 2 | 8 | R |
| h5 | 2 | 4 | 3 | 9 | R |
| h6 | 3 | 3 | 2 | 8 | R |

The new observation q@1 is (2,3,UNKNOWN,UNKNOWN). The historical snapshot is fixed before q@1. No feedback branch may be used to construct the initial reference profiles.

## 3. Perspective definitions

| Revision | Features | Organization | Purpose |
|---|---|---|---|
| P0@1 | A,B | Single global node | Operating signature |
| PC@1 | A,B,C | C < 5 versus C >= 5 | Channel C discrimination |
| PD@1 | A,B,D | D < 5 versus D >= 5 | Channel D discrimination |

All features use identity encoding and equal weights. These are fixed, manually registered perspectives. The two partition trees are built on complete historical data; a missing split feature in a query must not cause routing to an arbitrary child. The query compares both terminal CCCs exhaustively. CCC profiles contain member references, support, mean and observed range per feature. A range is descriptive, not a calibrated prediction interval.

P0 contains no regime-separating terminal structure. PC and PD have distinct terminal structures. Their nodes are aligned through historical member IDs and regime labels, not through node names or numerical distances. This explicit bridge is valid only for the pinned synthetic snapshot. Shared A and B evidence is not counted twice.

## 4. Localization and coverage

For jointly observed eligible features J, compute masked RMS dissimilarity:

`d = sqrt(sum((q[j]-mean[j])**2 for j in J)/len(J))`.

Coverage is `len(J)/len(eligible_features)`. No jointly comparable feature means undefined distance, not zero. UNKNOWN and MISSING remain eligible but unavailable. A legitimate NOT_APPLICABLE requires a separate policy; it is not used here.

| Perspective | Candidate | Distance | Coverage |
|---|---|---:|---:|
| P0 | Global | 0.333333 | 1 |
| PC | L | 0.333333 | 2/3 |
| PC | R | 0.333333 | 2/3 |
| PD | L | 0.333333 | 2/3 |
| PD | R | 0.333333 | 2/3 |

P0 has complete local coverage but cannot distinguish regimes. Coverage is perspective-local, not a global measure of knowledge completeness. Pair-dependent masked dissimilarity need not satisfy metric axioms; no metric pruning is used.

## 5. Forward and inverse CCC

Forward CCC supplies conditional descriptive expectations. Inverse CCC retains possible regime explanations and identifies unresolved conditions.

| Candidate | C range | D range |
|---|---|---|
| L | [8,9] | [2,3] |
| R | [2,3] | [8,9] |

Both regimes remain candidates at q@1. The bridge aligns PC-L with PD-L and PC-R with PD-R. It does not make the two measurements statistically independent or prove that either channel causes a regime. Qualification of a regime explanation requires more than interval compatibility.

## 6. Residual objects

Initial residuals include MISSING(C), MISSING(D), perspective-local COVERAGE gaps of 1/3 in PC and PD, and unresolved candidate ambiguity. Ambiguity is a diagnostic annotation rather than a seventh normative residual type. P0 has no coverage gap but its limited discriminatory scope is recorded as a representation limitation. Do not manufacture a missing C residual inside P0, where C is not an eligible feature.

Illustrative object (abbreviated, not a replacement for SPEC-005):

```json
{
  "residual_id": "r-c-1",
  "observation_ref": "q@1",
  "perspective_ref": "PC@1",
  "candidate_refs": ["PC-L@1", "PC-R@1"],
  "type": "MISSING",
  "feature": "C",
  "observation_state": "UNKNOWN",
  "signed_residual": null,
  "coverage": 0.6666666666666666,
  "attribution": "UNRESOLVED",
  "snapshot_ref": "synthetic-history@1"
}
```

A signed range residual is x-low below the range, x-high above it, and zero inside it. It is undefined for unobserved values. A zero range residual means compatibility only.

## 7. Active observation selection

For an unobserved feature j, count unordered candidate pairs with disjoint reference intervals: D(j). Use the toy score `4*D(j)-cost(j)`. This is not expected information gain and uses no invented probabilities. The cost units and coefficient are manually chosen. Rank only qualified, affordable proposals with positive scores; ties break by stable direction ID.

| Direction | Family | Discrimination | Cost | Score | Gate |
|---|---|---:|---:|---:|---|
| Read C | OBSERVE | 1 | 1 | 3 | eligible |
| Read D | OBSERVE | 1 | 2 | 2 | eligible |
| Revisit P0 | RE_LOCALIZE | 0 | 1 | -1 | eligible but not selected |
| Fill C from CCC | ACT | — | 1 | — | disqualified |

With budget 3, select C first. After obtaining C, D remains valuable for cross-perspective verification even if only one regime is currently compatible. A separate verification policy assigns benefit 3 and cost 2 to D. This is a deliberate policy distinction: discrimination among current candidates is not the same objective as testing a surviving explanation. If C acquisition fails, D is an alternative source of discriminatory evidence. Failed attempts consume their stated cost; do not silently retry.

## 8. Feedback branches and cross-plane residuals

Each row is an independent counterfactual branch from q@1, not a chronological sequence of all experiments.

| C | D | PC compatible | PD compatible | Joint interpretation |
|---|---|---|---|---|
| 8 | 2 | L | L | Consistent L candidate |
| 2 | 8 | R | R | Consistent R candidate |
| 8 | 8 | L | R | Cross-perspective conflict |
| 1 | 1 | none | none | Both profiles challenged |
| UNKNOWN | 8 | L,R | R | Partial evidence; R candidate |

For (8,8), PC-L is compatible but PD-L has D residual +5; PD-R is compatible but PC-R has C residual +5. No joint candidate survives. Do not average incompatible evidence into a fictitious consensus. Retain both local results, shared evidence references and bridge revision. Investigate measurement validity, alignment, operating context, representation, and historical coverage before proposing a new CCC. The conflict is between candidate explanations under this bridge, not necessarily between the raw measurements.

## 9. Executable Python and SQLite reference experiment

The following standard-library program uses a pinned in-memory synthetic database. It computes perspective-local profiles in SQL, compares candidates in Python, selects observation directions, and checks feedback branches. It is a reference profile, not the full SI-SQL API.

```python
import sqlite3
from math import sqrt, isclose
from itertools import combinations

rows = [('h1',2,3,8,2,'L'),('h2',2,4,9,3,'L'),
        ('h3',3,3,8,2,'L'),('h4',2,3,2,8,'R'),
        ('h5',2,4,3,9,'R'),('h6',3,3,2,8,'R')]
db = sqlite3.connect(':memory:')
db.execute('CREATE TABLE history(id TEXT PRIMARY KEY,a REAL,b REAL,c REAL,d REAL,regime TEXT)')
db.executemany('INSERT INTO history VALUES (?,?,?,?,?,?)', rows)
features = {'P0':('a','b'), 'PC':('a','b','c'), 'PD':('a','b','d')}
profiles = {}
for p, fs in features.items():
    # Identifiers and expressions are fixed registry entries, never user SQL.
    group = {'P0':"'G'", 'PC':"CASE WHEN c>=5 THEN 'L' ELSE 'R' END",
             'PD':"CASE WHEN d<5 THEN 'L' ELSE 'R' END"}[p]
    aggregates = ','.join(f'AVG({f}),MIN({f}),MAX({f})' for f in fs)
    profiles[p] = {}
    for row in db.execute(f'SELECT {group} AS g,COUNT(*),{aggregates} FROM history GROUP BY g'):
        profiles[p][row[0]] = (row[1], {f:tuple(row[2+3*i:5+3*i]) for i,f in enumerate(fs)})

def compare(p, q):
    out = {}
    for label,(support, stats) in profiles[p].items():
        observed = [f for f in stats if q.get(f) is not None]
        distance = sqrt(sum((q[f]-stats[f][0])**2 for f in observed)/len(observed)) if observed else None
        residual = {f: (None if q.get(f) is None else
                        q[f]-stats[f][1] if q[f]<stats[f][1] else
                        q[f]-stats[f][2] if q[f]>stats[f][2] else 0) for f in stats}
        out[label] = (distance,len(observed)/len(stats),residual)
    return out

def compatible(p,q):
    return {k for k,(_,_,r) in compare(p,q).items() if all(v is None or v==0 for v in r.values())}

def discrimination(p,f):
    ranges = [stats[f][1:] for _,stats in profiles[p].values()]
    return sum(a[1]<b[0] or b[1]<a[0] for a,b in combinations(ranges,2))

def select(budget, attempted=(), verification=False):
    options = [('read-c',1,4*discrimination('PC','c'),True),
               ('read-d',2,3 if verification else 4*discrimination('PD','d'),True),
               ('fill-c',1,10,False)]
    eligible = [x for x in options if x[3] and x[1]<=budget and x[0] not in attempted and x[2]>x[1]]
    return min(eligible,key=lambda x:(-(x[2]-x[1]),x[0]))[0] if eligible else None

def acquire(direction, authorized, simulated_value):
    if not authorized: raise PermissionError('Independent authorization required')
    if direction not in ('read-c','read-d'): raise ValueError('Unregistered direction')
    return simulated_value

q = dict(a=2,b=3,c=None,d=None)
for p in features:
    for distance,coverage,residual in compare(p,q).values():
        assert isclose(distance,1/3)
        assert isclose(coverage,1 if p=='P0' else 2/3)
assert compare('PC',q)['L'][2]['c'] is None
assert discrimination('PC','c') == discrimination('PD','d') == 1
assert select(3)=='read-c' and select(0) is None
assert select(2,('read-c',),True)=='read-d'
assert select(2,('read-c',))=='read-d'
try:
    acquire('read-c',False,8)
except PermissionError:
    pass
else:
    raise AssertionError('Unauthorized acquisition accepted')
assert acquire('read-c',True,8)==8
for c,d,expected in [(8,2,{'L'}),(2,8,{'R'}),(8,8,set()),(1,1,set()),(None,8,{'R'})]:
    new = dict(q,c=c,d=d)
    left,right = compatible('PC',new),compatible('PD',new)
    assert left & right == expected
    print(c,d,sorted(left),sorted(right),sorted(left & right))
assert compare('PD',dict(q,c=8,d=8))['L'][2]['d']==5
assert compare('PC',dict(q,c=8,d=8))['R'][2]['c']==5
assert compare('PC',dict(a=None,b=None,c=None))['L'][0] is None
print('Reference assertions passed')
```

## 10. SI-SQL integration path

The production calling path should use the revision-pinned contracts in SPEC-008 and SPEC-009 rather than inventing new core operators:

```text
SI_METRIC_ENCODE -> SI_BUILD_DIFF_TREE / SI_CCC
  -> SI_LOCALIZE (per perspective)
  -> SI_INVERSE_CCC -> SI_RESIDUAL
  -> SI_COMPARE_PERSPECTIVES (explicit bridge)
  -> SI_NEXT_OBSERVATION / SI_NEXT_ACTION
  -> SI_QUALIFY -> independent authorization -> acquisition
  -> new observation revision -> repeat -> SI_EXPLAIN
```

The notation is conceptual, not executable SQL syntax. The registry, authorization and acquisition are control-plane operations. An LLM may propose a perspective or calling path, but a controller validates registered operators, scope, cost and provenance. Record actual execution separately from the proposal. SQL aggregation does not by itself establish physical data-local performance.

## 11. Perspective lifecycle and method learning

Store the context, available perspectives, bridge, residuals, candidate directions, qualification outcomes, actual cost, observation outcome and subsequent interpretation. Distinguish a failed measurement from a failed method and a failed perspective. A contradictory outcome may reveal valuable information rather than poor observation utility.

A future method learner may organize these records into differential trees and CCCs of observation-selection methods. It may propose a new perspective, a joint C/D profile, a different bridge, or a different verification policy. Such proposals remain CANDIDATE until tested against held-out evidence and approved. Use CDE with pinned parent revisions, regression checks and rollback. Never activate a branch simply because one observation falls outside a range.

## 12. Evaluation and baselines

Compare P0-only, PC-only, fixed C-then-D, and adaptive multi-perspective policies under identical evidence access and budgets. Include ambiguous, conflicting, missing and out-of-range cases. Measure candidate recall against independent labels, false qualification, conflict detection, coverage per perspective, acquisition cost, unresolved outcomes and bridge errors. Report paired results and uncertainty on independent test cases; the six training rows are not a generalization benchmark. A useful observation can increase residual magnitude while improving evidence coverage. Avoid evaluating only agreement with historical CCCs.

## 13. Acceptance criteria

| ID | Test | Expected result |
|---|---|---|
| A01 | SQL historical profiles | Correct support, means and ranges |
| A02 | P0 coverage | 1 despite regime ambiguity |
| A03 | PC/PD localization | Both candidates retained at q@1 |
| A04 | Missing feature | Undefined numerical residual |
| A05 | Empty comparison | Undefined distance |
| A06 | Discrimination | C and D each separate one pair |
| A07 | Budget | No selection at zero budget |
| A08 | Hard gate | Fabricated observation rejected |
| A09 | Authorization | Unauthorized acquisition rejected |
| A10 | Fallback | D selected after failed C attempt with remaining budget 2 |
| A11 | Verification | D remains selectable after C succeeds |
| A12 | Consistent branches | Correct joint compatible candidate |
| A13 | Conflict branch | No joint candidate; preserve local explanations |
| A14 | Partial branch | No premature full qualification |
| A15 | Bridge provenance | Pinned alignment and shared evidence tracked |
| A16 | Evolution governance | Candidate revision, held-out tests and rollback |

The reference code covers numerical and simulated selection checks. Production provenance, qualification, lifecycle and cross-domain integration require separate tests; this lab does not claim MVP-3 acceptance.

## 14. Related documents and next step

- [RDI-009 — Multi-Perspective and Cross-Plane Intelligence](../papers/RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md)
- [SPEC-002 — Perspective and Metric Definition Interfaces](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md)
- [SPEC-006 — Directional Guidance and Action Interfaces](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md)
- [SPEC-007 — Two-Ways CCC and Qualification Interfaces](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-006 — Engineering Design and Failure Analysis Lab](EX-006-Engineering-Design-and-Failure-Analysis-Lab.md)
- [EX-007 — SQL Discovery and Next Query Lab](EX-007-SQL-Discovery-and-Next-Query-Lab.md)
- [EX-009 — SI-SQL Calling Path and Cross-Domain Reuse Lab](EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)

**Research principle:** Learn what to observe, from which perspective, and when to challenge the perspective itself; preserve the evidence that qualifies each transition.
