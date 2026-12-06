# EX-002 — Missing Observation and Residual Discovery Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 · Reference laboratory · MVP-0

![Structural residual taxonomy](../figures/Fig-005-Structural-Residual-Taxonomy.png)

## 1. Purpose

This laboratory operationalizes the question **What have I missed?** It extends EX-001 from metric comparison to explicit residual objects. The goal is not to impute a missing value, but to identify what is unresolved, why it matters, and which evidence could resolve it. A residual is relative to a declared comparison contract, not an intrinsic defect of an observation.

Read [EX-001](EX-001-Minimal-Metric-Point-and-CCC-Lab.md), [RDI-005](../papers/RDI-005-Structural-Residual-Discovery-and-Classification.md), and [SPEC-005](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md). Direction generation is deferred to EX-003.

## 2. Historical fixture and frozen perspective

| Evidence ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

Use synthetic, dimensionless, equally weighted features and an identity encoding. Freeze perspective P1@1, metric M1@1, evidence snapshot H@1 and tree T@1. Split on A < 5. The left CCC has intervals A=[2,3], B=[3,4], C=[8,9]; the right CCC has A=[8,9], B=[7,8], C=[2,3]. Global C=[2,9]. Each interval is an empirical envelope, not a probability distribution or universal rule. All three features are applicable and required for the intended complete comparison. No query observation is admitted to H@1 during the experiment.

## 3. Observation revisions and states

| Revision | A | B | C | C state |
|---|---:|---:|---:|---|
| q@1 | 2 | 3 | — | UNKNOWN |
| q@2a | 2 | 3 | 8 | OBSERVED |
| q@2b | 2 | 3 | 1 | OBSERVED |
| q@2c | 2 | 3 | — | MISSING |

The last three are alternative revisions of q@1, not successive measurements of one real event. UNKNOWN means the value is unresolved; MISSING means required acquisition is known not to have supplied it. OBSERVED_ABSENT is an explicit negative observation and is not a numeric zero unless a feature contract defines that encoding. NOT_APPLICABLE requires a justified applicability decision. It cannot be used to hide missing required evidence.

## 4. Two-phase localization

Phase I enumerates both terminal CCCs. Phase II compares their centroids using the jointly comparable mask. For q@1 the mask is (1,1,0), and coverage is 2/3. The left centroid is (7/3,10/3,25/3); the right centroid is (25/3,22/3,7/3).

The masked RMS distances are sqrt(1/9)=0.333333 and sqrt(265/9)=5.426274 respectively. Retain both candidates and their provenance. The left CCC is the leading candidate, not a qualified prediction. The finite enumeration is complete for the declared two-leaf scope only. A budget-limited search would instead be PARTIAL.

For a controlled comparison, freeze the left CCC as the reference for all alternative revisions. A separate re-localization may change the candidate ranking; it must not silently change the reference used to evaluate the original residual.

## 5. Comparison contract

Define the signed interval residual for an observed numeric x and interval [l,u]: r=x-l if x<l; r=x-u if x>u; otherwise r=0. The magnitude is |r|. For unresolved values r is undefined, not zero. An interval match means compatibility with this particular envelope, not proof of membership or causation.

Coverage is comparable eligible weight divided by total eligible weight. With equal weights and all three features required, coverage is the number of observed numeric features divided by three. The reference policy requires coverage 1 for complete comparison; this is a laboratory choice, not a general RDI threshold.

## 6. Residual discovery

| Revision | Coverage | C residual | Discovered residual types |
|---|---:|---:|---|
| q@1 | 2/3 | undefined | MISSING, COVERAGE |
| q@2a | 1 | 0 | none under this contract |
| q@2b | 1 | -7 | DEVIATION |
| q@2c | 2/3 | undefined | MISSING, COVERAGE |

MISSING is the residual category for unresolved required evidence, even when the observation state is UNKNOWN. COVERAGE describes the comparison scope, not a second independent missing measurement. Link both to the same evidence gap; do not double-count their support. q@2b has a magnitude of 7, but significance depends on intended use, uncertainty and costs. A deviation alone is neither a logical CONTRADICTION nor proof of NOVELTY. SEQUENCE requires ordered evidence; this fixture does not provide it. All six categories remain available in the broader SPEC-005 taxonomy.

