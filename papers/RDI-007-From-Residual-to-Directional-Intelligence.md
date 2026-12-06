# RDI-007 — From Residual to Directional Intelligence

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; empirical validation pending

![Residual-to-direction transformation](../figures/Fig-007-Residual-to-Direction-Transformation.png)

## Abstract

Residual discovery identifies structurally significant differences between a current observation and qualified historical experience. It does not, by itself, determine what should happen next. This paper proposes Directional Intelligence as the capability to transform residuals, competing explanations, objectives, constraints, and available methods into evidence-grounded candidate directions. Four initial direction families are distinguished: Observe, Act, Re-localize, and Evolve. Observation actions acquire information; solution actions attempt to change the world or solve the task. Re-localization changes the experience structures being consulted, while evolution changes the intelligence structures themselves. A direction is neither a prediction nor an authorization to execute. It is a qualified, revisable proposal with explicit scope, provenance, expected effects, and feedback conditions. The proposed architecture combines differential trees, multi-granularity CCC, Two-Ways CCC, SI-SQL interfaces, and hybrid LLM calling intelligence. A minimal numerical example and cross-domain experiments define a path toward falsifiable MVP validation.

## 1. The second RDI question

RDI addresses three coupled questions:

1. What have I missed?
2. What should I do next?
3. What should the intelligence system itself learn?

The first question produces residual objects. The second transforms these objects into directions. The third evaluates whether the experience organization, metric, perspective, or method should change. These are distinct computations, not interchangeable descriptions of a single inference.

A system that detects a missing measurement but cannot propose an appropriate acquisition method has residual intelligence without sufficient directional intelligence. A system that proposes an intervention merely because an observation differs from a historical pattern has direction generation without adequate qualification.

The proposed principle is:

> Discover the residual, qualify the direction, authorize the action, and learn from the outcome.

## 2. Direction as a structural intelligence object

A direction is a structured proposal for a transition from a current state toward a stated objective or toward improved knowledge of that state. It need not be a geometric vector. A SQL query, a measurement request, a diagnostic test, a candidate repair, a change of perspective, and a proposed method branch can all instantiate directions.

Let the decision context be

$$X=(O,\mathcal C,\mathcal R,G,K,M,B),$$

where $O$ is the observation, $\mathcal C$ the candidate experience structures with qualification records, $\mathcal R$ the residual set, $G$ the objectives, $K$ the constraints, $M$ the available methods, and $B$ the resource budget.

The directional computation is a set-valued mapping:

$$\mathcal D=\operatorname{Direct}(X).$$

It may return several competing directions, a request for clarification, or an explicit abstention. The residual alone is not sufficient to define this mapping. Identical residuals can require different directions under different objectives, costs, permissions, and causal assumptions.

## 3. Four initial direction families

| Family | Primary target | Typical result |
|---|---|---|
| Observe | Knowledge of the current state | Measurement, query, evidence request, test |
| Act | External or task state | Candidate intervention, repair, solution step |
| Re-localize | Retrieved experience and comparison context | Alternative CCC, granularity, metric or perspective |
| Evolve | Persistent intelligence structures | Candidate branch, revised method, new perspective |

The families are provisional and composable. An observation may reveal that re-localization is necessary; re-localization may reveal an evolution residual. A composite plan must preserve the qualification and authorization requirements of each component.

Observe and Act primarily serve the current task. Re-localize changes the computational route used for that task. Evolve proposes persistent changes that may affect future tasks. A temporary search adjustment must not silently become a permanent learned rule.

## 4. Observation action versus solution action

An observation action primarily seeks information. A solution action primarily seeks a desired change in the task or world state. The distinction is functional rather than physical: drilling a test borehole changes the environment but can primarily serve observation; replacing a failed component primarily serves repair but may also produce diagnostic evidence.

Observation actions should specify the unknown to resolve, the acquisition method, expected discriminating outcomes, cost, and interpretation rules. Solution actions should specify the objective, prerequisites, intervention assumptions, possible adverse outcomes, and verification method.

The fact that a historical CCC predicts a missing property does not justify making that property true. A prediction of high mineral concentration is a reason to consider sampling, not proof of a deposit. A historical association between a component and a failure is not proof that replacing the component will resolve the failure.

When intervention knowledge is insufficient, Observe or Re-localize may be more defensible than Act. Abstention remains a valid output when none is feasible.

## 5. Residual-to-direction transformation

The initial residual taxonomy from [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md) provides candidate generators, not deterministic rules.

