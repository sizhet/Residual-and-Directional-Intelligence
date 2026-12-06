# RDI-004 — Partial Observations and Two-Phase Localization

**From Incomplete Evidence to Qualified Candidate Experience Structures**

| Document metadata | Value |
|---|---|
| Project | Residual and Directional Intelligence (RDI) |
| Document | RDI-004 |
| Version | v0.1.0 |
| Status | Specification-first research proposal |
| Evidence status | Proposed algorithms and synthetic worked examples; empirical validation pending |

![Partial observation and two-phase localization](../figures/Fig-004-Partial-Observation-and-Two-Phase-Localization.png)

*Figure 4. Low-cost candidate discovery followed by evidence-local structural comparison and qualification. Conceptual architecture.*

## Abstract

Residual and Directional Intelligence (RDI) must locate relevant historical experience even when a current observation is incomplete, evolving, disputed, or expensive to extend. Ordinary nearest-neighbor retrieval may mistake a close match on a small observed subset for a well-supported match, or prematurely eliminate an experience region whose distinguishing attributes have not yet been measured. This paper proposes two-phase localization over differential trees and multi-granularity CCC. Phase I uses inexpensive comparison signals, available attributes, and organizational summaries to discover a diverse candidate set. Phase II accesses candidate-local evidence, evaluates typed structural differences, and qualifies applicability through forward and inverse CCC operations where supported. Missing evidence remains explicit throughout both phases. Candidate ambiguity is treated as an intelligence resource for residual discovery and subsequent active observation rather than as an error that must always be eliminated immediately. We present reference algorithms, safe pruning conditions, a synthetic numerical example, SQL-facing execution contracts, and a validation plan. The proposed mechanisms are not reported experimental results.

**Keywords:** partial observation; two-phase localization; differential tree; CCC; masked comparison; candidate qualification; active observation; SI-SQL; structural intelligence.

## 1. Motivation and research boundary

[RDI-001](RDI-001-Residual-and-Directional-Intelligence-Overview.md) establishes two basic questions: What have I missed? What should I do next? Both require identifying relevant experience before interpreting differences. Yet an observation may be incomplete precisely because its subject does not know which attributes or relationships matter.

This creates a circular dependency: relevant experience helps identify missing observations, while missing observations make relevant experience difficult to identify. Localization must therefore operate under partial knowledge and support iterative refinement.

A mineral exploration team may have inexpensive surface measurements but no assay. A legal analyst may have a contract but incomplete correspondence. An engineer may have a failure symptom but no vibration trace. A database analyst may have aggregate results but no subgroup query. In each case, the absence of a measurement should not automatically exclude historical cases that could reveal why that measurement matters.

This paper develops the localization interface between [RDI-002](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md), which defines observation semantics, and [RDI-003](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), which organizes historical experience. Detailed residual classification and directional policy are delegated to RDI-005 and RDI-007 respectively.

## 2. Partial observation semantics

Let q be a current observation under a versioned Perspective P. Its representation contains typed assertions, observation states, context, provenance, uncertainty, and a comparison granularity. It may be a completed record or an intermediate state of an ongoing investigation.

The five observation states inherited from RDI-002 are:

| State | Localization treatment |
|---|---|
| OBSERVED_PRESENT | Compare using declared value or assertion semantics |
| OBSERVED_ABSENT | Compare as supported absence; never substitute a generic numeric zero |
| UNKNOWN | Do not assert agreement or contradiction; retain an information gap |
| UNAVAILABLE | Retain the gap and acquisition constraints |
| NOT_APPLICABLE | Exclude according to declared applicability rules |

Uncertainty and conflict flags remain separate from these states. An observed value may be unreliable; an unknown value may be easy to obtain. These are different conditions.

An omission is a derived finding requiring a relevant expectation, not a synonym for UNKNOWN. Similarly, a missing database row is not evidence of real-world absence unless a completeness contract justifies that inference.

### 2.1 Partial observation versus partial representation

A complete source observation may become partial after projection into a coarse embedding or selected feature space. Conversely, a rich embedding of an incomplete source cannot recover facts that were never observed. Phase I must record both source coverage and representation loss where measurable. Phase II should be able to return to typed evidence rather than treating an embedding as the authoritative observation.

## 3. Localization as candidate experience discovery

Localization in RDI is not merely retrieval of a nearest historical point. Its output is a set of candidate experience objects, potentially at different tree granularities, together with their supporting and conflicting evidence.

