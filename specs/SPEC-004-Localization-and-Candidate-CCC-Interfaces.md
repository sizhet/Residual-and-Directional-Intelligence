# SPEC-004 — Localization and Candidate CCC Interfaces

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed normative MVP specification; implementation and conformance testing pending  
**Dependencies:** [SPEC-001](SPEC-001-Metric-Observation-and-Experience-Schema.md), [SPEC-002](SPEC-002-Perspective-and-Metric-Definition-Interfaces.md), [SPEC-003](SPEC-003-Differential-Tree-and-CCC-Interfaces.md)

## 1. Purpose and scope

This specification defines the logical contract for locating historical experience structures from complete or partial observations. Its primary output is a set of candidate CCC references, accompanied by comparison evidence, coverage, search limitations and unresolved questions. Localization is not itself authorization to apply an experience or execute an action.

The reference profile uses versioned numerical metric points and partition-based differential trees. Alternative indexes, symbolic representations and organizational planes MAY implement the same logical contract without adopting the reference algorithm.

The words MUST, MUST NOT, SHOULD and MAY express requirements of this proposed specification, not claims of existing implementation compliance.

![Partial observation and two-phase localization](../figures/Fig-004-Partial-Observation-and-Two-Phase-Localization.png)

## 2. Architectural boundaries

| Stage | Responsibility | Output |
|---|---|---|
| Metric encoding | Represent observation under pinned semantics | MetricPointRevision |
| Phase I localization | Discover plausible structural scopes at bounded cost | Coarse candidates and search trace |
| Phase II localization | Compare candidate structures against accessible evidence | Refined CandidateCCC records |
| Qualification | Test applicability, constraints and counterexamples | Qualification records |
| Residual discovery | Express unresolved structural differences | Residual objects |
| Direction generation | Propose observation or solution actions | Direction objects |

Phase II MAY invoke qualification services, but MUST preserve their results separately from similarity scores. An inverse CCC result is a candidate explanation, not proof of a unique cause.

## 3. Localization request contract

The following logical fields are required unless marked optional. Identifiers resolve to immutable revisions within the requested snapshot.

| Field | Meaning |
|---|---|
| request_id | Unique request identifier |
| observation_revision_id | Source observation |
| metric_point_revision_id | Encoded query point |
| perspective_revision_id | Selected perspective |
| metric_definition_revision_id | Comparison semantics |
| tree_revision_ids | Eligible organizational scopes |
| evidence_snapshot_id | Consistent evidence snapshot |
| search_policy_revision_id | Search, ranking and retention rules |
| budget | Limits on nodes, comparisons, elapsed time or I/O |
| qualification_policy_revision_id | Optional downstream qualification policy |
| task_context_ref | Optional goal and applicability constraints |

The caller MUST provide an authorized execution context. The engine MUST validate compatibility of revisions before searching. Incompatible metric spaces MUST NOT be silently compared; an explicitly qualified bridge under SPEC-002 is required.

## 4. Observation-state semantics

The five states defined in SPEC-001 are preserved throughout localization: OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN and NOT_APPLICABLE.

Only comparable, valid observed values contribute to numerical distance. OBSERVED_ABSENT MAY participate through an explicitly defined categorical or binary encoding. It MUST NOT be silently converted to numerical zero. MISSING and UNKNOWN do not contribute fabricated values. NOT_APPLICABLE is excluded according to the declared applicability policy.

Missing split features MUST NOT force a query into an arbitrary child. The engine MUST consider every compatible branch or explicitly report that a branch was not explored. An observation with no comparable features has undefined distance, not zero distance.

## 5. Comparison contract

For the numerical reference profile, let E be the eligible feature set under the pinned applicability policy, and J the subset with comparable values in both operands. Let w_i be fixed positive weights and delta_i the normalized feature difference.

```
coverage = sum(w_i for i in J) / sum(w_i for i in E)
distance = sqrt(sum(w_i * delta_i^2 for i in J) / sum(w_i for i in J))
```

If E is empty, coverage is undefined. If J is empty, distance is undefined. The result MUST identify E, J, excluded features and exclusion reasons. The exact distance policy MUST be pinned to SPEC-002 semantics; alternative functions require distinct policy revisions.

