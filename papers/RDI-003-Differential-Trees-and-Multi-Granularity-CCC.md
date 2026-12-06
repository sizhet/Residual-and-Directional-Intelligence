# RDI-003 — Differential Trees and Multi-Granularity CCC

**Residual and Directional Intelligence (RDI)**  
**Subtitle:** Joint Preservation of Commonality, Difference, and Growing Historical Experience  
**Version:** v0.1.0 · Research proposal and specification-first design

## Abstract

Residual and Directional Intelligence (RDI) asks what an observation has missed and what its subject should do next. Both questions depend on the availability of appropriately organized historical experience. This paper proposes differential trees and multi-granularity CCC as a joint organizational and computational substrate. Rather than reducing historical observations to a single global summary, the system maintains global and subtree-level commonality, differentiating evidence, membership references, and explicit applicability conditions. New and partially observed objects can be localized against multiple candidate experience structures, compared with qualified CCC, and examined for structural residuals. The resulting residuals can guide further observation or action, or expose limitations of the experience structure itself. We describe a reference construction algorithm, numerical examples, SQL-facing interfaces, incremental maintenance, distributed merge conditions, and falsifiable evaluation criteria. These mechanisms are proposed designs, not reported experimental results.

**Keywords:** differential tree, CCC, structural intelligence, historical experience, metric observation, localization, residual discovery, SI-SQL, incremental learning

![Differential trees and multi-granularity CCC](../figures/Fig-003-Differential-Trees-and-Multi-Granularity-CCC.png)

*Figure 3. Global and local CCC, differential evidence, candidate localization, and residual-driven growth. The figure is a conceptual architecture, not an empirical result.*

## 1. Motivation and scope

A collection of historical observations is not yet an organized experience system. A database can retrieve records, and an aggregate can summarize them, but neither operation alone establishes which experience is relevant to a new observation or which difference deserves attention.

RDI requires a reusable structure that supports three operations together:

1. Identify commonality across historical observations at multiple granularities.
2. Preserve differences that distinguish alternative experience regions.
3. Reuse these structures to discover residuals and propose subsequent directions.

The central design principle is **reduce without losing structurally valuable differences**. Reduction is useful for efficient access, but evidence that is unimportant to one summary may become decisive under another perspective or a future observation.

This paper defines a candidate RDI realization of differential trees and CCC. It does not claim that all SI differential trees must use the particular partitioning or aggregation algorithm illustrated here. The first MVP uses fixed, versioned perspectives and explicit partition rules. Dynamic perspective generation and method learning remain extensions.

## 2. Observation and perspective contracts

Following [RDI-002](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md), let a historical observation set be H = {o₁, …, oₙ}. Each observation has an identifier, subject reference, Event/SOS reference where applicable, provenance, observation time, and feature-level observation states.

A perspective P specifies the feature definitions, units, normalization, comparison rules, eligibility constraints, and objective relevant to a particular computation. Its version is part of every derived structure's identity.

A metric representation xᵢ = Eₚ(oᵢ) may contain numeric, categorical, relational, or structured components. A Metric Point is therefore an operational comparison object, not necessarily a point in a Euclidean vector space. A comparison function may be a true metric or a more general dissimilarity; its mathematical properties must be declared before using metric-dependent pruning.

Missing, unmeasured, inapplicable, and confirmed absent values must not be conflated. The original observation-state vocabulary is inherited from RDI-002 and SPEC-001 rather than replaced by the illustrative binary comparison mask used below.

The same observations can support several trees under different perspectives. A geological composition perspective, for example, need not share the partitions of a geological structural-fault perspective. Neither tree is automatically the authoritative representation of the underlying subject.

## 3. Differential organization

A differential tree is a hierarchical organization in which a parent population is differentiated into child populations using explicit distinctions. Each node represents a set of eligible historical observations and an associated experience structure.

For the MVP, use a rooted partition tree Tₚ. For every internal node v with children u₁, …, uₖ:

- S(v) = union of S(uⱼ).
- S(uᵢ) and S(uⱼ) are disjoint for i ≠ j.
- Every eligible observation has one leaf membership in this tree version.

These are reference implementation invariants, not restrictions on all future SI organizations. Overlapping groups, multi-parent structures and multi-plane organizations require different membership and aggregation contracts to prevent double counting.

Each edge records a differentiating predicate or rule, its perspective, supporting evidence, and version. A split may be numeric, categorical, relational, constraint-based, or supplied by a domain method. A binary split is convenient but not mandatory.

A tree should not be confused with a mere hierarchy of centroids. Its distinguishing role in RDI is to preserve the reasons for differentiation and to expose both commonality and difference at each accessible granularity.

## 4. CCC as a reusable experience object

CCC is retained as the established SI abstraction. For this paper, its operational interface is a structured commonality representation derived from a specified population under a specified perspective. This is not a redefinition of CCC as a statistical mean or a claim that all CCC forms are interchangeable.

A node CCC may include:

- Population identity, membership references, and effective support.
- Feature-level commonality, ranges, distributions, or recurring structural relations.
- Qualified rules and constraints, when the relevant method supports them.
- Observation coverage, uncertainty, exceptions, and counterexamples.
- Perspective, construction method, data snapshot, and version references.

Different CCC methods can return different representations. A numerical summary may be useful for a minimal lab, whereas a legal evidence CCC may contain recurring relations and conditional requirements. A statistical regularity is not automatically a necessary condition, causal relationship, or normative rule.

Write C(v) = CCCₚ(S(v); m), where m identifies the construction method and its configuration. A CCC object must state what it represents, how it was obtained, and what operations it supports.

## 5. Global, subtree, and leaf CCC

The root CCC describes the eligible population of one perspective and snapshot. It is global only relative to that declared scope. A subtree CCC describes a more specific population; a leaf CCC describes the finest retained experience group.

| Granularity | Typical value | Typical limitation |
|---|---|---|
| Global | Broad regularities and initial screening | Can conceal distinct modes and minority patterns |
| Intermediate subtree | Conditional commonality and candidate experience regions | Depends on partition validity |
| Leaf | Specific local experience and exceptions | May have insufficient support or overfit |
| Individual observation | Direct evidence and detailed differences | Does not alone establish population commonality |

A new observation need not be matched to the deepest node. The appropriate granularity depends on evidence coverage, population support, uncertainty, objective, and qualification. A parent may remain useful when a child cannot yet be distinguished.

The system should expose a candidate set across levels rather than treating the first matching node as the unique correct experience.

## 6. Joint preservation of commonality and difference

Let D(u | v) denote a structured difference between a child experience and its parent experience. This is an operator output, not necessarily vector subtraction. It may contain changed feature summaries, additional conditions, exceptions, evidence references, or relations that become salient in the child.

Three distinct difference objects are useful:

| Difference | Comparison | Purpose |
|---|---|---|
| Organizational delta | Child CCC versus parent CCC | Explain why local experience differs |
| Observation residual | New observation versus candidate CCC | Identify omissions, deviations, or conflicts |
| Evolution delta | New versus previous structure version | Audit changes and support rollback |

They should not be collapsed into one scalar. Each has a different reference object, interpretation, and lifecycle.

A parent summary plus child deltas is not necessarily sufficient to reconstruct the original observations. The MVP therefore retains source references and explicit sufficient statistics where available. Lossless reconstruction must be claimed only for representations that demonstrably support it.

## 7. Reference construction procedure

A simple reference algorithm provides a reproducible starting point rather than a prescribed universal SI algorithm.

```text
BUILD(S, perspective, config):
    C := compute_ccc(S, perspective, config.ccc_method)
    v := persist_node(S.references, C, perspective.version)
    if stop_condition(S, C, config):
        return v
    candidates := propose_splits(S, perspective, config)
    split := select_qualified_split(candidates, S, config)
    if no qualified split exists:
        return v
    for each nonempty group G in partition(S, split):
        u := BUILD(G, perspective, config)
        persist_edge(v, u, split.predicate_for(G))
        persist_delta(v, u, compare_ccc(C, u.ccc))
    return v
```

