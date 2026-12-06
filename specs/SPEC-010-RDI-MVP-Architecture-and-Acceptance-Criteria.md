# SPEC-010 — RDI MVP Architecture and Acceptance Criteria

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and validation pending  
**Dependencies:** SPEC-001 through SPEC-009; RDI-001 through RDI-014

## 1. Purpose and normative scope

This specification integrates the RDI application architecture and the SI-SQL computing infrastructure into a staged, testable implementation program. Its purpose is to demonstrate that historical experience can be organized into reusable structural intelligence that discovers residuals, proposes directions, and learns from attributable feedback.

MUST denotes a mandatory requirement for the applicable acceptance stage; SHOULD denotes a recommended practice with documented exceptions; MAY denotes an optional capability. Passing a synthetic laboratory test establishes conformance to that test, not general intelligence, causal validity, or production readiness.

![RDI overview](../figures/Fig-001-RDI-Overview.png)

## 2. Two engineering tracks

| Track | Deliverable | Primary question |
|---|---|---|
| A — RDI application intelligence | Observation-to-guidance workflow | What have I missed, and what should I do next? |
| B — SI-SQL infrastructure | Typed, reusable structural computing operators | Can the same computing vocabulary serve different domains? |

The tracks MUST share revision references, result semantics, evidence contracts and qualification policies. Track A MUST NOT bypass the core interfaces to obtain a favorable benchmark. Track B MUST NOT claim application effectiveness solely from API conformance.

The third, system-facing question is: What should the intelligence system itself learn? The initial system MUST record unresolved residuals and feedback; autonomous structural and method evolution is a later capability.

## 3. Logical architecture

