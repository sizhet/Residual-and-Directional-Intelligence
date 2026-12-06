# SPEC-001 — Metric Observation and Experience Schema

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative contract for MVP implementation; not an implemented or validated standard.

## 1. Purpose and scope

This specification defines the minimum interoperable data contract for representing historical evidence, observations, experience and perspective-specific metric points. It supports differential organization, multi-granularity CCC, partial-observation localization, structural residual discovery and directional guidance without requiring a particular database or programming language.

The keywords MUST, MUST NOT, SHOULD and MAY express requirements within this proposed specification. Conformance means satisfying the contract and its tests, not demonstrating the scientific effectiveness of RDI.

Related papers: [RDI-002](../papers/RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md), [RDI-003](../papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), [RDI-004](../papers/RDI-004-Partial-Observations-and-Two-Phase-Localization.md).

## 2. Logical architecture

```mermaid
flowchart TD
 E[Evidence records] --> O[Observation revisions]
 O --> X[Historical experience revisions]
 O --> M[Metric encoding]
 P[Versioned perspective and metric definition] --> M
 M --> T[Differential trees and CCC]
 T --> R[Localization and residual discovery]
 R --> D[Qualified directional guidance]
 D --> F[New evidence and feedback]
 F --> E
```

The evidence layer preserves source assertions. The observation layer expresses what was observed and what remains unknown. The experience layer groups observations into reusable historical contexts. The metric layer projects observations into explicitly versioned comparison spaces. Derived structures MUST retain lineage to their inputs.

## 3. Common identity and revision contract

Every persistent object MUST have an opaque stable identifier and a revision identifier. A reference MUST resolve to an exact revision when used in a reproducible computation. A mutable alias such as `latest` MAY be resolved at request time, but the resolved revision MUST be recorded.

| Field | Type | Requirement |
|---|---|---|
| object_id | string | Stable logical identity |
| revision | positive integer or opaque version token | Immutable revision identity |
| schema_version | string | Contract version |
| recorded_at | timestamp | Time recorded by the system |
| supersedes | revision reference or null | Previous revision when applicable |
| provenance_refs | array of revision references | Source lineage; nonempty for derived evidence-bearing objects |

Identifiers MUST NOT encode a mutable classification. Corrections MUST create a new revision rather than silently replacing evidence used by a prior computation. A system MAY physically remove restricted data under applicable retention requirements; it MUST then report unavailable lineage rather than fabricate it.

## 4. EvidenceRecord

An EvidenceRecord represents a source assertion, measurement, document excerpt, event report or other auditable input. Recording an assertion does not certify its truth.

| Field | Type | Requirement |
|---|---|---|
| evidence_id, revision | reference | Required |
| source_ref | string | Required; resolvable subject to access policy |
| source_kind | string | Required; registered or namespaced |
| payload_ref | string | Required; inline or external content reference |
| observed_at | timestamp or interval or null | Null if unavailable |
| recorded_at | timestamp | Required |
| acquisition_method | string or null | Explicit unknown allowed |
| integrity_digest | string or null | Recommended where feasible |
| quality_flags | array | Required; empty permitted |
| access_policy_ref | string | Required |

Conflicting evidence MUST be retained as separate assertions. A digest establishes content integrity, not correctness. Source quality and independence are distinct attributes; duplicated evidence MUST NOT automatically increase support.

## 5. Subject, Event and SOS references

An observation MUST identify its subject or explicitly scoped collection of subjects. Domain adapters MAY supply Event and SOS references without forcing all observations into an event sequence.

An Event reference SHOULD identify the event type, involved subject roles, time or interval, and supporting evidence. An SOS reference is an opaque reference to a domain-defined structural object or state representation; this specification does not redefine the SI SOS model. Domain-specific event ordering, spatial coordinate systems and state transition semantics MUST be declared by the relevant adapter.

Universal Type and Name (UTN) identifiers MAY be used for registered subject types, feature types and methods. Identity alignment across sources requires evidence; matching names alone is insufficient.

## 6. ObservationRevision

| Field | Type | Requirement |
|---|---|---|
| observation_id, revision | reference | Required |
| subject_ref | reference | Required |
| observation_context_ref | reference | Required |
| event_refs, sos_refs | arrays | Optional; empty permitted |
| effective_time | timestamp, interval or null | Required field; null allowed |
| features | array of FeatureObservation | Required |
| evidence_refs | array | Required; may be empty for a wholly unobserved request |
| schema_ref | revision reference | Required |

