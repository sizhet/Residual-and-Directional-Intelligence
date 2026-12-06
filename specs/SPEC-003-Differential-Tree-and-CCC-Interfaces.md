# SPEC-003 — Differential Tree and CCC Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative specification; implementation and conformance validation pending  
**Scope:** Structural organization, multi-granularity CCC, incremental maintenance and merge contracts

![Differential trees and multi-granularity CCC](../figures/Fig-003-Differential-Trees-and-Multi-Granularity-CCC.png)

## 1. Purpose and dependencies

This specification defines the structural computing boundary between historical experience and downstream localization, residual discovery, qualification and directional guidance. Differential trees organize meaningful differences; CCC objects express commonality at selected structural scopes. Neither replaces the underlying evidence.

Dependencies: [SPEC-001](SPEC-001-Metric-Observation-and-Experience-Schema.md), [SPEC-002](SPEC-002-Perspective-and-Metric-Definition-Interfaces.md), and [RDI-003](../papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md). Downstream contracts are SPEC-004 through SPEC-009. MUST, MUST NOT, SHOULD and MAY indicate requirements, prohibitions, recommendations and permitted options within this proposed specification, not claims of existing implementation.

## 2. Structural model and scope

A tree revision organizes a declared population of experience or metric-point revisions under a pinned Perspective, Metric Definition, Organizational Plane and construction method. A CCC is a scoped commonality object with an explicit computation method and evidence membership. It need not be a centroid, a single vector, or a universal rule. A CCC MAY contain intervals, categorical supports, relational constraints, sequence summaries or other typed structural expressions.

The initial profile is a rooted partition tree over numeric features. This is an implementation restriction, not a general definition of SI differential trees. Overlapping membership, multiple parents, relational partitions and cross-plane links require separately declared profiles. Cross-plane links MUST NOT silently change the partition semantics of the MVP tree.

Global, subtree and leaf CCC refer to structural scope, not confidence or applicability. A global CCC can be less useful than a local CCC for a particular task. A leaf CCC can remain uncertain even when it summarizes a single observation.

## 3. Identity and revision contracts

All references below are logical typed references, not prescribed serialization formats. A revision reference consists of a stable object identifier and an immutable revision identifier. UTN-compatible naming MAY be supplied through the registry. Every computation MUST pin its inputs and method versions. Mutable aliases such as `latest` MUST be resolved before execution.

| Object | Required fields |
|---|---|
| TreeRevision | tree_ref, perspective_ref, metric_ref, plane_ref, population_snapshot_ref, build_method_ref, root_node_ref, status |
| NodeRevision | node_ref, tree_ref, parent_ref (null for root), depth, membership_ref, split_ref (nullable), ccc_refs, support_count |
| LinkRevision | link_ref, tree_ref, parent_ref, child_ref, branch_predicate_ref, organizational_delta_ref |
| MembershipSnapshot | membership_ref, population_snapshot_ref, member_refs or reproducible selection, multiplicity_policy, content_digest |
| CCCRevision | ccc_ref, scope_node_ref, membership_ref, method_ref, perspective_ref, metric_ref, representation_type, payload, feature_support, provenance_ref, status |
| StructuralDelta | delta_ref, delta_kind, base_ref, proposed_ref, affected_refs, reason_refs, method_ref, validation_refs |

A new tree revision MAY reference unchanged immutable node content through a revision-local manifest. Logical node identities SHOULD be retained when their semantic scope remains stable; a changed scope MUST be explicitly recorded. IDs MUST NOT be treated as evidence of equivalence across revisions.

## 4. Membership and topology invariants

For the partition profile, the root membership equals the declared population. Every non-root node has exactly one parent. The graph MUST be acyclic and connected. Child memberships MUST be disjoint and their union MUST equal parent membership. A split MUST have at least two nonempty children. A leaf MUST have no outgoing partition links.

