# Testable Hypotheses

**Residual and Directional Intelligence (RDI)**  
**Release target:** v0.1.0 · Prospective experimental protocol · 2026-12-06

## 1. Purpose and status

This document translates the canonical claims RDI-C01–RDI-C30 into reproducible tests and falsifiable empirical predictions. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and the [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). It does not replace either document or promote any evidence grade. All empirical predictions below are prospective. The reference check in Section 10 verifies arithmetic and decision conventions only.

RDI asks what a current observation has missed, what should be done next, and what the intelligence system itself should learn. The research program must distinguish correctness of computation, effectiveness of intelligence and generality of infrastructure. A correct implementation can be ineffective; an effective domain method can fail to transfer; a reusable interface can be expensive to maintain.

## 2. Hypothesis identity and decision policy

Use stable local identifiers RDI-H01–RDI-H18. These are experimental protocol identifiers, not replacements for canonical claim IDs or extension-local hypotheses. Each protocol records a revision, claim references, population, intervention, comparator, primary endpoint, guardrails, minimum practically important effect, analysis method and evidence target. Extension-local hypotheses may be mapped to these protocols without assuming identical scopes.

Before evaluation, register a positive minimum effect delta, noninferiority margins epsilon, resource ceilings, sample size or stopping rule, and confidence level. Choose them from domain requirements and pilot data excluded from final evaluation. No universal numerical threshold is asserted by this release.

Orient the primary contrast so positive values favor RDI. A confidence interval entirely above delta supports the specified superiority prediction; an upper bound below delta challenges that practical prediction. An interval spanning delta is inconclusive. Guardrail failure prevents a positive qualification even when the primary endpoint improves. For deterministic contract tests, any reproducible violation challenges the contract within its declared scope. Failure to reject a null hypothesis is not evidence of equivalence. Report effect sizes and intervals, not just p-values.

## 3. Structural and computational contract tests

These are conformance protocols, not claims of empirical superiority. E2 denotes the reference-demonstration target and E3 the integrated-runtime target.

| Protocol | Canonical claims | Intervention and comparator | Required outcome / counterexample | Target |
|---|---|---|---|---|
| RDI-H01 | C01, C02, C05 | Typed observation states and pinned metric versus hand-calculated oracle | Preserve observed zero, observed absence, missing, unknown and not-applicable; reproduce masked distance and coverage; undefined comparison remains undefined. Any silent state collapse or metric-version mixing fails. | E2/E3 |
| RDI-H02 | C03, C04, C06, C07, C09 | Local CCC, two-phase search and forward/inverse queries versus exhaustive comparison and enumerated interval oracle | Retain admissible candidates, expose ambiguity, distinguish similarity from qualification. Unsafe pruning or unique inverse claims for nonunique solutions fail. | E2/E3 |
| RDI-H03 | C08, C10, C15, C16, C17 | Typed residual-to-direction paths, execution controller and CDE versus explicit state-transition oracle | Preserve original residual and attribution uncertainty; reject invalid or unauthorized effects; retain immutable history, reject stale revisions and restore prior active pointer. Any bypass or unrecorded mutation fails. | E3 |
| RDI-H04 | C11, C12, C13, C14, C18 | Shared operator contracts, MORR decomposition, partitioned statistics and SQL view adapters versus centralized reference | Equivalent declared outputs within tolerance, explicit completeness and lineage; duplicate retry not counted twice; reject incompatible semantics and join fan-out. Any silent discrepancy fails. | E2/E3 |

For H01, test all five observation states, no jointly comparable dimensions, required-feature failure and a legitimate not-applicable exclusion. Pair-dependent masked RMS is not assumed to satisfy metric axioms. For H02, test both sides of a missing split, ties, empty candidate sets, unsafe bounds and overlapping CCC intervals. For H03, distinguish proposal, qualification, authorization, execution and feedback. Rollback of an active revision does not reverse external effects. For H04, test empty partitions, overlap, missing manifests, numerical tolerance, row-grain changes and at least two independently implemented bindings where feasible. A mergeable statistic does not imply mergeability of a learned tree or arbitrary CCC.

## 4. Localization and residual discovery

| Protocol | Claims | Prediction and intervention | Baselines | Primary endpoint and guardrails | Target |
|---|---|---|---|---|---|
| RDI-H05 | C03, C19 | Task-qualified local organization improves relevant residual discovery | Global interval, k-nearest neighbors, matched local anomaly model | Residual recall at fixed false-positive rate; guardrails: rare-group recall, calibration, cost | E4 |
| RDI-H06 | C04, C20 | Two-phase localization reduces comparison cost at matched candidate recall | Exhaustive comparison; suitable indexed nearest-neighbor search | End-to-end latency or comparisons at preregistered recall; guardrails: tail latency, incomplete-search rate | E3/E4 |
| RDI-H07 | C06, C07, C19 | Bidirectional conditional comparison improves actionable residual interpretation | Forward-only CCC; matched case-based retrieval with qualification | Correct interpretation rate on independently adjudicated cases; guardrails: false qualification, ambiguity retention | E4 |

