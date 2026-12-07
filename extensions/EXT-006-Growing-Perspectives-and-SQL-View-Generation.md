# EXT-006 — Growing Perspectives and SQL View Generation

**Residual and Directional Intelligence (RDI) | Research Extension | v0.1.0**

Status: proposed research direction with a bounded synthetic reference experiment. This extension does not amend the normative core specifications.

![Multi-perspective and cross-plane intelligence](../figures/Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png)

## 1. Research motivation

A system may fail to explain an observation not because it lacks data or a competent search algorithm, but because its current representation makes the relevant distinction invisible. A Perspective is therefore not merely a configuration supplied before computation. It is a potential object of intelligence and learning.

RDI asks what has been missed, what should be done next, and what the intelligence system should itself learn. The third question includes learning which spaces, relationships and observation scopes should be constructed. This extension investigates the generation of executable SQL views as one concrete route toward that capability.

The MVP retains manually registered, version-pinned Perspectives. Autonomous generation and qualification are subsequent research tasks, not prerequisites for the initial implementation.

## 2. Perspective is more than a SQL view

A Perspective defines a semantic observation scope, feature identities, transformations, eligibility and missing-state policies, metric references, and applicability conditions. A SQL view can implement part of its data projection or relational transformation. It cannot by itself establish semantic validity, metric validity, evidence quality or permission to access the underlying data.

A single Perspective may depend on several views; a view may support several Perspectives. A generated view is not automatically a registered Perspective. The distinction preserves the separation between the SQL interface, structural execution engine and evidence storage established in RDI-011 and SPEC-008.

## 3. Three levels of perspective intelligence

| Level | Candidate operation | Qualification requirement |
|---|---|---|
| Selection | Choose an existing registered Perspective | Task applicability and evidence coverage |
| Composition | Combine compatible features or aligned scopes | Semantic bridge, dependency and metric checks |
| Generation | Propose a new projection, relation or transformation | Independent evaluation and lifecycle approval |

Selection should be tested before generation. A new Perspective is justified only if it addresses an identified limitation at acceptable cost. Keeping several complementary Perspectives may be preferable to constructing a single larger representation.

## 4. Residual-driven generation

The six residual types of SPEC-005 remain unchanged. Representation is an investigation locus, not a seventh residual type. A coverage residual may indicate unavailable observations, an inappropriate projection, or both. Contradictory candidate explanations may indicate an inadequate bridge rather than defective raw evidence.

A generation procedure should:

1. Preserve the original observation, execution trace and residual.
2. Localize the limitation to candidate observation, experience, representation or method objects.
3. Search registered Perspectives and reusable generation methods.
4. Propose a bounded view definition and associated Perspective revision.
5. Validate semantics, access, temporal scope, resource limits and metric compatibility.
6. Compare with frozen baselines on independent evidence.
7. Submit a qualified proposal for independently authorized activation, or retain the unresolved residual.

No residual alone establishes that a new view is necessary.

## 5. SQL view generation vocabulary

Candidate transformations include projection, filtering, authorized joins, grouping, temporal windows, derived features and explicit missing-state projections. Each transformation has a semantic contract and a possible information loss.

Projection may hide a discriminating feature. Filtering may introduce selection bias. Joins may multiply evidence or silently discard unmatched records. Aggregation may hide minority structures. Temporal windows may introduce future leakage. Derived features may change units or imply unsupported causal relationships.

A generation method must record these risks, the intended row grain, source dependencies, and the distinction between observed absence, missing, unknown and not applicable. SQL NULL alone does not encode all five observation states of SPEC-001.

## 6. Candidate Perspective object

The following is an illustrative extension object, not a new normative schema. References identify immutable revisions.