An observation is not necessarily complete. An observation revision MAY describe a partial query state rather than a historical measurement. Historical and query roles MUST be distinguishable in the calling context.

### 6.1 FeatureObservation

Each feature entry contains `feature_id`, `state`, `value`, `unit`, `evidence_refs`, and optional `uncertainty`, `quality_flags`, and `reason_code`. Feature identity MUST resolve to a versioned feature definition. A feature definition declares value type, permissible units, applicability conditions and comparison semantics.

### 6.2 Observation states

The following five-state mapping is a proposed MVP vocabulary. Adapters MUST preserve distinctions from their native observation states and document any lossy mapping.

| State | Meaning | Value rule |
|---|---|---|
| OBSERVED | A value was obtained | Typed value required; zero is valid |
| OBSERVED_ABSENT | A defined absence was established within a declared scope | Null numeric value; absence evidence and scope required |
| MISSING | An expected observation is unavailable | Null; reason recommended |
| UNKNOWN | The relevant state has not been established | Null; no absence inference |
| NOT_APPLICABLE | Feature is outside the declared applicability scope | Null; applicability rule required |

A missing field MUST NOT be silently converted to zero, false, absence or NOT_APPLICABLE. An adapter MAY materialize an omitted expected feature as MISSING only under a declared completeness policy; otherwise it MUST preserve UNKNOWN or reject the ambiguous input. OBSERVED_ABSENT is comparable only when the metric definition explicitly supports absence semantics. Conflicting assertions are represented by evidence references and conflict flags, not by averaging them into a fictitious observation.

## 7. HistoricalExperienceRevision

Historical experience is a qualified reusable grouping of evidence and observations, not a claim that every member is applicable to a future query.

| Field | Type | Requirement |
|---|---|---|
| experience_id, revision | reference | Required |
| domain_type | registered identifier | Required |
| observation_refs | array of exact references | At least one for an evidence-bearing experience |
| context_ref | revision reference | Required |
| outcome_refs | array | Optional; unknown outcomes remain unknown |
| applicability_constraints | array | Required; empty means no additional declared constraints, not universal validity |
| qualification_refs | array | Optional; scoped to specific use |
| lifecycle_state | enum | CANDIDATE, ACTIVE, SUPERSEDED, RETIRED |

Membership changes create a new revision. An ACTIVE experience is available for retrieval, not automatically qualified for guidance. Training, validation and evaluation membership SHOULD be maintained in separate versioned dataset manifests to prevent leakage.

## 8. MetricPointRevision

A metric point is a perspective-specific representation of an observation. It MAY be numeric, categorical, relational, temporal or composite. The name does not imply a Euclidean embedding or a mathematically valid metric.

| Field | Type | Requirement |
|---|---|---|
| metric_point_id, revision | reference | Required |
| observation_ref | exact revision reference | Required |
| perspective_ref | exact revision reference | Required |
| metric_definition_ref | exact revision reference | Required |
| encoder_ref | exact revision reference | Required |
| coordinates | array of typed components | Required |
| input_snapshot_ref | reference | Required |
| encoding_flags | array | Required |

Each coordinate contains `dimension_id`, `state`, `encoded_value`, and `source_feature_refs`. Derived values MUST be labeled as derived; imputation MUST be explicitly identified and MUST NOT change the underlying observation state. The MVP default excludes imputed coordinates from evidence-based comparison. Coordinates MUST have unique dimension identifiers within a point.

Points from incompatible metric versions MUST NOT be compared without a declared and qualified alignment. A change of normalization parameters creates a new metric definition revision. See [SPEC-002](SPEC-002-Perspective-and-Metric-Definition-Interfaces.md) for the planned perspective contract.

## 9. Comparison contract

For the numeric MVP, let I be the dimensions that are applicable to both points under the declared comparison policy, and J be the subset of I with comparable observed values on both sides. With positive fixed weights w and normalized values z:

```text
coverage = sum(w[j] for j in J) / sum(w[i] for i in I)
distance = sqrt(sum(w[j]*(z_a[j]-z_b[j])^2 for j in J)
                / sum(w[j] for j in J))
```

