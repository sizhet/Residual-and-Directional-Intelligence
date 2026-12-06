# SPEC-002 — Perspective and Metric Definition Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative specification; implementation and conformance validation pending  
**Dependencies:** [SPEC-001](SPEC-001-Metric-Observation-and-Experience-Schema.md)  
**Related papers:** [RDI-002](../papers/RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md), [RDI-009](../papers/RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md), [RDI-011](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)

## 1. Purpose and scope

This specification defines the contracts through which an RDI implementation registers, resolves, applies, compares and versions Perspectives and Metric Definitions. Its purpose is to make a perspective an executable, inspectable structural object rather than an informal label attached to a dataset.

A single historical observation may support multiple representations. Each representation may expose different commonalities, differences, residuals and directions. Such diversity is useful only if the semantics of each representation remain identifiable and its comparison boundaries remain explicit.

The initial MVP supports manually registered, immutable revisions of Perspectives and Metric Definitions. Automated perspective proposal, cross-plane transfer and residual-driven evolution are extension capabilities, not prerequisites for initial conformance.

The terms MUST, MUST NOT, SHOULD and MAY express requirements within this proposed specification. They do not assert that an implementation already exists.

## 2. Separation of responsibilities

| Object | Responsibility | Not equivalent to |
|---|---|---|
| EvidenceRecord | Source assertion and provenance | Encoded feature |
| ObservationRevision | Subject, observation context and feature states | Metric point |
| PerspectiveRevision | Task-oriented selection and interpretation of evidence | Distance function |
| MetricDefinitionRevision | Encoding and comparison semantics | Organizational plane |
| MetricPointRevision | Encoded observation under pinned definitions | Raw evidence |
| OrganizationalPlane | Structural organization and retrieval under declared semantics | SQL view alone |

A Perspective MAY reference multiple metric definitions. A metric definition MAY be reused by multiple Perspectives when feature semantics and applicability are compatible. A plane MAY organize one or more compatible representations, but MUST declare how these representations are related.

A SQL view is one possible realization of a Perspective's projection. It does not, by itself, establish metric semantics, evidence qualification or cross-perspective compatibility.

![Multi-perspective and cross-plane intelligence](../figures/Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png)

## 3. Perspective revision contract

The following logical fields are required unless marked optional. Field names are proposed serialization names; physical storage is implementation-specific.

| Field | Meaning |
|---|---|
| perspective_id | Stable logical identity |
| revision_id | Immutable revision identity |
| name | Human-readable name |
| purpose | Task or question addressed |
| subject_types | Applicable subject types or UTN references |
| feature_refs | Ordered feature definitions and semantic identifiers |
| applicability | Context and eligibility predicates |
| projection_ref | Versioned executable projection or adapter |
| metric_refs | Permitted metric definition revisions |
| evidence_policy_ref | Evidence selection and provenance policy |
| lifecycle_state | Registry state |
| parent_revision_refs | Prior revisions; empty for initial registration |
| provenance_ref | Author, origin and rationale |
| validation_refs | Qualification evidence; may initially be empty |
| created_at | Registration timestamp |
| view_ref (optional) | Versioned SQL view or equivalent expression |

A Perspective MUST declare what it excludes as well as what it includes when exclusion affects interpretation. Applicability MUST be evaluated independently of similarity. A subject outside the applicability scope MUST NOT be treated as an ordinary low-similarity match.

A change to feature meaning, projection, eligibility or evidence policy MUST create a new revision. Descriptive corrections MAY be handled as metadata amendments if they cannot change execution semantics and are auditable.

## 4. Feature definition contract

Each feature reference MUST resolve to a versioned definition specifying:

- Semantic identifier, type, unit and permitted domain.
- Source observation field or derivation expression.
- Applicable subject and context constraints.
- Supported observation states and state propagation rules.
- Encoding rule and any required calibration artifact.
- Whether the feature is required for comparison or optional.
- Provenance requirements and permitted transformations.

