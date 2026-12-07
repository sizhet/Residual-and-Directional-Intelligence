# Start Here — Residual and Directional Intelligence (RDI)

> From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing

**Version target:** v0.1.0 · Specification-first research program

[README](README.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Figure Index](FIGURE-INDEX.md)

## 1. What is RDI?

RDI investigates a compact structural computing skeleton for answering three questions:

1. **What have I missed?** Discover missing observations, deviations, contradictions and other structural residuals relative to qualified historical experience.
2. **What should I do next?** Propose and qualify directions for observation, action, re-localization or structural evolution.
3. **What should the intelligence system itself learn?** Use execution evidence and counterexamples to improve representations, experience structures and methods through constrained evolution.

RDI is not a claim that similarity establishes causality, that every residual should disappear, or that every new observation requires a new structure. It is a research architecture for making these distinctions explicit and computationally accessible.

![RDI overview](figures/Fig-001-RDI-Overview.png)

## 2. Choose your reading path

| Reader or objective | Start with | Continue with |
|---|---|---|
| Understand the theory | [RDI-001](papers/RDI-001-Residual-and-Directional-Intelligence-Overview.md) | RDI-003, RDI-005, RDI-007 |
| Reproduce basic algorithms | [EX-001](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md) | EX-002, EX-003; SPEC-001–007 |
| Build a graduation project | [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) | [Roadmap](research/MVP-VALIDATION-ROADMAP.md), EX-004, EX-006, EX-009 |
| Develop SI-SQL infrastructure | [SPEC-008](specs/SPEC-008-SI-SQL-API-Core-Specification.md) | RDI-010–012, EXT-003–006, EX-007, EX-009 |
| Investigate method learning | [RDI-013](papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md) | EXT-002, EXT-005–007, EX-010 |
| Contribute independent research | [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) | [Hypotheses](research/TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) |

These routes are complementary, not mandatory sequences. Use [CONTENTS.md](CONTENTS.md) to locate the numbered documents.

## 3. A five-minute computational example

Consider six synthetic historical metric points in a fixed perspective with three equally weighted numerical features:

| Experience | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

An illustrative differential split at A = 5 creates two local scopes. Their interval CCC summaries are:

| Scope | A | B | C |
|---|---|---|---|
| L | [2,3] | [3,4] | [8,9] |
| R | [8,9] | [7,8] | [2,3] |

For a new observation q = (2,3,UNKNOWN), the masked root-mean-square dissimilarity to the centroid of L is 1/3; the dissimilarity to R is approximately 5.4263. Coverage is 2/3 in both comparisons. These values assume equal weights and jointly observed coordinates. A pair-dependent mask need not define a mathematical metric.

L is a plausible candidate, not a proven explanation. Forward CCC identifies C in [8,9] as a conditional expectation. Inverse comparison can test which candidate scopes are compatible with newly acquired evidence. Neither direction licenses inventing C.

A qualified next-observation proposal is to obtain C from an authorized source. Three independent simulated feedback branches illustrate why residual discovery and resolution are different:

| Feedback | Coverage | Signed interval residual for C relative to L | Interpretation |
|---|---:|---:|---|
| C = 8 | 1 | 0 | Compatible with the interval |
| C = 1 | 1 | -7 | Challenges the interval; investigate |
| Acquisition fails | 2/3 | Undefined | Missing evidence remains unresolved |

The second outcome can be a successful observation even though it exposes a larger residual. It does not automatically justify branching or establish a new causal explanation.

For reference procedures, see [EX-001](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md), [EX-002](examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md) and [EX-003](examples/EX-003-Residual-to-Direction-Transformation-Lab.md).

## 4. The minimal RDI loop

```mermaid
flowchart TD
    H[Historical experience] --> P[Perspective and metric encoding]
    P --> T[Differential tree and local CCC]
    O[New or partial observation] --> L[Two-phase localization]
    T --> L
    L --> R[Two-Ways CCC and residual discovery]
    R --> D[Candidate direction]
    D --> Q[Qualification and authorization]
    Q -->|Permitted observation or action| F[Execution and feedback]
    Q -->|Insufficient evidence or permission| S[Defer or abstain]
    F --> O
    F --> E[Candidate experience or method revision]
    E --> V[Independent validation and CDE]
    V -->|Approved revision| T
```

Localization identifies candidate experience scopes. Qualification evaluates their applicability. Authorization separately determines whether a proposed operation may be executed. Feedback may support, challenge or leave unresolved an interpretation. Evolution is optional and must not silently overwrite validated structures.

## 5. The essential vocabulary

| Term | Working meaning |
|---|---|
| Perspective | Versioned selection and interpretation of features, semantics and comparison conditions |
| Differential Tree | Hierarchical organization of meaningful structural distinctions |
| CCC | Structured commonality within a declared scope; not necessarily a centroid or interval |
| Two-Ways CCC | Forward conditional expectations and inverse candidate-condition discovery |
| Residual | A structured gap between evidence, expectation or capability, with provenance |
| Direction | Candidate next observation, action, re-localization or evolution |
| CDE | Constrained Delta Evolution with validation, versioning and rollback |
| UTN | Universal Type and Name, a semantic identity research mechanism |
| MORR | Map–Organize–Reduce–Residual, a proposed computing abstraction |
| SI-SQL | A proposed executable interface to structural computing operations |

The six initial residual families are Missing, Deviation, Contradiction, Sequence, Coverage and Novelty. They are not necessarily mutually exclusive. Unknown, missing, observed absence and not applicable must remain distinguishable from numerical zero.

See [GLOSSARY.md](GLOSSARY.md) and the specifications for precise contracts.

## 6. Two engineering tracks, one bounded MVP

**Track A — Application Intelligence:** implement the experience-to-residual-to-direction loop, then validate it in distinct application domains.

