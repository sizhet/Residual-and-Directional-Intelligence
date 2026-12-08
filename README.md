# Residual and Directional Intelligence (RDI)

**From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing**

**Version:** v0.1.0 — specification-first research release

![RDI overview](figures/Fig-001-RDI-Overview.png)

## 1. Three fundamental questions

Given a body of historical experience and a new, possibly incomplete observation, can an intelligence system answer:

1. **What have I missed?** — discover missing evidence, deviations, contradictions and limitations of the current representation.
2. **What should I do next?** — propose qualified, cost-aware observations or actions.
3. **What should the intelligence system itself learn?** — identify deficiencies in its experience structures, perspectives, methods and capabilities.

RDI is a research program within Structural Intelligence (SI). It investigates a compact, reusable computational skeleton for these questions rather than a universal domain-specific decision model. AI Geometrics, originally a motivating mineral-exploration application, is one instance of the broader framework.

## 2. Start here

- [START-HERE](START-HERE.md): guided reading and first experiments.
- [CONTENTS](CONTENTS.md): repository navigation.
- [GLOSSARY](GLOSSARY.md): terminology and semantic boundaries.
- [RDI-001: Overview](papers/RDI-001-Residual-and-Directional-Intelligence-Overview.md): central research proposal.
- [SPEC-010: MVP architecture and acceptance](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md): engineering scope.
- [EX-001: Minimal laboratory](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md): small numerical starting point.
- [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md): implementation and evidence gates.

## 3. The computational skeleton

```mermaid
flowchart TD
 H[Historical evidence] --> P[Perspective and metric encoding]
 P --> T[Differential organization]
 T --> C[Multi-granularity CCC]
 O[New partial observation] --> L[Two-phase localization]
 C --> L
 L --> Q[Two-Ways CCC and qualification]
 Q --> R[Structural residuals]
 R --> D[Candidate directions]
 D --> G[Qualification and authorization]
 G --> A[Bounded observation or action]
 A --> F[Evidence and feedback]
 F --> L
 F --> E[Candidate structural or method evolution]
 E --> V[Independent validation and CDE]
 V -->|Qualified revision| T
```

Historical evidence is represented under explicit perspectives and metric definitions. Differential trees organize distinctions at multiple granularities. CCC objects summarize common structural properties within declared scopes while retaining evidence references and drill-down paths. CCC is not restricted to a centroid or interval.

Two-phase localization first identifies candidate scopes, then performs evidence-local comparison. Partial observations may leave several candidates unresolved. Pruning requires valid bounds; exhaustive comparison is an acceptable correctness-first fallback.

Two-Ways CCC supports forward expectations and inverse retrieval of candidate conditions. Neither direction establishes causality or guarantees a unique solution. Qualification is separate from similarity.

## 4. A minimal numerical example

Consider six synthetic historical observations in a three-dimensional space:

| Experience | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

An illustrative split at A = 5 produces local scopes L and R. Their C intervals are [8,9] and [2,3], respectively. The global interval is [2,9].

For a new observation (2,3,UNKNOWN), equal-weight masked RMS distance to the L centroid is 1/3, with comparable-feature coverage 2/3. This is candidate compatibility, not a verified domain conclusion. A candidate direction is to obtain C through an authorized evidence source.

| Feedback | Coverage | Signed residual relative to L |
|---|---:|---:|
| C = 8 | 1 | 0 |
| C = 1 | 1 | -7 |
| Acquisition fails | 2/3 | Undefined |

The second result can be a successful observation even though it reveals a larger deviation. It challenges the current candidate experience; it does not automatically justify branching or a causal diagnosis.

A separate probe C = 5 is accepted by the global interval but challenged by both local intervals. This illustrates task-dependent reduction loss, not universal superiority of hierarchical methods.

See [EX-001](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md), [EX-002](examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md), and [EX-003](examples/EX-003-Residual-to-Direction-Transformation-Lab.md).

## 5. Residual and directional intelligence

The initial residual taxonomy contains six non-exclusive categories: MISSING, DEVIATION, CONTRADICTION, SEQUENCE, COVERAGE and NOVELTY. These are candidate structural descriptions, not automatic diagnoses. A residual may originate in observation, historical experience, representation, or their interaction; attribution can remain unresolved.

Observation states distinguish OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN and NOT_APPLICABLE. Unknown is not zero, and missing evidence is not evidence of absence.