For H05, vary cluster overlap, sample imbalance, noise, missingness and partition granularity. Fit all organizations on training data only. Evaluate real residuals using independent adjudication, not the same interval rule that generated the predictions. Synthetic planted anomalies are a separate diagnostic stratum. Challenge the prediction if local organization fails to reach the registered gain or loses rare valid cases beyond tolerance.

For H06, use identical snapshots, feature definitions and candidate eligibility. Record index build/update costs, phase-I recall, phase-II recall and final qualification separately. Compare at matched recall; if a method cannot meet that recall, record failure rather than omit the run. For H07, retain all admissible inverse candidates and measure whether the added inverse computation actually changes the quality of interpretation. Similarity alone is not causal evidence.

## 5. Directional intelligence and active observation

| Protocol | Claims | Prediction | Baselines | Primary endpoint and guardrails | Target |
|---|---|---|---|---|---|
| RDI-H08 | C08, C21 | Residual-directed observation improves information utility at equal acquisition budget | Random, fixed order, uncertainty-based acquisition | Independently scored information utility at budget B; guardrails: cost, unsafe proposals, unresolved rate | E4 |
| RDI-H09 | C09, C22 | Qualified multiple perspectives improve discrimination or conflict discovery | Best single view, matched feature union | Correct discrimination at fixed false-qualification rate; conflict recall as secondary endpoint; guardrails: duplicate evidence, acquisition cost | E4 |
| RDI-H10 | C07, C08, C21 | Verification-aware stopping improves final decision quality over first-compatible stopping | First compatible candidate; fixed acquisition schedule | Decision loss including abstention and acquisition costs; guardrails: budget and authorization | E4 |

Use a retrospective masked-observation simulator with independently held-out evidence first. The acquisition service reveals only requested eligible features. Preserve failed acquisition as a distinct outcome; do not reveal hidden values to the policy. Follow with prospective evaluation only under appropriate domain authorization. The cost schedule includes failed acquisitions and verification. Compare policies at several registered budgets, using paired cases and identical availability constraints.

Information utility is domain-defined before evaluation, for example reduction in independently assessed decision loss. Candidate elimination alone is not sufficient: eliminating the correct candidate is harmful. Discovery of a larger residual can be valuable. A missing record does not establish real-world absence. Observation actions and solution actions are separate; none of these protocols authorizes drilling, trading, legal determinations or equipment changes.

## 6. SI-SQL, MORR and infrastructure

| Protocol | Claims | Prediction | Baselines | Primary endpoint and guardrails | Target |
|---|---|---|---|---|---|
| RDI-H11 | C11–C15, C23 | Data-local structural computation reduces data movement at equivalent output quality | Centralized raw-data computation; ordinary SQL pushdown | Actual bytes crossing declared boundary; guardrails: latency, memory, completeness, structural fidelity | E3/E4 |
| RDI-H12 | C12, C13, C17, C24 | Typed executable vocabulary improves valid method generation | Direct SQL generation, fixed templates, typed tool baseline | Fraction of tasks solved by contract-valid, independently correct paths; guardrails: token budget, latency, unauthorized attempts | E4 |
| RDI-H13 | C11–C13, C30 | Qualified shared infrastructure reduces incremental integration and maintenance cost | Independent domain implementations; shared conventional library | Engineering effort for matched acceptance tests and subsequent changes; guardrails: semantic conformance, regressions, runtime overhead | E5 |

H11 must instrument actual physical execution location and transport bytes, including metadata, retries, drill-down and result payloads. Row-count reduction is not network-byte reduction. Compare cold and warm caches, skewed partitions and incomplete workers. Test whether MORR roles add value over simpler SQL or dataflow decompositions; MORR is a candidate abstraction, not a required execution sequence.

H12 fixes model version, tool availability, task descriptions, token and execution budgets. Use multiple seeds and held-out tasks. Compare actual traces, not generated explanations. Count rejected proposals, retries, abstentions and incorrect successful SQL. H13 requires independent RDI and MI-SESI integrations, not merely two labels on one synthetic fixture. Include adapter development, version migration, debugging and maintenance. A third domain is desirable for a stronger generality test. No SIDC runtime or database engine is assumed to exist.

## 7. Growing method and representation intelligence

