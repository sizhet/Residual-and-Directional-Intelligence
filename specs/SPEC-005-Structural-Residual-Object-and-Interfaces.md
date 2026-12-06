# SPEC-005 — Structural Residual Object and Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative MVP specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001 through SPEC-004; downstream contracts: SPEC-006 through SPEC-010.

![Structural Residual Taxonomy](../figures/Fig-005-Structural-Residual-Taxonomy.png)

## 1. Purpose and scope

This specification defines the logical data contract, discovery semantics, lifecycle, and computation interfaces for Structural Residuals. It operationalizes [RDI-005](../papers/RDI-005-Structural-Residual-Discovery-and-Classification.md) and connects localization to experience qualification, directional guidance, and structural evolution.

A Structural Residual is an evidence-addressable difference, unresolved requirement, or incompatibility between explicitly identified structural representations under a declared comparison contract. It is not necessarily a scalar error. Its existence does not establish fault, causality, or the correctness of a reference experience.

The terms MUST, MUST NOT, SHOULD, and MAY indicate requirements, prohibitions, recommendations, and permitted alternatives within this proposed reference profile. They do not imply that an implementation already exists.

## 2. Functional boundaries

| Object | Responsibility |
|---|---|
| Organizational Delta | Difference used to organize historical experience in a differential tree |
| Observation Residual | Difference or unresolved relation between an observation and reference experience |
| Evolution Delta | Proposed change to an existing intelligence structure |
| Structural Residual | General evidence-bearing object representing a discovered structural discrepancy or gap |
| Direction | Candidate next observation, action, re-localization, or evolution |

A residual MAY motivate an evolution delta or direction but MUST NOT be treated as authorization to execute either. Organizational differences MAY become residual evidence when evaluated against an explicit task or comparison contract.

## 3. Residual taxonomy

The following six categories constitute the initial open, non-exclusive taxonomy.

| Type | Discovery predicate | Required evidence or context |
|---|---|---|
| MISSING | A required observation is unavailable | Requirement, feature identity, observation state |
| DEVIATION | Comparable observed value lies outside a declared tolerance or expectation | Observed value, reference, metric, tolerance |
| CONTRADICTION | Two applicable assertions cannot jointly hold under declared constraints | Both assertions and incompatibility rule |
| SEQUENCE | A declared temporal or dependency relation is violated or unresolved | Event identities, ordering rule, time uncertainty |
| COVERAGE | Available evidence fails to cover a required comparison scope | Scope, denominator, available coverage |
| NOVELTY | Observed structure is not adequately represented within the searched reference scope | Search trace, novelty criterion, search limitations |

Multiple types MAY describe one situation. Implementations MUST preserve their relationships and MUST NOT count them as independent evidence merely because they have different labels. Novelty is relative to a reference collection, perspective, and search completeness; it is not a claim of global novelty.

## 4. Observation-state semantics

The five states inherited from SPEC-001 are OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN, and NOT_APPLICABLE.

- OBSERVED permits comparison when units, encoding and metric revisions are compatible.
- OBSERVED_ABSENT denotes evidence-supported absence within a specified scope. It MUST NOT be converted to numeric zero without an explicit encoding rule.
- MISSING indicates an expected observation that is unavailable.
- UNKNOWN indicates an unresolved observation state. It MAY motivate a missing residual if an independently declared requirement establishes that the observation is needed.
- NOT_APPLICABLE MUST be excluded from applicable-feature coverage and MUST NOT generate a missing residual solely because no value exists.

An unobserved value MUST NOT be imputed and subsequently represented as observed evidence. An estimate MAY be recorded separately with its method, uncertainty and provenance.

## 5. StructuralResidualRevision contract

Each revision is immutable. Identifiers refer to stable logical objects; revision references pin their computational meaning.