A candidate may reference a global CCC, a subtree CCC, a leaf CCC, or a qualified historical case. A broad parent may provide robust commonality while a narrow child provides more specific guidance. Specificity alone does not imply greater reliability.

A candidate record should contain:

- Candidate, tree node, CCC and Perspective identifiers and versions.
- Population support and relevant context.
- Comparison distance or structural comparison result and coverage.
- Known constraint violations and unresolved prerequisites.
- Evidence references, approximation status and search provenance.
- Qualification state and potential discriminating observations.

A candidate is a hypothesis about relevant experience, not a prediction that the current subject belongs to its population. Multiple candidates may coexist, including candidates with mutually incompatible expectations.

## 4. Two-phase architecture

```mermaid
flowchart TD
    Q[Partial observation and goal] --> P[Versioned Perspective and observation mask]
    P --> A[Phase I: coarse candidate discovery]
    T[Differential trees and CCC summaries] --> A
    A --> C[Diverse candidate experience set]
    C --> B[Phase II: local evidence comparison]
    E[Typed evidence and applicability constraints] --> B
    B --> W[Two-Ways CCC where supported]
    W --> K[Qualified, provisional or rejected candidates]
    K --> R[Residual discovery]
    R --> D[Directional guidance]
    D -. new observation .-> Q
```

Phase I prioritizes inexpensive discovery and candidate recall. Phase II prioritizes evidence fidelity and applicability. The distinction is logical: both may execute in one database transaction or through a shared engine. Neither phase is required to use a particular index or embedding model.

| Property | Phase I | Phase II |
|---|---|---|
| Main objective | Avoid missing useful candidates | Assess candidate applicability |
| Representation | Coarse features, summaries, optional embeddings | Typed assertions, local CCC and evidence |
| Search scope | Multiple branches or planes | Candidate-local evidence and relevant ancestors |
| Output | Candidate set with retrieval provenance | Comparison, residual seeds and qualification |
| Failure risk | False exclusion | False qualification or excessive cost |

The system should distinguish exact search, bounded search, and heuristic search. A budget-limited result must not be described as exhaustive.

## 5. Phase I: coarse candidate discovery

The first MVP uses fixed Perspectives and the partition trees proposed in RDI-003. A query is mapped into each eligible Perspective. Available observed components are compared against node summaries and split predicates.

When a split attribute is unknown, both children may remain feasible. When an observed attribute supports one branch, the other branch may still be relevant if the predicate is merely organizational rather than a hard applicability constraint. Tree membership rules for historical records do not necessarily define exclusion rules for a new observation.

A reference traversal maintains a frontier of nodes, prioritizes inexpensive comparison signals, retains relevant ancestors, and expands nodes until a declared budget or stopping criterion is reached. Candidate diversity can be preserved by reserving capacity across distinct branches or Perspectives rather than selecting all candidates from a single dense region.

Optional Euclidean embeddings, inverted indexes, SQL filters, or approximate nearest-neighbor indexes can accelerate discovery. Their recall must be measured against a reference search. The first MVP need not implement every accelerator.

### 5.1 Search policy pseudocode

```text
coarse_localize(q, perspective, tree, budget):
    frontier = initialize(tree.root)
    candidates = empty set
    trace = empty log
    while frontier not empty and budget permits:
        node = pop_priority(frontier)
        evaluate known constraints and coarse comparison
        if certified exclusion applies:
            record exclusion and its proof conditions
            continue
        if node has usable CCC:
            retain candidate with support and coverage
        for child in node.children:
            if child not certified excluded:
                enqueue child with coarse priority
        record visited node and cost
    return diverse_selection(candidates), trace, remaining_frontier
```

Diversity selection is itself potentially lossy. The returned trace must distinguish certified exclusions from candidates omitted by a beam width, top-k limit, or budget. A later iteration may reopen omitted branches.

## 6. Comparison under partial knowledge

Following RDI-002, let J be the mutually comparable observed components and K the components applicable to both objects. With normalized numeric values z and positive weights w, a reference comparison is:

`d_J(q,c) = sqrt(sum[j in J] w_j (z_qj - z_cj)^2 / sum[j in J] w_j)`

`coverage(q,c) = sum[j in J] w_j / sum[j in K] w_j`

If J is empty, distance is undefined, not zero. If K is empty, coverage is undefined. A low distance at low coverage indicates limited observed disagreement, not necessarily high similarity across the entire object.

