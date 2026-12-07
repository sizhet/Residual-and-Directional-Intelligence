# Open Residuals and Relay

**Residual and Directional Intelligence (RDI) — v0.1.0**  
Research coordination document | Proposed, specification-first

## 1. Purpose and research high-water mark

RDI investigates how historical experience can be organized into structural knowledge that supports three questions: What have I missed? What should I do next? What should the intelligence system itself learn?

The current research high-water mark is a proposed architecture linking metric observations, differential organization, multi-granularity CCC, two-phase localization, Two-Ways CCC, residual discovery, directional guidance, qualification and constrained evolution. SI-SQL provides a candidate executable interface; MORR (Map–Organize–Reduce–Residual) provides a candidate decomposition of structural computing. Neither is yet a demonstrated general-purpose infrastructure.

This document converts unresolved questions into bounded research handoffs. It complements [Open Questions](OPEN-QUESTIONS.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md). It does not replace their identifiers or promote their evidence grades.

A high-water mark is the best currently documented understanding, including its limitations, not the strongest claim ever made. A useful relay preserves both what has been achieved and what remains unresolved.

## 2. Research residual versus open question

An open question identifies a knowledge gap. A research residual identifies a specific mismatch between a desired capability, a current representation or method, and available evidence. A relay package makes that mismatch actionable for another researcher, implementation team or AI-assisted workflow.

A residual may arise from missing evidence, deviation, contradiction, sequence, coverage or novelty. These six categories retain the vocabulary of the RDI residual specification. Research-level attribution is a separate axis: observation, experience, representation, method, capability, or unresolved/joint attribution. These are investigation loci, not new mandatory core residual types.

A missing benchmark is not evidence that a method fails. A failed experiment is not automatically evidence against the underlying theory. An implementation defect, inappropriate baseline, invalid bridge or insufficient sample may explain the result. Preserve the original observation while investigating its attribution.

## 3. Relay package contract

A proposed package should contain:

- Stable package ID and revision, source release or commit, question references and relevant claim/protocol references.
- High-water mark: established definitions, bounded results, assumptions, and explicit evidence grades.
- Residual statement: expected capability, observed limitation, evidence references and competing explanations.
- Reproduction bundle: fixture or authorized data reference, code, environment, parameters, execution trace and known failures.
- Candidate direction: next bounded experiment, baseline, budget, required skills and expected deliverable.
- Qualification criteria: correctness, effectiveness, safety, regression and falsification conditions as applicable.
- Ownership and provenance: contributor attribution, access conditions, license, dependencies and review responsibility.
- Return contract: actual outcomes, negative results, new residuals, proposed revisions and unresolved issues.

A package may be useful even when incomplete. Missing required inputs must be explicit; a package with unresolved prerequisites is not execution-ready. A proposed experiment is not an authorized action.

## 4. Initial relay portfolio

The following ten candidate packages cover the 24 existing open questions. Their IDs are planning identifiers (`RDI-RP01`–`RDI-RP10`), not already published Relay Pieces. Priority indicates research sequencing, not scientific importance. P0 packages may contain later-stage subquestions; only their bounded MVP deliverables are mandatory.

| Package | Research focus | Questions | Protocols | Priority |
|---|---|---|---|---|
| RDI-RP01 | Observation semantics and safe localization | Q01, Q04 | H01, H02, H06 | P0 |
| RDI-RP02 | Differential organization and sufficient reduction | Q02, Q03 | H02, H05 | P0 |
| RDI-RP03 | Residual attribution and Two-Ways CCC | Q05–Q08 | H02, H07 | P0 |
| RDI-RP04 | Direction, utility and stopping | Q09, Q10 | H03, H08, H10 | P0 |
| RDI-RP05 | SI-SQL contracts and in-situ execution | Q13, Q16 | H04, H11, H12 | P0 |
| RDI-RP06 | Multi-perspective and growing representations | Q12, Q19 | H09, H16 | P1 |
| RDI-RP07 | MORR and distributed structural mergeability | Q14, Q15 | H04, H11, H13 | P1 |
| RDI-RP08 | Branching, method identity and active imitation | Q17, Q18, Q20 | H12, H14, H15 | P1 |
| RDI-RP09 | Intervention, self-modeling and research governance | Q11, Q21, Q24 | H17, H14 | P2 |
| RDI-RP10 | Federated retrieval and SIDC extraction | Q22, Q23 | H13, H18 | P2 |

## 5. P0 relay packages: bounded engineering foundations

### RDI-RP01 — Observation semantics and safe localization

**High-water mark:** Explicit observation states and masked comparisons distinguish unknown values from observed zero. Pair-dependent masked distance is not generally a metric.

**Residual:** Efficient pruning may exclude relevant candidates when dimensions are missing or comparison masks differ.

**Next experiment:** Build an exhaustive oracle over small fixtures, then compare any proposed index against it across missingness patterns, ties and zero comparable dimensions. Use B01/B04.

