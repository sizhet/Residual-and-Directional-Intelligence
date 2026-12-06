# SPEC-006 — Directional Guidance and Action Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending.

## 1. Purpose and scope

This specification defines the contract that transforms structural residuals into candidate directions, qualified guidance, authorized actions, and attributable feedback. It answers the second RDI question, “What should I do next?”, while retaining a separate route for the third question, “What should the intelligence system itself learn?”

The contract covers observation requests, solution proposals, re-localization requests and structural evolution proposals. It does not define a universal utility function, prove causal effects, or grant permission to execute an external action. It applies to human-guided and LLM–SI hybrid callers alike.

Related documents: [RDI-007](../papers/RDI-007-From-Residual-to-Directional-Intelligence.md), [RDI-008](../papers/RDI-008-Active-Observation-and-Interactive-Guidance.md), [RDI-013](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [SPEC-005](SPEC-005-Structural-Residual-Object-and-Interfaces.md), [SPEC-007](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md).

![Residual-to-direction transformation](../figures/Fig-007-Residual-to-Direction-Transformation.png)

## 2. Normative conventions

MUST and MUST NOT identify mandatory requirements of the initial reference profile. SHOULD identifies a recommended requirement from which an implementation may depart with a recorded justification. MAY identifies an optional capability. These requirements are proposed, not a claim that an implementation already conforms.

All object references MUST resolve to immutable revisions within an authorized snapshot. The logical types and signatures below are backend-neutral; physical SQL syntax and transport bindings are deferred to [SPEC-008](SPEC-008-SI-SQL-API-Core-Specification.md). Evidence and execution governance are further specified in [SPEC-009](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md).

## 3. Separation of responsibilities

| Stage | Output | Boundary |
|---|---|---|
| Residual discovery | StructuralResidualRevision | Difference is not a prescription |
| Direction generation | DirectionRevision | Proposal is not qualification |
| Direction qualification | DirectionQualification | Applicability is not authorization |
| Authorization | ActionAuthorization | Permission is not successful execution |
| Execution | ActionExecution | Execution is not proof of benefit |
| Feedback | ActionFeedback | Outcome is not automatic method validation |

A caller MUST preserve these distinctions even if several stages run in one transaction. A direction MAY be presented as conditional guidance before qualification, but MUST be visibly identified as such. No caller, including an LLM, may bypass authorization by describing an action as an observation.

## 4. Direction families

| Family | Target | Typical output |
|---|---|---|
| `OBSERVE` | Evidence or observation state | Measurement, question, read-only query, verification request |
| `ACT` | External task or world state | Candidate solution or intervention |
| `RE_LOCALIZE` | Candidate experience or search scope | Broaden, refine or change the localization path |
| `EVOLVE` | Experience, CCC, tree, perspective, rule or method | Versioned evolution proposal |

Each direction MUST have one primary family. Composite directions MUST be represented by explicit dependencies among individual directions rather than by ambiguous action labels. An observation that changes the world (e.g., drilling or destructive testing) MUST declare its physical side effects. A re-localization operation MAY run automatically under an existing read-only execution policy. An evolution proposal MUST NOT directly activate a new structural revision.

## 5. Direction object contract

`DirectionRevision` is an immutable proposal, not a command.

| Field | Logical type | Requirement |
|---|---|---|
| direction_id, revision_id | identifier | Stable identity and immutable revision |
| family | enum | One of section 4 |
| residual_refs | list of revision refs | Nonempty for residual-driven guidance |
| candidate_ccc_refs | list of revision refs | May be empty; reason required when relevant |
| observation_ref | revision ref | Current observation snapshot |
| perspective_ref, metric_ref | revision refs | Comparison semantics |
| objective_ref, policy_ref | revision refs | Goal and applicable constraints |
| target_ref | typed reference | Object or scope to observe, act upon, search or evolve |
| proposed_operation | typed operation | Registered operation and validated parameters |
| prerequisites | list of predicates | Explicit preconditions |
| expected_information | structured description | Possible evidence gain, if relevant |
| expected_effect | structured description | Conditional outcome, not guaranteed effect |
| evidence_refs | list of revision refs | Supporting and conflicting evidence |
| unresolved_refs | list of references | Unknowns, conflicts and limitations |
| resource_estimate | structured quantity | Units, estimate source and uncertainty |
| risk_and_side_effects | structured description | Including privacy and external effects |
| dependencies | list of direction refs | Ordering and alternatives |
| method_ref | revision ref | Generation method and parameters |
| snapshot_ref | revision ref | Reproducible input scope |

A direction MUST identify why it is proposed. An unavailable estimate MUST be represented as unknown, not zero. A direction MUST NOT silently turn a candidate CCC into qualified experience. Direction identity MUST NOT be derived solely from natural-language wording.

## 6. Residual-to-direction transformation

The following mapping is a default proposal policy, not a deterministic inference rule.

| Residual type | Candidate directions | Required distinction |
|---|---|---|
| MISSING | OBSERVE | Required but unavailable evidence |
| DEVIATION | OBSERVE, ACT, RE_LOCALIZE | Measurement error versus meaningful difference |
| CONTRADICTION | OBSERVE, RE_LOCALIZE, EVOLVE | Resolve competing assertions before intervention |
| SEQUENCE | OBSERVE, ACT, RE_LOCALIZE | Verify temporal and dependency constraints |
| COVERAGE | OBSERVE, RE_LOCALIZE | Expand evidence or comparison scope |
| NOVELTY | OBSERVE, RE_LOCALIZE, EVOLVE | Novelty is not established by incomplete search |

Attribution from SPEC-005 MUST inform the target of the proposal. Observation-side residuals may motivate additional observation; experience-side residuals may motivate a candidate structural delta. Representation-side and joint attribution may require alternative perspectives or metric definitions. Unresolved attribution SHOULD generate discriminating observations rather than a forced correction.

A generator MAY return no direction. It MUST report whether this means no eligible proposal within a completed search, insufficient evidence, exhausted budget, or execution failure.

## 7. Two-Ways CCC and qualification

Forward CCC supports conditional expectations under declared applicability conditions. Inverse CCC supports candidate conditions or explanations compatible with a desired or observed outcome. Neither establishes causality merely by structural similarity. Multiple solutions, no solution and insufficient evidence MUST remain distinguishable.

A `DirectionQualification` MUST reference the exact direction revision, qualification method revision, evidence snapshot, evaluated constraints, supporting and conflicting evidence, unresolved prerequisites and permitted scope. Its proposed result vocabulary is:

- `QUALIFIED`: the declared direction criteria are satisfied within the stated scope.
- `CONDITIONAL`: additional explicit prerequisites remain.
- `REJECTED`: an applicable mandatory constraint fails.
- `INSUFFICIENT_EVIDENCE`: the required judgment cannot be made.

These are direction-specific results, not replacements for experience qualification states in SPEC-007. A qualified observation request can seek evidence from unqualified candidate CCCs, provided its purpose is investigation and not reliance on their conclusions. An ACT proposal MUST additionally meet domain-specific intervention criteria; high-impact actions may require causal evidence, professional review or other safeguards. Qualification MUST expire or be re-evaluated when a relevant snapshot, constraint, policy or prerequisite changes.

## 8. Ranking and resource allocation

Hard constraints MUST be evaluated before eligible actions are ranked. Unknown mandatory prerequisites MUST NOT be treated as satisfied. A reference deterministic policy for eligible observation directions is

`U(d) = wI * I(d) - wC * C(d) - wR * R(d)`

where I is a declared information-value proxy, C is normalized resource cost, and R is normalized risk burden. All quantities and weights MUST have documented scales and provenance. A score is neither a probability nor authorization. Unavailable components MUST trigger an explicit fallback or leave the direction unranked. ACT and EVOLVE MAY use different objectives; their scores MUST NOT be compared directly without a qualified common utility definition.

For a finite candidate set, a simple discrimination proxy is the fraction of candidate pairs whose declared predicted observation sets are disjoint. Overlapping sets are not discriminated by this proxy. Candidate pairs MUST NOT be treated as equally probable merely because they receive equal counting weight. This proxy measures structural distinguishability, not expected information gain in bits.

Ranking SHOULD retain ties and materially different alternatives. Budget, tie-break rules and candidate truncation MUST be recorded. No direction may be selected solely because its residual magnitude is largest.

## 9. Observation request and interactive guidance

An `ObservationRequest` specializes an OBSERVE direction with requested feature or predicate, subject, acquisition method, expected unit, acceptable evidence quality, observation scope, cost and side effects, response schema, and stopping condition. The request MUST distinguish an unknown value from observed absence and not applicable, using SPEC-001 observation states.

A human or agent MAY answer, decline, report unavailability, or supply a different authorized observation. Decline and unavailability MUST NOT be encoded as negative evidence about the world. A response MUST be validated before a new observation revision is created. The interface SHOULD explain why the observation matters, what alternatives it may distinguish and what remains unknown.

Repeated requests SHOULD stop when the task criterion is met, the budget is exhausted, no eligible request remains, or the user declines further acquisition. A system MUST NOT repeatedly request the same unavailable observation without changed evidence or an explicit retry policy.

## 10. Authorization and execution contracts

`ActionAuthorization` MUST bind a direction revision, operation, parameter constraints, principal or policy identity, target scope, resource limits, validity interval and approval evidence. It MUST be checked at execution time. An authorization for a read-only query MUST NOT authorize data mutation, external transmission, purchases, or physical intervention. The executor MUST validate permissions and current prerequisites independently of the caller.

`ActionExecution` MUST record authorization reference, idempotency key, start and end timestamps, operation revision, actual parameters, actual resource use, status, output references and error details. Suggested statuses are `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED`, and `OUTCOME_UNKNOWN`. An uncertain external outcome MUST NOT be retried blindly. The executor SHOULD use transactional updates or compensating operations where available; irreversible effects MUST be disclosed before authorization.

An EVOLVE execution is a controlled proposal or validated commit under CDE governance. It MUST NOT use a generic action authorization to bypass independent structural validation.

## 11. Feedback and lifecycle

Direction proposals, qualification records, authorizations, executions and feedback are separate revisioned objects. A derived lifecycle view MAY expose `PROPOSED`, `QUALIFIED`, `AUTHORIZED`, `EXECUTED`, `CLOSED`, `SUPERSEDED` or `REJECTED`. Conditional and insufficient-evidence qualification results remain available even when the proposal is open. The lifecycle view MUST NOT overwrite historical decisions or imply that every direction follows a linear path.

`ActionFeedback` MUST reference the execution or observation response, actual evidence, observed outcome, evaluation scope, evaluator and unresolved residuals. It SHOULD compare predicted and actual outcomes where comparable. Outcome attribution MUST distinguish observed change from causal attribution. Feedback may generate new residuals, trigger re-localization or propose method revisions. It MUST NOT automatically promote a method on the basis of one successful outcome.

## 12. Logical SI-SQL interfaces

The following are logical signatures, not executable SQL declarations:

```text
SI_NEXT_OBSERVATION(context_ref, residual_refs, policy_ref, budget)
    -> ResultEnvelope<DirectionRevision[]>
SI_NEXT_ACTION(context_ref, residual_refs, policy_ref, budget)
    -> ResultEnvelope<DirectionRevision[]>
SI_QUALIFY(direction_ref, evidence_snapshot_ref, policy_ref)
    -> ResultEnvelope<DirectionQualification>
SI_EXPLAIN(object_ref, explanation_scope)
    -> ResultEnvelope<Explanation>
```

The first two operators are proposal-only. In the initial profile, SI_NEXT_ACTION MAY return ACT, RE_LOCALIZE and EVOLVE proposals with explicit family tags. SI_QUALIFY is a typed use of the shared qualification operator; SPEC-007 and SPEC-008 define the final dispatch contract. SI_LOCALIZE and SI_RESIDUAL provide upstream computation. Authorization and execution are separate host services, not additional mandatory core SI-SQL operators.

Every result envelope MUST expose status, snapshot, method revision, provenance, warnings, search limitations and output references. The API MUST support empty results without confusing them with failures. SI_EXPLAIN MUST NOT reveal inaccessible evidence or fabricate explanations.

## 13. Reference controller

```text
function guide(context, budget):
    candidates = SI_LOCALIZE(context)
    residuals = SI_RESIDUAL(context, candidates)
    proposals = generate_directions(residuals, context, budget)
    for d in proposals:
        q = SI_QUALIFY(d, context.snapshot, context.policy)
        record(q)
    eligible = filter_by_scope_and_hard_constraints(proposals)
    ranked = rank_with_declared_policy(eligible)
    return guidance(ranked, conditional_alternatives, limitations)

function execute_selected(direction, authorization):
    verify_current_qualification_and_authorization(direction, authorization)
    execution = execute_with_idempotency_and_limits(direction)
    feedback = collect_and_validate_feedback(execution)
    record(feedback)
    return feedback
```

The controller MUST NOT automatically execute the first ranked proposal. A conditional direction may be refined or replaced by an eligible observation request. Every iteration MUST pin a snapshot; feedback that changes the snapshot requires renewed evaluation. Read-only computations may be authorized by a bounded standing policy rather than individual human approval.

## 14. Worked reference example

Use the synthetic observations from RDI-001: h1=(2,3,8), h2=(2,4,8), h3=(3,3,9), h4=(8,7,2), h5=(9,7,3), h6=(8,8,2). The current observation is (2,3,UNKNOWN). The left CCC has C in [8,9]; the right CCC has C in [2,3]. Assume both candidates remain in the declared investigation set, even though the left candidate is much closer on A and B. The objective requires C before a final recommendation.

Two eligible observation proposals are to measure C or repeat B. For the illustrative policy, assign C measurement discrimination proxy 1, normalized cost 0.30 and risk 0.10. For repeating B, the historical B ranges [3,4] and [7,8] are also disjoint, so its discrimination proxy is 1; however B is already known. Apply a declared redundancy factor of 0.1 to its proxy, yielding I=0.1, cost 0.10 and risk 0.05. With weights (1, 0.5, 0.5), scores are 0.80 and 0.025 respectively. These are synthetic policy inputs, not estimated probabilities or field costs.

Measuring C ranks first if its acquisition constraints are satisfied. A result C=8 supports the left conditional expectation; it does not prove the left experience is universally applicable. C=1 falls outside both historical C ranges and motivates verification, re-localization and possible experience-side residual investigation. It MUST NOT automatically create a new CCC branch. If C cannot be measured, preserve UNKNOWN or MISSING as appropriate and report conditional guidance.

## 15. Illustrative persistence schema

```sql
CREATE TABLE direction_revision (
    revision_id VARCHAR(128) PRIMARY KEY,
    direction_id VARCHAR(128) NOT NULL,
    family VARCHAR(16) NOT NULL CHECK
      (family IN ('OBSERVE','ACT','RE_LOCALIZE','EVOLVE')),
    snapshot_ref VARCHAR(128) NOT NULL,
    method_ref VARCHAR(128) NOT NULL,
    payload_json TEXT NOT NULL
);
CREATE TABLE direction_qualification (
    qualification_id VARCHAR(128) PRIMARY KEY,
    direction_revision_id VARCHAR(128) NOT NULL
      REFERENCES direction_revision(revision_id),
    snapshot_ref VARCHAR(128) NOT NULL,
    result VARCHAR(32) NOT NULL,
    payload_json TEXT NOT NULL
);
CREATE TABLE action_execution (
    execution_id VARCHAR(128) PRIMARY KEY,
    direction_revision_id VARCHAR(128) NOT NULL
      REFERENCES direction_revision(revision_id),
    authorization_ref VARCHAR(128) NOT NULL,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    status VARCHAR(32) NOT NULL,
    payload_json TEXT NOT NULL
);
```

This is a partial persistence illustration. Production implementations MUST additionally enforce reference integrity for authorization, evidence, policy and feedback; validate typed payloads; and scope idempotency to the relevant execution authority. SQL access alone is not authorization. In-situ execution SHOULD minimize unnecessary raw evidence movement while preserving auditability.

## 16. Direction intelligence and method evolution

Direction objects MAY be organized into differential trees and CCCs under a dedicated direction perspective. Features may include residual family, task scope, prerequisites, cost, qualification result and observed feedback. Methods for proposing and selecting directions MAY themselves become learning objects. Comparisons MUST control for context and selection bias; unexecuted alternatives do not have observed outcomes.

A candidate method revision SHOULD retain counterexamples, evaluation datasets, prior method revision and rollback information. Promotion requires independent validation under RDI-013 and CDE. Cross-domain transfer MUST qualify units, operation semantics, constraints and evidence before reuse. Shared API shape alone is not evidence of transferable method intelligence.

## 17. Conformance tests

The following are proposed acceptance tests; none is reported as executed.

| ID | Test | Expected result |
|---|---|---|
| D01 | Missing residual reference | Reject malformed residual-driven proposal |
| D02 | Unknown direction family | Reject |
| D03 | Composite action without dependencies | Reject or require decomposition |
| D04 | Unknown observation value | No zero substitution |
| D05 | Observed absence | Preserve evidence and scope |
| D06 | Similar but unqualified CCC | No unconditional solution guidance |
| D07 | Unresolved attribution | Preserve alternatives |
| D08 | Hard constraint failure with high utility | Exclude from eligible ranking |
| D09 | Unknown mandatory prerequisite | Conditional or insufficient evidence |
| D10 | Unknown cost | Explicit fallback or unranked |
| D11 | Equal scores | Stable tie handling and trace |
| D12 | Search budget exhausted | Report incomplete search |
| D13 | No proposal from incomplete search | No claim of nonexistence |
| D14 | Missing authorization | Block execution |
| D15 | Stale snapshot or expired authorization | Re-evaluate or block |
| D16 | Read-only authorization used for mutation | Block |
| D17 | Duplicate execution key | Prevent duplicate side effect |
| D18 | Declined observation | Preserve unknown state; no negative evidence |
| D19 | Unexpected feedback | Generate residual, not automatic promotion |
| D20 | EVOLVE without independent validation | No activation of new revision |

## 18. MVP acceptance and open research

MVP-0 MUST demonstrate deterministic residual-to-direction transformation on the synthetic fixture, traceable ranking, conditional guidance and explicit authorization separation. MVP-1 MUST expose the logical SI-SQL contracts and persist direction, qualification and feedback records. MVP-2 MUST demonstrate the same contracts in at least two domains without erasing domain-specific constraints. These stages follow [SPEC-010](SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md). Multi-perspective active observation and qualified method evolution are later-stage research capabilities.

Open questions include non-probabilistic versus probabilistic information valuation, safe causal intervention qualification, cross-perspective direction coordination, distributed proposal generation, and counterexample-driven direction-method learning. The reference utility, lifecycle vocabulary and persistence schema are provisional engineering decisions. No database, execution engine or empirical performance result is asserted.

**Engineering principle:** Generate directions from residuals, qualify them with evidence, authorize actions independently, and learn from attributable feedback.
