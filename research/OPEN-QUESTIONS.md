# Open Questions

**Residual and Directional Intelligence (RDI)**  
**Release target:** v0.1.0 · Open research agenda · 2026-12-06

## 1. Purpose and status

RDI asks what an observer has missed, what should be done next, and what the intelligence system itself should learn. These questions are not exhausted by the proposed architecture. This document identifies unresolved assumptions, algorithmic alternatives, engineering boundaries and research opportunities. It is an invitation to investigate, not a declaration that the proposed solutions work.

The [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md) and [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md) remain authoritative for claim identity, evidence status, experimental protocols and comparison families. The `RDI-Q01`–`RDI-Q24` identifiers below identify questions, not new claims or hypotheses. No evidence grade is upgraded by registering a question.

## 2. Priorities and closure criteria

| Priority | Meaning |
|---|---|
| P0 | A bounded answer is needed for the MVP-0–2 implementation or acceptance contract. |
| P1 | A valuable extension for MVP-3–4; a fixed, documented alternative is acceptable initially. |
| P2 | Longer-term research or cross-project Relay; not an MVP blocker. |

A bounded engineering answer is not a universal theoretical solution. For example, exhaustive comparison is an acceptable initial localization implementation even if efficient indexing under partial observations remains open. A question may be narrowed, split, deferred or reopened. Closure requires a scope, evidence references, counterexamples and remaining limitations. Negative results are legitimate closure evidence within their tested scope.

## 3. Structural representation and organization

### RDI-Q01 — Observation semantics and comparability (P0)

**Question.** How can heterogeneous observations be compared without confusing missing, unknown, observed absence, observed zero and not-applicable states?

**Tension.** A convenient numeric representation can erase the acquisition history and applicability of evidence. Pair-dependent feature masks may produce a useful dissimilarity without satisfying metric axioms.

**Investigation.** Freeze explicit state masks, feature units, normalization and coverage denominators. Test all state combinations, empty intersections, required features and temporal cutoffs. Distinguish source evidence from derived values. Compare masked distance with complete-case and explicit missingness baselines.

**Bounded closure.** A deterministic state-aware contract with no silent imputation, undefined distance when no comparable features exist, and explicit insufficient-comparison outcomes. General missing-not-at-random inference remains open.

**Trace:** C01, C02; H01; SPEC-001/002.

### RDI-Q02 — Differential organization and granularity (P0)

**Question.** Which structural distinctions should a Differential Tree preserve, and at which granularity?

**Tension.** Fine partitions preserve rare distinctions but can fragment evidence; coarse partitions improve support while concealing meaningful subgroups. A tree chosen for one task may be inappropriate for another.

**Investigation.** Compare fixed partitions, hierarchical clustering, adaptive splits and global summaries on held-out residual detection. Record membership, split semantics, support and boundary sensitivity. Avoid selecting partitions using evaluation outcomes.

**Bounded closure.** A fixed, versioned tree with reproducible membership and local/global profiles; no claim that its partition is optimal.

**Trace:** C03, C19; H02, H05; RDI-003.

### RDI-Q03 — CCC expressiveness and reduction loss (P1)

**Question.** What must a CCC retain beyond means, extrema and counts to preserve task-relevant structure?

**Tension.** Marginal summaries can hide dependencies, multimodality, temporal order and rare cases. Full retention defeats the purpose of reduction.

**Investigation.** Compare interval, joint-feature, distributional and sequence-aware profiles under equal memory and retrieval budgets. Measure lost distinctions using targeted probes and drill-down. Treat CCC as a scoped structural object rather than a synonym for centroid.

**Closure evidence.** A declared loss contract and independent tests showing which tasks remain answerable from each representation.

**Trace:** C03, C13, C19; H05, H11; EXT-003/004.

### RDI-Q04 — Safe localization under partial observations (P0)

**Question.** Can coarse candidate discovery reduce work without excluding valid candidates when split features are unknown?

**Tension.** An index optimized for complete metric points may be unsafe under changing masks or nonmetric dissimilarities.

**Investigation.** Use exhaustive comparison as oracle. Explore mask-specific indexes and admissible lower bounds; measure candidate recall, work and latency. If a bound is not established, retain both branches or declare approximate/incomplete search.

