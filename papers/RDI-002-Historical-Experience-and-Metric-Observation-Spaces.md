# RDI-002 — Historical Experience and Metric Observation Spaces

**From Source Observations to Reusable, Perspective-Dependent Structural Experience**

| Document metadata | Value |
|---|---|
| Project | Residual and Directional Intelligence (RDI) |
| Document | RDI-002 |
| Version | v0.1.0 |
| Status | Specification-first research proposal |
| Evidence status | Proposed representation and illustrative calculations; empirical validation pending |

![Historical experience and metric observation spaces](../figures/Fig-002-Historical-Experience-and-Metric-Spaces.png)

## Abstract

Residual and Directional Intelligence (RDI) requires more than a collection of historical records. It requires an explicit representation of what was observed, under which conditions, by which methods, with what uncertainty, and with which outcomes. This paper proposes a layered representation connecting source observations, Event/SOS structures, Perspective-dependent Metric Points, differential organization, and reusable CCC experience structures. A Metric Point is treated as a typed comparison object rather than necessarily a Euclidean vector. Partial observations retain explicit observation states, allowing missing evidence to be distinguished from observed absence and genuine structural novelty. The framework separates measurement semantics, comparison semantics, applicability, and action utility, and provides an SQL-oriented representation suitable for in-situ computation. Historical experience is versioned and qualified rather than treated as unquestionable ground truth. A small numerical example demonstrates masked comparison, coverage reporting, and the distinction between a missing observation and a confirmed deviation. The proposed representation establishes the foundation for subsequent localization, residual discovery, directional guidance, and growing method intelligence.

**Keywords:** historical experience; Metric Point; Perspective; Event/SOS; observation state; structural comparison; CCC; differential tree; SI-SQL; provenance; partial observation.

## 1. Research motivation

[RDI-001](RDI-001-Residual-and-Directional-Intelligence-Overview.md) introduces two recurring intelligence questions:

- What have I missed?
- What should I do next?

Neither question can be answered reliably merely by retrieving a similar historical record. The system must know what the record represents, what was actually observed, which differences are meaningful, and whether the historical experience is applicable to the present situation.

For example, a missing mineral assay is not evidence that a mineral is absent. A legal case with no recorded witness statement is not necessarily a case with no witness. An engineering inspection that did not measure vibration cannot establish that vibration was normal. A SQL query that omitted a customer segment cannot establish that the segment contributed nothing.

The central proposal is to make these distinctions computationally explicit before organizing experience or generating guidance.

## 2. From historical data to historical experience

Historical data and historical experience are related but not equivalent.

| Layer | Content | Responsibility |
|---|---|---|
| Source | Records, documents, measurements, query results | Preserve original evidence |
| Observation | Typed assertions and observation states | Describe what is known and unknown |
| Event/SOS | Contextual objects, relations and transitions | Preserve structural and temporal meaning |
| Metric representation | Perspective-dependent comparison objects | Enable comparison and localization |
| Organization | Differential trees and alternative organizational planes | Retain commonality and meaningful differences |
| Experience | CCC, applicability, evidence, exceptions and outcomes | Support qualified reuse |

A historical record may contribute to multiple experience structures. Conversely, an experience structure may depend on many records. These relationships should remain traceable.

Historical experience is therefore not defined by age alone. It is historical evidence organized for a specified intelligence purpose. Failed attempts, negative observations, unresolved cases and counterexamples may be as valuable as successful outcomes.

### 2.1 A logical experience pipeline

```mermaid
flowchart TD
    S[Source evidence] --> O[Typed observations]
    O --> E[Event / SOS representation]
    E --> P[Perspective and metric mapping]
    P --> M[Metric Points]
    M --> T[Differential organization]
    T --> C[Global and local CCC]
    C --> Q[Qualified experience structures]
    Q --> R[Residual and directional computation]
    R -. feedback and review .-> O
```

The pipeline is logical rather than a mandatory physical execution order. A database implementation may combine stages, cache intermediate structures, or materialize only selected Perspectives.

## 3. Observation objects and Event/SOS context

Let an observation be represented conceptually as

`o = (id, subject, context, time, assertions, provenance, method, outcome)`.

The outcome is optional and may become available only later. The observation method may include instrumentation, sampling procedures, query definitions or human assessment. Event/SOS references retain the domain-specific structural meaning of the observation; this paper does not redefine the general SI SOS model.

