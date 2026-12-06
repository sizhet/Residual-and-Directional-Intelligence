# RDI-011 — SI-SQL and In-Situ Structural Computing

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending

## Abstract

Residual and Directional Intelligence (RDI) requires more than a collection of intelligent algorithms. It requires a reusable computing substrate through which historical evidence can be organized, localized, compared, qualified, and transformed into residuals and directional guidance. This paper proposes SI-SQL, a logical interface connecting Structural Intelligence (SI) primitives with relational data systems and external structural computing engines. Its objective is to make structural operations callable near their evidence, while preserving provenance, perspective-specific semantics, qualification boundaries, and incremental evolution. SQL is treated both as a mature expression and execution medium and as an object of intelligent discovery and generation. The proposal separates interface semantics from physical execution, and does not assume that SQL syntax alone guarantees data locality, scalability, or intelligence. A staged MVP uses fixed perspectives, differential trees, multi-granularity CCC, two-phase localization, Two-Ways CCC, residual objects, and qualified directions. Cross-domain reuse between RDI and Market Informetrics (MI-SESI) is proposed as a test of the emerging substrate, rather than as proof of a universal computing architecture.

**Keywords:** SI-SQL, in-situ computing, differential trees, CCC, Two-Ways CCC, residual intelligence, method vocabulary, data locality, SQL views, structural computing.

