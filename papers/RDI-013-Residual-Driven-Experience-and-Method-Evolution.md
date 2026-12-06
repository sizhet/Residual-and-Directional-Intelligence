# RDI-013 — Residual-Driven Experience and Method Evolution

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; empirical validation pending  
**Dependencies:** RDI-003 through RDI-012; SPEC-003, SPEC-005, SPEC-007, SPEC-009, SPEC-010

![Residual-driven experience and method growth](../figures/Fig-012-Residual-Driven-Experience-and-Method-Growth.png)

## Abstract

Residual and Directional Intelligence (RDI) addresses three related questions: What have I missed? What should I do next? What should the intelligence system itself learn? This paper develops the third question into a structural learning architecture. A residual is not merely a discrepancy to eliminate: it may reveal a limitation of historical experience, a metric representation, a CCC, an organizational plane, a rule, or a method of obtaining and qualifying evidence. We propose a feedback-controlled architecture in which residuals trigger candidate structural changes, Two-Ways CCC supports their qualification, and Constrained Delta Evolution (CDE) governs reversible updates. Experience learning and method learning are separated but coupled through evidence and execution traces. The architecture preserves counterexamples and unresolved alternatives rather than treating every discrepancy as a reason to overwrite existing knowledge. A minimal numerical example and an incremental validation roadmap illustrate the proposal. No autonomous learning performance or convergence guarantee is claimed.

**Keywords:** structural residual, differential tree, CCC, Two-Ways CCC, method learning, CDE, active imitation, SI-SQL, Calling Path, experience evolution.

## 1. From guidance to self-improvement

RDI-005 establishes residual discovery, RDI-006 establishes experience qualification, and RDI-007 establishes directional guidance. RDI-008 extends guidance to active observation, while RDI-009 and RDI-012 extend the calling space to multiple perspectives and hybrid LLM–SI execution.

A system that repeatedly performs these operations without retaining what it learns is useful but structurally static. A growing system must distinguish a successful answer from a successful learning event. The former resolves a task; the latter produces a qualified change that improves a reusable intelligence asset.

The central proposal is:

> Discover residuals in the world model and in the method of discovering residuals; qualify the resulting structural changes before making them reusable.

The distinction matters because a missing measurement may require only another observation, whereas a recurring failure to request that measurement may reveal a method residual. A novel observation may require an additional branch of experience, whereas a recurring inability to distinguish branches may require a new metric or perspective.

## 2. Two coupled learning loops

| Loop | Primary object | Feedback | Candidate change |
|---|---|---|---|
| Experience learning | Observations, CCCs, rules, differential trees | New evidence and counterexamples | Append, refine, split, merge, restrict |
| Method learning | Calling Paths, observation policies, qualification methods | Execution traces and comparative outcomes | Reorder, substitute, insert, branch, transfer |

The loops share evidence but do not share automatic acceptance criteria. An observation can be valid even when the method that acquired it is inefficient. A method can be efficient on a benchmark while relying on an experience structure that is inappropriate for a particular task.

```mermaid
flowchart TD
 A[Observation and task] --> B[Localization and Two-Ways CCC]
 B --> C[Residual and direction]
 C --> D[Authorized observation or action]
 D --> E[Evidence and execution trace]
 E --> F[Experience residual attribution]
 E --> G[Method residual attribution]
 F --> H[Candidate experience delta]
 G --> I[Candidate method delta]
 H --> J[Qualification and CDE governance]
 I --> J
 J --> K[Versioned intelligence assets]
 K --> B
 J --> L[Unresolved residual registry]
```

The feedback arrow represents a subsequent invocation using qualified versions, not an uncontrolled mutation during an active computation.

## 3. Residual attribution before evolution

The six residual classes defined in RDI-005—Missing, Deviation, Contradiction, Sequence, Coverage and Novelty—describe what is detected. Attribution describes where an explanation or repair may reside. These are separate dimensions.