Pair-dependent masks can violate metric axioms. Consequently, triangle-inequality pruning and ordinary metric-tree bounds must not be applied without a proof under the actual comparison contract.

Categorical, logical, relational and sequence components require their own typed comparison functions. A hard contradiction must remain visible rather than being compensated by unrelated numerical similarities.

### 6.1 A conservative numerical bound

For a fixed applicable feature set K, fixed positive weights, and squared Euclidean loss with a fixed denominator W = sum[j in K] w_j, suppose a node contains all possible candidate values within certified intervals [l_j,u_j]. For observed query coordinates, define delta_j as the distance from z_qj to that interval (zero inside the interval).

`LB(q,node) = sqrt(sum[j observed in K] w_j delta_j^2 / W)`

This is a lower bound on full fixed-denominator distance for any completion and any candidate contained in the intervals, provided the normalization and weights are fixed and all omitted terms are nonnegative. It is not a general bound on arbitrary structural comparisons, nor a bound on guidance utility.

A branch may be safely excluded from a fixed-radius distance search if LB exceeds that radius under these assumptions. It may not be excluded from every RDI purpose merely because it is distant: an unusual branch can contain useful counterexamples. Where bounds are unavailable, pruning is heuristic and must be labeled accordingly.

## 7. Phase II: evidence-local structural comparison

Phase II retrieves the relevant CCC, differentiating predicates, population support, exception records, and underlying evidence for each candidate. It does not need to load the entire historical database into the caller or LLM.

The comparison should answer four distinct questions:

1. Which observed assertions agree with the candidate experience?
2. Which observed assertions conflict or deviate?
3. Which applicable expectations remain unobserved or uncertain?
4. Which context or applicability prerequisites are established, violated, or unresolved?

The candidate may then be marked qualified for a declared purpose, provisional, rejected for that purpose, or indeterminate. Qualification is purpose-dependent: a candidate may be useful for suggesting a test without being qualified to support an operational decision.

A reference execution sequence is:

```text
for candidate in coarse_candidates:
    load versioned CCC and relevant local evidence
    compare typed assertions and report coverage
    evaluate applicability and hard constraints
    run supported forward and inverse CCC operations
    retain evidence, unresolved gaps and counterexamples
    assign purpose-specific qualification state
return candidate comparisons and residual seeds
```

The second phase may request more candidate discovery if evidence contradicts the coarse representation. It is not a mandatory one-pass pipeline.

## 8. Two-Ways CCC and qualification

Two-Ways CCC provides a mechanism for testing experience in both directions where the corresponding operations are defined. A forward operation evaluates consequences or expectations supported by a candidate CCC under the current context. An inverse operation examines which antecedents, missing conditions, or alternative explanations could account for observed consequences.

Inverse results are candidate hypotheses, not automatically established facts. Inverse inference may be non-unique, infeasible, or undefined. A statistical summary alone does not supply an invertible causal model.

For the MVP, forward expectations can be explicit ranges or qualified rules, while inverse operations may enumerate unresolved prerequisites or alternative rule-compatible assignments. More complex Boolean combinations and structural inverses are future extensions. See [RDI-006](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md) and SPEC-007 for the proposed detailed contracts.

A useful candidate is not necessarily the one with the smallest distance. Evidence support, applicability, uncertainty and the ability to discriminate between alternatives matter independently. Any combined ranking score must be explicit and evaluated; it is not automatically a calibrated probability.

## 9. Worked example: ambiguous incomplete observation

Consider synthetic normalized indicators A, B and C, equally weighted. C is an expensive measurement. Historical groups P and Q have the following illustrative numerical CCC summaries and observed ranges. These are not geological rules or empirical findings.

| Candidate | Mean A | Mean B | Mean C | Observed C range |
|---|---:|---:|---:|---|
| P | 0.80 | 0.60 | 0.85 | 0.75–0.95 |
| Q | 0.78 | 0.62 | 0.20 | 0.10–0.30 |
| R | 0.25 | 0.30 | 0.50 | 0.40–0.60 |
| Query q0 | 0.79 | 0.61 | UNKNOWN | — |

Phase I masked distances are:

- P: sqrt((0.01² + 0.01²)/2) = 0.0100.
- Q: sqrt((0.01² + 0.01²)/2) = 0.0100.
- R: sqrt((0.54² + 0.31²)/2) ≈ 0.4404.

Coverage is 2/3 for each candidate. P and Q are indistinguishable by the available numerical comparison. R is less similar under this Perspective but may remain accessible for counterexample analysis.

