# RDI-014 — From RDI to SIDC: Bottom-Up Computing Evolution

**Series:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending

![From RDI and MI-SESI to SIDC](../figures/Fig-014-From-RDI-and-MI-SESI-to-SIDC.png)

## Abstract

Residual and Directional Intelligence (RDI) investigates how historical experience can be organized into reusable structural intelligence for residual discovery, directional guidance, and qualified experience and method evolution. Market Informetrics (MI-SESI) investigates a complementary application family centered on temporal observations, event sequences, triggering patterns, subject intervention, and growing trading-method intelligence. Together, these application programs provide an opportunity to investigate the emergence of Structural Intelligence Data Computing (SIDC): a prospective computing infrastructure for expressing, organizing, executing, qualifying, and evolving structural computations across domains.

This paper proposes a bottom-up research strategy rather than a premature universal architecture. Shared computing primitives, SI-SQL contracts, evidence-local execution, and executable method vocabularies should earn their generality through reproducible application reuse. Domain-specific semantics must remain explicit, and failed transfers must be preserved as structural residuals. The proposed strategy connects application engineering, differential organization, multi-granularity CCC, Two-Ways CCC, constrained structural evolution, and hybrid LLM–SI calling intelligence. It defines staged acceptance gates, comparison baselines, and falsifiable hypotheses without assuming that a common interface guarantees computational scalability or general intelligence.

**Keywords:** Structural Intelligence, RDI, MI-SESI, SIDC, SI-SQL, differential trees, CCC, method learning, data locality, bottom-up computing, cross-domain reuse.

## 1. Research Position

The immediate objective is to construct useful RDI applications, not to announce a finished general-purpose computing platform. SIDC is a prospective research direction whose scope should emerge from the demonstrated needs of RDI, MI-SESI, and subsequent applications.

Three questions guide the program:

1. Which structural computations recur across materially different applications?
2. Which semantics, interfaces, and execution properties can be shared without suppressing domain-specific differences?
3. How can reusable computing methods themselves become qualified objects of learning and evolution?

RDI supplies the initial application-driven framework. MI-SESI supplies a complementary test of temporal, sequential, and intervention-sensitive computation. SIDC is the possible infrastructure-level outcome of their convergence, not an already validated result.

## 2. Two Complementary System Projects

RDI and MI-SESI can be treated as substantial capstone-style system projects. Their purpose is to expose SI algorithms to concrete engineering constraints and establish executable evidence for their capabilities and limitations.

| Dimension | RDI | MI-SESI |
|---|---|---|
| Primary input | Historical and partial observations | Time series, events, event sequences |
| Primary question | What have I missed? What should I do next? | What pattern is emerging, and what response is justified? |
| Organization | Perspective-local differential trees and CCC | Temporal, event, and trajectory structures |
| Qualification | Applicability, evidence coverage, constraints | Temporal validity, intervention, regime and execution constraints |
| Feedback | Observation and action outcomes | Subsequent events and simulated or authorized execution outcomes |
| Learning | Experience and observation-method evolution | Pattern, trigger, and trading-method evolution |

The distinction is one of emphasis, not an exclusive partition. RDI can process temporal observations, while MI-SESI can discover residuals and generate directions. Neither project should be forced into the other's domain model.

AI Geometrics, legal evidence analysis, engineering failure analysis, and SQL discovery are candidate RDI laboratories. Market analysis should initially use historical replay and simulation; profitable trading is not an acceptance assumption for SIDC.

## 3. From Application Similarity to Computing Reuse

Similar terminology does not establish equivalent computation. Two applications may both invoke localization while using incompatible distance functions, temporal constraints, or evidence semantics.

A reusable primitive must identify its invariant contract and its variable domain bindings. For example, localization may accept a typed observation, a perspective version, a structural index, and a search budget, returning candidates with evidence and coverage. The metric and qualification policy remain explicit parameters.

