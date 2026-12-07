# Relay Invitation

## Residual and Directional Intelligence (RDI)

*From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing*

**Target release:** v0.1.0 — specification-first research program

[README](README.md) · [Start Here](START-HERE.md) · [Contents](CONTENTS.md) · [Future Directions](FUTURE-DIRECTIONS.md)

## 1. An Invitation to Collective Learning

RDI invites researchers, engineers, domain specialists, students, and human–AI research teams to investigate a small but potentially reusable computational skeleton:

- What have I missed?
- What should I do next?
- What should the intelligence system itself learn?

The program connects historical experience, metric observation spaces, differential trees, multi-granularity CCC, two-phase localization, Two-Ways CCC, structural residual discovery, directional guidance, and qualified structural and method evolution.

We invite contributions that test, challenge, implement, extend, or replace parts of this skeleton. Agreement with the existing architecture is not a condition of participation. A well-documented counterexample or negative result can be more valuable than another speculative extension.

RDI is a specification-first research program, not a claim of a completed or empirically validated general intelligence system.

## 2. Relay as a Research Method

A Relay is a bounded transfer of research context and responsibility that allows another participant to continue an investigation without reconstructing all of its history.

A useful Relay preserves the highest supported research water mark, identifies a remaining residual, proposes a tractable next direction, and returns evidence that can qualify or challenge the proposed change.

```mermaid
flowchart TD
    H[Supported research water mark] --> R[Research residual]
    R --> D[Candidate research direction]
    D --> E[Independent investigation]
    E --> Q{Evidence qualification}
    Q -->|Supported within scope| G[Candidate qualified evolution]
    Q -->|Challenged or unresolved| R
    G --> H
```

This is a proposed application of RDI to its own research process. It is not evidence that RDI already performs autonomous scientific discovery. Research residuals may be conceptual, empirical, computational, or organizational; they should not be forced into a numerical metric when no defensible metric exists.

## 3. Where to Begin

| Interest | Recommended entry |
|---|---|
| Structural representation and localization | [RDI-003](papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md), [RDI-004](papers/RDI-004-Partial-Observations-and-Two-Phase-Localization.md) |
| Residual discovery and inverse intelligence | [RDI-005](papers/RDI-005-Structural-Residual-Discovery-and-Classification.md), [RDI-006](papers/RDI-006-Two-Ways-CCC-and-Experience-Qualification.md) |
| Direction and active observation | [RDI-007](papers/RDI-007-From-Residual-to-Directional-Intelligence.md), [EX-003](examples/EX-003-Residual-to-Direction-Transformation-Lab.md) |
| Engineering implementation | [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md), [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) |
| SI-SQL and distributed computing | [SPEC-008](specs/SPEC-008-SI-SQL-API-Core-Specification.md), [EXT-004](extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md) |
| Growing method intelligence | [RDI-013](papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), [EX-010](examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md) |
| Independent evaluation | [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Benchmarks](research/BENCHMARKS-AND-EVALUATION-METRICS.md) |

## 4. Candidate Relay Packages

The following navigation table summarizes the existing candidate packages in [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md). These are invitations, not completed Relay Pieces or assigned work.

| Package | Priority | Suggested contribution |
|---|---|---|
| RDI-RP01 — Observation semantics and safe localization | P0 | Test missing-state masks, coverage, candidate recall, and safe pruning against exhaustive comparison. |
| RDI-RP02 — Differential organization and sufficient reduction | P0 | Construct cases where summaries preserve statistics but lose task-relevant distinctions. |
| RDI-RP03 — Residual attribution and Two-Ways CCC | P0 | Test inverse ambiguity, contradictory evidence, and alternative explanations. |
| RDI-RP04 — Direction utility and stopping | P0 | Compare active observation policies under equal budgets, including abstention and verification. |
| RDI-RP05 — SI-SQL contracts and in-situ execution | P0 | Implement typed contracts and measure actual data movement, correctness, and execution costs. |
| RDI-RP06 — Multi-perspective and growing representations | P1 | Test explicit perspective bridges, shared evidence, and candidate view evolution. |
| RDI-RP07 — MORR and distributed structural mergeability | P1 | Establish merge conditions and identify structural information lost across partitions. |
| RDI-RP08 — Branching, method identity, and active imitation | P1 | Compare frozen, widened, and branched structures; test qualified method transfer. |
| RDI-RP09 — Intervention, self-modeling, and research governance | P2 | Investigate execution-evidence self-models, intervention effects, and research self-application. |
| RDI-RP10 — Federated retrieval and SIDC extraction | P2 | Evaluate method retrieval across independent units and admission of shared computing capabilities. |

