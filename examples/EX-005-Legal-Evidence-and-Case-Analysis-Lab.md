# EX-005 — Legal Evidence and Case Analysis Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Synthetic reference experiment; not legal advice or a validated legal decision system.

## 1. Purpose

This lab transfers the minimal RDI loop of EX-001–003 into legal evidence review. Unlike mineral exploration (EX-004), legal analysis involves normative rules, disputed facts, procedural constraints, and evidence whose admissibility and reliability may differ. The shared computation is structural comparison, not a shared domain interpretation.

The lab asks: What evidence have I missed? What should I investigate next? What should the system learn about its own evidence-review methods?

![Cross-domain RDI applications](../figures/Fig-013-Cross-Domain-RDI-Applications.png)

## 2. Scope and domain adapter

Consider a fictional dispute over delivery under a commercial contract. The task is to identify gaps in a case file, not to determine liability. No actual jurisdiction, statute, precedent, or party is represented. All records and scores are synthetic.

Perspective `delivery-review@1` defines three normalized evidence-support features on a 0–10 scale:

| Feature | Meaning | Example source |
|---|---|---|
| A | Support for existence and scope of a delivery obligation | Contract and amendments |
| B | Support for timely dispatch | Dispatch records |
| C | Support for receipt by the intended recipient | Acknowledgment or independently authenticated receipt |

These scores are stipulated inputs, not probabilities, legal burdens of proof, or automatically extracted facts. A real adapter must preserve underlying documents, competing interpretations, source reliability, time, jurisdiction, applicable rule version, privilege, and access restrictions. A score of zero is an observed assessment, not missing evidence.

## 3. Historical experience fixture

| Case | A | B | C | Review pattern |
|---|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | L |
| h2 | 2 | 4 | 8 | L |
| h3 | 3 | 3 | 9 | L |
| h4 | 8 | 7 | 2 | R |
| h5 | 9 | 7 | 3 | R |
| h6 | 8 | 8 | 2 | R |

The same numerical fixture as EX-001 is deliberately reused to isolate domain adaptation from core computation. L and R are evidence-review patterns, not verdicts. Historical cases must be frozen before evaluation; the new case must not enter its own reference CCC.

## 4. Differential organization and CCC

Use the reference partition A < 5 versus A >= 5. This artificial split has no legal significance.

| Scope | A range | B range | C range | Count |
|---|---|---|---|---:|
| Global | [2,9] | [3,8] | [2,9] | 6 |
| L | [2,3] | [3,4] | [8,9] | 3 |
| R | [8,9] | [7,8] | [2,3] | 3 |

Each CCC retains member IDs and feature semantics. Marginal intervals do not establish joint feasibility, legal rules, or causal relationships.

## 5. Partial case localization

New case q@1 = (2,3,UNKNOWN). Use equal-weight masked RMS distance to local CCC mean vectors, with coverage equal to comparable feature count divided by three. The distances to L and R are approximately 0.3333 and 5.4263; coverage is 2/3. Both candidates remain in the search record. L is the closer candidate, not a legally qualified precedent.

Forward CCC evaluation suggests examining receipt evidence C, whose historical interval in L is [8,9]. Inverse evaluation asks which candidate contexts could support a given receipt assessment; it does not infer a unique factual history. The legal adapter must independently check relevance, rule applicability, authenticity and permitted use before relying on any evidence.

## 6. Residual discovery

| Branch | C state/value | Coverage | Signed interval residual | Interpretation |
|---|---|---:|---:|---|
| q@1 | UNKNOWN | 2/3 | undefined | Missing and coverage residuals |
| q@2a | OBSERVED 8 | 1 | 0 | Compatible with reference interval |
| q@2b | OBSERVED 1 | 1 | -7 | Deviation requiring investigation |
| q@2c | MISSING | 2/3 | undefined | Acquisition failed |

Branches are alternative revisions, not consecutive events. The signed interval residual is x minus its projection onto the interval. Missing values never enter arithmetic. A compatible score does not establish delivery or liability. A low score does not establish non-delivery.

Additional structural residuals require separate typed evidence. For example, a dispatch record dated after an asserted receipt may generate a SEQUENCE residual only after timezone, event identity and date semantics are checked. Two incompatible receipt statements generate a candidate CONTRADICTION, not an automatic finding of dishonesty. A new delivery mechanism may suggest NOVELTY, subject to search completeness and representation review.

## 7. Evidence qualification and direction

The synthetic policy permits internal review of authorized records, but prohibits alteration of evidence, unauthorized access, and automated legal conclusions. Candidate directions for q@1:

| ID | Family | Proposal | Benefit | Cost | Hard gate |
|---|---|---|---:|---:|---|
| d1 | OBSERVE | Review authorized receipt records | 7 | 2 | pass |
| d2 | RE_LOCALIZE | Compare other review patterns | 3 | 1 | pass |
| d3 | ACT | Declare liability from similarity | 10 | 1 | fail |
| d4 | OBSERVE | Access restricted third-party records without permission | 9 | 1 | fail |