Membership counts refer to declared distinct member revisions unless an explicit multiplicity policy states otherwise. Repeated ingestion of the same revision MUST NOT silently increase support. Different observations of one subject MAY be distinct members; subject-level independence MUST NOT be inferred from record count.

A missing split feature MUST be routed by a declared missing-state policy, such as a separate unresolved branch, or the split MUST be declined. Unknown values MUST NOT be routed as zero. The root MAY be empty; an empty root MUST have no fabricated CCC values.

## 5. Organizational Delta and links

A link describes why a child scope differs from its parent. Its Organizational Delta MAY encode a split predicate, feature range restriction, change in commonality, support difference or a typed structural relation. It MUST identify the parent and child scopes and the method that produced the expression.

Three delta categories MUST remain distinguishable:

- ORGANIZATIONAL: difference between structural scopes within an organization.
- OBSERVATION_RESIDUAL: discrepancy between a current observation and a candidate experience expression (SPEC-005).
- EVOLUTION: proposed or committed change between structural revisions.

An organizational delta is not necessarily a numerical subtraction, a causal explanation or a lossless reconstruction of the child. If reconstruction is claimed, the representation and reconstruction algorithm MUST be specified and tested.

## 6. CCC payload and support

The numeric MVP profile stores per-feature sufficient statistics: observed count, sum, minimum and maximum; optional sum of squares; counts by observation state; and evidence membership references. Means are derived only when observed count is positive. OBSERVED_ABSENT is not automatically a numeric zero; any numeric encoding of absence requires the explicit semantics of SPEC-002.

For feature j, let V_j be the multiset of eligible observed numeric values. Define n_j = |V_j|, s_j = sum(V_j), and mean_j = s_j / n_j when n_j > 0. For n_j = 0, mean, minimum and maximum MUST be null with an explicit no-support status. State counts MUST remain available even when values are excluded from numeric summaries.

| CCC field | Meaning |
|---|---|
| representation_type | Registered payload schema, e.g. NUMERIC_SUMMARY_V1 |
| feature_support | Eligible counts and state counts per feature |
| scope_support | Membership count, distinct from feature support |
| payload | Typed commonality expression |
| applicability_ref | Declared context and restrictions, if available |
| provenance_ref | Reproducible membership, method and source lineage |
| status | EMPTY, COMPUTED, or FAILED for computation status |

COMPUTED MUST NOT be interpreted as qualified for a downstream task. Qualification is a separate result under SPEC-007. Marginal intervals MUST NOT be interpreted as a joint feasible region without a method that establishes that property.

## 7. Construction interface

```text
SI_BUILD_DIFF_TREE(population_snapshot_ref, perspective_ref,
                   metric_ref, plane_ref, build_method_ref,
                   parameters, execution_context) -> TreeBuildResult
```

Parameters SHOULD include split selection, stopping rules, missing routing, minimum support, maximum depth, deterministic tie-breaking and resource budget. A build MUST validate representation compatibility before partitioning. The result MUST contain the tree revision or an explicit failure, diagnostics, method version, resource usage and provenance. A budget-limited tree MAY be returned only with a declared partial-build status and complete coverage of its represented population.

Reference algorithm:

```text
build(S, depth):
    create node with membership S
    compute scoped CCC or explicit EMPTY result
    if stop(S, depth): return node
    choose admissible split using pinned method
    if no admissible split: return node
    partition S with declared missing policy
    verify disjointness, coverage and nonempty children
    for each child in deterministic order:
        build(child, depth + 1)
        record branch predicate and organizational delta
    return node
```

The MVP MAY use a fixed feature threshold. Adaptive split optimization is not required. Any data-dependent threshold MUST be derived from the declared training population, not held-out evaluation outcomes.

## 8. CCC computation interface

```text
SI_CCC(scope_ref, ccc_method_ref, parameters,
       execution_context) -> CCCResult
```

A scope reference MUST resolve to a reproducible membership snapshot or a node revision with such a snapshot. The operator MUST verify compatible Perspective and Metric revisions. The result MUST report per-feature support and computation status, including unsupported features. Cached results MAY be reused only when scope, representation, method, parameters and relevant evidence revisions match.