P0 denotes foundational questions for the bounded MVP; P1 denotes important extensions; P2 denotes exploratory directions. Priority is not a claim about scientific importance or feasibility. Contributors may choose another residual and explain its relevance.

## 5. Contributions at Different Granularities

A Relay need not be a new paper or a complete implementation. Useful contributions include a single reproducible failing test, a corrected definition, an alternative metric, a proof under explicit assumptions, a benchmark fixture, an adapter, an independently reproduced experiment, or a complete research package.

We especially welcome:

- **Counterexample Relay:** identify a specific claim or contract and provide the smallest reproducible case that challenges it.
- **Implementation Relay:** implement a bounded operator or calling path, documenting versions, assumptions, and tests.
- **Domain Relay:** translate a computational pattern into another domain without erasing its evidence semantics.
- **Method Relay:** propose, adapt, execute, and independently qualify a method or calling path.
- **Comparative Relay:** compare RDI against strong existing alternatives using equivalent evidence and resource budgets.
- **Synthesis Relay:** consolidate compatible findings while preserving unresolved differences and provenance.

A contribution may be valuable even when it does not justify changing the active architecture.

## 6. Minimal Relay Return Contract

A Relay submission should be self-contained enough for another participant to inspect and continue. The following Markdown template is suggested, not a mandatory submission system.

```markdown
# Relay title

## Identity and scope
- Contributor(s):
- Base repository revision or release:
- Related package, claim, hypothesis, or contract:
- Domain and task boundary:

## Supported water mark
- Existing result and its evidence:
- Assumptions and applicability limits:

## Open residual
- What is missing, challenged, or unresolved?
- Why does it matter for the target task?
- Alternative explanations:

## Proposed direction
- Research question or testable hypothesis:
- Proposed method and baseline:
- Resource budget and stopping conditions:

## Execution and evidence
- Data provenance and permitted access:
- Code, configuration, versions, and reproduction steps:
- Actual execution results and uncertainty:
- Negative results and failed attempts:

## Qualification and return
- What is supported, challenged, or still unresolved?
- Scope of any proposed change:
- Regression and retention checks:
- Remaining residuals and next Relay directions:
```

When no experiment has been performed, label the contribution as a proposal or analytical argument. Do not fill missing results with plausible synthetic values unless the fixture is explicitly identified as synthetic.

## 7. Suggested Relay Piece Organization

Small contributions may be submitted through a repository issue or pull request, if enabled. A substantial contribution may use a self-contained directory under `relay/`:

```text
relay/
  RP-<assigned-id>-<short-title>/
    README.md
    papers/
    specs/
    examples/
    extensions/
    research/
    figures/
```

Only include directories needed by the contribution. This is a proposed modular Relay Piece convention; the listed candidate package IDs do not reserve or assign actual Relay Piece numbers. See [relay/README.md](relay/README.md) for the repository entry point.

An independent repository or publication is also welcome. Provide a stable revision, citation, and a concise mapping to the RDI question being investigated. Preserve contributor attribution and applicable licenses.

## 8. Evidence and Qualification

Relay acceptance, claim qualification, implementation acceptance, and activation of a structural change are distinct decisions.

Use the evidence levels in [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md): E0 Proposed, E1 Analytically Supported, E2 Reference Demonstrated, E3 Integrated Engineering Validated, E4 Domain Effectiveness Supported, and E5 Cross-Domain or Longitudinal Support. A successful toy experiment does not by itself establish domain effectiveness. Evidence levels apply to scoped claims, not to the prestige of a contributor or the size of a contribution.

For empirical comparisons, declare baselines, splits, metrics, uncertainty, practical improvement thresholds, and resource budgets before interpreting results. Report failures, regressions, and conditions under which alternatives outperform RDI. Consult [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md) and [BASELINES-AND-RELATED-WORK](research/BASELINES-AND-RELATED-WORK.md).