**Bounded closure.** Exact reference localization, explicit completeness and deterministic tie handling. Efficiency improvements require H06 evidence.

**Trace:** C04, C20; H02, H06; SPEC-004.

## 4. Residual and qualification intelligence

### RDI-Q05 — Residual attribution (P0)

**Question.** Does a mismatch originate in the observation, historical experience, representation, their interaction, or an unresolved source?

**Tension.** A large residual can reflect measurement error, invalid comparison, missing context or genuine novelty. Magnitude alone cannot identify cause.

**Investigation.** Inject known acquisition errors, stale profiles and representation defects. Preserve competing attribution hypotheses and independent evidence. Evaluate attribution accuracy only where ground truth is defensible.

**Bounded closure.** Typed residuals with provenance, candidate attribution and an explicit unresolved state. Automatic causal attribution is not required.

**Trace:** C05, C10; H01, H03, H17; SPEC-005.

### RDI-Q06 — Two-Ways CCC and inverse ambiguity (P0)

**Question.** Under what conditions does inverse CCC meaningfully restrict candidate conditions rather than merely restate similarity?

**Tension.** Multiple historical contexts can yield the same observed outcome. Inversion of a reduced profile is generally nonunique.

**Investigation.** Compare forward-only and forward/inverse methods on tasks with known alternative explanations. Preserve sets of candidate conditions, explicit assumptions and unsupported dimensions. Test AND/OR/NOT combinations only with defined unknown semantics and shared-evidence dependencies.

**Bounded closure.** Forward conditional expectations and inverse candidate retrieval with no uniqueness or causal guarantee. Boolean composition remains optional research.

**Trace:** C06, C07; H02, H07; SPEC-007.

### RDI-Q07 — Residual significance and confidence (P1)

**Question.** How should residuals of different types, units and evidential strength be prioritized?

**Tension.** A small deviation can be consequential while a large deviation can be harmless. Missingness has no meaningful signed numeric residual without further assumptions.

**Investigation.** Compare task-specific thresholds, calibrated uncertainty, ordinal severity and decision utility. Separate residual magnitude, evidence quality, action urgency and confidence. Do not interpret descriptive CCC frequencies as calibrated probabilities.

**Closure evidence.** Independent calibration or decision-quality tests, including rare high-impact cases and abstention.

**Trace:** C05, C07, C21; H07, H08.

### RDI-Q08 — Qualification and conflicting evidence (P0)

**Question.** How should similarity, compatibility and domain qualification interact when evidence sources disagree?

**Tension.** Nearest candidates may be incompatible; compatible candidates may be unqualified. Repeated records may share a single source and should not multiply support.

**Investigation.** Test conflicting sources, duplicate lineage, missing mandatory features and incompatible perspectives. Preserve QUALIFIED, CONDITIONALLY_QUALIFIED, INSUFFICIENT_EVIDENCE, DISQUALIFIED and CONFLICTED outcomes under SPEC-007.

**Bounded closure.** Explicit qualification policy and evidence requirements, separate from retrieval ranking and execution status.

**Trace:** C07, C15; H02, H03, H07.

## 5. Directional and active observation intelligence

### RDI-Q09 — Residual-to-direction transformation (P0)

**Question.** How can residuals address useful OBSERVE, ACT, RE_LOCALIZE or EVOLVE proposals without confusing proposal with authorization?

**Investigation.** Use explicit residual-to-candidate rules, hard eligibility gates, bounded cost scores and deterministic ordering. Compare fixed, random and stronger uncertainty or value-of-information policies under equal budgets.

**Bounded closure.** A reproducible proposal contract with abstention and independent authorization. An observation action may increase residual magnitude while improving knowledge; reduction of residual is not the sole objective.

**Trace:** C08, C21; H03, H08; SPEC-006.

### RDI-Q10 — Information utility and stopping (P1)

**Question.** When is another observation worth its cost, and when should the system stop or seek verification?

**Investigation.** Separate discrimination, confirmation, conflict resolution and acquisition failure. Compare first-compatible stopping, fixed budgets and verification-aware policies. Where probabilities are unavailable, use explicit bounded ordinal utility rather than invented expected values.

