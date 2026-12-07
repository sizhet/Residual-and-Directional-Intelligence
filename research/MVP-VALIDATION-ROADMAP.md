# RDI — MVP Validation Roadmap

**Residual and Directional Intelligence (RDI)**  
Research roadmap · v0.1.0 · Proposed, not an implementation completion report

## 1. Purpose and acceptance boundary

This roadmap converts the RDI research program into a sequence of independently reviewable engineering deliveries. It complements, rather than replaces, [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md), which governs acceptance contracts. The research objective is to turn historical experience into structural localization, residual discovery, directional guidance and qualified feedback, while investigating a reusable SI-SQL computing substrate.

The basic graduation-project target is MVP-0 through MVP-2. MVP-3 and MVP-4 are optional research extensions. SIDC (Structural Intelligence Data Computing) is a prospective bottom-up abstraction, not a prerequisite or a delivered platform. No stage is declared passed by this roadmap. The presence of specifications, examples or reference code does not establish integrated implementation or domain effectiveness.

## 2. Two coordinated implementation tracks

| Track | Primary responsibility | Deliverable |
|---|---|---|
| A — Application Intelligence | Experience, localization, residual, direction, qualification and feedback | Reproducible end-to-end workflows and domain adapters |
| B — SI-SQL Infrastructure | Typed operators, execution, provenance, storage and data locality | Shared executable contracts and measured computing experiments |

Track A provides concrete tasks that expose deficiencies in Track B. Track B supplies stable computing capabilities that can be reused by Track A. Neither track should independently expand into a general-purpose platform before a demonstrated need. A shared contract change requires review against both tracks; an adapter-specific semantic change does not automatically require a core change.

The intended flow is:

```text
Historical evidence -> Metric encoding -> Differential organization -> CCC
New observation -> Localization -> Two-Ways CCC -> Qualification -> Residual
Residual -> Direction proposal -> Independent authorization -> Feedback
Feedback -> Re-localization / re-evaluation -> Optional evolution proposal
```

The application loop is mandatory within the basic scope. Autonomous method evolution is not. SQL-facing contracts, the SI execution engine and physical storage are distinct layers. Database vendor, programming language and deployment environment remain open engineering decisions.

## 3. Stage and research traceability

| Stage | Canonical acceptance IDs | Principal benchmarks | Research protocols | Exit artifact |
|---|---|---|---|---|
| MVP-0 | AC-01–15 | BM01, BM02, BM04 | H01–H04 (reference scope) | Deterministic reference runner |
| MVP-1 | AC-16–24 | BM01, BM02, BM06 | H01–H04, H06, H11 | Integrated SI-SQL core and locality report |
| MVP-2 | AC-25–26 | BM03, BM04, BM12 | H05, H07, H08, H13 (bounded reuse) | Two domain workflows and held-out report |
| MVP-3 | AC-27–30 | BM04, BM05, BM07 | H09, H10, H12, H16 | Active multi-perspective experiment |
| MVP-4 | AC-31–34 | BM08–BM11 | H14, H15, H17, H18 | Qualified evolution and method experiments |
| Cross-project relay | Separate admission review | BM06, BM07, BM09, BM11, BM12 | H11–H13, H15, H18 | Candidate shared infrastructure extraction |

The AC identifiers are inherited from SPEC-010; BM, H and baseline identifiers are inherited from the research catalog. The mapping identifies work to begin, not evidence promotion or a requirement to demonstrate every advanced hypothesis at an earlier stage. Earlier mandatory gates remain prerequisites. In particular, H13 requires stronger evidence for its full SIDC claim than the bounded two-domain demonstration at MVP-2.

## 4. MVP-0 — Reference structural computing

**Track A:** implement fixed perspectives, numerical observations, a deterministic partition tree, scoped interval CCCs, masked distance, two-phase localization, finite inverse evaluation, typed residuals and deterministic direction proposals. A scripted controller and simulated observation feedback are sufficient.

**Track B:** implement a small reference library with explicit observation states, revision references, coverage, qualification outcomes and execution records. Use exhaustive comparison as the correctness oracle. An optimized index is not required. If a budget prevents exhaustive comparison, declare partial search rather than complete absence.

