# RDI-010 — MapReduce and Structural Computing Primitives

**Series:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending

![MapReduce and SI computing primitives](../figures/Fig-010-MapReduce-and-SI-Computing-Primitives.png)

## Abstract

MapReduce demonstrated how a small computational vocabulary, coupled with a runtime that manages partitioning, communication and execution, can support a wide variety of data-processing tasks. RDI asks whether a similarly economical vocabulary can support structural intelligence over historical experience. This paper proposes Map–Organize–Reduce–Residual (MORR), a candidate abstraction that combines perspective-dependent representation, differential organization, multi-granularity CCC computation and explicit residual discovery. Directional guidance and qualified structural growth are optional downstream operations, rather than mandatory components of every computation. The central challenge is to reduce information without destroying differences that may become valuable for future localization, qualification or method learning. We distinguish interface design from runtime scalability, specify conditions for distributed reduction, and propose a falsifiable MVP program leading toward SI-SQL and, eventually, a bottom-up Structural Intelligence Data Computing (SIDC) framework.

## 1. Motivation and scope

RDI begins with historical observations and asks what a current observer may have missed, what should be done next, and what the intelligence system itself should learn. These questions recur in mineral exploration, legal evidence analysis, engineering failure analysis and SQL discovery. Their domain semantics differ, but their computational requirements overlap: encode observations, organize experience, localize candidates, summarize commonality, discover differences, qualify applicability and return actionable evidence.

Rather than implement each application as an independent stack, RDI investigates reusable structural operators. This is an infrastructure hypothesis, not a claim that all intelligence can be reduced to four operations. The goal is a small initial vocabulary with explicit extension points and observable failure modes.

The first application track remains RDI itself. The infrastructure track develops only the operators needed by concrete applications. SIDC is a possible later generalization, not a prerequisite for implementing RDI.

## 2. What MapReduce teaches — and what it does not

In classical MapReduce, a map function produces intermediate key-value pairs; the runtime groups values by key and invokes a reduce function for each group. Partitioning, scheduling, data movement and fault handling are runtime responsibilities. A combiner may reduce communication when its use preserves the semantics of the computation.

Three lessons motivate this work:

- A narrow interface can support a broad application space.
- Separating application semantics from execution mechanics can enable reusable infrastructure.
- Moving computation toward stored data can reduce unnecessary transfer, subject to the storage layout and execution plan.

The analogy has limits. MapReduce grouping is not equivalent to differential-tree construction. Its reducer is not inherently a CCC operator, and it does not intrinsically discover structural residuals or qualify experience. Iterative, stateful, graph-based and interactive computations may require different execution models. A SQL wrapper around an SI algorithm does not by itself deliver data locality or distributed scalability.

MORR therefore borrows an architectural lesson, not a claim of mathematical equivalence or superiority.

## 3. Candidate MORR abstraction

Let E denote a versioned collection of historical experience, p a registered perspective, q a current observation, and b an execution budget. A conceptual pipeline is:

```mermaid
flowchart LR
    E[Historical experience] --> M[Map]
    M --> O[Organize]
    O --> R[Reduce]
    R --> L[Localize and qualify]
    Q[Current observation] --> L
    L --> X[Residual]
    X --> D[Optional Direct]
    D --> F[Authorized feedback]
    F --> G[Optional Grow]
    G --> O
```

The four names describe logical responsibilities rather than a mandatory physical sequence. Organize and Reduce may alternate; localization may occur before fine-grained reduction; residual discovery may trigger another mapping or organization operation. Existing indexes and CCC objects may be reused rather than rebuilt per request.

| Primitive | Logical input | Logical output |
|---|---|---|
| Map | Evidence, perspective, metric definition | Typed observations with provenance and masks |
| Organize | Observations, organization policy | Differential structures and membership references |
| Reduce | Qualified node members, CCC definition | CCC objects, support and retained differences |
| Residual | Current observation, candidate experience, qualification context | Typed residuals with evidence and uncertainty |
| Direct (optional) | Residuals, objectives, constraints | Candidate observation or solution directions |
| Grow (optional) | Feedback, residuals, versioned structures | Proposed, validated or rejected structural deltas |

Localization and qualification are explicit supporting operators. They must not disappear inside an opaque Reduce operation merely to preserve a four-word acronym.

## 4. Map: perspective-dependent representation

Map transforms source records into comparable structural observations. For a registered perspective p, write M_p(e) = (x, m, u, r), where x is the representation, m is the observation-state mask, u records units and relevant uncertainty, and r references source evidence and transformation versions.

Mapping can include unit conversion, feature extraction, Event/SOS projection, normalization, categorical encoding or constraint extraction. It must preserve the distinction between unknown, observed absence and measured zero. A representation is not a replacement for its source evidence.