Masked distance is a comparison on a selected projection. Distances with different masks are not automatically comparable, and the function need not satisfy metric axioms across varying masks. Coverage is not a probability of correctness. Ranking MUST NOT treat low-coverage similarity as equivalent to high-coverage similarity without a declared policy.

## 6. Phase I — Coarse candidate discovery

Phase I searches eligible tree revisions using structural predicates, indexes, summaries or other low-cost mechanisms. It MUST retain candidate scope references and record the reasons for expansion, pruning and budget termination.

A partition-tree implementation SHOULD evaluate known split predicates and expand compatible branches. It MAY prioritize promising branches without claiming that unvisited branches are impossible. Internal nodes MAY be returned as candidates when their granularity is useful or descendant evidence is insufficient.

### 6.1 Safe pruning

Pruning is exact only when the engine can demonstrate that the excluded scope cannot satisfy the declared search objective. For a fixed query mask J, complete candidate values on J, and an enclosing interval [l_i,u_i] for every candidate member, define b_i as the distance from query value q_i to that interval (zero inside it). A lower bound on member distance is:

```
LB = sqrt(sum(w_i * b_i^2 for i in J) / sum(w_i for i in J))
```

All values and bounds MUST use the same normalized coordinate system. This bound applies to the stated member-distance objective, not arbitrary CCC scores or qualification outcomes. With variable candidate masks, incomplete bounds or changed denominators, it MUST NOT be reused without a new proof. Exact top-k pruning requires a valid incumbent threshold and tie handling. Heuristic pruning MUST be labeled approximate.

## 7. Phase II — Evidence-local refinement

For each retained scope, the engine resolves the CCC revision and permitted evidence references, compares the query against its declared representation, and records support, conflicts, missing comparisons and applicability limitations. It MAY refine into child scopes or revisit a parent when the selected granularity is unsuitable.

The comparison target MUST be explicit: member, representative, interval, constraint set or other CCC representation. A CCC is not necessarily a centroid. Distance to an interval MUST NOT be presented as distance to every member. Evidence supporting one feature MUST NOT be represented as support for unrelated features.

Phase II SHOULD expose unresolved distinctions between plausible candidates to downstream active observation. A low score or lack of accessible evidence alone MUST NOT be interpreted as a verified contradiction.

## 8. CandidateCCC contract

| Field | Requirement |
|---|---|
| candidate_id | Unique within result |
| ccc_revision_id, node_revision_id, tree_revision_id | Pinned structural references |
| perspective_revision_id, metric_definition_revision_id | Pinned semantics |
| granularity | Root, subtree, leaf or declared alternative |
| comparison_target | Explicit representation being compared |
| distance, coverage | Nullable values with defined semantics |
| compared_features, excluded_features | Feature masks and reasons |
| support_refs, conflict_refs | Authorized evidence references |
| unresolved_features | Missing or ambiguous distinctions |
| discovery_reason | Search path and selection rationale |
| rank | Optional deterministic ordering under policy |
| qualification_ref | Optional separate qualification result |
| limitations | Approximation, access or applicability limits |

A candidate MUST NOT be labeled qualified solely because it was returned or ranked first. Parent and child candidates MAY coexist; shared membership MUST be exposed to prevent double counting. Candidate identifiers MUST NOT replace underlying immutable structural references.

## 9. Result envelope and search completeness

The result contains request_id, snapshot_id, policy revisions, candidates, search trace, resource counters, termination reason and completeness declaration. The following proposed localization-specific outcomes are independent of qualification states:

| Outcome | Meaning |
|---|---|
| COMPLETE | Declared search objective completed under its stated exactness contract |
| PARTIAL | Budget, access or approximate search prevents a completeness guarantee |
| NO_CANDIDATE | Completed eligible search found no candidate satisfying policy |
| INSUFFICIENT_COMPARISON | Available evidence cannot support the required comparison |
| INVALID_REQUEST | Invalid input or incompatible revisions |
| FAILED | Execution failure; no successful completion claim |