Start with EX-001–003. Use the six historical points from SPEC-010 and the fixed split A=5. Verify q=(2,3,Unknown) has coverage 2/3, retains the left candidate, and yields an undefined numerical C residual. Under the declared interval policy, C=8 gives residual zero; C=1 gives signed residual -7; acquisition failure retains missingness. Do not interpret any of these as a causal conclusion.

**Exit:** AC-01–15 pass, including state distinctions, safe candidate retrieval, finite inverse ambiguity, required-feature qualification and separation of direction proposal from action execution. Retain complete traces and reproducible fixtures. E2 reference evidence may be recorded for specific claims after execution and review, not for the entire system.

## 5. MVP-1 — SI-SQL core and data-local execution

Implement all thirteen operators in SPEC-008 with at least one working reference mode each:

| Work package | Operators |
|---|---|
| Encoding and comparison | SI_METRIC_ENCODE, SI_DISTANCE |
| Organization and reduction | SI_BUILD_DIFF_TREE, SI_UPDATE_TREE, SI_CCC |
| Localization and inverse evaluation | SI_LOCALIZE, SI_INVERSE_CCC |
| Residual and qualification | SI_RESIDUAL, SI_QUALIFY |
| Direction | SI_NEXT_OBSERVATION, SI_NEXT_ACTION |
| Cross-perspective and explanation | SI_COMPARE_PERSPECTIVES, SI_EXPLAIN |

The controller validates typed requests, pinned snapshots, policy, permissions and resource budgets. LLM proposals are optional and untrusted until validated; generated explanations are not execution evidence. Registry activation, authorization, execution and feedback remain control-plane operations. SI_UPDATE_TREE produces an inactive proposal, not an automatic mutation. Unsupported optional modes return explicit diagnostics.

Conduct a paired data-local versus extract-and-compute experiment using identical data, feature definitions, algorithms, tolerances and output requirements. Record physical execution boundaries, query plans where available, bytes transferred across the declared boundary, elapsed time, peak memory, hardware and software versions. Repeat runs under declared warm/cold conditions. Include setup and serialization costs or report them separately. Row-count reduction alone is not evidence of network savings. A negative speedup is a valid result.

**Exit:** AC-16–24 pass. The full reference workflow runs through the shared interface; results agree with the baseline within predeclared tolerance; authorization, replay, idempotency, inactive updates and evidence-linked explanation are demonstrated. No performance superiority is required. E3 evidence is limited to the integrated capabilities actually tested.

## 6. MVP-2 — Cross-domain application reuse

Suggested first domains are AI Geometrics (EX-004) and engineering failure analysis (EX-006). Legal evidence (EX-005) and SQL discovery (EX-007) are alternatives. EX-009 provides a simplified shared-calling-path laboratory; it does not replace independently designed domain workflows.

For each domain, freeze the adapter's feature semantics, units, observation states, perspective, metric, constraints, qualification policy and evidence cutoff before evaluation. Keep the thirteen core operator contracts unchanged. Record any domain-specific core branch, adapter effort, shared components and unsupported capabilities. Domain adapters may differ substantially without invalidating shared computational semantics.

Use held-out cases independent of training and tuning: spatial blocks or exploration targets for geometrics, equipment or failure episodes for engineering. Prevent correlated records and future evidence from leaking across splits. Use authorized archival or simulated feedback; no drilling, equipment modification or legal determination is required. Compare against the applicable strong baselines in BM03 and BM04. Report failures, abstentions, coverage, residual precision/recall where labels exist, direction utility and acquisition costs. If labels are unavailable, report the limitation rather than inventing ground truth.

**Exit:** AC-25–26 pass with two documented domain workflows covering localization, residual, direction, qualification and feedback. Synthetic held-out fixtures can establish bounded engineering reuse; independent real-domain evidence is needed for effectiveness claims at E4. Report both separately. The basic graduation-project acceptance declaration requires reviewed evidence for all three stages, not a favorable empirical result.