If I is empty, coverage is undefined. If J is empty, distance is undefined. Neither case may return a zero distance. The result MUST include both masks, coverage, distance status, metric revision and input references. Applicability that is unknown MUST NOT be excluded merely to inflate coverage. For this MVP, absence is excluded from numeric comparison unless explicitly encoded by a declared absence-aware metric.

Pair-dependent masking can violate metric axioms, including the triangle inequality. Implementations MUST NOT assume metric-tree pruning is safe without a proven bound for the actual comparison policy. Coverage thresholds are versioned policy parameters, not universal constants.

## 10. Synthetic worked example

Consider the historical observations `(2,3,8)`, `(2,4,8)` and `(8,7,2)` and a new observation `(2,3,UNKNOWN)`. Assume identity normalization and equal weights on three applicable dimensions. The first two dimensions are comparable; coverage is 2/3 for all three comparisons. Distances are 0, sqrt(1/2) ≈ 0.7071, and sqrt(26) ≈ 5.0990, respectively.

The zero distance to the first record means agreement on the observed dimensions only. It does not establish that the third feature is 8, nor does it qualify a direction. A subsequent measurement of the third feature creates a new observation revision and a new metric point. Prior comparisons remain reproducible against the earlier revision.

Example query representation (illustrative JSON):

```json
{
  "observation_id": "q1",
  "revision": 1,
  "schema_version": "0.1.0",
  "subject_ref": "subject:q1",
  "observation_context_ref": "context:lab@1",
  "schema_ref": "schema:abc@1",
  "recorded_at": "2026-01-01T00:00:00Z",
  "effective_time": null,
  "evidence_refs": ["e:q1@1"],
  "features": [
    {"feature_id":"A","state":"OBSERVED","value":2,"unit":"1","evidence_refs":["e:q1@1"]},
    {"feature_id":"B","state":"OBSERVED","value":3,"unit":"1","evidence_refs":["e:q1@1"]},
    {"feature_id":"C","state":"UNKNOWN","value":null,"unit":"1","evidence_refs":[]}
  ]
}
```

The example assumes the referenced registry objects exist. It is not an empirical dataset or a complete serialized registry.

## 11. Reference relational mapping

The following logical SQL DDL illustrates revision keys and feature-state checks. It is not a complete deployment migration; timestamp, JSON, access-control and foreign-key details depend on the selected database.

```sql
CREATE TABLE observation_revision (
  observation_id VARCHAR(128) NOT NULL,
  revision INTEGER NOT NULL CHECK (revision > 0),
  subject_ref VARCHAR(256) NOT NULL,
  context_ref VARCHAR(256) NOT NULL,
  schema_ref VARCHAR(256) NOT NULL,
  recorded_at TIMESTAMP NOT NULL,
  PRIMARY KEY (observation_id, revision)
);
CREATE TABLE numeric_feature_observation (
  observation_id VARCHAR(128) NOT NULL,
  revision INTEGER NOT NULL,
  feature_id VARCHAR(128) NOT NULL,
  state VARCHAR(32) NOT NULL CHECK (state IN
    ('OBSERVED','OBSERVED_ABSENT','MISSING','UNKNOWN','NOT_APPLICABLE')),
  numeric_value DOUBLE PRECISION,
  unit_code VARCHAR(64),
  reason_code VARCHAR(128),
  PRIMARY KEY (observation_id, revision, feature_id),
  FOREIGN KEY (observation_id, revision)
    REFERENCES observation_revision(observation_id, revision),
  CHECK ((state = 'OBSERVED' AND numeric_value IS NOT NULL)
      OR (state <> 'OBSERVED' AND numeric_value IS NULL))
);
```

Additional relations SHOULD represent evidence revisions, feature-to-evidence links, experience membership, metric point revisions and coordinate lineage. Database constraints or service validation MUST enforce requirements not expressed by this numeric-only DDL, including finite numeric values, absence evidence and applicability rules. SQL NULL alone is insufficient to express observation state.

## 12. Logical interfaces

These are internal schema-service operations, not additions to the thirteen core SI-SQL operators proposed in RDI-011.

| Operation | Inputs | Outputs |
|---|---|---|
| register_evidence | source assertion and metadata | exact evidence reference |
| validate_observation | observation and schema revision | validation report |
| append_observation_revision | validated observation, expected prior revision | exact observation reference |
| register_experience | observation references and context | exact experience reference |
| SI_METRIC_ENCODE | observation, perspective and metric revisions | metric point and lineage |
| SI_DISTANCE | compatible points and comparison policy | distance, coverage, masks and status |