Four direction families organize candidate responses:

| Family | Purpose |
|---|---|
| OBSERVE | Acquire or verify evidence |
| ACT | Propose a domain solution action |
| RE_LOCALIZE | Reconsider candidate experience or perspective |
| EVOLVE | Propose a structural or method revision |

Direction selection is bounded by evidence, cost, policy and uncertainty. Qualification does not grant execution authority. Abstention and stopping are legitimate outcomes. External actions require independent authorization; structural changes require validation and controlled activation.

## 6. Two complementary engineering tracks

**Track A — RDI Application Intelligence.** Build the observation–localization–residual–direction–feedback loop, then investigate multi-perspective intelligence and qualified experience growth.

**Track B — SI-SQL Computing Infrastructure.** Establish shared typed computing contracts, executable method vocabulary, evidence lineage and measurable data-local execution.

The tracks inform one another. Application residuals motivate infrastructure capabilities; demonstrated infrastructure capabilities support additional applications. The aim is a small working loop before large-scale abstraction.

## 7. SI-SQL and structural computing primitives

SI-SQL is a proposed interface between applications, structural computation and data storage. It is not a requirement that every SI algorithm be implemented in SQL.

| Role | Candidate core operators |
|---|---|
| Representation | SI_METRIC_ENCODE, SI_DISTANCE |
| Organization | SI_BUILD_DIFF_TREE, SI_UPDATE_TREE |
| Experience | SI_CCC, SI_INVERSE_CCC |
| Discovery | SI_LOCALIZE, SI_RESIDUAL |
| Qualification | SI_QUALIFY |
| Direction | SI_NEXT_OBSERVATION, SI_NEXT_ACTION |
| Cross-perspective and explanation | SI_COMPARE_PERSPECTIVES, SI_EXPLAIN |

The thirteen operators are logical contracts, not a claim of an implemented runtime. SQL access, the SI execution engine and physical storage are distinct layers. A SQL interface alone does not guarantee physical data locality, scalability or incremental computation. Update operators propose revisions rather than silently activating them.

Inspired by MapReduce, RDI explores **Map–Organize–Reduce–Residual (MORR)** as a candidate decomposition of structural computation. Map preserves declared semantics; Organize retains relevant distinctions; Reduce produces scoped summaries; Residual exposes discrepancies and limitations. Direction and growth may follow through separate qualification and feedback processes. These roles may interleave or recurse.

Mergeable statistics do not imply mergeable trees, CCC semantics or evolutionary histories. Distributed computation requires explicit partition, completeness, provenance and merge contracts.

See [RDI-010](papers/RDI-010-MapReduce-and-Structural-Computing-Primitives.md), [RDI-011](papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md) and [SPEC-008](specs/SPEC-008-SI-SQL-API-Core-Specification.md).

## 8. LLM and SI hybrid intelligence

An LLM may propose perspectives, queries, candidate explanations and typed Calling Paths. A controller checks operator identity, argument types, budgets, access and execution policy. SI operators produce inspectable computational results and evidence records.

A generated explanation is not an execution trace. A proposed Calling Path is not a qualified method. Method learning requires actual outcomes, counterexamples, context and independent evaluation.

SI-SQL may become an executable Method Vocabulary for Language Scaling: growth in qualified compositional capability rather than vocabulary size alone. This remains a research hypothesis.

## 9. Cross-domain applications

![Candidate cross-domain applications](figures/Fig-013-Cross-Domain-RDI-Applications.png)

| Domain | Candidate application |
|---|---|
| AI Geometrics | Identify missing geological observations and propose evidence acquisition |
| Legal evidence | Locate evidentiary gaps and conflicting case analogues, without automated verdicts |
| Engineering | Distinguish candidate failure patterns and prioritize diagnostic observations |
| SQL discovery | Identify missing projections, evidence sources and next-query candidates |
| Market Informetrics | Explore event, trajectory, trigger and intervention residuals through cross-project relay |

The initial recommended domain pair is AI Geometrics and engineering failure analysis. This is a planning choice, not a fixed requirement. Domain adapters preserve units, semantics, policies and qualification criteria. Shared computation does not erase domain differences.

## 10. Growing experience and method intelligence