Preserve the distinction between an unknown observation, an observed absence, and an observed numerical zero. Preserve candidate ambiguity rather than converting similarity into certainty. A residual may challenge the observation, historical experience, representation, or their relationship. It does not automatically authorize a structural change.

## 9. Human–AI Research Relay

LLMs may help recover research context, formulate candidate methods, generate code, explain interfaces, and propose counterexamples. SI structures may help organize evidence, localize relevant experience, expose residuals, and qualify executable methods.

A generated explanation or proposed Calling Path is not an execution record. Preserve actual operator calls, versions, inputs, outputs, and evidence dependencies according to [SPEC-009](specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md). Private reasoning traces are not required. Human and AI contributions should be described transparently according to the applicable publication and repository policies.

A useful research handoff can include a concise context package for a subsequent human or AI collaborator. It should remain usable without access to a particular conversation, model instance, or private account. The public research record, rather than an assumed persistent AI identity, is the reproducibility anchor.

## 10. Two Engineering Tracks and Cross-Domain Relay

Track A develops the RDI application loop. Track B develops SI-SQL and reusable structural computing capabilities. Both tracks should meet at executable contracts and evidence rather than at a prematurely generalized architecture.

Suggested initial domain investigations are [AI Geometrics](examples/EX-004-AI-Geometrics-Mineral-Exploration-Lab.md) and [Engineering Failure Analysis](examples/EX-006-Engineering-Design-and-Failure-Analysis-Lab.md). Legal evidence and SQL discovery provide additional opportunities. Domain experts should independently qualify feature meanings, acquisition policies, and outcomes. No synthetic lab authorizes real drilling, legal conclusions, equipment changes, or other consequential actions.

MVP-0 through MVP-2 define the basic engineering acceptance scope. MVP-3 and MVP-4 investigate advanced active observation and growing intelligence. Contributors need not implement the advanced stages to make a useful foundational contribution.

## 11. From RDI and MI-SESI to SIDC

RDI and Market Informetrics (MI-SESI) are complementary research and engineering projects, not a serial derivation of one from the other. RDI emphasizes observation, residual discovery, and direction; MI-SESI emphasizes event sequences, trajectories, triggering, and subject intervention.

Their independently demonstrated common capabilities may contribute to future **Structural Intelligence Data Computing (SIDC)**. Candidate shared capabilities include differential organization, CCC, SI-SQL, MORR (Map–Organize–Reduce–Residual), evidence contracts, and method learning.

A cross-project Relay should distinguish operator reuse, calling-path reuse, and qualified method transfer. Shared syntax does not establish shared semantics or effective transfer. Infrastructure admission requires semantic identity, computational correctness, independent reuse, structural sufficiency, execution integrity, effectiveness, and evolution integrity within declared scope.

See [RDI-014](papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) and [EXT-008](extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md). SIDC remains a future research direction, not a completed infrastructure or an additional repository required for this release.

## 12. Responsible Growth and Open Participation

Use authorized data and execution environments. Respect privacy, licensing, consent, domain-specific safety constraints, and access restrictions. A proposed direction is not authorization to execute it. External actions may be irreversible even when internal structures support rollback.

Preserve prior qualified capabilities when proposing changes. Use bounded validation, explicit version dependencies, independent review, and reversible internal activation where feasible. Record rejected changes and unresolved disagreements rather than silently merging them. A Relay can conclude that no change is warranted.

The repository's [LICENSE](LICENSE) and [CITATION.cff](CITATION.cff) govern applicable reuse and citation guidance. External contributions retain their own applicable rights and attribution. No submission channel, review timetable, or acceptance commitment is implied by this invitation.

## 13. An Open Research Invitation

We invite participants to start with one meaningful residual rather than attempting to complete the entire research program. Find a missing distinction. Challenge a computational assumption. Reproduce a result. Test a stronger baseline. Transfer a method to a new domain. Return the evidence and the remaining questions.

Collective Learning is not merely the accumulation of contributions. It is the preservation, comparison, qualification, and continued evolution of independently developed intelligence.

**Preserve the water mark. Discover the residual. Propose a direction. Return the evidence. Let the next Relay begin from a better-supported position.**

---

[Open Questions](research/OPEN-QUESTIONS.md) · [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) · [Future Directions](FUTURE-DIRECTIONS.md) · [Relay Entry](relay/README.md)