| Residual family | Candidate directions | Qualification question |
|---|---|---|
| Missing | Acquire a measurement or retrieve evidence | Is the missing property relevant and obtainable? |
| Deviation | Verify measurement; investigate or repair | Is the deviation genuine, important, and actionable? |
| Contradiction | Audit provenance; seek discriminating evidence | Which claims are incompatible under the same scope? |
| Sequence | Recover ordering or investigate transition | Is the expected sequence applicable? |
| Coverage | Expand sampling or re-localize | Is current comparison coverage adequate? |
| Novelty | Verify anomaly; search alternatives; propose branch | Is novelty reproducible rather than noise? |

A residual may generate several directions, and one direction may address several residuals. A residual may also require no action if it is immaterial to the objective. Unknown, unavailable, and observed absence must retain their distinct semantics throughout this transformation.

## 6. Two-Ways CCC as a directional computation mechanism

Forward CCC supplies conditional expectations from a candidate experience structure. Inverse CCC searches for conditions, explanations, or missing properties compatible with observed or desired states. Their combination provides a mechanism for proposing directions.

For a qualified experience relation $C$, let $F_C(x)$ denote a forward prediction or constraint set, and $I_C(y)$ denote the set of candidate conditions compatible with $y$. These symbols are abstract interfaces, not a requirement that CCC be a single-valued mathematical function.

For observation direction, inverse computation identifies unresolved conditions that distinguish competing experience structures. Forward computation predicts how candidate observations would affect their compatibility. For solution direction, inverse computation may propose conditions associated with a desired state. Forward computation checks whether proposed transitions are compatible with the available model.

Inverse compatibility is not causal controllability. A solution action additionally requires evidence that the proposed method can influence the relevant conditions, or an explicitly authorized experiment to test that hypothesis. Inverse results may be empty, ambiguous, or incomplete.

Multiple CCCs may participate through Boolean combinations of constraints. Such combinations must preserve scope, provenance, and unknown truth values; unknown must not be silently treated as false. See [RDI-006](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md) for the qualification boundary.

## 7. Multi-granularity direction discovery

Differential trees provide access to experience at several granularities. A global CCC can suggest a broad investigation direction; a subtree CCC can narrow the question; leaf evidence can supply a specific test or counterexample.

The finest granularity is not always the best. Small subtrees may be poorly supported, while global structures may conceal important differences. Direction generation should retain the granularity and qualification scope of every supporting CCC.

A candidate direction supported across multiple nodes can be consolidated only when its semantics, prerequisites, and expected effects agree. Contradictory directions should remain visible. The system may then propose a discriminating observation rather than average incompatible actions.

The same principle applies across perspectives. Metric distances from incompatible spaces must not be combined without an explicit alignment rule. Cross-plane agreement is useful evidence, but correlated evidence must not be counted as independent confirmation.

## 8. Direction qualification and prioritization

Qualification precedes ranking. Hard constraints include authorization boundaries, applicable safety requirements, method availability, evidence scope, and resource feasibility. A high estimated benefit cannot override a failed hard constraint.

For feasible directions, an illustrative ranking function is

$$S(d)=w_g V_g(d)+w_i V_i(d)-w_c C(d)-w_r R(d),$$

where $V_g$ is estimated goal contribution, $V_i$ information value, $C$ resource cost, and $R$ risk. The terms must have documented scales and the weights must reflect the stated objective. This is an optional MVP heuristic, not a universal utility function. Missing estimates should remain unknown; they must not be assigned zero merely to enable ranking.

Where calibrated probabilities and outcome utilities exist, expected value of information can be computed using a decision model. Without them, the system can use transparent qualitative comparisons, worst-case bounds, or candidate separation counts. Such scores must not be presented as probabilities.

If alternatives remain incomparable, return a Pareto set or ask the decision owner to resolve the trade-off. Preserve rejected directions and their reasons for subsequent audit and method learning.

## 9. Reference direction object

```yaml
direction_id: D-001
family: Observe
observation_id: O-001
residual_refs: [R-001]
experience_refs: [CCC-A, CCC-B]
objective: discriminate_between_candidate_experiences
method_ref: measure_C
perspective_version: P-001@1
qualification: candidate
prerequisites: [measurement_available]
expected_outcomes:
  - outcome: C_in_8_to_9
    interpretation: supports_CCC_A
  - outcome: C_in_2_to_3
    interpretation: supports_CCC_B
  - outcome: other
    interpretation: reassess_candidates_and_measurement
cost_estimate: null
risk_assessment: pending
authorization: not_requested
execution_status: not_executed
feedback_contract: record_measurement_and_requalify
```