Reuse is stronger when the same implementation and contract serve multiple applications without copying the algorithm into separate domain-specific branches. Shared names, wrappers around unrelated algorithms, and common storage alone constitute weaker evidence.

A useful progression is: repeated need → candidate abstraction → executable contract → independent application integration → comparative evaluation → qualified reuse. Failed integration returns a residual to the abstraction process.

## 4. Candidate Shared Computing Primitives

The initial vocabulary is inherited from RDI-011 rather than expanded into a speculative platform API.

| Candidate operator | Shared responsibility | Domain-specific binding |
|---|---|---|
| SI_METRIC_ENCODE | Construct a typed representation | Features, units, missingness, time |
| SI_DISTANCE | Compare compatible representations | Metric or dissimilarity policy |
| SI_BUILD_DIFF_TREE | Organize structural differences | Partition and grouping policy |
| SI_UPDATE_TREE | Propose or apply a governed update | Update constraints and version |
| SI_CCC | Compute a commonality structure | CCC representation and support |
| SI_INVERSE_CCC | Search compatible conditions | Inverse constraints and search domain |
| SI_LOCALIZE | Retrieve candidate structures | Index, budget, coverage policy |
| SI_RESIDUAL | Discover structured differences | Residual taxonomy and evidence |
| SI_QUALIFY | Assess applicability | Task-specific qualification rules |
| SI_NEXT_OBSERVATION | Propose evidence acquisition | Feasible observation capabilities |
| SI_NEXT_ACTION | Propose solution directions | Action constraints and authorization |
| SI_COMPARE_PERSPECTIVES | Compare aligned representations | Explicit alignment contract |
| SI_EXPLAIN | Return evidence-linked explanation | Presentation and audience |

These are logical candidate operators, not standardized SQL functions or implemented endpoints. Their signatures and result semantics should be refined in [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md). A primitive may be realized through SQL, an extension, a worker, or an external engine without changing its logical responsibility.

## 5. MORR as a Candidate Computing Pattern

The Map–Organize–Reduce–Residual (MORR) pattern introduced in [RDI-010](RDI-010-MapReduce-and-Structural-Computing-Primitives.md) provides a compact starting abstraction.

- **Map:** construct perspective-specific representations from evidence.
- **Organize:** establish differential structures and candidate groups.
- **Reduce:** compute multi-granularity CCC and supporting summaries.
- **Residual:** discover differences relative to applicable structures, preserving evidence and uncertainty.

Localization and qualification support these operations. Direct and Grow are optional extensions for guidance and governed evolution. The logical pattern permits iteration, branching, and selective execution; it is not a mandatory linear pipeline.

MapReduce offers an instructive precedent for small reusable primitives and data-local execution. MORR is not equivalent to MapReduce, and its performance cannot be inferred from that analogy. Differential organization may require nonlocal comparisons, and CCC representations may not admit exact associative merging.

The central design principle is to reduce without losing structurally valuable differences. Retaining evidence references and unresolved residuals is essential when summaries cannot reconstruct the relevant distinctions.

## 6. SI-SQL as an Infrastructure Bridge

SI-SQL should initially connect application needs to executable structural methods through three distinct layers:

1. A logical interface containing typed operators, contracts, and calling paths.
2. An SI execution engine implementing structural algorithms and qualification.
3. A computing substrate providing storage, indexes, transactions, and workers.

SQL is valuable because relational evidence, joins, filters, views, and transactions are mature engineering mechanisms. SQL views may express perspectives, but a view alone does not define a metric, qualification policy, or evidence interpretation.

The interface should expose versioned inputs, evidence snapshots, method identifiers, result status, uncertainty or coverage, provenance, and execution cost. The same logical contract may support multiple physical execution strategies. No particular database or programming language is selected in this release.

An SI-SQL interface is not evidence of in-situ execution. Data locality must be measured using actual query plans, bytes transferred, materialization costs, and worker placement. A remote worker that exports an entire evidence table should not be described as data-local merely because its invocation resembles SQL.