**Closure evidence.** Held-out decision utility and acquisition cost, including failures, redundant observations and missed contradictions.

**Trace:** C21, C22; H08–H10.

### RDI-Q11 — Subject intervention and feedback (P2)

**Question.** How can the system distinguish environmental change from effects caused by its own actions or other subjects?

**Investigation.** Record action provenance, decision cutoff, exposure and observed outcome separately. Explore controlled interventions where ethical and feasible, and causal models where assumptions can be justified. MI-SESI provides a related research setting involving market participants and endogenous feedback.

**Closure evidence.** A defensible identification design; observational association alone is insufficient. No real trading or physical intervention is authorized by this agenda.

**Trace:** C08, C15, C30; H03, H13; RDI-014.

### RDI-Q12 — Multi-perspective conflict and bridge semantics (P1)

**Question.** When should different perspectives be combined, retained separately or challenged?

**Investigation.** Register bridges with explicit semantic mappings and common evidence dependencies. Compare strongest single perspective, feature union and multi-plane organization. Test conflicts, missing bridge evidence and shared-source duplication.

**Closure evidence.** Independent discrimination and conflict-detection benefit without unsupported averaging or double counting.

**Trace:** C09, C22, C27; H09, H16; EX-008.

## 6. SI-SQL, MORR and distributed computing

### RDI-Q13 — Minimal executable vocabulary (P0)

**Question.** Are the thirteen proposed SI-SQL operators sufficient to express the MVP calling paths without hidden domain-specific semantics?

**Investigation.** Implement the shared contracts in SPEC-008, including typed outcomes, versions, budgets and provenance. Record any task that requires an undocumented operation. Compare direct SQL and conventional shared libraries. Separate control-plane authorization and activation from computational operators.

**Bounded closure.** All required MVP paths conform to the declared interface, or a documented versioned revision is proposed. No database engine is mandated.

**Trace:** C11, C12, C17; H04, H12; SPEC-008/010.

### RDI-Q14 — MORR decomposition and execution planning (P1)

**Question.** When should Map, Organize, Reduce and Residual be separate stages, fused, recursive or interleaved?

**Investigation.** Compare equivalent execution plans with declared reduction loss, actual resource consumption and provenance. Explore pushdown, caching and targeted drill-down. MORR is a candidate logical abstraction, not a claim of superiority over MapReduce or relational optimization.

**Closure evidence.** Semantic equivalence where promised and measurable benefits under specified workloads.

**Trace:** C13, C23; H11; EXT-003.

### RDI-Q15 — Distributed CCC and structural mergeability (P1)

**Question.** Which CCC representations admit safe merges, and when must trees or residuals be reconstructed?

**Investigation.** Establish associativity, commutativity and identity for declared sufficient statistics over disjoint partitions; use numeric tolerances. Test overlapping evidence, retries, missing partitions and stale snapshots. Compare shared partition rules with federated candidate structures.

**Closure evidence.** Centralized/distributed equivalence for declared summaries, plus explicit limits on structural and evolutionary merging. A mergeable mean does not imply a mergeable tree.

**Trace:** C14, C15, C23; H04, H11; EXT-004.

### RDI-Q16 — In-situ computation and physical locality (P0)

**Question.** Can the SI-SQL interface reduce data movement without hiding unacceptable execution cost or information loss?

**Investigation.** Measure actual bytes, latency, CPU, memory and query plans against centralized execution and ordinary SQL pushdown. Include cold/warm runs, serialization and drill-down traffic. Record the physical execution boundary; a SQL interface alone does not establish locality.

**Bounded closure.** One reproducible data-local experiment and equivalent outputs under declared semantics; no general scaling claim.

**Trace:** C11, C23; H11; SPEC-010.

## 7. Growing intelligence and method learning

### RDI-Q17 — Qualified branching versus widening (P1)

**Question.** When should accumulated residuals trigger a new CCC branch rather than a wider profile, rebuilt structure or no change?

**Investigation.** Compare frozen, widened, rebuilt and branched alternatives on temporal holdouts. Deduplicate support, measure prior capability retention and include stale-base and rollback tests. A fixed support threshold is a candidate policy, not a universal rule.