Mapping is often record-local and parallelizable. However, normalization learned from a population, temporal windows and relational joins may require shared state or additional passes. Parameters must be frozen or versioned before comparing observations. Training statistics must not incorporate held-out evaluation outcomes.

Multiple maps may project the same source evidence into different perspectives. Their results are not automatically comparable. Cross-plane transfer requires explicit alignment, as discussed in [RDI-009](RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md).

## 5. Organize: differential structures beyond key grouping

Organize arranges mapped observations so that meaningful differences guide localization and refinement. The initial MVP may use a deterministic partition tree with explicit split predicates. More general differential trees, overlapping memberships and multi-plane organizations remain possible.

Each node should identify its membership, split policy, parent or related nodes, perspective version, and evidence scope. A split is a structural decision; it is not necessarily a discovered causal boundary. Its value must be evaluated against downstream tasks.

Unlike ordinary key grouping, differential organization may depend on distances, constraints, observed residuals and the granularity required by a task. A local split can improve discrimination while reducing statistical support. A global split can be expensive and unstable under incremental updates. The organization policy should therefore be independently replaceable and testable.

An MVP can compare a fixed threshold tree, flat grouping and exhaustive search. Adaptive splitting should be introduced only after the simpler baselines are operational.

## 6. Reduce: multi-granularity CCC

Reduce constructs CCC objects from a node's experience. A CCC is not restricted to a centroid: it may express intervals, common conditions, relations, constraints, recurring event patterns or other qualified commonality. Its exact semantics are determined by the registered CCC definition.

A reduction result should include the definition and version, support, observation coverage, relevant differences, evidence references, applicability limits and approximation status. A node-level CCC must not silently substitute for a qualified rule.

The same experience can support global, subtree and leaf-level CCCs. Global reduction can expose broad commonality; local reduction can retain distinctions hidden by global aggregation. Neither granularity is universally preferable.

**Reduce without losing structurally valuable differences.**

This principle does not require every summary to contain every raw record. It requires that relevant differences remain recoverable within a declared retention and evidence-access policy. Lossy compression must identify its limitations. If raw evidence is unavailable, the system must not imply that discarded details can be reconstructed.

## 7. Residual: an explicit computational product

Residual compares a current observation with localized experience under an explicit comparison and qualification context. It returns structured objects rather than only a scalar error. The initial taxonomy includes Missing, Deviation, Contradiction, Sequence, Coverage and Novelty residuals.

A residual identifies the observation, candidate CCC, perspective, evidence, expected and observed states, comparison method and attribution hypotheses. It may reveal a gap in the observer, a limitation of historical experience, a mapping error or an unresolved combination of these.

Unknown values are not numeric deviations. Contradictions require comparable propositions and evidence. Novelty is relative to the searched experience and budget, not proof of global uniqueness.

Residuals can themselves become inputs to Map, Organize and Reduce. Recurrent residual patterns may support improved observation methods, revised CCCs or candidate structural branches. Such second-order computation is a research opportunity, not an automatic authorization to modify the system.

## 8. Supporting primitives: localization and Two-Ways CCC

The coarse phase of localization discovers candidates using indexes, tree bounds or inexpensive comparisons. The fine phase compares evidence locally and qualifies applicability. Candidate truncation, approximation and search budgets must be recorded.

Forward CCC computation produces conditional expectations from experience. Inverse CCC computation seeks possible conditions or explanations compatible with observations and constraints. It can return multiple solutions, no solution within a specified search scope, or insufficient evidence. Inverse compatibility is not proof of causation.

The qualification stage separates similarity from applicability. It can preserve a candidate for further observation without granting it authority to guide a solution action. The residual operator may report provisional residuals for unqualified candidates, provided their status is explicit.

See [RDI-004](RDI-004-Partial-Observations-and-Two-Phase-Localization.md), [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md) and [RDI-006](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md).

## 9. Worked example: preserving differences through reduction

Consider six synthetic historical observations under a fixed perspective:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

Map preserves the three coordinates and observation masks. Organize splits at A = 5, yielding L (A < 5) and H (A >= 5). Reduce computes support and coordinate intervals:

| Node | Support | A | B | C |
|---|---:|---|---|---|
| Global | 6 | [2,9] | [3,8] | [2,9] |
| L | 3 | [2,3] | [3,4] | [8,9] |
| H | 3 | [8,9] | [7,8] | [2,3] |

The global mean of C is 32/6, approximately 5.33. Neither local group has a C value near that mean. The global interval is valid but hides the association between A and C.

For q = (2,3,Unknown), localization can identify L using observed coordinates. Residual reports C as missing relative to the candidate experience, with [8,9] as a conditional historical interval, not an imputed fact. If an authorized observation returns C = 8, it supports compatibility with L. If it returns C = 1, the interval deviation is 7. The latter result motivates checking measurement quality, perspective applicability and alternative experience. It does not automatically establish a new class.

