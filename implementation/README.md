# RDI Implementation

**Residual and Directional Intelligence (RDI)**  
**Target release:** v0.1.0 — Research and Specification Release

[Repository overview](../README.md) · [Start here](../START-HERE.md) · [Contents](../CONTENTS.md)

## 1. Purpose and implementation status

This directory is the engineering entry point for translating RDI into a reproducible, bounded computing system. Its purpose is to demonstrate how historical experience can support residual discovery, directional guidance, and qualified structural and method growth.

This README is an implementation plan, not a claim that an integrated runtime exists. Reference laboratories are illustrative starting points; their results do not establish real-world effectiveness. No database engine, programming language, deployment platform, or delivery schedule is mandated by this release.

The three guiding questions are:

- What have I missed?
- What should I do next?
- What should the intelligence system itself learn?

## 2. Two complementary engineering tracks

| Track | Responsibility | Initial deliverable |
|---|---|---|
| A — RDI Application Intelligence | Experience organization, localization, residual discovery, qualified directions and feedback | A reproducible observation-to-direction loop |
| B — SI-SQL Computing Infrastructure | Typed operators, execution contracts, provenance and data-local computation | A shared operator implementation and measurable locality experiment |

Track A supplies concrete computational requirements. Track B supplies reusable capabilities without erasing domain semantics. Both tracks should evolve through demonstrated requirements and independent validation rather than speculative infrastructure expansion.

## 3. Minimal computational architecture

```mermaid
flowchart TD
    H[Historical evidence and experience] --> M[Perspective and metric encoding]
    M --> T[Differential tree and multi-granularity CCC]
    O[New partial observation] --> L[Two-phase localization]
    T --> L
    L --> Q[Two-Ways CCC and qualification]
    Q --> R[Structural residual discovery]
    R --> D[Candidate direction]
    D --> G[Qualification and independent authorization]
    G -->|Authorized observation or action| X[Execution and feedback]
    X --> O
    X --> E[Candidate structural or method delta]
    E --> V[Independent validation and CDE governance]
    V -->|Approved revision| T
```

The diagram describes logical dependencies, not a mandatory physical execution order. Insufficient evidence, exhausted budgets, conflicting candidates or denied authorization may terminate or redirect a calling path. A residual does not automatically justify an action or a structural update.

## 4. Freeze the initial contracts

Use the following specifications as the initial contract baseline. Resolve inconsistencies explicitly before implementing dependent operators.

| Contract | Source |
|---|---|
| Observation and experience revisions | [SPEC-001](../specs/SPEC-001-Metric-Observation-and-Experience-Schema.md) |
| Perspective and metric revisions | [SPEC-002](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md) |
| Differential tree and CCC | [SPEC-003](../specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md) |
| Localization | [SPEC-004](../specs/SPEC-004-Localization-and-Candidate-CCC-Interfaces.md) |
| Residual objects | [SPEC-005](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md) |
| Direction and action | [SPEC-006](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md) |
| Two-Ways CCC and qualification | [SPEC-007](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md) |
| SI-SQL core | [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md) |
| Provenance and execution | [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md) |
| Architecture and acceptance | [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) |

Preserve the distinction between OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN and NOT_APPLICABLE. Pin the evidence snapshot, decision cutoff, perspective, metric, method and policy revisions. Missing values must not silently become zeros. A masked dissimilarity must not be assumed to satisfy metric axioms.

## 5. SI-SQL core operator implementation

| Operator | Initial responsibility |
|---|---|
| `SI_METRIC_ENCODE` | Versioned metric representation and observation mask |
| `SI_DISTANCE` | Comparable-feature distance and coverage |
| `SI_BUILD_DIFF_TREE` | Deterministic reference organization |
| `SI_UPDATE_TREE` | Candidate structural delta, not automatic activation |
| `SI_CCC` | Scope-specific CCC construction and forward evaluation |
| `SI_INVERSE_CCC` | Candidate conditions and unresolved requirements |
| `SI_LOCALIZE` | Candidate retrieval and evidence-local comparison |
| `SI_RESIDUAL` | Typed residuals and attribution candidates |
| `SI_QUALIFY` | Explicit applicability and evidence qualification |
| `SI_NEXT_OBSERVATION` | Bounded observation proposals |
| `SI_NEXT_ACTION` | Bounded action or evolution proposals |
| `SI_COMPARE_PERSPECTIVES` | Comparison through explicit semantic bridges |
| `SI_EXPLAIN` | Evidence-linked explanations and execution records |