An empty partial result MUST NOT be labeled NO_CANDIDATE. COMPLETE does not imply complete knowledge of the world. The envelope SHOULD identify whether completeness concerns all eligible scopes, threshold retrieval or exact top-k. Transport-level errors and authorization failures follow SPEC-009; protected evidence MUST NOT be leaked through diagnostic messages.

## 10. Ranking and retention

The reference policy uses minimum coverage, ascending distance, then stable structural identifiers as deterministic tie breakers. Coverage thresholds, granularity preferences and candidate limits MUST be explicit. Candidates below the coverage threshold MAY be retained separately as unresolved candidates for active observation.

Ranking is a retrieval policy, not a qualification rule. A candidate limit MUST NOT hide search truncation. If the caller requests ties at the cutoff, the engine MUST return them or report truncation. Distances across perspectives MUST remain separate unless a qualified bridge defines comparison semantics.

## 11. Logical SI-SQL interface

The following signatures are logical pseudocode, not executable SQL or a database-specific ABI. SPEC-008 will consolidate the public operator contracts.

```text
SI_LOCALIZE(LocalizationRequest) -> LocalizationResult
SI_DISTANCE(ComparisonRequest) -> ComparisonResult
SI_CCC(CCCRequest) -> CCCResult
SI_QUALIFY(QualificationRequest) -> QualificationResult
SI_EXPLAIN(TraceReference) -> ExplanationResult
```

SI_LOCALIZE MUST support both phases under one logical operation. A backend MAY expose internal phase-specific functions without expanding the core public vocabulary. SI_DISTANCE and SI_CCC retain their existing responsibilities. SI_QUALIFY is governed by SPEC-007; SI_EXPLAIN MUST report recorded evidence and decisions rather than inventing explanations.

## 12. Reference algorithm

```text
localize(request):
    validate revisions, access, policy and budget
    pin snapshot
    frontier = eligible roots
    candidates = []
    while frontier not empty and budget permits:
        scope = choose(frontier, policy)
        if proven_excluded(scope, request):
            record proof and continue
        if scope eligible for refinement:
            retain scope reference
        expand compatible children under policy
    for scope in retained scopes while budget permits:
        resolve CCC and authorized evidence
        compare using declared target and feature mask
        record support, conflicts and unresolved features
        append candidate
    rank and retain according to policy
    determine completeness from all omitted work
    return envelope with candidates and trace
```

A backend MUST account for both phases in resource limits. If exact search depends on refined incumbent scores, refinement MAY be interleaved with discovery. No fixed linear physical execution order is required.

## 13. Worked numerical example

Use the synthetic historical observations shared by RDI-001 and RDI-003:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

For illustration use identity normalization and equal weights. The tree partitions at A=5. Left CCC ranges are A=[2,3], B=[3,4], C=[8,9]; right ranges are A=[8,9], B=[7,8], C=[2,3]. The query is (2,3,UNKNOWN). All three features are eligible, two comparable; coverage is 2/3.

For the interval-distance objective, the left distance is zero and the right distance is sqrt((6^2+4^2)/2)=sqrt(26), approximately 5.099. Zero means the observed coordinates fall within the left intervals, not that the complete observation is known. The left scope is preferred. A right-scope exclusion is valid only under a declared threshold or proven search objective; it is not a universal applicability rejection.

For a second query (UNKNOWN,5,UNKNOWN), both scopes have interval distance 1 or 2 respectively (left: 1; right: 2), with coverage 1/3. If the minimum coverage is 2/3, neither qualifies for ordinary ranking. Both MAY be retained as unresolved candidates. Observing A or C could help distinguish the scopes. Choosing which to observe requires cost, feasibility and qualification information, not distance alone.

If C=8 is subsequently observed for the first query, the left interval remains consistent. If C=1 is observed, the left interval distance becomes sqrt(49/3), approximately 4.041. This is a deviation to investigate, not automatic evidence of a new CCC branch. The original observation revision and result MUST remain reproducible.

## 14. In-situ execution and persistence

An implementation SHOULD perform filtering and comparison near authorized evidence where practical. SQL views MAY express eligible evidence and perspective-local features. Physical pushdown is optional and MUST preserve logical semantics.