The same interface supports root, internal-node and leaf scopes. Multiple CCC methods MAY coexist at one node. Their payloads MUST NOT be merged or compared merely because they share a node identifier.

## 9. Localization support

The tree MUST expose node summaries, branch predicates, child references and evidence drill-down through authorized access. SPEC-004 defines the localization procedure; this specification does not introduce another core SI-SQL operator for traversal.

A partial query MAY be compatible with several branches. A missing feature MUST NOT alone justify exclusion. A subtree MAY be pruned as impossible only when a sound bound or constraint proves exclusion under the pinned comparison method. Heuristic pruning MUST be identified as approximate, with budget and recall limitations recorded.

CCC ranges MAY support lower bounds for compatible numeric distances. For a known query coordinate q_j and interval [l_j,u_j], the minimum coordinate discrepancy is max(l_j-q_j, 0, q_j-u_j). Combining these bounds requires compatible weighting, masks and denominator semantics; a bound derived with one comparison coverage MUST NOT be applied to a different coverage without proof.

## 10. Distributed computation and mergeability

A CCC method claiming exact mergeability MUST declare its summary state, merge operation, identity, compatibility conditions and finalization function. For disjoint compatible partitions, numeric summaries merge by adding counts and sums and taking extrema over nonempty inputs. The empty summary is the identity. These operations are associative and commutative in exact arithmetic; floating-point reproducibility requires a declared tolerance or deterministic reduction policy.

A mean MUST NOT be merged by averaging partition means without weighting by their observed counts. Quantiles, correlations, sequence relations and arbitrary structural CCC expressions MUST NOT be presumed mergeable from marginal summaries. A method MAY require richer sufficient statistics, boundary state, approximation bounds or access to source evidence.

Tree construction itself is not guaranteed mergeable merely because its CCC summaries are. Local partitions can induce incompatible splits. Exact distributed tree equivalence requires a separately specified global construction protocol. Approximate merging MUST report its limitations.

## 11. Incremental update and CDE contract

```text
SI_UPDATE_TREE(base_tree_ref, change_set_ref, update_method_ref,
               parameters, execution_context) -> TreeUpdateResult
```

A change set identifies additions, removals or superseding revisions against a pinned population snapshot. The operator MUST reject incompatible representation changes unless a declared migration is performed. It MUST return a proposed revision, affected scopes, evolution delta, validation report and provenance; it MUST NOT silently activate the proposal.

For a fixed partition, an insertion can update the affected leaf and ancestors. Deleting a value that supplied an extremum may require recomputation or a supporting index. Changing split predicates may require repartitioning an entire subtree. A new Metric revision may require full re-encoding and rebuilding. Locality is an optimization opportunity, not a guaranteed complexity bound.

Activation MUST check the expected base revision, topology, membership, CCC consistency and applicable qualification requirements. Failed validation MUST preserve the active revision. Rollback MUST restore a prior compatible manifest or create an explicit compensating revision. Historical evidence and previously issued results MUST remain traceable. Concurrent writers MUST NOT silently overwrite one another.

## 12. Synthetic conformance fixture

Use a fixed numeric Perspective with unit weights and identity encoding. Historical points are:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

Split on A < 5 versus A >= 5. The expected CCCs are:

| Scope | n | A mean | B mean | C mean | C range |
|---|---:|---:|---:|---:|---|
| Root | 6 | 16/3 | 16/3 | 16/3 | [2,9] |
| Left | 3 | 7/3 | 10/3 | 25/3 | [8,9] |
| Right | 3 | 25/3 | 22/3 | 7/3 | [2,3] |

For query (2,3,UNKNOWN), the left scope is compatible with the observed coordinates. The missing C coordinate remains unknown; its local range is a conditional expectation, not a measurement. A subsequent C=1 produces a discrepancy requiring qualification and investigation, not automatic branching.