For the first lab, split candidates can be fixed thresholds or categorical predicates. An optional numerical selection criterion is the reduction in within-group dispersion minus a complexity penalty. This criterion is illustrative and does not define the meaning of CCC.

Stopping conditions include minimum support, maximum depth, insufficient split benefit, absence of qualified evidence, and computational budget. Unknown split features can be routed to an explicit unknown branch in the reference partition tree. That branch must not be interpreted as a substantive domain category.

Split selection should be deterministic under a fixed seed, input snapshot and configuration. Evaluation data must not be used to choose thresholds or normalization parameters.

## 8. Worked numerical example

Consider eight synthetic observations with two normalized features, A and B. All historical values are observed. The numbers are illustrative and have no geological or other domain meaning.

| ID | A | B |
|---|---:|---:|
| h1 | 0.10 | 0.20 |
| h2 | 0.20 | 0.30 |
| h3 | 0.30 | 0.20 |
| h4 | 0.20 | 0.10 |
| h5 | 0.70 | 0.80 |
| h6 | 0.80 | 0.90 |
| h7 | 0.90 | 0.80 |
| h8 | 0.80 | 0.70 |

Use a fixed split A < 0.5. For this lab only, the CCC representation contains count, mean, and observed feature range.

| Node | Count | Mean A | Mean B | Range A | Range B |
|---|---:|---:|---:|---|---|
| Root | 8 | 0.50 | 0.50 | [0.10, 0.90] | [0.10, 0.90] |
| Low-A | 4 | 0.20 | 0.20 | [0.10, 0.30] | [0.10, 0.30] |
| High-A | 4 | 0.80 | 0.80 | [0.70, 0.90] | [0.70, 0.90] |

The child mean deltas relative to the root are (-0.30, -0.30) and (+0.30, +0.30). The global mean lies between the two groups and is not representative of either local mode. This illustrates a potential weakness of a single global summary; it is not evidence that every differential tree outperforms other clustering or indexing methods.

### 8.1 Partial observation

Let q = (0.25, unknown). Define a masked weighted RMS dissimilarity over comparable observed features J:

`d(q,c) = sqrt(sum[j in J] w_j (q_j-c_j)^2 / sum[j in J] w_j)`

and coverage `k = sum[j in J] w_j / sum[j in eligible features] w_j`.

With equal weights, coverage is 0.5. Distances to the root, Low-A, and High-A means are 0.25, 0.05, and 0.55 respectively. Low-A is the leading local candidate. No distance is defined when comparable weight is zero; the result must be insufficient evidence, not zero distance.

The candidate CCC suggests observing B next. Its historical range [0.10, 0.30] is an empirical expectation, not a hard constraint. The unknown B is a candidate observation gap, not proof of an omission or of a particular missing value.

### 8.2 Contradictory follow-up

Suppose B is subsequently observed as 0.85. The RMS dissimilarities become approximately 0.304, 0.461, and 0.391 for root, Low-A, and High-A respectively. The original Low-A match becomes questionable. The root has the smallest centroid distance, but its broad summary does not explain the unusual combination of A and B.

The system should retain the local conflict, inspect the evidence, and consider alternative perspectives. It should not force membership merely because a global centroid is closer. A new branch may eventually be justified if repeated qualified observations establish a distinct population. One unusual observation alone is not sufficient evidence for a new rule.

## 9. Localization across granularities

RDI uses differential trees as candidate organization structures, not as unquestionable classifiers. A two-phase localization procedure first retrieves plausible regions using inexpensive comparisons and then performs finer structural comparison and qualification.

For partial observations, a split predicate may be undecidable. The search must retain alternative branches or explicitly record the risk of pruning them. A fixed search budget can be used, but exhausted budgets must be reported as incomplete search.