| Attribution target | Illustrative residual | Candidate response |
|---|---|---|
| Observation | Required field unknown | Request measurement |
| Evidence quality | Conflicting instrument readings | Verify calibration and provenance |
| Metric mapping | Distance dominated by unit mismatch | Revise normalization candidate |
| Experience structure | Repeated qualified counterexamples | Restrict or branch CCC |
| Perspective | Relevant relation not represented | Propose additional view |
| Method | Repeated low-value calls | Revise Calling Path |
| Environment | Previously stable relationship changes | Investigate temporal regime |

Attributions are hypotheses, potentially overlapping. An observed contradiction is not proof that the CCC is defective. Conversely, a successful fit is not proof that a method is generalizable. The system must preserve unresolved attribution alternatives and distinguish unavailable evidence from negative evidence.

## 4. Evolution objects and contracts

A minimal evolution proposal should be a first-class object rather than an unrecorded side effect.

```yaml
proposal_id: EP-001
base_snapshot: S-017
residual_refs: [R-041, R-042]
target_type: CCC
operation: split
attribution_status: candidate
preconditions: [compatible_perspective, verified_evidence]
change_payload_ref: DELTA-001
validation_plan_ref: VP-001
scope: synthetic_lab
status: proposed
rollback_ref: S-017
```

The object must identify affected assets, their versions, evidence lineage, dependencies, expected improvement, regression checks, and authorization requirements. It must also retain negative validation results. A failed proposal is potentially useful method-learning evidence.

Proposed lifecycle: proposed → staged → evaluated → accepted or rejected; accepted versions may subsequently be superseded or retired. An inconclusive evaluation remains staged or deferred. Acceptance is scoped and versioned, never a universal claim of validity.

## 5. Experience growth through differential organization

A differential tree provides a candidate organizational structure for locating where new evidence changes an existing body of experience. The relevant change may be local, ancestral, or cross-plane. CCC summaries provide commonality; node and link differences retain evidence that should not disappear during reduction.

Candidate operations include appending a qualified observation, updating sufficient statistics, refining a local CCC, restricting an applicability condition, splitting a subtree, merging compatible branches, and rebuilding an affected perspective. These are implementation candidates, not an exhaustive definition of SI evolution.

A local update should preserve unaffected branches where possible. However, a changed normalization, partition rule or shared dependency may invalidate a larger portion of the tree. Dependency analysis must precede any claim of local recomputation.

For a numerical CCC represented by count n and sum s, appending a distinct qualified value x yields n'=n+1 and s'=s+x. The updated mean is s'/n'. This is an illustrative mergeable summary, not a general CCC definition. A mean cannot preserve multimodality, constraints, or counterexamples by itself. More expressive CCCs may require evidence replay or different merge contracts.

## 6. Counterexample-driven branching

A counterexample can be more informative than another confirming observation, provided that its provenance and applicability are established. The proposed branch workflow is:

1. Detect a residual against a qualified candidate CCC.
2. Verify measurement and representation compatibility.
3. Search for alternative existing CCCs and relevant contexts.
4. Test whether the apparent contradiction reflects a missing condition.
5. Stage a restriction, split, or new branch only when supported.
6. Compare the staged structure against the incumbent on independent evidence.
7. Commit, defer, or reject the change while retaining its lineage.

A singleton novelty should ordinarily remain a candidate observation or provisional branch rather than an established experience class. Rare but consequential evidence must remain retrievable even when support is insufficient for promotion. Branch creation thresholds are domain-specific and should be evaluated against both missed novelty and fragmentation.

## 7. Two-Ways CCC as an evolution qualification mechanism

Forward CCC computes conditional expectations or compatible structures under a candidate experience model. Inverse CCC searches for conditions, explanations, missing observations or alternative structures consistent with the evidence. The reverse operation is not assumed to be a mathematical inverse or uniquely solvable.

For evolution, forward computation asks whether the revised structure accounts for relevant evidence without destroying previously qualified behavior. Reverse computation asks which conditions would make the observed residual compatible with the incumbent or candidate structure, and what evidence could discriminate the alternatives.

