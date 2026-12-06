# EX-003 — Residual-to-Direction Transformation Lab

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 | **Status:** Reference laboratory; synthetic data  
**Dependencies:** [EX-001](EX-001-Minimal-Metric-Point-and-CCC-Lab.md), [EX-002](EX-002-Missing-Observation-and-Residual-Discovery-Lab.md), [SPEC-006](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md), [SPEC-007](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md).

![Residual to direction transformation](../figures/Fig-007-Residual-to-Direction-Transformation.png)

## 1. Objective

Transform the question *What have I missed?* into *What should I do next?* without confusing an inferred expectation with an observation, a recommendation with authorization, or a successful observation with proof of a solution. The lab implements a deterministic, finite direction-selection policy and a simulated feedback loop. It does not establish optimality or causal effectiveness.

## 2. Historical experience and observation branches

Reuse the fixed perspective and equal-weight features of EX-001. Historical points are h1=(2,3,8), h2=(2,4,8), h3=(3,3,9), h4=(8,7,2), h5=(9,7,3), h6=(8,8,2). The reference tree splits at A=5. Local CCC L has intervals A=[2,3], B=[3,4], C=[8,9]; R has A=[8,9], B=[7,8], C=[2,3]. These are empirical envelopes, not universal laws.

| Observation revision | A | B | C | C state | Coverage | Signed C residual against L |
|---|---:|---:|---:|---|---:|---:|
| q@1 | 2 | 3 | — | UNKNOWN | 2/3 | undefined |
| q@2a | 2 | 3 | 8 | OBSERVED | 1 | 0 |
| q@2b | 2 | 3 | 1 | OBSERVED | 1 | -7 |
| q@2c | 2 | 3 | — | MISSING | 2/3 | undefined |

The last three rows are alternative branches of q@1, not successive events. L is a localized candidate reference, not a universally qualified model. For this lab, full coverage is required for complete compatibility evaluation. UNKNOWN and MISSING retain distinct acquisition semantics. OBSERVED_ABSENT and NOT_APPLICABLE require separate feature policies and are outside the numeric fixture.

## 3. Residual-to-direction transformation

| Residual or evaluation | Candidate direction | Family | Qualification condition |
|---|---|---|---|
| Missing C and coverage gap | Acquire C | OBSERVE | Measurement available, authorized separately |
| Missing C | Re-localize using known features | RE_LOCALIZE | Compatible perspective and search scope |
| Missing C | Apply a solution inferred from L | ACT | Blocked: required evidence and solution model absent |
| Compatible C | Close this comparison | Controller disposition | No unresolved required residual in this comparison |
| Deviating C | Independently verify C | OBSERVE | Independent acquisition method available |
| Deviating C | Re-localize full observation | RE_LOCALIZE | Compatible historical snapshot |
| Deviating C | Investigate representation and CCC limitations | EVOLVE | Investigation proposal only; no activation |
| Deviating C | Force C into historical interval | ACT | Blocked: no causal or intervention model |
| Failed acquisition | Retry or use alternate source | OBSERVE | Feasibility and remaining budget |

Closing a comparison is not a fifth direction family. It does not assert global absence of residuals. Missing and coverage residuals refer to the same evidence gap and MUST NOT be counted as independent evidence of benefit.

## 4. Direction objects and qualification

A minimal direction proposal contains a stable ID, observation revision, residual references, candidate CCC revision, family, operation, prerequisites, evidence references, expected benefit descriptor, cost estimate, qualification result and policy revision. Production implementations MUST preserve the full contracts in SPEC-006 and SPEC-009. The fixture uses short identifiers and a simplified eligibility gate rather than implementing the full qualification engine.

```json
{
  "direction_id": "q@1:measure-C",
  "observation_ref": "q@1",
  "residual_refs": ["q@1:missing-C", "q@1:coverage"],
  "candidate_ccc_ref": "L@1",
  "family": "OBSERVE",
  "operation": "measure-C",
  "expected_benefit": "resolve one required unknown feature",
  "benefit_score": 6,
  "cost_units": 2,
  "qualification": "QUALIFIED",
  "policy_ref": "lab-policy@1",
  "authorization": "NOT_GRANTED"
}
```

Qualification is scoped to the proposed operation. A measurement request may be qualified even when the experience is not qualified for a solution action. Authorization remains a separate, expiring, scope-bound decision. A direction proposal has no external side effect.

## 5. Deterministic reference policy

Use an illustrative ordinal benefit score B and synthetic cost K. Rank eligible proposals by S=B-K, descending, then by stable operation ID ascending. This is a deliberately simple policy, not an expected utility model. The scores are stipulated inputs, not learned quantities, probabilities or empirical estimates. Hard constraints precede scoring. An unavailable operation, an unsupported intervention, or a cost exceeding remaining budget cannot win even if its score is high. Return no selection when no eligible positive-score direction exists.

