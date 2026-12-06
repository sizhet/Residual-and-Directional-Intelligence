# SPEC-007 — Two-Ways CCC and Qualification Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative specification; implementation and conformance validation pending  
**Profile:** Fixed-perspective numerical MVP, with open structural extensions

![Two-Ways CCC and Experience Qualification](../figures/Fig-006-Two-Ways-CCC-and-Experience-Qualification.png)

## 1. Purpose and scope

This specification defines the logical contracts for forward CCC evaluation, inverse CCC computation, counterevidence discovery, and qualification of structural intelligence objects. It connects candidate localization to residual interpretation, directional guidance, and controlled structural evolution.

The central invariant is that similarity is not qualification. A localized historical structure is a candidate source of intelligence, not an unconditional authority. Qualification is a versioned judgment about a particular object, intended use, evidence snapshot, and scope.

The keywords MUST, MUST NOT, SHOULD, and MAY express requirements of this proposed profile. They do not imply that an implementation already exists or has passed tests.

## 2. Dependencies and boundaries

- [SPEC-001](SPEC-001-Metric-Observation-and-Experience-Schema.md): observation states and evidence identity.
- [SPEC-002](SPEC-002-Perspective-and-Metric-Definition-Interfaces.md): representation compatibility.
- [SPEC-003](SPEC-003-Differential-Tree-and-CCC-Interfaces.md): CCC and differential organization.
- [SPEC-004](SPEC-004-Localization-and-Candidate-CCC-Interfaces.md): candidate discovery and search completeness.
- [SPEC-005](SPEC-005-Structural-Residual-Object-and-Interfaces.md): residual discovery and attribution.
- [SPEC-006](SPEC-006-Directional-Guidance-and-Action-Interfaces.md): direction and independent authorization.
- [RDI-006](../papers/RDI-006-Two-Ways-CCC-and-Experience-Qualification.md): research rationale.

This specification does not define a universal mathematical representation of CCC, a causal discovery engine, or an action execution service. It defines a common contract within which specialized implementations can operate.

## 3. Logical computation model

A CCC revision C has a declared applicability domain D, representation P, evidence membership E, and an evaluation relation R between condition objects X and result objects Y. For a relation-capable implementation:

```text
Forward(C, x) = { y | (x,y) belongs to R_C }
Inverse(C, y) = { x | (x,y) belongs to R_C }
```

These expressions describe logical semantics, not an obligation to enumerate continuous sets. An implementation MAY return intervals, constraints, symbolic expressions, finite candidates, or an explicitly approximate representation.

Forward and inverse computation MUST declare which relation is evaluated. An empirical envelope, a deterministic rule, a statistical model, and a causal model are different relation types. A historical range MUST NOT silently become a universal law.

Forward evaluation produces conditional expectations; inverse evaluation produces compatible candidate conditions. Neither direction alone establishes factual truth, causation, or action authorization.

## 4. Common request contract

| Field | Requirement |
|---|---|
| request_id | Unique invocation identity |
| target_ref | Immutable object revision or expression reference |
| perspective_ref, metric_ref | Pinned compatible revisions |
| evidence_snapshot_ref | Immutable evidence scope |
| intended_use | Explicit question or downstream purpose |
| condition_constraints | Known conditions and their observation states |
| result_constraints | Known or requested result conditions |
| policy_ref | Versioned evaluation and qualification policy |
| budget | Search, time, and resource bounds |
| caller_ref | Authorized caller identity |

A request MUST identify its intended use. Qualification for suggesting a measurement does not automatically qualify an intervention. All input references MUST be resolvable within the authorized snapshot. A representation mismatch MUST be rejected or resolved through a qualified bridge.

## 5. Forward CCC contract

The forward evaluator MUST return the conditional result representation, applicability checks, evidence references, comparison coverage, unresolved conditions, relation type, and evaluation completeness.

A partial condition object MUST NOT be completed by silently inserting historical averages. An evaluator MAY return multiple conditional expectations indexed by alternative completions. Any imputed value MUST be labeled as such and MUST NOT become an observed value.

For the MVP, an empirical interval envelope is an acceptable result representation. It MUST identify feature-level support counts and distinguish observed historical range from a prediction interval with calibrated statistical coverage.

Forward evaluation is a logical operation of the CCC engine. It may be exposed through `SI_CCC` with an explicit evaluation mode or performed internally by `SI_QUALIFY`. This specification does not introduce an additional core SI-SQL operator.

