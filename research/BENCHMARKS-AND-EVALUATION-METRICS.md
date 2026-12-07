# RDI — Benchmarks and Evaluation Metrics

**Version:** v0.1.0 · **Status:** Proposed research and evaluation specification

## 1. Purpose and scope

Residual and Directional Intelligence (RDI) asks what an observer has missed, what should be done next, and what the intelligence system itself should learn. Its evaluation must therefore extend beyond prediction accuracy to structural discrimination, evidence acquisition, executable direction, and qualified evolution.

This document defines a candidate benchmark portfolio and measurement vocabulary for the RDI research program. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Open Questions](OPEN-QUESTIONS.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). It does not introduce additional SI-SQL core operators or assert that the proposed benchmarks have been completed.

Three evaluation dimensions remain independent: computational correctness, application effectiveness, and infrastructure generality. A correct reference implementation is not evidence of domain superiority; successful reuse of an interface is not proof of effective method transfer.

## 2. Benchmark portfolio

The following identifiers are local to this evaluation document. They organize experiments rather than replace RDI-H01–H18 or B01–B16.

| Benchmark | Task | Protocols | Baseline families | Stage |
|---|---|---|---|---|
| BM01 | Observation states, encoding and metric contracts | H01 | B01 | MVP-0 |
| BM02 | CCC construction and partial localization | H02, H06 | B01, B04 | MVP-0/1 |
| BM03 | Residual discovery and bidirectional qualification | H05, H07 | B03, B05 | MVP-2 |
| BM04 | Direction, acquisition and stopping | H03, H08, H10 | B01, B06, B08 | MVP-0/2/3 |
| BM05 | Perspective discrimination and conflict | H09, H16 | B07, B14 | MVP-3 |
| BM06 | Shared contracts and data-local execution | H04, H11 | B02, B09 | MVP-1 |
| BM07 | Executable vocabulary and method composition | H12 | B10 | MVP-3 |
| BM08 | Structural evolution and capability retention | H03, H14 | B01, B12 | MVP-4 |
| BM09 | Active imitation and method transfer | H15 | B13 | MVP-4 |
| BM10 | Execution-evidence self-modeling | H17 | B15 | MVP-4 |
| BM11 | Federated method retrieval | H18 | B16 | MVP-4/Relay |
| BM12 | Cross-domain reuse and SIDC admission | H13 | B11 | MVP-2/Relay |

Stage labels indicate where bounded experiments should begin, not automatic evidence promotion. In particular, the MVP-2 reuse demonstration in BM12 is weaker than the independent cross-project evidence required for SIDC admission.

## 3. Common experimental contract

Freeze the task definition, independent experimental unit, data snapshot, decision cutoff, observation-state policy, perspective and metric revisions, candidate universe, baseline configuration, resource budget, and primary endpoint before evaluating held-out data. Tune methods on development data only. Record seeds, software versions, hardware, database configuration, cache conditions and actual execution traces. Report failed and abstained runs, not only successful runs.

Use the same available evidence, acquisition permissions and budgets for all competing methods. An oracle may use hidden truth for scoring but must not provide it to the evaluated method. Compare complete systems at matched capability, and compare individual operators at matched semantics. Separate offline construction, online execution, observation acquisition, validation and evolution costs.

Report sample counts and uncertainty. Resample independent cases, spatial blocks, equipment groups or temporal blocks as appropriate; do not treat correlated observations as independent replicates. Use paired comparisons when the same tasks are evaluated by competing methods. Prespecify practical effect thresholds and guardrails under the qualification framework in TESTABLE-HYPOTHESES.md. An inconclusive result is not a positive result.

## 4. Observation and localization metrics

For a fixed perspective let E be the eligible feature set and J the jointly comparable subset, with positive weights w. Coverage is sum(w over J)/sum(w over E). It is undefined if E is empty. Legitimate NOT_APPLICABLE exclusions require the declared policy; MISSING and UNKNOWN are not silently removed. For the reference weighted masked RMS dissimilarity, d = sqrt(sum(w * squared difference over J)/sum(w over J)); d is undefined if J is empty. Coverage and distance must be reported together. A zero distance at low coverage is not proof of equivalence.