**Track B — SI-SQL Infrastructure:** establish shared computing contracts, execution traces and data-local processing experiments. Keep the SQL interface, SI execution engine and storage responsibilities distinct.

| Stage | Target | Scope |
|---|---|---|
| MVP-0 | Small reference runner, synthetic fixtures, deterministic contract tests | Basic acceptance |
| MVP-1 | Shared SI-SQL core, integrated execution and locality experiment | Basic acceptance |
| MVP-2 | At least two domain workflows using shared computing semantics | Basic acceptance |
| MVP-3 | Active observation, multiple perspectives and qualified composition | Advanced research |
| MVP-4 | Qualified CCC branching, method learning and controlled evolution | Advanced research |

AI Geometrics and engineering failure analysis are suggested initial domains, not mandatory technology or dataset choices. A legal-evidence or SQL-discovery workflow may also provide useful research evidence.

Start with [implementation/README.md](implementation/README.md), [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) and the [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md). No database engine, programming language or development schedule is mandated here.

## 7. SI-SQL as an executable method vocabulary

The proposed core contains thirteen operators:

```text
SI_METRIC_ENCODE       SI_DISTANCE
SI_BUILD_DIFF_TREE     SI_UPDATE_TREE
SI_CCC                 SI_INVERSE_CCC
SI_LOCALIZE            SI_RESIDUAL
SI_QUALIFY             SI_NEXT_OBSERVATION
SI_NEXT_ACTION         SI_COMPARE_PERSPECTIVES
SI_EXPLAIN
```

An LLM may propose a typed Calling Path using these operators. A controller checks contracts, permissions and resource limits; the SI engine executes permitted operations and records actual results. Generated explanations are not substitutes for execution records. Structural updates remain proposals until independently qualified and authorized.

Read [RDI-011](papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md), [RDI-012](papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md) and [SPEC-008](specs/SPEC-008-SI-SQL-API-Core-Specification.md).

MORR is inspired by reusable computing primitives such as MapReduce, but is not an established replacement for MapReduce. SQL compatibility alone does not demonstrate physical data locality or scalability.

## 8. Select an application lab

| Lab | Research focus |
|---|---|
| [EX-004: AI Geometrics](examples/EX-004-AI-Geometrics-Mineral-Exploration-Lab.md) | Missing geological evidence and candidate exploration directions |
| [EX-005: Legal Evidence](examples/EX-005-Legal-Evidence-and-Case-Analysis-Lab.md) | Evidence gaps and applicability, not automated legal verdicts |
| [EX-006: Engineering Failure](examples/EX-006-Engineering-Design-and-Failure-Analysis-Lab.md) | Competing explanations and discriminating measurements |
| [EX-007: SQL Discovery](examples/EX-007-SQL-Discovery-and-Next-Query-Lab.md) | Next-query proposals and evidence acquisition |
| [EX-008: Multi-Perspective](examples/EX-008-Multi-Perspective-Active-Observation-Lab.md) | Complementary observations and cross-perspective conflicts |
| [EX-009: Cross-Domain Reuse](examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md) | Shared operators and domain-specific adapters |
| [EX-010: CCC Growth](examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md) | Branching, retention and controlled revision |

These are reference labs, not validated operational systems. Domain actions require independent expertise, appropriate permissions and evidence.

## 9. How to evaluate a contribution

Keep three dimensions separate: computational correctness, application effectiveness and infrastructure generality. Passing a synthetic contract test does not establish real-world effectiveness. A negative result against a strong baseline is a valuable research contribution.

Use the following research documents together:

- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md): stable claim identities and revisions.
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md): predictions and falsification conditions.
- [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md): competitive alternatives.
- [Benchmarks and Evaluation Metrics](research/BENCHMARKS-AND-EVALUATION-METRICS.md): measurement contracts.
- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md): evidence boundaries.

Record dataset versions, observation cutoffs, configurations, actual execution traces, resource costs, failures and counterexamples. Do not promote evidence grades solely because a document or diagram has been completed.

## 10. From two graduation projects to SIDC

RDI and Market Informetrics (MI-SESI) are complementary research projects, not successive versions of the same system. RDI emphasizes partial observations, residual discovery and directional guidance. MI-SESI emphasizes temporal events, trajectories, triggers and subject intervention.

Both can provide independent demand for shared structural computing capabilities. **SIDC means Structural Intelligence Data Computing.** It is a future bottom-up infrastructure research direction, contingent on demonstrated reuse, semantic compatibility, correctness and effectiveness. It is not an implemented general-purpose platform or a prerequisite for RDI MVP acceptance.

See [RDI-014](papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) and [EXT-008](extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md).

## 11. Join the research relay

Start with [OPEN-QUESTIONS.md](research/OPEN-QUESTIONS.md) and [OPEN-RESIDUALS-AND-RELAY.md](research/OPEN-RESIDUALS-AND-RELAY.md). Choose a bounded question or candidate relay package. Preserve the current high-water mark, reproduce the relevant evidence, identify a residual and propose a test against a credible baseline. Return both supporting and challenging results, including unresolved questions.

See [RELAY-INVITATION.md](RELAY-INVITATION.md) and [relay/README.md](relay/README.md).

## 12. Release and reading status

This guide describes the intended v0.1.0 specification-first repository. The implementation and empirical validation status must be established by actual evidence, not inferred from the reading paths. Relative links refer to the planned repository layout; verify them after assembling the release. Consult [CHANGELOG.md](CHANGELOG.md), [CITATION.cff](CITATION.cff) and [LICENSE](LICENSE) for release-specific information once finalized.

**Start small. Discover a meaningful residual. Qualify a direction. Preserve the evidence. Grow only what the evidence supports.**
