# Future Directions

## Residual and Directional Intelligence (RDI)

**From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing**  
Research roadmap for the planned v0.1.0 specification-first release.

## 1. Research orientation

RDI investigates a compact computational skeleton for three questions: What have I missed? What should I do next? What should the intelligence system itself learn?

Its long-term ambition is not merely to detect anomalies or recommend actions, but to investigate how historical experience, structural representations, qualified directions, and execution feedback can support growing intelligence. The present repository specifies candidate mechanisms; it does not establish their empirical superiority or demonstrate a completed production system.

The strategy is **small skeleton, broad application, open growth**. A bounded application loop should precede general infrastructure extraction. Research residuals should guide expansion rather than an attempt to anticipate every future capability.

Read [START-HERE](START-HERE.md) for entry paths, [OPEN-QUESTIONS](research/OPEN-QUESTIONS.md) for individual unresolved questions, and [MVP-VALIDATION-ROADMAP](research/MVP-VALIDATION-ROADMAP.md) for implementation gates. This document connects those questions into longer-term research programs; it does not replace their identifiers or acceptance criteria.

## 2. Two complementary development tracks

**Track A — Application intelligence.** Organize historical observations into metric representations, differential trees and multi-granularity CCCs; localize partial observations; discover residuals; qualify directions; acquire evidence and evaluate feedback.

**Track B — Computing infrastructure.** Develop shared SI-SQL contracts, executable method identities, evidence-aware execution, and data-local structural computing. Reuse must preserve domain semantics rather than force different applications into identical representations.

| Stage | Application track | Infrastructure track |
|---|---|---|
| MVP-0 | Minimal reproducible RDI loop | Reference computation and trace contracts |
| MVP-1 | Integrated bounded workflow | Thirteen core SI-SQL operators and locality experiment |
| MVP-2 | At least two domain workflows | Demonstrated shared semantics and core reuse |
| MVP-3 | Active observation and multiple perspectives | Bridges, bounded method composition and view proposals |
| MVP-4 | Qualified experience and method growth | Versioned evolution, transfer and capability retention |
| Cross-project relay | RDI and MI-SESI independent applications | Candidate SIDC abstractions after qualification |

MVP-0 through MVP-2 constitute the basic engineering acceptance scope. MVP-3 and MVP-4 are advanced research, not prerequisites for that scope. No database engine, implementation language, schedule or real-world dataset is mandated here. See [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md).

## 3. FD-01 — Task-sufficient structural representation

**Starting point.** Differential organization and local CCCs can retain distinctions lost in a global interval summary. This is a conditional observation, not a universal argument for hierarchical organization.

**Research direction.** Investigate task-dependent reduction sufficiency: which member relations, rare groups, dependencies and provenance must survive aggregation for a particular downstream task? Explore adaptive granularity, incremental organization and selective drill-down. A CCC is not restricted to a centroid or interval.

A useful counterexample is the pair of populations {2,2,9,9} and {2,5,6,9}. They share count, sum, mean and extrema, but differ in nearest-member distance to 5. Any summary containing only those statistics cannot distinguish them for that task.

**Next experiment.** Compare global summaries, fixed local summaries, adaptive trees and raw-member retrieval on controlled distributions and independent holdouts. Measure task accuracy, rare-group recall, storage, update cost and drill-down cost. Include cases where simple summaries suffice.

**Boundary.** More detailed organization is not automatically better; complexity must earn its cost. Preserve exact retrieval as a correctness oracle where feasible.

Related: Q02–Q04, H05–H06, BM02; [RDI-003](papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), [EXT-004](extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md).

## 4. FD-02 — Residual attribution and inverse intelligence

A residual may originate in observation, historical experience, representation, their interaction, or an unresolved source. At the method and capability levels, further diagnostic loci become relevant. These loci are not replacements for the six residual types: Missing, Deviation, Contradiction, Sequence, Coverage and Novelty.

Two-Ways CCC offers a candidate mechanism for forward conditional expectations and inverse retrieval of compatible conditions. Inverse results may be ambiguous, empty, or incomplete. They do not establish causality. Future work should investigate combinations of CCC constraints using explicit Boolean semantics, including treatment of unknown evidence and shared dependencies.

**Next experiment.** Inject controlled measurement errors, stale experience, representation defects and genuine novel cases. Compare single-source attribution with multiple retained explanations and independent verification. Measure attribution accuracy, unresolved-case calibration, false novelty and cost of verification.

**Boundary.** Unknown is not false, missing is not zero, and an incompatible candidate is not proof that an observed world state is impossible. No automatic evolution follows from a single deviation.

Related: Q05–Q08, H07, BM03; [RDI-005](papers/RDI-005-Structural-Residual-Discovery-and-Classification.md), [RDI-006](papers/RDI-006-Two-Ways-CCC-and-Experience-Qualification.md).

