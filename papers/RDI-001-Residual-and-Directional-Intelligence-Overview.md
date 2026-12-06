# RDI-001 — Residual and Directional Intelligence: Overview

**From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing**

| Document metadata | Value |
|---|---|
| Project | Residual and Directional Intelligence (RDI) |
| Document | RDI-001 |
| Version | v0.1.0 |
| Status | Specification-first research proposal |
| Evidence status | Conceptual framework; implementation and empirical validation pending |

![RDI overview](../figures/Fig-001-RDI-Overview.png)

## Abstract

Residual and Directional Intelligence (RDI) investigates a reusable intelligence primitive: given a structurally organized collection of historical observations and a new, possibly incomplete observation, discover what may have been missed and determine what should be investigated or done next. The proposed Structural Intelligence (SI) architecture organizes historical Metric Points through differential trees and multi-granularity CCC structures, localizes new observations against candidate experience structures, qualifies their applicability through Two-Ways CCC, and produces evidence-linked Residual and Direction objects. Residuals may reveal limitations of the current observation, the historical experience structure, or both. Feedback can therefore support not only improved observation and action but also incremental experience and method evolution.

RDI has two complementary research tracks: an application intelligence track and a reusable SI-SQL computing infrastructure track. Inspired by the abstraction and data-local execution principles of MapReduce, the latter investigates composable structural computing primitives accessible through SQL-oriented interfaces. The project begins with a small, cross-domain MVP rather than a general-purpose computing platform. Structural Intelligence Data Computing (SIDC) is retained as a future bottom-up research direction, to be grounded in demonstrated reuse across RDI, Market Informetrics, and other applications.

**Keywords:** Structural Intelligence; residual discovery; directional intelligence; differential trees; CCC; Two-Ways CCC; active observation; SI-SQL; in-situ computing; method learning; SIDC.

## 1. Motivation and scope

Many practical intelligence tasks begin before a well-defined problem has been formulated. A mineral exploration team may have incomplete sampling results; a legal analyst may have incomplete evidence; an engineer may have an incomplete failure investigation; a database analyst may have executed several queries without discovering a relevant relationship.

Across these domains, two recurring questions arise:

1. **What have I missed?**
2. **What should I do next?**

RDI treats these questions as computational problems rather than exclusively linguistic requests. Its central hypothesis is that historical experience, when organized into reusable structural representations, can provide a basis for discovering meaningful residuals and generating qualified directions for further observation or action.

The project originated from the proposed AI Geometrics application in mineral exploration. The abstraction is deliberately broader than geographic or geometric space: Metric Points may represent physical observations, legal evidence, engineering constraints, event sequences, or database query states. AI Geometrics remains a domain application of RDI rather than its defining boundary.

The design principle is **a small computational skeleton, broad application scope, and open-ended growth**. RDI does not claim to solve arbitrary decision problems, replace domain expertise, or establish a universal intelligence architecture.

## 2. Historical experience as a reusable intelligence asset

Let H = {h₁, …, hₙ} denote historical observation records, with source, context, outcome where available, and provenance. A Perspective p defines which attributes, relations, constraints, and comparison semantics are relevant. A mapping φₚ produces Metric Points or structured metric representations.

A Metric Point need not be a Euclidean vector. It may contain typed attributes, categorical values, relational descriptors, or structured components. Where a comparison function does not satisfy metric axioms, it must be identified as a dissimilarity or comparison function rather than assumed to be a mathematical metric.

The proposed organization is:

- Preserve source observations and their provenance.
- Construct differential trees or other qualified structural indexes under explicit Perspectives.
- Compute global and local CCC structures at appropriate granularities.
- Preserve structurally significant differences and exceptions alongside commonality.
- Maintain versioned links from derived structures to supporting evidence.

CCC is used here in the established SI sense of a structured commonality representation; its concrete semantics and operators depend on the object type and Perspective. It is not assumed to be a centroid, arithmetic average, or universally mergeable statistic.

A historical structure is useful only within its qualified applicability conditions. Frequency, similarity, and historical success do not independently establish causation, correctness, or suitability for a new observation.

## 3. The RDI computational skeleton

```mermaid
flowchart TD
    H[Historical observations] --> P[Perspective and metric mapping]
    P --> T[Differential organization]
    T --> C[Global and local CCC]
    O[New or partial observation] --> L[Candidate localization]
    C --> L
    L --> Q[Two-Ways CCC and qualification]
    Q --> R[Structural residual discovery]
    R --> D[Directional guidance]
    D --> A[Authorized observation or action]
    A --> F[Feedback and evidence]
    F --> O
    F -. qualified update .-> T
```