Candidate records should include node ID, granularity, distance or compatibility score, comparable coverage, support, perspective version, and reasons for inclusion or exclusion. Distance and confidence are different quantities. Confidence requires calibration or a declared qualification method.

Exact pruning is justified only when the comparison and node bounds support it. Masked dissimilarities with changing feature sets generally do not provide a common metric geometry. In the MVP, exhaustive candidate comparison provides a reference against which approximate traversal can be evaluated.

See [RDI-004](RDI-004-Partial-Observations-and-Two-Phase-Localization.md) for the detailed localization design.

## 10. Two-Ways CCC and residual discovery

A qualified CCC can support forward comparison from observations to experience and, where its representation permits, reverse inference from experience to candidate missing information or constraints. The latter may produce a set of possibilities rather than a unique inverse.

The two directions should cooperate:

- Forward: compare observed evidence against candidate experience and identify incompatibilities.
- Reverse: derive candidate expectations, missing observations, or conditions to investigate.
- Qualification: check whether those expectations are applicable, supported, and consistent with available evidence.

A summary containing only means cannot establish a complete inverse relationship. Reverse inference must respect the capabilities of the CCC method and must not fabricate missing facts.

Residual discovery is therefore conditional on candidate experience, perspective, observation state, and qualification. The residual may indicate an observation gap, deviation, contradiction, sequence difference, coverage gap, or novelty. These initial categories are developed in [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md). Two-Ways CCC is developed in [RDI-006](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md).

## 11. From tree evidence to directional intelligence

The tree supplies a structured context for deciding what to observe next. A differentiating feature that is unknown in the current observation may be a valuable candidate for active observation. A local residual may instead suggest a domain action, a new perspective, or review of the experience model.

Candidate directions should reference the residuals and candidate nodes that motivated them. Their ranking may consider expected information gain, domain utility, cost, feasibility, risk, and constraints. These criteria must be separately defined rather than assumed to follow directly from metric distance.

In the numerical example, measuring B is a plausible observation action. It is not necessarily optimal: another available measurement could discriminate competing explanations more cheaply. RDI should compare alternatives when the relevant information is available and abstain when no qualified direction exists.

## 12. SI-SQL and in-situ representation

A relational representation can store tree topology, membership, CCC summaries, and evidence references near the historical data. The following is a conceptual portable schema fragment; production types, indexes, access controls and transaction semantics remain implementation decisions.

```sql
CREATE TABLE rdi_node (
    tree_version VARCHAR(128) NOT NULL,
    node_id VARCHAR(128) NOT NULL,
    parent_id VARCHAR(128),
    perspective_version VARCHAR(128) NOT NULL,
    support_count BIGINT NOT NULL CHECK (support_count >= 0),
    PRIMARY KEY (tree_version, node_id),
    FOREIGN KEY (tree_version, parent_id)
        REFERENCES rdi_node(tree_version, node_id)
);

CREATE TABLE rdi_feature_summary (
    tree_version VARCHAR(128) NOT NULL,
    node_id VARCHAR(128) NOT NULL,
    feature_id VARCHAR(128) NOT NULL,
    observed_count BIGINT NOT NULL CHECK (observed_count >= 0),
    sum_value DOUBLE PRECISION,
    min_value DOUBLE PRECISION,
    max_value DOUBLE PRECISION,
    PRIMARY KEY (tree_version, node_id, feature_id),
    FOREIGN KEY (tree_version, node_id)
        REFERENCES rdi_node(tree_version, node_id)
);
```

This fragment is deliberately incomplete: membership, edge predicates, observation states, provenance, CCC method identity and version manifests require additional tables. A foreign key alone does not guarantee acyclicity or valid partition membership.

A simple SQL query can expose numerical CCC components without exporting all observations:

```sql
SELECT node_id, feature_id, observed_count,
       sum_value / NULLIF(observed_count, 0) AS mean_value,
       min_value, max_value
FROM rdi_feature_summary
WHERE tree_version = 'lab-v1';
```