![SI-SQL hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

```text
Human / Application / LLM (optional)
                 |
       Calling Path Controller
                 |
          SI-SQL Core API
                 |
  Metric Encoding / Differential Organization
                 |
      Multi-granularity CCC / Localization
                 |
    Two-Ways CCC / Residual / Qualification
                 |
        Direction Proposal and Ranking
                 |
     Independent Authorization and Execution
                 |
          Feedback and Evaluation
                 |
       Evolution Proposal / Validation
```

The diagram describes logical dependencies, not a mandatory linear calling order. Residual discovery and qualification MAY alternate; re-localization MAY reopen candidate search. Each loop MUST have a budget and termination condition. Storage and provenance services support every layer. The authorization boundary MUST remain outside proposal generation.

## 4. Component responsibilities

| Component | Responsibility | Contract |
|---|---|---|
| Observation adapter | Evidence ingestion, explicit observation states | SPEC-001 |
| Perspective registry | Feature semantics, metric and revision control | SPEC-002 |
| Structural engine | Differential trees, membership, CCC | SPEC-003 |
| Localization engine | Coarse discovery, evidence-local refinement | SPEC-004 |
| Residual engine | Typed residuals and attribution hypotheses | SPEC-005 |
| Direction controller | Observe, Act, Re-localize, Evolve proposals | SPEC-006 |
| Qualification engine | Forward/inverse CCC, counterevidence, intended use | SPEC-007 |
| SQL adapter | Typed operator invocation | SPEC-008 |
| Provenance service | Evidence, execution, structural and evolution lineage | SPEC-009 |

A monolithic implementation MAY satisfy the MVP if these boundaries remain observable and testable. Microservices, distributed databases, vector indexes and LLM integration are not prerequisites.

## 5. Core operator coverage

| Operator | Minimum demonstrable capability by MVP-1 |
|---|---|
| SI_METRIC_ENCODE | Version-pinned metric point and observation mask |
| SI_DISTANCE | Mask-aware comparison and coverage |
| SI_BUILD_DIFF_TREE | Deterministic reference partition and membership |
| SI_UPDATE_TREE | Validatable, inactive update proposal |
| SI_CCC | Scoped summary and forward evaluation modes |
| SI_INVERSE_CCC | Finite candidate-condition enumeration |
| SI_LOCALIZE | Two-phase candidate retrieval and completeness declaration |
| SI_RESIDUAL | Evidence-linked residual objects |
| SI_QUALIFY | Intended-use-specific qualification |
| SI_NEXT_OBSERVATION | Ranked observation proposals |
| SI_NEXT_ACTION | Candidate action and evolution proposals |
| SI_COMPARE_PERSPECTIVES | Explicit bridge or incompatible comparison result |
| SI_EXPLAIN | Evidence-linked explanation of recorded computation |

SPEC-008 governs signatures and result envelopes. This document does not introduce additional core operators. Registry activation, authorization, execution and feedback are control-plane operations. Unsupported optional modes MUST return explicit unsupported results rather than fabricated successes.

## 6. Reference data and storage profile

The initial implementation SHOULD use a relational store with immutable logical revisions and explicit snapshot references. A local database is sufficient. Database vendor and implementation language remain open decisions.

The minimum persistent object families are evidence, observation, historical experience, metric point, perspective, metric definition, tree/node/link/membership, CCC, candidate set, residual, direction, qualification, execution, authorization, feedback and evolution proposal. These are logical families; physical tables MAY be consolidated.

Every derived object MUST identify its source revisions, policy and execution. Missing, unknown, observed absent and not applicable MUST remain distinct from observed numeric zero. Access restrictions MUST apply to derived results as well as raw records.

## 7. MVP-0 — Minimal structural computing laboratories

**Goal:** establish a deterministic end-to-end reference computation before infrastructure optimization.

Implement a fixed perspective, numerical observations, a partition differential tree, interval CCCs, masked comparison, two-phase localization, finite inverse reasoning, typed residual discovery and a rule-based direction generator. A scripted controller is sufficient. Use synthetic data and simulated feedback; no external intervention is necessary.

Exit gate: all applicable tests for observation semantics, membership, candidate retrieval, residuals, qualification and proposal generation pass; a complete trace is retained. The reference implementation MUST distinguish search failure from absence of candidates.

## 8. MVP-1 — SI-SQL core and data-local experiment

**Goal:** expose the thirteen operators through the common SQL-facing contract.

Implement typed inputs, result envelopes, pinned snapshots, resource limits, error handling and provenance. Demonstrate one controlled comparison between data-local execution and an extract-and-compute baseline using equivalent algorithms and data. Report transferred bytes, elapsed time, peak memory, result equivalence and environment. A local execution path may be implemented with database functions, an embedded engine or a controlled adapter.

Exit gate: every core operator has a working reference mode and a contract test; the full workflow is callable through the shared interface; data-local results agree with the baseline within declared tolerances. No speedup is required for conformance. Negative performance results MUST be reported.

## 9. MVP-2 — Cross-domain reuse

**Goal:** demonstrate that the same core vocabulary serves at least two distinct application domains.

Suggested domains are mineral exploration (AI Geometrics) and engineering failure analysis. Legal evidence analysis and SQL discovery are alternative laboratories. These choices are illustrative, not a mandated dataset or professional deployment.

Domain adapters MAY define features, units, perspectives, constraints and qualification policies. The thirteen core operator contracts MUST remain unchanged. Domain-specific branching in the core engine MUST be disclosed. Both domains MUST demonstrate localization, residual discovery, direction proposal, qualification and feedback capture on held-out cases.

Exit gate: two independently documented domain fixtures and workflows pass their declared acceptance tests through the shared API. Report adapter effort and shared versus domain-specific implementation. Synthetic fixtures establish interface reuse only; real-world usefulness requires independent domain evaluation.

MVP-0 through MVP-2 constitute the proposed basic graduation-project acceptance boundary.

## 10. MVP-3 — Active and multi-perspective intelligence

Add multiple fixed perspectives, explicit semantic bridges, active observation selection, resource budgets and iterative re-localization. Compare observation selection against random and fixed-order baselines under equal budgets. Record whether the requested observation actually reduces ambiguity or improves a declared task metric.

Exit gate: demonstrate at least one reproducible case in which a new observation changes candidate qualification, and one case in which it does not. Unavailable or unhelpful observations MUST be retained in the evaluation. Cross-perspective evidence MUST NOT be double counted. Superiority over baselines is a research hypothesis, not a required outcome.

## 11. MVP-4 — Growing structural and method intelligence

Introduce counterexample-driven CCC refinement, branch proposals, incremental tree updates, CDE validation and rollback, and optional Calling Path method learning. Compare incremental updates with full recomputation where equivalent semantics are claimed. Test new methods on held-out data and preserve prior versions.

Exit gate: demonstrate proposal, validation, activation, regression evaluation and rollback for at least one structural update; demonstrate rejection of an invalid proposal. Method evolution requires a separately evaluated method change, not merely a new data record. Automatic activation is not required. External actions cannot be assumed reversible because a structural revision is reversible.

## 12. Reference end-to-end fixture

Use the historical points below, equal feature weights, identity normalization and a fixed split at A = 5.

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The left CCC has ranges A=[2,3], B=[3,4], C=[8,9]; the right CCC has A=[8,9], B=[7,8], C=[2,3]. These are marginal intervals, not proof that every combination occurs historically.

For query q=(2,3,UNKNOWN), coverage against complete points is 2/3. Masked RMS distance to h1 is zero; distance to h4 is sqrt(26), approximately 5.099. The left subtree is a strong candidate under this comparison, not a qualified solution. A policy requiring C for full qualification MUST withhold full qualification and produce a missing-observation residual. The observation proposal requests C, subject to independent authorization.

Two separate simulated continuations:

- C=8: q matches h1; the reference policy may qualify the left CCC for descriptive matching, not causal intervention.
- C=1: q conflicts with the left CCC's C interval by 7 units. Re-localize and investigate representation, evidence quality and applicability. Do not automatically activate a new branch.

The fixture MUST be replayable from its recorded inputs and policies. It is intentionally small and is not evidence of field effectiveness.

## 13. Calling Path and execution control

A reference controller may use the following pseudocode. Names represent logical calls, not replacement API signatures.

```text
pin(snapshot, perspective, metric, policies, budget)
point = SI_METRIC_ENCODE(observation, ...)
candidates = SI_LOCALIZE(point, ...)
for candidate in bounded(candidates):
    qualification = SI_QUALIFY(candidate, intended_use, ...)
    residuals = SI_RESIDUAL(point, candidate, ...)
    retain(candidate, qualification, residuals)
proposals = SI_NEXT_OBSERVATION(...) + SI_NEXT_ACTION(...)
validate_and_qualify(proposals)
return proposals, SI_EXPLAIN(...), unresolved_alternatives
# separate control plane: authorize, execute, capture feedback
```

Every call MUST validate dependency status. Partial results MAY be used only when downstream policies explicitly permit them. The controller MUST stop on exhausted budgets, invalid dependencies or terminal failure. LLM-generated paths MUST undergo typed validation and permission checks before execution. The LLM is optional and MUST NOT fabricate operator outputs.

## 14. Evaluation and baseline design

| Dimension | Measurement | Baseline or oracle |
|---|---|---|
| Structural correctness | Membership and summary invariants | Hand-calculated fixture |
| Localization | Recall@k, candidate count, coverage | Exhaustive comparison under same objective |
| Residual discovery | Precision/recall by type, unresolved rate | Injected residual labels |
| Qualification | False qualification and false rejection counts | Declared policy oracle |
| Guidance | Task-specific utility, cost, ambiguity change | Fixed-order or random selection |
| Infrastructure | Latency, memory, transferred bytes | Extract-and-compute |
| Reuse | Contract changes, adapter effort | Separate domain implementation |
| Growth | Regression rate, retained evidence, update cost | Frozen model and full rebuild |

Use held-out cases, temporal splits where relevant, and fixed seeds where possible. Declare denominators and report undefined metrics rather than replacing them with zero. Report per-domain results and failure cases; do not hide them in aggregate scores. Small samples MUST be labeled exploratory. Thresholds for empirical quality and performance MUST be registered before evaluation; no universal accuracy or speed threshold is asserted here.

## 15. Acceptance test matrix

The following tests are proposed, not executed. Mandatory contract tests require all applicable cases to pass; empirical comparisons require complete reporting rather than a predetermined favorable result.

| ID | Stage | Test and expected result |
|---|---|---|
| AC-01 | 0 | Unknown C remains unknown; no zero imputation |
| AC-02 | 0 | Incompatible units or revisions are rejected |
| AC-03 | 0 | Zero comparable features yield undefined distance |
| AC-04 | 0 | Reference coverage equals 2/3 |
| AC-05 | 0 | Every historical member belongs to exactly one reference leaf |
| AC-06 | 0 | Root and subtree CCC ranges match fixture |
| AC-07 | 0 | Localization retains left candidate |
| AC-08 | 0 | Safe pruning agrees with exhaustive oracle |
| AC-09 | 0 | Budget exhaustion reports partial search |
| AC-10 | 0 | Unknown C yields missing residual, not contradiction |
| AC-11 | 0 | Required unknown C prevents full qualification |
| AC-12 | 0 | Inverse evaluation retains multiple feasible conditions |
| AC-13 | 0 | C=8 continuation qualifies descriptive match under fixture policy |
| AC-14 | 0 | C=1 continuation exposes deviation without automatic activation |
| AC-15 | 0 | Direction proposal does not execute external action |
| AC-16 | 1 | All thirteen operators pass typed contract tests |
| AC-17 | 1 | Invalid input and execution failure remain distinct from domain outcomes |
| AC-18 | 1 | Unauthorized action is rejected; no side effect |
| AC-19 | 1 | Repeated execution request does not duplicate a protected side effect |
| AC-20 | 1 | Semantic replay meets declared tolerance |
| AC-21 | 1 | Data-local and extraction results agree under same semantics |
| AC-22 | 1 | Resource and transfer metrics are recorded for both paths |
| AC-23 | 1 | Update proposal remains inactive until validated and activated |
| AC-24 | 1 | Explanation links to actual evidence and execution records |
| AC-25 | 2 | Two domains complete the shared workflow without core contract changes |
| AC-26 | 2 | Held-out evaluation and domain-specific failures are reported |
| AC-27 | 3 | Missing perspective bridge prevents unsupported comparison |
| AC-28 | 3 | Shared evidence is not counted twice |
| AC-29 | 3 | Active observation changes qualification in a declared fixture |
| AC-30 | 3 | Unhelpful observation is retained and evaluated |
| AC-31 | 4 | Validated structural update can be activated and rolled back |
| AC-32 | 4 | Invalid update is rejected without corrupting active revision |
| AC-33 | 4 | Method change has held-out evaluation and version lineage |
| AC-34 | 4 | Concurrent stale activation is rejected or safely reconciled |

## 16. Implementation and delivery artifacts

Each stage SHOULD deliver source code, dependency lock or environment description, fixtures, test runner, machine-readable results, execution traces, benchmark configuration and a limitations report. A suggested layout under implementation/ is core/, adapters/, controller/, fixtures/, tests/, benchmarks/ and reports/. This is a proposed implementation layout, not a change to the v0.1.0 repository inventory.

Each acceptance record MUST contain test ID, stage, implementation revision, input snapshot, expected result, actual result, pass/fail/not-run status, evidence references and reviewer or automated evaluator identity. Failed tests MUST remain visible. Stage acceptance requires review of all mandatory tests and documented exclusions; a later stage cannot silently waive an earlier requirement.

## 17. Risk and deployment boundaries

Historical associations are not causal models. Mineral exploration recommendations require geological review and appropriate field permissions; legal evidence examples do not constitute legal advice; engineering interventions require qualified review. The MVP SHOULD default to simulated or read-only operation. SQL execution MUST enforce least privilege and parameterization. Generated SQL and external action proposals MUST NOT bypass independent authorization. Evidence access, retention, redaction and resource limits apply throughout the pipeline.

## 18. From RDI to SIDC

![Bottom-up computing evolution](../figures/Fig-014-From-RDI-and-MI-SESI-to-SIDC.png)

RDI and Market Informetrics (MI-SESI) provide complementary application pressures: observation/residual/direction and temporal/event/trigger intelligence. Repeated implementation and cross-domain evaluation may reveal reusable structural computing primitives. MORR (Map–Organize–Reduce–Residual), distributed CCC mergeability and data-local scheduling remain research directions. An SQL-facing API alone does not establish scalability or distributed correctness.

SIDC is a prospective bottom-up infrastructure direction, not a completed platform or a required separate repository. Promote a primitive only after its semantics, evidence preservation, reuse and operational limitations are demonstrated.

## 19. Acceptance declaration

The basic RDI graduation-project target is achieved only when MVP-0, MVP-1 and MVP-2 gates are satisfied with reviewable evidence. MVP-3 and MVP-4 extend that target rather than retroactively redefining it. At publication of this specification, no stage is declared passed.

**Engineering principle:** Build the smallest complete structural intelligence loop, expose it through reusable computing contracts, verify it across domains, and grow only through qualified evidence and attributable feedback.

## Related documents

- [Implementation entry](../implementation/README.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Benchmarks and evaluation metrics](../research/BENCHMARKS-AND-EVALUATION-METRICS.md)
- [SI-SQL core specification](SPEC-008-SI-SQL-API-Core-Specification.md)
- [Evidence provenance and execution contracts](SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