| Field | Logical type | Requirement |
|---|---|---|
| residual_id, revision_id | identifier | Required; unique revision identity |
| residual_types | set of enum | Required; nonempty |
| observation_revision_ref | reference | Required for observation comparison |
| reference_refs | list of revision references | Required for reference-dependent claims |
| perspective_revision_ref | reference | Required |
| metric_revision_ref | reference or null | Required for metric-dependent claims |
| comparison_contract_ref | reference | Required |
| localization_result_ref | reference or null | Required when discovery depends on localization |
| feature_or_relation_refs | list of references | Required; identifies discrepancy scope |
| observed_state | enum or null | Required for feature-state claims |
| observed_expression | typed value or null | Conditional |
| expected_expression | typed value or predicate | Conditional; never substitutes for observation |
| discrepancy | typed object or null | Optional numeric or symbolic representation |
| comparison_coverage | number or null | Conditional; denominator semantics required |
| evidence_refs | list of references | Required for evidential claims |
| counterevidence_refs | list of references | May be empty; search status separately recorded |
| attribution_hypotheses | list of typed hypotheses | Required; may be unresolved |
| qualification_ref | reference or null | Optional downstream result |
| significance | typed assessment or null | Optional; policy revision required |
| lifecycle_state | enum | Required |
| discovery_method_ref | versioned reference | Required |
| snapshot_ref | reference | Required |
| parent_revision_ref | reference or null | Required for revision lineage |
| related_residual_refs | list of typed links | Optional |
| created_at | timestamp | Required |

The discrepancy object SHOULD declare its kind (numeric, symbolic, temporal, relational, or coverage), units, signed or unsigned interpretation, tolerance, and uncertainty where applicable. Null MUST mean unavailable or inapplicable according to explicit metadata, never zero.

## 6. Comparison contract and numeric reference profile

A comparison contract pins the applicable features, units, metric and perspective revisions, reference scope, tolerance policy, task objective, and evidence snapshot. It distinguishes empirical expectations from mandatory constraints.

For a numeric feature with observation x and reference interval [l,u], define signed interval deviation:

```text
r(x; l,u) = x-l   if x < l
            0     if l <= x <= u
            x-u   if x > u
```

A DEVIATION residual is emitted when `abs(r) > tolerance`, where tolerance is nonnegative and expressed in the same units. This reference profile assumes valid finite bounds and comparable observations. Interval membership does not establish experience qualification.

For applicable feature set A and comparable subset J, with nonnegative weights w and positive total applicable weight:

```text
coverage = sum(w[j] for j in J) / sum(w[j] for j in A)
```

If the denominator is zero, coverage is undefined. A masked distance MAY be computed under SPEC-002 and SPEC-004, but a small distance at low coverage MUST NOT be interpreted as strong agreement. Different masks or metrics require declared comparability before ranking.

## 7. Discovery procedure

The discovery engine MUST validate revision compatibility and access permissions before comparison. It MUST preserve candidate-local residuals rather than prematurely merging competing reference interpretations.

```text
DISCOVER(observation, candidates, contract, budget):
    validate(observation, contract, snapshot, permissions)
    results = []
    for candidate in candidates within budget:
        validate_candidate_scope(candidate, contract)
        for requirement in applicable_requirements(contract, candidate):
            evaluate_observation_state(requirement)
            emit_missing_if_required_and_unavailable()
        compare_compatible_observed_features()
        evaluate_declared_constraints_and_event_relations()
        compute_coverage_or_mark_undefined()
        evaluate_novelty_only_with_declared_search_scope()
        attach_evidence_and_counterevidence_status()
        record_unresolved_attribution_hypotheses()
        results.append(candidate_local_residuals)
    return results, completeness, trace, unresolved_work
```

Budget exhaustion MUST be explicit. Empty results from incomplete discovery MUST NOT be interpreted as absence of residuals. A failed computation MUST NOT manufacture a residual about the observed world; it MAY create a separate execution or method residual.