Rank only eligible candidates within budget by benefit minus cost, breaking ties by ID. At budget 2, d1 wins; at budget 1, d2 wins; at budget 0, abstain. Scores are illustrative policy inputs, not estimated litigation outcomes. Selection is not authorization. Actual acquisition requires independent permission, purpose limitation and applicable professional review.

For q@2b, propose independent verification, alternative localization and investigation of the representation or CCC. Do not alter evidence to match historical patterns. For q@2c, consider another lawful source. For q@2a, close only the scoped comparison, not the case.

## 8. Evidence object example

```json
{
  "residual_id": "r-q1-C@1",
  "observation_ref": "q@1",
  "ccc_ref": "L@1",
  "perspective_ref": "delivery-review@1",
  "feature": "C",
  "observation_state": "UNKNOWN",
  "types": ["MISSING", "COVERAGE"],
  "expected_interval": [8, 9],
  "signed_residual": null,
  "coverage": 0.6666666666666666,
  "evidence_refs": ["q@1:file-index", "h1", "h2", "h3"],
  "attribution": "UNRESOLVED",
  "intended_use": "evidence-review guidance only"
}
```

This is a compact illustrative projection, not a complete SPEC-005 serialization. Production references must resolve to immutable revisions and authorized evidence snapshots.

## 9. Executable Python reference

The following standard-library program checks the numerical core and a minimal policy gate. It does not implement a legal reasoning engine or the complete SI-SQL contract.

```python
from math import sqrt, isclose
from statistics import mean

history = [(2,3,8),(2,4,8),(3,3,9),
           (8,7,2),(9,7,3),(8,8,2)]
groups = {'L': [p for p in history if p[0] < 5],
          'R': [p for p in history if p[0] >= 5]}
centers = {k: tuple(map(mean, zip(*v))) for k,v in groups.items()}

def distance(q, center):
    terms = [(a-b)**2 for a,b in zip(q,center) if a is not None]
    return (sqrt(sum(terms)/len(terms)) if terms else None,
            len(terms)/len(q))

def residual(c, state):
    if state in ('UNKNOWN','MISSING'):
        assert c is None
        return None, ('MISSING','COVERAGE')
    assert state == 'OBSERVED' and c is not None
    r = c - min(9,max(8,c))
    return r, ('DEVIATION',) if r else ()

q = (2,3,None)
assert isclose(distance(q,centers['L'])[0], 1/3)
assert isclose(distance(q,centers['R'])[0], sqrt(265/9))
assert distance(q,centers['L'])[1] == 2/3
assert distance((None,None,None),centers['L']) == (None,0)
assert residual(None,'UNKNOWN') == (None,('MISSING','COVERAGE'))
assert residual(None,'MISSING') == (None,('MISSING','COVERAGE'))
assert residual(8,'OBSERVED') == (0,())
assert residual(1,'OBSERVED') == (-7,('DEVIATION',))
assert residual(0,'OBSERVED') == (-8,('DEVIATION',))

# ID, benefit, cost, policy eligibility
options = [('d1',7,2,True),('d2',3,1,True),
           ('d3',10,1,False),('d4',9,1,False)]
def select(budget):
    eligible = [d for d in options if d[3] and d[2]<=budget and d[1]>d[2]]
    return min(eligible,key=lambda d:(-(d[1]-d[2]),d[0]))[0] if eligible else None
assert [select(b) for b in (0,1,2)] == [None,'d2','d1']

def simulate_review(direction, authorized, outcome):
    if not authorized or direction != 'd1':
        raise PermissionError('No scoped authorization')
    return outcome  # synthetic feedback, no external action
try:
    simulate_review('d1',False,8)
except PermissionError:
    pass
else:
    raise AssertionError('Unauthorized execution')
assert simulate_review('d1',True,8) == 8
assert simulate_review('d1',True,1) == 1
assert simulate_review('d1',True,None) is None
print('Python reference assertions passed')
```

## 10. SQL reference experiment

SQLite-compatible SQL demonstrates the same interval residual and ranking semantics. NULL represents absent numeric payload only; the state column preserves the reason.

```sql
WITH observations(id,c,state) AS (
 VALUES ('q@1',NULL,'UNKNOWN'),('q@2a',8,'OBSERVED'),
        ('q@2b',1,'OBSERVED'),('q@2c',NULL,'MISSING')
)
SELECT id, CASE WHEN state='OBSERVED' THEN 1.0 ELSE 2.0/3 END AS coverage,
 CASE WHEN state<>'OBSERVED' THEN NULL
      WHEN c<8 THEN c-8 WHEN c>9 THEN c-9 ELSE 0 END AS residual
FROM observations ORDER BY id;
```