The diagram represents a proposed logical flow, not a requirement that every implementation execute a single fixed sequence. Qualification, localization, and residual discovery may iterate.

### 3.1 Observation representation

A new observation o includes observed values, an observation-state mask, context, provenance, and optional goals. The representation distinguishes observed presence, observed absence, unknown or unobserved values, unavailable values, and inapplicable attributes. An unknown value is not zero and is not evidence of absence.

### 3.2 Two-phase localization

A coarse stage retrieves candidate regions or CCC structures using inexpensive comparisons or indexes. A fine stage examines relevant structural evidence, constraints, and differences. Candidate selection may span multiple granularities and Perspectives. Approximate retrieval must not be confused with final qualification; candidate recall and the cost of missed candidates are explicit evaluation targets.

### 3.3 Multi-granularity CCC

Global CCC may provide broad expectations; subtree CCC may provide more specific conditional expectations. A local structure is not automatically preferable: sample support, uncertainty, contextual compatibility, and evidence quality matter. Differential organization should retain the evidence needed to distinguish legitimate exceptions from observation errors.

### 3.4 Two-Ways CCC and qualification

Forward use of a candidate CCC identifies expectations or constraints relevant to the new observation. Reverse use investigates which missing components, candidate conditions, or structural explanations could account for the available evidence. Reverse inference may be non-unique and must return alternatives or uncertainty rather than inventing a unique missing fact.

Qualification checks applicability, supporting evidence, counterevidence, and relevant constraints. Candidate structures may be supported, rejected, or unresolved. RDI must permit abstention when no historical structure is adequately qualified.

## 4. Structural residual discovery

For a candidate CCC c under Perspective p, write

`R = Residual(o, c; p, context)`.

This notation denotes a structured comparison operator, not necessarily vector subtraction. The output may contain multiple residuals with different types and significance.

| Initial residual class | Interpretation |
|---|---|
| Missing | A relevant expected observation or component has not been established. |
| Deviation | An observed value differs from a qualified expectation. |
| Contradiction | Evidence conflicts with a relevant constraint or structural claim. |
| Sequence | An expected order, transition, or temporal relation is missing or inconsistent. |
| Coverage | The current observation or Perspective covers too little of the relevant structure. |
| Novelty | Evidence may represent a legitimate pattern not covered by existing experience. |

This taxonomy is provisional, non-exclusive, and subject to empirical refinement. A missing observation is a candidate for investigation, not proof that a feature exists. A novelty residual is not automatically a new class.

A Residual Object should include an identifier, observation and CCC references, Perspective and version, type, structural difference, evidence and counterevidence, significance, uncertainty, and qualification status. Its semantics are specified in [SPEC-005](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md).

### 4.1 Two-sided residual attribution

A residual may originate in the observation, the experience structure, the mapping or Perspective, or a combination of these. RDI must not systematically force new evidence to conform to historical commonality.

The question *What have I missed?* therefore has a complementary system-level interpretation: *What has the experience structure itself missed?* This is the connection between residual discovery and growing intelligence.

## 5. From residual to directional intelligence

Residual discovery and direction generation are distinct operations. A residual does not uniquely determine an action. Directional Intelligence generates and qualifies candidate next steps using the current goal, evidence, uncertainty, available actions, costs, and constraints.

Four broad direction families are proposed:

| Direction | Purpose |
|---|---|
| Observe | Collect missing evidence, perform a test, or issue another query. |
| Act | Modify a design, execute an authorized intervention, or address a qualified problem. |
| Re-localize | Examine another candidate CCC, granularity, or Perspective. |
| Evolve | Investigate a possible change to the experience structure, Rule, or Method. |

Observation Actions are distinguished from Solution Actions. The former primarily acquire information; the latter primarily change the target system. Some actions may serve both purposes.

A candidate ranking may use a domain-specific objective such as expected information gain and task benefit minus cost and risk, subject to hard constraints. This is a proposed design option, not a universal utility function. In the absence of defensible probabilities or comparable utilities, the system should use explicit qualitative criteria or present alternatives without false numerical precision.

A Direction Object links candidate actions to their motivating residuals, target subject, expected benefit, cost, constraints, evidence, uncertainty, and feedback requirements. See [SPEC-006](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md).

## 6. A minimal illustrative example

Consider six synthetic historical observations with three attributes. The first three form one candidate experience region; the remaining three form another.

| Record | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |
| New o | 2 | 3 | Unknown |