## 7. Residual object example

The following is a compact illustrative projection of the SPEC-005 object, not a replacement for its full schema.

```json
{
  "residual_ref": "r-q1-C@1",
  "type": "MISSING",
  "observation_ref": "q@1",
  "reference_ccc_ref": "CCC-L@1",
  "perspective_ref": "P1@1",
  "metric_ref": "M1@1",
  "snapshot_ref": "H@1",
  "feature": "C",
  "observation_state": "UNKNOWN",
  "expected_interval": [8, 9],
  "signed_residual": null,
  "coverage": 0.6666666666666666,
  "evidence_refs": ["h1", "h2", "h3", "q@1"],
  "evidence_gap_ref": "gap-q1-C",
  "attribution": "UNRESOLVED",
  "interpretation": "Required evidence not yet available"
}
```

Store coverage residuals at comparison scope and feature residuals at feature scope. Preserve stable identities and immutable revisions; resolving a gap creates a new record linked to the old one, not a destructive overwrite.

## 8. Bidirectional attribution and qualification

For q@1, the immediate gap is on the observation side, but responsibility for the gap is unresolved. For q@2b, possible explanations include measurement error, a mismatched metric representation, an inappropriate candidate CCC, a genuine new experience regime, or combinations of these. The system should preserve these hypotheses without assigning unsupported probabilities.

Forward CCC supplies a conditional expectation C in [8,9] for the left candidate. Inverse CCC can ask which historical conditions are compatible with C=1; neither terminal interval contains it. This result is restricted to the frozen fixture. It does not establish that C=1 is impossible in the world. Qualification for complete comparison remains insufficient for q@1, interval-compatible for q@2a, and incompatible with the frozen C envelope for q@2b. These are local comparison findings, not blanket qualification decisions for every intended use.

A subsequent method may verify acquisition, compare alternative perspectives, re-localize, or propose a CDE update. None is automatically executed here.

## 9. Executable Python reference

Save the following as `ex002.py` and run `python3 ex002.py`. Standard library only. This is a local reference kernel, not a complete SI-SQL implementation.

```python
from math import sqrt, isclose

H = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
L = [h for h in H if h[0] < 5]
R = [h for h in H if h[0] >= 5]

def ccc(rows):
    assert rows
    cols = list(zip(*rows))
    return [(min(c), max(c), sum(c)/len(c)) for c in cols]

def compare(q, ref):
    mask = [i for i,x in enumerate(q) if x is not None]
    coverage = len(mask)/len(ref)
    distance = sqrt(sum((q[i]-ref[i][2])**2 for i in mask)/len(mask)) if mask else None
    return distance, coverage

def discover(q, states, ref):
    assert len(q) == len(states) == len(ref)
    assert all(s in ('OBSERVED','UNKNOWN','MISSING') for s in states)
    assert all((x is not None) == (s == 'OBSERVED') for x,s in zip(q,states))
    _, coverage = compare(q,ref)
    residuals = []
    signed = []
    gaps = []
    for i,(x,s,(lo,hi,_)) in enumerate(zip(q,states,ref)):
        feature = 'ABC'[i]
        if s != 'OBSERVED':
            signed.append(None)
            gaps.append(feature)
            residuals.append(('MISSING',feature,None))
            continue
        r = x-lo if x < lo else x-hi if x > hi else 0
        signed.append(r)
        if r != 0:
            residuals.append(('DEVIATION',feature,r))
    if coverage < 1:
        residuals.append(('COVERAGE',tuple(gaps),1-coverage))
    return coverage, signed, residuals

left,right = ccc(L),ccc(R)
q = (2,3,None)
d1,c1 = compare(q,left)
d2,c2 = compare(q,right)
assert isclose(d1,1/3) and isclose(d2,sqrt(265/9))
assert isclose(c1,2/3) and c1 == c2
assert d1 < d2
cases = [
    ('q@1',q,('OBSERVED','OBSERVED','UNKNOWN')),
    ('q@2a',(2,3,8),('OBSERVED',)*3),
    ('q@2b',(2,3,1),('OBSERVED',)*3),
    ('q@2c',q,('OBSERVED','OBSERVED','MISSING')),
]
results = [discover(values,states,left) for _,values,states in cases]
assert results[0][1] == [0,0,None]
assert [r[0] for r in results[0][2]] == ['MISSING','COVERAGE']
assert results[1] == (1,[0,0,0],[])
assert results[2] == (1,[0,0,-7],[('DEVIATION','C',-7)])
assert results[3] == results[0]
assert compare((None,None,None),left) == (None,0)
assert len(H) == 6 and left[2][:2] == (8,9)
for (name,_,_),result in zip(cases,results):
    print(name,result)
print('Reference assertions passed')
```