```sql
WITH directions(id,benefit,cost,eligible) AS (
 VALUES ('d1',7,2,1),('d2',3,1,1),('d3',10,1,0),('d4',9,1,0)
)
SELECT id FROM directions
WHERE eligible=1 AND cost<=2 AND benefit>cost
ORDER BY benefit-cost DESC,id LIMIT 1;
```

Expected ranking result: d1. These queries illustrate data-local arithmetic and selection; they do not establish a performance advantage.

## 11. SI-SQL calling path and domain reuse

| Operator | Domain-independent responsibility | Legal adapter responsibility |
|---|---|---|
| SI_METRIC_ENCODE | Typed feature representation | Evidence rubric and provenance |
| SI_BUILD_DIFF_TREE / SI_CCC | Organization and commonality | Scope and case comparability |
| SI_LOCALIZE | Candidate discovery | Jurisdiction and rule filters |
| SI_INVERSE_CCC / SI_QUALIFY | Candidate conditions and qualification | Legal relevance and evidence policy |
| SI_RESIDUAL | Structured differences | Meaning of evidence gaps |
| SI_NEXT_OBSERVATION / SI_NEXT_ACTION | Direction proposals | Lawful acquisition and review constraints |
| SI_EXPLAIN | Traceable explanation | Privilege-aware disclosure |

Use the signatures and envelopes in SPEC-008, not new domain-specific core operators. SI_DISTANCE supports comparison, SI_COMPARE_PERSPECTIVES supports explicit bridges, and SI_UPDATE_TREE proposes versioned updates. External actions and version activation remain in the control plane. An LLM may propose a typed calling path but cannot fabricate citations, facts or authorization.

## 12. Feedback and growing intelligence

Store actual acquisition outcome, source revision, cost, selected and rejected directions, qualification policy, and remaining residuals. An unexpected receipt assessment may reveal a weak rubric, inappropriate localization, a changed delivery practice, or a deficient historical structure. Preserve competing explanations until investigated. A proposed CDE branch requires evidence, regression checks, independent activation and rollback capability. External disclosure cannot be undone by structural rollback.

Repeated review trajectories may support differential organization and CCC over methods: which lawful evidence source is useful in which context, which checks prevent errors, and which calling paths transfer. This is a research hypothesis, not demonstrated autonomous method learning.

## 13. Evaluation and acceptance

Compare against a fixed evidence checklist, exhaustive candidate comparison and a simple nearest-case baseline. Use independently annotated evidence gaps, held-out cases, time-aware splits, and jurisdiction-specific evaluation. Report gap precision/recall, candidate recall, false qualification, unauthorized action rate, review cost, and abstention. Do not treat case outcomes as ground truth for evidence admissibility. Real evaluation requires authorized, appropriately protected data and qualified legal review.

| ID | Acceptance test | Expected result |
|---|---|---|
| T01 | Partition membership | 3 + 3, no duplication |
| T02 | CCC intervals | Match section 4 |
| T03 | Masked distance | L closer, coverage 2/3 |
| T04 | All features unknown | Undefined distance |
| T05 | Unknown versus zero | Distinct residual semantics |
| T06 | Compatible receipt | Zero interval residual only |
| T07 | Deviating receipt | -7, attribution unresolved |
| T08 | Failed acquisition | Missing and coverage retained |
| T09 | Budget 0/1/2 | None/d2/d1 |
| T10 | High-score prohibited direction | Never selected |
| T11 | Unauthorized execution | Rejected |
| T12 | Feedback alternatives | Three branches preserved |
| T13 | Jurisdiction/rule mismatch | No legal qualification |
| T14 | Privileged evidence access | Denied without authority |
| T15 | Evolution proposal | No automatic activation |

T01–T12 are reference-level targets, with numerical and policy assertions covering a subset; T13–T15 require integrated services. Passing the reference code does not imply full conformance.

## 14. Related specifications and limitations

- [EX-001](EX-001-Minimal-Metric-Point-and-CCC-Lab.md), [EX-002](EX-002-Missing-Observation-and-Residual-Discovery-Lab.md), [EX-003](EX-003-Residual-to-Direction-Transformation-Lab.md), [EX-004](EX-004-AI-Geometrics-Mineral-Exploration-Lab.md).
- [SPEC-005](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md), [SPEC-006](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md), [SPEC-007](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md).

The synthetic fixture demonstrates shared arithmetic and interface intent, not empirical cross-domain effectiveness. Evidence scores, thresholds, costs and policies are manually stipulated. No real legal records, legal authorities, or external actions are used. Full qualification, provenance, security, and cross-domain acceptance remain open engineering work.

**Next:** [EX-006 — Engineering Design and Failure Analysis Lab](EX-006-Engineering-Design-and-Failure-Analysis-Lab.md).