For this toy illustration only, define the local CCC representation as attribute ranges with evidence references. Region 1 has A in [2,3], B in [3,4], C in [8,9]; region 2 has A in [8,9], B in [7,8], C in [2,3]. A simple split at A = 5 illustrates differential organization; it is not a specification of the general SI differential-tree algorithm.

Using observed attributes A and B, region 1 is a plausible candidate. The residual is the absence of an established C observation, with [8,9] as a conditional historical expectation. The next direction may be to measure C, provided measurement is feasible and relevant to the goal.

If C is subsequently measured as 8, the candidate receives additional support. If C is measured as 1, the system should investigate measurement quality, alternative Perspectives, candidate applicability, or a possible novel structure. It should not silently replace 1 with the expected value or automatically create a new CCC from one record.

This constructed example demonstrates interface semantics only. It is not empirical evidence of RDI performance.

## 7. Cross-domain application scope

![Cross-domain RDI applications](../figures/Fig-013-Cross-Domain-RDI-Applications.png)

| Domain | Historical experience | Residual question | Direction question |
|---|---|---|---|
| Mineral exploration (AI Geometrics) | Geological, geochemical, and geophysical observations with known outcomes | Which relevant indicators or sampling regions remain unexamined? | Which feasible sampling or survey action should be considered next? |
| Legal analysis | Jurisdiction-specific cases, legal elements, and evidence records | Which relevant element or evidence remains unsupported? | Which lawful research or evidence-gathering step is appropriate? |
| Engineering | Designs, constraints, tests, and failure histories | Which constraint, failure mode, or test remains insufficiently examined? | Which test or design investigation should be prioritized? |
| SQL analytics | Schemas, query histories, results, and analytical methods | Which relevant relationship, subgroup, or condition may have been missed? | Which authorized read-only query should be considered next? |

The shared skeleton does not eliminate domain-specific modeling. Geological interpretation, legal authority, engineering safety, and database semantics require qualified domain constraints and expertise. Historical legal patterns do not establish current law; geological similarity does not guarantee a deposit; engineering guidance does not authorize unsafe operation.

SQL has a dual role: it is both a medium for RDI computation and a potential object of RDI guidance.

## 8. Functional digital biomimicry

RDI is motivated in part by a broad functional analogy to animal intelligence: perception is interpreted against experience, discrepancies can redirect attention, and subsequent actions produce new observations. The cycle can be abstracted as:

**Observation → Experience localization → Residual → Direction → New observation.**

This is functional digital biomimicry, not a claim that biological brains implement CCC, SQL, or differential trees. Nor does the proposed cycle establish consciousness or biological equivalence. Its engineering value is to motivate active observation, context-dependent expectations, feedback, and experience adaptation.

## 9. MapReduce as a computing-paradigm precedent

MapReduce demonstrated that a small set of reusable computational abstractions could support diverse large-scale data-processing workloads. Its separation of application logic from execution concerns, and its emphasis on data-local computation where feasible, provide useful engineering inspiration for SI.

RDI proposes a related but distinct investigation:

| Computing role | MapReduce reference | Candidate SI primitive |
|---|---|---|
| Transformation | Map | Metric and Perspective mapping |
| Organization | Shuffle and grouping | Differential and multi-plane organization |
| Aggregation | Reduce | Global and local CCC computation |
| Structural comparison | Application-defined logic | Localization and residual computation |
| Guidance and evolution | Application-defined logic | Direction generation and qualified structural update |

This is a conceptual comparison, not a strict algorithmic correspondence or claim that MapReduce cannot implement SI workloads. MapReduce is also not synonymous with SQL or the entire search-engine backend.

A candidate abstraction, Map–Organize–Reduce–Residual (MORR), may help identify reusable SI operators, followed by optional Direct and Grow operations. It is a research proposal, not an established distributed execution model.

An important SI design objective is to reduce information without losing structurally valuable differences. Derived structures may become reusable intelligence assets for subsequent queries, provided their evidence, applicability, and versions are preserved.

Distributed CCC computation requires explicit algebraic investigation. For partitions A and B, whether `CCC(A ∪ B) = Merge(CCC(A), CCC(B))` holds depends on the CCC definition, retained state, partition semantics, and merge operator. It must not be assumed. Associativity, commutativity, incremental maintenance, and communication costs are future research questions.

## 10. SI-SQL and in-situ structural computing

The second RDI research track investigates a systematic SQL-oriented API for reusable SI algorithms. SQL provides a familiar interface to structured data, filtering, joins, grouping, views, and extensible functions. Views can express explicit Perspectives, while specialized engines may implement computations not conveniently expressed in relational SQL.