## 6. Inverse CCC contract

`SI_INVERSE_CCC` accepts a target CCC revision or supported expression, desired or observed result constraints, known condition constraints, and a search policy.

Each returned alternative MUST include:

- candidate condition constraints and unresolved variables;
- supporting and conflicting evidence references;
- applicable relation and representation revisions;
- feasibility and approximation information;
- search scope and completeness;
- a distinction between observed conditions and inferred candidates.

The result MUST distinguish a proven empty feasible set from an empty result caused by insufficient evidence, unsupported inversion, or exhausted budget. Multiple alternatives MUST remain distinct unless a declared equivalence rule justifies their consolidation.

For a deterministic exact relation, a returned inverse candidate MUST satisfy the declared relation. For approximate inversion, tolerance and residual error MUST be exposed. Round-trip consistency is an implementation check, not proof that the relation is correct in the world.

## 7. Observation-state semantics

| State | Evaluation behavior |
|---|---|
| OBSERVED | Compare using the declared feature semantics |
| OBSERVED_ABSENT | Compare a scoped absence assertion when supported |
| MISSING | Record an unmet observation requirement |
| UNKNOWN | Preserve uncertainty; do not infer absence |
| NOT_APPLICABLE | Exclude only under a declared applicability rule |

Coverage MUST be computed against a declared eligible comparison scope. Zero comparable weight MUST yield insufficient comparison, not zero distance. Observed absence MUST NOT be converted to numerical zero unless the feature definition explicitly establishes that encoding.

## 8. Counterevidence and two-way coupling

Forward and inverse evaluators SHOULD be coupled through an explicit comparison trace:

```text
localized candidate
  -> forward conditional expectations
  -> compare with observed results
  -> inverse candidate conditions
  -> compare with known conditions
  -> retrieve relevant counterevidence
  -> qualification decision and residual references
```

The counterevidence search MUST record the query scope, searched partitions, exclusions, budget, and completeness. Failure to find counterevidence in a partial search MUST NOT be represented as proof of absence.

Evidence reused across forward, inverse, and residual calculations MUST retain common identity. Multiple references to the same source MUST NOT be counted as independent support. Conflicting evidence MUST remain inspectable even when an aggregate score is returned.

## 9. Qualification targets and policies

`SI_QUALIFY` MUST accept a typed target and a policy appropriate to that target.

| Target | Required checks beyond structural similarity |
|---|---|
| Experience / CCC | Scope, support, coverage, contradictions |
| Residual interpretation | Comparison contract, attribution evidence, uncertainty |
| Direction | Preconditions, feasibility, intended use, constraints |
| Rule | Antecedent and consequent semantics, counterexamples |
| Method / Calling Path | Executability, dependencies, evaluation evidence |
| Evolution proposal | Base revision, regression tests, rollback and governance |

The policy MUST specify hard constraints separately from optional ranking preferences. A high aggregate score MUST NOT override a failed hard constraint. Thresholds MUST be versioned and justified for the intended use. No score may be labeled a probability without a defined and validated probabilistic interpretation.

## 10. Qualification result contract

The following logical outcomes are proposed for the experience qualification profile. Target-specific profiles MAY use their own status vocabulary with an explicit mapping; direction lifecycle and execution authorization remain separate.

| Outcome | Meaning |
|---|---|
| QUALIFIED | Required checks pass for the declared use and scope |
| CONDITIONALLY_QUALIFIED | Use is limited to explicit, enforceable conditions |
| INSUFFICIENT_EVIDENCE | Required evidence or comparison is unresolved |
| DISQUALIFIED | A decisive incompatibility or policy violation is established |
| CONFLICTED | Material evidence conflicts remain unresolved |

Execution status (success, partial, invalid, failed) MUST be stored independently of the qualification outcome. A failed execution MUST NOT fabricate a substantive judgment. Conditional qualification MUST NOT permit an action whose preconditions are not satisfied.

A QualificationRevision MUST contain the target revision, intended use, policy revision, evidence snapshot, outcome, scope, condition checks, evidence references, residual references, search completeness, evaluation time, and predecessor reference when applicable. Qualification MUST be reassessed when material dependencies change; historical judgments remain available for audit.

## 11. Boolean combinations of CCCs

An optional extension represents CCC relations as typed predicates over compatible variables:

```text
Expression := CCCPredicate | AND(Expression, Expression)
            | OR(Expression, Expression) | NOT(Expression)
```

For exact predicates over the same declared universe, AND corresponds to intersection and OR to union of feasible sets. NOT requires an explicit universe and a defined negation semantics. For incomplete observations, the engine MUST distinguish unknown from false; an MVP extension MAY use strong Kleene three-valued logic.

Inversion of a compound expression MUST preserve variable bindings, shared constraints, and evidence dependencies. Independent inversion of operands followed by a Cartesian product is not generally correct. The engine MAY use constraint solving, search, or symbolic methods and MUST report unsupported expressions rather than silently approximate them.

Boolean composition of empirical CCC predicates does not by itself establish causal rules. This extension is a research opening for Growing Rule and Method Intelligence, not a mandatory MVP solver.

## 12. SI-SQL logical interfaces

```text
SI_CCC(scope_ref, profile_ref, options) -> ResultEnvelope<CCCResult>
SI_INVERSE_CCC(target_ref, result_constraints, condition_constraints,
               policy_ref, options) -> ResultEnvelope<InverseResult>
SI_QUALIFY(target_ref, intended_use, policy_ref,
           evidence_snapshot_ref, options) -> ResultEnvelope<QualificationRevision>
SI_EXPLAIN(result_ref, options) -> ResultEnvelope<Explanation>
```

These signatures are logical candidates for consolidation in [SPEC-008](SPEC-008-SI-SQL-API-Core-Specification.md). They do not prescribe a SQL dialect. Forward evaluation uses a declared `SI_CCC` mode or the internal evaluator. `SI_LOCALIZE` supplies candidates and `SI_RESIDUAL` supplies structured comparisons. The core operator set is not enlarged.

The common envelope MUST include request identity, execution status, payload or typed error, pinned revisions, provenance, completeness, and resource usage. Explanation MUST distinguish computed results from caller interpretation. None of these operators authorizes an external action.

## 13. Reference numerical example

Use the synthetic historical points from the RDI reference profile:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The fixed tree splits on A < 5. The left empirical envelope has A in [2,3], B in [3,4], C in [8,9]; the right envelope has A in [8,9], B in [7,8], C in [2,3]. The envelope is a deliberately coarse Cartesian approximation, not the exact joint relation.

For observation (2,3,UNKNOWN), forward evaluation of the left envelope proposes C in [8,9]. Under equal weights the observed feature coverage is 2/3. Inverse evaluation for C=8 returns the left condition envelope; it does not prove a unique A or B. If exact historical membership is requested instead, the matching pairs are (2,3) and (2,4).

A synthetic policy for proposing a low-cost measurement requires compatible representation, at least two observed features, three supporting historical members, and no known decisive conflict. Under this policy the left CCC can be qualified for proposing measurement of C, subject to the declared search scope. It is not qualified to assert C=8 or authorize an intervention.

If C is subsequently observed as 1, its distance to the left C interval is 7 in raw feature units. The inverse search for C=1 finds no compatible envelope in the two listed groups. With exhaustive evaluation of these groups this is an empty result within the model, not proof of impossibility in the world. The system records a deviation and a candidate novelty residual, checks measurement quality and context, and reassesses qualification. It MUST NOT automatically create a new CCC branch.

## 14. Reference qualification controller

```text
qualify(request):
    validate references, permissions, policy, and representation
    pin evidence snapshot and target revision
    evaluate forward relation where supported
    evaluate inverse relation where relevant and supported
    compare observations under the declared comparison contract
    search counterevidence within budget
    collect residuals, unresolved checks, and evidence identities
    apply hard constraints and target-specific decision policy
    persist immutable qualification revision and execution trace
    return envelope with completeness and limitations
```

A policy MUST define which checks are required. Unsupported optional checks MAY be skipped with reasons; unsupported required checks prevent unconditional qualification. Budget exhaustion MUST be visible and MUST NOT be converted to a pass. Deterministic tie-breaking SHOULD be used where alternatives are ranked.

## 15. Persistence and in-situ execution

Illustrative relational projection (not a selected database dialect):

