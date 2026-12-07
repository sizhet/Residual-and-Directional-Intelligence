# EXT-007 — Active Imitation and Cross-Domain Method Transfer

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 · Research Extension  
**Status:** Proposed architecture and executable synthetic reference experiment

![Cross-domain RDI applications](../figures/Fig-013-Cross-Domain-RDI-Applications.png)

## 1. Abstract

Residual and Directional Intelligence can direct learning as well as observation and action. When a qualified local method fails, the residual may serve as an address for retrieving methods developed in other domains. This extension proposes an active imitation loop in which source methods are retrieved, structurally aligned, adapted, tested and, only after qualification, admitted into a target method repertoire. SI-SQL provides a shared executable vocabulary; Differential Trees and CCC provide candidate organizations of method experience; Two-Ways CCC supports conditional retrieval and investigation; Constrained Delta Evolution (CDE) governs activation and rollback. The proposal connects RDI to imitation-based method transfer (IBMT), growing rule and method intelligence (GRMI), dynamic growing method learning (DGML-IFL), and language-mediated structural intelligence (LMSI). It does not assume that a source method's effectiveness transfers with its executable form.

## 2. From local residuals to external learning directions

A system may respond to an unresolved residual by acquiring evidence, changing its representation, revising its experience structure, or improving its method. The last response need not start from scratch. A method residual can become a retrieval query over external method experience. For example, an engineering diagnostic procedure that distinguishes two competing fault hypotheses through an inexpensive measurement may suggest a method for choosing the next geological observation.

The relevant analogy is not between the physical meanings of current and geophysical response. It is between the roles of candidate explanations, discriminating observations, acquisition costs, and qualification conditions. Active imitation seeks this role-level correspondence deliberately. It differs from passive exposure to examples and from copying a successful action without its preconditions.

A learning direction remains a proposal. External retrieval, access to source evidence, target experiments and activation require their respective permissions. Failure to find a source is not evidence that no useful method exists.

## 3. Transfer objects and semantic boundaries

| Object | Transfer treatment |
|---|---|
| Operator contract | Reuse only with compatible semantics and versions |
| Calling Path | Candidate graph of typed operations and branches |
| Role structure | Align source and target functional roles explicitly |
| Parameters and thresholds | Re-estimate or justify in the target |
| Domain evidence and CCC | Keep scoped to their domain; do not pool by analogy |
| Qualification policy | Preserve target authority and acceptance criteria |
| Source effectiveness | Evidence for retrieval, not proof of target effectiveness |

A source method should include task conditions, required capabilities, input and output types, actual execution evidence, known counterexamples, resource requirements, and provenance. UTN-compatible semantic identifiers may help retrieval, but matching names alone do not establish equivalence.

## 4. Active imitation architecture

```mermaid
flowchart TD
 A[Target method residual] --> B[Retrieve source method candidates]
 B --> C[Role alignment and applicability check]
 C --> D[Adapt candidate Calling Path]
 D --> E[Bounded target experiment]
 E --> F[Independent qualification]
 F -->|Pass| G[Authorized CDE activation]
 F -->|Fail or insufficient| H[Retain transfer residual]
 H --> B
 G --> I[Monitor target outcomes]
 I -->|Regression| J[Authorized rollback]
 I --> K[Method experience registry]
 J --> K
```

The loop is bounded by a search budget, an experiment budget and a stopping policy. It may conclude with no transfer. A failed transfer is valuable evidence when its context and failure mechanism are preserved. It must not be silently converted into a success by changing the acceptance criterion after evaluation.

## 5. Two-Ways CCC for method retrieval

A Method CCC may summarize qualified method executions under specified task conditions. Forward computation asks which outcomes and resource costs have been observed when a method is applied under comparable conditions. Inverse computation asks which candidate methods and prerequisites are compatible with a desired outcome or unresolved residual.