## 8. Bidirectional attribution

Residual discovery and residual attribution are distinct operations. The initial attribution targets are:

| Target | Example hypothesis |
|---|---|
| OBSERVATION | Required measurement was omitted or incorrectly recorded |
| EXPERIENCE | Historical CCC is too broad or fails to represent a valid exception |
| REPRESENTATION | Perspective, encoding, metric or alignment is inappropriate |
| JOINT | Multiple targets contribute to the discrepancy |
| UNRESOLVED | Available evidence does not distinguish competing explanations |

Each hypothesis MUST identify supporting evidence, contradictory evidence when available, unresolved tests and scope. An attribution label is not a causal conclusion. The engine MUST permit multiple hypotheses, including no established attribution. Two-Ways CCC and qualification under SPEC-007 MAY refine these hypotheses through forward expectations and inverse condition searches.

## 9. Significance and ranking

Residual magnitude, evidence quality, task relevance, uncertainty and resolution cost are distinct quantities. Implementations SHOULD expose them separately. A ranking policy MAY combine normalized quantities using declared weights, but MUST specify scaling, missing-score handling, tie-breaking and policy revision. A score MUST NOT be presented as a calibrated probability unless calibration has been demonstrated.

Hard constraints and mandatory evidence requirements MUST NOT be silently overridden by a weighted score. A small deviation affecting a critical constraint MAY outrank a large deviation in a low-relevance feature. Missing or unknown evidence MUST NOT automatically receive zero significance.

## 10. Lifecycle and qualification

The initial residual lifecycle is separate from experience qualification and execution status.

| State | Meaning |
|---|---|
| DISCOVERED | Candidate discrepancy recorded |
| UNDER_REVIEW | Evidence or attribution being investigated |
| CONFIRMED | Declared residual predicate supported within scope |
| DISMISSED | Predicate not supported under reviewed contract |
| RESOLVED | Follow-up evidence or action addresses the discrepancy |
| SUPERSEDED | A newer revision or changed contract replaces current use |

Transitions MUST be recorded with evidence, actor or method identity, timestamp and reason. Confirmation does not confirm an attribution hypothesis or authorize an action. A resolved residual remains part of the historical trace. Reopening MUST create a new revision or linked review record; previous conclusions MUST remain auditable.

## 11. SI-SQL logical interfaces

The following signatures are logical contracts, not portable executable SQL syntax. SPEC-008 will unify the common result envelope and operator binding conventions.

```text
SI_RESIDUAL(
    observation_revision_ref,
    candidate_ccc_refs,
    comparison_contract_ref,
    snapshot_ref,
    discovery_policy_ref,
    resource_budget
) -> ResidualResult
```

`ResidualResult` contains residual revision references or proposed residual objects, candidate-specific comparison records, completeness, unresolved work, diagnostics, provenance and execution trace. The result MUST distinguish complete empty discovery from incomplete, invalid or failed discovery. Persistence of proposed objects requires an authorized write operation; discovery itself MUST NOT silently activate structural changes.

Related operators:

| Operator | Interaction |
|---|---|
| SI_LOCALIZE | Supplies candidate CCCs and search scope |
| SI_CCC | Supplies reference summaries and membership evidence |
| SI_INVERSE_CCC | Proposes conditions or explanations |
| SI_QUALIFY | Evaluates applicability and evidence |
| SI_NEXT_OBSERVATION | Proposes evidence-acquisition directions |
| SI_NEXT_ACTION | Proposes solution directions within qualified scope |
| SI_EXPLAIN | Returns permitted evidence and reasoning trace |

No additional mandatory core operator is introduced here.

## 12. Worked reference fixture

Use the synthetic historical points from RDI-001:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The left subtree (A < 5) has C interval [8,9]; the right subtree has [2,3]. Let the new observation be (2,3,UNKNOWN), with C required for the task and equal feature weights. The left subtree is a plausible candidate, not automatically qualified. Coverage is 2/3 when A and B are comparable and C is not.

