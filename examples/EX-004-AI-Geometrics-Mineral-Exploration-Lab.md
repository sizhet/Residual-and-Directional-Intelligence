# EX-004 — AI Geometrics: Mineral Exploration Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 | **Status:** Synthetic reference experiment  
**Dependencies:** EX-001–003; SPEC-001–010

![Cross-domain RDI applications](../figures/Fig-013-Cross-Domain-RDI-Applications.png)

## 1. Purpose and boundary

This lab transfers the minimal RDI loop to mineral exploration. AI Geometrics is a domain application of RDI, not a synonym for RDI or a claim of a validated geological discovery system. The task is to identify missing evidence, prioritize candidate observations and expose limitations of historical experience. Similarity to a mineralized analogue does not establish a deposit, grade, tonnage, economic viability or permission to disturb land.

The entire dataset is fictional. Coordinates are local grid units, not real locations. Scores are dimensionless synthetic indices, not assay concentrations or calibrated probabilities. The lab is suitable for software verification, not field investment or drilling decisions.

## 2. Historical experience and spatial observation schema

Each historical record represents a site and a fixed observation snapshot. A is an alteration index, B a geochemical anomaly index, and C a geophysical response index. All use a synthetic 0–10 scale. The geological interpretation of these features depends on deposit model, lithology, survey method and scale; none is universally diagnostic.

| Site | A | B | C | Independently assessed outcome |
|---|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | mineralized |
| h2 | 2 | 4 | 8 | mineralized |
| h3 | 3 | 3 | 9 | mineralized |
| h4 | 8 | 7 | 2 | non-mineralized |
| h5 | 9 | 7 | 3 | non-mineralized |
| h6 | 8 | 8 | 2 | non-mineralized |

These deliberately separable examples reuse EX-001. Outcomes are independent synthetic labels, not derived from the three indices. In real work, negative outcomes require adequate investigation; untested sites are not negative labels.

| Candidate site | Grid x | Grid y | A | B | C |
|---|---:|---:|---:|---:|---|
| q1 | 10 | 20 | 2 | 3 | UNKNOWN |
| q2 | 11 | 20 | 2 | UNKNOWN | 8 |
| q3 | 20 | 30 | 8 | 7 | UNKNOWN |

A production record additionally carries coordinate reference system, spatial support, depth interval, acquisition time, assay detection limits, uncertainty, quality flags, evidence references and revision IDs. Different spatial supports MUST NOT be treated as co-located point measurements without a declared alignment policy. Below-detection-limit values are censored observations, not automatically zero. UNKNOWN and MISSING remain distinct from OBSERVED_ABSENT and NOT_APPLICABLE.

## 3. Fixed Perspective and differential organization

Use Perspective P1@1 with equal feature weights and metric M1@1. The historical-only partition is A < 5 versus A >= 5. This split is a teaching fixture, not a geological threshold. Outcomes are excluded from metric encoding and tree construction.

| Scope | A range | B range | C range | Mean vector |
|---|---|---|---|---|
| Global | [2,9] | [3,8] | [2,9] | (5.3333,5.3333,5.3333) |
| L | [2,3] | [3,4] | [8,9] | (2.3333,3.3333,8.3333) |
| R | [8,9] | [7,8] | [2,3] | (8.3333,7.3333,2.3333) |

CCC here consists of interval summaries, means, membership and outcome evidence references. A centroid alone is not the CCC. The outcome counts (3/3 and 0/3 mineralized) are descriptive, not predictive probabilities. Sampling and verification bias may invalidate extrapolation.

## 4. Two-phase localization

Phase I retains both terminal CCCs for each candidate. Phase II computes masked RMS distance to their mean vectors using jointly observed features. Coverage is observed eligible weight divided by total eligible weight. For this lab all three features are eligible. No comparable features means undefined distance, not zero. Pair-dependent masks need not define a metric; no triangle-inequality pruning is used.

For q1, d(L)=1/3 and d(R)=sqrt(530/18), approximately 5.4263. Coverage is 2/3. For q2, d(L)=1/3; for q3, d(R)=1/3. Each is an analogue candidate, not a qualified mineral prediction. Both terminal candidates are retained in the trace. A full search over these two scopes is complete only for this declared scope.

