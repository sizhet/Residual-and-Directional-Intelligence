# EXT-001 — Functional Biomimicry of Animal Intelligence

**Residual and Directional Intelligence (RDI)**  
Version: v0.1.0 | Status: Research extension / proposed hypotheses

## Abstract

Animals often act under incomplete sensory information, drawing on prior experience while acquiring additional evidence and adapting behavior. RDI investigates whether selected functions of this adaptive organization can be realized through explicit digital structural computation. The proposed correspondence connects historical experience, differential organization, multi-granularity CCC, partial-observation localization, residual discovery, directional guidance, and qualified structural and method evolution. It is a functional engineering analogy, not a theory of neural implementation, animal consciousness, or biological equivalence. This extension proposes falsifiable experiments and boundaries for transferring the analogy into SI-SQL and growing method intelligence.

## 1. Motivation: from recognition to adaptive inquiry

Recognition alone does not resolve the problem of intelligent behavior under uncertainty. An agent may recognize a familiar situation without knowing whether its current observations are sufficient, which interpretation is applicable, or what it should observe next. A useful adaptive system must therefore address three questions:

1. What have I missed?
2. What should I do next?
3. What should my intelligence system itself learn from this episode?

The first two questions define the application-facing RDI loop; the third defines its growing-intelligence loop. Animals provide inspiration for studying these functions because perception and action are often coupled in behavior. This observation does not imply that all animals perform explicit inference, maintain symbolic experience records, or implement the algorithms proposed here.

## 2. Functional rather than mechanistic biomimicry

Three levels must remain distinct:

| Level | Research object | RDI position |
|---|---|---|
| Behavioral function | What an organism accomplishes in a context | Source of engineering questions |
| Biological mechanism | Neural circuits, physiology, development and evolution | Requires independent biological evidence |
| Digital realization | Explicit structures, operators and execution contracts | Primary RDI research object |

Different mechanisms may realize similar functions. Conversely, superficially similar behavior may arise from different functions. A successful digital experiment cannot establish the biological mechanism behind an animal behavior. Functional correspondence is a design hypothesis, not evidence of evolutionary or neurological equivalence.

## 3. Functional correspondence map

| Illustrative biological function | Candidate RDI realization | Boundary |
|---|---|---|
| Experience-dependent discrimination | Differential Trees and local CCC | No claim that brains store literal trees |
| Recognition with incomplete cues | Two-phase localization and masked comparison | Similarity is not truth |
| Sensitivity to unexpected outcomes | Structural Residual discovery | Residual is not necessarily a neural prediction error |
| Orienting toward informative cues | Active Observation and Directional Guidance | No assumption of explicit utility maximization |
| Revisiting a situation from another viewpoint | Perspective switching and cross-plane bridges | Perspectives are engineered representations |
| Learning from repeated outcomes | Qualified experience evolution | Repetition alone is insufficient evidence |
| Learning an effective behavioral sequence | Calling Path and Method Learning | Not a claim about animal symbolic planning |

The map is deliberately many-to-many. One biological function may inspire several operators, and one digital operator may serve several functions.

## 4. Experience as a differentiated structure

A flat collection of episodes can support retrieval, but it does not explicitly represent which differences matter at different granularities. RDI proposes organizing historical Metric Points through differential structures and local CCC. CCC may express ranges, relations, conditions, membership and evidence dependencies; it is not restricted to a centroid.

A global commonality can support coarse recognition, while local commonalities preserve distinctions relevant to action. The engineering hypothesis is that retaining these distinctions can improve the selection of informative observations compared with a global summary alone. This benefit must be measured against memory, computation and maintenance costs.

Experience organization must preserve provenance and distinguish missing, unknown, observed absence, observed values and non-applicability. A historical regularity is conditional on its observation scope and Perspective revision.

## 5. Partial perception and Two-Ways CCC

Forward CCC maps a qualified candidate experience and its conditions to expected observation or behavior ranges. Inverse CCC starts from observed evidence and retrieves candidate conditions or experience structures that could be compatible with it.

Neither direction establishes causation. Inverse comparison may return multiple candidates, no candidate, or insufficient evidence. The system should preserve unresolved alternatives rather than force a unique interpretation.

Two-phase localization first retrieves plausible scopes and then compares evidence at the appropriate structural granularity. Pruning requires valid bounds; a partial comparison cannot safely exclude every unobserved possibility. Masked distance must be accompanied by coverage and the pinned metric definition.

## 6. Residuals as resources for inquiry