**Closure evidence.** Improved adaptation with declared retention guardrails and independent authorization; preserve rejected proposals.

**Trace:** C16, C25; H14; EX-010.

### RDI-Q18 — Method identity and executable composition (P1)

**Question.** What makes two calling paths instances of the same method despite different implementations or domain parameters?

**Investigation.** Compare typed graph structure, semantic roles, preconditions, branching behavior and observed outcomes. Distinguish operator identity, method identity and implementation version. Evaluate method retrieval against direct SQL and generic typed tools with matched LLM budgets.

**Closure evidence.** Reproducible method equivalence criteria within a declared scope and improved valid method generation. Calling paths are not private reasoning transcripts.

**Trace:** C17, C24; H12; EXT-005.

### RDI-Q19 — Growing perspectives and SQL view generation (P1)

**Question.** Can representation residuals guide the generation of new views that improve independent task utility?

**Investigation.** Compare fixed views, feature selection and constrained view generation. Validate join grain, provenance, temporal cutoff, feature availability and permissions. Use separate development and evaluation data. A valid SQL view is not necessarily a qualified perspective.

**Closure evidence.** Independent improvement under comparable acquisition and computation costs, with versioned activation and rollback.

**Trace:** C18, C27; H16; EXT-006.

### RDI-Q20 — Active imitation and negative transfer (P1)

**Question.** Which structural roles can transfer across domains, and when is learning from scratch preferable?

**Investigation.** Compare scratch learning, generic templates, unadapted transfer and qualified transfer. Include retrieval, alignment, adaptation, failed trials and verification in total cost. Preserve source and target evidence separately.

**Closure evidence.** Reduced cost to equivalent target quality across independent tasks; record negative transfer and domain-specific exceptions.

**Trace:** C12, C26; H15; EXT-007.

### RDI-Q21 — Self-modeling and recursive method learning (P2)

**Question.** Can actual execution evidence support a useful model of the system's own capability boundaries, and can the system learn better ways to learn?

**Investigation.** Compare static capability registries with trace-based diagnosis. Distinguish declared, demonstrated, challenged and unevaluated capabilities. Bound recursive meta-evaluation by resources and independent review. No claim about consciousness or biological mechanisms follows from this architecture.

**Closure evidence.** Improved failure attribution and method selection on independent tasks, without uncontrolled recursion or self-approval.

**Trace:** C10, C28; H17; EXT-001/002.

## 8. Collective learning and SIDC

### RDI-Q22 — Residual-addressed federated retrieval (P2)

**Question.** Which external Brain Units or method repositories should receive a residual-addressed request?

**Investigation.** Compare local-only, centralized, broadcast and directed retrieval under matched communication and evaluation budgets. Explore Calling–Echoing–Grouping as a candidate organization strategy. Respect access constraints and retain conflicting candidate methods.

**Closure evidence.** Improved useful method coverage per total cost, with provenance and negative retrieval results retained.

**Trace:** C29; H18; EXT-007.

### RDI-Q23 — SIDC admission and abstraction boundaries (P2)

**Question.** Which shared capabilities of RDI and MI-SESI deserve promotion into a reusable infrastructure?

**Investigation.** Compare independent implementations and shared libraries. Require semantic conformance, independent reuse, structural sufficiency, execution integrity, effectiveness and evolution integrity. Retain domain-specific extensions rather than forcing uniformity.

**Closure evidence.** Independent cross-project integration and maintenance evidence. A shared scalar function or API name is insufficient to establish general-purpose SIDC.

**Trace:** C30; H13; EXT-008.

### RDI-Q24 — Research self-application and collective governance (P2)

**Question.** Can RDI organize its own claims, counterexamples and research directions without creating circular evidence or self-confirming evaluations?

**Investigation.** Use the claim registry as a bounded test object. Compare manual review with dependency-assisted review. Separate generated hypotheses from independent evidence and preserve dissenting interpretations. Track reviewer decisions and version lineage.

**Closure evidence.** Better review coverage or lower review cost without degraded correctness, evaluated independently. A DOI or registry entry does not certify truth.

**Trace:** C15, C28, C29; H17, H18; STRUCTURAL-CLAIMS-REGISTRY.