## 5. Residual discovery and Two-Ways CCC

For q1 the forward CCC produces a conditional expectation C in [8,9]. For q2 it produces B in [3,4]; for q3, C in [2,3]. Unknown values produce MISSING and COVERAGE residuals, with undefined numeric magnitude. Signed interval residual for observed x is x-low below the interval, x-high above it, and zero inside.

Inverse evaluation asks which historical scopes are compatible with the available response and context. For C=8, L is compatible and R is not on C alone; this does not uniquely identify a geological process. For C=1, neither terminal interval is compatible. A search over two scopes does not exclude other geological explanations.

Qualification policy Q1 requires all three features observed and compatible for QUALIFIED analogue use. Partial compatible observations are INSUFFICIENT_EVIDENCE for that use, but may support a separately qualified observation proposal. An out-of-range feature DISQUALIFIES the strict analogue use, not the site itself. Conflicting independent evidence must be preserved and reviewed. No qualification implies execution authorization.

## 6. Direction generation and selection

The following scores are invented teaching utilities in common arbitrary units. They are not expected monetary returns or probabilities. Cost is a synthetic resource unit. Only one direction is selected per iteration; ranking is deterministic by descending benefit minus cost, then ID. Budget is 3.

| ID | Site | Family | Proposal | Benefit | Cost | Hard gate |
|---|---|---|---|---:|---:|---|
| d1 | q1 | OBSERVE | Retrieve archived C survey | 7 | 2 | pass |
| d2 | q2 | OBSERVE | Retrieve archived B assay | 6 | 2 | pass |
| d3 | q3 | OBSERVE | Retrieve archived C survey | 3 | 1 | pass |
| d4 | q1 | ACT | Immediate drilling proposal | 10 | 3 | fail |
| d5 | q1 | RE_LOCALIZE | Review alternative analogues | 3 | 1 | pass |

The initial selected direction is d1 (score 5). d4 has score 7 but is excluded by the hard gate: evidence, site permissions, environmental review and professional feasibility have not been established. The example prioritizes archival evidence, not physical intervention. The lower-ranked q3 remains in the candidate set; an apparent negative analogue does not prove absence of minerals.

An ObservationRequest must pin site, feature, spatial support, method, expected evidence type, resource cap and observation revision. A real field request also requires access, environmental and safety checks, appropriate professional review and independent authorization. The simulated service in this lab only returns fictional archive values.

## 7. Feedback branches and residual attribution

| Alternative feedback for q1 | Coverage | C residual against L | Next step |
|---|---:|---:|---|
| C=8 | 1 | 0 | qualify analogue use; retain independent outcome unknown |
| C=1 | 1 | -7 | verify measurement, representation and alternative analogues |
| acquisition failed | 2/3 | undefined | record MISSING; consider alternate evidence source |

These are independent counterfactual branches, not successive field events. Both successful observations increase coverage by 1/3. The surprising observation may be more informative than the compatible one. A zero residual does not prove mineralization. The deviation may arise from acquisition, spatial misalignment, metric encoding, wrong analogue, geological heterogeneity or a genuinely novel experience. Attribution remains unresolved until independent evidence is available.

## 8. Executable Python reference

Save the following block as `ex004.py` and run `python ex004.py` (Python 3, standard library only).