The proposed architecture separates the SQL interface, SI execution engine, and data/structure storage. In-situ execution means performing computation as close to authorized data as practicable; an SQL interface alone does not guarantee data locality, security, or distributed scalability.

| API family | Illustrative candidate names |
|---|---|
| Metric | `SI_METRIC_ENCODE`, `SI_DISTANCE` |
| Organization | `SI_BUILD_DIFF_TREE`, `SI_UPDATE_TREE` |
| CCC | `SI_CCC`, `SI_INVERSE_CCC` |
| Localization | `SI_LOCALIZE` |
| Residual | `SI_RESIDUAL` |
| Qualification | `SI_QUALIFY` |
| Direction | `SI_NEXT_OBSERVATION`, `SI_NEXT_ACTION` |
| Perspective and evidence | `SI_COMPARE_PERSPECTIVES`, `SI_EXPLAIN` |

The names are provisional. No database dialect, function signatures, or executable implementation is asserted in this overview. [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md) will define the proposed interface contracts.

Potential benefits include reduced data movement, reusable structural computation, reproducible evidence paths, and reduced unnecessary LLM context consumption. These are testable hypotheses. Access control, resource limits, transaction boundaries, snapshot consistency, and auditability remain explicit engineering requirements.

## 11. LLM and SI hybrid calling intelligence

LLMs may interpret user goals, propose Perspectives, generate candidate SQL, select SI operators, compose Calling Paths, and explain structured results. SI operators should provide inspectable computational outputs with evidence and uncertainty. Neither component is assumed infallible.

A candidate Calling Path is:

`SI_LOCALIZE → SI_QUALIFY → SI_RESIDUAL → SI_NEXT_OBSERVATION → feedback`.

Other paths may include reverse CCC, alternative Perspectives, or additional qualification. API contracts should make these paths reproducible and comparable. Generated queries must be validated against schemas, permissions, and execution policies before use. An LLM proposal is not authorization to execute a consequential action.

Stable SI APIs may also become an executable Method Vocabulary: methods can be represented as compositions of callable operations, compared through outcomes, imitated across domains, and revised in response to counterexamples. This connects SI-SQL to Language Scaling and method learning without requiring that the initial MVP implement autonomous method evolution.

## 12. Residual-driven experience and method evolution

Feedback may confirm an expectation, reject a candidate CCC, reveal a deficient Perspective, or suggest a previously unrepresented pattern. Qualified updates can include local evidence additions, candidate CCC branching, revised applicability conditions, or Method changes.

The proposed growth lifecycle is candidate generation → evidence collection → qualification → versioned update → evaluation or rollback. A single unexplained residual is not sufficient evidence for a permanent structural change. Preserve previous versions and compare proposed updates against held-out or subsequent observations where possible.

RDI draws on the broader SI research program, including DGML-IFL, MET, IBMT, GRMI, LMSI, MSCWEA, CICWE, MES-SI, and CDE. These provide conceptual resources for method learning, encoding, multi-plane organization, and constrained evolution. Their integration and effectiveness in RDI remain to be demonstrated.

## 13. MVP architecture and acceptance boundary

| Stage | Proposed deliverable | Status at v0.1.0 |
|---|---|---|
| MVP-0 | Minimal reproducible localization, residual, and direction labs | Planned |
| MVP-1 | First SI-SQL core interfaces and data-local execution experiment | Planned |
| MVP-2 | At least two domain adapters sharing core operators | Planned |
| MVP-3 | Multi-Perspective active observation loop | Advanced target |
| MVP-4 | Qualified incremental CCC and method evolution | Future research |

MVP-0 through MVP-2 define the proposed basic graduation-project acceptance scope. MVP-3 and MVP-4 are not mandatory for the initial engineering demonstration.

Acceptance should require reproducible inputs and outputs, explicit missing-state semantics, traceable candidate and residual evidence, qualified directional outputs, documented failure and abstention cases, and demonstrated reuse of core interfaces across at least two domains. Concrete datasets, numerical performance thresholds, database selection, and implementation language remain open decisions. The project should not claim production readiness from a synthetic demonstration.

## 14. Evaluation and falsifiability

Evaluation should separate retrieval quality, residual quality, direction quality, computational cost, and cross-domain reuse. Suggested measures include candidate recall, residual precision and recall on labeled or deliberately masked observations, false alerts, next-observation utility and cost, constraint violations, evidence traceability, data movement, latency, and interface reuse.

