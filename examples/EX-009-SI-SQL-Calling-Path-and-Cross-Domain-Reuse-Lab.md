# EX-009 — SI-SQL Calling Path and Cross-Domain Reuse Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Executable reference experiment; integration and transfer hypotheses remain open.

![SI-SQL hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## 1. Purpose

This lab connects the application track of RDI to its computing-infrastructure track. It tests whether a single executable calling-path skeleton can operate over geological, legal-evidence, and engineering observation adapters without changing its structural arithmetic. It also distinguishes operator reuse, calling-path reuse, and qualified method transfer. The latter requires target-domain evidence and cannot be established by identical synthetic numerical inputs.

Read EX-001 through EX-008, SPEC-008 (SI-SQL API), SPEC-009 (execution contracts), and SPEC-010 (MVP acceptance) before integrating this lab.

## 2. Shared calling path

```text
Domain evidence + registered adapter + pinned context
  -> SI_METRIC_ENCODE
  -> SI_BUILD_DIFF_TREE / SI_CCC (historical preparation)
  -> SI_LOCALIZE (using SI_DISTANCE)
  -> SI_RESIDUAL
  -> SI_QUALIFY
  -> SI_NEXT_OBSERVATION / SI_NEXT_ACTION
  -> independent authorization and bounded execution
  -> feedback observation revision
  -> re-localization and residual comparison
  -> SI_EXPLAIN and method-experience record
  -> optional SI_UPDATE_TREE proposal, separately qualified
```

SI_INVERSE_CCC and SI_COMPARE_PERSPECTIVES are available branches in the full specification, not mandatory steps in this single-perspective experiment. The reference program implements a subset of these semantics through ordinary Python and SQLite; it does not claim to implement the thirteen normative operators or their complete signatures.

## 3. Domain adapters and controlled experiment

| Feature | Geometrics | Legal evidence | Engineering |
|---|---|---|---|
| A | Alteration index | Obligation evidence index | Temperature index |
| B | Geochemical index | Dispatch evidence index | Vibration index |
| C | Geophysical index | Receipt evidence index | Current index |
| Observation direction | Retrieve survey record | Retrieve permitted receipt record | Retrieve archived current record |

All indices are synthetic dimensionless values. The engineering adapter is a deliberately reduced three-feature profile, not the four-dimensional diagnostic model of EX-006. Each adapter has its own semantic namespace, policy revision, and evidence scope. Identical numbers do not imply identical meanings. No geological prediction, legal finding, or equipment diagnosis follows from this exercise.

The shared historical matrix is `(2,3,8), (2,4,8), (3,3,9), (8,7,2), (9,7,3), (8,8,2)`. Split on A < 5. The left CCC has mean `(7/3,10/3,25/3)` and C range [8,9]; the right CCC has mean `(25/3,22/3,7/3)` and C range [2,3]. Query `(2,3,UNKNOWN)` gives left distance 1/3 and coverage 2/3. The right distance is sqrt( ( (19/3)^2 + (13/3)^2 ) / 2 ) = sqrt(265)/3, approximately 5.4263.

## 4. Computing contracts and qualification

For jointly observed dimensions J, use equal-weight masked RMS distance `sqrt(sum((q[j]-mean[j])**2 for j in J)/len(J))`. Coverage is `len(J)/3`. No comparable dimensions means undefined distance, not zero. This pair-dependent dissimilarity is not assumed to satisfy metric-tree pruning bounds. Use exhaustive candidate comparison here.

Signed interval residual is x-lower below the interval, x-upper above it, and zero inside it. Unknown has no numeric residual. Emit MISSING and COVERAGE for the initial query. Preserve the original reference CCC when comparing feedback, while allowing a separately recorded new localization.

Domain qualification must precede ranking. A candidate with a prohibited action is ineligible regardless of score. The toy observation direction has benefit 6 and cost 2; re-localization has benefit 2 and cost 1. These are illustrative policy inputs, not learned utilities or probabilities. An independent authorization check precedes any evidence retrieval. The lab performs only simulated, read-only retrieval.

## 5. Calling path as an explicit method object

```json
{
  "method_ref": "rdi:method:retrieve-missing-feature@1",
  "perspective_ref": "domain-specific@1",
  "required_capabilities": ["localize", "residual", "qualify", "observe"],
  "preconditions": ["registered adapter", "pinned historical snapshot"],
  "branches": {
    "missing": "qualify observation direction",
    "compatible": "retain compatibility evidence",
    "deviation": "investigate attribution and re-localize",
    "no_record": "retain missing state and reconsider source"
  },
  "activation": "target-domain qualification required"
}
```

The method object is a reusable template, not a record of actual execution. An execution record must separately capture actual operators, versions, parameters, evidence references, outcomes and resource usage. A proposed LLM calling path is not proof that the path ran. Do not require private model reasoning as evidence.

## 6. Executable reference implementation

Save the following block as `ex009.py` and run with Python 3. No third-party packages are required. SQLite performs historical aggregation locally; Python handles orchestration and reference comparison. All evidence is synthetic and the database is in memory.

```python
import sqlite3
from math import sqrt, isclose
from statistics import mean

H = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
ADAPTERS = {
    'geo': ('survey_record', 'geo@1'),
    'legal': ('receipt_record', 'legal@1'),
    'engineering': ('current_record', 'engineering@1'),
}
db = sqlite3.connect(':memory:')
db.execute('CREATE TABLE history(domain TEXT,a REAL,b REAL,c REAL)')
db.executemany('INSERT INTO history VALUES (?,?,?,?)',
               [(d,*h) for d in ADAPTERS for h in H])
SQL = '''SELECT CASE WHEN a<5 THEN 'L' ELSE 'R' END AS g,
         AVG(a),AVG(b),AVG(c),MIN(c),MAX(c),COUNT(*)
         FROM history WHERE domain=? GROUP BY g ORDER BY g'''

def profiles(domain):
    return {g:(tuple(m),lo,hi,n) for g,*m,lo,hi,n
            in db.execute(SQL,(domain,))}

def distance(q,m):
    terms=[(x-y)**2 for x,y in zip(q,m) if x is not None]
    return (sqrt(mean(terms)) if terms else None,len(terms)/3)

def residual(x,lo,hi):
    return None if x is None else x-lo if x<lo else x-hi if x>hi else 0

def run(domain, feedback, budget=2, authorized=True):
    source,policy=ADAPTERS[domain]
    p=profiles(domain)
    q=(2,3,None)
    ranked=sorted((distance(q,v[0])[0],g) for g,v in p.items())
    dist,g=ranked[0]
    m,lo,hi,n=p[g]
    assert g=='L' and n==3 and isclose(dist,1/3)
    trace=[('localize',g),('residual',('MISSING','COVERAGE'))]
    # Domain policy allows the named read-only source, not forced imputation.
    options=[(source,6,2,True),('relocalize',2,1,True),
             ('force_expected_value',10,1,False)]
    eligible=sorted((-(b-k),name,k) for name,b,k,ok in options
                    if ok and k<=budget and b>k)
    chosen=eligible[0][1] if eligible else None
    trace.append(('select',chosen))
    if chosen!=source or not authorized:
        return dict(domain=domain,policy=policy,chosen=chosen,
                    executed=False,coverage=2/3,residual=None,trace=trace)
    # Simulated source response; None means no record, not observed absence.
    q2=(2,3,feedback)
    r=residual(feedback,lo,hi)
    cov=distance(q2,m)[1]
    outcome='UNRESOLVED' if r is None else 'COMPATIBLE' if r==0 else 'CHALLENGED'
    trace.extend([('retrieve',source),('feedback',outcome)])
    return dict(domain=domain,policy=policy,chosen=chosen,executed=True,
                coverage=cov,residual=r,outcome=outcome,trace=trace)

for domain in ADAPTERS:
    p=profiles(domain)
    for g,subset in [('L',H[:3]),('R',H[3:])]:
        assert all(isclose(x,y) for x,y in zip(p[g][0],map(mean,zip(*subset))))
    assert isclose(distance((2,3,None),p['R'][0])[0],sqrt(265)/3)
    for value,expected,cov in [(8,0,1),(1,-7,1),(None,None,2/3),(0,-8,1)]:
        r=run(domain,value)
        assert r['executed'] and r['residual']==expected and isclose(r['coverage'],cov)
        print(domain,value,r['outcome'],r['coverage'],r['residual'])
    assert not run(domain,8,authorized=False)['executed']
    assert run(domain,8,budget=1)['chosen']=='relocalize'
    assert run(domain,8,budget=0)['chosen'] is None
assert distance((None,None,None),(1,2,3))==(None,0)
print('All reference assertions passed.')
```

## 7. Expected results

Each of the three adapters produces the same structural results under the controlled numerical fixture.

| Feedback C | Coverage | Signed residual | Outcome |
|---|---:|---:|---|
| 8 | 1 | 0 | COMPATIBLE |
| 1 | 1 | -7 | CHALLENGED |
| No record | 2/3 | Undefined | UNRESOLVED |
| 0 | 1 | -8 | CHALLENGED |

A challenged observation can be informative even when it increases the residual. Compatibility is not full qualification. The authorization-denied branch preserves the original observation. Budget one selects re-localization but the toy runner does not execute that branch; budget zero selects nothing. This explicit limitation prevents a selection trace from being mistaken for execution evidence.

## 8. Reuse versus transfer

The experiment shares one function `run`, one distance function, one residual function, and one SQL aggregation template across three adapters. The adapter supplies source identity and policy identity. This is a controlled demonstration of code and calling-path reuse, not a proof of domain generality. A production adapter must additionally implement unit conversion, evidence validation, scope and temporal checks, domain-specific qualification and authorization. Merely changing labels is insufficient.

A target-domain method transfer should register a candidate method revision, establish feature and capability mappings, test applicability on independent target evidence, compare against target baselines, record counterexamples, and activate only after qualification. Retain the source method revision and permit rollback. A method may be reused structurally while its scoring policy, observation order or stopping conditions must be adapted.

## 9. Data-local computation experiment

The SQL aggregation returns two profile rows per domain rather than six raw historical rows. This is a row-count illustration, not a measured bandwidth or latency improvement. The in-memory database does not establish network locality or distributed scalability. A follow-on experiment should compare equivalent application-side aggregation and database-side aggregation on the same snapshot, measure serialized bytes, execution time, peak memory and query plans, and report repeated trials. Preserve counts, bounds, and sufficient statistics when merging partitions; means alone are not sufficient without counts. Tree mergeability remains a separate question.

## 10. Method learning and feedback

Store context, residual type, eligible and rejected directions, chosen method revision, authorization result, actual execution trace, new evidence, cost and outcome. Organize these records by task and capability signatures in a differential tree. Candidate CCCs over successful calling paths can suggest reusable methods. Include failed paths and unresolved observations to avoid survivorship bias. Counterexamples may trigger CDE proposals, but never automatic activation. Distinguish a new observation revision from a method revision and a perspective revision.

## 11. Baselines and evaluation

Compare against a domain-specific hard-coded workflow, a fixed query order, nearest historical observation without CCC, and a shared operator implementation without adaptive branching. Measure structural agreement, candidate recall, residual correctness, authorized task completion, evidence coverage gain, cost, adapter effort and target-domain regression. Report shared code and domain-specific code separately; identical fixture outputs are not independent evidence of transfer effectiveness. Use held-out target cases and temporal or spatial splits where appropriate. No performance or application-effectiveness claim is made here.

## 12. Acceptance checklist

| ID | Criterion | Status |
|---|---|---|
| A01 | Same runner used by all three adapters | Reference checked |
| A02 | SQL profile means agree with Python | Reference checked |
| A03 | Masked distance and coverage correct | Reference checked |
| A04 | Unknown distance remains undefined | Reference checked |
| A05 | Compatible feedback gives zero residual | Reference checked |
| A06 | Deviating feedback gives -7 | Reference checked |
| A07 | No record remains unresolved | Reference checked |
| A08 | Observed zero differs from missing | Reference checked |
| A09 | Disallowed imputation cannot win | Reference checked by selected outcomes |
| A10 | Authorization denial prevents retrieval | Reference checked |
| A11 | Budget constraints affect selection | Reference checked |
| A12 | Full thirteen-operator contracts and provenance | Pending integration |
| A13 | Real target-domain qualification and transfer | Pending research |
| A14 | Data-local performance comparison | Pending benchmark |
| A15 | Method revision activation and rollback | Pending integration |
| A16 | Independent cross-domain acceptance under SPEC-010 | Pending integration |

## 13. Research relay

The central hypothesis is that a reusable structural computing vocabulary can support reusable calling paths without erasing domain semantics. Test where that abstraction fails: heterogeneous feature types, incompatible evidence scopes, domain-specific constraints, different observation costs, and non-equivalent success criteria. Relate these experiments to IBMT, DGML-IFL, LMSI and GRMI. RDI and MI-SESI may jointly reveal stable computing primitives for future SIDC, but this lab does not establish SIDC as an implemented system.

## 14. Related repository assets

- [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md)
- [EX-007](EX-007-SQL-Discovery-and-Next-Query-Lab.md)
- [EX-008](EX-008-Multi-Perspective-Active-Observation-Lab.md)
- [EX-010](EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md) (next lab)

**Design principle:** Reuse the computing contract, transfer the calling path as a candidate method, and qualify its effectiveness anew in the target domain.