The inverse direction is not a causal inverse and may return several candidates, no candidate, or insufficient evidence. A Method CCC can organize both successful and failed executions at different granularities. Retrieval should preserve minority methods whose applicability differs from dominant experience. Shared source evidence must not be counted repeatedly as independent support.

Method residuals may be investigated at observation, experience, representation, method and capability loci, as proposed in EXT-002. The six core residual types remain unchanged.

## 6. Alignment and adaptation contract

A transfer proposal records source method revision, target task revision, role mapping, compatible operator versions, target parameters, target evidence scope, missing prerequisites, resource budget and evaluation policy. A mapping may be partial; unmapped required roles prevent execution. A source's observation cost, risk limits and thresholds are not inherited automatically.

```json
{
  "transfer_id": "transfer-001",
  "source_method_ref": "engineering/disjoint-interval-selection@1",
  "target_task_ref": "geometrics/synthetic-observation@1",
  "role_mapping": {"fault_candidate": "geological_candidate", "diagnostic_measurement": "survey_observation"},
  "target_parameters": {"budget": 2, "cost_policy": "target-cost@1"},
  "evaluation_policy_ref": "synthetic-discrimination@1",
  "status": "CANDIDATE",
  "activation_authorized": false
}
```

This is an illustrative extension object, not a new normative SPEC-008 interface. A real proposal also pins snapshot, metric, perspective, principal and evidence references under SPEC-009.

## 7. SI-SQL as a transfer medium

The shared vocabulary can express a reusable method skeleton: SI_METRIC_ENCODE → SI_LOCALIZE → SI_CCC / SI_INVERSE_CCC → SI_RESIDUAL → SI_NEXT_OBSERVATION → SI_QUALIFY. SI_EXPLAIN records evidence-based explanations. After independently authorized acquisition, the new observation is encoded and localized again. SI_UPDATE_TREE may propose an evolution, not activate it.

The logical Calling Path may branch or repeat. It is not an SQL script copied between databases, nor a private chain of thought. A controller checks types, dependencies, versions, budgets and permissions. LLMs may propose mappings and adaptations; actual execution records establish what happened. No new mandatory operator is introduced here.

## 8. Synthetic transfer experiment

Consider a source engineering task with two candidate fault explanations. A current measurement separates their intervals, while a temperature measurement does not. In the target geological task, a geophysical measurement separates two candidate experience scopes, while an alteration measurement does not. These are invented indices, not physical measurements or validated domain rules.

For feature j, let D(j) count unordered candidate pairs with disjoint closed intervals. A simple source method selects an eligible observation maximizing 4D(j) minus target acquisition cost. The factor 4 is a fixed illustrative utility weight, not a probability or a learned coefficient. The method abstains when no positive-score discriminating observation is available. Ties are resolved by feature identifier. This transfers a selection structure rather than a source feature name.

| Domain | Feature | Candidate intervals | Cost | Score |
|---|---|---|---:|---:|
| Engineering | current | [4,5], [8,9] | 1 | 3 |
| Engineering | temperature | [8,9], [8,9] | 1 | -1 |
| Geometrics | geophysics | [8,9], [2,3] | 2 | 2 |
| Geometrics | alteration | [2,3], [2,3] | 1 | -1 |

The source method chooses current; the adapted target method chooses geophysics. Copying the literal source feature fails because it is not registered in the target. A cheapest-first baseline selects alteration and leaves the two target candidates indistinguishable in this fixture. A target budget of one prevents the adapted method from selecting geophysics. Abstention is then appropriate under the specified discrimination objective; another method could still pursue verification or evidence coverage.

## 9. Executable reference experiment

The following standard-library Python program uses SQLite to store domain-scoped interval profiles and target acquisition costs. It implements only the observation selection fragment, not the full SI-SQL runtime. The feedback values are synthetic and do not trigger any external action.