The engine emits a MISSING residual for the required unresolved C and a COVERAGE residual if the declared threshold is 1.0. It MUST NOT emit a numeric C deviation. These two residuals share the same underlying information gap.

If a new observation revision measures C=8, the interval deviation is zero; the missing residual can be resolved with evidence. If instead C=1, the left-subtree signed deviation is -7. With tolerance 0.5, a DEVIATION residual is emitted. The global interval [2,9] gives deviation -1. These are different scopes, not independent measurements. The system should investigate measurement quality, candidate applicability and potential experience limitations rather than automatically creating a new branch.

## 13. Example object

```json
{
  "residual_id": "r-c-missing",
  "revision_id": "r-c-missing-v1",
  "residual_types": ["MISSING"],
  "observation_revision_ref": "o1-v1",
  "reference_refs": ["ccc-left-v1"],
  "perspective_revision_ref": "p1-v1",
  "metric_revision_ref": "m1-v1",
  "comparison_contract_ref": "contract1-v1",
  "localization_result_ref": "loc1-v1",
  "feature_or_relation_refs": ["feature-C"],
  "observed_state": "UNKNOWN",
  "observed_expression": null,
  "expected_expression": {"kind": "empirical_interval", "lower": 8, "upper": 9},
  "discrepancy": null,
  "comparison_coverage": 0.6666666667,
  "evidence_refs": ["o1-state-C", "contract1-requires-C", "ccc-left-membership-v1"],
  "counterevidence_refs": [],
  "attribution_hypotheses": [{"target": "UNRESOLVED", "next_test": "obtain C measurement"}],
  "qualification_ref": null,
  "significance": null,
  "lifecycle_state": "DISCOVERED",
  "discovery_method_ref": "residual-reference-v1",
  "snapshot_ref": "snapshot1",
  "parent_revision_ref": null,
  "created_at": "2026-12-06T00:00:00Z"
}
```

All identifiers and timestamps in this fixture are illustrative. Coverage is rounded for display; computation SHOULD retain declared precision.

## 14. Persistence and in-situ execution

A relational implementation MAY use the following illustrative schema. JSON serialization, foreign keys, identity generation and access controls require database-specific adaptation.

```sql
CREATE TABLE residual_revision (
    revision_id VARCHAR(128) PRIMARY KEY,
    residual_id VARCHAR(128) NOT NULL,
    parent_revision_id VARCHAR(128),
    observation_revision_id VARCHAR(128),
    perspective_revision_id VARCHAR(128) NOT NULL,
    contract_revision_id VARCHAR(128) NOT NULL,
    snapshot_id VARCHAR(128) NOT NULL,
    lifecycle_state VARCHAR(32) NOT NULL,
    payload TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL
);
CREATE TABLE residual_evidence (
    residual_revision_id VARCHAR(128) NOT NULL,
    evidence_revision_id VARCHAR(128) NOT NULL,
    role VARCHAR(32) NOT NULL,
    PRIMARY KEY (residual_revision_id, evidence_revision_id, role),
    FOREIGN KEY (residual_revision_id) REFERENCES residual_revision(revision_id)
);
```

The payload represents the remaining logical fields; implementations MUST validate them against the logical contract. Evidence SHOULD remain in its authoritative store. Local computation SHOULD return compact residual objects and authorized evidence references rather than transferring entire historical datasets. Data locality is an implementation property to measure, not a guarantee of the SQL interface.

## 15. Residual organization and evolution

Residuals MAY themselves be organized by differential trees and summarized by CCCs under a dedicated Perspective. Such organization MUST preserve type, scope, evidence dependencies and unresolved attribution. Repeated missing observations may reveal an observation-method weakness; recurring deviations may motivate a CCC refinement; recurring execution failures may motivate a Calling Path revision.