The example demonstrates why organization and residual discovery should be explicit. It does not establish statistical reliability: three records per local group are insufficient for many real-world decisions.

## 10. Distributed reduction and mergeability

A distributed runtime needs more than a common API. It needs algebraic or algorithmic conditions under which local computation can be combined without changing the declared result.

For disjoint partitions X and Y, a summary S is mergeable when a defined merge operation satisfies S(X union Y) = merge(S(X), S(Y)), exactly or under a declared error contract. Associativity permits different reduction trees; commutativity permits arbitrary partition order. Identity elements simplify empty partitions. Duplicate handling must be explicit: sum and count are not idempotent.

For numeric intervals and means, a sufficient summary per coordinate is (count, sum, min, max), with count restricted to valid observed values. Merge adds counts and sums and combines minima and maxima. The mean is computed after merging, not by averaging partition means without weights. Empty partitions require a defined null/identity convention.

In the example, local C summaries are (3,25,8,9) and (3,7,2,3). Merging gives (6,32,2,9), exactly reproducing the global summary. It does not reproduce the conditional relationship between A and C unless node membership or conditional summaries are retained.

Medians, learned clusters, arbitrary relational constraints and complex CCC objects may require additional state, approximation or global reconciliation. Exact median computation is possible with sufficient retained information; a median alone is not generally mergeable. Independently constructed differential trees are not guaranteed to merge into the same tree as centralized construction.

A distributed CCC contract should declare mergeability, partition assumptions, overlap policy, ordering sensitivity, approximation bounds where available, provenance and reconciliation requirements. See [EXT-004](../extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md).

## 11. Data locality and physical execution

Logical MORR operators can be implemented using SQL queries, database extensions, vectorized processing, distributed tasks or external SI services. The physical plan should choose where each operation runs.

A database-local filter and aggregation may avoid transferring large evidence tables. An external solver may be preferable for complex inverse CCC computation. A hybrid plan can retrieve compact candidate references and request detailed evidence only when needed. These choices depend on indexes, storage partitioning, network cost, runtime capabilities and workload.

The system should measure bytes read, bytes transferred, CPU time, wall-clock latency, peak memory and index-maintenance cost. A local computation that repeatedly scans a large table may be slower than an external indexed service. Data locality is a testable property, not an automatic consequence of naming an operation SI-SQL.

## 12. SI-SQL as a logical operator interface

The following illustrative interface is pseudocode, not executable SQL or a commitment to a particular database dialect:

```sql
-- Register and materialize a versioned perspective.
SI_METRIC_ENCODE(source_ref, perspective_version);
SI_BUILD_DIFF_TREE(encoded_ref, organization_policy);
SI_CCC(tree_node_ref, ccc_definition_version);

-- Evaluate a current observation.
SI_LOCALIZE(observation_ref, tree_ref, search_budget);
SI_QUALIFY(observation_ref, candidate_ccc_ref, evidence_policy);
SI_INVERSE_CCC(candidate_ccc_ref, observation_ref, constraints_ref);
SI_RESIDUAL(observation_ref, qualified_context_ref);
SI_NEXT_OBSERVATION(residual_set_ref, objective_ref, budget_ref);
SI_EXPLAIN(result_ref);
```

Each operator should expose typed inputs and outputs, version identifiers, execution status, evidence references and relevant limitations. A stable logical contract can permit multiple physical implementations. SQL views can express perspectives, but a view definition alone does not specify a metric, CCC semantics or qualification policy.

[RDI-011](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md) develops this interface and the distinction between storage, execution and calling layers.

## 13. Direct and Grow: closing the intelligence loop

Direct converts residuals into candidate Observe, Act, Re-localize or Evolve directions. It must consider objectives, costs, uncertainty, constraints and qualification. Observation requests and solution actions remain distinct. Neither a residual nor an operator call grants execution authority.

Grow receives feedback and proposes constrained changes to experience, mapping, organization or methods. A CDE-style update should identify the prior version, proposed delta, validation evidence and rollback path. A failed action may indicate a bad method, an incorrect premise, an execution problem or environmental change; attribution must remain open until evidence supports a conclusion.

MORR is useful even without Direct and Grow, for example in an offline structural analysis. Conversely, a full RDI application requires an authorized feedback loop. The optional extensions preserve a small computational core while allowing richer intelligence.

## 14. Method vocabulary and calling paths

Reusable primitives can become an executable method vocabulary for LLM and SI hybrid intelligence. An LLM may propose a calling path, select a registered perspective, formulate a comparison or explain evidence. The SI runtime enforces schemas, budgets, permissions and qualification contracts.