## 7. MVP-3 — Active observation and multi-perspective intelligence

Use EX-008 as a starting fixture. Register multiple fixed perspectives, explicit bridges and shared evidence dependencies. Compare single perspective, feature union, random acquisition, fixed-order acquisition and residual-directed acquisition under equal budgets. Separate discriminating observations from independent verification. Preserve contradictory candidate explanations without averaging incompatible semantics.

Demonstrate one observation that changes qualification and one that does not; include acquisition failures and stopping decisions. Measure task quality, ambiguity, acquisition cost and coverage. Do not reward residual suppression or fabricated observations. Optional bounded LLM calling-path composition and candidate SQL view generation may be evaluated under BM07 and BM05, but autonomous perspective activation is not required.

**Exit:** AC-27–30 pass. Report the comparative outcome without requiring superiority. Growing perspectives remain a separate qualification problem.

## 8. MVP-4 — Qualified structural and method evolution

Use EX-010 and EXT-002, EXT-006 and EXT-007 as research starting points. Compare frozen, widened, rebuilt and branched structures on independent new-task and historical regression sets. Deduplicate evidence and preserve unresolved attribution. Evaluate incremental updates against full recomputation wherever equivalence is claimed.

A CDE proposal pins its base revision, evidence, intended delta and affected capabilities. Independent validation precedes activation; stale base revisions are rejected or safely reconciled. Preserve rollback history and distinguish reversible structural changes from irreversible external effects.

For method learning, store actual calling paths, execution outcomes, failure conditions, costs and qualification evidence. A new data record alone is not a new method. Compare from-scratch learning, unadapted transfer and qualified active imitation. Measure adaptation and retention separately, including negative transfer and failed proposals. Self-modeling and federated retrieval are advanced experiments, not mandatory autonomous capabilities.

**Exit:** AC-31–34 pass for the applicable advanced scope, including successful activation and rollback, invalid proposal rejection, held-out method evaluation and concurrency handling. No automatic activation is required.

## 9. Bottom-up SIDC admission

RDI and MI-SESI share candidate computing roles but differ in domain semantics: observation and directional guidance versus temporal events, triggering and subject intervention. Extract a common component only after independently exercised reuse, semantic identity, correctness, structural sufficiency, execution integrity, effectiveness and evolution integrity are documented. A shared library or conventional SQL solution is a legitimate baseline. Retain domain-specific components when abstraction would erase essential distinctions.

MORR (Map–Organize–Reduce–Residual) is a candidate logical decomposition, not a required physical pipeline. Distributed CCC mergeability requires declared algebra, disjoint or deduplicated membership, completeness and provenance; mergeable statistics do not imply mergeable trees or residuals. SIDC admission requires a separate review beyond MVP-2 and does not require creating a new repository now.

## 10. Implementation order and deliverables

| Work package | Dependency | Reviewable output |
|---|---|---|
| W0 — Freeze contracts and fixtures | None | Versioned schema, test plan, acceptance manifest |
| W1 — Reference runner | W0 | MVP-0 code, oracle and trace |
| W2 — Shared interface | W1 | Thirteen operator tests, controller and storage |
| W3 — Locality experiment | W2 | Paired benchmark and environment report |
| W4 — First domain adapter | W2 | Held-out workflow and limitations |
| W5 — Second domain adapter | W2 | Independent workflow and reuse audit |
| W6 — Basic acceptance review | W3–W5 | AC-01–26 evidence bundle |
| W7 — Advanced experiments | W6 for acceptance | MVP-3/4 and cross-project relay reports |

W4 and W5 may proceed in parallel with W3 after the shared interface is stable. Exploratory advanced work may begin earlier but cannot waive earlier acceptance gates. No calendar estimates or staffing assumptions are imposed.

Suggested future implementation layout (not a change to the release inventory):

```text
implementation/
  core/        adapters/       controller/
  fixtures/    tests/          benchmarks/
  reports/     README.md
```

Every delivery includes source revision, environment lock or description, fixture manifest, test runner, machine-readable results, actual execution traces, benchmark configuration and limitations. Restricted data may be replaced by an authorized reproducibility fixture with the limitation explicitly recorded.