An observation is not necessarily an instantaneous event. It may describe a completed investigation, an evolving process, a snapshot of a system, or a sequence of observations. A sequence must retain its ordering and relevant temporal relationships rather than be flattened without justification.

### 3.1 Observation granularity

A Metric Point can represent an individual measurement, a site, a legal case, an engineering subsystem, a query state, or an entire observation sequence. The unit of comparison must be declared. Comparing a site-level aggregate with a single sample as though they were equivalent is a granularity error.

Parent-child links and aggregation lineage should permit drill-down from an experience structure to its constituent observations. A change in granularity may require a new Perspective or comparison contract.

### 3.2 Observation time and knowledge time

At minimum, distinguish the time an event occurred, the time it was observed, and the time its record became available to the system. Retrospective outcomes must not be silently included in a representation used to simulate an earlier decision. This is essential for honest historical replay and for avoiding future-information leakage.

## 4. Observation states and incomplete knowledge

Each attribute or structural assertion has an explicit state. The following initial vocabulary is proposed for the MVP; domain adapters may refine it without collapsing its distinctions.

| State | Meaning | Comparison treatment |
|---|---|---|
| OBSERVED_PRESENT | Presence or value supported by an observation | Compare using the declared semantics |
| OBSERVED_ABSENT | Absence supported by an appropriate observation | Compare as evidence of absence, not as a generic zero |
| UNKNOWN | Not yet observed or not established | Exclude from ordinary value comparison; retain as potential information gap |
| UNAVAILABLE | Observation cannot currently be obtained or accessed | Retain availability and cost constraints |
| NOT_APPLICABLE | Attribute is outside the relevant object or context | Exclude according to applicability rules |

A separate quality or conflict flag can indicate uncertain, disputed or contradictory assertions. A suspected omission is a derived judgment, not an original observation state. It requires a relevant expectation and evidence that the missing information matters.

An observed absence may itself be uncertain because of detection limits, sampling coverage or unreliable testimony. Its provenance and confidence remain necessary.

### 4.1 Open-world and closed-world assumptions

Absence of a database row does not generally establish absence in the world. A closed-world interpretation is permissible only where the data contract establishes completeness for the relevant predicate and scope. For example, a complete inventory snapshot may support a limited absence claim; an incomplete exploration database cannot support the same inference.

SQL NULL alone cannot encode the full observation-state vocabulary. Explicit state columns or equivalent typed representations are required.

## 5. Perspective as a comparison contract

A Perspective determines which properties and relationships are relevant to an intelligence task and how they are interpreted.

A proposed Perspective descriptor is

`p = (id, version, scope, object_type, projection, transforms, comparison, weights, constraints, applicability)`.

A Perspective is more than a list of selected columns. It establishes semantic compatibility, measurement units, normalization, observation-state treatment, relevant relationships and admissible comparisons. A SQL View may implement its projection, but a view alone does not specify all comparison semantics.

For a source observation o, the mapping `phi_p(o)` produces a Metric Point under Perspective p. The mapping should preserve source references and transformation versions.

Different Perspectives may map the same observation differently. A geological site can be compared by geochemistry, structural geology or sampling coverage. A legal case can be compared by jurisdiction, legal elements or evidence quality. A software failure can be compared by symptoms, dependencies or execution history.

### 5.1 Fixed and growing Perspectives

The MVP uses manually specified, versioned Perspectives. Dynamic Perspective generation, LLM-proposed SQL Views, cross-plane alignment and qualification are later research directions. A newly generated Perspective is a candidate, not a validated comparison basis.

Perspective changes may invalidate cached distances, differential trees and CCC. Reuse requires compatibility checks or explicit recomputation.

## 6. Metric Points as typed structural objects

Define a Metric Point under p as

`m_p(o) = (observation_ref, perspective_ref, components, state_mask, quality, context_ref, lineage)`.

Components may include continuous measurements, categorical attributes, Boolean assertions, intervals, ordered sequences, graph descriptors and nested structures. Metric Points can also refer to CCC or Method objects when those objects are the subjects of comparison.

The term Metric Point is used in the SI engineering sense of a comparison-ready object. A mathematical metric space is a more restrictive case: its distance must satisfy non-negativity, identity of indiscernibles, symmetry and the triangle inequality. A general structural comparison need not satisfy these axioms. Such a function should be explicitly described as a dissimilarity, similarity or directed comparison.

