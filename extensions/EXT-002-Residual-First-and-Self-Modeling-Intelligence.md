# EXT-002 — Residual-First and Self-Modeling Intelligence

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Research extension — proposed architecture and testable hypotheses

## Abstract

Residual and Directional Intelligence organizes historical experience to discover what is missing, what should be done next, and what the intelligence system itself should learn. This extension develops a residual-first approach to operational self-modeling. Rather than treating every unexplained observation as a defect in the external world, the system investigates the adequacy of its own experience, representations, methods, and capabilities. Residuals become evidence for selecting observations, revising perspectives, transferring methods, and proposing constrained structural evolution. The proposal connects RDI with Two-Ways CCC, Dynamic Growing Method Learning and Iterative Localization (DGML-IFL), and Constrained Delta Evolution (CDE). It does not assert biological self-awareness, consciousness, or autonomous improvement without validation.

## 1. From world modeling to operational self-modeling

A system that models the world may still be unable to recognize the limitations of its model. A system that detects errors may still be unable to identify which component produced them. A system that can propose corrections may still lack a reliable method for deciding whether those corrections improve its capabilities.

RDI distinguishes three questions:

1. **What have I missed?** Discover information and structural residuals.
2. **What should I do next?** Generate and qualify observation or action directions.
3. **What should my intelligence system itself learn?** Investigate residuals in its own representations, experience, methods, and capabilities.

The third question introduces operational self-modeling: a versioned, evidence-grounded representation of what the system can do, under which conditions, with which dependencies and limitations. It is not a claim about subjective experience.

## 2. Residual-first as a research principle

Residual-first means preserving and investigating unexplained differences before suppressing them through averaging, imputation, wider acceptance thresholds, or unqualified structural updates. It does not mean every residual deserves immediate attention. Residual importance depends on evidence quality, task relevance, risk, cost, and the expected value of further investigation.

A residual may be numerically large but irrelevant, or numerically small but structurally decisive. A missing observation may have no numerical magnitude at all. The system should retain the original evidence, comparison scope, and unresolved alternatives rather than manufacture a scalar explanation.

A residual-first system must also retain successful experience. Without a stable reference structure, a residual loses its meaning. The objective is not perpetual change, but qualified improvement while preserving useful distinctions.

## 3. Two complementary residual dimensions

SPEC-005 defines the structural residual types MISSING, DEVIATION, CONTRADICTION, SEQUENCE, COVERAGE, and NOVELTY. This extension does not replace that taxonomy. It proposes a second, orthogonal dimension: the **locus of investigation**.

| Investigation locus | Question | Candidate response |
|---|---|---|
| Observation | Is the observation incomplete, unreliable, or misinterpreted? | Acquire or independently verify evidence |
| Experience | Is the historical experience insufficient or outdated? | Re-localize, collect experience, propose CCC growth |
| Representation | Does the perspective or metric conceal a relevant distinction? | Compare perspectives, revise a mapping |
| Method | Did the calling path, search policy, or decision rule fail? | Compare methods, propose a revised path |
| Capability | Is a required operator, resource, permission, or skill unavailable? | Record the boundary, seek authorized assistance or propose capability development |

These are candidate investigation loci, not mutually exclusive causes. A capability limitation can produce an observation coverage residual; a method failure can produce a sequence residual. Joint and unresolved attribution remain legitimate outcomes under SPEC-005. The new labels are extension metadata, not additional normative residual types or replacements for the existing attribution contract.

## 4. The operational self-model

A proposed SelfModelRevision records:

- The registered operator and method revisions, their input/output contracts, and dependencies.
- The perspectives, metric definitions, historical scopes, and applicable qualification policies.
- Empirical capability claims with evidence, evaluation scope, and known counterexamples.
- Resource limits, authorization requirements, unavailable capabilities, and failure modes.
- Open residuals, unresolved hypotheses, and candidate evolution proposals.
- The active revision, prior revisions, and lineage of validated changes.