The restricted kernel intentionally rejects OBSERVED_ABSENT and NOT_APPLICABLE rather than silently assigning numeric meanings. Full implementation must support their feature-specific semantics under SPEC-001 and SPEC-002.

## 10. SQL reference experiment

The following portable-style SQL demonstrates explicit NULL handling for C. It uses the frozen left envelope; it does not implement the full residual registry.

```sql
WITH history(a,b,c) AS (
 VALUES (2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)
), bounds AS (
 SELECT MIN(c) AS lo, MAX(c) AS hi FROM history WHERE a < 5
), observations(id,c,state) AS (
 VALUES ('q@1',NULL,'UNKNOWN'),('q@2a',8,'OBSERVED'),
        ('q@2b',1,'OBSERVED'),('q@2c',NULL,'MISSING')
)
SELECT id,state,lo,hi,
 CASE WHEN state <> 'OBSERVED' THEN NULL
      WHEN c < lo THEN c-lo WHEN c > hi THEN c-hi ELSE 0 END AS signed_residual,
 CASE WHEN state <> 'OBSERVED' THEN 'MISSING'
      WHEN c < lo OR c > hi THEN 'DEVIATION' ELSE 'COMPATIBLE' END AS finding,
 CASE WHEN state = 'OBSERVED' THEN 1.0 ELSE 2.0/3.0 END AS coverage
FROM observations CROSS JOIN bounds ORDER BY id;
```

Do not use COALESCE(c,0). In a production adapter, validate state/value consistency, evidence access, applicability, and revision pins before calculation. The logical SI-SQL calling path is SI_METRIC_ENCODE → SI_LOCALIZE → SI_QUALIFY → SI_RESIDUAL → SI_EXPLAIN. Qualification may be insufficient and still permit diagnostic residual discovery; it must not silently authorize action. Use SPEC-008 for canonical signatures.

## 11. Acceptance matrix

| ID | Required result |
|---|---|
| T01 | Six historical records remain unchanged |
| T02 | Left C envelope [8,9] and right [2,3] |
| T03 | q@1 coverage 2/3 and correct candidate ordering |
| T04 | UNKNOWN C produces undefined signed residual |
| T05 | MISSING C produces a missing-evidence residual |
| T06 | q@2a produces zero deviation and full coverage |
| T07 | q@2b produces signed residual -7 |
| T08 | Missing and coverage residuals share a gap reference |
| T09 | All-unknown comparison returns no distance |
| T10 | No automatic causal, novelty or branching conclusion |
| T11 | Revisions and reference snapshot remain traceable |
| T12 | SQL and Python agree on C residual and coverage |

The reference kernels test numerical behavior. T08, T10 and T11 additionally require object-level and integration tests; successful kernel execution alone does not certify them.

## 12. Extensions and next laboratory

Repeat the experiment with a missing A feature, a missing B feature, unequal weights, a different applicability policy, and a noisy C measurement. Compare a global-only baseline with the local CCC approach; report coverage and false missing alerts separately from deviation detection. For a larger experiment, mask known held-out values under a declared sampling policy and evaluate against independently defined required-feature labels. Do not use held-out values during localization or CCC construction.

The next laboratory, [EX-003](EX-003-Residual-to-Direction-Transformation-Lab.md), transforms these residuals into candidate observation, action, re-localization and evolution directions. The present lab does not rank or authorize them.

**Research boundary:** All observations are synthetic. This laboratory demonstrates a deterministic residual computation contract, not real-world predictive accuracy, causal discovery, or autonomous intelligence growth.