A calling path is itself a candidate method object. Its record can include preconditions, operator versions, branch decisions, intermediate residuals, cost and outcome. Comparing successful and unsuccessful paths may reveal reusable method fragments. DGML-IFL-style method growth can then investigate how these fragments should be qualified, adapted and transferred.

This is distinct from learning model parameters. It is also distinct from merely recording a chain of thought: the proposed object is an observable, executable and testable sequence or graph of operations. Language Scaling may improve access to this vocabulary, but the value of the approach must be measured against simpler orchestration and direct LLM baselines.

## 15. Reference execution contract

```text
run_rdi(snapshot, perspective, observation, budget):
    validate versions, permissions and observation states
    mapped = map(observation, perspective)
    candidates = localize(mapped, snapshot.index, budget)
    for candidate in candidates:
        retrieve required evidence within budget
        context = qualify(mapped, candidate, evidence)
        residuals += discover_residuals(mapped, context)
    return residuals, candidate_statuses, provenance, search_limits
```

The historical index and CCC summaries are built or updated separately using Map, Organize and Reduce. The query path should not rebuild the entire experience structure unless explicitly requested. Partial execution returns partial status, not a fabricated complete result. Repeated read-only calls against the same snapshot and deterministic policy should reproduce their results. Mutating calls require explicit transaction and authorization semantics.

## 16. MVP validation and baselines

MVP-0 establishes hand-checkable examples of mapping, differential organization, CCC and residual discovery. MVP-1 implements the logical SI-SQL core and compares data-local execution with an external processing baseline. MVP-2 demonstrates the same core contracts in at least two domains with different registered mappings and qualification policies. Multi-perspective active observation and incremental method growth are later stages.

| Experiment | Baseline | Evaluation |
|---|---|---|
| Structural reduction | Global aggregation and flat grouping | Residual detection, retained evidence, storage cost |
| Localization | Exhaustive comparison | Candidate recall, latency, comparisons |
| Distributed CCC | Centralized computation | Result equivalence or declared error, communication |
| Data-local execution | External extraction and computation | End-to-end latency, bytes transferred, resource use |
| Cross-domain reuse | Separate domain implementations | Shared operator coverage, adapter effort, correctness |
| Incremental update | Full rebuild | Update cost, result consistency, rollback correctness |

Use synthetic fixtures first, then domain datasets with documented permissions and ground truth where available. Hold out cases by time or relevant entity grouping to avoid leakage. Report negative results, setup costs and uncertainty. No performance threshold is asserted before workloads and hardware are defined.

## 17. Testable hypotheses and failure conditions

- H1: Multi-granularity reduction preserves task-relevant residuals better than a global summary at comparable evidence-access budgets. Failure: no improvement or unacceptable maintenance cost.
- H2: A registered MORR operator vocabulary supports at least two domains without changing core contracts. Failure: domain-specific logic repeatedly forces incompatible core interfaces.
- H3: For declared mergeable CCCs, partitioned computation reproduces centralized results within the contract. Failure: partition-dependent results outside the allowed tolerance.
- H4: Data-local execution reduces transfer for selected workloads without unacceptable latency or resource costs. Failure: transfer savings do not materialize or are offset by other costs.
- H5: Explicit residual objects improve traceability and downstream direction qualification compared with scalar-only errors. Failure: no measurable benefit in controlled tasks.

These hypotheses are independent. Failure of a distributed execution hypothesis need not invalidate the RDI residual model. Failure of cross-domain reuse may indicate that the primitive boundary needs revision.

## 18. From RDI to SIDC

The strategic question is whether concrete RDI and Market Informetrics applications can reveal a common set of structural computing operators. RDI emphasizes observation, residual and direction; MI-SESI emphasizes temporal events, triggering and market subject interference. Shared needs may include mapping, localization, differential organization, CCC, qualification, provenance and incremental updates.

A future SIDC framework should emerge from demonstrated reuse, not from prematurely imposing a universal abstraction. The initial MORR vocabulary may be revised, split or extended as applications expose residuals in the infrastructure itself. [RDI-014](RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) develops this research trajectory.

## 19. Conclusion

MapReduce motivates the search for simple, reusable computational primitives, but structural intelligence requires additional explicit semantics: differential organization, qualified commonality, retained differences and residual discovery. MORR is a candidate starting point. Its value depends on correctness, evidence traceability, practical reuse and measured execution behavior. The immediate task is to implement and test a small RDI core, then allow its infrastructure to grow from demonstrated needs.

## References and repository connections

- Dean, J., and Ghemawat, S. (2004). *MapReduce: Simplified Data Processing on Large Clusters*. OSDI 2004. https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/
- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [EXT-003 — Map-Organize-Reduce-Residual Computing](../extensions/EXT-003-Map-Organize-Reduce-Residual-Computing.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)

Repository-relative references to planned assets are intentional for the v0.1.0 assembly process. The example is synthetic; no implementation or benchmark results are claimed.