| Protocol | Claims | Prediction | Baselines | Primary endpoint and guardrails | Target |
|---|---|---|---|---|---|
| RDI-H14 | C10, C16, C25 | Qualified residual-driven branching improves adaptation while retaining prior capabilities | Frozen, widened and rebuilt structures | New-regime task utility; guardrails: historical retention, branch complexity, rollback integrity | E4/E5 |
| RDI-H15 | C12, C26 | Active imitation with target adaptation lowers target learning cost | From scratch, generic template, unadapted transfer | Total cost to reach registered target quality; guardrails: negative transfer, source retrieval cost, target safety | E4/E5 |
| RDI-H16 | C18, C27 | Residual-driven perspective generation improves representation utility | Fixed views, feature selection, matched automated feature construction | Held-out task utility at matched acquisition and compute cost; guardrails: leakage, join grain, semantic validity | E4/E5 |
| RDI-H17 | C10, C28 | Execution-evidence self-modeling improves failure diagnosis | Static registry, trace-free proposal, conventional trace-based diagnosis | Correct failure-locus identification; guardrails: diagnosis cost, unresolved attribution, false confidence | E4 |
| RDI-H18 | C26, C29 | Residual-addressed federated retrieval improves useful method coverage | Local-only, non-directed retrieval, centralized retrieval where permitted | Qualified target-task coverage at matched communication and adaptation budget; guardrails: privacy, negative transfer, source diversity | E5 |

H14 uses sequential regimes and independent temporal holdouts. Freeze the old capability test set, count duplicate evidence once, and compare equal update budgets. Report retention and adaptation separately. Include stationary streams where unnecessary branching should be avoided. H15 records source search, role alignment, adaptation, failed trials and qualification costs; a copied method that executes is not yet a successful transfer. H16 freezes the view-generation policy before evaluation and rejects future-outcome leakage, unauthorized joins and silent grain changes. H17 injects known failures in observation, experience, representation, method and capability, including joint and unresolved cases. H18 tests heterogeneous method registries and communication failures; repeated echoes of one evidence source are not independent support.

## 8. Experimental populations and controls

| Domain | Independent evaluation unit | Leakage prevention | Outcome source |
|---|---|---|---|
| AI Geometrics | Spatial block, prospect or survey campaign | Spatial separation, depth/support consistency, acquisition cutoff | Independently verified observations or geological adjudication |
| Legal evidence | Case or related case family | Group related records, freeze applicable law and evidence cutoff | Qualified human evidence assessment, not automatic liability |
| Engineering | Equipment unit or failure episode | Separate units and time windows, prevent repeated sensor-window leakage | Independent inspection or confirmed failure analysis |
| MI-SESI | Chronological event or trading episode | Walk-forward splits, point-in-time features, embargo overlapping windows where needed | Subsequent observed events; simulated trading includes costs and execution assumptions |
| SQL discovery | Task and database-schema family | Separate schemas/tasks, no answer-bearing metadata | Independently specified query and evidence correctness |

Use synthetic fixtures for controlled edge cases, then independent domain datasets for effectiveness. Record sampling, exclusions, missingness mechanism, class balance, label uncertainty and provenance. For markets, account for transaction costs, slippage, survivorship and nonstationarity; no profit claim follows from pattern localization. For legal and geological domains, respect access and professional boundaries. Do not pool heterogeneous endpoints without a justified common scale.

## 9. Analysis, ablation and reporting

Use paired comparisons where policies share evaluation units. Resample independent units or blocks rather than correlated rows; use suitable time-series methods for serial dependence. Determine sample sizes from pilot variance and the registered effect, or justify precision-based stopping. For stochastic methods, report seed variability and failures. Register primary endpoints and adjust for multiplicity within declared hypothesis families (for example Holm correction), separating exploratory findings from confirmatory results.

Ablate local organization, inverse CCC, residual-directed selection, perspective bridge, qualification, typed vocabulary and evolution independently where meaningful. Compare matched information access and budgets. An ablation that removes a safety gate must run in a sandbox without external effects. Record total cost, not just successful calls. Report subgroup outcomes, tail latency, abstention, false qualification and negative transfer. Preserve null and adverse results.

## 10. Executable reference check

The following standard-library fixture tests residual arithmetic, coverage, a bounded discriminating-observation rule and a prospective decision convention. It is deliberately synthetic and is not an empirical test of H05–H18.