Proposed SI-SQL interfaces include `SI_BUILD_DIFF_TREE`, `SI_CCC`, `SI_LOCALIZE`, and `SI_UPDATE_TREE`. They are candidate API names, not built-in SQL functions. Complex construction and search may be executed by a database extension or a data-local SI engine. SQL is the interface and expression medium; it need not be the sole implementation language.

## 13. Incremental maintenance and structural evolution

A new qualified observation can update a leaf and its ancestors when the existing partition rules remain applicable. For a numerical mean, retain count n and sum s; insertion of observed value x gives n' = n + 1 and s' = s + x. The updated mean is s'/n'. Feature-level observed counts must be maintained independently of total population count.

Deletion or correction requires the original contribution or an equivalent audit record. Minima and maxima cannot generally be repaired from the previous extrema alone after deletion; recomputation or richer state is required.

Distinguish three update classes:

| Update | Meaning |
|---|---|
| Summary update | Existing membership rules remain valid |
| Local reorganization | A subtree split, merge, or membership rule changes |
| Perspective revision | Feature definitions or comparison semantics change |

The latter two may require recomputation beyond a single path. A perspective revision should create a new compatible version rather than silently mix incompatible statistics.

Following CDE principles, structural changes should be represented as auditable deltas with validation, version publication and rollback boundaries. A novel residual is a trigger for investigation, not automatic authorization to mutate the experience structure. New branches must be evaluated against support, stability, counterexamples and downstream usefulness.

## 14. Mergeability and distributed computation

MapReduce motivates the question of whether local experience summaries can be combined into global experience without moving every source record. For a given CCC method, seek a state function F and merge operator M such that, for disjoint eligible populations A and B under the same perspective and snapshot semantics,

`F(A union B) = M(F(A), F(B))`.

For counts, sums, and extrema this is straightforward with appropriate empty-state handling. Means require weighted merging by observed counts, not an unweighted mean of local means. Exact quantiles, complex relational commonality, and learned partition rules may require richer state or renewed access to evidence.

Associativity and commutativity are desirable for parallel reduction, but do not follow merely from calling a computation CCC. Floating-point arithmetic may also introduce order-dependent rounding. Overlapping memberships require deduplication or explicit weighting.

Even if summaries are mergeable, independently constructed trees need not have compatible topology. Distributed tree construction requires shared split semantics or a reconciliation method. This distinction is important for future SIDC: scalable aggregation is not equivalent to scalable structural organization.

## 15. Complexity and operational boundaries

For a fixed binary partition tree of depth D, routing a fully observed object along a single decidable path costs O(D) predicate evaluations. Maintaining additive summaries along that path costs O(Dp) for p maintained features. These bounds exclude storage access, qualification, split discovery and structural reorganization.

Partial observations can require visiting many nodes; worst-case candidate search is linear in the number of visited nodes. Tree construction cost depends on split search and CCC method. An unbalanced tree can have depth proportional to population size. No logarithmic search or distributed scaling guarantee is asserted.

The system should measure node visits, evidence reads, bytes transferred, build time, update time and result quality. A tree that is inexpensive to query but expensive to maintain may be unsuitable for a rapidly changing domain.

## 16. Failure modes and safeguards

| Failure mode | Safeguard |
|---|---|
| Global summary hides local modes | Retain subtree CCC and compare multiple granularities |
| Small leaves appear overly certain | Minimum support and explicit uncertainty |
| Missing features bias routing | Observation-state-aware branching and coverage reporting |
| Historical selection bias | Eligibility and provenance checks; evaluate on held-out populations |
| Rare valid cases are discarded | Retain exceptions and source references |
| Correlated features dominate distance | Versioned metric design and sensitivity tests |
| Novel observation is forced into a familiar branch | Allow unresolved or novel candidate status |
| Structural update corrupts previous evidence | Versioned snapshots, validation and rollback |
| Aggregation leaks restricted information | Apply access policies to derived summaries and evidence |

In legal, geological and engineering settings, domain-specific qualification remains essential. Historical recurrence is not legal authority, proof of mineralization, or certification of engineering safety.