Relevant baselines include nearest-neighbor retrieval, clustering and anomaly detection, case-based reasoning, rule systems, active learning, traditional SQL analytics, and LLM with retrieval-augmented generation. Comparisons should use matched information, goals, and resource budgets where practicable. MapReduce is primarily an infrastructure and abstraction reference, not a direct residual-detection baseline.

Historical data must be partitioned to prevent outcome or future-information leakage. Synthetic masking tests should be complemented by realistic missingness and out-of-distribution cases. Negative results, failed directions, and cases requiring abstention are research assets rather than results to discard.

Core hypotheses include whether local CCC improves residual discovery, whether qualification reduces false matches, whether active observation improves information acquisition under cost constraints, and whether shared SI-SQL operators provide measurable cross-domain reuse and data-local execution benefits. None is presented as validated in this release.

## 15. From RDI to SIDC: a two-step strategy

RDI is the immediate application-facing research project. SI-SQL is the reusable engineering bridge. Structural Intelligence Data Computing (SIDC) is the longer-term computing-paradigm research direction.

The proposed strategy is deliberately bottom-up:

1. Implement and evaluate RDI's small intelligence skeleton.
2. Identify reusable operators through actual application requirements.
3. Test reuse across domains and, where feasible, across RDI and Market Informetrics (MI-SESI).
4. Extract shared interface semantics while retaining application-specific residuals.
5. Qualify, version, and evolve the resulting computing primitives.
6. Formulate SIDC as an independent research program when sufficient conceptual and engineering evidence has accumulated.

RDI and MI-SESI are complementary system-level applications: RDI emphasizes observation-relative residuals and directional guidance, while MI-SESI emphasizes event sequences, triggering, temporal evolution, and subject interference. Their boundaries are not exclusive. Shared infrastructure is a research opportunity rather than a demonstrated integration.

This approach avoids requiring a universal computing platform before delivering a useful application. It also treats the growth of SI's own computing infrastructure as a potential instance of method learning.

## 16. Limitations and open research questions

RDI depends on historical evidence quality, Perspective adequacy, comparison semantics, and candidate qualification. Sparse or biased experience may produce misleading expectations. Missingness may be informative. Correlated evidence must not be counted as independent support. Direction generation may require causal knowledge not present in historical similarity alone.

Open questions include how to select granularity, calibrate uncertainty, compare incompatible Perspectives, distinguish novelty from error, qualify reverse inference, rank directions under uncertain costs, and preserve valuable differences during distributed aggregation. Privacy, authorization, domain safety, and reproducibility are necessary constraints rather than optional extensions.

## 17. Repository reading guide

- Foundations: [RDI-002](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md), [RDI-003](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), [RDI-004](RDI-004-Partial-Observations-and-Two-Phase-Localization.md).
- Core intelligence: [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md) through [RDI-008](RDI-008-Active-Observation-and-Interactive-Guidance.md).
- Organizational intelligence: [RDI-009](RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md).
- Computing infrastructure: [RDI-010](RDI-010-MapReduce-and-Structural-Computing-Primitives.md), [RDI-011](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md), [RDI-012](RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md).
- Growth and strategy: [RDI-013](RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [RDI-014](RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md).
- Engineering: [MVP architecture and acceptance](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md), [implementation entry](../implementation/README.md).
- Research: [claims and evidence](../research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](../research/TESTABLE-HYPOTHESES.md), [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 18. Conclusion

RDI proposes to turn two familiar questions into reusable structural intelligence operations: what has been missed, and what should happen next? Differential organization and multi-granularity CCC provide candidate experience structures; qualification and residual discovery identify meaningful differences; directional intelligence converts these differences into evidence-linked proposals for observation, action, re-localization, or growth.

The project couples this application-facing skeleton with a systematic investigation of SI-SQL, inspired by the reusable abstractions and data-local computing principles of MapReduce. Its long-term ambition is not to declare a new general-purpose computing paradigm prematurely, but to let SIDC emerge from qualified, reusable engineering experience.

**RDI first. SI-SQL as the bridge. SIDC through bottom-up growth.**

## References and research lineage

- Dean, J., and Ghemawat, S. (2004). *MapReduce: Simplified Data Processing on Large Clusters*. Proceedings of OSDI 2004. Historical computing-paradigm reference.
- Aamodt, A., and Plaza, E. (1994). *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches*. AI Communications, 7(1), 39–59. Related experience-based reasoning reference.
- Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648. Related active observation reference.
- SI research lineage: [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence). These are conceptual lineage pointers, not evidence of RDI validation.

---

*Research release note: This overview specifies a proposed framework. Relative repository links and figure references target the planned v0.1.0 repository structure; their target assets are to be generated during repository preparation.*