RDI distinguishes six provisional residual classes: Missing, Deviation, Contradiction, Sequence, Coverage and Novelty. These are nonexclusive. A residual is a structured discrepancy relative to an explicit reference, not an intrinsic defect in the observation.

Possible attribution targets include the observation process, historical experience, representation, their interaction, or an unresolved source. A discrepancy may reveal an acquisition error, an inappropriate Perspective, an insufficient experience structure, or a genuinely new regime.

The functional analogy is that unexpected or insufficient information can motivate further inquiry. RDI makes this relationship explicit and auditable. A large residual need not be important, and a small residual may matter greatly under a domain constraint.

## 7. Active observation and directional intelligence

The system distinguishes four direction families: OBSERVE, ACT, RE_LOCALIZE and EVOLVE. Observation actions acquire evidence; solution actions change the external problem state. Both require appropriate qualification and independent authorization before execution.

An initial observation policy may rank candidates by a declared benefit estimate minus cost, subject to hard constraints. Discriminating observations separate competing explanations; verifying observations challenge a retained explanation. Neither requires invented probabilities. Information acquisition can expose larger residuals and still be successful.

A direction may also recommend stopping, abstaining or escalating when evidence, resources or authority are insufficient. Intelligent inquiry is not synonymous with perpetual action.

## 8. Minimal functional experiment: a virtual forager

Use a synthetic, non-biological environment with two historical resource regimes. A and B are coarse environmental cues; C is an optional local cue. The numbers have no biological units.

| Episode | A | B | C | Regime |
|---|---:|---:|---:|---|
| h1 | 2 | 3 | 8 | L |
| h2 | 2 | 4 | 8 | L |
| h3 | 3 | 3 | 9 | L |
| h4 | 8 | 7 | 2 | R |
| h5 | 9 | 7 | 3 | R |
| h6 | 8 | 8 | 2 | R |

A new episode q=(2,3,UNKNOWN) has two comparable dimensions. With equal weights, the masked RMS distance to the L centroid is 1/3, with coverage 2/3. The L profile expects C in [8,9]. This is a historical conditional range, not a resource probability.

The proposed next observation retrieves C through a simulated sensor. Three independent feedback scenarios illustrate the loop:

| Feedback | Coverage | Signed interval residual | Interpretation |
|---|---:|---:|---|
| C=8 | 1 | 0 | Compatible with L |
| C=1 | 1 | -7 | Challenges L |
| Acquisition fails | 2/3 | Undefined | Missing evidence remains |

A successful acquisition can either confirm or challenge a candidate. No simulated resource collection action follows automatically. An external policy must independently qualify and authorize any action. This toy example reuses EX-001 and EX-002 arithmetic; it is not an animal behavior simulation or a new empirical result.

## 9. Two coupled learning loops

The application loop transforms experience into guidance:

```text
Experience -> Perspective -> Differential Organization -> CCC
    -> Localization -> Residual -> Direction -> Feedback
```

The method loop evaluates how the application loop was organized:

```text
Context + Candidate Methods + Actual Calling Path + Feedback
    -> Method Residual -> Candidate Method Revision
    -> Qualification -> Authorized Evolution -> Re-evaluation
```

The method loop should record actual operator calls, evidence references, costs, alternatives and outcomes rather than treating a generated explanation as an execution trace. Learning a new experience pattern and learning how to discover such patterns are distinct operations.

## 10. Play, exploration and active imitation

Exploratory behavior and play in some animals motivate a research question: can a digital system improve its methods through controlled trials that are not immediately necessary for the current task? The analogy does not establish a universal biological function of play or an evolutionary ordering of play, simulation and consciousness.

RDI may investigate bounded virtual experiments, counterfactual comparisons and active imitation of qualified methods. A candidate Calling Path can be borrowed from another domain, adapted to a target Perspective and evaluated against a baseline. Simulation results must remain distinct from observed evidence. Failed trials should remain available as method residuals.

Exploration must be bounded by cost, safety, authorization and stopping conditions. No exploratory trial should silently modify active experience structures or external systems.

## 11. Digital realization through SI-SQL

The functional analogy can be translated into executable interfaces rather than left as a metaphor.

| Functional role | Candidate core operator |
|---|---|
| Encode observation | SI_METRIC_ENCODE |
| Organize experience | SI_BUILD_DIFF_TREE, SI_CCC |
| Compare and locate | SI_DISTANCE, SI_LOCALIZE |
| Retrieve candidate conditions | SI_INVERSE_CCC |
| Discover discrepancy | SI_RESIDUAL |
| Assess applicability | SI_QUALIFY |
| Select direction | SI_NEXT_OBSERVATION, SI_NEXT_ACTION |
| Compare viewpoints | SI_COMPARE_PERSPECTIVES |
| Explain evidence lineage | SI_EXPLAIN |
| Propose structural change | SI_UPDATE_TREE |