| Metric | Definition / interpretation |
|---|---|
| State conformance | Correct state transitions and preservation of observed zero, observed absence, unknown, missing and not applicable |
| Distance error | Absolute or tolerance-normalized difference from analytical oracle |
| Candidate recall@k | Number of oracle-relevant candidates retrieved in first k / number of oracle-relevant candidates |
| Candidate precision@k | Relevant candidates retrieved / number actually returned in first k |
| Exact candidate agreement | Fraction of tasks with identical candidate sets under the declared policy |
| Search completeness | Fraction of requests whose search scope is certified complete; separate from recall |
| Localization cost | Distance evaluations, node visits, bytes read, wall time and peak memory |

Define relevance independently of the evaluated method. Empty oracle sets require separate no-candidate accuracy; undefined recall is not zero or one. Report tie policy and multiple valid candidates. Evaluate partial observations by coverage strata, missingness mechanism and rare structural groups. Compare two-phase search with exhaustive search and competitive indexes at matched recall; pruning must have a valid bound or be labeled approximate.

## 5. Residual discovery and qualification

For an observed scalar x and a qualified reference interval [l,u], signed residual is x-l below l, x-u above u, and zero within the interval. Unknown observations have undefined numerical residuals, not zero. This is an illustrative CCC representation, not a universal definition of CCC.

Use independent reference annotations for MISSING, DEVIATION, CONTRADICTION, SEQUENCE, COVERAGE and NOVELTY residuals. Multiple labels may apply. Match residual objects using predeclared observation, feature, scope and revision identities; prevent duplicate predictions from increasing true positives.

Measure per-class precision, recall and F1; report macro averages and support counts alongside micro averages. Record false discoveries, missed residuals and unscorable cases. Measure attribution accuracy separately for observation, experience, representation, joint and unresolved targets. For genuinely ambiguous cases, use an admissible set or expert adjudication, not a fabricated unique cause. Qualification evaluation must distinguish compatibility, applicability and causal validity. Record false qualification, false disqualification, unresolved cases and coverage of decisions. For inverse CCC, evaluate admissible candidate recall and invalid candidate rate rather than forcing a single inverse solution.

A larger detected residual may reflect improved observation. Evaluate detection against independent truth, not against a goal of minimizing the residual magnitude itself. An anomaly score alone does not establish a structural explanation.

## 6. Directional intelligence and active observation

Compare OBSERVE, ACT, RE_LOCALIZE and EVOLVE proposals under identical authorization and resource constraints. Observation actions and solution actions have different objectives and must be scored separately.

For each episode record initial and final coverage, acquisition cost, independently assessed task utility, uncertainty or candidate ambiguity, verification outcome, and stop reason. Coverage gain is C_final - C_initial when both are defined under the same perspective and eligibility policy. Report newly observed features separately when the perspective changes.

Useful metrics include verified task success, total cost to a predefined quality target, decision regret relative to a feasible oracle, acquisition failure rate, inappropriate stopping rate, unnecessary observation cost and budget violation count. Regret is U(oracle) - U(selected), with utility and feasible action set fixed in advance. Where utility is not defensibly quantified, report component outcomes rather than inventing a scalar utility. Compare random, fixed, uncertainty-driven and value-of-information policies. Use equal budgets and include failed acquisition costs. Report success-versus-cost curves, not only ratios; ratios with zero denominators are undefined.

Authorization violations are hard failures, not tradeable against benefit. A proposed action is not an executed action. Simulated feedback must be labeled and must not be interpreted as real-world effectiveness. A verification action can be useful even when it increases the discovered deviation or leaves the leading candidate unchanged.

## 7. Structural computing and SI-SQL

Evaluate the thirteen core operators against SPEC-008 and execution/provenance contracts in SPEC-009. Record contract conformance, invalid-input rejection, reproducibility, snapshot consistency, evidence lineage completeness and authorization separation. Distinguish execution status, search completeness and domain outcome.

For MORR (Map–Organize–Reduce–Residual), measure information sufficiency for the declared downstream tasks, including rare-group recall and residual detection after reduction. Compare global summaries, local CCC summaries and raw-evidence oracles. A summary may be sufficient for one task and insufficient for another.

