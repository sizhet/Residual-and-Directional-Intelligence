# EX-010 — Residual-Driven CCC Branching and Growth Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 | **Status:** Synthetic reference experiment; specification-first  
**Target:** MVP-4 research extension (not a prerequisite for MVP-2)

![Residual-driven experience and method growth](../figures/Fig-012-Residual-Driven-Experience-and-Method-Growth.png)

## 1. Objective

Demonstrate how verified residuals can become organizational resources rather than errors to be erased. The lab separates observation revision, residual interpretation, candidate CCC construction, qualification, activation, and rollback. It also records the branching Calling Path as a candidate method for future learning.

The central question is not merely whether a new point fits a historical CCC, but whether a qualified structural change improves the representation of experience without destroying previously useful distinctions.

## 2. Prerequisites and scope

Read [RDI-013](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [SPEC-003](../specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md), [SPEC-005](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md), [SPEC-007](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md), and [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md).

This experiment uses a fixed three-dimensional Perspective, equal feature weights, synthetic independently verified evidence, a fixed partition rule, and interval CCCs. These are reference choices, not universal RDI requirements. A CCC may encode richer commonality than intervals or centroids.

## 3. Historical experience and frozen baseline

| ID | A | B | C | Scope |
|---|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | L |
| h2 | 2 | 4 | 8 | L |
| h3 | 3 | 3 | 9 | L |
| h4 | 8 | 7 | 2 | R |
| h5 | 9 | 7 | 3 | R |
| h6 | 8 | 8 | 2 | R |

The historical-only partition is A < 5 versus A >= 5. Tree T@1 contains terminal CCC-L@1 and CCC-R@1. L has intervals [2,3], [3,4], [8,9]; R has [8,9], [7,8], [2,3]. Their membership, metric revision, evidence references and snapshot are frozen.

For q=(2,3,UNKNOWN), masked RMS distance to L is 1/3 and coverage is 2/3. Both scopes are retained for evidence-local comparison; the partition is not a general safe metric-pruning guarantee. Forward CCC-L proposes C in [8,9] conditionally, not as a replacement for observation.

## 4. Residual stream and evidence qualification

For observed x and interval [l,u], define signed residual r=x-l if x<l, x-u if x>u, and zero otherwise. Missing or unknown values yield an undefined residual, never zero.

| ID | Point | Evidence status | Role | C residual to L |
|---|---|---|---|---:|
| e0 | (2,3,1) | unverified | quarantine | -7 |
| e1 | (2,3,1) | verified | discovery | -7 |
| e2 | (2,4,2) | verified | discovery | -6 |
| e3 | (3,3,1) | verified | discovery | -7 |
| e4 | (2,3,1) | verified | holdout | -7 |
| e5 | (3,4,2) | verified | holdout | -6 |
| e6 | (2,3,8) | verified | holdout | 0 |
| e7 | (3,4,9) | verified | holdout | 0 |
| e8 | (8,7,2) | verified | holdout | 0 against R |

Each verified row is stipulated to have a distinct independent acquisition group in this synthetic fixture. e0 is not counted. Duplicate ingestion of e1 is not new support. In a real system, independence requires provenance and dependency checks, not merely distinct IDs. Discovery and holdout roles are fixed before candidate evaluation. Holdout data must not tune the candidate or thresholds.

## 5. From residual to attribution

A deviation is evidence against a particular conditional expectation, not proof that a new class exists. Investigate acquisition errors, calibration or representation changes, incorrect localization, incomplete historical experience, joint causes, and unresolved alternatives. Use SI_INVERSE_CCC to seek other compatible scopes; low C alone does not qualify R because A and B differ.

The lab stipulates successful independent measurement verification and stable feature semantics. The remaining attribution is a candidate experience-structure deficiency, not a causal conclusion. One verified counterexample triggers investigation; three independent discovery groups with C <= 2 trigger a branch proposal under the frozen reference policy.

Example residual projection (illustrative, not the full SPEC-005 schema):

```json
{
  "residual_ref": "res-e1@1",
  "observation_ref": "e1@1",
  "ccc_ref": "CCC-L@1",
  "perspective_ref": "P@1",
  "metric_ref": "M@1",
  "type": "DEVIATION",
  "feature": "C",
  "expected_interval": [8, 9],
  "observed": 1,
  "signed_residual": -7,
  "coverage": 1.0,
  "attribution": "EXPERIENCE_STRUCTURE_CANDIDATE",
  "evidence_refs": ["acquisition-e1@1"],
  "qualification": "CONDITIONALLY_QUALIFIED"
}
```

## 6. Candidate branching and constrained delta

Preserve the original L commonality as a parent scope, with historical and new membership references. Propose T@2 with two L children, using C < 5 versus C >= 5. CCC-L-old@2 retains h1–h3; CCC-L-new@2 uses e1–e3 and has intervals [2,3], [3,4], [1,2]. R is unchanged. The threshold 5 is a predeclared reference policy, not a learned optimum. The parent aggregate may span [1,9] in C, but must not replace the child distinctions.

Compare three alternatives: retain T@1, widen L to one interval, or branch L. Widening accepts unsupported intermediate values and loses the distinction between two observed regimes. Branching adds complexity and may overfit; neither alternative is automatically preferred in production.

The CDE proposal records base revision, candidate revision, added nodes and links, preserved memberships, evidence dependencies, validation policy, inverse pointer and authorization requirements. SI_UPDATE_TREE proposes a change; it does not activate it. Unknown C must retain both L children as candidates rather than defaulting to either branch.

## 7. Qualification and independent validation

Use strict all-feature interval compatibility as a toy acceptance rule. It is not a probability or causal model. The frozen holdout e4–e8 contains two new-regime, two old-regime and one R observation. The baseline accepts 3/5; the candidate accepts 5/5. Existing historical membership remains compatible (6/6). A synthetic gap probe (2,3,5) is rejected by both L children but accepted by a widened interval. This probe is a structural policy check, not a real negative outcome.

Qualification requires independent discovery support, holdout improvement, no regression on historical fixtures, gap preservation, pinned versions, and an authorized activation. The candidate is only conditionally qualified until the relevant gates pass. Production qualification additionally needs representative held-out evidence, uncertainty, drift, complexity and application utility evaluation. Five holdout rows cannot establish generalization.

## 8. Direction and lifecycle

| Condition | Direction family | Candidate direction |
|---|---|---|
| unverified residual | OBSERVE | independently verify evidence |
| plausible alternative scope | RE_LOCALIZE | compare alternative CCCs |
| repeated verified residual | EVOLVE | propose branch, not activate |
| insufficient holdout | OBSERVE | obtain independent validation |
| qualified proposal | EVOLVE | request authorized activation |
| regression after activation | EVOLVE | suspend or roll back |

An ACT direction for an external system requires separate authorization. This lab performs no external action. Activation uses an optimistic base-revision check; rollback restores the previous active pointer while preserving T@2 and its audit history. Rollback of a structural pointer does not undo external effects.

## 9. Logical SI-SQL Calling Path

```text
SI_METRIC_ENCODE -> SI_LOCALIZE -> SI_CCC (forward)
 -> SI_INVERSE_CCC -> SI_RESIDUAL -> SI_QUALIFY
 -> SI_NEXT_OBSERVATION -> authorized evidence acquisition
 -> SI_METRIC_ENCODE -> SI_RESIDUAL -> SI_QUALIFY
 -> SI_NEXT_ACTION (EVOLVE proposal) -> SI_UPDATE_TREE
 -> independent validation -> SI_QUALIFY
 -> authorized control-plane activation -> SI_EXPLAIN
```

The validation, authorization, activation and rollback steps are control-plane services, not additional core SQL operators. See SPEC-008 and SPEC-009. The reference code below models only a subset of these contracts, not an installed SI-SQL engine.

## 10. Executable Python reference experiment

Python 3 standard library only. Save this block as `ex010.py` and run `python3 ex010.py`. SQLite aggregation provides a second check of candidate intervals.

```python
from math import sqrt, isclose
import sqlite3

H = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
D = [('e1',(2,3,1)),('e2',(2,4,2)),('e3',(3,3,1))]
V = [(2,3,1),(3,4,2),(2,3,8),(3,4,9),(8,7,2)]

def bounds(rows):
    return tuple((min(col),max(col)) for col in zip(*rows))

def residual(x, interval):
    if x is None: return None
    lo, hi = interval
    return x-lo if x < lo else x-hi if x > hi else 0

def compatible(point, profile):
    return all(residual(x,r)==0 for x,r in zip(point,profile))

def masked_distance(point, rows):
    mean = [sum(col)/len(rows) for col in zip(*rows)]
    terms = [(x-m)**2 for x,m in zip(point,mean) if x is not None]
    return (sqrt(sum(terms)/len(terms)) if terms else None,
            len(terms)/len(point))

L,R = bounds(H[:3]),bounds(H[3:])
d,c = masked_distance((2,3,None),H[:3])
assert isclose(d,1/3) and isclose(c,2/3)
assert residual(None,L[2]) is None and residual(0,L[2])==-8

# Verified independent acquisition groups are stipulated in this fixture.
stream = [('e0',(2,3,1),False)] + [(i,p,True) for i,p in D]
stream += [('e1',(2,3,1),True)]  # duplicate delivery
support = {}
counts = []
for group,point,verified in stream:
    if verified and point[2]<=2 and point[0]<5 and all(
        residual(x,r)==0 for x,r in zip(point[:2],L[:2])):
        if group in support and support[group]!=point:
            raise ValueError('conflicting acquisition revision')
        support[group]=point
    counts.append(len(support))
assert counts == [0,1,2,3,3]
assert len(support)>=3
N = bounds(list(support.values()))
W = bounds(H[:3]+list(support.values()))
base = (L,R)
candidate = (L,N,R)

def accepts(point, profiles):
    return any(compatible(point,p) for p in profiles)

def score(rows, profiles):
    return sum(accepts(p,profiles) for p in rows)

assert score(V,base)==3 and score(V,candidate)==5
assert score(H,candidate)==6
assert accepts((2,3,5),(W,))
assert not accepts((2,3,5),candidate)
assert not compatible((2,3,None),N)
# Partial compatibility is a candidate relation, not qualification.
partial = (2,3,None)
assert sum(all(x is None or residual(x,r)==0
               for x,r in zip(partial,p)) for p in candidate)==2

# Independent SQL aggregation of discovery data.
with sqlite3.connect(':memory:') as db:
    db.execute('CREATE TABLE discovery(id TEXT PRIMARY KEY,a INT,b INT,c INT)')
    db.executemany('INSERT INTO discovery VALUES (?,?,?,?)',
                   [(i,*p) for i,p in support.items()])
    row=db.execute('SELECT min(a),max(a),min(b),max(b),min(c),max(c) FROM discovery').fetchone()
    assert row==tuple(x for interval in N for x in interval)

# Minimal in-memory CDE lifecycle, not a production transaction service.
versions={'T@1':base,'T@2':candidate}
state={'active':'T@1'}
audit=[]
qualified=(len(support)>=3 and score(V,candidate)>score(V,base)
           and score(H,candidate)==len(H)
           and not accepts((2,3,5),candidate))

def activate(expected, target, authorized):
    if not authorized or not qualified or state['active']!=expected:
        return False
    if (expected,target)!=('T@1','T@2'): return False
    state['active']=target
    audit.append(('activate',expected,target))
    return True

def rollback(expected, authorized):
    if not authorized or state['active']!=expected or expected!='T@2':
        return False
    state['active']='T@1'
    audit.append(('rollback',expected,'T@1'))
    return True

assert not activate('T@1','T@2',False)
assert not activate('stale','T@2',True)
assert activate('T@1','T@2',True)
assert not activate('T@1','T@2',True)
assert not rollback('T@2',False)
assert rollback('T@2',True)
assert state['active']=='T@1' and len(versions)==2 and len(audit)==2
assert score(V,versions[state['active']])==3
print('Discovery support:',counts)
print('Holdout baseline/candidate:',score(V,base),score(V,candidate))
print('Historical compatibility:',score(H,candidate))
print('SQL candidate bounds:',row)
print('Audit:',audit)
print('All reference assertions passed.')
```

## 11. Method learning and organizational relay

The branch decision itself becomes a candidate method experience. Store the trigger context, competing interpretations, independent acquisition groups, rejected alternatives, policy revision, actual execution trace, holdout protocol, cost, regression checks, activation and rollback outcomes. The Calling Path is an executable method representation, not merely a narrative chain of thought.

The threshold of three groups, split threshold, and interval policy are hypotheses to be compared with alternatives on new independent episodes. Do not tune them on the same holdout. Organize method experiences by differential trees and CCCs only when their semantics and evaluation criteria are defined. DGML-IFL can provide a research direction for counterexample-driven method localization; IBMT for qualified transfer; GRMI for growing rule and method structures. None is implemented by the toy script.

## 12. Evaluation and baselines

Compare frozen baseline, widened interval, branch candidate, and a conventional clustering or decision-tree baseline using matched data and budgets. Report held-out compatibility, false acceptance on independently labeled negatives, retained historical performance, node count, evidence acquisition cost, replay fidelity and rollback success. Report uncertainty and sample sizes. The synthetic gap probe measures a structural distinction only. No measured runtime advantage or superiority is claimed.

A further experiment should test contradictory observations, measurement drift, shared evidence dependencies, multi-perspective branching, candidate merging and incremental distributed CCC aggregation. A residual may require revising the metric or Perspective rather than branching a CCC. Distributed mergeability must be established for each representation and operator.

## 13. Acceptance criteria

| ID | Criterion | Reference status |
|---|---|---|
| T01 | Masked distance and coverage | Asserted |
| T02 | Unknown differs from zero | Asserted |
| T03 | Unverified evidence excluded | Asserted |
| T04 | Duplicate group does not increase support | Asserted |
| T05 | Trigger requires three groups | Asserted |
| T06 | Candidate bounds match SQL aggregation | Asserted |
| T07 | Holdout compatibility improves | Asserted |
| T08 | Historical compatibility preserved | Asserted |
| T09 | Gap remains distinguishable | Asserted |
| T10 | Partial observation retains two L candidates | Asserted |
| T11 | Unauthorized activation rejected | Asserted |
| T12 | Stale base revision rejected | Asserted |
| T13 | Rollback restores baseline and preserves history | Asserted |
| T14 | Production provenance and independent evidence qualification | Pending |
| T15 | Transactional SI-SQL integration and replay | Pending |
| T16 | Generalization and learned branching method effectiveness | Pending |

## 14. Conclusion and relay

Residuals are not merely quantities to minimize. A verified residual can expose a missing distinction in the experience structure. A qualified branch can preserve old commonality while creating a new local commonality. The method that discovers and validates that branch can itself become a learning object.

This closes the ten-example RDI progression from metric observation to growing experience and method intelligence. It provides a reference starting point for the RDI MVP-4 research program, not evidence that autonomous structural evolution has already been achieved.

**Relay principle:** Preserve the residual, qualify the distinction, evolve the structure reversibly, and learn the method from independently evaluated outcomes.