This is a proposed representation for [SPEC-006](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md). Qualification, authorization, and execution status are separate fields. A qualified direction is not necessarily authorized; an authorized action is not necessarily successful. The evidence and version references must identify reproducible snapshots.

## 10. Minimal numerical example

Reuse the synthetic experience set introduced in [RDI-001](RDI-001-Residual-and-Directional-Intelligence-Overview.md):

| Experience | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

A partition at A=5 yields CCC-A with C in [8,9] and CCC-B with C in [2,3]. For observation O=(2,3,unknown), CCC-A is the stronger candidate under a simple equal-weight distance over A and B. Its C range provides a conditional expectation, not an observed fact.

Consider a second observation O2=(unknown,unknown,unknown) with a task objective of distinguishing the two candidate groups. All three coordinates separate the historical groups. Assume illustrative measurement costs A=3, B=2, C=1 units, with equal reliability and no other constraints. A simple separation-per-cost heuristic gives C the highest priority. These are assumed costs, not measured data.

If C=8 is observed, CCC-A gains support. If C=2, CCC-B gains support. If C=5, neither historical range contains the observation. The correct response is to verify the measurement and reassess experience coverage, not to force membership in the nearest group. The six records are insufficient to establish population-level confidence or causality.

For O=(2,3,unknown), measuring C may also be useful to verify the local expectation. If C=1 is subsequently observed, possible directions include repeating the measurement, searching another perspective, and proposing a candidate experience branch if the discrepancy is independently supported. Automatically changing C to 8 would confuse observation with intervention.

## 11. Reference computational procedure

```text
DIRECT(observation, candidates, residuals, objective, constraints, methods):
    verify observation and evidence versions
    proposals = empty set
    for residual in residuals:
        proposals += generate_from_residual(residual, objective, methods)
    proposals += inverse_CCC_candidates(candidates, objective)
    proposals += discriminating_observation_candidates(candidates)
    for proposal in proposals:
        attach provenance and qualification scope
        evaluate forward consistency and counterevidence
        check prerequisites, hard constraints and method capability
        record qualification and unresolved assumptions
    feasible = retain qualified proposals with satisfied hard constraints
    if feasible is empty:
        return abstention or request for missing decision context
    return rank_or_return_Pareto_set(feasible), audit_records
```

The procedure generates proposals, not external actions. An execution controller separately verifies authorization and current preconditions. For an observation, the feedback updates the observation state and repeats localization and qualification. For a solution action, feedback compares actual outcomes with the stated objective and expected effects. Evolution proposals enter a separate validation and versioning process.

## 12. SI-SQL and in-situ computation

A logical SI-SQL interface can expose directional computation near the historical evidence:

```sql
-- Illustrative SI-SQL extension syntax, not standard SQL.
SELECT * FROM SI_NEXT_OBSERVATION(
    'O-001', 'P-001@1', 'discriminate_candidates'
);

SELECT * FROM SI_NEXT_ACTION(
    'O-001', 'goal-001', 'constraint-set-001'
);
```

These calls should return direction records and evidence references, not execute interventions. Their implementation may use SQL views, table-valued functions, an external structural engine, or a hybrid architecture. The interface does not imply that all SI algorithms are expressible efficiently in SQL.

An evidence-local execution strategy can retrieve candidate CCCs, residuals, and relevant historical records without exporting the entire database. Data locality, latency, and scalability must be measured rather than inferred from the interface. Read-only query generation should use restricted credentials, validated schemas, and bounded resource consumption. Mutation requires separate authorization.

See [RDI-011](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md) and [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md).

## 13. LLM and SI hybrid calling intelligence

An LLM can interpret a natural-language objective, propose candidate methods, generate SQL queries, and explain alternatives. SI components provide explicit evidence localization, residual objects, constraint checks, and qualification records. Neither component alone guarantees correctness.

The proposed calling path is:

```text
Objective interpretation -> SI localization -> residual discovery
 -> method proposal -> SI qualification -> direction selection
 -> authorization -> execution -> feedback
```

The path itself is a learnable object. Failed calls, unnecessary observations, successful counterexample searches, and effective method substitutions can be recorded as method experience. Language Scaling may expand the available proposal vocabulary, while executable SI-SQL interfaces provide a testable method vocabulary. Generated calls must be checked against actual schemas and permissions.

## 14. Cross-domain application

| Domain | Residual | Observe direction | Candidate solution direction |
|---|---|---|---|
| AI Geometrics | Missing geochemical evidence | Request targeted sampling | Revise exploration plan after qualification |
| Legal evidence | Conflicting chronology | Retrieve authenticated records | Revise case hypothesis under professional review |
| Engineering | Unexpected failure signature | Run a diagnostic test | Repair a verified fault using an approved method |
| SQL discovery | Unexplained aggregate discrepancy | Query join cardinality and null coverage | Correct a verified query defect |