```json
{
  "proposal_id": "perspective-proposal-006",
  "base_perspective_ref": "P0@1",
  "candidate_perspective_ref": "PC@1",
  "residual_refs": ["residual-ambiguity@1"],
  "view_template_ref": "project-ac@1",
  "source_snapshot_ref": "synthetic-history@1",
  "feature_ids": ["A", "C"],
  "metric_ref": "masked-rms-ac@1",
  "row_grain": "observation_revision",
  "state": "CANDIDATE",
  "qualification_ref": null,
  "authorization_ref": null
}
```

The full production object must additionally bind feature definitions, observation-state semantics, decision cutoff, principal, policy, provenance, evaluation protocol and resource budget. The SQL text or compiled representation must be versioned and digestible. A digest establishes identity, not truth or safety.

## 7. LLM and SI hybrid generation

An LLM may propose candidate feature sets, view templates and Calling Paths using the executable method vocabulary described in EXT-005. The controller resolves semantic identities against an allowlisted registry and checks types, dependencies, permissions and budgets. The execution engine evaluates the approved candidate in an isolated read-only data context.

Untrusted generated SQL must not be executed directly. A production implementation should parse and validate a restricted AST, resolve authorized identifiers, bind values, prohibit unauthorized functions and side effects, enforce row and column policies, and impose execution limits. A view definition does not grant access. Creating or activating a persistent view is a separate authorized operation.

Actual execution evidence, rather than the LLM's proposed path or private reasoning, becomes the learning record.

## 8. Synthetic experiment: an invisible distinction

Consider historical observations with identical A values but two distinct C regimes. The independent synthetic labels L and R are evaluation targets, not metric features.

| ID | A | C | Label |
|---|---:|---:|---|
| h1 | 2 | 8 | L |
| h2 | 3 | 9 | L |
| h3 | 2 | 2 | R |
| h4 | 3 | 3 | R |

P0 projects A only. PC projects A and C. Both are fixed candidate definitions in this experiment. The history is used to construct class-conditioned reference profiles; labels are supplied externally, not discovered by the algorithm. The independent synthetic holdout contains (2,8,L), (3,9,L), (2,2,R), (3,3,R) under separate observation IDs. This deliberately simple fixture tests interface behavior, not real-world generalization.

P0 yields identical class centroids and cannot discriminate. PC yields distinct centroids. When C is unknown, PC must retain ambiguity rather than manufacture a value. An observation of zero is a real numeric value, not missing evidence. A nearest-centroid candidate is not necessarily qualified: an out-of-range observation may challenge all reference profiles.

## 9. Executable reference experiment

The following standard-library Python program uses SQLite to simulate two registered view templates and a bounded evaluation. It does not execute LLM-generated SQL, implement a full SI-SQL runtime or authorize external actions.