## 7. Cross-Domain Example: One Contract, Different Semantics

Consider a synthetic RDI mineral-exploration laboratory with historical observations (A, B, C):

| Record | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

A reference partition at A = 5 produces two groups. A simple range-based CCC for the first group has A in [2,3], B in [3,4], and C in [8,9]. For the partial observation (2,3,Unknown), localization on known dimensions favors the first group. Coverage is two of three equally weighted dimensions. C remains unknown; it is not zero and is not an observed absence. Measuring C is a candidate observation direction, subject to relevance, cost, and authorization.

Now consider a synthetic MI-SESI replay laboratory. A and B are normalized features available at a decision timestamp, while C is a subsequent outcome feature. The same numeric records can exercise the same structural grouping and masked-comparison implementation. However, C cannot be used for decision-time localization if it is available only in the future. It is an outcome to be evaluated after the prediction horizon, not an immediately obtainable measurement.

The shared computation is masked comparison and candidate retrieval. The domain-specific distinction is observation availability and temporal qualification. A shared operator that recommends reading the future outcome at decision time fails its contract, even if its numerical output is correct.

This example demonstrates a testable interface design, not mineral discovery, market prediction, or investment performance.

## 8. Evidence and Qualification as Shared Infrastructure

A cross-domain system needs a common way to represent evidence provenance without claiming that all evidence has the same meaning.

A minimal result envelope should contain a result identifier, operator and version, input references, evidence snapshot, perspective version, candidate results, coverage, qualification status, unresolved residuals, and execution metadata. The precise schema belongs to the specifications.

Qualification should be separated from similarity. A close historical pattern may be inadmissible because of temporal leakage, a changed physical regime, incompatible measurement methods, or a legal constraint. Two-Ways CCC can support forward conditional expectations and inverse candidate-condition discovery, but inverse results may be multiple, infeasible, or underdetermined.

Cross-domain qualification therefore shares a protocol rather than a universal decision rule. An unknown status must remain distinguishable from rejection, and a proposed direction must remain distinguishable from an authorized action.

## 9. Data Locality and Distributed Structural Computation

SIDC may eventually support large historical evidence collections through partitioned execution, incremental indexes, and reusable structural summaries. These capabilities must be earned through measurement.

For an illustrative range-and-count CCC, disjoint partitions can be merged by summing counts and taking componentwise minima and maxima. Means require sums and counts, not an unweighted average of partition means. Missingness requires per-dimension support counts. These operations can be associative under compatible representations and disjoint evidence accounting.

A general CCC may additionally encode dependencies, exceptions, topology, or constraints. Such structures may require retained evidence, boundary exchange, or recomputation. Merging local summaries may erase precisely the differences needed for residual discovery.

Distributed evaluation should compare centralized results with partitioned results, report approximation error where applicable, and measure communication and reconstruction costs. Exactness, determinism, and mergeability must be stated per representation, not attributed to CCC as a whole.

## 10. Executable Method Vocabulary and Language Scaling

SI-SQL can serve as a vocabulary of executable methods for an LLM caller. The caller interprets tasks, proposes perspectives and methods, and assembles calling paths. The SI engine executes registered computations and returns evidence-linked results. Qualification and authorization remain explicit controls.

A calling path is not merely a textual reasoning trace. It includes typed inputs, dependencies, operator versions, execution conditions, outputs, and verification evidence. A reusable path may transfer between applications after its domain bindings are checked.

Language Scaling is a research direction in which richer language-mediated method expression and composition may expand the accessible capability of the system. It is not a demonstrated scaling law or a substitute for empirical evaluation. More operators or longer prompts may increase ambiguity and failure rates unless contracts and method selection improve.

The method vocabulary should grow in response to demonstrated calling residuals, not simply because a new function name can be proposed.

## 11. Bottom-Up Evolution of the Computing Infrastructure

Infrastructure evolution should itself follow a residual-driven learning process.