These are the existing proposed SPEC-008 operators, not new biological primitives. The controller, storage engine, execution engine and authorization service remain separate responsibilities. SQL can express and execute selected computations, but the interface alone does not establish data locality or scalability.

## 12. Growing experience without uncontrolled drift

Repeated verified counterexamples may justify a candidate CCC branch, merge, Perspective revision or method revision. They do not authorize immediate modification. CDE should preserve the base revision, candidate delta, validation evidence, authorization, activation and rollback history.

Compare a frozen structure, a widened structure and a branched structure on held-out observations, including probes between regimes. Evaluate retention of old experience, new coverage, discrimination and structural complexity. Evidence dependence and repeated observations from the same source must be accounted for. A fixed threshold such as the three independent supports in EX-010 is an illustrative policy, not a biological law.

## 13. Testable hypotheses and evaluation design

| ID | Proposed hypothesis | Comparison and measurement |
|---|---|---|
| H-FB-01 | Local CCC preserves useful distinctions | Global summary vs local CCC; candidate discrimination, memory cost |
| H-FB-02 | Residual-directed observation improves inquiry efficiency | Fixed order, random order and residual-directed policy; acquisition cost at matched task quality |
| H-FB-03 | Verification reduces premature closure | Stop after first compatible candidate vs verification policy; false acceptance and abstention |
| H-FB-04 | Multiple Perspectives expose hidden conflicts | Single vs multiple registered Perspectives; conflict detection, cost and false alarms |
| H-FB-05 | Qualified branching preserves distinctions under regime change | Frozen, widened and branched profiles; held-out compatibility, retention and complexity |
| H-FB-06 | Method transfer reduces target-domain adaptation cost | From-scratch vs transferred candidate Calling Path; target-domain performance and qualification cost |

Use identical observation budgets where appropriate, pinned snapshots, independent discovery and evaluation sets, repeated seeds for stochastic policies, and explicit failure scenarios. Include simple nearest-neighbor and rule-based baselines. Report uncertainty across trials, not just favorable examples. Ablate residual classification, Perspective switching and method feedback separately. A hypothesis is challenged if the proposed method fails to improve its declared metric at comparable cost or creates unacceptable errors. These experiments are proposed, not completed.

## 14. Boundaries and open residuals

RDI does not establish animal consciousness, subjective experience, neural plausibility, biological efficiency or general intelligence. It does not assume all species share one architecture. Biological observations should be grounded in species-specific studies before stronger correspondences are proposed.

Open questions include how to learn useful observation granularity, how to distinguish novelty from representation error, how to balance exploration and exploitation, how to preserve rare but valuable experience, and how to qualify transferred methods without circular evaluation. Another question is whether a compact repertoire of structural computing primitives can support these functions across domains without losing important domain-specific constraints.

## 15. Relay invitation

Researchers in animal cognition can help refine the behavioral functions and identify counterexamples to the analogies. Engineers can implement the virtual environment and compare inquiry policies. Database researchers can test data-local execution and incremental experience organization. Method-learning researchers can investigate transferable Calling Paths and qualified structural evolution.

A useful Relay Piece should identify its claim, evidence, baseline, failure cases, reproducible experiment and unresolved residuals. Negative results are valuable. The objective is to convert functional inspiration into independently testable digital intelligence, not to defend a biological metaphor.

## 16. Related reading and repository navigation

- Tolman, E. C. (1948). Cognitive maps in rats and men. *Psychological Review*, 55(4), 189–208. https://doi.org/10.1037/h0061626 — historical context for studying flexible behavior; not evidence for CCC implementation.
- Gibson, J. J. (1979). *The Ecological Approach to Visual Perception*. Houghton Mifflin — perception and environmental interaction.
- Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648 — computational background for informative acquisition.
- Sutton, R. S., and Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, second edition. MIT Press — background for sequential action and feedback, not an equivalence claim.

Repository connections: [RDI-008](../papers/RDI-008-Active-Observation-and-Interactive-Guidance.md), [RDI-013](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [EX-008](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md), [EX-010](../examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md).

Planned visual reference: [Fig-008 — Active Observation and Guidance Loop](../figures/Fig-008-Active-Observation-and-Guidance-Loop.png).

**Research principle:** Borrow functions from adaptive behavior, realize them through explicit digital structures, and qualify the resulting methods through independent evidence. Do not confuse functional inspiration with biological explanation.