A validation report MUST distinguish malformed data, incompatible schema, unavailable evidence, permission denial and insufficient comparable information. The last condition is a legitimate analytical result, not necessarily an ingestion error. Requests SHOULD carry idempotency keys for retryable writes. Concurrent updates MUST detect stale expected revisions.

## 13. In-situ execution and governance

Encoding SHOULD execute near authorized evidence when feasible. The logical interface MUST NOT imply that physical locality or distributed efficiency has been achieved. Return references and sufficient summaries rather than copying entire evidence collections unnecessarily. Enforce access controls on both source and derived data; derived summaries can leak sensitive information. Audit records MUST identify input snapshots, operator versions and policy versions. A failed or unauthorized write MUST NOT publish a partially committed experience revision.

## 14. Cross-domain adapter requirements

| Domain | Example observation | Required contextual semantics |
|---|---|---|
| AI Geometrics | Mineral assay and survey location | Units, coordinate reference system, detection limit, sampling scope |
| Legal analysis | Evidence assertion and event chronology | Jurisdiction, source authority, contested assertions, access restrictions |
| Engineering | Sensor reading and failure state | Equipment configuration, operating regime, calibration |
| SQL discovery | Query state and inspected relations | Schema snapshot, permissions, query intent, execution status |
| Market Informetrics | Event sequence and price observation | Event time, availability time, adjustment policy, market regime |

A below-detection-limit assay is censored evidence, not automatically absence or zero. A missing legal document is not proof of nonexistence. A market observation available only after the decision time MUST NOT enter a historical decision snapshot. Domain-specific interpretation belongs in adapters and registered policies, not hidden in generic distance code.

## 15. Conformance tests

| ID | Test | Expected result |
|---|---|---|
| T001 | OBSERVED with numeric zero | Accept |
| T002 | UNKNOWN with numeric zero | Reject |
| T003 | OBSERVED_ABSENT without scoped evidence | Reject |
| T004 | NOT_APPLICABLE without applicability rule | Reject |
| T005 | Duplicate feature identifier | Reject |
| T006 | Incompatible metric revisions | Reject comparison or require qualified alignment |
| T007 | No comparable dimensions | Undefined distance; explicit status |
| T008 | Worked example in section 10 | Distances and coverage within declared tolerance |
| T009 | Append new observation revision | Old revision and prior result remain reproducible |
| T010 | Stale expected revision | Conflict; no silent overwrite |
| T011 | Unauthorized source evidence | Deny access without leaking restricted payload |
| T012 | Conflicting evidence assertions | Preserve both and report conflict |
| T013 | Imputed value in default comparison | Exclude from observed comparison mask |
| T014 | Future-available evidence in historical snapshot | Exclude or reject snapshot |

The MVP acceptance gate requires all applicable tests to pass on a selected implementation, with fixtures, actual outputs and operator versions recorded. These are proposed tests; no execution results are claimed here.

## 16. Evolution and open residuals

The schema SHOULD evolve through explicit versioned proposals and compatibility tests. Open questions include richer observation-state vocabularies, interval and censored measurements, uncertain identity alignment, composite Event/SOS representations, cross-perspective encoding and distributed lineage. Structural evolution MUST preserve the distinction between original evidence and later interpretation. A new encoding is not a correction of the original observation.

## 17. Related specifications and implementation handoff

- [SPEC-002 — Perspective and Metric Definition Interfaces](SPEC-002-Perspective-and-Metric-Definition-Interfaces.md)
- [SPEC-003 — Differential Tree and CCC Interfaces](SPEC-003-Differential-Tree-and-CCC-Interfaces.md)
- [SPEC-004 — Localization and Candidate CCC Interfaces](SPEC-004-Localization-and-Candidate-CCC-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [SPEC-010 — RDI MVP Architecture and Acceptance Criteria](SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md)
- [EX-001 — Minimal Metric Point and CCC Lab](../examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md)

These links identify planned repository assets. Before release, reconcile the observation-state vocabulary and interface signatures across all papers and specifications. The implementation team must select a physical schema, registry representation and database adapter, then record deviations from this logical contract.

**Design principle:** Preserve the evidence, declare the observation state, version the representation, and qualify the comparison.