**Return:** A reproducible candidate-set comparison, coverage diagnostics, and a proof or counterexample for each pruning rule. MVP acceptance requires no silent candidate loss under declared exhaustive semantics; optimized search may remain deferred.

### RDI-RP02 — Differential organization and sufficient reduction

**High-water mark:** Local intervals can preserve distinctions erased by a global interval. This is a bounded counterexample, not universal superiority of trees.

**Residual:** The correct granularity and sufficient CCC representation depend on the task, data distribution and cost.

**Next experiment:** Compare global summaries, fixed partitions, hierarchical clustering and differential organization under equal data and memory budgets (B03). Include rare groups and overlapping distributions.

**Return:** A fixed partition reference implementation for MVP, plus a reduction-loss report. Adaptive granularity is a later extension. Record cases where global summaries are sufficient or preferable.

### RDI-RP03 — Residual attribution and Two-Ways CCC

**High-water mark:** Forward CCC provides conditional expectations; inverse CCC retrieves candidate conditions. Compatibility is distinct from qualification and causation.

**Residual:** A deviation may originate in acquisition, representation, experience or their interaction; inverse inference may be non-unique.

**Next experiment:** Construct fixtures with acquisition failure, contradictory evidence, incorrect mapping, novel observations and multiple inverse solutions. Compare forward-only and qualified case-based alternatives (B05).

**Return:** Typed residuals, candidate attributions, explicit unknowns and qualification records. MVP must retain ambiguity and avoid automatic structural updates; causal identification remains open.

### RDI-RP04 — Direction, utility and stopping

**High-water mark:** OBSERVE, ACT, RE_LOCALIZE and EVOLVE distinguish candidate directions; authorization is separate from recommendation.

**Residual:** A large residual need not justify a costly action. A compatible observation need not justify stopping.

**Next experiment:** Compare fixed, random, uncertainty-based and value-of-information policies under matched budgets (B06/B08). Use a deterministic bounded policy for the initial implementation; include unavailable observations and abstention.

**Return:** Candidate rankings, cost accounting, acquisition outcomes, stop reasons and rejected actions. No external action is executed without independent authorization. Advanced utility calibration remains P1.

### RDI-RP05 — SI-SQL contracts and in-situ execution

**High-water mark:** The 13 proposed core operators and shared execution envelope define a logical interface, not a chosen physical engine.

**Residual:** SQL syntax does not establish data locality, correctness, security or cross-domain reuse.

**Next experiment:** Implement the bounded core contracts, compare centralized and pushed-down aggregation using identical snapshots (B02/B09), and measure actual transferred bytes, latency and resource use. Validate read-only parameterized access, version pins, incomplete results and trace integrity.

**Return:** Contract conformance tests, execution plans, reproducible measurements and domain adapter boundaries. A reference SQL engine may be selected by the implementer; no particular engine is mandated here.

## 6. P1 relay packages: growing structural and method intelligence

### RDI-RP06 — Multi-perspective and growing representations

Start from fixed registered perspectives and explicit bridges. The residual is that high local coverage can coexist with inadequate discrimination. Compare single views, feature unions, fixed feature selection and bounded candidate view generation (B07/B14). Test shared-evidence duplication, join fan-out, temporal leakage and conflicting candidate sets. Return versioned view proposals, independent holdout results, lineage and regression tests. Never activate generated SQL solely because it executes successfully.

### RDI-RP07 — MORR and distributed structural mergeability

Start from mergeable count/sum/min/max statistics over disjoint partitions. The residual is that mergeable summaries do not establish mergeability of adaptive trees, local CCC semantics or residuals. Compare centralized and partitioned execution with skew, retries, missing partitions and incompatible revisions (B09/B11). Return algebraic conditions, completeness manifests, measured costs and counterexamples. Preserve rare structure; do not add residuals across incompatible candidate scopes.

### RDI-RP08 — Branching, method identity and active imitation

Start from explicit calling paths, candidate CDE revisions and structural role alignment. The residual is that a reusable operator or executable path does not prove transferable method effectiveness. Compare frozen, widened, rebuilt and branched structures; compare from-scratch, unadapted and qualified transfer (B10/B12/B13). Return independent target-domain outcomes, adaptation costs, negative transfer cases and historical retention metrics. Preserve failed methods as evidence, not active defaults.

## 7. P2 relay packages: long-term collective research

### RDI-RP09 — Intervention, self-modeling and research governance

Distinguish external changes, system-induced changes and other subjects' interventions. Actual execution evidence may support a capability self-model, but does not establish causal attribution or consciousness. Compare static capability declarations with trace-based diagnosis (B15), and design controlled or observational causal studies with explicit assumptions. Return a bounded capability registry, attribution uncertainty, independent review and research claim revision proposals. H17 covers self-modeling; intervention and research self-application require additional dedicated protocols before effectiveness claims can be tested.

### RDI-RP10 — Federated retrieval and SIDC extraction