```python
import sqlite3
from itertools import combinations

db = sqlite3.connect(':memory:')
db.executescript('''
CREATE TABLE profile(domain TEXT, feature TEXT, candidate TEXT,
 lo INTEGER, hi INTEGER, PRIMARY KEY(domain,feature,candidate));
CREATE TABLE acquisition(domain TEXT, feature TEXT, cost INTEGER,
 permitted INTEGER, PRIMARY KEY(domain,feature));
''')
rows = [
 ('engineering','current','C',4,5),
 ('engineering','current','M',8,9),
 ('engineering','temperature','C',8,9),
 ('engineering','temperature','M',8,9),
 ('geometrics','geophysics','L',8,9),
 ('geometrics','geophysics','R',2,3),
 ('geometrics','alteration','L',2,3),
 ('geometrics','alteration','R',2,3)]
db.executemany('INSERT INTO profile VALUES (?,?,?,?,?)', rows)
db.executemany('INSERT INTO acquisition VALUES (?,?,?,?)', [
 ('engineering','current',1,1), ('engineering','temperature',1,1),
 ('geometrics','geophysics',2,1), ('geometrics','alteration',1,1)])

def intervals(domain, feature):
    return db.execute('SELECT candidate,lo,hi FROM profile '
                      'WHERE domain=? AND feature=? ORDER BY candidate',
                      (domain,feature)).fetchall()

def propose(domain, budget, version=1):
    if version != 1 or budget < 0:
        raise ValueError('invalid method version or budget')
    candidates = []
    for feature,cost,permitted in db.execute(
        'SELECT feature,cost,permitted FROM acquisition WHERE domain=?',
        (domain,)):
        if not permitted or cost > budget:
            continue
        ranges = intervals(domain,feature)
        d = sum(b < c or e < a for (_,a,b),(_,c,e)
                in combinations(ranges,2))
        score = 4*d-cost
        if d and score > 0:
            candidates.append((score,feature))
    return sorted(candidates,key=lambda x:(-x[0],x[1]))[0][1] if candidates else None

def feedback(domain, feature, value):
    ranges = intervals(domain,feature)
    if not ranges:
        raise ValueError('unmapped feature')
    if value is None:
        return 'UNRESOLVED', [r[0] for r in ranges]
    compatible = [k for k,a,b in ranges if a <= value <= b]
    return ('COMPATIBLE' if compatible else 'CHALLENGED', compatible)

assert propose('engineering',2) == 'current'
assert propose('geometrics',2) == 'geophysics'
assert propose('geometrics',1) is None
assert intervals('geometrics','current') == []
assert feedback('geometrics','geophysics',8) == ('COMPATIBLE',['L'])
assert feedback('geometrics','geophysics',2) == ('COMPATIBLE',['R'])
assert feedback('geometrics','geophysics',5) == ('CHALLENGED',[])
assert feedback('geometrics','geophysics',0) == ('CHALLENGED',[])
assert feedback('geometrics','geophysics',None) == ('UNRESOLVED',['L','R'])
assert feedback('geometrics','alteration',2) == ('COMPATIBLE',['L','R'])
try:
    propose('geometrics',2,version=2)
except ValueError:
    pass
else:
    raise AssertionError('unregistered version accepted')
db.execute("UPDATE acquisition SET permitted=0 WHERE domain='geometrics' AND feature='geophysics'")
assert propose('geometrics',2) is None
print('Reference assertions passed; no external action executed.')
```

## 10. Interpretation and negative transfer

The experiment demonstrates shared implementation and role-level adaptation in a deliberately aligned fixture. It does not establish transfer effectiveness on independent real-world tasks. Interval compatibility is not a geological discovery or a causal diagnosis. A missing observation remains unresolved, and zero is an actual numeric observation. The acquisition flag is an illustrative eligibility gate, not production authorization.

Negative transfer may arise from incompatible semantics, different causal mechanisms, altered data granularity, missing capabilities, target resource limits, or an inappropriate objective. A discriminating measurement may be expensive, unsafe or unavailable. A source method that works with two disjoint intervals may fail when distributions overlap. Such failures should be stored as transfer residuals rather than hidden by aggregate success rates.

## 11. Qualification and CDE