For example, a rule A AND B → C may fail when A is observed but B is unknown. Inverse reasoning should preserve B as a possible missing condition rather than immediately reject the rule. If A and B are verified and C is contradicted, the rule may require restriction, branching, or rejection. Boolean combinations of CCCs are a research extension; their semantics and qualification must be explicit.

Neither direction establishes causality by itself. Intervention claims require appropriate causal evidence and domain-specific validation.

## 8. CDE and reversible structural change

Constrained Delta Evolution supplies a governance pattern: construct a candidate delta against a known base, evaluate it under explicit constraints, and commit only a qualified change.

Let S be a versioned intelligence snapshot, Δ a proposed change, and S' = Apply(S, Δ) a staged snapshot. Qualification is a predicate Q(S, S', E, C), where E denotes evaluation evidence and C denotes acceptance constraints. Commit requires Q to pass, authorization to be valid, and the base version to remain compatible. An inconclusive Q does not imply acceptance.

Constraints may include evidence integrity, semantic compatibility, held-out performance, regression tolerance, resource limits and authorization. Multiple objectives may remain incomparable; a Pareto improvement is not required for every domain, but tradeoffs must be disclosed.

Rollback restores a logical version or applies a compensating delta. It does not undo physical measurements or external actions. Historical evidence and execution traces should remain append-only where feasible, subject to lawful retention and deletion requirements.

## 9. Worked example: from residual to candidate branch

Use the synthetic experience family introduced in RDI-001:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The low-A branch has C range [8,9] and mean 25/3. A new partial observation o=(2,3,Unknown) localizes to that branch. The missing C is an observation residual, not a contradiction. If C is measured as 8, the branch receives supporting evidence and its mean becomes 33/4=8.25, assuming the record is distinct and qualified.

Consider instead an independent scenario in which C is measured as 1. The distance to the nearest endpoint of the expected C interval is 7. This triggers investigation, not automatic splitting. Suppose a newly measured context variable Z is 1 for this observation and verified as 0 for h1–h3. Additional independent synthetic observations (2,4,2,Z=1) and (3,3,1,Z=1) suggest a candidate context-conditioned branch.

| Candidate | Prediction for C | Status |
|---|---|---|
| Incumbent low-A CCC | [8,9] | Existing scope requires review |
| Low-A, Z=0 | [8,9] | Candidate restriction |
| Low-A, Z=1 | [1,2] | Candidate branch |
| Low-A, Z unknown | Multiple alternatives | Request Z or preserve uncertainty |

A held-out synthetic record (2,3,2,Z=1) has interval deviation 6 under the incumbent and 0 under the candidate. A held-out record (3,4,8,Z=0) has deviation 0 under both. These two checks illustrate the mechanics of qualification, not statistical evidence of generalization. The example does not establish that Z causes C or that the branch should be promoted in a real system.

## 10. Method residuals and Calling Path learning

A Calling Path is an executable structure of typed operations, dependencies, guards, outputs and evidence references. It is not a transcript of hidden model reasoning. A method residual arises when an observed execution differs from a qualified expectation about correctness, coverage, cost or applicability.

In the example, a method that always requests C before checking Z may become inefficient if Z is cheap to observe and strongly discriminates candidate branches. A revised method could request Z first, then select a context-appropriate CCC, and request C when required by the task. This is a candidate policy, not a license to replace measurement with prediction.

Compare two illustrative methods:

| Method | Calling sequence | Cost units |
|---|---|---:|
| M0 | Measure C; measure Z when contradiction occurs | 5 + 1 when both needed |
| M1 | Measure Z; qualify branch; measure C when required | 1 + 5 when both needed |

If both observations are mandatory, neither method saves measurement cost. If the task is only to select a provisional context branch, M1 may avoid a C measurement, subject to qualification. Evaluation must use the same task requirements and stopping rules; otherwise apparent efficiency gains are invalid.

Calling Path revisions can insert or remove calls, reorder independent calls, substitute operators, introduce guards, or branch by residual type. Each change needs typed compatibility, authorization and outcome validation.

## 11. Growing rules, imitation and transfer