Use local method residuals as candidate addresses for external method experience. The Mountain-Echo Search calling/echoing/grouping analogy motivates selective retrieval, not a proven routing algorithm. Compare local, non-directed and centralized retrieval (B16), and independent implementations versus shared libraries (B11). Return retrieval cost, relevance, target qualification and infrastructure admission evidence. RDI and MI-SESI should retain domain-specific semantics; SIDC extraction is conditional on demonstrated reuse and effectiveness, not a prerequisite for either MVP.

## 8. Relay lifecycle and return governance

Proposed states: DRAFT, READY, IN_PROGRESS, RETURNED, UNDER_REVIEW, ACCEPTED_WITHIN_SCOPE, DEFERRED and SUPERSEDED. A returned negative result can be accepted as a useful research contribution. Acceptance of a relay deliverable is distinct from acceptance of its scientific hypothesis or activation of its implementation.

Pin the base revision before work begins. Record changes as immutable candidate deltas. Review stale bases, overlapping contributions, incompatible assumptions and regression results before merging. A rejected proposal remains part of the research history. Reopening a package creates a new revision rather than erasing earlier results.

Do not transfer restricted data or credentials. Provide authorized access references or synthetic fixtures where appropriate. Record contributor credit and licenses. AI-generated summaries are navigation aids, not substitutes for source evidence or actual execution traces.

For interoperable provenance, W3C PROV-DM (2013) offers an established model of entities, activities and responsible agents: https://www.w3.org/TR/2013/REC-prov-dm-20130430/. A future relay manifest may map its artifacts, experiments and contributors to those concepts. No PROV conformance is claimed.

## 9. Minimal machine-readable handoff

The following JSON is illustrative, not a record of a completed relay. The release tag and actual artifact digests must be resolved when a package is issued.

```json
{
  "package_id": "RDI-RP01",
  "revision": 1,
  "status": "DRAFT",
  "base_release": "v0.1.0",
  "base_commit": null,
  "question_refs": ["RDI-Q01", "RDI-Q04"],
  "protocol_refs": ["RDI-H01", "RDI-H02", "RDI-H06"],
  "high_water_mark": "Masked comparison with explicit coverage",
  "residual": "Safe pruning under variable observation masks remains unresolved",
  "next_experiment": "Compare candidate sets against exhaustive enumeration",
  "baseline_refs": ["B01", "B04"],
  "budget": {"max_fixture_cases": 100},
  "required_artifacts": ["fixture", "reference_code", "execution_trace", "counterexamples"],
  "evidence_grade_change": null,
  "authorization": "NOT_GRANTED"
}
```

## 10. Reference portfolio integrity check

This standard-library Python example verifies coverage of question IDs and demonstrates that package readiness is separate from scientific qualification. It is not a relay scheduler or an empirical test of RDI.

```python
packages = {
    'RP01': [1, 4], 'RP02': [2, 3], 'RP03': [5, 6, 7, 8],
    'RP04': [9, 10], 'RP05': [13, 16], 'RP06': [12, 19],
    'RP07': [14, 15], 'RP08': [17, 18, 20],
    'RP09': [11, 21, 24], 'RP10': [22, 23]
}
covered = [q for group in packages.values() for q in group]
assert len(packages) == 10
assert sorted(covered) == list(range(1, 25))

def readiness(base_commit, artifacts, required, authorized):
    return bool(base_commit) and set(required) <= set(artifacts) and authorized

required = {'fixture', 'reference_code'}
assert not readiness(None, required, required, True)
assert not readiness('example-commit', {'fixture'}, required, True)
assert not readiness('example-commit', required, required, False)
assert readiness('example-commit', required, required, True)
print('Portfolio coverage and illustrative readiness checks passed.')
```

The readiness predicate is deliberately simplified. Real execution requires verified artifact identity, permissions, resource constraints, applicable policies and current authorization. Readiness does not change a claim's evidence grade.

## 11. Suggested relay directory organization

After a package has an actual contribution, consider a dedicated directory under `relay/`, with its own README, papers or notes, specs, examples, research and figures as needed. Preserve the package ID in the README and link it from the relay index. Do not create empty directories merely to imply progress. A standalone contribution may instead be a small patch or a reproducible counterexample.

## 12. Invitation and next steps

Prioritize the five bounded P0 packages for MVP-0 through MVP-2. Later packages can proceed independently when their prerequisites and resources are available. The next research documents, `BENCHMARKS-AND-EVALUATION-METRICS.md` and `MVP-VALIDATION-ROADMAP.md`, should turn these return contracts into measurable evaluation and milestone criteria.

Contributions that narrow a claim, reveal an overlooked baseline, identify an unsafe assumption or demonstrate a simpler alternative are as welcome as successful extensions. The goal is collective progress, not confirmation of the original architecture.

**Preserve the high-water mark, expose the residual, make the next experiment reproducible, and return both evidence and new questions.**