The shared computation is residual-to-direction transformation. Domain-specific methods, causal knowledge, safety constraints, and authorization remain separate. Historical similarity is not a substitute for geological, legal, or engineering expertise.

## 15. Direction feedback and growing method intelligence

The result of an executed direction is new experience. A feedback record should distinguish whether the action was executed as specified, whether the expected information or outcome was obtained, whether the residual was resolved, and whether new residuals emerged.

A failed action can reveal a poor method, an incorrect objective interpretation, an unsuitable CCC, a faulty metric, or an execution failure. It does not automatically identify which explanation is correct. Bidirectional residual attribution should preserve these competing hypotheses.

Repeated qualified outcomes can support a method proposal for reuse. Differential organization of direction histories may reveal common successful calling paths and context-dependent differences. Persistent changes should be represented as candidate evolution deltas, validated against counterexamples and held-out cases, and made reversible. No single success or failure should automatically rewrite a mature method.

## 16. MVP experiments and acceptance criteria

MVP-0 should implement the synthetic numerical lab and an explicit direction object. MVP-1 should expose the observation and action proposal interfaces through a minimal SI-SQL adapter. MVP-2 should reuse the same interface in at least two domains with different method registries. Advanced active observation and persistent method evolution are later stages.

Minimum acceptance checks:

- Missing observations remain unknown until evidence is acquired.
- Candidate directions identify their residuals, objectives, evidence, and scope.
- An unqualified or infeasible solution action cannot be promoted by a high ranking score.
- The synthetic candidate-discrimination example selects C under the stated cost assumptions and changes selection when those assumptions change.
- Unexpected measurements trigger reassessment rather than forced classification.
- No proposal is executed merely because it was generated or qualified.
- Feedback is traceable to the original direction and evidence versions.
- The same direction schema works in two domains without embedding domain-specific logic into its core fields.

Evaluation should compare random feasible observation selection, nearest-neighbor guidance, a fixed expert rule baseline, and an LLM-only proposal baseline under identical data access and resource budgets. Report residual resolution, candidate discrimination, observation cost, invalid recommendation rate, abstention, latency, and evidence traceability. For solution actions, report verified task outcomes and adverse outcomes separately. Avoid treating abstention as either automatic success or automatic failure.

## 17. Testable hypotheses and open residuals

| ID | Hypothesis | Possible falsification |
|---|---|---|
| H-RDI-007-A | Residual-guided observation reduces acquisition cost at matched discrimination quality | No improvement over fixed or random feasible selection |
| H-RDI-007-B | Two-Ways CCC qualification reduces unsupported directions | Invalid recommendation rate does not improve at matched coverage |
| H-RDI-007-C | Multi-granularity organization improves direction relevance | Single-granularity baseline performs equally well or better |
| H-RDI-007-D | Shared direction interfaces enable cross-domain reuse | Each domain requires incompatible core semantics |
| H-RDI-007-E | Feedback-based method evolution improves held-out task performance | Gains disappear on held-out cases or introduce unacceptable regressions |

Open research questions include ranking under incomparable objectives, information value without calibrated probabilities, causal qualification of solution actions, distributed direction consolidation, correlated evidence, and the boundary between temporary re-localization and persistent structural evolution. These remain research opportunities, not established capabilities.

## 18. Conclusion

Directional Intelligence is the bridge between discovering a structural residual and deciding what to investigate or attempt next. Its central contribution is not a universal ranking formula, but a reusable computation contract that preserves evidence, uncertainty, objectives, constraints, and feedback across domains.

The four proposed direction families connect external guidance to internal intelligence growth. Observation actions improve knowledge; solution actions pursue qualified objectives; re-localization changes the computational search context; evolution proposes changes to persistent experience and methods.

The next paper, [RDI-008 — Active Observation and Interactive Guidance](RDI-008-Active-Observation-and-Interactive-Guidance.md), develops the iterative observation loop and its stopping conditions.

## Related repository assets

- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [RDI-006 — Two-Ways CCC and Experience Qualification](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [SPEC-006 — Directional Guidance and Action Interfaces](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md)
- [EX-003 — Residual to Direction Transformation Lab](../examples/EX-003-Residual-to-Direction-Transformation-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

All forward references are planned repository assets. The numerical example is synthetic, the API syntax is illustrative, and the proposed architecture has not yet been empirically validated.