Residuals can address deficiencies in the world model, experience structures, perspectives, methods or capability descriptions. Candidate responses include new evidence acquisition, refinement, branching, merging, retirement or method transfer.

Constrained Delta Evolution (CDE) separates proposal, independent validation, authorization, activation and rollback. Historical evidence and revision lineage remain inspectable. Rollback of a computational revision does not imply reversal of external actions.

Active imitation investigates whether external methods can be retrieved by residual, aligned by structural roles, adapted and independently qualified. Negative transfer and failed experiments are retained. New capability and old capability retention are evaluated separately.

Functional biomimicry motivates the observation and learning loop; RDI does not claim to reproduce biological neural mechanisms or establish consciousness.

## 11. MVP roadmap

| Stage | Application track | Infrastructure track |
|---|---|---|
| MVP-0 | Minimal reference loop | Typed reference library and trace |
| MVP-1 | Integrated workflow | Thirteen core contracts and locality experiment |
| MVP-2 | Two domain workflows | Shared core and measured reuse |
| MVP-3 | Active observation and multiple perspectives | Bridges and method composition |
| MVP-4 | Qualified structural and method growth | Versioned CDE and transfer experiments |

MVP-0 through MVP-2 constitute the basic graduation-project scope. MVP-3 and MVP-4 are advanced research. Acceptance is governed by SPEC-010; the roadmap does not replace its criteria. No database engine, programming language, dataset or development schedule is mandated here.

## 12. From RDI and MI-SESI to SIDC

RDI and Market Informetrics (MI-SESI) are complementary research directions, not a required sequential derivation. The latter emphasizes temporal events, trajectories, triggers and subject intervention; RDI emphasizes partial observations, structural residuals and directional guidance.

Both may expose reusable structural computing contracts. Through independent implementation, cross-domain comparison and qualified reuse, selected capabilities may eventually support **Structural Intelligence Data Computing (SIDC)**.

SIDC is a prospective bottom-up infrastructure direction, not an established platform or a separate release requirement. Admission requires semantic compatibility, correctness, independent reuse, structural sufficiency, execution integrity, effectiveness evidence and controlled evolution. Domain-specific capabilities need not be generalized.

## 13. Research assets and evidence

| Directory | Contents |
|---|---|
| papers/ | 14 research papers |
| specs/ | 10 interface and architecture specifications |
| examples/ | 10 reference laboratories |
| extensions/ | 8 research extensions |
| research/ | 8 research governance and validation documents |
| figures/ | 14 conceptual illustrations |
| implementation/ | Implementation entry point |
| relay/ | Collective Learning entry point |

The research governance documents distinguish proposed claims, analytical support, reference demonstrations, integrated engineering validation, domain effectiveness and cross-domain or longitudinal evidence. Consult:

- [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable hypotheses](research/TESTABLE-HYPOTHESES.md)
- [Baselines and related work](research/BASELINES-AND-RELATED-WORK.md)
- [Benchmarks and evaluation metrics](research/BENCHMARKS-AND-EVALUATION-METRICS.md)
- [Open questions](research/OPEN-QUESTIONS.md)
- [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md)

The numerical examples are synthetic. The repository is specification-first; this README does not certify execution of all laboratories, completion of an integrated MVP, empirical superiority or originality. Figures are conceptual aids; normative specifications govern operator semantics and acceptance.

## 14. Related SI research and Relay

RDI builds on research directions including [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [Mountain-Echo Search](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence), [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer), [Growing Rule and Method Intelligence](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), and [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications).

Contributions are welcome in the form of reproducible experiments, counterexamples, alternative algorithms, domain adapters, interface implementations and independent comparisons. Preserve the research high-water mark, assumptions, evidence and unresolved residuals. A result that challenges an existing claim is a valuable contribution.

See [RELAY-INVITATION](RELAY-INVITATION.md), [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md), [implementation](implementation/README.md) and [relay](relay/README.md).

## 15. Citation, release and license

Use [CITATION.cff](CITATION.cff) for citation metadata and [LICENSE](LICENSE) for licensing terms. Cite the archived version and its DOI once assigned. No DOI is asserted in this draft. See [CHANGELOG](CHANGELOG.md) and [release notes](GitHub-Release-Notes-v0.1.0.md) for release history and scope.

DOI: 10.5281/zenodo.24963789

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Discover what is missing. Qualify what should happen next. Learn what the intelligence system itself needs to become.**