Phase II checks the source evidence, context, support, and C ranges. Assuming both P and Q remain contextually eligible, the missing C observation is a potentially discriminating residual. It is not a confirmed deviation or proof that the investigator made an error.

Suppose a subsequent measurement establishes C = 0.82. The full distances become:

- P: sqrt((0.01² + 0.01² + 0.03²)/3) ≈ 0.0191.
- Q: sqrt((0.01² + 0.01² + 0.62²)/3) ≈ 0.3580.
- R: sqrt((0.54² + 0.31² + 0.32²)/3) ≈ 0.4042.

Coverage is now 1. P is numerically closer and its observed C range contains the new measurement. This supports P as a candidate but does not establish causal equivalence or authorize a domain action. If C instead measured 0.50, neither P nor Q would match its historical C range; re-localization or a new experience hypothesis might be appropriate. Historical ranges are descriptive unless independently qualified as hard constraints.

The example illustrates why returning only one nearest candidate before C is measured can destroy the information needed to choose a useful next observation.

## 10. From localization to active observation

Candidate ambiguity can guide the next measurement. A feature that is unknown but separates two otherwise plausible experience structures may be more useful than a feature on which all candidates agree.

A candidate observation action a may be evaluated by its expected reduction in decision-relevant ambiguity, cost, feasibility, safety and relevance to the user's objective. If calibrated probabilities and a valid observation model exist, expected information gain can be used. Otherwise, a simpler declared heuristic, such as separation of candidate expectation ranges per unit cost, is appropriate.

The system must not manufacture probability distributions from distance scores. It must also distinguish an observation that improves localization from one that directly improves a domain outcome. The two may coincide but need not.

After new evidence arrives, the query receives a new version, candidates are recomputed or incrementally updated, and the prior trace remains available. An observation that fails to discriminate is still evidence about the limitations of the current method.

## 11. Multi-granularity and multi-Perspective localization

A global CCC may support general expectations while a subtree CCC supplies more specific expectations. A small leaf with weak support should not automatically override a better-supported parent. Contradictions between levels should be reported with population, context and uncertainty information.

Multiple Perspectives can organize the same observations by different properties. The Mountain-Echo Search concept motivates sending a query to several organizational planes and collecting candidate responses. The MVP uses fixed Perspectives, explicit candidate budgets and evidence references. Dynamic plane selection and generation remain future work.

Cross-plane results must not be merged solely by comparing raw distances computed under incompatible scales. Candidate identity, evidence overlap, applicability and calibrated comparison semantics are needed. Repeated evidence across planes must not be counted as independent confirmation.

## 12. SI-SQL and in-situ execution

Localization is a natural candidate for a reusable SI-SQL API. SQL Views expose Perspective-specific observations; tree summaries and CCC registries support candidate discovery; candidate-local joins retrieve evidence for refinement.

The following is conceptual SQL, not an implemented database extension or a portable SQL dialect:

```sql
SELECT * FROM SI_LOCALIZE(
    'observation:q0:v1',
    'tree:exploration:v1',
    'perspective:indicators:v1',
    'policy:coarse-to-fine:v1'
);
```

A candidate result relation may expose candidate_id, node_id, ccc_id, perspective_version, distance, coverage, support, constraint_status, qualification_status, search_status and evidence_ref. Undefined distance should remain NULL with an explicit reason. Candidate-local refinement may be implemented as a table function or an engine call behind the SQL interface.

Phase I should avoid retrieving all source records where summaries suffice. Phase II should retrieve only necessary authorized evidence. This is an engineering goal, not a guarantee of data locality: the execution plan, extension architecture, permissions and data transfer must be measured.

All computations should pin a consistent data snapshot, tree version, CCC version and normalization version. A stale index may return candidate references that no longer correspond to the current experience structure; such mismatches must trigger refresh or explicit failure rather than silent substitution.

## 13. Complexity and stopping conditions

For N historical records, V tree nodes, d comparison components, k retained candidates and m_i local records examined for candidate i, a simple cost model is O(v d + sum_i m_i d), where v is the number of visited nodes. Structural comparison, evidence joins and inverse reasoning may add substantial cost. This model is illustrative, not a universal complexity bound.

A balanced tree does not guarantee logarithmic localization under missing observations. If many split predicates are unknown, traversal may approach all V nodes. Phase II may also revisit overlapping ancestor populations; caching or deduplication is necessary to avoid repeated work.