![SI-SQL and in-situ hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## 1. Motivation: from intelligent algorithms to callable computing primitives

A historical database may contain millions of observations without providing a useful answer to either of the two central RDI questions: What have I missed? What should I do next? Conventional SQL can retrieve, join, group, and aggregate records, but the interpretation of their structural relationships and the qualification of their applicability generally require additional domain semantics and algorithms.

The proposed SI-SQL layer exposes these additional operations as reusable contracts. A mineral exploration application, a legal evidence application, and an engineering failure analysis application should be able to invoke the same logical localization or residual interface while supplying different perspectives, metrics, constraints, and evidence.

The objective is not to replace SQL or to rename existing database operations. It is to identify the smallest useful family of structural operations that can be composed, tested, and reused. The MapReduce analogy developed in [RDI-010](RDI-010-MapReduce-and-Structural-Computing-Primitives.md) motivates this search for a compact computing vocabulary, but does not establish that the proposed operations possess MapReduce's execution properties.

## 2. Three architectural layers

| Layer | Responsibility | Explicit boundary |
|---|---|---|
| SI-SQL logical interface | Typed invocation, composition, result schemas, capability discovery | Does not prescribe physical execution |
| SI execution engine | Metric mapping, tree traversal, CCC computation, inverse search, qualification, residual and direction generation | Does not own all domain semantics or authorization |
| Data and execution substrate | SQL storage, indexes, snapshots, transactions, local or distributed workers | Does not automatically provide structural intelligence |

The logical interface may be implemented using SQL views, table-valued functions, stored procedures, application-side adapters, or a combination. An external SI engine may implement operations that are inconvenient or inefficient in relational algebra. The database remains a source of evidence and a possible execution environment, not a mandatory implementation language for every algorithm.

```mermaid
flowchart TD
    A[Human or LLM caller] --> B[Typed SI-SQL interface]
    B --> C[Execution planner and policy checks]
    C --> D[SQL-local operators]
    C --> E[External SI engine]
    D --> F[Versioned evidence and structural indexes]
    E --> F
    D --> G[Evidence-linked result]
    E --> G
    G --> A
    G --> H[Authorized feedback and growth]
```

A logical call should have equivalent documented semantics across supported implementations. Approximate execution must be explicitly identified; it must not silently replace exact execution.

## 3. In-situ structural computing

In-situ computing has two complementary meanings in this program.

**Evidence locality** means that filtering, projection, grouping, and suitable structural operations execute near the relevant stored evidence, reducing unnecessary movement of raw data. **Structural locality** means that computation occurs within the relevant perspective, subtree, CCC scope, or candidate evidence neighborhood, rather than recomputing an entire global structure for every request.

Neither property follows automatically from the use of SQL. A database function may materialize a large intermediate table, a remote engine may transfer an entire dataset, and an apparently local tree update may invalidate global statistics. Physical plans and measured resource use must establish locality claims.

The initial implementation should compare at least two execution strategies: a bulk-export reference implementation and a data-local implementation using database-side filtering and bounded candidate retrieval. Both must use the same evidence snapshot and logical operator semantics. Compare bytes transferred, wall-clock time, memory use, and result agreement. Data-local execution is a hypothesis to test, not a performance claim.

## 4. Evidence, perspective, and metric contracts

A call must identify its evidence snapshot, perspective version, metric definition, observation state, and applicable constraints. A numeric coordinate without these references is not sufficient for reliable comparison.

A perspective can define a SQL view over raw evidence, a mapping from records to metric observations, a set of applicable dimensions, and the permitted interpretation of those dimensions. A metric may be a genuine mathematical metric or a documented dissimilarity function. The engine must not use metric-dependent pruning for a function that lacks the required mathematical properties.

Missing observations are represented separately from observed absence, measured zero, and other observation states defined in the observation schema. A SQL NULL alone cannot encode all of these meanings. Comparison coverage must accompany distance results when observations are incomplete.

The MVP uses manually registered, immutable perspective versions. Generated perspectives remain candidates until their semantic mappings, evidence coverage, and applicability have been reviewed.

## 5. Candidate logical operator family

The following names describe proposed logical contracts, not built-in SQL functions or a finalized implementation standard.

| Operator | Logical result |
|---|---|
| `SI_METRIC_ENCODE` | Metric observation, state mask, provenance |
| `SI_DISTANCE` | Distance or dissimilarity, comparison coverage, validity |
| `SI_BUILD_DIFF_TREE` | Versioned differential organization |
| `SI_UPDATE_TREE` | Candidate incremental structural delta |
| `SI_CCC` | Scope-specific commonality representation and retained differences |
| `SI_INVERSE_CCC` | Candidate conditions, explanations, or missing observations |
| `SI_LOCALIZE` | Ranked candidate structures and search completeness metadata |
| `SI_RESIDUAL` | Evidence-linked structural residual objects |
| `SI_QUALIFY` | Applicability status, scope, supporting and opposing evidence |
| `SI_NEXT_OBSERVATION` | Candidate observation requests |
| `SI_NEXT_ACTION` | Candidate solution directions, subject to authorization |
| `SI_COMPARE_PERSPECTIVES` | Qualified cross-perspective relations and unresolved conflicts |
| `SI_EXPLAIN` | Traceable explanation of an existing result |

The family supports the Map–Organize–Reduce–Residual (MORR) abstraction, with localization and qualification as explicit supporting operations. Direct and Grow are optional extensions, not mandatory stages of a linear pipeline.

A CCC is not universally a centroid, a mean, or a fixed-length vector. Its representation and comparison contract depend on the registered structural method. A numerical range summary is only one MVP implementation.

## 6. Logical invocation and result envelope

Every operator should have a versioned signature and a machine-readable capability description. A common result envelope may include:

```text
ResultEnvelope
  invocation_id
  operator_id, operator_version
  input_object_refs
  evidence_snapshot_id
  perspective_id, perspective_version
  metric_id, metric_version
  method_id, method_version
  result_object_refs
  status, completeness, approximation_metadata
  supporting_evidence_refs, opposing_evidence_refs
  unresolved_residual_refs
  execution_plan_ref, resource_usage
```

Execution status is separate from epistemic qualification. A successful computation may return no qualified candidate; an interrupted computation may return partial results without establishing that the omitted candidates are irrelevant.

The engine should distinguish invalid input, unsupported capability, insufficient evidence, exhausted budget, and execution failure. Empty output is not a substitute for these distinctions.

## 7. Relational storage and structural objects

A minimal logical storage design contains the following relations. Names and fields are illustrative and will be refined in SPEC-008 and SPEC-009.

```sql
CREATE TABLE evidence_record (
    evidence_id VARCHAR(128) PRIMARY KEY,
    snapshot_id VARCHAR(128) NOT NULL,
    source_ref VARCHAR(512) NOT NULL,
    observed_at TIMESTAMP,
    payload_ref VARCHAR(512) NOT NULL
);
CREATE TABLE perspective_registry (
    perspective_id VARCHAR(128) NOT NULL,
    version_no INTEGER NOT NULL,
    mapping_ref VARCHAR(512) NOT NULL,
    metric_ref VARCHAR(512) NOT NULL,
    lifecycle_status VARCHAR(32) NOT NULL,
    PRIMARY KEY (perspective_id, version_no)
);
CREATE TABLE structural_node (
    structure_version VARCHAR(128) NOT NULL,
    node_id VARCHAR(128) NOT NULL,
    parent_node_id VARCHAR(128),
    ccc_ref VARCHAR(512),
    membership_ref VARCHAR(512) NOT NULL,
    PRIMARY KEY (structure_version, node_id)
);
```

A complete implementation additionally needs observation dimensions and states, node membership, CCC representations, residual objects, qualification records, direction objects, and invocation traces. Large payloads may reside outside relational tables provided references remain resolvable under the snapshot and access policy. Parent links and memberships must be checked for structural consistency. This abbreviated DDL is not a production migration and does not implement all referential constraints.

## 8. SQL views as perspectives

A view can express a reproducible projection of historical evidence into a domain-specific observation space. For example, an exploration view may expose normalized geochemical indicators, whereas an engineering view exposes measured loads and material characteristics. A separate mapping registry identifies units, transformations, missing-state rules, and the metric.

SQL view generation is a promising research direction because a new view may expose relationships hidden by an existing projection. However, syntactically valid SQL is not necessarily a valid perspective. A join can duplicate evidence, a filter can remove counterexamples, and normalization can obscure meaningful differences.

Generated views therefore require schema validation, cardinality checks, provenance preservation, access checks, semantic review, and comparison with existing perspectives. A candidate view must not silently replace an established perspective. Versioning and reversible promotion are required.

## 9. Example calling path: partial observation

Consider the synthetic observations used throughout the RDI introductory series:

| Record | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |
| new observation | 2 | 3 | unknown |

Under a fixed toy perspective, a partition at A = 5 produces two groups. The first group's range CCC is A:[2,3], B:[3,4], C:[8,9]. The second group's range CCC is A:[8,9], B:[7,8], C:[2,3].

Using equal-weight root-mean-square distance on observed dimensions to group means, the first candidate has distance 1/3 and the second has distance sqrt(29.444...) or approximately 5.43. Both comparisons have dimension coverage 2/3. The first candidate is more similar, but its applicability remains conditional on the missing dimension and other constraints.

The following is illustrative SQL-like pseudocode. The named table-valued functions are proposed adapters, not executable functions in an unmodified database.

```sql
WITH candidates AS (
    SELECT * FROM SI_LOCALIZE('obs-new', 'perspective-v1', 'tree-v1')
), qualified AS (
    SELECT q.*
    FROM candidates c
    CROSS JOIN LATERAL SI_QUALIFY('obs-new', c.candidate_id) q
), residuals AS (
    SELECT r.*
    FROM qualified q
    CROSS JOIN LATERAL SI_RESIDUAL('obs-new', q.qualification_id) r
)
SELECT d.*
FROM residuals r
CROSS JOIN LATERAL SI_NEXT_OBSERVATION(r.residual_id) d;
```

The example returns a candidate request to observe C, with references to the first group's historical range and the unresolved qualification. It does not impute C as an established fact. A measured C of 8 supports the first candidate; a measured C of 1 challenges it and motivates further localization or investigation. Neither observation automatically proves a causal relationship or justifies a structural branch.

## 10. Two-phase localization and Two-Ways CCC

Phase I should exploit suitable indexes, tree summaries, or bounded structural search to retrieve plausible candidates. Phase II retrieves the evidence necessary for finer comparison and qualification. Search completeness and pruning assumptions must be returned explicitly.

Forward CCC computes conditional expectations or commonality under a specified scope. Inverse CCC searches for candidate conditions compatible with an observation, desired state, or unresolved residual. Inverse results may be multiple, empty, or underdetermined. They are not automatically causal explanations.

The SI-SQL interface should preserve the relationship between the forward and inverse computations, including counterexamples, constraint violations, and scope changes. A caller must be able to inspect why a candidate was retained or rejected rather than receiving only a similarity score.

## 11. Residual and direction as queryable intelligence objects

Residuals should be persisted or returned as typed objects rather than unstructured messages. The initial taxonomy includes Missing, Deviation, Contradiction, Sequence, Coverage, and Novelty. Multiple labels may apply to a single residual. Each object links the observation, reference CCC, qualification scope, evidence, and unresolved attribution.

Directions may be Observe, Act, Re-localize, or Evolve. Observation directions request information; solution directions propose interventions. Their execution permissions differ. A query returning a direction does not authorize its execution.

This separation allows subsequent SQL queries to retrieve recurring residuals, compare the effectiveness of past observation requests, and organize direction-selection methods. Such meta-level analysis connects SI-SQL to method learning rather than restricting it to static data retrieval.

## 12. Physical execution and distributed computation

A planner may push filters and projections into the database, execute local aggregates, retrieve candidate node summaries, or delegate complex inverse search to an external engine. Operator capabilities should describe exactness, supported input types, required data access, and potential side effects.

Some CCC implementations admit mergeable sufficient statistics. For a scalar mean, a partition summary (count, sum) combines by componentwise addition. A mean of partition means without counts is generally incorrect. Range summaries combine through minima and maxima but lose distributional information. Neither example proves that arbitrary structural CCCs are mergeable.

Differential-tree construction may depend on partition boundaries, ordering, or global comparisons. Distributed construction must specify whether the result is equivalent to a centralized reference or merely an approximation. Retained residual evidence, membership, and provenance must remain accessible even when summaries are merged.

## 13. Incremental growth and transaction boundaries

Read-only structural queries should operate on a consistent snapshot. Updates to experience structures should create candidate deltas, not overwrite validated structures in place without review. A delta can describe changed memberships, revised CCCs, new residuals, or proposed branches.

A Constrained Delta Evolution (CDE) workflow should validate invariants and applicability, record the parent version, and support rollback. Concurrent updates require conflict detection or a documented merge policy. Idempotency keys prevent repeated requests from applying the same delta twice.

A practical MVP may use full rebuilds as a reference oracle for incremental updates. Compare affected summaries, memberships, and downstream results after each accepted delta. A local update is valuable only if it preserves the declared correctness contract or explicitly records approximation.

## 14. LLM + SI hybrid calling intelligence

An LLM can interpret a task, propose a perspective, generate a candidate calling path, and explain structured results. SI operators provide explicit computation, evidence linkage, qualification, and reproducible traces. Neither component should be assumed infallible.

The SI-SQL registry becomes an executable Method Vocabulary: operator names are connected to signatures, preconditions, output types, examples, and known failure modes. Language Scaling can then expand the range of tasks expressible through combinations of existing operations without requiring every task to be implemented as a new monolithic program.

A calling path should be validated before execution for type compatibility, scope, permissions, resource budget, and side effects. Generated SQL must use parameter binding, restricted execution roles, and appropriate statement controls. A natural-language explanation must not upgrade a candidate result to a validated conclusion.

Method learning may compare alternative paths, localize failures to particular operators or transitions, and propose revised methods. Qualification of a new method requires evidence beyond a single successful invocation. See [RDI-012](RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md) and [RDI-013](RDI-013-Residual-Driven-Experience-and-Method-Evolution.md).

## 15. SQL as both computing medium and guidance object

SQL itself can become a domain of RDI. Given a partially developed query and historical query traces, the system may identify missing joins, unexamined evidence dimensions, contradictory predicates, or untested assumptions. It may propose a next query as an observation action.

For example, a query that reports only successful exploration sites may omit unsuccessful sites required for qualification. The system could propose a read-only comparison query over both groups. Whether the query is meaningful depends on sampling, data availability, and the definition of success, not merely syntactic correctness.

This dual role creates a feedback opportunity: SI-SQL can support the discovery of better SQL calling paths, while those paths can become historical method experience. It does not imply unrestricted self-modification or autonomous database access.

## 16. Cross-domain reuse and the emergence of SIDC

RDI emphasizes observations, residuals, and directions. MI-SESI emphasizes event sequences, trajectories, triggering patterns, and subject intervention. Both may require metric encoding, differential organization, CCC, localization, inverse computation, and qualification.

A shared logical API is useful only if its semantics remain stable across these different workloads. Domain-specific event ordering, temporal leakage prevention, causal constraints, and action authorization must remain explicit rather than being hidden inside generic names.

The proposed Structural Intelligence Data Computing (SIDC) direction should emerge bottom-up from demonstrated reuse. RDI and MI-SESI are application-driven tests of the abstraction. No independent universal platform or scalability claim is required for the first release.

## 17. MVP roadmap and acceptance criteria

| Stage | Deliverable | Acceptance criterion |
|---|---|---|
| MVP-0 | Small deterministic labs | Reproduce known candidates, residuals, and directions; preserve missing states |
| MVP-1 | Core SI-SQL adapter and locality experiment | Typed calls, traceable outputs, reference agreement, measured transfer and latency |
| MVP-2 | Two domain adapters using shared operators | Same logical contracts with explicit domain mappings; no hidden semantic changes |
| MVP-3 | Multi-perspective active observation | Preserve conflicting candidates and qualify cross-perspective relations |
| MVP-4 | Incremental experience and method growth | Versioned deltas, rollback, comparison against reference rebuilds |

MVP-0 through MVP-2 constitute the initial engineering target. Later stages are research extensions. Database engine, programming language, and deployment model remain open until implementation requirements and benchmarks justify a selection.

## 18. Evaluation, baselines, and testable hypotheses

Compare against ordinary SQL filtering and aggregation, exhaustive masked-distance search, bulk-export structural computation, and a non-growing reference pipeline. For each comparison use identical evidence snapshots, task definitions, and relevant constraints. Record failed and incomplete runs as well as successes.

- **H1 — Semantic reproducibility:** supported implementations of an exact logical operator return equivalent results under the same versioned inputs. Falsified by unexplained disagreement.
- **H2 — Data locality:** bounded database-side candidate retrieval reduces transferred bytes relative to bulk export on suitable workloads without violating result contracts. Measure latency separately; reduced transfer need not imply faster execution.
- **H3 — Cross-domain reuse:** at least two domain adapters reuse core operators without changing their declared semantics. Falsified if core operators require incompatible domain-specific reinterpretation.
- **H4 — Structural locality:** incremental updates reduce affected computation relative to full rebuilds while preserving declared result equivalence or approximation bounds.
- **H5 — Calling intelligence:** typed operator contracts and qualification checks reduce unsupported or invalid calling-path outputs relative to an unconstrained LLM baseline on a held-out task set.

Report candidate recall against exhaustive search, residual precision and recall where labels exist, coverage, qualification errors, direction usefulness, transfer volume, latency, peak memory, and implementation effort. Thresholds should be fixed before confirmatory evaluation. No empirical results are claimed in this release.

## 19. Failure modes and open research questions

Key risks include hidden data movement, stale structural indexes, incompatible metric versions, unsafe pruning, duplicate evidence caused by joins, loss of residual information during aggregation, unauthorized generated queries, and treating a successful execution as epistemic validation.

Open questions include the algebra of mergeable structural CCCs, the optimal granularity of logical operators, automatic execution-plan selection, the representation of inverse results, cross-plane identity alignment, and the qualification of generated SQL perspectives. Another question is whether a small operator vocabulary can support genuinely growing method intelligence without becoming either too rigid or too broad to validate.

The research strategy is to preserve these uncertainties as explicit residuals and use implementation evidence to refine the interface.

## 20. Conclusion

SI-SQL is proposed as a bridge between structural intelligence algorithms and mature data computing infrastructure. Its value should be demonstrated through explicit semantics, evidence-local execution, reusable operator contracts, and qualified cross-domain calling paths.

**Bring structural computation to the relevant evidence, preserve the evidence behind the result, and let reusable computing primitives emerge from validated applications.**

The initial goal is a small, working, inspectable substrate for RDI. Broader SIDC infrastructure should follow from demonstrated reuse and measured engineering benefits, not from architectural ambition alone.

## Related repository documents

- [RDI-002 — Historical Experience and Metric Observation Spaces](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [RDI-010 — MapReduce and Structural Computing Primitives](RDI-010-MapReduce-and-Structural-Computing-Primitives.md)
- [RDI-014 — From RDI to SIDC](RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-007 — SQL Discovery and Next Query Lab](../examples/EX-007-SQL-Discovery-and-Next-Query-Lab.md)
- [EX-009 — SI-SQL Calling Path and Cross-Domain Reuse Lab](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)
- [EXT-005 — SI-SQL as an Executable Method Vocabulary](../extensions/EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md)
- [EXT-006 — Growing Perspectives and SQL View Generation](../extensions/EXT-006-Growing-Perspectives-and-SQL-View-Generation.md)

## Background references

- Codd, E. F. (1970). A Relational Model of Data for Large Shared Data Banks. *Communications of the ACM*, 13(6), 377–387.
- Selinger, P. G., et al. (1979). Access Path Selection in a Relational Database Management System. *Proceedings of ACM SIGMOD*.
- Dean, J., and Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. *OSDI*.
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence).
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).

The background references motivate the design; they do not establish the proposed SI-SQL claims. Planned repository links and figure references are included for assembly of the v0.1.0 release.
