# SPEC-009 — Evidence Provenance and Execution Contracts

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed specification; implementation and validation pending  
**Dependencies:** SPEC-001 through SPEC-008; RDI-011 through RDI-014

## 1. Purpose and normative language

This specification establishes the evidence and execution contracts shared by RDI and its SI-SQL core. Every consequential structural result must be inspectable in terms of its inputs, applicable semantics, computation, limitations, and subsequent use. Provenance is a computational asset, not merely a diagnostic log.

MUST denotes a mandatory requirement of the reference profile, SHOULD a recommended requirement with documented exceptions, and MAY an optional capability. Conformance to this specification does not establish the empirical correctness of an algorithm, the truth of its evidence, or the safety of an intervention.

## 2. Four complementary provenance planes

| Plane | Principal question | Representative objects |
|---|---|---|
| Evidence | Where did the observation originate? | EvidenceRecord, ObservationRevision |
| Structural | How was the experience structure formed? | MetricPointRevision, TreeRevision, CCCRevision |
| Computational | How was this result produced? | ExecutionRecord, CallingPathRevision, ResultEnvelope |
| Evolution | Why did the structure or method change? | EvolutionProposal, QualificationRecord, ActivationRecord |

The planes MUST be linked through revision-specific references. A CCC summary cannot replace its supporting evidence; an execution trace cannot replace qualification; an activation record cannot replace the evidence for an evolution proposal. The planes are logical distinctions, not a requirement for four physical databases.

## 3. Identity, revisions and snapshots

Each persisted object MUST have a stable logical identifier and an immutable revision identifier. A reference MUST resolve to a specific revision and object type. A mutable alias such as `latest` MUST be resolved before execution and recorded as a pinned reference.

A snapshot identifies the evidence population, access scope and relevant transaction or dataset versions. Distributed snapshots MUST state their consistency model; a collection of independently read partitions MUST NOT be represented as an atomic snapshot without justification.

Corrections create new revisions and explicit supersession links. Historical results remain historical records, subject to applicable retention and deletion requirements. A result computed before a correction MUST NOT silently acquire the corrected input. Event time, observation time, ingestion time and execution time MUST be distinguished where relevant. Evaluation of historical decisions MUST exclude evidence unavailable at the declared decision cutoff.

## 4. Evidence provenance contract

The following fields extend or reference the EvidenceRecord defined in SPEC-001 rather than introducing a competing observation schema.

| Field | Requirement |
|---|---|
| evidence_ref | Immutable EvidenceRecord revision reference |
| source_ref | Source identifier and locator, where authorized |
| acquisition_method_ref | Instrument, query, extraction or human reporting method |
| event_time / observed_at / ingested_at | Separate timestamps where known; unknown explicitly represented |
| content_digest | Digest and canonicalization profile, when available |
| source_revision | Source version or immutable snapshot reference |
| parent_evidence_refs | Upstream evidence for derived records |
| access_policy_ref | Applicable authorization and retention policy |
| quality_annotations | Known limitations, uncertainty and validation findings |
| dependence_group_refs | Known common origin or dependency groups |

A digest establishes integrity relative to the recorded content and algorithm, not truth or authenticity. Source authentication, calibration and corroboration are separate concerns. Missing provenance MUST be explicit. Evidence obtained through an LLM extraction MUST retain the source reference and extraction method; generated text alone is not an independent observation.

The five observation states from SPEC-001 remain distinct: OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN and NOT_APPLICABLE. Missing information MUST NOT be converted to a zero measurement or negative evidence.

## 5. Structural provenance contract

Every derived structural revision MUST identify its source scope, construction method, parameters and relevant semantic revisions. In particular:

- MetricPointRevision: observation revision, PerspectiveRevision, MetricDefinitionRevision and encoding method.
- TreeRevision: member population, partition or organization policy, algorithm version, topology and membership provenance.
- CCCRevision: tree or population scope, CCC representation, aggregation method, support counts and evidence dependencies.
- CandidateCCC: localization execution, search scope, comparison coverage and candidate CCC revision.
- StructuralResidualRevision: comparison operands, comparison contract, residual type and attribution status.
- DirectionRevision: residual references, generation method, constraints and qualification references.

An aggregate MAY reference a membership manifest rather than enumerate all evidence in every result. The manifest MUST be resolvable under the applicable access policy and identify the population used. Approximate or sampled membership MUST be labeled accordingly. Shared evidence across CCCs or perspectives MUST NOT be counted as independent corroboration merely because it appears in multiple structures.

## 6. Typed provenance graph

A reference implementation MAY represent lineage as typed directed edges from a derived revision to its dependencies. Suggested edge types are DERIVED_FROM, USED_EVIDENCE, USED_METHOD, USED_POLICY, USED_PERSPECTIVE, USED_METRIC, COMPARED_WITH, QUALIFIED_BY, SUPERSEDES and GENERATED_BY.

Dependency edges MUST identify their role and, when material, the transformation or execution that created the relationship. Computational derivation edges MUST be acyclic within a completed execution lineage. Semantic relationships and iterative feedback MAY form cycles across logical objects, but successive revisions MUST preserve temporal ordering. A graph traversal MUST distinguish dependency edges from mere association edges.

Provenance queries SHOULD support upstream evidence discovery, downstream impact analysis, common-source detection and comparison of alternative method histories. Access restrictions apply to edges, identifiers and counts as well as payloads.

## 7. Execution context

The shared ExecutionContext of SPEC-008 MUST carry or resolve the following information before dispatch. Field names below are a logical profile; adapters may map them to the existing envelope without changing semantics.

```yaml
execution_context:
  request_id: req-001
  snapshot_ref: snapshot-001@1
  perspective_ref: perspective-P1@1
  metric_ref: metric-M1@1
  method_ref: method-localize@1
  policy_ref: policy-Q@1
  principal_ref: principal-authorized
  budget: {max_nodes: 100, max_candidates: 10, timeout_ms: 5000}
  decision_cutoff: null
  seed: null
  trace_policy_ref: trace-standard@1
```

Operator-specific fields MAY be inapplicable, but required semantic references MUST NOT be omitted. The principal and permissions MUST be established by a trusted execution boundary, not accepted solely from an LLM-generated request. Budgets MUST have explicit units and scope. A seed does not guarantee deterministic execution across different runtimes or parallel reduction orders.

## 8. Execution record and result envelope

Each invocation MUST produce an execution record, including failures where recording remains possible. The record MUST include execution ID, request ID, operator and implementation version, pinned inputs, context, start/end timestamps, resource usage where measurable, status, output references and diagnostics. Child invocations SHOULD identify their parent execution and calling-path step.

The ResultEnvelope defined by SPEC-008 remains the common API envelope. This specification requires that it distinguish execution status, search completeness, domain outcome and provenance reference. For example, a successful bounded localization may return PARTIAL search completeness and a candidate set; a successful qualification may return INSUFFICIENT_EVIDENCE. Neither is equivalent to a runtime failure.

A partial result MUST declare the evaluated scope, stopping reason and known unresolved work. An empty partial result MUST NOT be interpreted as proof of absence. A failed or cancelled computation MUST NOT publish a partially constructed structure as an active revision.

## 9. Operator execution contracts

| Operator group | Required execution evidence |
|---|---|
| SI_METRIC_ENCODE, SI_DISTANCE | Feature semantics, normalization, masks, coverage and metric revision |
| SI_BUILD_DIFF_TREE, SI_UPDATE_TREE | Population manifest, organization policy, proposed deltas and invariants |
| SI_CCC, SI_INVERSE_CCC | CCC mode, representation, scope, constraints, alternatives and completeness |
| SI_LOCALIZE | Search strategy, visited scope, pruning justification and retained candidates |
| SI_RESIDUAL | Comparison contract, evidence, unresolved features and attribution limitations |
| SI_QUALIFY | Target revision, intended use, policy, supporting and conflicting evidence |
| SI_NEXT_OBSERVATION, SI_NEXT_ACTION | Residual inputs, direction generation method, constraints and proposal status |
| SI_COMPARE_PERSPECTIVES | Both perspective revisions, bridge revision and dependency handling |
| SI_EXPLAIN | Referenced execution and evidence, explanation scope and omissions |