## 5. FD-03 — Directional intelligence and active observation

A direction is a qualified proposal, not an execution authorization. The four direction families remain Observe, Act, Re-localize and Evolve. Observation actions seek evidence; solution actions seek changes in the world. Their effects, risks and success criteria differ.

Investigate information value, acquisition cost, uncertainty, verification requirements and stopping policies. Compare transparent heuristic scoring with uncertainty-based and value-of-information alternatives. Do not invent probabilities when only ordinal evidence is available. Preserve abstention and budget exhaustion as legitimate outcomes.

**Next experiment.** Under equal acquisition budgets, compare fixed, random, uncertainty-driven and residual-directed policies. Evaluate coverage gain, correct discrimination, downstream task quality, cost and unnecessary actions. Separate discriminating observations from confirmatory observations.

For a partial observation with expected C in [8,9], acquiring C=8 supports compatibility; acquiring C=1 reveals a signed residual of -7; acquisition failure leaves the numeric residual undefined. Both successful acquisitions can be informative even though one increases the observed deviation.

**Boundary.** Independent authorization, safety constraints and domain review precede external actions. Discovery of more true residuals must not be scored as deterioration by default.

Related: Q09–Q11, H08–H10, BM04; [RDI-007](papers/RDI-007-From-Residual-to-Directional-Intelligence.md), [RDI-008](papers/RDI-008-Active-Observation-and-Interactive-Guidance.md).

## 6. FD-04 — Growing perspectives and cross-plane organization

A Perspective defines a semantic and metric view of evidence; an organizational plane is a structure through which objects are grouped, addressed or retrieved. They may interact but are not synonyms. A SQL view can carry part of a Perspective without constituting its full semantic contract.

Research should progress from fixed registered perspectives to selection, composition and bounded generation. Explicit bridges must state identity alignment, units, provenance, dependencies and applicability. Shared evidence must not be counted twice. Cross-plane disagreement can reveal a defective bridge, an inadequate representation or genuinely competing explanations.

**Next experiment.** Construct independent tasks where one perspective is insufficient. Compare single views, feature union, multiple views and residual-driven view proposals under equivalent evidence access. Include conflicting views, join duplication, missing values and temporal leakage tests. Evaluate held-out discrimination and maintenance cost.

**Boundary.** Generated views remain candidates until their semantics, evidence lineage and task performance are independently qualified. Retain prior revisions and rollback paths.

Related: Q12, Q19, H09, H16, BM05; [RDI-009](papers/RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md), [EXT-006](extensions/EXT-006-Growing-Perspectives-and-SQL-View-Generation.md).

## 7. FD-05 — MORR and distributed structural computing

MapReduce provides a mature example of reusable computing primitives. MORR — Map, Organize, Reduce, Residual — is a candidate logical abstraction for structural computing, not a claim that MapReduce is inadequate or that MORR is a new proven execution engine. Its roles may interleave, recur or be fused. Direct and Grow are downstream candidate capabilities.

Investigate mergeable CCC summaries, distributed differential organization and selective evidence retrieval. For disjoint partitions, count and sum admit straightforward additive merges; tree topology, residual attribution and evolution proposals generally require additional conditions. Retry deduplication is necessary because addition is not idempotent. Missing partitions must remain visible as incomplete results.

**Next experiment.** Compare centralized execution, conventional SQL pushdown and partitioned structural computation. Test semantic agreement, skew, duplicate delivery, missing partitions and cross-partition contradictions. Measure actual transferred bytes, latency, CPU, memory and structural sufficiency rather than inferring physical efficiency from row counts.

**Boundary.** Statistical mergeability does not establish structural or evolutionary mergeability. An SQL interface does not guarantee physical data locality.

Related: Q14–Q16, H06, H11, BM06; [RDI-010](papers/RDI-010-MapReduce-and-Structural-Computing-Primitives.md), [EXT-003](extensions/EXT-003-Map-Organize-Reduce-Residual-Computing.md), [EXT-004](extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md).

## 8. FD-06 — SI-SQL and executable method vocabulary

SI-SQL separates the SQL-facing interface, SI execution engine, and storage/evidence layer. The initial vocabulary remains the thirteen operators in [SPEC-008](specs/SPEC-008-SI-SQL-API-Core-Specification.md). This roadmap introduces no additional mandatory operator.

Future research should investigate stable semantic identities, typed arguments, effect contracts, compositional constraints and executable Calling Paths. An LLM can propose a path; a controller checks it against registered contracts, access policy and budget; the engine executes it and returns actual evidence. Generated explanations are not substitutes for execution records.

Language Scaling is a research hypothesis here: an expanding qualified vocabulary and its compositions may improve executable method coverage. Vocabulary size alone is not evidence of increased intelligence.