For in-situ execution report actual bytes transferred across a declared boundary, bytes scanned, CPU time, elapsed time, peak memory, storage overhead and update cost. Transfer reduction = 1 - bytes_method / bytes_baseline, for a positive baseline. Row reduction is a separate metric; it is not a proxy for network savings. Use matched hardware and warm/cold cache conditions. Include SQL planning, serialization, indexes, structural construction and drill-down costs. SQL syntax alone does not demonstrate physical data locality.

For distributed CCC compare centralized and merged results under identical snapshots and disjoint partitions. Test empty and missing partitions, skew, duplicate delivery, stale revisions and numerical tolerance. Measure structural and residual agreement separately from statistical agreement. Additive statistics require retry deduplication; associativity does not imply idempotence. Do not infer tree mergeability from count/sum mergeability.

## 8. Method learning and growing intelligence

Measure valid executable Calling Paths, task success, invalid calls, adaptation effort, actual operator cost, and reproducibility. Compare typed SI-SQL vocabulary with direct SQL, generic typed tools and conventional templates under matched model, context and execution budgets. Generated explanations are not execution traces.

For transfer, compare learning from scratch, generic templates, unadapted transfer and qualified active imitation. Cost to target includes retrieval, adaptation, failed attempts, independent validation and human intervention. Report the fraction reaching the target within budget and censored failures; comparing only successful transfers biases the result. Negative transfer is a measurable outcome, not an exclusion criterion.

For structural evolution compare frozen, widened, rebuilt and residual-driven branched structures. Let Q_old_before and Q_old_after be quality on the same protected historical holdout. Retention delta = Q_old_after - Q_old_before. Let Q_new_before and Q_new_after be quality on an independent new-regime holdout. Adaptation delta = Q_new_after - Q_new_before. Higher-is-better quality is assumed; reverse signs for losses. Report both deltas, per-group degradation, structure size, update cost, rollback correctness and unsupported-gap acceptance. Do not hide old-capability loss in a pooled average. Test candidate validation, stale-base rejection and rollback without erasing evidence.

For growing perspectives measure incremental discrimination, coverage, join/grain correctness, leakage, view generation and validation cost. For self-modeling measure fault-localization accuracy against injected faults, unnecessary method changes and actual capability improvements. For federated retrieval measure relevant method recall, communication cost, duplicate evidence, adaptation success and independent qualification; a returned method is not automatically transferable.

## 9. Cross-domain generality and SIDC

Use at least two independent domain adapters for basic MVP reuse. Keep operator semantics, result envelopes and execution contracts stable while permitting domain-specific feature definitions, metrics, thresholds and authorization policies. Record unchanged core operators, adapter-specific code, core modifications, integration effort and conformance tests. Reuse fraction = unchanged required core components / required core components, with the denominator frozen before the experiment. Report actual counts and avoid inflating reuse by splitting components artificially.

Distinguish shared code, shared computational semantics, shared Calling Path and qualified method transfer. A common toy fixture with renamed columns demonstrates interface reuse only. Independent domain data and independently meaningful outcomes are required for effectiveness. SIDC remains a candidate bottom-up abstraction from RDI and MI-SESI; evaluate independent cross-project adoption, maintenance cost, semantic stability and negative reuse cases before infrastructure admission.

## 10. Dataset and split design

| Domain | Unit / split | Example outcome | Main guardrail |
|---|---|---|---|
| AI Geometrics | Spatial blocks, sites, prospective cutoff | Verified observation or target discrimination | Spatial leakage, depth and measurement support |
| Legal evidence | Case or related-case group, decision cutoff | Independently reviewed evidence coverage | Confidentiality, admissibility and no automated liability inference |
| Engineering | Equipment group or independent fault episode | Verified fault discrimination and acquisition cost | Sensor correlation, safety and authorization |
| SQL discovery | Database schema and query task families | Correct result and evidence retrieval | Answer leakage, join multiplicity and access scope |
| MI-SESI relay | Chronological event blocks, walk-forward evaluation | Trigger quality and cost-adjusted simulated outcome | Look-ahead, intervention, transaction costs and regime changes |

Start with deterministic synthetic fixtures from examples EX-001–EX-010, then stress tests and independent domain data. Include missing-not-at-random scenarios, contradictory evidence, distribution shift, rare groups, duplicate records and out-of-scope cases. Real datasets are not selected or licensed by this document. Record permissions, anonymization and data limitations before use.