This distinction matters for indexing. A tree-pruning rule justified by the triangle inequality cannot automatically be applied to an arbitrary masked or asymmetric comparison.

### 6.1 Metric and structural representations

| Representation | Candidate comparison | Important limitation |
|---|---|---|
| Continuous vector | Weighted Euclidean or Manhattan distance | Units and scaling affect results |
| Categorical attributes | Typed mismatch or domain-specific cost | Categories need compatible definitions |
| Set of assertions | Set overlap or qualified logical comparison | Unknown is not false |
| Ordered sequence | Edit or alignment cost | Timing and ordering may matter |
| Relational structure | Graph or constraint comparison | Approximation and computational cost |
| Mixed object | Explicit composite comparison | Component scores need calibrated semantics |

An embedding may provide a coarse localization signal, but it does not replace typed evidence or structural qualification. A low embedding distance cannot establish legal applicability, causal equivalence or engineering safety.

## 7. Normalization, weighting and comparison coverage

Normalization must be explicit and reproducible. A numerical transform may use domain units, a fixed physical range, robust historical statistics or another declared reference. Parameters fitted to historical training data should be frozen during evaluation and versioned when updated.

Weights express the importance of components under a Perspective; they are not automatically learned probabilities. Hard constraints should not be hidden inside a weighted average that allows unrelated similarities to compensate for a prohibited mismatch.

For two partially observed numerical objects x and y, let J be the set of mutually comparable, observed components and K the set of components applicable to both objects. For positive weights w and normalized values z, an illustrative masked comparison is

`d_J(x,y) = sqrt(sum[j in J] w_j (z_xj - z_yj)^2 / sum[j in J] w_j)`.

Report comparison coverage separately:

`coverage = sum[j in J] w_j / sum[j in K] w_j`.

If J is empty, distance is undefined. If K is empty, coverage is undefined. This pair-dependent masked comparison is not guaranteed to be a mathematical metric. It is a candidate MVP dissimilarity, not a universal SI distance definition.

Coverage should accompany distance, rather than allowing a close match based on one observed component to masquerade as a well-supported match. Quality, uncertainty and hard-constraint status should also be returned separately. A scalar ranking policy can combine these signals only under an explicit, validated contract.

## 8. Worked example: incomplete mineral observations

The following synthetic example illustrates representation semantics, not a geological discovery model. Three normalized indicators A, B and C are assumed equally weighted and applicable. C may represent a costly assay that has not yet been performed.

| Observation | A | B | C | Context |
|---|---:|---:|---:|---|
| H1 | 0.80 | 0.70 | 0.90 | Historical group P |
| H2 | 0.90 | 0.60 | 0.80 | Historical group P |
| H3 | 0.20 | 0.30 | 0.10 | Historical group Q |
| H4 | 0.30 | 0.20 | 0.20 | Historical group Q |
| O1 | 0.85 | 0.65 | UNKNOWN | New observation |

For illustration only, define numerical summaries of P and Q by component means:

- P: (0.85, 0.65, 0.85)
- Q: (0.25, 0.25, 0.15)

These summaries are candidate descriptors, not a general definition of CCC.

Using A and B only, O1 has dissimilarity 0 to P and approximately 0.510 to Q. Both comparisons have coverage 2/3. P is the closer candidate under this particular comparison, but its applicability is not yet qualified.

The missing C is a potential information-gap residual if C is relevant to the goal and the candidate experience is supported. The system may propose obtaining C; it must not report C = 0.85 as an observed fact.

Suppose the new assay returns C = 0.20. The completed dissimilarity to P becomes approximately 0.375, and to Q approximately 0.417. The new observation is still numerically closer to P, but its C component differs substantially from P's illustrative expectation. This may justify reviewing the candidate, the assay quality, the Perspective, or the historical grouping. It does not by itself prove a new geological class.

The example illustrates why comparison, coverage, component-level residuals and qualification should remain distinct.

## 9. Historical experience organization

Metric Points provide the input to differential organization. The proposed architecture preserves both commonality and differences, enabling global CCC, subtree CCC, exceptions and alternative candidate regions.