```python
from math import sqrt, isclose
from statistics import mean
H = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
Q = {'q1':(2,3,None),'q2':(2,None,8),'q3':(8,7,None)}
groups = {'L':[h for h in H if h[0]<5], 'R':[h for h in H if h[0]>=5]}
ccc = {k: (tuple(map(mean,zip(*v))), tuple((min(a),max(a)) for a in zip(*v))) for k,v in groups.items()}
def distance(q, center):
    ds = [(x-y)**2 for x,y in zip(q,center) if x is not None]
    return (sqrt(sum(ds)/len(ds)) if ds else None, len(ds)/3)
def localize(q):
    rows = [(k,*distance(q,c[0])) for k,c in ccc.items()]
    return sorted(rows,key=lambda r:(r[1] is None,r[1] or 0,r[0]))
def residual(q,k):
    return tuple(None if x is None else x-lo if x<lo else x-hi if x>hi else 0 for x,(lo,hi) in zip(q,ccc[k][1]))
def qualify(q,k):
    r=residual(q,k)
    if any(x not in (None,0) for x in r): return 'DISQUALIFIED'
    if None in r: return 'INSUFFICIENT_EVIDENCE'
    return 'QUALIFIED'
D=[('d1',7,2,True),('d2',6,2,True),('d3',3,1,True),('d4',10,3,False),('d5',3,1,True)]
def select(budget):
    eligible=[d for d in D if d[3] and d[2]<=budget and d[1]>d[2]]
    return min(eligible,key=lambda d:(-(d[1]-d[2]),d[0]))[0] if eligible else None
def simulated_observe(direction,authorized,value):
    if direction!='d1' or not authorized: raise PermissionError('not authorized')
    return (2,3,value), 'MISSING' if value is None else 'OBSERVED'
for site,q in Q.items():
    print(site,localize(q))
assert [localize(q)[0][0] for q in Q.values()]==['L','L','R']
assert isclose(localize(Q['q1'])[0][1],1/3)
assert isclose(localize(Q['q1'])[1][1],sqrt(530/18))
assert distance((None,None,None),ccc['L'][0])==(None,0)
assert select(3)=='d1' and select(1)=='d3' and select(0) is None
try:
    simulated_observe('d1',False,8)
except PermissionError: pass
else: raise AssertionError('authorization bypass')
for value,expected,status in [(8,0,'QUALIFIED'),(1,-7,'DISQUALIFIED'),(None,None,'INSUFFICIENT_EVIDENCE')]:
    q,state=simulated_observe('d1',True,value)
    assert residual(q,'L')[2]==expected
    assert qualify(q,'L')==status
    print(value,state,residual(q,'L'),status)
print('Reference assertions passed')
```

## 9. SQL reference experiment

The following standalone SQLite-compatible query demonstrates data-local aggregation and candidate comparison. It uses squared RMS for ranking to avoid requiring a square-root extension. It is not a full SI-SQL implementation.

```sql
WITH h(a,b,c) AS (VALUES (2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)),
q(id,a,b,c) AS (VALUES ('q1',2,3,NULL),('q2',2,NULL,8),('q3',8,7,NULL)),
g AS (SELECT CASE WHEN a<5 THEN 'L' ELSE 'R' END AS scope,
 AVG(a) AS ma,AVG(b) AS mb,AVG(c) AS mc,COUNT(*) AS n FROM h GROUP BY 1),
s AS (SELECT id,scope,n,
 (a IS NOT NULL)+(b IS NOT NULL)+(c IS NOT NULL) AS k,
 COALESCE((a-ma)*(a-ma),0)+COALESCE((b-mb)*(b-mb),0)+COALESCE((c-mc)*(c-mc),0) AS ss
 FROM q CROSS JOIN g)
SELECT id,scope,n,k/3.0 AS coverage,ss/NULLIF(k,0) AS squared_rms
FROM s ORDER BY id, squared_rms IS NULL, squared_rms,scope;
```

NULL is used solely for this restricted numeric fixture; a production schema MUST carry explicit observation states. SQL and Python should agree on all six comparisons. No performance superiority follows from this query.

## 10. SI-SQL calling path and evidence contracts

The following is a logical calling path, not executable SQL signatures. Use SPEC-008 for canonical requests and SPEC-009 for execution envelopes.

```text
Historical snapshot -> SI_METRIC_ENCODE -> SI_BUILD_DIFF_TREE -> SI_CCC
New site revision -> SI_METRIC_ENCODE -> SI_LOCALIZE
  -> SI_CCC (forward) / SI_INVERSE_CCC -> SI_QUALIFY
  -> SI_RESIDUAL -> SI_NEXT_OBSERVATION -> SI_QUALIFY
  -> independent authorization -> observation service -> new revision
  -> SI_LOCALIZE / SI_RESIDUAL -> SI_EXPLAIN
  -> optional SI_UPDATE_TREE proposal -> validation -> controlled activation
```