Stopping conditions include certified search completion, a candidate or evidence budget, sufficient qualification for a declared purpose, or a request for additional observation. Budget exhaustion and insufficient evidence must be returned as explicit states. No candidate found is not equivalent to no relevant experience exists.

## 14. Failure modes and safeguards

| Failure mode | Proposed safeguard |
|---|---|
| Missing value treated as zero | Typed observation states |
| Low-coverage match presented as certainty | Separate distance, coverage and qualification |
| Premature branch exclusion | Certified bounds or explicitly heuristic pruning |
| Rare but useful experience omitted | Branch diversity and reopenable frontier |
| Embedding distortion | Candidate-local typed evidence refinement |
| Overgeneralized CCC | Context, support, exceptions and purpose-specific qualification |
| Inverse hypothesis treated as fact | Explicit uncertainty and evidence requirements |
| Stale experience structure | Versioned snapshots and invalidation |
| Cross-plane double counting | Evidence identity and deduplication |
| Unsafe next action | Domain constraints and human authorization where required |

Legal, engineering and exploration examples are research demonstrations. A localization result does not establish legal conclusions, safety certification, or authorization for costly field operations.

## 15. Evaluation and falsifiable hypotheses

Evaluate using complete historical observations held out from tree construction and progressively mask their features. Include random missingness, feature-dependent missingness, block missingness and realistic acquisition sequences. Preserve temporal splits where experience changes over time. Do not use hidden test attributes to construct query representations or choose candidate policies.

Baselines should include exhaustive masked comparison, KNN with declared missing-data handling, a single global CCC, approximate vector retrieval with equivalent information access, and a one-phase structural search. Compare under matched candidate or compute budgets where appropriate.

| Hypothesis | Measurement and potential falsification |
|---|---|
| H-L01: coarse-to-fine search preserves useful candidates at lower cost | Candidate recall against exhaustive reference; falsified if recall-cost tradeoff does not improve |
| H-L02: coverage-aware qualification reduces false matches | False qualification rate at matched useful-candidate recall |
| H-L03: multi-granularity search improves guidance | Held-out residual detection and next-observation utility compared with global-only search |
| H-L04: candidate diversity improves active observation | Cost to reach a predefined qualification criterion compared with top-k only |
| H-L05: data-local refinement reduces data movement | Bytes transferred, latency, CPU and memory under equivalent result quality |

A reference candidate label should be based on known synthetic construction or independently adjudicated applicability, not simply the nearest centroid. Report uncertainty, failures, abstention rates, and sensitivity to weights and masks. No superiority claim is made before experiments.

## 16. MVP acceptance and research extensions

The initial implementation should demonstrate a fixed Perspective, a small partition tree, versioned CCC summaries, partial numeric observations, a coarse candidate traversal, local evidence comparison, explicit coverage, and a reproducible candidate trace. It should reproduce the worked example and test zero coverage, unknown split attributes, conflicting evidence, and budget exhaustion.

A second domain adapter should reuse the same localization contract while changing comparison semantics and applicability rules. More advanced extensions include approximate indexes, learned candidate policies, dynamic Perspectives, multi-plane Mountain-Echo Search, distributed CCC summaries, and residual-driven tree evolution. These are not required for the first executable closure.

Localization policies themselves may become method objects. Successful and unsuccessful search traces can be organized, compared and qualified under DGML-IFL-style method learning. A recurring false exclusion can trigger a candidate policy modification; any update must be evaluated against held-out evidence and remain reversible. This connects RDI to CDE and growing method intelligence without assuming that online adaptation is already solved.

## 17. Conclusion

Two-phase localization is a bridge between incomplete current observations and organized historical experience. Its first phase discovers plausible experience structures economically; its second phase restores evidence fidelity, tests applicability and exposes meaningful residuals. The design preserves uncertainty and alternatives rather than forcing every observation into a single historical class.

The central principle is **localize with what is known, preserve what is unknown, and refine with what matters**. The resulting candidate experience set supports both questions at the heart of RDI and provides a reusable computational primitive for SI-SQL and the future Bottom-Up development of SIDC.

## Related repository documents

- [RDI-002 — Historical Experience and Metric Observation Spaces](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [SPEC-004 — Localization and Candidate CCC Interfaces](../specs/SPEC-004-Localization-and-Candidate-CCC-Interfaces.md)
- [EX-002 — Missing Observation and Residual Discovery Lab](../examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md)
- [EX-008 — Multi-Perspective Active Observation Lab](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md)

Planned repository links and figure references become available as their corresponding assets are generated.