## 9. A minimal counterexample to summary sufficiency

Consider two historical populations, A = {2, 2, 9, 9} and B = {2, 5, 6, 9}. Both have count 4, sum 22, minimum 2 and maximum 9. A summary containing only these statistics cannot distinguish them. Yet a probe of 5 is three units from the nearest member of A and exactly matches a member of B. This is a bounded counterexample to the sufficiency of that summary for nearest-member queries, not a general argument against reduction.

```python
from statistics import mean

a, b = [2, 2, 9, 9], [2, 5, 6, 9]
def summary(xs):
    return len(xs), sum(xs), min(xs), max(xs)
assert summary(a) == summary(b) == (4, 22, 2, 9)
assert mean(a) == mean(b) == 5.5
assert min(abs(x-5) for x in a) == 3
assert min(abs(x-5) for x in b) == 0
print('Summary sufficiency counterexample verified')
```

Q03 and Q15 therefore require task-specific sufficiency criteria. Additional statistics may distinguish this pair but need not answer every future query.

## 10. Question registry and research workflow

A candidate question record is distinct from a runtime StructuralResidualRevision and from a canonical claim revision.

```json
{
  "question_id": "RDI-Q04",
  "revision": 1,
  "status": "OPEN",
  "priority": "P0",
  "claim_refs": ["RDI-C04", "RDI-C20"],
  "protocol_refs": ["RDI-H02", "RDI-H06"],
  "baseline_refs": ["B01", "B04"],
  "bounded_resolution": "Exhaustive reference localization with explicit completeness",
  "remaining_question": "Safe efficient pruning under partial masks",
  "evidence_refs": [],
  "owner": null
}
```

Use OPEN, INVESTIGATING, BOUNDED_RESOLUTION, DEFERRED, SPLIT or CLOSED_WITHIN_SCOPE as candidate administrative states. A transition requires a recorded rationale; a bounded resolution does not upgrade the associated claim. New counterexamples may reopen a question. Keep unsuccessful investigations, resource use and superseded assumptions available for review. The companion OPEN-RESIDUALS-AND-RELAY document will organize concrete residuals and handoff packages rather than duplicate this question register.

## 11. MVP boundary and dependencies

| Stage | Questions to address | Required scope |
|---|---|---|
| MVP-0 | Q01, Q02, Q04–Q06, Q08, Q09 | Fixed perspectives and reproducible reference contracts |
| MVP-1 | Q13, Q16 and integration of MVP-0 answers | SI-SQL conformance, execution integrity and data-local experiment |
| MVP-2 | Q01–Q09 where applicable, Q13, Q16 | Two independent domain adapters and application evaluation; P1 topics may use fixed alternatives |
| MVP-3 | Q07, Q10, Q12, Q14, Q19 | Active observation and multi-perspective research |
| MVP-4 | Q15, Q17–Q20 | Qualified structural and method growth; distributed work may proceed separately |
| Cross-project Relay | Q11, Q21–Q24 | Exploratory research, not basic acceptance |

The P0 questions are Q01, Q02, Q04, Q05, Q06, Q08, Q09, Q13 and Q16. These nine questions require bounded answers, not complete theoretical resolution. The authoritative acceptance criteria remain SPEC-010. The roadmap does not impose a particular database, programming language, clustering method or deployment platform.

## 12. Relay invitation

Contributions are welcome as small, independently reviewable Relay Pieces. A useful contribution identifies a question and revision, states assumptions, supplies a minimal reproducible case, compares against an appropriate baseline, records costs and counterexamples, and proposes a bounded next step. A negative result or a simpler conventional algorithm may be more valuable than a new architectural component.

See [Testable Hypotheses](TESTABLE-HYPOTHESES.md) for experimental protocols and [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md) for comparison families. Planned companion documents are OPEN-RESIDUALS-AND-RELAY.md, BENCHMARKS-AND-EVALUATION-METRICS.md and MVP-VALIDATION-ROADMAP.md. No external literature verification or independent domain experiment is asserted by this question inventory.

**Research principle:** Keep unresolved questions explicit, resolve only what the evidence supports, and let bounded engineering progress coexist with open-ended structural intelligence research.