```text
Application requirement
  -> existing operator and method search
  -> execution and evidence collection
  -> residual identification
  -> candidate interface or algorithm revision
  -> cross-domain regression and qualification
  -> versioned promotion, rejection, or deferred investigation
  -> reusable computing asset
```

The residual may concern missing functionality, excessive cost, incompatible semantics, unreliable method selection, or insufficient provenance. Each requires a different response. A performance residual may justify a new physical execution strategy without changing the logical API. A semantic incompatibility may justify a domain adapter or separate operator rather than an artificial universal abstraction.

Constrained Delta Evolution (CDE) provides a candidate governance mechanism: proposed changes are versioned, tested against explicit constraints, and made reversible where feasible. Irreversible external effects require separate authorization and compensation policies; software rollback cannot undo every real-world action.

## 12. Reuse Qualification and Promotion Gates

A proposed shared primitive should pass the following gates before being promoted as an SIDC infrastructure candidate.

| Gate | Required evidence |
|---|---|
| G1 — Functional | Reproducible unit and contract tests |
| G2 — Semantic | Explicit input assumptions and domain adapters |
| G3 — Cross-domain | At least two materially different application integrations |
| G4 — Regression | Preserved correctness, provenance, and failure semantics |
| G5 — Operational | Measured resource use and execution limitations |
| G6 — Evolution | Versioned change process and reproducible migration tests |

Passing these gates qualifies a primitive within the tested scope. It does not establish universal applicability. A registry should record supported domains, unsupported cases, dependencies, and open residuals.

A failed transfer is useful evidence. It should not be hidden by changing the benchmark or silently introducing a domain-specific exception into the shared implementation.

## 13. Staged MVP Roadmap

| Stage | Deliverable | Acceptance emphasis |
|---|---|---|
| MVP-0 | Minimal RDI laboratories | Hand-checkable localization, residuals, directions |
| MVP-1 | SI-SQL core and data-local experiment | Executable contracts, provenance, measured execution |
| MVP-2 | At least two domain integrations | Shared implementation and domain-aware qualification |
| MVP-3 | Multi-perspective active observation | Cross-plane alignment and authorized guidance |
| MVP-4 | Incremental experience and method growth | Validated branching, regression, rollback |

MVP-0 through MVP-2 constitute the proposed initial acceptance scope. MVP-3 and MVP-4 are advanced research stages. RDI and MI-SESI convergence is a strategic target; two RDI laboratories may establish initial cross-domain reuse before MI-SESI integration is ready.

The initial program should prioritize a small executable vertical slice over a complete implementation of every candidate operator. The [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) should identify dependencies, datasets, and acceptance thresholds before experiments begin.

## 14. Evaluation and Comparative Baselines

Evaluation should separate functional correctness, guidance quality, reuse, computational efficiency, and learning quality.

Relevant baselines include ordinary SQL filtering and aggregation, exhaustive masked nearest-neighbor search, conventional hierarchical clustering or indexing, domain-specific rule pipelines, and LLM-only or LLM-plus-standard-tool calling. Comparisons should use equivalent evidence availability, task constraints, and budgets.

Candidate measurements include residual precision and recall on labeled synthetic cases, candidate retrieval recall, evidence coverage, direction feasibility, false qualification rate, bytes transferred, latency, peak memory, update cost, and regression failures. Cross-domain reuse can be measured through shared implementation coverage, adapter effort, and duplicated algorithm code, with definitions fixed before measurement.

For MI-SESI, chronological splits, decision-time availability, transaction-cost assumptions, and regime-sensitive evaluation are necessary. For RDI, withheld observations and known counterexamples can support controlled tests. Neither synthetic success nor historical replay establishes real-world causal efficacy.