## 11. Acceptance records and gate integrity

Use PASS, FAIL and NOT_RUN as test outcomes. An exclusion requires explicit scope justification and review; it must not silently remove a mandatory test. Gate status is separate from claim evidence level. A passing contract test does not prove application effectiveness. A negative empirical comparison can satisfy the reporting obligation while challenging the hypothesis.

Example record (illustrative, not executed):

```json
{
  "test_id": "AC-21",
  "stage": 1,
  "implementation_revision": null,
  "input_snapshot": null,
  "expected": "data-local and extraction results agree within declared tolerance",
  "actual": null,
  "status": "NOT_RUN",
  "evidence_refs": [],
  "reviewer": null
}
```

The following reference check demonstrates only the gate bookkeeping rule for the basic stages. It is not an implementation test suite or a replacement for independent review.

```python
required = {0: set(range(1, 16)), 1: set(range(16, 25)),
            2: set(range(25, 27))}

def ready(stage, records):
    ids = set().union(*(required[s] for s in range(stage + 1)))
    return all(records.get(i, {}).get('status') == 'PASS'
               and bool(records[i].get('evidence_refs'))
               for i in ids)

assert not ready(0, {})
mock = {i: {'status': 'PASS', 'evidence_refs': ['synthetic-placeholder']}
        for i in range(1, 27)}
assert ready(2, mock)
mock[7]['status'] = 'FAIL'
assert not ready(2, mock)
mock[7]['status'] = 'PASS'
mock[21]['evidence_refs'] = []
assert not ready(2, mock)
assert ready(0, mock)
assert not ready(1, mock)
```

Mock records are not acceptance evidence. A production gate must additionally verify evidence identity, scope, reviewer authority, provenance, exclusions and consistency of implementation revisions.

## 12. Risks, fallback and research relay

| Risk | Bounded fallback | Relay |
|---|---|---|
| Unsafe partial-observation indexing | Exhaustive oracle; declare incomplete searches | RP01 |
| Reduction loses rare structure | Preserve membership and drill-down | RP02, RP07 |
| Residual attribution ambiguous | Retain competing hypotheses and abstain | RP03 |
| Utility not calibrated | Transparent rule and equal-budget comparison | RP04 |
| SQL execution not physically local | Report measured boundary and negative result | RP05 |
| Cross-domain semantics diverge | Keep adapter-specific semantics; review core changes | RP06, RP10 |
| Evolution harms prior capability | Reject proposal or rollback | RP08 |
| Feedback affected by intervention | Preserve action and subject provenance | RP09 |

Record failed experiments as research residuals. A relay bundle includes the high-water mark, reproducible inputs, counterexample, next experiment, resource constraints and return contract. P0 engineering questions require bounded solutions, not universal theoretical closure. Reopen a gate when a relevant regression or counterexample invalidates its evidence.

## 13. Research governance and final acceptance

The stage reviewer should be independent of the proposed change where practical; otherwise disclose the review arrangement. Freeze acceptance thresholds before evaluating held-out data. Report computational correctness, application effectiveness and infrastructure generality independently. Update the claim registry only when the evidence supports a specific revision and scope. Never promote all claims because one benchmark passes.

The release of v0.1.0 is a specification-first research milestone, not a completed graduation project. The next engineering milestone is a reproducible MVP-0 reference runner. The basic project is complete only after reviewed MVP-0, MVP-1 and MVP-2 gates. Further research should grow from observed residuals rather than expanding the initial acceptance boundary.

Related documents:
- [Claims and evidence](CLAIMS-AND-EVIDENCE.md)
- [Structural claims registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and related work](BASELINES-AND-RELATED-WORK.md)
- [Open questions](OPEN-QUESTIONS.md)
- [Open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md)
- [Benchmarks and evaluation metrics](BENCHMARKS-AND-EVALUATION-METRICS.md)
- [SI-SQL API](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [Execution contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)

**Build a bounded working loop, qualify its evidence, reuse its demonstrated capabilities, and let remaining residuals determine the next stage of growth.**