Evaluate the adapted method against a frozen target baseline, a simple heuristic and a target-only learning strategy under matched resource budgets. Separate development, qualification and post-activation monitoring data; use temporal or spatial separation where appropriate. Measure task utility, information gain where defined, acquisition cost, invalid proposals, abstention, regressions and adaptation effort. Record uncertainty and sample sizes.

A successful synthetic test permits further investigation, not automatic activation. CDE should preserve the original method, pin the base revision, record the candidate delta and qualification evidence, require independent authorization, and support rollback without erasing history. External actions are not necessarily reversible. A failed or inconclusive candidate remains available for investigation but is not an active qualified method.

## 12. Method transfer as a recursive learning object

The transfer procedure itself is a method. Its retrieval queries, role mappings, adaptation choices, qualification outcomes and counterexamples can be organized into Method CCCs and Differential Trees. The system may learn which transfer strategies work under which structural conditions. This connects active imitation to DGML-IFL and GRMI without requiring unbounded recursive self-modification. Meta-level experiments require explicit budgets and independent evaluation.

## 13. Collective learning and multi-center intelligence

Different Brain Units or organizations may retain distinct method repertoires. A residual can trigger a bounded Mountain-Echo-style request for relevant method experience, with source provenance and access controls. Returned methods are candidates, not votes that establish truth. Federation can preserve useful diversity rather than force a single global method tree. Source licensing, confidentiality and evidence dependencies constrain what may be exchanged. Negative results and unresolved alignments are valuable Relay objects.

## 14. Testable hypotheses

| ID | Hypothesis | Baseline and falsification condition |
|---|---|---|
| H-AT-01 | Residual-addressed retrieval improves relevant method retrieval | Generic retrieval; reject if relevance does not improve at matched budget |
| H-AT-02 | Role alignment reduces invalid transfers | Literal copying; reject if invalid transfer rate does not decrease |
| H-AT-03 | Adapted methods reduce target learning cost | Target-only learning; reject if matched utility requires equal or greater resources |
| H-AT-04 | Independent qualification reduces negative transfer | Unqualified admission; reject if regression rate is not reduced |
| H-AT-05 | Retained transfer failures improve future selection | Success-only registry; reject if held-out selection utility does not improve |
| H-AT-06 | Federated retrieval expands qualified method coverage | Local registry; reject if coverage does not improve at matched total cost |

All hypotheses require independent evaluation. The reference fixture is a contract-level demonstration, not evidence for the general hypotheses.

## 15. MVP and open residuals

MVP-0: reproduce the reference fragment and its abstention behavior. MVP-1: bind registered SI-SQL operators to typed Calling Paths with execution provenance. MVP-2: reuse a method across at least two independently defined domains and evaluate against domain-specific baselines. MVP-3: investigate active source retrieval, role mapping and bounded adaptation. MVP-4: investigate qualified growth of transfer methods and federated learning. These latter capabilities remain research objectives.

Open questions include how to measure structural analogy, how to retrieve methods with sparse evidence, how to identify non-transferable causal assumptions, how to compare adaptation costs, and when to retain separate methods rather than merge them. No database engine or LLM is mandated by this extension.

## 16. Related research and Relay invitation

Internal entry points: [RDI-012](../papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md), [RDI-013](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md), [EX-009](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md), [EXT-005](EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md).

Companion research: [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence). Background context: Pan and Yang, *A Survey on Transfer Learning*, IEEE TKDE, 2010; Gentner, *Structure-Mapping: A Theoretical Framework for Analogy*, Cognitive Science, 1983. These are conceptual connections, not claims of equivalence or priority.

Relay contributors are invited to supply independent target tasks, failed analogies, role-alignment algorithms, executable adapters and reproducible matched-budget comparisons. Preserve source and target revisions, evaluation splits and negative outcomes. The planned figure and repository links should be checked during release integration.

**Research principle:** Let residuals address external method experience; imitate structural roles rather than surface forms; adapt under target constraints; qualify before activation; learn from both successful and failed transfers.