**Next experiment.** Compare direct SQL generation, conventional typed tools, fixed templates and SI-SQL calling paths using matched models, data access and budgets. Measure executable validity, task success, unsafe proposals rejected, repair cost and transfer to unseen schemas.

**Boundary.** Operator reuse, path reuse and qualified method transfer are distinct achievements. Avoid claiming that explicit methods replace parameter learning or that all structural computation must be expressed in SQL.

Related: Q13, Q18, H04, H12, BM07; [RDI-011](papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md), [RDI-012](papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md), [EXT-005](extensions/EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md).

## 9. FD-07 — Residual-driven experience and method growth

Two coupled loops deserve separate evaluation: the application loop solves a bounded task; the method-learning loop investigates the effectiveness and limitations of the methods used in that task. Both should preserve actual evidence and unsuccessful attempts.

Research candidate branching, widening, rebuilding and retaining existing structures. Extend differential organization to method identities, calling paths, applicability conditions and execution outcomes. A method can itself become an object of localization, qualification and residual discovery.

Constrained Delta Evolution (CDE) should preserve immutable base revisions, independent validation, activation authority and rollback history. A rollback of internal structure cannot be assumed to undo external actions.

**Next experiment.** Introduce independently verified novel groups or changed task conditions. Compare frozen, widened, rebuilt and branched structures. Measure adaptation delta on new tasks and retention delta on old tasks, together with cost and false branching. Test stale-base rejection, duplicate evidence and rollback.

**Boundary.** Do not activate a new structure merely because it fits its training counterexamples. Keep held-out evidence independent. A useful method may be retained without changing the current structure.