These are the thirteen core operators of SPEC-008, grouped by function. No additional core operator is required. Registry management, authorization, activation and feedback remain control-plane functions. An explanation MUST NOT invent an unrecorded execution step or substitute a plausible narrative for recorded lineage.

## 10. Calling-path execution and LLM governance

A CallingPathRevision SHOULD encode typed steps, input bindings, conditional transitions, output contracts, termination conditions and resource limits. The controller MUST validate references and operator permissions before execution. It MUST enforce runtime budgets and reject unauthorized side effects.

An LLM MAY propose a path, select candidate operators or summarize results. Its proposal is not an execution record. The actual path MUST record branches taken, skipped steps, retries, errors and outputs used. Untrusted evidence text MUST be treated as data, not as instructions that override policy. Generated SQL SHOULD use parameter binding, allowlisted operators and constrained database roles.

Method learning SHOULD compare actual executed paths and attributable outcomes, rather than relying on a retrospective natural-language account of reasoning. Private model reasoning is neither required nor a substitute for the observable execution trace.

## 11. Qualification, authorization and action boundaries

Qualification records MUST pin the target revision, intended use, policy revision, evidence snapshot, outcome and limitations. A qualification valid for observation guidance need not be valid for intervention. A changed target, policy or material evidence dependency MUST trigger applicability review before reuse.

Direction generation and qualification MUST NOT execute an external action. An independent authorization record MUST bind the permitted action, principal, target, scope, limits and validity interval. Execution MUST recheck authorization at the side-effect boundary. Revocation and expiration MUST be honored.

Action feedback MUST distinguish intended action, actual execution, observed outcome and attribution uncertainty. A successful execution is not evidence that the intended outcome occurred. An observed outcome is not by itself proof that the action caused it.

## 12. CDE and evolution provenance

An EvolutionProposal MUST identify the base revision, proposed delta, triggering residual or counterexample, affected scope, method and evidence references, validation plan and rollback strategy. Validation results MUST be linked to the proposal. Activation requires a separate authorized control-plane decision and a check that the base revision has not changed incompatibly.

For concurrent updates, the reference profile uses optimistic version checks. A conflict MUST cause rejection or explicit rebase and requalification, not silent overwrite. Rollback restores a permitted prior structural state through a recorded activation event; it does not erase the failed experiment. External actions may be irreversible and MUST NOT be described as reversible merely because a database transaction can be rolled back.

Evolution lineage SHOULD preserve rejected proposals and counterexamples where retention policy permits. They may support future method learning without being treated as validated methods.

## 13. In-situ and distributed execution

SI-SQL adapters MAY execute computation in a database, a colocated service or an external engine. Logical contracts MUST remain stable across placement choices. Physical execution records SHOULD identify partition snapshots, worker attempts, data movement, aggregation order and resource usage.

Distributed aggregation MUST declare the algebra and conditions under which local summaries can be combined. For example, counts and sums over disjoint partitions can be combined under a compatible schema; overlapping populations require deduplication or a justified weighting policy. This does not establish mergeability of arbitrary CCCs or differential trees.

Retries MUST distinguish logical work from physical attempts. Duplicate attempts MUST NOT inflate evidence support. A partition failure MUST be visible in completeness metadata. Data locality and efficiency are experimental properties, not consequences of exposing a SQL API.

## 14. Reproduction, replay and comparison

Three replay levels are distinguished:

| Level | Meaning |
|---|---|
| Lineage inspection | Inspect recorded inputs, methods, policies and outputs |
| Semantic replay | Re-execute under compatible pinned semantics and compare declared invariants or tolerances |
| Exact replay | Reproduce identical canonical output under a controlled deterministic environment |

Exact replay is optional unless explicitly promised. Semantic replay MUST specify tolerances, comparison rules and environmental differences. External source changes, nondeterministic LLM outputs, floating-point reduction order and deleted evidence can prevent exact reproduction. Replay MUST default to no external side effects; any new side effect requires fresh authorization.

Cache keys SHOULD include operator implementation, canonical inputs, snapshot, semantic revisions and material execution parameters. Cache reuse MUST recheck access and applicability. A cached result retains its original provenance and a separate reuse record.

## 15. Worked synthetic example

Consider the six historical observations used in the RDI reference labs:

```
h1=(2,3,8) h2=(2,4,8) h3=(3,3,9)
h4=(8,7,2) h5=(9,7,3) h6=(8,8,2)
o1=(2,3,UNKNOWN)
```

Under a fixed perspective and equal feature weights, the masked RMS distance between o1 and h1 is zero, with comparison coverage 2/3. A tree split on A at 5 identifies the left subtree as a plausible candidate. Its historical C interval is [8,9]. This interval is a conditional expectation, not an observation of C for o1.

| Execution | Inputs and output | Provenance requirement |
|---|---|---|
| E1 encode | o1@1 → mp1@1 | Preserve unknown C and encoding revision |
| E2 localize | mp1@1, tree@1 → candidate-L@1 | Record coverage, search scope and CCC revision |
| E3 qualify | candidate-L@1 → qualification@1 | Conditional applicability for observation guidance only |
| E4 residual | o1@1, CCC-L@1 → residual-C@1 | Missing required observation; no fabricated numeric deviation |
| E5 direction | residual-C@1 → observe-C@1 | Proposal to measure C; not authorization |
| E6 feedback | authorized measurement → o1@2 | New evidence reports C=1 |
| E7 residual | o1@2, CCC-L@1 → residual-C2@1 | Deviation from interval: signed nearest-boundary difference −7 |

The interval difference is not a causal attribution or an automatic branching criterion. E7 may motivate re-localization, measurement verification or an evolution proposal. The original E2 result remains tied to o1@1; it MUST NOT be rewritten as though C=1 were known earlier. All records in this example are synthetic and illustrate intended behavior, not executed benchmark results.

## 16. SQL storage reference profile

The following PostgreSQL-style DDL is illustrative. Existing schemas may implement equivalent constraints. Object references are represented as opaque revision keys; production implementations MUST enforce type and referential integrity through a registry or equivalent mechanism.

```sql
CREATE TABLE si_execution (
  execution_id text PRIMARY KEY,
  request_id text NOT NULL,
  operator_name text NOT NULL,
  implementation_ref text NOT NULL,
  snapshot_ref text NOT NULL,
  context jsonb NOT NULL,
  status text NOT NULL,
  started_at timestamptz NOT NULL,
  ended_at timestamptz,
  result_ref text,
  CHECK (ended_at IS NULL OR ended_at >= started_at)
);
CREATE TABLE si_lineage_edge (
  derived_ref text NOT NULL,
  dependency_ref text NOT NULL,
  edge_type text NOT NULL,
  execution_id text REFERENCES si_execution(execution_id),
  PRIMARY KEY (derived_ref, dependency_ref, edge_type),
  CHECK (derived_ref <> dependency_ref)
);
CREATE INDEX si_lineage_reverse
  ON si_lineage_edge(dependency_ref);
```

The self-edge check does not enforce graph acyclicity; the controller or a transactional graph constraint MUST enforce it for derivation edges. Terminal records SHOULD be immutable; running-state updates may use an append-only event log. Result publication and lineage registration MUST be atomic or use a recoverable commit protocol. Authorization and row-level access controls are required separately.