A capability claim must be scoped. For example, “masked distance is implemented for numeric observations with explicit missing-state masks” is testable; “the system understands all incomplete observations” is not. A self-model should distinguish declared capability, demonstrated capability, and capability that has not been evaluated.

The self-model is not a privileged source of truth. Its claims must be challenged by independent evaluation, actual execution records, and counterexamples. It can itself become stale or incomplete.

## 5. A residual object for self-modeling

The following illustrative extension projection refers to a canonical StructuralResidualRevision rather than defining a competing object schema.

```json
{
  "residual_ref": "residual:demo-17@1",
  "structural_type": "DEVIATION",
  "comparison_scope_ref": "ccc:L@1",
  "self_model_ref": "self-model:demo@1",
  "investigation_loci": ["OBSERVATION", "EXPERIENCE", "REPRESENTATION", "METHOD"],
  "attribution_status": "UNRESOLVED",
  "evidence_refs": ["observation:q@2", "execution:loc-17"],
  "candidate_tests": ["verify-C", "compare-perspective", "compare-localization-method"],
  "evolution_status": "NO_ACTIVE_CHANGE"
}
```

The field names above are illustrative. Production integration must preserve SPEC-005 and SPEC-009 contracts, immutable references, and evidence provenance. A proposed test is not an executed test, and a proposed change is not an active revision.

## 6. Two-Ways CCC and self-model diagnosis

Forward CCC supplies conditional expectations given a qualified experience scope. Inverse CCC uses observed differences to propose candidate conditions, missing observations, or alternative experience scopes. Neither direction establishes causality merely from compatibility.

The same functional pattern may be applied to method experience. Given a task context and a registered method, forward comparison can retrieve historical execution expectations such as coverage, cost, or failure modes. Given an unexpected execution result, inverse comparison can retrieve candidate method limitations or missing preconditions.

For example, a search method that returns no candidates may have encountered an empty eligible scope, inadequate comparison coverage, an unsafe pruning assumption, or a resource limit. The self-model must distinguish these possibilities through execution evidence rather than infer a single cause from an empty result.

Method-level CCCs require explicit task descriptors, comparable outcome semantics, and qualified historical traces. They are a research extension, not an assertion that all methods already admit a useful metric representation.

## 7. Coupled application and method loops

![Residual-driven experience and method growth](../figures/Fig-012-Residual-Driven-Experience-and-Method-Growth.png)

The application loop organizes experience, localizes observations, discovers residuals, selects directions, executes authorized actions, and evaluates feedback.

The method loop observes the application loop itself: its actual calling paths, resource use, failed preconditions, unresolved residuals, and outcomes. It compares method experience, discovers method residuals, proposes alternatives, and evaluates them under controlled conditions.

A qualified method revision can return to the application loop. A failed method experiment remains evidence for the method loop. Neither loop may silently modify the other. Changes to active structures and methods require explicit qualification and lifecycle control.

This separation also prevents an apparent application improvement from being mistaken for method improvement when the task distribution, data availability, or evaluation criteria have changed.

## 8. Directional intelligence for the self-model

The four direction families in SPEC-006 remain sufficient as a starting vocabulary:

| Direction | Self-modeling interpretation |
|---|---|
| OBSERVE | Inspect traces, acquire independent evidence, run an authorized diagnostic experiment |
| ACT | Apply a qualified method within its existing authority and scope |
| RE_LOCALIZE | Retrieve alternative experience, perspectives, or candidate methods |
| EVOLVE | Propose a new CCC, perspective, method, or capability revision |

A direction can be useful even if it increases the observed residual: discovering a previously hidden failure is informative. Direction evaluation should therefore distinguish residual reduction, residual discovery, information gain, task outcomes, and execution costs.

## 9. Minimal worked example: a residual in the observer or the model?

Reuse the synthetic historical fixture from EX-001. The local CCC-L has C in [8,9]. A partial observation q=(2,3,Unknown) has masked RMS distance 1/3 to the local centroid and coverage 2/3. Forward CCC proposes C in [8,9] as a conditional reference, not a replacement for the unknown value.