A minimal persistence model includes localization_run(request_id, snapshot_id, policy_revision_id, outcome), localization_candidate(request_id, candidate_id, ccc_revision_id, distance, coverage), and localization_trace(request_id, sequence_no, operation, scope_ref, reason_ref). Composite keys and revision foreign keys SHOULD prevent ambiguous references. Null distance MUST be distinguished from zero. Access control applies to trace records as well as source evidence.

## 15. Incremental and multi-plane localization

New observation revisions MAY reuse prior search traces as hints, but MUST revalidate assumptions affected by changed features, evidence or tree revisions. Cached results require keys including observation, metric, perspective, tree, snapshot, policy and authorization scope.

Multiple planes MAY be searched independently and their candidates linked by shared evidence identifiers. Cross-plane coordination MUST preserve local scores and avoid counting duplicated evidence as independent support. Dynamic plane generation is outside the initial MVP.

## 16. Failure handling and governance

The engine MUST distinguish missing data, incompatible semantics, exhausted budget, inaccessible evidence and execution failure. It MUST NOT fabricate evidence or expose protected membership through counts or traces. Search MUST be read-only with respect to active experience structures; proposed evolution is a separate governed operation. An LLM caller MAY propose search parameters but cannot bypass policy, access control or qualification.

## 17. Conformance tests

These tests are proposed acceptance fixtures; they have not been executed.

| ID | Test | Expected result |
|---|---|---|
| LOC-01 | Compatible pinned revisions | Request accepted |
| LOC-02 | Incompatible metric revision | Invalid request or qualified bridge required |
| LOC-03 | Missing split feature | Compatible branches explored or omission reported |
| LOC-04 | Unknown value | No zero imputation |
| LOC-05 | Observed absence | Declared encoding only |
| LOC-06 | Empty comparable mask | Undefined distance |
| LOC-07 | Empty eligible mask | Undefined coverage |
| LOC-08 | First numerical fixture | Left distance 0, right sqrt(26), coverage 2/3 |
| LOC-09 | Second numerical fixture | Low coverage retained separately under stated policy |
| LOC-10 | Valid fixed-mask interval bound | No false exclusion against exhaustive baseline |
| LOC-11 | Variable-mask bound without proof | Exact pruning prohibited |
| LOC-12 | Budget exhaustion | PARTIAL with termination reason |
| LOC-13 | Empty partial search | Not NO_CANDIDATE |
| LOC-14 | Equal ranking scores | Stable tie handling |
| LOC-15 | Parent and child retained | Shared membership identified |
| LOC-16 | Similar candidate | No automatic qualification |
| LOC-17 | Unauthorized evidence | No disclosure in result or trace |
| LOC-18 | New observation revision | Prior result preserved; affected assumptions revalidated |
| LOC-19 | Cross-plane duplicate evidence | No independent-support double counting |
| LOC-20 | Identical pinned inputs and deterministic policy | Equivalent logical results within declared numerical tolerance |

## 18. MVP acceptance and open research

MVP-0 MUST demonstrate the numerical fixtures, partial-observation handling and exact-search comparison against exhaustive retrieval. MVP-1 SHOULD implement the logical SI_LOCALIZE contract with evidence-local execution and record latency, visited nodes, evidence reads and candidate recall relative to a declared baseline. MVP-2 SHOULD demonstrate reuse in at least two domains without changing core observation-state semantics. Multi-plane active observation and adaptive search-method learning remain advanced research stages.

Open questions include safe bounds for variable masks and nonnumerical CCCs, candidate diversity policies, learned granularity selection, distributed search completeness and residual-driven search-method evolution. No performance or generality claim is established by this specification alone.

**Core principle:** Localize with known evidence, preserve unresolved alternatives, declare search limitations, and qualify experience before guidance.

## Related documents

- [RDI-004 — Partial Observations and Two-Phase Localization](../papers/RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [SPEC-005 — Structural Residual Object and Interfaces](SPEC-005-Structural-Residual-Object-and-Interfaces.md)
- [SPEC-007 — Two-Ways CCC and Qualification Interfaces](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-002 — Missing Observation and Residual Discovery Lab](../examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md)

Relative links identify planned repository assets and are subject to release integration checks.