An experience object may contain a structure reference, Perspective version, support set, CCC descriptor, applicability constraints, outcome evidence, exceptions, uncertainty and lifecycle status. Support counts are not equivalent to statistical confidence, and historical success is not sufficient evidence of causal validity.

Global CCC can provide broad expectations, while local CCC can provide more specific conditional expectations. Local specificity must be balanced against support, evidence quality and stability. The next paper, [RDI-003](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), develops this organization in more detail.

### 9.1 Preserve residual-bearing information

A summary that discards every deviation may be efficient for one query but unsuitable for future intelligence. Retain source references and sufficient structural differences to revisit exceptions, compare alternative Perspectives and investigate novel observations. The appropriate retention policy is domain- and cost-dependent; it need not duplicate all raw data in every derived object.

## 10. SQL-oriented representation and in-situ computation

RDI proposes a relational interface for observation and experience structures. The following SQL is an illustrative schema fragment, not a complete production migration or an implemented SI-SQL extension. Types and integrity mechanisms will require adaptation to the selected database.

```sql
CREATE TABLE observation (
    observation_id VARCHAR(80) PRIMARY KEY,
    subject_ref VARCHAR(160) NOT NULL,
    context_ref VARCHAR(160),
    event_time TIMESTAMP,
    available_time TIMESTAMP NOT NULL,
    source_ref VARCHAR(240) NOT NULL
);

CREATE TABLE observation_component (
    observation_id VARCHAR(80) NOT NULL REFERENCES observation(observation_id),
    component_type VARCHAR(80) NOT NULL,
    observation_state VARCHAR(24) NOT NULL CHECK (observation_state IN
        ('OBSERVED_PRESENT', 'OBSERVED_ABSENT', 'UNKNOWN',
         'UNAVAILABLE', 'NOT_APPLICABLE')),
    numeric_value DECIMAL(18,8),
    text_value VARCHAR(240),
    unit_code VARCHAR(40),
    evidence_ref VARCHAR(240),
    PRIMARY KEY (observation_id, component_type)
);

CREATE VIEW observed_numeric_components AS
SELECT observation_id, component_type, numeric_value, unit_code
FROM observation_component
WHERE observation_state = 'OBSERVED_PRESENT'
  AND numeric_value IS NOT NULL;
```

The simplified schema assumes one canonical component assertion per observation. Production designs may require separate assertion identities, repeated measurements, conflicting evidence, interval values and stronger state/value consistency constraints. The view is useful for numerical projection but must not be used alone to infer absence or completeness.

A Perspective registry should record view definitions, transform parameters, comparison contracts and versions. Derived Metric Points, differential nodes and CCC can be materialized or computed on demand, subject to lineage and invalidation rules.

The proposed SI-SQL layer should expose typed results rather than merely return a distance scalar. For example, a future comparison interface could return candidate ID, dissimilarity, coverage, constraint status, Perspective version and evidence references. Its exact signature is deferred to [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md).

SQL is the interface and data-local execution opportunity, not a requirement that every structural algorithm be implemented in pure SQL.

## 11. Cross-domain applicability

| Domain | Observation unit | Candidate Perspective | Potential information gap |
|---|---|---|---|
| Mineral exploration | Site or sampling campaign | Geochemical and structural indicators | Relevant assay not performed |
| Legal analysis | Case or evidence bundle | Jurisdiction and legal elements | Required factual element not established |
| Engineering | Design or failure investigation | Constraints and failure modes | Relevant test not performed |
| SQL analytics | Query state and result history | Schema, joins and analytical goal | Relevant population or relationship not examined |

The common interface does not imply common domain semantics. Geological inference, legal qualification and engineering safety require domain-specific evidence and constraints. Guidance should remain advisory and appropriately reviewed, particularly where consequences are significant.

## 12. Experience quality, bias and applicability

Historical experience may contain selection bias, incomplete records, outdated measurement procedures, confounding and unequal coverage. A database of successful cases alone cannot reliably estimate failure risk. A record of frequently chosen actions does not establish that those actions were optimal.

Experience qualification should therefore distinguish descriptive commonality, predictive association, normative constraints and causal claims. Each requires different evidence. Applicability may change over time, across jurisdictions, between instruments or across operating conditions.

A system should be able to return insufficient evidence, incompatible context or unresolved candidate status. It should not force a match merely because a nearest historical point exists.

## 13. Versioning, feedback and growing experience

