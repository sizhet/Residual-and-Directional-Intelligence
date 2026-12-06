# SPEC-008 — SI-SQL API Core Specification

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0 · Draft normative specification  
**Status:** Proposed interfaces; implementation and conformance validation pending

![SI-SQL and in-situ hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## 1. Purpose and scope

SI-SQL is a proposed executable method vocabulary for structural computing over historical experience, observations, and derived intelligence structures. It connects relational data access with metric encoding, differential organization, CCC computation, localization, residual discovery, qualification and directional guidance. It is an interface family, not a new SQL dialect or a claim that every structural algorithm can be expressed efficiently in relational algebra.

This specification consolidates SPEC-001 through SPEC-007. SPEC-009 governs provenance and execution contracts; SPEC-010 governs MVP acceptance. RDI-010 through RDI-014 provide the research rationale. MUST, SHOULD and MAY denote requirements, recommendations and options within this proposed profile, not claims of implemented capabilities.

## 2. Architectural separation

| Layer | Responsibility |
|---|---|
| SQL interface | Typed requests, relational projections, parameter binding, query composition and access control integration |
| SI computing engine | Structural algorithms, candidate search, CCC evaluation, residual and qualification policies |
| Storage | Historical observations, evidence, immutable structural revisions, indexes and execution records |
| Calling controller | Method selection, budgets, dependencies, authorization and feedback; optionally assisted by an LLM |

An implementation MAY use database functions, table-valued functions, a service adapter, or a combination. The logical contracts below MUST remain invariant across adapters. Physical placement is independent of logical semantics. A SQL wrapper does not establish data locality, distributed execution, or scalability.

## 3. Common request and result contracts

All references MUST identify immutable revisions, including tenant or access scope where applicable. Mutable aliases MUST be resolved once and recorded before computation. Every call takes an execution context `ctx` containing:

```yaml
request_id: unique-request-id
principal_ref: authenticated-principal
snapshot_ref: pinned-data-snapshot
policy_ref: pinned-execution-policy
budget:
  max_nodes: 1000
  max_evidence_rows: 10000
  deadline_ms: 5000
  max_output_rows: 100
seed: null
trace_level: summary
```

The numbers are illustrative, not universal defaults. The server MUST enforce limits independently of caller assertions. A seed is required when a stochastic algorithm supports reproducible replay. Context MUST NOT grant permissions by itself.

Every operator returns a logical `ResultEnvelope<T>`:

```yaml
request_id: unique-request-id
operator: SI_LOCALIZE
operator_revision: v0.1.0
execution_status: OK
completeness: PARTIAL
payload_ref: immutable-result-reference
provenance_ref: execution-trace-reference
input_revision_refs: []
warnings: []
resource_usage: {}
continuation_ref: null
```

Execution status is `OK`, `INVALID_REQUEST`, `DENIED`, `FAILED`, or `CANCELLED`. Completeness is `COMPLETE`, `PARTIAL`, or `NOT_APPLICABLE`. Operator-specific semantic outcomes remain in the payload. For example, `OK` does not imply `QUALIFIED`; `PARTIAL` does not imply `NO_CANDIDATE`. A denied request MUST NOT expose protected evidence through counts or diagnostics. A continuation MUST bind the original snapshot, scope, policy and algorithm revision and be reauthorized on use.

## 4. Core operator registry

The following thirteen logical operators form the v0.1.0 core. Argument names are descriptive; SQL types and physical return mechanisms are adapter-specific. Every signature ends with `ctx`. All policy and scope arguments are typed references or validated records, never unrestricted executable text.

| Operator and logical arguments | Payload | Semantic obligation |
|---|---|---|
| `SI_METRIC_ENCODE(observation_ref, perspective_ref, metric_ref, ctx)` | MetricPointRevision | Preserve feature states, units, lineage and normalization revision |
| `SI_DISTANCE(left_point_ref, right_point_ref, metric_ref, ctx)` | DistanceResult | Report comparable mask, distance validity and coverage |
| `SI_BUILD_DIFF_TREE(experience_scope, perspective_ref, metric_ref, build_policy_ref, ctx)` | TreeBuildResult | Return proposed tree revision and membership trace |
| `SI_UPDATE_TREE(tree_ref, change_set_ref, update_policy_ref, ctx)` | EvolutionProposal | Return reversible delta proposal; no automatic activation |
| `SI_CCC(tree_ref, node_scope, ccc_policy_ref, ctx)` | CCCRevision set | Preserve scope, support, constraints and evidence dependencies |
| `SI_INVERSE_CCC(ccc_ref, target_constraints, known_conditions, inverse_policy_ref, ctx)` | InverseResult | Return candidate conditions, alternatives and search completeness |
| `SI_LOCALIZE(point_ref, tree_ref, localization_policy_ref, ctx)` | LocalizationResult | Retain candidate CCCs, coverage and search trace |
| `SI_RESIDUAL(observation_ref, reference_scope, comparison_policy_ref, ctx)` | ResidualResult | Return typed residuals, evidence and unresolved attribution |
| `SI_QUALIFY(target_ref, intended_use, evidence_scope, qualification_policy_ref, ctx)` | QualificationResult | Return use-specific outcome and counterevidence |
| `SI_NEXT_OBSERVATION(residual_scope, candidate_scope, direction_policy_ref, ctx)` | DirectionRevision set | Propose observation directions only |
| `SI_NEXT_ACTION(residual_scope, candidate_scope, direction_policy_ref, ctx)` | DirectionRevision set | Propose solution, re-localization or evolution directions only |
| `SI_COMPARE_PERSPECTIVES(left_perspective_ref, right_perspective_ref, observation_scope, bridge_ref, ctx)` | PerspectiveComparison | Compare only explicitly bridged semantics |
| `SI_EXPLAIN(target_ref, explanation_scope, ctx)` | ExplanationResult | Return grounded rationale and accessible trace references |

Forward CCC evaluation is a logical mode of CCC computation/evaluation, exposed through `SI_CCC` with an explicitly typed evaluation scope referencing an existing CCC and conditions, or invoked internally by `SI_QUALIFY`. In this mode the payload is a ForwardResult rather than a new CCCRevision. Adapters MUST discriminate these modes and reject ambiguous requests. This avoids silently introducing a fourteenth core operator. Registry administration, action authorization, execution, feedback ingestion and revision activation are control-plane services, not additional core operators.

## 5. Metric encoding and comparison

`SI_METRIC_ENCODE` MUST retain the distinction between OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN and NOT_APPLICABLE. An observed absence is comparable only when the feature definition provides its semantics. Missing or unknown values MUST NOT be silently imputed as zero. Imputation, if enabled, is a separate derived representation with provenance.

For the numeric reference profile, let E be eligible features, J the jointly comparable subset, and positive weights w be pinned by the metric revision. Distance is `sqrt(sum_J(w_i*(x_i-y_i)^2)/sum_J(w_i))`; coverage is `sum_J(w_i)/sum_E(w_i)`. Empty J produces undefined distance; empty E produces undefined coverage. Required-feature and coverage policies can declare comparison insufficient even when a numeric distance exists. Pair-dependent masks generally do not define a metric satisfying the triangle inequality. Index pruning MUST use a bound proven valid for the actual objective and mask policy.

## 6. Structural organization and CCC

Tree construction MUST identify the input population, partition policy, membership semantics and stopping criteria. The initial profile is a partition tree; overlapping or graph-based organizations require separate declared semantics. A tree build or update creates a candidate revision, never a silently active replacement. An update proposal includes base revision, changed memberships, affected nodes, dependent CCCs, validation requirements and rollback reference.

CCC computation MUST distinguish global, subtree and leaf scopes. A CCC may express intervals, constraints, distributions or other commonality structures; it is not necessarily a centroid. The result MUST report support, eligible population, exclusions and evidence references. Aggregation across partitions is allowed only under a declared merge contract. For example, count and sum can be merged across disjoint populations with compatible feature semantics; arbitrary medians, learned rules and tree topologies cannot be merged by averaging local outputs.

## 7. Localization and inverse evaluation

Localization has two logical phases: coarse candidate discovery and evidence-local refinement. The result MUST record candidate granularity, distance or other comparison score, coverage, supporting and conflicting evidence, unresolved features and completeness. Exact and approximate search modes MUST be distinguished. Top-k truncation MUST be reported; a complete top-k search does not imply enumeration of all admissible candidates.

Inverse CCC returns a set of candidate condition assignments or constraints, not a causal explanation. It MUST preserve alternatives, shared variables and unresolved conditions. A no-solution result requires complete search over the declared finite or otherwise decidable scope. Boolean composition of CCCs is an optional extension; UNKNOWN MUST NOT be collapsed into FALSE. Forward expectations MUST be distinguished from observed evidence.

## 8. Residual and qualification semantics

Residual discovery supports MISSING, DEVIATION, CONTRADICTION, SEQUENCE, COVERAGE and NOVELTY. Categories may overlap; evidence MUST NOT be counted repeatedly as independent support. Residual magnitude is not necessarily significance. Attribution may concern observation, experience structure, representation, joint causes or remain unresolved. No causal claim follows from comparison alone.

Qualification targets include CCC/experience, residual interpretation, direction, rule, method/calling path and evolution proposal. The canonical qualification outcomes are QUALIFIED, CONDITIONALLY_QUALIFIED, INSUFFICIENT_EVIDENCE, DISQUALIFIED and CONFLICTED. Each result binds intended use, policy, evidence snapshot, limitations and counterevidence. If an earlier direction-specific profile uses a different status vocabulary, an adapter MUST publish a lossless mapping or preserve the original outcome alongside the canonical one; ambiguous mappings MUST NOT promote qualification.

## 9. Direction and explanation

Direction families are OBSERVE, ACT, RE_LOCALIZE and EVOLVE. The observation operator returns OBSERVE proposals; the action operator returns ACT, RE_LOCALIZE or EVOLVE proposals. Each proposal carries target, preconditions, expected benefit or information gain when estimable, cost, uncertainty, evidence and required authorization. Ranking MUST disclose its policy and missing inputs; invented probabilities are prohibited. A proposal is not an executed action.

`SI_EXPLAIN` returns structured evidence links, applied policies, relevant comparison results, decision reasons and limitations. It MUST distinguish computed evidence from generated narrative and respect the caller's access scope. It does not require or expose private model reasoning.

## 10. SQL adapter reference profile

The following is illustrative PostgreSQL-style DDL, not an installed extension or a portable SQL standard. JSONB is a transport envelope; production adapters SHOULD expose typed relational projections and enforce schema validation.

```sql
CREATE SCHEMA IF NOT EXISTS si;
CREATE TABLE si.execution_record (
  execution_id text PRIMARY KEY,
  operator_name text NOT NULL,
  operator_revision text NOT NULL,
  snapshot_ref text NOT NULL,
  execution_status text NOT NULL CHECK (execution_status IN
    ('OK','INVALID_REQUEST','DENIED','FAILED','CANCELLED')),
  completeness text NOT NULL CHECK (completeness IN
    ('COMPLETE','PARTIAL','NOT_APPLICABLE')),
  payload_ref text,
  provenance_ref text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP
);
-- Logical adapter signature; implementation supplied by engine:
-- si.si_localize(point_ref text, tree_ref text,
--                policy_ref text, ctx jsonb) RETURNS jsonb
```

The adapter MUST define transaction behavior, error mapping, result retention, and whether calls persist artifacts. A function that writes artifacts MUST NOT be declared immutable or assumed safe for arbitrary optimizer duplication. Expensive or state-producing calls SHOULD be orchestrated explicitly rather than embedded in unbounded per-row queries. Parameter binding is mandatory for untrusted values; generated SQL MUST be parsed and constrained by an allowlist and least-privilege role.

## 11. Calling path example

The following pseudocode uses logical operators, not executable SQL. `require_ok` checks execution status and validates the payload type; completeness and domain outcomes are checked separately.

```text
p = require_ok(SI_METRIC_ENCODE(o, P1, M1, ctx))
l = require_ok(SI_LOCALIZE(p.ref, T1, LP1, ctx))
for c in l.candidates within budget:
    q = require_ok(SI_QUALIFY(c.ref, 'residual_analysis', E1, QP1, ctx))
    r = require_ok(SI_RESIDUAL(o, c.ref, RP1, ctx))
    retain(c, q, r)
    # Unqualified candidates may support diagnostic residuals,
    # but not be treated as established experience.
    d = require_ok(SI_NEXT_OBSERVATION(r.scope, c.scope, DP1, ctx))
    retain_proposals(d)
return proposals, limitations, provenance
```

A later controller can qualify a direction for its intended use, obtain independent authorization and execute it. Each node in a Calling Path MUST declare input/output types, revision dependencies, budget, preconditions and failure handling. The LLM MAY propose paths but MUST NOT bypass these checks. Learning a reusable path requires outcome evidence and validation, not merely a successful syntax check.

## 12. Worked numerical fixture

Use historical points h1=(2,3,8), h2=(2,4,8), h3=(3,3,9), h4=(8,7,2), h5=(9,7,3), h6=(8,8,2). Assume equal weights, identity normalization, all features eligible, and a partition A<5 versus A>=5. The left CCC has A in [2,3], B in [3,4], C in [8,9]; the right CCC has A in [8,9], B in [7,8], C in [2,3].

For o=(2,3,UNKNOWN), distance to h1 is zero with coverage 2/3. This is a point-to-point comparison, not a distance to an interval CCC. Localization can prioritize the left branch but cannot certify C. Under a policy requiring C, qualification for complete pattern application is INSUFFICIENT_EVIDENCE. Residual discovery produces a missing-observation diagnostic for C; the source state remains UNKNOWN. `SI_NEXT_OBSERVATION` proposes measuring C if permitted. If C=8 is subsequently observed, the left interval is consistent with all three features. If C=1, the interval deviation is -7 relative to its nearest boundary; the system should investigate representation, measurement and experience alternatives before proposing a branch. No automatic qualification or structural activation follows. This is a synthetic fixture, not empirical evidence.

## 13. In-situ and distributed execution

The MORR research abstraction (Map–Organize–Reduce–Residual) can guide physical planning: map observations to versioned metric points, organize into structural scopes, reduce compatible evidence into CCCs, and discover residuals without discarding relevant differences. Direction and growth may follow as separate stages. This is not a claim of equivalence to MapReduce.

Pushdown is permissible only when semantic equivalence, authorization and snapshot consistency hold. Local aggregation MUST preserve sufficient statistics and evidence lineage. Partition overlap, missing-state handling and cross-shard normalization MUST be addressed explicitly. Distributed merges require declared identity, associativity and, where order independence is needed, commutativity, or a deterministic ordered merge. Approximate summaries require error contracts. Benchmark bytes transferred, wall time, CPU, memory, candidate recall and result agreement against a centralized baseline; no speedup is assumed.

## 14. Cross-perspective and cross-domain reuse

Perspective comparison requires a versioned bridge defining feature mappings, unit conversion, semantic limitations and evidence dependencies. Shared evidence is not independent corroboration. Unmapped features remain unresolved. The same API vocabulary may serve mineral exploration, legal evidence analysis, engineering diagnostics and market event analysis, but domain policies, feature semantics and action authority remain domain-specific. Cross-domain transfer is a hypothesis to test, not a guarantee of equivalent intelligence.

## 15. Lifecycle, security and replay

Read-only computation, artifact persistence, structural activation and external action are distinct effects. Use least privilege and separate authorization for each. Idempotency keys MUST bind canonical request content and principal scope; reuse with different content MUST fail. Retry MUST NOT duplicate external actions. Snapshot and revision changes require explicit revalidation. CDE proposals MUST retain base and rollback references and undergo conflict checks before activation. Audit records MUST be protected against unauthorized modification; sensitive evidence MUST NOT leak through explanations or logs. Replay should reproduce deterministic results within declared numerical tolerances, or report the source of nondeterminism.

## 16. Error and budget behavior

Reject incompatible revisions, invalid units, unknown operators and unsupported policies before execution where possible. Budget exhaustion MUST produce a partial result only when that result has valid semantics; otherwise return failure or cancellation with diagnostics. Never substitute a fabricated empty result. Record visited nodes, evidence rows, elapsed time and output truncation where measurable. Do not infer completeness from an empty queue if work was skipped or access restricted. The authorized search scope MUST be explicit.

## 17. Conformance tests

| ID | Test | Required result |
|---|---|---|
| T01 | Encode UNKNOWN | Preserve state; no zero substitution |
| T02 | Empty comparable mask | Undefined distance |
| T03 | Required feature missing | Insufficient comparison despite numeric distance |
| T04 | Mixed metric revisions | Reject or explicit validated migration |
| T05 | Build partition tree | Membership invariants hold |
| T06 | Update tree | Proposal only; active revision unchanged |
| T07 | Global versus local CCC | Distinct scopes and support |
| T08 | Overlapping partition merge | Reject naive additive merge |
| T09 | Unsafe pruning bound | Disable pruning or reject policy |
| T10 | Budget-limited empty search | PARTIAL; not NO_CANDIDATE |
| T11 | Inverse multiple solutions | Preserve alternatives |
| T12 | Forward expectation | Not marked observed evidence |
| T13 | Missing C in fixture | Diagnostic retains UNKNOWN source state |
| T14 | Conflicting evidence | Qualification preserves conflict |
| T15 | Qualified direction | No external action executed |
| T16 | Unbridged perspectives | Reject or report unresolved mapping |
| T17 | Shared evidence | No double counting |
| T18 | Unauthorized explanation | No protected evidence leakage |
| T19 | Idempotency key conflict | Reject changed request |
| T20 | Snapshot replay | Same deterministic result within tolerance |
| T21 | SQL injection attempt | Reject or safely bind as data |
| T22 | Pushdown comparison | Match declared centralized semantics |
| T23 | Partial result continuation | Preserve snapshot and reauthorize |
| T24 | Invalid calling path type | Reject before dependent execution |

These are proposed tests, not executed results.

## 18. MVP acceptance and research relay

MVP-0 establishes deterministic fixtures and operator contracts. MVP-1 implements the thirteen logical operators in a reference adapter, including a data-local execution experiment and explicit unsupported optional modes. MVP-2 demonstrates the same core vocabulary in at least two domains, with separate domain policies and reproducible traces. MVP-3 explores active observation and multi-perspective coordination. MVP-4 explores incremental CCC and method evolution. SPEC-010 defines final acceptance thresholds; no database engine or implementation language is mandated here.

Open research includes mergeable CCC representations, safe approximate localization, cost-aware physical planning, growing SQL Perspectives, learned Calling Paths, and the minimum reusable operator algebra for a future Structural Intelligence Data Computing (SIDC) architecture. Operator additions SHOULD be justified by demonstrated reuse or a semantic gap, not merely by naming a new algorithm.

**Core principle:** Expose structural intelligence as typed, evidence-preserving, composable computation; keep physical execution, qualification, authorization and growth independently governed.

## Related repository documents

- [RDI-011 — SI-SQL and In-Situ Structural Computing](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [RDI-012 — LLM and SI Hybrid Calling Intelligence](../papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md)
- [SPEC-007 — Two-Ways CCC and Qualification Interfaces](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [SPEC-010 — RDI MVP Architecture and Acceptance Criteria](SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md)
- [EXT-005 — SI-SQL as an Executable Method Vocabulary](../extensions/EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md)