```python
import sqlite3
import math

with sqlite3.connect(':memory:') as db:
    db.execute('CREATE TABLE history(id TEXT PRIMARY KEY, a REAL, c REAL, label TEXT)')
    db.executemany('INSERT INTO history VALUES (?,?,?,?)', [
        ('h1',2,8,'L'), ('h2',3,9,'L'),
        ('h3',2,2,'R'), ('h4',3,3,'R')])
    # Trusted, fixed templates; not arbitrary generated SQL.
    db.execute('CREATE VIEW p0 AS SELECT id,a,label FROM history')
    db.execute('CREATE VIEW pc AS SELECT id,a,c,label FROM history')
    registry = {
        'P0@1': ('p0', ('a',)),
        'PC@1': ('pc', ('a','c')),
    }
    def profiles(ref):
        view, features = registry[ref]
        aggregates = ','.join('AVG('+f+')' for f in features)
        rows = db.execute('SELECT label,'+aggregates+
                          ' FROM '+view+' GROUP BY label ORDER BY label')
        return {row[0]: row[1:] for row in rows}

    def locate(ref, observation):
        _, features = registry[ref]
        known = [i for i,f in enumerate(features)
                 if observation.get(f) is not None]
        coverage = len(known)/len(features)
        if not known:
            return (), coverage
        distances = {label: math.sqrt(sum(
            (observation[features[i]]-center[i])**2 for i in known
        )/len(known)) for label,center in profiles(ref).items()}
        best = min(distances.values())
        return tuple(k for k,v in distances.items()
                     if math.isclose(v,best,abs_tol=1e-12)), coverage

    holdout = [('v1',2,8,'L'), ('v2',3,9,'L'),
               ('v3',2,2,'R'), ('v4',3,3,'R')]
    assert not ({r[0] for r in holdout} & {'h1','h2','h3','h4'})
    def evaluate(ref):
        outcomes = [locate(ref,{'a':a,'c':c})[0]
                    for _,a,c,_ in holdout]
        return sum(o==(r[3],) for o,r in zip(outcomes,holdout))

    assert evaluate('P0@1') == 0
    assert evaluate('PC@1') == 4
    assert locate('PC@1',{'a':2,'c':None}) == (('L','R'),0.5)
    assert locate('PC@1',{'a':2,'c':0}) == (('R',),1.0)
    assert locate('PC@1',{}) == ((),0.0)
    assert locate('P0@1',{'a':2}) == (('L','R'),1.0)
    ranges = dict((label,(lo,hi)) for label,lo,hi in db.execute(
        'SELECT label,MIN(c),MAX(c) FROM pc GROUP BY label'))
    assert ranges == {'L':(8,9),'R':(2,3)}
    def residual(value, interval):
        if value is None:
            return None
        lo,hi = interval
        return value-lo if value<lo else value-hi if value>hi else 0
    assert residual(0,ranges['R']) == -2
    assert residual(None,ranges['R']) is None
    try:
        profiles('unregistered@1')
    except KeyError:
        pass
    else:
        raise AssertionError('Unregistered perspective accepted')
    # Evaluation never activates a candidate.
    active = 'P0@1'
    candidate = 'PC@1'
    qualified_for_fixture = evaluate(candidate)>evaluate(active)
    assert qualified_for_fixture and active=='P0@1'
    print('Unique correct localization:', evaluate(active), evaluate(candidate))
    print('All reference assertions passed; active revision:', active)
```

The fixture uses None only as an unknown-value shorthand. It does not implement the complete observation-state model. The view includes labels solely for constructing the synthetic reference profiles; labels are excluded from the metric and must not be available as target features at inference time.

## 10. Interpretation and counterexamples

The expected unique correct localization count is 0/4 for P0 and 4/4 for PC. P0 abstains through ties rather than making four incorrect predictions. PC has 50% feature coverage when C is unknown; both candidates remain. At C=0 the nearest candidate is R, but its signed interval residual is -2, so nearest does not imply compatible.

The result demonstrates the value of an available discriminating feature in a constructed fixture. It does not establish that automatic feature generation works, that extra features always improve performance, or that the candidate generalizes. Identical feature vectors recur in the holdout by design; independent real-world validation requires stronger separation by source, time, entity or experimental condition.

A counterexample to indiscriminate expansion is a noisy or unavailable C feature. Another is a derived feature that encodes the target label or future outcome. A third is a join that duplicates one observation into many apparent independent examples. All may produce misleading evaluation results.

## 11. Qualification and lifecycle

A proposed Perspective should be evaluated against the active revision, existing alternative Perspectives and a simple baseline under comparable data access and budgets. Evaluate discrimination, coverage, abstention, false qualification, resource cost, stability and performance on minority scopes. Keep development evidence separate from final evaluation evidence.

Use CANDIDATE, ACTIVE, SUSPENDED and RETIRED registry states as in SPEC-002. A successful test produces evidence for qualification, not activation. Activation requires independent authorization, compatible dependency revisions and a check against the expected active version. Preserve prior trees, CCCs, metrics and view definitions; rebuild or migrate derived structures explicitly. Rollback restores a compatible active reference without erasing audit history.