New observations may improve an existing experience structure, reveal a previously neglected subgroup, contradict a candidate CCC or expose a defective Perspective. These possibilities should be investigated rather than automatically assigning every residual to the current observer.

A proposed update lifecycle is: ingest evidence, validate representation, localize against a frozen experience version, record residuals and qualification, propose a constrained update, evaluate against retained evidence, and accept or reject the update. Prior versions should remain recoverable where required for reproducibility.

Feedback from a recommended action is new evidence, not automatic proof that the recommendation was correct. The action itself may change the observed system. Its execution context and outcome should be recorded separately.

This provides an interface to CDE and DGML-IFL without requiring their complete implementation in the initial RDI MVP.

## 14. MVP scope and acceptance tests

The initial implementation should support a small typed observation schema, explicit observation states, one or more fixed Perspectives, a reproducible numerical or mixed comparison, coverage reporting, source lineage and a historical replay split. The same core representation should be exercised in at least two domain adapters before claiming cross-domain reuse.

| Test | Expected behavior |
|---|---|
| Missing versus zero | UNKNOWN never silently becomes a numerical zero |
| Observed absence | Absence is retained as an explicit assertion |
| Empty overlap | No finite comparison score is fabricated |
| Unit compatibility | Incompatible units are rejected or explicitly converted |
| Version mismatch | Derived structures are checked before reuse |
| Historical replay | Later outcomes are excluded from earlier decision inputs |
| Provenance | A derived component can be traced to source evidence |
| Coverage | Equal distance with different coverage remains distinguishable |
| Domain adaptation | Shared interface retains domain-specific constraints |
| Novel observation | System can abstain rather than force assignment |

These are proposed acceptance conditions, not completed test results.

## 15. Research hypotheses and open residuals

- H-RDI002-01: explicit observation states reduce false missing-evidence and false-absence judgments relative to a NULL/zero-only baseline.
- H-RDI002-02: reporting comparison coverage improves candidate qualification relative to distance-only ranking on controlled partial-observation tasks.
- H-RDI002-03: versioned Perspective contracts improve reproducibility of historical comparisons and derived experience structures.
- H-RDI002-04: a shared typed observation interface can support multiple domains with less duplicated core implementation than independent domain-specific pipelines.

Evaluate using controlled masking, known absence cases, held-out temporal or contextual groups, candidate recall, false residual rates, reproducibility checks and measured adapter effort. Compare against simple imputation, complete-case analysis, distance-only retrieval and conventional SQL representations. Avoid assuming that the proposed representation outperforms these baselines before testing.

Open questions include calibration of mixed-type comparison, missing-not-at-random observations, efficient storage of structural lineage, Perspective alignment, mergeability of local experience structures, and the distinction between meaningful novelty and measurement error. These remain explicit Relay opportunities.

## 16. Relationship to the RDI research program

This paper supplies the representation layer for the following documents:

- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md): organization and experience extraction.
- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md): candidate retrieval and refinement.
- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md): structured differences and missing evidence.
- [SPEC-001 — Metric Observation and Experience Schema](../specs/SPEC-001-Metric-Observation-and-Experience-Schema.md): formal representation contract.
- [SPEC-002 — Perspective and Metric Definition Interfaces](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md): comparison contracts.
- [EX-001 — Minimal Metric Point and CCC Lab](../examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md): reproducible minimal example.

The work draws on the SI research directions of LMSI, MSCWEA, CICWE, MES-SI and DGML-IFL. These are conceptual dependencies and research connections, not evidence of empirical validation of RDI. The planned repository links will resolve as the corresponding documents are prepared.

## 17. Conclusion

The fundamental asset of RDI is not merely historical data, nor merely a vector index. It is a qualified, traceable and reusable historical experience structure built on explicit observation semantics.

Metric Points make observations comparable under declared Perspectives. Observation states preserve the distinction between ignorance and absence. Differential organization and CCC retain reusable commonality while preserving significant differences. SQL-oriented interfaces provide a path toward data-local structural computation and cross-domain reuse.

Together, these elements establish the representation foundation for the two basic RDI questions. The system can investigate what may have been missed without inventing missing facts, and can develop directions for further observation without treating historical experience as infallible.

The proposed architecture remains specification-first. Its utility, scalability and cross-domain generality must be established through the planned MVP experiments.