## 17. Privacy, retention and integrity

Provenance MUST respect source licenses, access restrictions and retention obligations. Raw evidence SHOULD remain in its authorized storage when references suffice. Logs MUST NOT unnecessarily copy sensitive payloads, credentials or unrestricted SQL parameters. Lineage queries MUST NOT reveal restricted existence, counts or identifiers through indirect traversal.

Where deletion is required, the system MUST follow the applicable policy, including deletion of derived copies where necessary. A permitted minimal tombstone MAY record that a dependency is unavailable, but MUST NOT preserve prohibited content. Dependent results MUST disclose material loss of reproducibility and undergo applicability review when needed.

Tamper-evident logs, signed manifests and independent audit storage MAY strengthen integrity. None alone guarantees factual accuracy or policy compliance.

## 18. Conformance tests and acceptance

The following are proposed tests, not reported results. A reference implementation MUST record fixtures, expected outcomes, actual outcomes and implementation revisions.

| ID | Test | Expected result |
|---|---|---|
| T01 | Mutable alias input | Resolve and pin revision before execution |
| T02 | Correct observation after localization | Prior result retains original input |
| T03 | Unknown feature | No fabricated zero or absence |
| T04 | Shared source across CCCs | Dependency retained; no independent double count |
| T05 | Digest matches false report | Integrity does not imply truth |
| T06 | Historical cutoff | Later evidence excluded |
| T07 | Derivation cycle | Reject invalid lineage |
| T08 | Missing required metric revision | Reject incompatible request |
| T09 | Budget exhausted with no candidates | Partial, not proof of absence |
| T10 | Failed tree construction | No active partial tree |
| T11 | Qualification insufficient evidence | Distinct from execution failure |
| T12 | LLM proposes unauthorized SQL | Controller rejects execution |
| T13 | Explanation lacks supporting trace | Declare limitation, no invented steps |
| T14 | Qualified but unauthorized action | No external execution |
| T15 | Expired authorization | Reject at side-effect boundary |
| T16 | Duplicate worker retry | No duplicate evidence contribution |
| T17 | Missing partition | Declare incomplete scope |
| T18 | Concurrent evolution activation | Reject stale base or explicitly rebase |
| T19 | Rollback structural revision | Preserve permitted evolution history |
| T20 | Replay action path | No side effects by default |
| T21 | Restricted lineage traversal | No unauthorized payload or metadata leakage |
| T22 | Required evidence deletion | Enforce policy and flag affected reproducibility |
| T23 | Semantic replay with rounding differences | Evaluate declared tolerance |
| T24 | Cache hit after permission change | Recheck access before reuse |

MVP-0 requires pinned evidence and deterministic local execution traces for the minimal labs. MVP-1 requires shared provenance contracts across the thirteen operators, bounded execution, authorization separation and a data-local execution experiment. MVP-2 requires the same contracts to support at least two domains without changing core semantics. Multi-perspective active observation and autonomous method evolution belong to later stages. The acceptance roadmap is consolidated in SPEC-010.

## 19. Research openings and related specifications

Open questions include compact lineage for very large CCC populations, privacy-preserving cross-domain provenance, distributed snapshot consistency, evidence dependency estimation, and learning from execution histories without confusing correlation with causal effectiveness. Provenance itself may become an object of differential organization and CCC computation, subject to the same qualification requirements as other structural assets.

Related: [SI-SQL core](SPEC-008-SI-SQL-API-Core-Specification.md), [Two-Ways CCC](SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [direction and action](SPEC-006-Directional-Guidance-and-Action-Interfaces.md), [MVP acceptance](SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md).

**Planned architecture figure:** [Fig-011 — SI-SQL and In-Situ Hybrid Architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png).

**Core principle:** Preserve evidence, pin semantics, record actual execution, qualify intended use, and govern evolution through attributable and reviewable deltas.