An authorized observation returns C=1. The signed nearest-boundary residual against the original CCC-L is -7. Coverage becomes 1. This challenges the original local interpretation but does not identify the cause.

| Hypothesis | Discriminating test | Possible next direction |
|---|---|---|
| Observation error | Independent measurement and source inspection | OBSERVE |
| Wrong experience scope | Re-run localization with complete evidence | RE_LOCALIZE |
| Inadequate representation | Compare a qualified alternative perspective | RE_LOCALIZE |
| New experience regime | Accumulate independent counterexamples and test a candidate branch | EVOLVE |
| Method failure | Compare actual search trace with an exhaustive reference | OBSERVE / EVOLVE |

EX-010 illustrates the last structural-growth stage using repeated verified observations, a candidate CCC branch, holdout comparison, and rollback. The present extension adds the requirement to investigate the observer and method before attributing every counterexample to the experience structure.

The numbers in this example are synthetic. No new empirical result is claimed.

## 10. Self-modeling through SI-SQL

The proposed self-model may be stored using ordinary SQL relations and exposed through registered perspectives. Illustrative relations include:

```sql
CREATE TABLE capability_claim (
    claim_id TEXT PRIMARY KEY,
    self_model_revision TEXT NOT NULL,
    method_revision TEXT NOT NULL,
    scope_ref TEXT NOT NULL,
    evidence_ref TEXT,
    status TEXT NOT NULL CHECK (status IN
        ('DECLARED','DEMONSTRATED','CHALLENGED','UNEVALUATED'))
);

CREATE TABLE self_model_residual (
    residual_ref TEXT NOT NULL,
    self_model_revision TEXT NOT NULL,
    investigation_locus TEXT NOT NULL,
    hypothesis_ref TEXT NOT NULL,
    PRIMARY KEY (residual_ref, self_model_revision,
                 investigation_locus, hypothesis_ref)
);
```

These are illustrative extension tables, not a database selection or a replacement for the core schema. A registered self-model perspective can project execution records into comparable method observations. The existing SI-SQL vocabulary can then be reused: SI_METRIC_ENCODE, SI_DISTANCE, SI_BUILD_DIFF_TREE, SI_CCC, SI_LOCALIZE, SI_RESIDUAL, SI_QUALIFY, SI_NEXT_OBSERVATION, SI_NEXT_ACTION, SI_COMPARE_PERSPECTIVES, SI_INVERSE_CCC, SI_UPDATE_TREE, and SI_EXPLAIN.

No additional core operator is required for the initial research design. Registration, authorization, and activation remain control-plane responsibilities. SQL expressibility alone does not guarantee safe execution or data locality.

## 11. Constrained evolution and the right not to evolve

A self-model residual can initiate a CDE proposal with an explicit base revision, evidence references, candidate delta, expected benefit, evaluation criteria, and rollback plan.

The lifecycle is proposal, validation, independent authorization, activation, monitoring, and possible rollback. Stale-base changes must be rejected or requalified. Failed candidates and rollback events remain in the audit history. External actions may not be reversible even when internal structures are.

A valid outcome is to retain the existing structure. A single counterexample, duplicate evidence, or a temporary resource failure should not automatically trigger permanent structural growth. Candidate changes should be compared against simpler alternatives such as correcting a mapping, re-localizing, or acquiring additional evidence.

## 12. Active imitation and method transfer

When a self-model identifies a method limitation, the system may retrieve an alternative calling path from another domain or request a candidate from an LLM. IBMT provides a research connection for active imitation and method transfer; DGML-IFL provides a connection for counterexample-driven method growth.

A transferred method is a candidate, not an inherited qualification. Its input semantics, assumptions, permissions, cost, and failure modes must be evaluated in the target domain. LLM proposals are not execution evidence. Only actual validated traces can support demonstrated capability claims.

The self-model should record unsuccessful transfers as well as successful ones, preserving the conditions under which a method failed.

## 13. Bounded recursion and independent evaluation