These are logical operator names; physical signatures and result contracts follow SPEC-008. Authorization, execution, registry activation and rollback remain distinct control-plane responsibilities.

Separate the SQL interface, SI execution engine and storage/evidence layer. A SQL interface alone does not establish data locality. Implement a centralized reference first, then compare a data-local execution plan against it. Measure actual transferred bytes, latency, resource use and result agreement under equivalent snapshots and semantics.

MORR (Map–Organize–Reduce–Residual) provides candidate logical computing roles. Reduction must preserve task-relevant differences. Distributed CCC aggregation requires explicit merge conditions, duplicate handling and completeness reporting; statistical mergeability does not imply structural mergeability.

## 6. First reference experiment

Use the synthetic fixture in [EX-001](../examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md):

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

Use a fixed illustrative split at A = 5, fitted without access to future observations. For q = (2, 3, UNKNOWN), equal-weight masked RMS distance to the left and right means is approximately 0.3333 and 5.4263 respectively, with coverage 2/3. Compare both candidates in the reference implementation. The left interval CCC expects C in [8, 9], conditionally on applicability.

| Independent feedback scenario | Expected signed interval residual | Interpretation |
|---|---:|---|
| C = 8 | 0 | Compatible with the interval |
| C = 1 | -7 | Challenges the interval |
| Acquisition fails | Undefined | Unresolved observation |

A zero residual does not prove causality or universal applicability. A failed acquisition is not observed absence. A deviation is not automatic evidence for branching. Preserve candidate identity, qualification outcome, coverage, provenance and the actual execution trace.

Next run [EX-002](../examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md) and [EX-003](../examples/EX-003-Residual-to-Direction-Transformation-Lab.md). Compare deterministic expected outputs, including failure, abstention and authorization denial.

## 7. MVP stages and acceptance boundaries

| Stage | Target | Planned criteria |
|---|---|---|
| MVP-0 | Minimal reference runner | AC01–AC15 |
| MVP-1 | Shared SI-SQL core and locality experiment | AC16–AC24 |
| MVP-2 | Independent reuse across at least two domains | AC25–AC26 |
| MVP-3 | Multi-perspective active intelligence | AC27–AC30 |
| MVP-4 | Qualified structural and method growth | AC31–AC34 |

MVP-0 through MVP-2 define the basic acceptance scope (26 criteria). MVP-3 and MVP-4 define eight advanced research criteria. These counts describe planned scope, not completed work. SPEC-010 and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) govern the actual acceptance definitions.

Suggested work packages: W0 freeze contracts; W1 reference runner; W2 shared SI-SQL core; W3 locality benchmark; W4 AI Geometrics adapter; W5 engineering adapter; W6 basic acceptance review; W7 advanced research. W3–W5 may proceed in parallel after their W2 dependencies are satisfied.

## 8. Cross-domain implementation

Start with [AI Geometrics](../examples/EX-004-AI-Geometrics-Mineral-Exploration-Lab.md) and [Engineering Failure Analysis](../examples/EX-006-Engineering-Design-and-Failure-Analysis-Lab.md) as suggested independent adapters. Each adapter defines its own feature semantics, observation availability, evidence qualification, action policy and evaluation split. Shared operators should not encode domain-specific conclusions.

Additional laboratories include [Legal Evidence](../examples/EX-005-Legal-Evidence-and-Case-Analysis-Lab.md), [SQL Discovery](../examples/EX-007-SQL-Discovery-and-Next-Query-Lab.md), and [Cross-Domain Calling Paths](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md).