Every result pins the data snapshot, perspective, metric, tree and CCC revisions, policy, execution record and evidence IDs. A proposed direction is not an execution record. A failed acquisition creates a new revision without fabricating a measurement. An LLM may propose the path and explain results, but must not invent assay evidence or silently modify the feature definition.

Example residual object (illustrative projection, not replacement for SPEC-005):

```json
{"id":"r-q1-C-1","observation_ref":"q1@1","ccc_ref":"L@1","perspective_ref":"P1@1","metric_ref":"M1@1","types":["MISSING","COVERAGE"],"feature":"C","observation_state":"UNKNOWN","expected_interval":[8,9],"signed_residual":null,"coverage":0.6666666667,"attribution":"UNRESOLVED","evidence_refs":["q1@1","h1@1","h2@1","h3@1"]}
```

## 11. Growing geological experience and method intelligence

Retain the direction selection trace, actual acquisition cost, acquisition success, new evidence, revised residuals and independently verified outcome when available. A repeated C=1 pattern may motivate a candidate branch or a new geological perspective. It does not automatically justify either. A CDE proposal must specify parent revision, changed membership or metric semantics, evidence, regression checks, held-out evaluation and rollback. External field effects are not undone by structural rollback.

A second perspective might emphasize lithology and structural proximity rather than the three indices. It must have its own versioned encoding, coverage and CCCs. Cross-perspective evidence must be aligned by spatial support and provenance; correlated surveys must not be counted as independent votes. Spatial adjacency and geological similarity are distinct relations. A spatially close site may belong to a different geological unit.

The method-learning object is the observed path from residual to selected survey to outcome, not merely the final site label. Compare archive-first, fixed survey sequence and adaptive observation policies. Preserve failed acquisitions and unselected alternatives; do not infer counterfactual outcomes from unexecuted actions.

## 12. Evaluation and real-data migration

Compare against nearest-neighbor retrieval, fixed observation order and a domain expert checklist using identical available evidence and resource budgets. Evaluate candidate recall, missing-feature detection, false qualification, coverage gain per cost, acquisition failure rate and provenance completeness. For actual prospectivity evaluation use independently verified outcomes, spatially blocked and preferably temporally held-out splits, and report uncertainty and verification bias. Fit normalization, trees and thresholds only on training data. Do not treat adjacent correlated sites as independent test samples. Report false negatives and untested sites separately. A larger real-data experiment requires geological expertise, licensed data where appropriate and lawful field access.

## 13. Acceptance checklist

| ID | Requirement | Reference status |
|---|---|---|
| T01 | Historical partition and membership preserved | inspect fixture |
| T02 | q1 and q2 rank L first | Python assertion |
| T03 | q3 ranks R first | Python assertion |
| T04 | Masked distance matches hand calculation | Python assertion |
| T05 | No comparable features gives undefined distance | Python assertion |
| T06 | Unknown is not zero; missing residual magnitude undefined | Python assertion |
| T07 | C=8 compatible; C=1 yields -7 | Python assertion |
| T08 | Failed acquisition retains missing evidence | Python assertion |
| T09 | Hard gate excludes higher-scoring drilling proposal | Python assertion |
| T10 | Budget changes selection or yields no selection | Python assertion |
| T11 | Unauthorized simulated observation rejected | Python assertion |
| T12 | SQL and Python comparisons agree | cross-check |
| T13 | All derived objects carry revision-pinned provenance | integration pending |
| T14 | Candidate branch requires validation and rollback | integration pending |
| T15 | Real-domain effectiveness and spatial generalization | research pending |

## 14. Relay and conclusion

This lab demonstrates a transferable computational pattern, not a mineral discovery. The same residual and direction interfaces should be reusable in legal evidence and engineering failure analysis without rewriting the core operators. Domain adapters supply semantics, acquisition constraints and qualification policies. The open research question is whether adaptive, evidence-qualified observation produces better decisions per resource unit than conventional workflows.

Related: [RDI overview](../papers/RDI-001-Residual-and-Directional-Intelligence-Overview.md), [direction interfaces](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md), [SI-SQL core](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [MVP acceptance](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md).