A residual CCC MUST NOT erase rare counterexamples. Correlated residuals MUST retain shared evidence identities to prevent double counting. Cross-perspective merging requires a qualified bridge under SPEC-002. Any structural change MUST proceed through a separately validated evolution proposal and CDE-compatible revision mechanism. See [RDI-013](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md).

## 16. Security, provenance and execution governance

Discovery MUST respect evidence-level authorization and snapshot consistency. Restricted evidence MUST NOT be exposed through explanations, aggregate residuals or inferred membership without authorization. The execution trace MUST record method revisions, comparison policies, search limitations and input revisions. Repeated deterministic discovery over the same authorized snapshot and policy SHOULD produce equivalent semantic results, excluding incidental identifiers and timestamps.

Resource limits MUST bound candidate count, evidence reads, runtime and recursive discovery. Residuals about the discovery method itself SHOULD be recorded separately from world-state residuals. Recursive method learning MUST have explicit termination and promotion criteria.

## 17. Conformance tests

These tests are specified, not executed. The initial implementation MUST document fixtures, actual outputs and pass/fail evidence.

| ID | Test | Expected result |
|---|---|---|
| R01 | Required UNKNOWN feature | Missing residual; no numeric deviation |
| R02 | NOT_APPLICABLE feature | Excluded from applicable coverage; no missing residual |
| R03 | OBSERVED_ABSENT without numeric mapping | No implicit zero |
| R04 | C=8 against [8,9] | Zero interval deviation; no deviation residual |
| R05 | C=1 against [8,9], tolerance 0.5 | Signed deviation -7 |
| R06 | C=1 against [2,9] | Signed deviation -1, distinct scope |
| R07 | Two comparable features of three equal-weight features | Coverage 2/3 |
| R08 | Zero applicable weight | Undefined coverage |
| R09 | Incompatible metric revisions | Reject or explicitly defer comparison |
| R10 | Contradictory applicable assertions | Contradiction with both evidence references |
| R11 | Uncertain event ordering | Unresolved sequence; no fabricated violation |
| R12 | Budget exhausted, no residual found | Incomplete result, not confirmed absence |
| R13 | Novelty with incomplete search | Scoped tentative claim and limitation |
| R14 | Multiple candidate CCCs | Candidate-local residuals preserved |
| R15 | Shared missing and coverage evidence | Linked residuals, no independent evidence inflation |
| R16 | Ambiguous attribution | Multiple hypotheses or UNRESOLVED |
| R17 | Confirmed residual | No automatic action authorization |
| R18 | New measurement resolves missing residual | New revision and retained history |
| R19 | Unauthorized evidence | No prohibited evidence disclosure |
| R20 | Repeated discovery on pinned snapshot | Equivalent semantic output under deterministic profile |

## 18. MVP acceptance and open research

MVP-0 requires state-aware missing, numeric deviation and coverage discovery on synthetic fixtures, candidate-local provenance and explicit incomplete-search reporting. The other taxonomy types MUST either have declared supported predicates and tests or be explicitly reported as unsupported. MVP-1 adds SI_RESIDUAL integration, persistent revision contracts and measured in-situ execution. MVP-2 requires reuse of the same logical contract across at least two domains with domain-specific adapters and documented semantic differences.

Later research includes cross-plane residual alignment, Boolean combinations of CCCs, calibrated significance, distributed residual computation, active attribution experiments, and residual-driven method evolution. These are not claims of validated capability. Relevant specifications are [SPEC-006](SPEC-006-Directional-Guidance-and-Action-Interfaces.md), [SPEC-007](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [SPEC-008](SPEC-008-SI-SQL-API-Core-Specification.md), and [SPEC-009](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md). Planned links and the figure must be checked during repository assembly.

**Core engineering principle:** Discover differences with explicit scope, preserve their evidence and uncertainty, qualify their interpretation, and learn without confusing residual discovery with authorization or causal proof.