## 12. Multi-perspective organization and bridges

A new Perspective may complement rather than replace an existing one. Use explicit bridges to compare compatible scopes and semantic features. Do not average distances across incompatible metric spaces or count shared evidence as independent support. A SQL join is not itself a qualified semantic bridge.

Cross-plane residuals may trigger targeted evidence retrieval or a joint Perspective proposal. Retain unresolved contradictions if the bridge cannot establish alignment. This connects to Mountain-Echo Search and multi-plane organizational intelligence as a research direction, not a demonstrated equivalence.

## 13. Perspective generation as method learning

Store generation methods as versioned Calling Paths: triggering residual, candidate feature transformations, view template, preconditions, rejected alternatives, evaluation results and resource costs. Organize these method experiences using differential trees and CCC where their semantics support such organization.

Forward CCC may suggest which generation methods worked under similar limitations. Inverse CCC may identify candidate preconditions or missing evidence for a desired discrimination capability. Neither establishes causality. Active imitation can transfer a successful projection or join pattern into another domain, but its feature semantics, authorization and effectiveness must be qualified anew.

Language Scaling may thus include the growth of a qualified repertoire of executable representation methods, not merely more SQL tokens or more views.

## 14. SI-SQL integration and staged implementation

Use existing core operators: SI_METRIC_ENCODE for registered representations; SI_DISTANCE and SI_LOCALIZE for comparison; SI_BUILD_DIFF_TREE and SI_CCC for derived organization; SI_RESIDUAL for limitations; SI_COMPARE_PERSPECTIVES for qualified comparison; SI_QUALIFY and SI_EXPLAIN for evidence-based evaluation; SI_NEXT_ACTION for an evolution proposal. SI_UPDATE_TREE proposes compatible structural changes rather than activating them.

View compilation, registration and authorization belong to the control plane. No additional mandatory operator is introduced here. MVP-0 through MVP-2 use fixed registered views and shared contracts. MVP-3 can evaluate bounded candidate templates and multi-perspective selection. MVP-4 may investigate residual-driven generation and method growth, subject to evidence and governance.

## 15. Testable hypotheses

| ID | Hypothesis | Baseline and falsification criterion |
|---|---|---|
| H-GP-01 | Residual-guided selection improves discrimination | Compare fixed perspective under equal access; reject if no held-out gain |
| H-GP-02 | Qualified composition improves coverage without excess false qualification | Compare best single view; reject if false qualification exceeds preset tolerance |
| H-GP-03 | Bounded template generation reduces representation design effort | Compare manual design at matched quality; reject if total cost is not lower |
| H-GP-04 | Explicit lineage and row-grain checks reduce join-induced evidence inflation | Compare unchecked generation on injected duplication cases; reject if error rate is not reduced |
| H-GP-05 | Versioned activation and rollback protect existing capabilities | Compare uncontrolled replacement; reject if regression recovery is not improved |
| H-GP-06 | Qualified generation-method transfer reduces target-domain learning cost | Compare learning from scratch under matched evaluation; reject if no cost benefit at matched quality |

Pre-register thresholds, splits and resource budgets before experiments. Report negative results, abstentions and unresolved residuals. These hypotheses remain open.

## 16. Relay invitation and related repository assets

Priority relays include a restricted SQL template compiler, temporal leakage checks, row-grain and lineage validation, independent cross-domain benchmarks, and evaluation of the trade-off between perspective proliferation and structural distinction. Investigate whether a useful generation method can be transferred from AI Geometrics to engineering or MI-SESI without transferring incompatible domain semantics.

Read [RDI-009](../papers/RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md), [RDI-011](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md), [SPEC-002](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md), [EX-008](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md), and [EXT-005](EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md). Figure and repository links refer to the planned v0.1.0 layout.

**Research principle:** Learn not only how to compute within a representation, but also when to propose, qualify, retain or evolve the representation itself.