GRMI motivates treating rules as growing intelligence objects. IBMT motivates active imitation and method transfer. DGML-IFL motivates counterexample-driven localization of method changes. These are conceptual dependencies, not evidence that the proposed RDI integration has been implemented.

A reusable method may be discovered by comparing successful and unsuccessful paths, imitating a qualified path from another task, or asking an LLM to propose a candidate revision. Transfer requires explicit mapping of roles, units, constraints and success criteria. Surface similarity is insufficient.

For example, the method pattern “observe the cheapest discriminating feature before an expensive test” may transfer from mineral exploration to engineering diagnostics. The actual feature, cost, safety constraints and evidence requirements differ. The transferable object is the qualified method pattern, not the source-domain conclusion.

Granularity Relay allows transfer at the level of an operator, a guarded subpath, a complete method, or a higher-level strategy. The receiving system should choose the smallest adequate transfer unit and retain source provenance.

## 12. Perspective evolution

A perspective residual occurs when the existing representation cannot express a distinction relevant to the task. The context variable Z in Section 9 illustrates a candidate new dimension. In a SQL setting, a new view may expose a relationship previously absent from the observation space.

A generated view must be checked for join cardinality, missing-value semantics, temporal leakage, access permissions, unit consistency and compatibility with the task. It should receive its own identifier and version. A new perspective does not silently replace an existing one, and cross-perspective conclusions require qualified mapping.

The MVP uses registered, fixed perspectives. Dynamic generation and selection of perspectives remain advanced research targets.

## 13. SI-SQL and in-situ evolution

RDI-011 defines the candidate SI-SQL vocabulary. This paper reuses it rather than introducing a new core API family. SI_RESIDUAL and SI_QUALIFY can produce evidence for proposals; SI_BUILD_DIFF_TREE and SI_UPDATE_TREE can support staged structural changes; SI_COMPARE_PERSPECTIVES can support representation evaluation; SI_EXPLAIN can expose lineage.

The following SQL is illustrative relational metadata, not an implemented dialect or executable SI engine:

```sql
CREATE TABLE evolution_proposal (
  proposal_id VARCHAR(64) PRIMARY KEY,
  base_snapshot_id VARCHAR(64) NOT NULL,
  target_id VARCHAR(64) NOT NULL,
  operation VARCHAR(32) NOT NULL,
  delta_ref VARCHAR(128) NOT NULL,
  validation_ref VARCHAR(128),
  status VARCHAR(24) NOT NULL
);
CREATE TABLE proposal_evidence (
  proposal_id VARCHAR(64) NOT NULL,
  evidence_id VARCHAR(64) NOT NULL,
  evidence_role VARCHAR(32) NOT NULL,
  PRIMARY KEY (proposal_id, evidence_id, evidence_role)
);
```

A production schema would additionally enforce foreign keys, version compatibility, access controls, lifecycle transitions and transactional commit rules. Physical execution may use database functions, external workers or a hybrid engine. Data locality is a measured property, not a consequence of SQL syntax.

## 14. Reference control algorithm

```text
EVOLVE(snapshot, feedback, budget):
    verify provenance and task scope
    residuals = discover_residuals(snapshot, feedback)
    hypotheses = attribute(residuals, snapshot)
    preserve unresolved hypotheses
    for proposal in bounded_candidates(hypotheses, budget):
        if not preconditions_hold(proposal): continue
        staged = apply_to_isolated_snapshot(snapshot, proposal.delta)
        result = evaluate(staged, snapshot, independent_evidence,
                          regression_constraints, resource_budget)
        record(proposal, result)
        if result.passes and authorized(proposal):
            commit_if_base_compatible(staged)
            return committed_version
    return unchanged_snapshot_with_residual_registry
```

The algorithm is a control skeleton. Candidate generation, evidence independence, validation thresholds and conflict resolution require domain-specific implementations. After a commit, remaining proposals must be revalidated against the new base. Bounded search and explicit stopping conditions prevent an endless self-revision loop.

## 15. Failure modes and safeguards