Numeric, categorical, Boolean, temporal and structured features MAY coexist. A structured feature MUST identify its comparator or encoding adapter. A missing adapter MUST produce an unsupported-operation result rather than an arbitrary numeric substitute.

Feature identity MUST NOT be inferred solely from column names. For example, two fields named `depth` may denote different reference surfaces or units. Their alignment requires explicit semantic and unit compatibility.

## 5. Metric definition revision contract

| Field | Meaning |
|---|---|
| metric_id, revision_id | Stable identity and immutable revision |
| feature_schema_ref | Ordered feature schema |
| encoder_ref | Versioned transformation implementation |
| normalization_refs | Frozen normalization parameters or artifacts |
| weights | Nonnegative finite feature weights |
| comparator_ref | Versioned distance or dissimilarity implementation |
| comparator_class | METRIC, DISSIMILARITY or OTHER |
| missing_policy_ref | State handling and mask policy |
| coverage_policy | Required features and minimum comparison coverage |
| applicability | Comparison domain and context restrictions |
| capabilities | Declared mathematical and execution properties |
| validation_refs | Evidence supporting capability declarations |
| provenance_ref | Origin and rationale |

The encoder MUST be reproducible for the same pinned inputs, parameters and implementation revision, subject to declared numeric tolerance. A stochastic encoder MUST declare its seed or reproducibility policy.

A comparator MUST NOT be advertised as a mathematical metric unless nonnegativity, identity of indiscernibles, symmetry and triangle inequality hold on its declared domain. Pair-dependent masking, asymmetric penalties and non-injective encoding can invalidate such claims. A metric on encoded vectors is not necessarily a metric on original observations.

Capabilities such as safe pruning, lower-bound computation, incremental update and mergeability MUST be declared separately and supported by appropriate arguments or validation evidence. The name of a distance function alone does not establish these capabilities.

## 6. Observation states and encoding

The state vocabulary follows SPEC-001.

| State | Encoding requirement |
|---|---|
| OBSERVED | Encode a valid value under the declared feature definition |
| OBSERVED_ABSENT | Encode absence only when the feature defines its meaning and supporting evidence exists |
| MISSING | Preserve the missing state; exclude from ordinary numeric comparison |
| UNKNOWN | Preserve uncertainty; do not fabricate a value |
| NOT_APPLICABLE | Exclude according to declared applicability rules |

An observed zero MUST remain distinct from missingness and observed absence. A categorical absence token MAY be valid for a particular feature but MUST NOT become a universal zero encoding.

Derived features MUST propagate source states according to an explicit rule. An imputed value MAY be represented in a separate derived channel with method and uncertainty provenance; it MUST NOT silently replace an observed value or inflate observed coverage.

## 7. Normalization and weighting

For a numeric feature, an illustrative affine encoder is

$$z_i=(x_i-a_i)/s_i,\qquad s_i>0.$$

The reference value $a_i$ and scale $s_i$ MUST be pinned to a calibration revision. Units MUST be reconciled before normalization. Zero scales, nonfinite parameters and invalid units MUST be rejected or handled through a separately declared constant-feature policy.

Normalization parameters SHOULD be fitted using the permitted historical calibration set only. Evaluation or future observations MUST NOT leak into a historical benchmark calibration. Out-of-range observations SHOULD remain detectable; clipping MUST be declared and original values retained through provenance.

Weights MUST be finite and nonnegative, with positive total eligible weight. Zero-weight features MAY be retained for explanation but do not contribute to the distance. Changes in weights or calibration that affect comparisons MUST produce a new metric revision.

Weights express a comparison design choice, not necessarily causal importance, probability or decision utility.

## 8. Masked comparison and coverage

For a reference MVP comparator, let $E$ be the set of features eligible for a particular comparison under the declared applicability policy, and $J\subseteq E$ the jointly comparable features. Let $w_i$ be pinned weights. Define