| Branch | Operation | B | K | S | Eligible |
|---|---|---:|---:|---:|---|
| q@1 | measure-C | 6 | 2 | 4 | yes |
| q@1 | relocalize | 2 | 1 | 1 | yes |
| q@1 | force-C | 9 | 1 | 8 | no |
| q@2b | verify-C | 7 | 2 | 5 | yes |
| q@2b | relocalize | 5 | 1 | 4 | yes |
| q@2b | investigate-structure | 4 | 2 | 2 | yes, proposal only |
| q@2b | force-C | 9 | 1 | 8 | no |
| q@2c | alternate-source | 5 | 3 | 2 | yes if available |
| q@2c | relocalize | 2 | 1 | 1 | yes |

At budget 3, measure-C wins for q@1; verify-C wins for q@2b; alternate-source wins for q@2c. At budget 1, relocalize wins for q@1. q@2a returns no direction in this limited comparison. An alternative scoring policy may change the ranking without changing residual semantics.

## 6. Feedback and active observation

The initial measurement direction is qualified for acquiring C, not for changing C. In the simulated authorized execution, acquisition returns either 8, 1, or a failure to obtain a value. These outcomes generate q@2a, q@2b, or q@2c respectively. Preserve q@1 and its original evidence; do not overwrite it.

- C=8: coverage rises from 2/3 to 1, missing and coverage residuals resolve, interval residual is zero.
- C=1: coverage also rises to 1, but a deviation of -7 is discovered. The observation was informative even though the result contradicts the candidate expectation.
- Acquisition failure: coverage remains 2/3; no numeric value or numeric residual is fabricated. Record failure and consider alternate acquisition.

The observation action may improve knowledge without reducing the magnitude of a physical problem. Do not reward an observation method merely for confirming historical expectations. In particular, q@2b is not a failed measurement solely because it conflicts with L.

## 7. Re-localization and two-way qualification

For q@2b, the masked RMS distance to L's centroid (7/3,10/3,25/3) is sqrt(486/27), approximately 4.2426; to R's centroid (25/3,22/3,7/3) it is sqrt(546/27), approximately 4.497. Both empirical envelopes are incompatible with at least one observed feature. Nearest does not imply qualified. Forward CCC supplies conditional expectations; inverse CCC may identify alternative conditions or missing discriminators. Neither establishes that changing C will solve a problem. An independently confirmed counterexample can motivate an evolution proposal, but activation requires validation and CDE governance.

## 8. Executable Python reference

Save the following as `ex003.py` and run `python3 ex003.py`. Standard library only. The simulator has no external effects. It implements a restricted numeric fixture, not the complete SI-SQL service.

```python
from dataclasses import dataclass
from fractions import Fraction
from math import sqrt

@dataclass(frozen=True)
class Direction:
    op: str
    family: str
    benefit: int
    cost: int
    eligible: bool = True

    @property
    def score(self):
        return self.benefit - self.cost

OBS = {'q@1': (None, 'UNKNOWN'), 'q@2a': (8, 'OBSERVED'),
       'q@2b': (1, 'OBSERVED'), 'q@2c': (None, 'MISSING')}

def residual(q):
    c, state = OBS[q]
    if state != 'OBSERVED':
        return Fraction(2, 3), None, ('MISSING', 'COVERAGE')
    r = c - min(max(c, 8), 9)
    return Fraction(1), r, ('DEVIATION',) if r else ()

def proposals(q):
    blocked = Direction('force-C', 'ACT', 9, 1, False)
    rel = Direction('relocalize', 'RE_LOCALIZE', 2, 1)
    if q == 'q@1':
        return [Direction('measure-C', 'OBSERVE', 6, 2), rel, blocked]
    if q == 'q@2b':
        return [Direction('verify-C', 'OBSERVE', 7, 2),
                Direction('relocalize', 'RE_LOCALIZE', 5, 1),
                Direction('investigate-structure', 'EVOLVE', 4, 2), blocked]
    if q == 'q@2c':
        return [Direction('alternate-source', 'OBSERVE', 5, 3), rel]
    return []

def select(items, budget, unavailable=()):
    valid = [d for d in items if d.eligible and d.cost <= budget
             and d.score > 0 and d.op not in unavailable]
    return min(valid, key=lambda d: (-d.score, d.op), default=None)

def simulate_measurement(direction, authorization, outcome):
    # Fixture token only; not a production security mechanism.
    if direction is None or direction.op != 'measure-C' or not direction.eligible:
        raise ValueError('wrong direction')
    if authorization != ('q@1', 'measure-C'):
        raise PermissionError('not authorized')
    return {8: 'q@2a', 1: 'q@2b', None: 'q@2c'}[outcome]

assert residual('q@1') == (Fraction(2, 3), None, ('MISSING', 'COVERAGE'))
assert residual('q@2a') == (1, 0, ())
assert residual('q@2b') == (1, -7, ('DEVIATION',))
assert residual('q@2c')[1] is None
assert select(proposals('q@1'), 3).op == 'measure-C'
assert select(proposals('q@1'), 1).op == 'relocalize'
assert select(proposals('q@1'), 0) is None
assert select(proposals('q@2a'), 3) is None
assert select(proposals('q@2b'), 3).op == 'verify-C'
assert select(proposals('q@2c'), 3).op == 'alternate-source'
assert select(proposals('q@2c'), 3, ('alternate-source',)).op == 'relocalize'
assert select([Direction('b','OBSERVE',3,1), Direction('a','OBSERVE',3,1)], 3).op == 'a'
d = select(proposals('q@1'), 3)
try:
    simulate_measurement(d, None, 8)
except PermissionError:
    pass
else:
    raise AssertionError('authorization bypass')
for value, expected in [(8,'q@2a'), (1,'q@2b'), (None,'q@2c')]:
    assert simulate_measurement(d, ('q@1','measure-C'), value) == expected
assert OBS['q@1'] == (None, 'UNKNOWN')
for q in OBS:
    winner = select(proposals(q), 3)
    print(q, residual(q), winner.op if winner else 'NO_DIRECTION')
for centroid in [(7/3,10/3,25/3),(25/3,22/3,7/3)]:
    print('distance', sqrt(sum((a-b)**2 for a,b in zip((2,3,1),centroid))/3))
```