Related: Q17–Q18, H14, BM08; [RDI-013](papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [EX-010](examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md).

## 10. FD-08 — Active imitation and federated method intelligence

A local method residual may serve as an address for retrieving external method experience. The candidate process is residual localization, external calling, response grouping, semantic role alignment, controlled adaptation, independent qualification and optional CDE activation.

This connects RDI with the broader SI research on imitation-based method transfer, growing rules, dynamic growing method learning and Mountain-Echo Search. A federated Brain Unit ecology may preserve specialized expertise without requiring all methods or data to be merged into one model.

**Next experiment.** Compare learning from scratch, generic templates, unadapted transfer and qualified transfer. Count all adaptation, retrieval, failed-transfer and validation costs. For federation, compare local-only, broad broadcast, centralized retrieval and residual-addressed retrieval with equal access constraints.

**Boundary.** External methods are candidates, not trusted capabilities. Preserve provenance, permissions, negative transfer and unsuccessful responses. Shared evidence is not independent corroboration. Autonomous federation is not required for the basic MVP.

Related: Q20, Q22, H15, H18, BM09, BM11; [EXT-007](extensions/EXT-007-Active-Imitation-and-Cross-Domain-Method-Transfer.md), [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md).

## 11. FD-09 — Self-modeling and research self-application

An intelligence system may maintain an explicit model of its registered methods, representations, demonstrated capabilities, limitations and evolution history. Such a model should distinguish declared, demonstrated, challenged and unevaluated capabilities. Its contents must remain subject to evidence-based qualification.

A second research opportunity is to apply RDI to the research process itself. Claims, hypotheses, baselines, benchmark outcomes, counterexamples and open questions can become versioned research objects. Their residuals may suggest new experiments or revisions. This is a candidate computational research-governance mechanism, not evidence of consciousness or a solution to general self-improvement.

**Next experiment.** Compare static capability registries with execution-evidence diagnosis on injected method, representation and implementation failures. For research self-application, evaluate whether explicit dependency and evidence records improve reproducibility and reduce missed counterexamples. Use independent reviewers and bounded evaluation budgets.

**Boundary.** A system's own assessment cannot independently validate its claims. Preserve dissent, external evidence and the option not to evolve.

Related: Q21, Q24, H17, BM10; [EXT-002](extensions/EXT-002-Residual-First-and-Self-Modeling-Intelligence.md), [STRUCTURAL-CLAIMS-REGISTRY](research/STRUCTURAL-CLAIMS-REGISTRY.md).

## 12. FD-10 — From RDI and MI-SESI to SIDC

![From RDI and MI-SESI to SIDC](figures/Fig-014-From-RDI-and-MI-SESI-to-SIDC.png)

*Figure 14. Intended architecture: two independent application programs provide qualified reusable capabilities for future Structural Intelligence Data Computing. The figure is subject to the release semantic audit described in [FIGURE-INDEX](FIGURE-INDEX.md).*

RDI and Market Informetrics (MI-SESI) are complementary graduation-scale research programs, not a parent application and its derivative. RDI emphasizes partial observations, residual discovery and directional guidance. MI-SESI emphasizes event sequences, trajectory channels, triggering and subject intervention. Both may benefit from CCC, differential organization, evidence-aware execution and method learning.

The proposed future **SIDC — Structural Intelligence Data Computing** — should emerge from demonstrated common needs and independently qualified implementations. It is not an already implemented platform or a prerequisite for either project.

```mermaid
flowchart TD
    A[RDI application experiments] --> C[Candidate shared computing capabilities]
    B[MI-SESI application experiments] --> C
    C --> D[Independent reuse and qualification]
    D -->|Supported within scope| E[Candidate SIDC components]
    D -->|Residual or negative result| F[Retain domain-specific methods or revise]
    F --> C
```

Admission of a shared component should consider semantic identity, computational correctness, independent reuse, structural sufficiency, execution integrity, effectiveness and evolution integrity. A shared function signature is not sufficient. Domain-specific meaning, constraints and failure modes must remain explicit.

**Next experiment.** Select a small common operation, such as signed interval residual computation, and implement it against separately defined domain adapters. Compare independent implementations with a shared library, then evaluate integration cost, semantic agreement and failure handling. Extend to calling paths only when justified. Two RDI domain demonstrations support bounded reuse; independent cross-project evidence is needed for SIDC extraction.

Related: Q23, H13, BM12; [RDI-014](papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md), [EXT-008](extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md).

## 13. Application expansion and domain boundaries

| Domain | Candidate residual and direction | Essential validation boundary |
|---|---|---|
| AI Geometrics | Missing measurements, conflicting analogues, next survey evidence | Spatial holdouts, measurement support, independent geological outcomes; no automatic drilling recommendation |
| Engineering failure analysis | Incomplete diagnostic evidence, next inspection | Independent equipment/event splits, safety review, no unqualified control action |
| Legal evidence | Missing or contradictory records, next authorized retrieval | Jurisdiction, admissibility, authenticity and professional judgment; no automated liability inference |
| SQL discovery | Missing projection or evidence, next bounded query | Access controls, grain, lineage, temporal cutoff and answer leakage |
| Market Informetrics | Event or trajectory deviation, intervention hypotheses | Temporal holdouts, costs, regime change and confounding; no implied trading profitability |

AI Geometrics and engineering failure analysis are suggested initial domain workflows, subject to data availability. The remaining domains are research opportunities, not deployment commitments. Synthetic examples establish only the behavior of their specified fixtures. Real application effectiveness requires independent domain evidence.

## 14. Research sequencing and evidence gates

The FD identifiers are navigation labels, not new canonical claims or protocols. Existing C01–C30, H01–H18, Q01–Q24, B01–B16, BM01–BM12 and RP01–RP10 remain the governing research registers.

| Frontier | Bounded first step | Advanced continuation |
|---|---|---|
| FD-01/02 | Fixed organization, exhaustive localization, explicit unresolved attribution | Adaptive summaries and inverse constraint combinations |
| FD-03 | Transparent budgeted direction rules and simulated feedback | Cost-aware acquisition and verification policies |
| FD-04 | Fixed perspectives | Qualified view generation and cross-plane learning |
| FD-05/06 | Shared contracts and measured locality experiment | Distributed structural mergeability and growing vocabulary |
| FD-07/08 | Preserve traces and versioned proposals | Qualified branching, imitation and federation |
| FD-09/10 | Explicit evidence records and bounded reuse | Self-modeling and independent SIDC admission |

Every experiment should record the pinned data and method revisions, comparison baseline, resource budget, evaluation metric, failure cases and evidence scope. Predefine thresholds and guardrails before evaluating holdouts. Report uncertainty where appropriate. Negative results should be returned to the research registry and relay portfolio rather than hidden.

Evidence levels E0–E5 retain their meanings from [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md). This roadmap does not promote any claim. Computational correctness, application effectiveness and infrastructure generality must be reported separately. A completed implementation is not proof of a performance advantage; an inconclusive result is not proof of equivalence.

See [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md), [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md), and [BENCHMARKS-AND-EVALUATION-METRICS](research/BENCHMARKS-AND-EVALUATION-METRICS.md) for experimental design.

## 15. Collective learning and the next research relay

The next contribution need not solve the entire RDI architecture. A small reproducible counterexample, a stronger baseline, a verified operator implementation, a better perspective bridge or a failed transfer with clear evidence can all advance the program.

Preserve the research high-water mark, the residual, the reproducible experiment and the return contract. Keep domain-specific branches independent until shared semantics and benefits are demonstrated. Use [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md) to select a candidate research package.

The intended progression is from observation to qualified direction, from direction to evidence, from evidence to method learning, and from independently validated reuse to shared infrastructure. It remains an open research program rather than a prediction of inevitable progress.

**Let residuals guide research, let evidence qualify growth, and let demonstrated reuse determine the boundaries of future infrastructure.**