$$C=\frac{\sum_{i\in J}w_i}{\sum_{i\in E}w_i},\qquad d_J(x,y)=\sqrt{\frac{\sum_{i\in J}w_i(z_{xi}-z_{yi})^2}{\sum_{i\in J}w_i}}.$$

The comparator MUST return both distance and coverage. If eligible weight is zero, coverage is undefined and comparison is not applicable. If jointly comparable weight is zero, distance is undefined; the result MUST NOT be reported as zero distance. If required features are unavailable or coverage is below the configured threshold, the result MUST be marked insufficient for qualification, even if a diagnostic distance is returned.

The eligibility set MUST NOT be reduced merely because a feature is missing. Legitimate NOT_APPLICABLE exclusions MUST be distinguishable from missingness. The result MUST expose eligible, compared and excluded feature identifiers and exclusion reasons.

Pair-dependent masked distance is generally a dissimilarity, not a metric on the complete observation domain. Distances computed with different masks SHOULD NOT be ranked as interchangeable without a declared ranking policy. Coverage is not confidence or probability of correctness.

## 9. Registry and lifecycle

Proposed registry states are CANDIDATE, ACTIVE, SUSPENDED and RETIRED. These describe operational availability, not empirical truth.

- CANDIDATE: registered for inspection or controlled testing.
- ACTIVE: approved for a declared execution scope.
- SUSPENDED: unavailable for new ordinary calls pending review.
- RETIRED: superseded or withdrawn from new use; historical references remain resolvable subject to retention policy.

Activation MUST require schema validation, resolvable dependencies and authorized approval. Any required empirical qualification MUST be recorded separately with its scope. A registry entry MUST NOT become ACTIVE solely because an LLM proposed it.

Historical replay MUST resolve pinned revisions rather than silently selecting the latest active revision. Suspension or retirement MUST NOT rewrite historical results. Access controls and legally required deletion policies remain applicable.

## 10. Logical interfaces

The following registry operations are supporting control-plane interfaces, not additions to the thirteen core SI-SQL computational operators.

```text
register_perspective(definition, authorization) -> RevisionRef
register_metric(definition, authorization) -> RevisionRef
resolve_perspective(revision_ref) -> PerspectiveRevision
resolve_metric(revision_ref) -> MetricDefinitionRevision
validate_definition(revision_ref, validation_scope) -> ValidationReport
transition_registry_state(revision_ref, target_state, authorization) -> AuditRef
```

The computational interface follows the SI-SQL vocabulary:

```text
SI_METRIC_ENCODE(observation_ref, perspective_ref, metric_ref, execution_context)
    -> ResultEnvelope<MetricPointRevision>

SI_DISTANCE(left_point_ref, right_point_ref, metric_ref, execution_context)
    -> ResultEnvelope<ComparisonResult>

SI_COMPARE_PERSPECTIVES(left_perspective_ref, right_perspective_ref,
                        observation_scope, bridge_ref, execution_context)
    -> ResultEnvelope<PerspectiveComparisonResult>
```

These signatures are logical and MUST be reconciled with SPEC-008 before implementation freeze. They do not prescribe SQL dialect, transport or function syntax.

A comparison result MUST identify the pinned metric and perspective revisions, input revisions, status, distance (nullable), coverage (nullable), compared feature set, exclusion reasons, applicability result and provenance. An execution context MUST pin the relevant data snapshot and authorization scope.

Implementations MUST distinguish invalid definitions, incompatible revisions, insufficient evidence, non-applicability, unauthorized access and execution failure. They MUST NOT encode all these outcomes as a numeric distance or a generic empty result.

## 11. Worked synthetic example

Consider a historical point $h=(2,3,8)$ and a partial observation $o=(2,4,\text{UNKNOWN})$. All features are applicable. Use identity normalization and equal weights in Perspective P1.

The eligible weight is 3 and jointly comparable weight is 2. The masked distance is $\sqrt{(0^2+1^2)/2}=0.7071$, and coverage is $2/3$.