```python
from math import sqrt, isclose
from itertools import combinations
rows = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
L = [r for r in rows if r[0] < 5]
R = [r for r in rows if r[0] >= 5]
def bounds(group, j):
    return min(r[j] for r in group), max(r[j] for r in group)
def residual(x, b):
    if x is None: return None
    lo, hi = b
    return x-lo if x < lo else x-hi if x > hi else 0
def compare(q, group):
    ds = [(x-sum(r[j] for r in group)/len(group))**2
          for j,x in enumerate(q) if x is not None]
    return (sqrt(sum(ds)/len(ds)) if ds else None, len(ds)/len(q))
assert [residual(5,bounds(g,2)) for g in (rows,L,R)] == [0,-3,2]
assert residual(None,bounds(L,2)) is None
assert residual(0,bounds(L,2)) == -8
assert compare((None,None,None),L) == (None,0)
d,c = compare((2,3,None),L)
assert isclose(d,1/3) and isclose(c,2/3)
def disjoint(a,b): return a[1]<b[0] or b[1]<a[0]
def choose(options, budget):
    eligible = [(4*sum(disjoint(a,b) for a,b in combinations(bs,2))-cost,name)
                for name,bs,cost,allowed in options if allowed and cost<=budget]
    positive = sorted(((-score,name) for score,name in eligible if score>0))
    return positive[0][1] if positive else None
options = [('C',[bounds(L,2),bounds(R,2)],2,True),
           ('shared',[(2,3),(2,3)],1,True),
           ('blocked',[(0,1),(8,9)],1,False)]
assert choose(options,2)=='C' and choose(options,1) is None
# Illustrative interval decision; thresholds are not RDI defaults.
def decision(low,high,delta,guardrail=True):
    assert low<=high
    if not guardrail: return 'GUARDRAIL_FAILED'
    if low>delta: return 'SUPPORTED_WITHIN_SCOPE'
    if high<delta: return 'CHALLENGED'
    return 'INCONCLUSIVE'
assert decision(.12,.20,.10)=='SUPPORTED_WITHIN_SCOPE'
assert decision(-.02,.08,.10)=='CHALLENGED'
assert decision(.05,.15,.10)=='INCONCLUSIVE'
assert decision(.12,.20,.10,False)=='GUARDRAIL_FAILED'
print('Reference checks passed; no empirical hypothesis promoted.')
```

## 11. Hypothesis registration record

The following illustrative JSON is a research record, not a mandatory runtime object. Null thresholds must be resolved before confirmatory execution.

```json
{
  "hypothesis_id": "RDI-H08",
  "revision": 1,
  "claim_refs": ["RDI-C08", "RDI-C21"],
  "population": "held-out independently adjudicated domain cases",
  "intervention": "residual-directed observation",
  "comparators": ["random", "fixed-order", "uncertainty-based"],
  "primary_endpoint": "information utility at matched budget",
  "minimum_effect": null,
  "guardrail_margins": null,
  "sample_size": null,
  "analysis_plan_ref": null,
  "evidence_target": "E4",
  "execution_record_ref": null,
  "status": "PROPOSED"
}
```

Pin dataset snapshot, decision cutoff, method and perspective versions, metric, random seeds, resource budget, baseline configuration and actual execution trace. Attach result artifacts, confidence intervals, counterexamples and reviewer disposition. Any post-registration change creates a revision; exploratory reanalysis is labeled as such.

## 12. MVP sequencing and evidence gates

| Stage | Priority protocols | Evidence objective |
|---|---|---|
| MVP-0 | H01–H04 reference subsets | E2 reproducible basic computations and edge cases |
| MVP-1 | H01–H04 integrated; H06, H11 engineering subsets | E3 core interfaces, provenance, execution integrity and locality experiment |
| MVP-2 | H05, H07, H08, H13 preliminary reuse | Shared semantics in at least two RDI domains; independent effectiveness evaluation where data permits |
| MVP-3 | H09, H10, H12, H16 | Multi-perspective and active-observation effectiveness |
| MVP-4 | H14, H15, H17, H18 | Qualified structural and method evolution |
| Cross-project relay | H11–H13, H15, H18 | Independent MI-SESI/RDI integration and prospective SIDC qualification |

MVP-0–2 remain the basic engineering acceptance scope of SPEC-010; E4/E5 superiority is a research target, not automatically a release requirement. Later protocols may be explored earlier without claiming completion of a later stage. Cross-project comparison can proceed in parallel. A failed hypothesis can still yield a useful research residual.

## 13. Traceability and relay

The 18 protocols collectively address all 30 canonical claims. Their scopes are deliberately many-to-many. H05–H18 operationalize effectiveness and evolution predictions, while H01–H04 cover contract-level correctness. Extension-local hypotheses retain their original identities and may require more specialized tests. Use [Benchmarks and Evaluation Metrics](BENCHMARKS-AND-EVALUATION-METRICS.md) and [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) for subsequent detailed benchmark definitions and scheduling (planned companion documents).

Contributors are invited to reproduce the reference checks, propose stronger baselines, identify invalid assumptions, contribute appropriately licensed independent datasets, and report negative results. Record a challenge against the relevant claim revision rather than silently changing the claim. A successful experiment supports only its registered scope; a failed experiment may challenge the claim, the implementation, the representation or the experimental design. Preserve uncertainty until attribution is qualified.

**Research principle:** Make predictions measurable, compare under equivalent constraints, preserve counterexamples, and let independently qualified evidence guide the next research direction.