| Failure mode | Safeguard |
|---|---|
| Noise-driven branch explosion | Provenance checks, minimum support or provisional branches |
| Catastrophic loss of rare evidence | Retain counterexamples and replay references |
| Feedback contamination | Separate predicted, observed and intervention-generated evidence |
| Evaluation leakage | Temporal or group-aware holdout and frozen evaluation protocol |
| Self-confirming method selection | Independent checks and competing methods |
| Uncontrolled LLM-generated changes | Typed contracts, staging, authorization and regression tests |
| Stale concurrent updates | Version checks and transactional conflict handling |
| Unbounded compute | Explicit budgets, candidate limits and stopping conditions |

The system must also account for selection bias: an active observation policy changes which evidence becomes available. Missing observations cannot be treated as random without justification. Method evaluation should record the acquisition policy and compare against appropriate baselines.

## 16. MVP validation and acceptance

MVP-0 establishes a reproducible synthetic residual-to-proposal lab. MVP-1 implements core SI-SQL contracts and compares incremental with full recomputation. MVP-2 demonstrates reuse across at least two domains without changing the core operator semantics. These are the basic program milestones. MVP-3 extends multi-perspective active observation; MVP-4 investigates qualified autonomous structural and method growth.

For this paper, an early lab passes when it preserves the original snapshot, records residual attribution alternatives, stages a candidate branch, evaluates both incumbent and candidate on separate evidence, rejects an intentionally invalid proposal, and reproduces the accepted or deferred decision from the recorded inputs. Rollback must restore the prior logical structure. A method revision must be evaluated against an unchanged task contract.

Metrics include held-out residual error, false promotion rate, missed novelty, branch count, regression rate, evidence retention, recomputation cost, observation cost and method success under fixed budgets. Report raw counts and uncertainty where appropriate. A small synthetic lab demonstrates mechanics only.

## 17. Testable hypotheses

| ID | Hypothesis | Baseline and falsification |
|---|---|---|
| H13-1 | Qualified branching improves prediction on context-dependent evidence | Static CCC; falsified if held-out improvement is absent or regressions exceed preset tolerance |
| H13-2 | Local CDE updates reduce computation for localized changes | Full rebuild; falsified if equivalent outputs cannot be maintained or cost is not reduced |
| H13-3 | Bidirectional attribution reduces incorrect experience revisions | Observation-only attribution; falsified if false promotions do not decrease at comparable novelty recall |
| H13-4 | Calling Path learning improves task utility under equal budgets | Fixed path; falsified if gains disappear on held-out tasks or required evidence coverage declines |
| H13-5 | Qualified method transfer reduces adaptation effort across domains | From-scratch method construction; falsified if validation-adjusted effort is not reduced or target quality declines |

Thresholds, sample sizes and evaluation protocols must be registered before empirical tests. No hypothesis is marked validated in this release.

## 18. Research boundaries and conclusion

The proposal does not establish a universal CCC update algebra, automatic causal discovery, convergence of self-modifying methods, or superiority to existing learning systems. Distributed mergeability, dynamic perspectives, long-tail preservation and cross-domain method transfer remain open problems. Comparison with incremental learning, concept-drift detection, case-based reasoning and active learning is necessary to determine where the structural approach offers measurable benefits.

RDI's growth objective is not to eliminate every residual. It is to preserve residuals as evidence of the limits of current intelligence, allocate investigation resources, and convert qualified findings into reusable structural changes.

**Learn from the residual, evolve the appropriate structure, and preserve the evidence that justifies the change.**

The next paper, [RDI-014](RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md), examines how demonstrated reuse of these primitives in RDI and MI-SESI may support the bottom-up emergence of Structural Intelligence Data Computing (SIDC).

## Related research and repository navigation

- [RDI-005 — Structural Residual Discovery](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [RDI-006 — Two-Ways CCC](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [RDI-012 — Hybrid Calling Intelligence](RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-010 — Residual-Driven CCC Branching and Growth](../examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Growing Rule and Method Intelligence](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)
- [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer)

Related repositories are conceptual references; their current release status and contents have not been independently checked for this manuscript. Relative links include planned assets of the RDI v0.1.0 repository.