Synthetic experiments are not field recommendations, legal judgments or equipment-control authorizations. Real-domain validation requires appropriate evidence, independent outcome labels, leakage-resistant splits and domain review. Distinguish operator reuse, calling-path reuse and qualified method transfer.

## 9. Suggested implementation layout

The following is a candidate future layout, not a list of existing files. Adapt it to the selected stack after W0.

```text
implementation/
  README.md
  contracts/       # Versioned schemas and fixtures
  reference/       # Deterministic reference operators
  engine/          # SI operator execution
  sql/             # SQL adapters and execution plans
  domains/         # Independent domain adapters
  tests/           # Contract, regression and failure tests
  benchmarks/      # Reproducible comparison harnesses
  experiments/     # Run manifests and evidence summaries
```

Do not add empty directories or advertise commands before runnable implementations exist. Future contributions should document dependencies, environment setup, exact commands, seeds, expected outputs and known limitations.

## 10. LLM–SI calling intelligence

An LLM may propose a typed calling path using the SI-SQL vocabulary. A controller validates operator identity, argument types, revision references, allowed effects, budget and policy before execution. Actual operator results and execution records, rather than generated reasoning narratives, establish what occurred.

Use parameterized SQL and allowlisted operations. Treat evidence and generated content as untrusted inputs. Default to read-only or simulated execution; require independent authorization for external effects. Store no credentials in the repository. Explanations must distinguish observed evidence, inferred candidates and unresolved uncertainty.

For method learning, preserve context, candidate paths, selected path, actual results, cost, counterexamples and qualification. A successful execution is not sufficient evidence of general method applicability.

## 11. Advanced growth and evolution

After the basic loop is reproducible, investigate [multi-perspective active observation](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md) and [residual-driven CCC branching](../examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md).

A candidate CDE update must identify its base revision, supporting evidence, competing alternatives, expected benefit, regression tests and rollback target. Compare frozen, widened, rebuilt and branched structures where appropriate. Reject stale updates and preserve previous qualified capabilities. Activation requires independent qualification and authorization. Structural rollback does not necessarily reverse external effects.

## 12. Testing and evidence return

Use [benchmarks](../research/BENCHMARKS-AND-EVALUATION-METRICS.md), [baselines](../research/BASELINES-AND-RELATED-WORK.md), [hypotheses](../research/TESTABLE-HYPOTHESES.md) and [claims](../research/CLAIMS-AND-EVIDENCE.md) to design experiments.

Each run should record:

- Source and code revision, fixture identity, snapshot and environment.
- Operator and method versions, parameters, seed, budgets and policies.
- Expected and actual results, completeness, qualification and diagnostics.
- Baseline comparison, resource measurements and uncertainty where applicable.
- Failed cases, counterexamples, unresolved residuals and proposed next steps.

Correctness, application effectiveness and infrastructure generality are separate evaluation dimensions. Do not promote evidence levels merely because code runs. Include tests for missing data, ambiguous candidates, conflicts, stale revisions, retries, incomplete partitions and denied actions.

## 13. From implementation to future SIDC

RDI and Market Informetrics (MI-SESI) are parallel research projects. Their independently validated common capabilities may support future Structural Intelligence Data Computing (SIDC). Extract shared infrastructure only after semantic compatibility, computational correctness, independent reuse, structural sufficiency, execution integrity, effectiveness and evolution integrity are demonstrated within declared scopes.

See [RDI-014](../papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) and [EXT-008](../extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md). SIDC is a future research direction, not a dependency required for the first RDI implementation.

## 14. Contribution and next step

Begin with one bounded experiment and return reproducible evidence. Consult [Relay Invitation](../RELAY-INVITATION.md) and [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) for research contribution guidance. Record unresolved design decisions rather than silently changing shared contracts.

**Implement the smallest complete loop. Qualify the evidence. Reuse what works. Grow only what the evidence supports.**