## 15. Testable Hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H14-1 | Typed structural operators can serve at least two distinct domains with unchanged core implementation. | Integration requires incompatible core semantics or duplicated algorithms. |
| H14-2 | Differential organization can reduce localization work while preserving required candidate recall. | At matched recall, cost does not improve over the selected baseline. |
| H14-3 | Evidence-local execution can reduce data movement for selected workloads. | Measured transfer or total resource cost fails to improve under matched correctness. |
| H14-4 | Explicit qualification reduces invalid cross-domain guidance relative to similarity-only selection. | Invalid guidance does not decrease, or the trade-off exceeds preregistered tolerances. |
| H14-5 | Residual-driven method revision improves held-out calling tasks without unacceptable regression. | Held-out performance fails to improve or regression violates acceptance limits. |

These are proposed hypotheses, not findings. Workload sizes, metrics, thresholds, and statistical procedures must be established in the experiment protocols.

## 16. Failure Modes and Architectural Boundaries

Premature abstraction can create a large interface that is expensive to implement and difficult to validate. Semantic collapse can make different domain concepts appear equivalent. Uncontrolled growth can accumulate incompatible perspectives, methods, and operators. Distributed summaries can hide rare but important evidence. LLM callers can select invalid methods or misinterpret result status.

Mitigations include small vertical slices, explicit domain adapters, versioned contracts, evidence retention, independent qualification, bounded search, regression tests, and transparent unresolved-residual registries.

SIDC is not proposed as a replacement for relational databases, established numerical computing, or domain science. Its potential contribution is a reusable structural computing layer that can cooperate with these systems. Its value must be established relative to simpler alternatives.

## 17. Research Organization and Relay

RDI should remain a coherent application-driven repository. MI-SESI should retain its own domain-specific research and implementation boundaries. Shared specifications can be referenced and synchronized through explicit versions and compatibility tests.

A separate SIDC repository should be considered only after recurring primitives, executable contracts, and cross-domain reuse evidence justify a distinct research asset. Until then, infrastructure hypotheses can be maintained in RDI and linked research programs. This avoids duplicating speculative architecture across repositories.

Relay contributions are particularly welcome in database execution, distributed CCC algebra, structural indexing, provenance, temporal validation, and cross-domain method transfer. A useful Relay Piece should identify the residual addressed, the proposed change, the evidence required, and the affected contracts. Negative results and counterexamples are valuable contributions.

## 18. Conclusion

RDI and MI-SESI offer complementary opportunities to move Structural Intelligence from algorithmic proposals toward executable, measurable system engineering. Their convergence may reveal a reusable vocabulary of structural computing primitives, evidence-local execution methods, and qualified learning mechanisms.

The strategic principle is not to assume generality, but to earn it through application reuse. SIDC should emerge from validated commonality while preserving the differences that make each application meaningful. In this sense, the evolution of the computing infrastructure is itself an instance of residual and directional intelligence.

> Build useful applications first. Discover reusable structural computations through evidence. Qualify their transfer. Let the infrastructure grow from demonstrated reuse.

## Related Repository Documents

- [RDI-001 — Overview](RDI-001-Residual-and-Directional-Intelligence-Overview.md)
- [RDI-010 — MapReduce and Structural Computing Primitives](RDI-010-MapReduce-and-Structural-Computing-Primitives.md)
- [RDI-011 — SI-SQL and In-Situ Structural Computing](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [RDI-012 — LLM and SI Hybrid Calling Intelligence](RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md)
- [RDI-013 — Residual-Driven Experience and Method Evolution](RDI-013-Residual-Driven-Experience-and-Method-Evolution.md)
- [EXT-008 — RDI, MI-SESI and the Emergence of SIDC](../extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md)
- [EX-009 — SI-SQL Calling Path and Cross-Domain Reuse Lab](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)

## Background References

- Dean, J., and Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. OSDI.
- Aamodt, A., and Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. AI Communications, 7(1), 39–59.
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence).

The references provide conceptual background; they do not constitute empirical validation of the proposed SIDC architecture. Relative links refer to the planned v0.1.0 repository structure and may remain unresolved during assembly.
