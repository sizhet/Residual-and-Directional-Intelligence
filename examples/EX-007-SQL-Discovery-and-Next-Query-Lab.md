# EX-007 — SQL Discovery and Next Query Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 — reference experiment  
**Scope:** MVP-0/MVP-1 reference lab; advanced method learning remains proposed.

![SI-SQL architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## 1. Purpose

SQL is not only a medium for retrieving and computing historical experience. A query, its parameters, its execution context, its result, and its contribution to resolving a residual can themselves become structured experience. This lab asks three questions:

1. What information has the current query missed?
2. Which authorized query should be executed next?
3. What should the system learn about the effectiveness of query sequences?

The experiment connects RDI-011, RDI-012, SPEC-008 and SPEC-009. It extends EX-001 through EX-003 without requiring a production SI-SQL engine or an LLM.

## 2. Three roles of SQL

| Role | Object | Intelligence task |
|---|---|---|
| Computing medium | Tables, views, aggregates | Organize historical experience and compute CCC profiles |
| Directional object | Parameterized query template | Resolve a missing observation or discriminate candidates |
| Method learning object | Versioned query calling path | Evaluate and reuse effective discovery procedures |

SQL syntax alone does not provide structural intelligence. A controller must maintain the task, evidence semantics, residuals, constraints, and feedback. A query that executes successfully may still answer the wrong question.

## 3. Synthetic historical experience and observation store

Use the same six historical metric points as EX-001. All features are dimensionless synthetic indices under one fixed perspective P1 and equal weights. The partition A < 5 is manually specified.

| ID | A | B | C | Terminal CCC |
|---|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | L |
| h2 | 2 | 4 | 8 | L |
| h3 | 3 | 3 | 9 | L |
| h4 | 8 | 7 | 2 | R |
| h5 | 9 | 7 | 3 | R |
| h6 | 8 | 8 | 2 | R |

The initial observation q@1 is (2, 3, UNKNOWN). The observation store has two potential sources of C: an archive and an independent review source. These are distinct synthetic sources, not a claim of statistical independence. Each source has an explicit completeness declaration for the requested scope.

The initial query projects only A and B. C is UNKNOWN in the observation revision even when a separate source holds a record. Query omission, source unavailability, and observed absence are different states. A missing row or SQL NULL alone does not establish observed absence.

## 4. Query residual discovery

The fixed historical view computes the terminal CCC profiles. L has means (7/3, 10/3, 25/3) and ranges A=[2,3], B=[3,4], C=[8,9]. R has means (25/3, 22/3, 7/3) and ranges A=[8,9], B=[7,8], C=[2,3].

Masked RMS distance over A and B gives d(q,L)=1/3 and d(q,R)=sqrt(530/18), approximately 5.4263. Coverage is 2/3. L is the nearest terminal reference under this profile, not a qualified causal explanation.

The missing C creates a MISSING residual and a COVERAGE residual. The expected interval [8,9] is conditional on the selected reference; it must not be inserted into the observation table as measured evidence.

A query residual may concern the projection, predicate, join, grouping, temporal cutoff, access scope, or underlying evidence. This lab isolates projection and source availability. In production, schema and semantic metadata must be inspected before declaring a query omission.

## 5. Candidate query vocabulary

| Template ID | Intent | Family | Benefit | Cost | Eligibility |
|---|---|---|---:|---:|---|
| archive | Retrieve C from scoped archive | OBSERVE | 6 | 1 | Allowed initially |
| review | Retrieve C from independent review | OBSERVE | 7 | 3 | Allowed initially |
| relocate | Compare alternative historical CCC | RE_LOCALIZE | 2 | 1 | Allowed |
| overwrite | Replace unknown C with CCC mean | ACT | 10 | 1 | Disqualified |
| unrestricted | Retrieve all unrelated records | OBSERVE | 9 | 1 | Disqualified |

The benefit and cost values are illustrative policy constants in compatible score units, not measured information gain or probabilities. Select the maximum positive B-K among eligible candidates within the remaining budget, breaking ties by template ID. Failed or completed source attempts are excluded for the same observation episode unless an explicit retry policy permits them. A score never overrides a hard constraint.

The query templates are registered and parameterized. The LLM, if present, proposes template IDs and typed parameters; it does not execute arbitrary SQL. The controller validates task scope, schema, access, resource limits, snapshot, and policy. Execution authorization is a separate step.

## 6. Reference execution and feedback branches

With budget 4, archive wins with score 5 over review (4) and relocate (1). If archive returns no record, record the failed acquisition attempt, preserve C as unknown, and retain the coverage residual. If the archive scope is declared complete, this establishes only that no matching archive record exists in that scope, not that the physical feature C is absent. With remaining budget 3, review becomes the preferred source query.

| Scenario | Archive result | Review result if needed | Final coverage | C residual |
|---|---|---|---:|---:|
| Compatible | 8 | Not called | 1 | 0 |
| Deviating | 1 | Not called | 1 | -7 |
| Fallback | No row | 8 | 1 | 0 |
| Unresolved | No row | No row | 2/3 | Undefined |

The signed interval residual is x-l when x<l, x-u when x>u, and zero otherwise. A nonzero residual initiates attribution and qualification, not an automatic data correction or structural branch. The compatible branch closes only the scoped comparison, not the entire investigation.

## 7. Executable Python and SQLite reference experiment

Save the following block as `ex007.py` and run with Python 3. No third-party dependencies are required. The database is synthetic and in-memory. The code demonstrates actual SQL execution and a small deterministic controller; it does not implement production access control or all SI-SQL operators.

```python
import sqlite3
from math import sqrt, isclose

H = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
DDL = '''
CREATE TABLE history(a REAL, b REAL, c REAL);
CREATE TABLE initial_observation(id TEXT PRIMARY KEY, a REAL, b REAL);
CREATE TABLE evidence(id TEXT, source TEXT, c REAL NOT NULL,
                      PRIMARY KEY(id, source));
CREATE VIEW ccc AS
SELECT CASE WHEN a<5 THEN 'L' ELSE 'R' END AS branch,
       COUNT(*) AS n, AVG(a) AS ma, AVG(b) AS mb, AVG(c) AS mc,
       MIN(c) AS lo, MAX(c) AS hi
FROM history GROUP BY branch;
'''
TEMPLATES = {
    'archive': ('SELECT c FROM evidence WHERE id=? AND source=?', 'archive'),
    'review': ('SELECT c FROM evidence WHERE id=? AND source=?', 'review'),
}
POLICY = {'archive': (6,1,True), 'review': (7,3,True),
          'relocate': (2,1,True), 'overwrite': (10,1,False),
          'unrestricted': (9,1,False)}

def select(budget, attempted):
    eligible = [(b-k, name) for name,(b,k,ok) in POLICY.items()
                if ok and k<=budget and b>k and name not in attempted]
    return sorted(eligible, key=lambda x: (-x[0],x[1]))[0][1] if eligible else None

def acquire(db, template, observation_id, authorized):
    if not authorized or observation_id != 'q' or template not in TEMPLATES:
        raise PermissionError('Out of scope or not authorized')
    sql, source = TEMPLATES[template]
    return db.execute(sql, (observation_id,source)).fetchone()

def interval_residual(x, lo, hi):
    if x is None:
        return None
    return x-lo if x<lo else x-hi if x>hi else 0

def run(records, budget=4):
    db = sqlite3.connect(':memory:')
    db.executescript(DDL)
    db.executemany('INSERT INTO history VALUES (?,?,?)', H)
    db.execute('INSERT INTO initial_observation VALUES (?,?,?)', ('q',2,3))
    db.executemany('INSERT INTO evidence VALUES (?,?,?)', records)
    db.commit()
    a,b = db.execute('SELECT a,b FROM initial_observation WHERE id=?', ('q',)).fetchone()
    profiles = db.execute('SELECT branch,ma,mb,lo,hi FROM ccc ORDER BY branch').fetchall()
    ranked = sorted((sqrt(((a-ma)**2+(b-mb)**2)/2), branch, lo, hi)
                    for branch,ma,mb,lo,hi in profiles)
    assert ranked[0][1]=='L' and isclose(ranked[0][0],1/3)
    assert isclose(ranked[1][0],sqrt(530/18))
    lo,hi = ranked[0][2:]
    trace, attempted, c = [], set(), None
    while c is None:
        name = select(budget, attempted)
        if name is None or name=='relocate':
            # A re-localization proposal is returned to the controller;
            # no further acquisition is simulated in this episode.
            break
        attempted.add(name)
        budget -= POLICY[name][1]
        row = acquire(db,name,'q',authorized=True)  # simulated authorization
        c = None if row is None else row[0]
        trace.append((name,'NO_ROW' if row is None else 'OBSERVED'))
    try:
        acquire(db,'archive','q',authorized=False)
        raise AssertionError('Unauthorized query executed')
    except PermissionError:
        pass
    db.close()
    return (trace,(2+int(c is not None))/3,interval_residual(c,lo,hi),budget)

cases = {
    'compatible': ([('q','archive',8)], [('archive','OBSERVED')], 1, 0, 3),
    'deviating': ([('q','archive',1)], [('archive','OBSERVED')], 1, -7, 3),
    'fallback': ([('q','review',8)], [('archive','NO_ROW'),('review','OBSERVED')], 1, 0, 0),
    'unresolved': ([], [('archive','NO_ROW'),('review','NO_ROW')], 2/3, None, 0),
}
for name,(records,*expected) in cases.items():
    actual = run(records)
    assert actual == tuple(expected), (name,actual,expected)
    print(name,actual)
assert select(0,set()) is None
assert select(1,{'archive'}) == 'relocate'
assert select(4,set()) == 'archive'
assert run([('q','archive',0)])[2] == -8  # zero is observed, not missing
print('All reference assertions passed.')
```

## 8. SQL as a structural computing interface

The `ccc` view above is an executable SQL reference for the range-and-mean profile, not a full CCC definition. It illustrates in-database aggregation. The following is a conceptual SI-SQL calling path using the operator names from SPEC-008; it is not runnable SQLite syntax and does not redefine normative signatures.

```text
SI_METRIC_ENCODE → SI_LOCALIZE → SI_CCC → SI_RESIDUAL
→ SI_NEXT_OBSERVATION → SI_QUALIFY → independent authorization
→ registered parameterized SQL query → observation revision
→ SI_METRIC_ENCODE → SI_RESIDUAL → SI_EXPLAIN
```

Historical tree construction and profile materialization precede the online path. A new evidence revision may require re-localization; the reference experiment holds L fixed for attribution of the new C residual. Production execution must explicitly distinguish comparison against the original reference from fresh candidate localization.

SQL views can express fixed Perspectives, but view identity alone is insufficient: metric definitions, feature semantics, normalization, versions, source scope and policy must be pinned. A generated view is a candidate until reviewed and qualified.

## 9. Query direction object and execution record

Illustrative proposal (not a replacement for SPEC-006 or SPEC-009):

```json
{
  "direction_id": "d-q-archive-1",
  "family": "OBSERVE",
  "observation_ref": "q@1",
  "residual_refs": ["missing-C@1", "coverage@1"],
  "template_ref": "archive@1",
  "parameters": {"id": "q", "source": "archive"},
  "perspective_ref": "P1@1",
  "reference_ccc": "L@1",
  "snapshot_ref": "synthetic-snapshot@1",
  "policy_ref": "query-policy@1",
  "estimated_benefit": 6,
  "estimated_cost": 1,
  "authorization_state": "PENDING"
}
```

A separate execution record should capture actual template version, bound parameters or protected references, principal, authorization reference, snapshot, status, result scope, actual resource consumption, timestamps, and evidence lineage. A proposal is not an execution record. The small reference trace records only source and outcome; it is not full provenance compliance.

## 10. From query sequence to method learning

Treat each completed episode as a candidate historical Method Experience:

- Context: task, schema version, perspective, residual type, candidate CCCs, access scope, and budget.
- Path: proposed templates, rejected alternatives, qualification decisions, actual calls, and stopping condition.
- Feedback: coverage change, residual discovery, source availability, cost, and independently reviewed usefulness.

For example, archive → review is a candidate fallback method. Its usefulness depends on source availability and cost. The four synthetic branches are not a statistical sample from which to infer a reliable success rate. Store unsuccessful episodes as well as successful ones; avoid survivorship bias and avoid treating unexecuted alternatives as observed outcomes.

Future work can organize these method experiences into differential trees and CCCs, propose revised calling paths, and qualify them using DGML-IFL-style counterexamples and held-out tasks. Method learning must preserve hard access constraints. A learned path cannot grant itself new privileges.

## 11. Evaluation and baselines

Compare the residual-driven policy against a fixed archive-only query, a fixed archive-then-review sequence, and an authorized exhaustive retrieval baseline under identical budgets and source scopes. The fixed fallback baseline may perform identically in this toy experiment; no superiority claim is warranted.

Measure scoped evidence coverage, correct missing-state classification, query count, actual execution time, rows/bytes transferred, resource cost, unauthorized execution count, and residual discovery accuracy against synthetic ground truth. Separate query execution success from information usefulness. On real workloads, evaluate on held-out schemas and tasks, pin temporal cutoffs, and report failed or incomplete searches. Data locality and performance advantages require separate measurements.

## 12. Acceptance criteria

| ID | Criterion | Reference status |
|---|---|---|
| A01 | Historical CCC aggregation is correct | Covered by reference calculations |
| A02 | Masked distance and candidate ordering match expected values | Executable assertion |
| A03 | Unknown C remains distinct from zero | Executable assertion |
| A04 | Compatible feedback yields zero residual | Executable assertion |
| A05 | Deviating feedback yields -7 | Executable assertion |
| A06 | No-row archive triggers eligible fallback | Executable assertion |
| A07 | Both sources empty preserve incomplete coverage | Executable assertion |
| A08 | Budget and deterministic tie policy are enforced | Partial reference assertions |
| A09 | Disqualified high-score candidates never execute | Reference selection assertions |
| A10 | Unauthorized acquisition is rejected | Simulated assertion |
| A11 | Query parameters are bound, not interpolated | Reference code inspection |
| A12 | Snapshot and evidence lineage are independently auditable | Integration pending |
| A13 | Generated query templates undergo semantic and security validation | Integration pending |
| A14 | Method revisions improve held-out tasks without constraint regression | Research pending |

## 13. Boundaries and relay

This lab deliberately uses a fixed schema, manually defined partition, synthetic source records, deterministic scores, and simulated authorization. It does not demonstrate autonomous SQL generation, production security, calibrated uncertainty, learned methods, distributed execution, or real-world benefit. A production controller needs least-privilege database credentials, read-only execution where appropriate, statement and resource limits, privacy-aware provenance, and independent authorization. Parameter binding alone is not a complete security boundary.

Relay questions: Can query residuals be localized in a tree of query intents? Can a qualified SQL view become a reusable Perspective? Can methods learned in one schema be transferred through explicit semantic mappings to another? Can a data-local SI engine preserve the same contracts while reducing data movement? These are testable research directions, not established results.

## 14. Related repository assets

- [EX-001 — Minimal Metric Point and CCC Lab](EX-001-Minimal-Metric-Point-and-CCC-Lab.md)
- [EX-003 — Residual to Direction Transformation](EX-003-Residual-to-Direction-Transformation-Lab.md)
- [RDI-011 — SI-SQL and In-Situ Structural Computing](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [RDI-012 — LLM and SI Hybrid Calling Intelligence](../papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-008 — Multi-Perspective Active Observation](EX-008-Multi-Perspective-Active-Observation-Lab.md)

**Core principle:** Learn not only from the data returned by a query, but also from why the query was selected, what residual it resolved or exposed, and what its execution taught the system about the next query.