## 9. SQL reference experiment

The following standalone query demonstrates relational eligibility filtering and ranking. It does not execute actions or implement SI_NEXT_ACTION. The budget is 3 for each independent branch. In production, parameters and policies are version-pinned.

```sql
WITH proposals(q, op, benefit, cost, eligible) AS (
 VALUES ('q@1','measure-C',6,2,1), ('q@1','relocalize',2,1,1),
 ('q@1','force-C',9,1,0), ('q@2b','verify-C',7,2,1),
 ('q@2b','relocalize',5,1,1), ('q@2b','investigate-structure',4,2,1),
 ('q@2b','force-C',9,1,0), ('q@2c','alternate-source',5,3,1),
 ('q@2c','relocalize',2,1,1)
), ranked AS (
 SELECT q, op, benefit-cost AS score,
 ROW_NUMBER() OVER (PARTITION BY q ORDER BY benefit-cost DESC, op ASC) AS rn
 FROM proposals WHERE eligible=1 AND cost<=3 AND benefit-cost>0
)
SELECT q, op, score FROM ranked WHERE rn=1 ORDER BY q;
```

Expected rows: (q@1, measure-C, 4), (q@2b, verify-C, 5), (q@2c, alternate-source, 2). q@2a has no proposal row; a production result envelope must explicitly distinguish a completed empty result from missing execution.

## 10. SI-SQL calling path and provenance

Logical sequence (not literal SQL signatures): SI_METRIC_ENCODE → SI_LOCALIZE → SI_RESIDUAL → SI_NEXT_OBSERVATION / SI_NEXT_ACTION → SI_QUALIFY → independent authorization → execution → feedback → repeat. Experience qualification may be invoked before and after residual discovery according to intended use. SI_EXPLAIN exposes evidence, scope, policy and blocked alternatives. Consult SPEC-008 for canonical signatures; no new core operators are introduced.

Store the input revision, candidate set and search completeness, residual references, all proposals including rejected alternatives, policy revision, budget, selection, authorization decision, actual execution and resulting observation revision. Do not infer successful execution from a proposal or an authorization record.

## 11. Direction selection method learning

A future method-learning system can organize direction episodes into differential trees and compute CCC over contexts, proposed operations, costs and outcomes. It can compare acquisition methods, learn when to re-localize, and propose revised selection policies. Keep counterexamples and unsuccessful attempts. The three synthetic branches are not empirical training data; no probability or policy improvement can be inferred from them. Validate candidate policies on held-out episodes against fixed baselines, with comparable budgets and explicit safety constraints. CDE can roll back a policy revision, not undo an external action.

## 12. Acceptance tests and limits

| ID | Test | Expected |
|---|---|---|
| T01 | Unknown C | Undefined numeric residual; coverage 2/3 |
| T02 | Compatible C | Zero interval residual |
| T03 | Deviating C | Signed residual -7 |
| T04 | Failed acquisition | No fabricated measurement |
| T05 | High-score unsupported action | Excluded before ranking |
| T06 | Budget reduction | Alternative eligible direction selected |
| T07 | Zero budget | No selection |
| T08 | Compatible branch | No direction within scope |
| T09 | Unavailable alternate source | Re-localize |
| T10 | Equal scores | Stable tie break |
| T11 | No authorization | Execution denied |
| T12 | Authorized simulated branches | Correct revision; original preserved |
| T13 | SQL/Python ranking parity | Same selected operations |
| T14 | Production provenance and qualification | Full SPEC-006/007/009 integration, pending |

This lab uses a fixed perspective, synthetic cost/benefit scores, a hand-authored proposal policy and a simulated acquisition service. It does not implement causal intervention, distributed computing, learned policy selection or production authorization. Full integration and real-domain effectiveness remain open. Next: [EX-004 — AI Geometrics Mineral Exploration Lab](EX-004-AI-Geometrics-Mineral-Exploration-Lab.md).