Insert h7=(2,3,7) under the fixed split. Left C count becomes 4, sum 32, mean 8 and range [7,9]. Root C count becomes 7, sum 39, mean 39/7 and range [2,9]. Right CCC content remains unchanged. Removing h7 restores the original numeric summaries, but the update history remains distinct. This fixture is synthetic and does not demonstrate empirical predictive accuracy.

## 13. Logical SQL storage profile

The following illustrative DDL uses generic SQL types. Registry and evidence tables are supplied by SPEC-001 and SPEC-002; physical foreign keys and transaction syntax are adapter responsibilities.

```sql
CREATE TABLE si_tree_revision (
  tree_revision_id VARCHAR(128) PRIMARY KEY,
  tree_id VARCHAR(128) NOT NULL,
  perspective_revision_id VARCHAR(128) NOT NULL,
  metric_revision_id VARCHAR(128) NOT NULL,
  plane_revision_id VARCHAR(128) NOT NULL,
  population_snapshot_id VARCHAR(128) NOT NULL,
  build_method_revision_id VARCHAR(128) NOT NULL,
  root_node_id VARCHAR(128) NOT NULL,
  status VARCHAR(32) NOT NULL
);
CREATE TABLE si_tree_node (
  tree_revision_id VARCHAR(128) NOT NULL,
  node_id VARCHAR(128) NOT NULL,
  parent_node_id VARCHAR(128),
  membership_snapshot_id VARCHAR(128) NOT NULL,
  support_count BIGINT NOT NULL CHECK (support_count >= 0),
  PRIMARY KEY (tree_revision_id, node_id),
  FOREIGN KEY (tree_revision_id) REFERENCES si_tree_revision(tree_revision_id),
  FOREIGN KEY (tree_revision_id, parent_node_id)
    REFERENCES si_tree_node(tree_revision_id, node_id)
);
CREATE TABLE si_ccc_feature_summary (
  ccc_revision_id VARCHAR(128) NOT NULL,
  feature_id VARCHAR(128) NOT NULL,
  observed_count BIGINT NOT NULL CHECK (observed_count >= 0),
  observed_sum DOUBLE PRECISION,
  observed_min DOUBLE PRECISION,
  observed_max DOUBLE PRECISION,
  PRIMARY KEY (ccc_revision_id, feature_id)
);
```

This excerpt is not a complete persistence schema: CCC headers, links, state counts, membership, provenance and revision manifests are required logical objects. A database adapter MUST enforce the topology and snapshot invariants not expressible by these DDL constraints alone. SQL views MAY expose summaries without copying raw evidence. Physical execution MAY use SQL aggregation, an extension or an external SI worker with authorized evidence access.

## 14. Execution, diagnostics and resource contracts

Every operator MUST report success, partial completion or failure separately from domain qualification. Suggested diagnostic codes include INCOMPATIBLE_REPRESENTATION, INVALID_PARTITION, EMPTY_SCOPE, UNSUPPORTED_CCC_METHOD, STALE_BASE_REVISION, BUDGET_EXHAUSTED and ACCESS_DENIED. SPEC-008 and SPEC-009 will unify the result envelope and execution contracts; names here are provisional.

For N records, d numeric features and depth H, a straightforward fixed-split implementation can compute summaries and route records in O(Nd(H+1)) time, excluding split selection, storage I/O and indexing. A full rebuild or adaptive split search can cost more. An insertion under fixed splits may touch O(H+1) nodes, but evidence retrieval, concurrency and validation can dominate. Implementations SHOULD report wall time, bytes read and transferred, nodes visited, peak memory and update scope. No scaling advantage is assumed.

Access controls MUST apply to membership and drill-down as well as aggregate outputs. Small groups and repeated queries may disclose sensitive evidence; domain policy SHOULD restrict such outputs where appropriate. Provenance references do not grant access rights.

## 15. Conformance tests

All tests below are proposed acceptance tests, not executed results.