Under a second Perspective P2 that explicitly selects only features A and C, the eligible weight is 2 and jointly comparable weight is 1. Distance is zero and coverage is $1/2$. The zero indicates agreement on A alone; it does not establish equality of the observations or greater applicability of P2.

If P2 requires C, qualification is insufficient regardless of its diagnostic distance. A next-observation request for C may be generated by the directional layer, subject to authorization and cost constraints.

If C is subsequently observed as 1, P1 distance becomes $\sqrt{(0+1+49)/3}=4.0825$. This is new evidence for residual discovery, not automatic proof that the historical experience should be rejected or branched.

All values are synthetic. No empirical performance claim follows from this example.

## 12. Cross-perspective comparison and bridges

A bridge is an explicit, versioned mapping between two representation contexts. It MUST declare source and target revisions, aligned feature semantics, transformations, information loss, applicability and validation evidence.

Direct numerical comparison of distances from different metric revisions MUST NOT occur without a qualified comparison policy. A bridge MAY support unit conversion, shared feature projection, calibrated score alignment or evidence-level comparison. It MUST NOT imply invertibility unless that property is established.

Cross-perspective comparison SHOULD distinguish agreement, complementarity, conflict and unresolved alignment. Shared source evidence MUST NOT be counted as independent corroboration merely because it appears in two planes.

When no qualified bridge exists, the system MAY present perspective-local results side by side and identify unresolved alignment as a research or observation residual. It MUST NOT fabricate a common score.

## 13. SQL realization and data locality

A minimal registry MAY use tables for perspective revisions, feature definitions, metric revisions, calibration artifacts and bridge revisions. The following SQL is illustrative, not a complete migration:

```sql
CREATE TABLE rdi_perspective_revision (
    revision_id VARCHAR(128) PRIMARY KEY,
    perspective_id VARCHAR(128) NOT NULL,
    definition_json TEXT NOT NULL,
    definition_hash VARCHAR(128) NOT NULL,
    created_at TIMESTAMP NOT NULL
);
CREATE TABLE rdi_metric_revision (
    revision_id VARCHAR(128) PRIMARY KEY,
    metric_id VARCHAR(128) NOT NULL,
    definition_json TEXT NOT NULL,
    definition_hash VARCHAR(128) NOT NULL,
    created_at TIMESTAMP NOT NULL
);
CREATE TABLE rdi_perspective_metric (
    perspective_revision_id VARCHAR(128) NOT NULL
        REFERENCES rdi_perspective_revision(revision_id),
    metric_revision_id VARCHAR(128) NOT NULL
        REFERENCES rdi_metric_revision(revision_id),
    PRIMARY KEY (perspective_revision_id, metric_revision_id)
);
```

Lifecycle transitions SHOULD be recorded in a separate append-only audit relation. The implementation MUST enforce revision immutability, schema validation and access control beyond the illustrative DDL. Definition hashes require canonical serialization and a declared hash algorithm.

A SQL projection SHOULD execute near authorized evidence when practical. The engine MAY use database functions, external workers or hybrid execution. SQL syntax does not guarantee data locality; actual data movement, query plans and execution cost SHOULD be measured.

Generated views MUST be validated for schema, permissions, semantic alignment and resource bounds before activation. Read-only execution SHOULD be the default for exploratory views.

## 14. Evolution and downstream compatibility

A new normalization, weight vector, feature set or comparator revision may invalidate existing differential trees, CCC summaries, indexes and cached residuals. Each derived object MUST retain its dependency revisions. The implementation MUST rebuild, migrate through a qualified transformation, or retain the previous structure as a separate version; it MUST NOT silently mix incompatible points.

Residuals MAY motivate a candidate Perspective or Metric Definition. CDE-style evolution SHOULD preserve the previous revision, proposed delta, evidence, evaluation scope and rollback reference. A candidate MUST be evaluated against relevant counterexamples and held-out observations before ordinary activation where empirical qualification is required.