```sql
CREATE TABLE qualification_revision (
    revision_id VARCHAR(128) PRIMARY KEY,
    target_revision_ref VARCHAR(128) NOT NULL,
    target_type VARCHAR(64) NOT NULL,
    intended_use VARCHAR(256) NOT NULL,
    policy_revision_ref VARCHAR(128) NOT NULL,
    snapshot_ref VARCHAR(128) NOT NULL,
    execution_status VARCHAR(32) NOT NULL,
    outcome VARCHAR(64),
    scope_ref VARCHAR(128) NOT NULL,
    trace_ref VARCHAR(128) NOT NULL,
    predecessor_ref VARCHAR(128),
    evaluated_at TIMESTAMP NOT NULL
);
CREATE TABLE qualification_evidence (
    qualification_ref VARCHAR(128) NOT NULL,
    evidence_revision_ref VARCHAR(128) NOT NULL,
    role VARCHAR(32) NOT NULL,
    PRIMARY KEY (qualification_ref, evidence_revision_ref, role),
    FOREIGN KEY (qualification_ref)
        REFERENCES qualification_revision(revision_id)
);
```

Production schemas MUST enforce referential integrity for all typed references, access controls, valid status combinations, and immutable revision semantics. The execution engine SHOULD evaluate evidence-local predicates near authorized data where practical. Data movement and execution cost SHOULD be measured rather than assumed to improve merely because SQL is used.

## 16. Evolution and governance

A qualification failure is a potential intelligence source. The engine MAY propose additional observations, re-localization, representation correction, or CDE evolution. Attribution MUST distinguish observation-side, experience-side, representation-side, joint, and unresolved explanations.

A proposed rule, method, or CCC revision MUST be evaluated independently of the evidence used to construct it where feasible. Regression tests SHOULD include prior qualified cases and counterexamples. A candidate evolution MUST NOT activate itself through a qualification result alone. Activation requires the governance contract and rollback capability appropriate to the target.

## 17. Conformance tests

All tests below are proposed acceptance fixtures; none is reported as executed.

| ID | Fixture | Required behavior |
|---|---|---|
| Q01 | Compatible complete condition | Return scoped forward result |
| Q02 | Missing condition | Preserve missing state and alternatives |
| Q03 | Unknown vs observed absence | Distinguish semantics |
| Q04 | Zero comparable weight | Report insufficient comparison |
| Q05 | Incompatible metric revision | Reject or use qualified bridge |
| Q06 | Multiple inverse solutions | Preserve distinct alternatives |
| Q07 | Exact empty feasible set | Declare empty within complete scope |
| Q08 | Budget-exhausted empty search | Report partial, not proven empty |
| Q09 | Unsupported inverse operation | Return typed unsupported status |
| Q10 | Approximate inverse | Expose tolerance and error |
| Q11 | Duplicate evidence reference | Do not count as independent support |
| Q12 | Decisive hard constraint failure | Prevent qualification despite high score |
| Q13 | Unresolved material conflict | Preserve conflicting evidence |
| Q14 | Conditional qualification | Enforce explicit conditions |
| Q15 | Changed evidence revision | Reassess; preserve old judgment |
| Q16 | Unauthorized evidence | Prevent disclosure and use |
| Q17 | Failed computation | No fabricated qualification outcome |
| Q18 | Qualified measurement proposal | No implicit execution authorization |
| Q19 | Synthetic C=1 counterexample | Record residual; no automatic branch |
| Q20 | Boolean extension, if supported | Preserve bindings and unknown semantics |

Q01–Q19 are required for the reference profile; Q20 is required only when the optional Boolean extension is advertised. Each test report MUST record implementation version, input fixture, expected and actual outputs, and pass/fail status.

## 18. MVP acceptance and open research

The initial MVP is accepted for this specification only after the required tests pass on reproducible fixtures, the two-way trace can be inspected, and downstream residual and direction services can consume the typed results without conflating qualification with authorization. A fixed perspective, numerical envelope, deterministic policy, and bounded search are sufficient for this initial profile.

Open research includes joint structural relations beyond interval envelopes, scalable inverse search, Boolean CCC composition, calibrated uncertainty, cross-perspective qualification, causal intervention qualification, and learning qualification methods from counterexamples. Cross-domain reuse and data-local performance remain empirical questions.

**Core principle:** Localize by similarity, evaluate in both directions, qualify by evidence, and preserve the unresolved alternatives that can drive further intelligence growth.

Next: [SPEC-008 — SI-SQL API Core Specification](SPEC-008-SI-SQL-API-Core-Specification.md).