| ID | Test | Required outcome |
|---|---|---|
| DT-01 | Build six-point fixture | Root and two children with correct membership |
| DT-02 | Verify topology | Reject cycles, orphan nodes and invalid parent references |
| DT-03 | Overlap or omit a member | Reject partition revision |
| DT-04 | Duplicate ingestion | Respect declared multiplicity policy |
| DT-05 | Missing split feature | Apply explicit unresolved policy or decline split |
| DT-06 | Empty population | Empty root; no invented means |
| CCC-01 | Compute fixture summaries | Match section 12 within declared tolerance |
| CCC-02 | All feature values unknown | Zero observed support and null statistics |
| CCC-03 | Observed absence | Preserve state; no implicit numeric zero |
| CCC-04 | Unequal partition sizes | Weighted mean matches direct computation |
| CCC-05 | Merge incompatible revisions | Reject or require explicit migration |
| CCC-06 | Unsupported merge method | No claim of exact mergeability |
| LOC-01 | Query missing split coordinate | Preserve feasible branches absent sound exclusion |
| UP-01 | Insert h7 | Match expected left and root summaries |
| UP-02 | Remove h7 | Restore summaries and preserve revision history |
| UP-03 | Stale concurrent update | Reject activation or explicitly rebase and revalidate |
| UP-04 | Failed validation | Active manifest unchanged |
| PROV-01 | Reproduce a CCC | Resolve pinned scope, method and evidence lineage |
| SEC-01 | Unauthorized drill-down | Deny access without leaking restricted records |
| BUD-01 | Exhaust build budget | Explicit partial status or failure; no silent truncation |

## 16. MVP acceptance and evaluation

MVP-0 requires a reproducible partition tree, numeric CCCs at all scopes, state-aware support, and successful fixture tests. MVP-1 requires the three core logical operators above through the SI-SQL interface, a persistent revision manifest, evidence-local execution instrumentation and reversible updates. MVP-2 requires the same operator contracts to work through at least two domain adapters without redefining their semantics. Multi-plane coordination and autonomous method growth belong to later stages.

Compare against direct flat aggregation, exhaustive candidate search and full rebuild. Measure numerical agreement, candidate recall, evidence coverage, update latency, bytes moved and reproducibility. Compare equivalent workloads and report approximation and preprocessing costs. Failure to improve performance is a research result, not a reason to suppress a baseline.

## 17. Open residuals and extension boundaries

Open questions include relational and sequence CCC payloads, overlapping organizations, cross-plane correspondence, optimal split selection, distributed tree construction, uncertainty-aware commonality, privacy-preserving summaries and residual-driven branching. Each extension MUST declare its own semantics and compatibility with the numeric MVP profile.

A structural discrepancy MAY motivate a candidate branch, a revised CCC method or a new Perspective. It MUST NOT automatically authorize any of these changes. Evidence qualification and method validation remain separate responsibilities. The system SHOULD preserve rejected proposals and unresolved residuals for later investigation.

## 18. Related specifications and research

- [RDI-003 — Differential Trees and Multi-Granularity CCC](../papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [RDI-010 — MapReduce and Structural Computing Primitives](../papers/RDI-010-MapReduce-and-Structural-Computing-Primitives.md)
- [RDI-013 — Residual-Driven Experience and Method Evolution](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md)
- [SPEC-004 — Localization and Candidate CCC Interfaces](SPEC-004-Localization-and-Candidate-CCC-Interfaces.md)
- [SPEC-007 — Two-Ways CCC and Qualification Interfaces](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](SPEC-008-SI-SQL-API-Core-Specification.md)
- [EX-001 — Minimal Metric Point and CCC Lab](../examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md)
- [EXT-004 — Distributed CCC and Mergeable Structural Computation](../extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md)

**Engineering principle:** Organize differences, compute commonality at qualified scopes, preserve evidence, and evolve structures through validated deltas.

*Release note:* This document specifies proposed contracts. No database, implementation language or distributed engine is selected. Linked downstream assets and the figure are planned repository components; their existence and consistency must be checked during release assembly.