## 17. MVP validation and falsifiable hypotheses

The initial implementation should reproduce the numerical lab, including the partial observation and contradictory follow-up. It should expose global and local CCC, node membership, differentiating predicates, coverage, residual evidence, and a candidate next observation.

| Hypothesis | Experiment | Failure condition |
|---|---|---|
| H-T1: local CCC improves omission discovery | Hide known features in held-out observations; compare global-only and multi-granularity methods | No improvement at matched false-alert rate |
| H-T2: tree organization reduces search cost | Compare candidate recall and node/evidence reads against exhaustive search | Cost savings disappear at matched recall |
| H-T3: retained differences improve guidance | Ablate edge deltas and exception evidence | No improvement in next-observation utility |
| H-T4: incremental updates preserve semantics | Compare incremental results with full rebuild under fixed partition rules | Results differ beyond declared numerical tolerance |
| H-T5: common interfaces enable reuse | Run identical core API contracts on two domain adapters | Domain-specific changes are required in the core contracts |

Use chronological or group-aware splits where appropriate, fit normalization only on training data, and report uncertainty across repeated trials. Include KNN, clustering, case-based reasoning, global summaries, and conventional SQL aggregation as relevant baselines. Compare equivalent outputs and computational budgets. The synthetic example establishes arithmetic consistency only, not general superiority.

## 18. Relationship to growing method intelligence

Differential trees can organize more than historical observations. Once residuals and directions are independently represented, their own collections may support differential organization and CCC extraction. Repeated residual-to-direction mappings may become candidate methods, subject to qualification and counterexamples.

This provides a possible bridge to DGML-IFL, MET, IBMT and GRMI. It also connects to MSCWEA and CICWE through the distinction between metric encoding, structural commonality and retained long-tail differences. MES-SI offers a complementary multi-plane candidate discovery direction. These are research relationships, not claims of completed integration.

The immediate RDI responsibility is narrower: establish a useful and testable experience organization interface. SI-SQL exposes reusable primitives; SIDC may later abstract common computational contracts across RDI, MI-SESI and other applications.

## 19. Conclusion

Differential trees and multi-granularity CCC provide a proposed bridge from historical data to reusable experience. Their value lies in preserving commonality and difference together, allowing a new observation to be compared with experience at an appropriate granularity rather than against a single undifferentiated population.

The essential RDI loop is:

**Historical observations → differential organization → multi-granularity CCC → candidate localization → qualified residual → directional guidance → feedback and controlled evolution.**

The tree is not the final answer. It is an organized intelligence asset that can support repeated questions, retain unresolved evidence, and evolve under qualified feedback. Whether it improves accuracy, cost, and cross-domain reuse remains an empirical question for the RDI MVP.

## Related repository documents

- [RDI-001 — Overview](RDI-001-Residual-and-Directional-Intelligence-Overview.md)
- [RDI-002 — Historical Experience and Metric Observation Spaces](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [SPEC-003 — Differential Tree and CCC Interfaces](../specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md)
- [EX-001 — Minimal Metric Point and CCC Lab](../examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md)
- [EXT-004 — Distributed CCC and Mergeable Structural Computation](../extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md)

## Selected background references

These references provide established comparison concepts, not evidence that the proposed RDI mechanisms have been validated.

- Dean, J., & Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. *OSDI*.
- Gray, J., et al. (1997). Data Cube: A Relational Aggregation Operator Generalizing Group-By, Cross-Tab, and Sub-Totals. *Data Mining and Knowledge Discovery*, 1, 29–53.
- Breiman, L., Friedman, J. H., Olshen, R. A., & Stone, C. J. (1984). *Classification and Regression Trees*. Wadsworth.
- Aamodt, A., & Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications*, 7(1), 39–59.

---
*Research status: proposed architecture and reference algorithms. Implementation, benchmark results, and cross-domain qualification remain future work. Links to planned repository assets are intentionally included for release assembly.*