Active imitation and cross-domain method transfer MAY propose new feature or comparison designs. Transfer qualification remains distinct from source-domain success.

## 15. Security and operational constraints

Registry resolution and execution MUST respect authorization and evidence access scope. User-supplied projection expressions and LLM-generated SQL MUST NOT bypass execution controls. Implementations SHOULD enforce query budgets, timeouts and parameter binding, and MUST reject unauthorized mutation requests.

Explanations SHOULD expose semantic definitions and comparison reasons without leaking restricted evidence. A missing permission MUST NOT be misrepresented as evidence of absence.

## 16. Conformance tests

| ID | Test | Expected outcome |
|---|---|---|
| PM-01 | Resolve pinned revisions after a newer revision is activated | Original definitions returned |
| PM-02 | Encode same pinned observation twice | Equal output within declared tolerance |
| PM-03 | Supply invalid scale or negative weight | Definition rejected |
| PM-04 | Compare observed zero with UNKNOWN | Unknown excluded, not encoded as zero |
| PM-05 | Compare with no jointly comparable features | Undefined distance, insufficient evidence |
| PM-06 | Compare with no eligible features | Not applicable; undefined coverage |
| PM-07 | Omit a required feature | Qualification insufficient |
| PM-08 | Execute P1 synthetic example | Distance 0.7071 within tolerance; coverage 2/3 |
| PM-09 | Execute P2 synthetic example | Distance 0; coverage 1/2; required C prevents qualification |
| PM-10 | Compare incompatible metric revisions without bridge | Rejected or explicitly unresolved |
| PM-11 | Attempt ordinary execution of unapproved candidate | Blocked |
| PM-12 | Change normalization revision | Existing dependent objects flagged for compatibility review |
| PM-13 | Use same evidence through two planes | No false independent corroboration |
| PM-14 | Request unauthorized projection or mutation | Denied and auditable |
| PM-15 | Declare masked comparator as metric without support | Capability declaration rejected or withheld |
| PM-16 | Replay a historical evaluation with pinned calibration | No future-data leakage; reproducible result |

Tests are specified, not executed. An implementation MUST report pass, fail or not run for each applicable test and retain reproducible fixtures. Optional bridge and evolution features MAY be marked not implemented, but MUST NOT be advertised as conformant capabilities.

## 17. MVP acceptance and open research

Initial acceptance requires at least one registered fixed Perspective and Metric Definition, reproducible encoding, state-aware comparison, explicit coverage, pinned provenance and passing applicable core conformance tests. A second Perspective SHOULD demonstrate that representation changes alter comparison semantics without modifying source evidence.

Cross-domain reuse at MVP-2 requires shared interface contracts and evidence that the same operator implementation is reused with domain-specific adapters rather than merely sharing names. Dynamic perspective generation, learned weights, cross-plane optimization and incremental migration remain advanced research directions.

Open questions include how to qualify learned metrics, how to preserve structural differences under dimensional reduction, how to choose perspectives under observation budgets, and how to discover useful new projections without overfitting or uncontrolled proliferation.

## 18. Related specifications and implementation handoff

- [SPEC-001 — Metric Observation and Experience Schema](SPEC-001-Metric-Observation-and-Experience-Schema.md)
- [SPEC-003 — Differential Tree and CCC Interfaces](SPEC-003-Differential-Tree-and-CCC-Interfaces.md)
- [SPEC-004 — Localization and Candidate CCC Interfaces](SPEC-004-Localization-and-Candidate-CCC-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EXT-006 — Growing Perspectives and SQL View Generation](../extensions/EXT-006-Growing-Perspectives-and-SQL-View-Generation.md)

Some linked assets are planned repository components. This specification does not select a database, programming language or execution engine. Its field names and signatures remain subject to repository-wide interface reconciliation before release.

**Design principle:** Preserve perspective-local meaning, pin metric semantics, and qualify every comparison across representation boundaries.