Self-modeling introduces a recursive question: how does the system evaluate its own evaluation method? Unrestricted recursion is neither necessary nor desirable in the MVP.

Use explicit depth, cost, time, and iteration limits. Terminate with an unresolved status when the budget is exhausted. Keep evaluation policies versioned and separate from the method being evaluated. Do not permit a candidate method to change its own acceptance criteria during a test. Reserve independent holdout data and external review for consequential capability claims.

A self-model must never be interpreted as authorization to acquire restricted data, expand privileges, or modify active code. Capability discovery and capability permission are different objects.

## 14. Testable hypotheses

| ID | Hypothesis | Baseline and evaluation | Falsification condition |
|---|---|---|---|
| H-RF-01 | Multi-locus investigation improves residual attribution | Compare with experience-only attribution on injected observation, mapping, and method faults; measure attribution precision and unresolved rate | No improvement at matched cost, or increased false attribution |
| H-RF-02 | Residual-first preservation improves later diagnosis | Compare retained residuals with immediate imputation or widening; measure recovery of known distinctions | No diagnostic gain or excessive resource cost |
| H-RF-03 | Execution-grounded self-models improve method selection | Compare with static method registry; measure task outcomes, cost, and inappropriate selections | No held-out benefit or worse safety outcomes |
| H-RF-04 | Qualified structural evolution preserves old capabilities | Compare branching, widening, and frozen structures on independent old/new cases and unsupported probes | Regression beyond predefined tolerance or no net benefit |
| H-RF-05 | Qualified method transfer reduces adaptation cost | Compare transferred candidates with target-only search at matched evaluation budget | No reduction in cost or inferior target performance |
| H-RF-06 | Bounded meta-level evaluation limits runaway computation | Compare fixed-budget and unbounded reference policies in a controlled simulator | Budget violations or unacceptable loss of task utility |

All hypotheses are unvalidated research proposals. Thresholds, datasets, and evaluation protocols must be fixed before comparative experiments. Report uncertainty, failures, and resource use alongside positive results.

## 15. MVP and research boundaries

MVP-0 can record explicit residuals, candidate loci, and deterministic diagnostic traces. MVP-1 can persist versioned capability claims and query execution records using the shared SI-SQL contracts. MVP-2 can test reuse across at least two domains without assuming that domain-specific qualification transfers. MVP-3 can investigate multi-perspective diagnostic directions. MVP-4 can evaluate qualified self-model and method evolution with rollback.

These stages extend the roadmap in SPEC-010; they do not redefine its acceptance gates. The initial implementation can use human-authored diagnostic policies and fixed perspectives. Autonomous generation of methods and perspectives remains a research goal.

Operational self-modeling is related to metareasoning, model-based diagnosis, active learning, and reflective software architectures. Its distinct proposed contribution is their integration with explicit residual objects, multi-granularity CCC, qualified calling paths, and constrained structural evolution. Comparative novelty and superiority require further literature review and experiments.

## 16. Relay invitation

We invite researchers to construct controlled fault-injection datasets, develop residual attribution benchmarks, compare method-selection policies, investigate self-model perspectives, and design independent evaluation mechanisms for evolving systems. Particularly valuable relays would identify conditions under which residual-first investigation is less effective than simpler methods.

The central principle is:

> Preserve the residual, investigate both the world model and the intelligence system, and qualify every proposed change before it becomes active intelligence.

## Related RDI documents

- [Structural residual discovery](../papers/RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [Two-Ways CCC and qualification](../papers/RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [Residual-driven evolution](../papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md)
- [Residual object specification](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md)
- [Evidence and execution contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [MVP architecture](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md)
- [Multi-perspective active observation](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md)
- [CCC branching and growth](../examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md)
- [Functional biomimicry](EXT-001-Functional-Biomimicry-of-Animal-Intelligence.md)

## Related research programs

- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer)
- [Growing Rule and Method Intelligence](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)

Repository links and planned figure references are supplied for integration; their availability has not been independently checked in this extension.