## 11. Reference metric calculation

The following standalone Python fixture checks metric arithmetic only. It is not a full RDI implementation or benchmark result.

```python
from math import sqrt, isclose

def masked_rms(a, b, weights):
    assert len(a) == len(b) == len(weights)
    assert all(w > 0 for w in weights)
    j = [(x, y, w) for x, y, w in zip(a, b, weights)
         if x is not None and y is not None]
    total = sum(weights)
    observed = sum(w for _, _, w in j)
    return (sqrt(sum(w*(x-y)**2 for x,y,w in j)/observed)
            if observed else None, observed/total if total else None)

def residual(x, lo, hi):
    assert lo <= hi
    return None if x is None else x-lo if x < lo else x-hi if x > hi else 0

def recall(found, relevant):
    return len(set(found) & set(relevant))/len(set(relevant)) if relevant else None

d, c = masked_rms([2,3,None], [2,3,8], [1,1,1])
assert d == 0 and isclose(c, 2/3)
assert masked_rms([None], [8], [1]) == (None, 0)
assert masked_rms([], [], []) == (None, None)
assert residual(None,8,9) is None
assert residual(0,8,9) == -8
assert residual(5,2,9) == 0
assert residual(5,8,9) == -3 and residual(5,2,3) == 2
assert recall(['L','L'], ['L','R']) == .5
assert recall([], []) is None
assert isclose(1-2/6, 2/3)  # row reduction, not byte reduction
assert isclose(0.90-0.95, -0.05)  # illustrative retention delta
assert isclose(0.80-0.40, 0.40)   # illustrative adaptation delta
print('12 reference assertions passed')
```

The fixture uses None for non-comparable values only; production state distinctions remain governed by SPEC-001. The final two quality values are invented arithmetic examples, not measured learning results.

## 12. Benchmark result record and qualification

A candidate result record is shown below. Null means not yet measured, not zero.

```json
{
  "benchmark_id": "RDI-BM04",
  "protocol_refs": ["RDI-H08"],
  "baseline_refs": ["B06"],
  "status": "PLANNED",
  "dataset_snapshot_ref": null,
  "method_revision_ref": null,
  "independent_unit": "episode",
  "primary_endpoint": "verified_task_success_at_fixed_budget",
  "budget_ref": null,
  "sample_count": null,
  "effect_estimate": null,
  "confidence_interval": null,
  "guardrail_outcome": "UNEVALUATED",
  "execution_record_refs": [],
  "counterexample_refs": [],
  "evidence_grade_awarded": null
}
```

An executed record must include actual baseline and method versions, configuration, sample counts, endpoint units, missingness and abstention counts, uncertainty, guardrail outcomes, provenance and reproduction instructions. Keep raw measurements and derived aggregates linked. Never silently replace failed runs. Qualification is independent of execution success. For effect hypotheses use the preregistered practical threshold and uncertainty rule; for deterministic contracts require all mandatory cases to pass. Report multiple comparisons and exploratory analyses separately. No universal weighted intelligence score is prescribed: use a metric vector and explicit guardrails, with any application-specific weighting fixed before evaluation.

## 13. MVP evidence gates and relay

MVP-0 requires deterministic contract checks and reproducible reference fixtures. MVP-1 requires integrated core interfaces, provenance, bounded execution and a measured data-local comparison. MVP-2 requires shared semantics in at least two domains and independent application evaluation within the declared acceptance scope. MVP-3 and MVP-4 extend the evidence to multi-perspective observation, method learning and qualified evolution. SIDC requires additional independent cross-project evidence. Consult SPEC-010 and MVP-VALIDATION-ROADMAP.md for acceptance scope; this metric catalog does not replace those contracts.

Relay contributions should return the benchmark revision, data access instructions, executable baseline and method, full result records, negative results, and remaining residuals. A strong baseline outperforming RDI is a valuable result. Update claim evidence only after independent qualification under CLAIMS-AND-EVIDENCE.md. The benchmark itself may evolve through versioned, justified revisions, but results from different benchmark revisions must not be silently pooled.

**Research principle:** Measure what the system discovers, what its directions achieve, what its computations cost, and what its learning preserves. Let qualified evidence, rather than a single aggregate score, guide structural intelligence growth.
