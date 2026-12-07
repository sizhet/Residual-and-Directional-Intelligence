# Claims and Evidence

**Residual and Directional Intelligence (RDI)**  
**Release target:** v0.1.0 · Research protocol · 2026-12-06

## 1. Purpose and release position

RDI investigates how historical experience can be organized to discover what a current observation has missed, propose what to do next, and identify what the intelligence system itself should learn. This document separates architectural commitments, mathematical consequences, reference demonstrations and empirical hypotheses. It is an evidence policy, not a declaration that the proposed system has been validated.

The initial release is specification-first. The papers, specifications, examples and extensions describe a research program. Publication, a DOI, a diagram, an executable example and a successful application benchmark are different accomplishments. None automatically establishes the others.

## 2. Evidence grades

| Grade | Meaning | Minimum evidence |
|---|---|---|
| E0 | Proposed | Explicit claim, scope and possible counterexample |
| E1 | Analytically supported | Derivation or logical argument under stated assumptions |
| E2 | Reference demonstrated | Reproducible fixture, executable implementation, assertions and recorded results |
| E3 | Integrated engineering validated | Versioned runtime, integration tests, failure handling and reproducible traces |
| E4 | Domain effectiveness supported | Independent domain evaluation against credible baselines |
| E5 | Cross-domain or longitudinal support | Independent replications, transfer tests or sustained evolution evidence appropriate to the claim |

Grades are claim-specific, not project-wide maturity labels. A mathematical result may need E1 rather than E5; a claim of practical superiority requires E4 or stronger. E2 does not imply E3. A fixture designed to exhibit a property is not an independent sample of the world.

Use separate dispositions: PROPOSED, SUPPORTED_WITHIN_SCOPE, CHALLENGED, CONFLICTED, INSUFFICIENT_EVIDENCE and SUPERSEDED. A challenged claim retains its supporting and opposing evidence. These research dispositions are not replacements for the runtime qualification outcomes in SPEC-007.

## 3. Evidence ledger conventions

The following tables use conservative release dispositions. E0 denotes a design or hypothesis. E1 denotes a bounded analytical argument supplied here. `E2 target` identifies a reference experiment to reproduce and archive; it does not assert that the repository's implementation or historical execution logs have been independently audited. Paper and example identifiers refer to the planned v0.1.0 repository structure. Stable claim IDs below are proposed for reuse in the companion structural claims registry.

## 4. Structural claims

| ID | Claim and scope | Evidence now / target | Traceability | Counterexample or limitation |
|---|---|---|---|---|
| RDI-C01 | Missing, unknown, observed absence, observed zero and not-applicable must remain distinguishable. | E0 contract; E2 target | RDI-002; SPEC-001; EX-002 | A source may not provide enough metadata to distinguish states; preserve uncertainty. |
| RDI-C02 | Perspective-specific encoding and distance define the comparison space. | E0; E2 target | SPEC-002; RDI-002 | Different normalization or feature semantics can reverse ranking. |
| RDI-C03 | Local CCC can preserve distinctions erased by a global interval summary. | E1, Section 8; E2 target | RDI-003; EX-001; EXT-003 | Poor partitions may erase distinctions or overfit. |
| RDI-C04 | Two-phase localization can separate candidate discovery from detailed comparison. | E0; E2 target | RDI-004; SPEC-004 | Unsafe pruning can discard the best candidate. |
| RDI-C05 | Structural residuals can be represented as typed, provenance-bearing objects. | E0; E2 target | RDI-005; SPEC-005; EX-002 | Attribution may remain unresolved; types may overlap. |
| RDI-C06 | Forward and inverse CCC provide complementary conditional comparison roles. | E0; E2 target | RDI-006; SPEC-007 | Inverse results may be nonunique, empty or underdetermined. |
| RDI-C07 | Similarity, compatibility and qualification are distinct judgments. | E1 conceptual distinction; E2 target | SPEC-007; EX-004 | A close historical analogue may be inapplicable. |
| RDI-C08 | Residuals can address observation, action, relocalization and evolution proposals. | E0; E2 target | RDI-007; SPEC-006; EX-003 | No feasible direction may exist under current constraints. |
| RDI-C09 | Coverage within a perspective does not imply sufficient discrimination. | E1, Section 8; E2 target | RDI-009; EX-008; EXT-006 | A fully observed projection may map different cases to identical values. |
| RDI-C10 | Method and representation residuals can be retained separately from world-observation residuals. | E0 | RDI-013; EXT-002; EXT-006 | Attribution can be joint or unresolved; do not overwrite original evidence. |

## 5. Engineering claims

| ID | Candidate claim | Evidence now / target | Traceability | Required challenge |
|---|---|---|---|---|
| RDI-C11 | A typed SI-SQL interface can expose structural computing without prescribing one physical engine. | E0; E3 target | RDI-011; SPEC-008 | Implement equivalent contracts on distinct execution bindings. |
| RDI-C12 | Shared operators and calling paths can be reused with domain-specific adapters. | E0; E2/E3 target | EX-009; EXT-007 | Test semantic mismatches, incompatible versions and domain leakage. |
| RDI-C13 | MORR separates mapping, organization, reduction and residual roles. | E0 | RDI-010; EXT-003 | Compare alternative decompositions; test whether roles add unnecessary complexity. |
| RDI-C14 | Selected sufficient statistics can be merged across disjoint partitions. | E1, Section 8; E3 target | EXT-004 | Test overlap, retries, missing partitions and numerical tolerance. |
| RDI-C15 | Provenance, versioning and execution contracts can support bounded replay. | E0; E3 target | SPEC-009 | Test stale snapshots, inaccessible evidence and nondeterministic operators. |
| RDI-C16 | CDE can support controlled structural revisions and rollback. | E0; E3 target | RDI-013; EX-010 | Test concurrent updates, regressions and irreversible external effects. |
| RDI-C17 | LLM proposals can be separated from authorized executable calling paths. | E0; E3 target | RDI-012; EXT-005 | Reject invalid types, dependencies, budgets and unauthorized effects. |
| RDI-C18 | SQL views can express candidate perspectives subject to semantic qualification. | E0; E2/E3 target | EXT-006; SPEC-002 | Test join fan-out, leakage, missing states and changed row grain. |

## 6. Effectiveness and evolutionary hypotheses

| ID | Hypothesis | Evidence now | Required evidence and baseline |
|---|---|---|---|
| RDI-C19 | Local structural organization improves relevant residual discovery. | E0 | E4: global summary, nearest-neighbor and matched local models. |
| RDI-C20 | Two-phase localization reduces cost at acceptable candidate recall. | E0 | E3/E4: exhaustive comparison under equal recall constraints. |
| RDI-C21 | Residual-directed observation improves information utility per cost. | E0 | E4: random, fixed-order and uncertainty-based acquisition under equal budgets. |
| RDI-C22 | Multiple perspectives improve discrimination and conflict discovery. | E0 | E4: strongest single perspective, matched feature union and acquisition budgets. |
| RDI-C23 | In-situ computation reduces data movement without unacceptable loss or latency. | E0 | E3/E4: equivalent centralized computation, actual bytes and end-to-end cost. |
| RDI-C24 | Typed executable vocabulary improves valid method generation. | E0 | E4: direct SQL generation and fixed templates with matched model and token budgets. |
| RDI-C25 | Qualified branching improves adaptation while preserving prior capabilities. | E0 | E4/E5: frozen, widened and rebuilt structures; temporal holdouts. |
| RDI-C26 | Active imitation lowers target-domain method learning cost. | E0 | E4/E5: learning from scratch, generic templates and unadapted transfer. |
| RDI-C27 | Growing perspectives improve representation utility under constraints. | E0 | E4/E5: fixed views, feature selection and matched automated feature construction. |
| RDI-C28 | Execution-evidence self-modeling improves method failure diagnosis. | E0 | E4: static registry and trace-free proposal baseline. |
| RDI-C29 | Residual-addressed federated retrieval improves useful method coverage. | E0 | E5: local-only and non-directed retrieval with matched communication budgets. |
| RDI-C30 | RDI and MI-SESI can yield qualified reusable SIDC infrastructure. | E0 | E5: independent application integration, maintenance cost and semantic conformance. |

## 7. Non-claims and boundaries

RDI does not claim that CCC is necessarily a centroid, that masked dissimilarity is always a metric, that similarity establishes causation, or that a missing observation is a negative observation. It does not claim biological equivalence, consciousness, autonomous general intelligence, profitable trading, mineral discovery accuracy or legal decision authority. Functional biomimicry is an analogy and research motivation. SQL syntax alone does not establish data locality or distributed scalability. MORR is a candidate abstraction, not a demonstrated replacement for MapReduce. SIDC is a prospective infrastructure direction, not a released general-purpose runtime.

## 8. Bounded analytical evidence and reference check

Consider historical points `(2,3,8), (2,4,8), (3,3,9), (8,7,2), (9,7,3), (8,8,2)`. Use the illustrative partition A < 5 and a CCC representation consisting of per-feature means and intervals. This representation is one special case, not a universal definition of CCC.

The global C interval is [2,9], whereas the local intervals are [8,9] and [2,3]. A probe C=5 is globally compatible but locally incompatible with both intervals. This proves only that the chosen global interval loses this distinction (C03). For C09, projecting `(2,8)` and `(2,2)` onto the first coordinate yields identical observations despite different second coordinates. Complete coverage of that projection cannot distinguish the pair.

For C14, counts and sums over disjoint partitions add, and nonempty extrema merge by min/max. The mean must be weighted by counts. This does not prove arbitrary CCC, differential tree or residual mergeability. Duplicate partitions violate the disjointness assumption.

The following self-contained check reproduces these bounded consequences and a partial-observation example. It uses no external data or full SI-SQL runtime.

```python
from math import sqrt, isclose
rows = [(2,3,8),(2,4,8),(3,3,9),(8,7,2),(9,7,3),(8,8,2)]
L = [r for r in rows if r[0] < 5]
R = [r for r in rows if r[0] >= 5]
def interval(rs):
    return min(r[2] for r in rs), max(r[2] for r in rs)
def residual(x, bounds):
    if x is None:
        return None
    lo, hi = bounds
    return x-lo if x < lo else x-hi if x > hi else 0
assert interval(rows) == (2,9)
assert interval(L) == (8,9) and interval(R) == (2,3)
assert [residual(5, interval(g)) for g in (rows,L,R)] == [0,-3,2]
assert residual(None, interval(L)) is None
assert residual(0, interval(L)) == -8
q = (2,3,None)
def compare(q, group):
    mean = [sum(r[i] for r in group)/len(group) for i in range(3)]
    diffs = [(v-mean[i])**2 for i,v in enumerate(q) if v is not None]
    return (sqrt(sum(diffs)/len(diffs)) if diffs else None, len(diffs)/3)
d, coverage = compare(q,L)
assert isclose(d,1/3) and isclose(coverage,2/3)
assert compare(q,L)[0] < compare(q,R)[0]
assert residual(8,interval(L)) == 0 and residual(1,interval(L)) == -7
assert (2,8)[:1] == (2,2)[:1]
P,Q = rows[:4],rows[4:]
assert sum(r[2] for r in P)+sum(r[2] for r in Q) == 32
assert isclose((sum(r[2] for r in P)+sum(r[2] for r in Q))/(len(P)+len(Q)),16/3)
print('Reference checks passed; synthetic scope only.')
```

The partial query has coverage 2/3 and distance 1/3 to L under the selected masked RMS comparison. Acquiring C=8 yields zero interval residual; C=1 yields -7; acquisition failure leaves the residual undefined. Discovery of a larger residual can be a useful observation outcome. None of these outcomes authorizes an action or proves a new experience branch.

## 9. Evidence record and reproducibility

Each claim-evidence relation should retain claim ID and revision, evidence ID, supporting or challenging relation, evidence grade, assumptions, dataset and snapshot references, decision cutoff, perspective/metric/method versions, code revision, execution environment, baseline, resource budget, outcome, uncertainty, limitations and reviewer disposition. Record failures and negative results alongside successes. A digest can identify content but cannot establish its truth.

A proposed evidence record (not a new mandatory runtime schema):

```json
{
  "evidence_id": "RDI-EV-REF-001",
  "claim_refs": ["RDI-C03", "RDI-C09", "RDI-C14"],
  "relation": "SUPPORTS_WITHIN_SCOPE",
  "grade": "E2",
  "fixture": "CLAIMS-AND-EVIDENCE.md#8-bounded-analytical-evidence-and-reference-check",
  "scope": "synthetic interval and disjoint-statistics checks",
  "limitations": ["no independent domain data", "no integrated runtime"],
  "execution_record_ref": null,
  "disposition": "PENDING_ARCHIVAL_REVIEW"
}
```

This illustrative record becomes an accepted ledger entry only after the execution artifact and review are attached. Repeated use of the same fixture in multiple examples does not constitute independent replication.

## 10. Evaluation design and failure policy

Freeze training data, evaluation protocol, thresholds and baselines before inspecting held-out outcomes. Use temporal separation for event streams, spatial separation for exploration, case-level grouping for legal evidence and equipment-level grouping for engineering. Prevent leakage through SQL joins, feature normalization and repeated observations. Report sample sizes, uncertainty, abstentions, failures and all resource costs. Compare quality at matched cost and cost at matched quality; do not silently discard incomplete runs.

A claim is challenged when its stated prediction fails under its declared scope. Investigate data quality, representation, method, implementation and applicability before revising the claim. Do not rescue a failed hypothesis by retroactively narrowing its scope without recording the revision. Preserve original results. New thresholds require a new evaluation on independent evidence.

## 11. MVP evidence gates

| Stage | Required evidence | Not implied |
|---|---|---|
| MVP-0 | Reproducible minimal labs, missing-state handling, residual and direction checks | Real-world effectiveness |
| MVP-1 | Core SI-SQL contracts, integration tests, provenance, bounded execution and a data-local experiment | Distributed scalability |
| MVP-2 | At least two domain adapters sharing core semantics and independent evaluation of their application behavior | Universal transfer |
| MVP-3 | Multi-perspective acquisition, conflict handling and budgeted comparison | Autonomous representation growth |
| MVP-4 | Qualified incremental evolution, retention, rollback and method learning evaluation | General intelligence |

MVP-0 through MVP-2 are the basic planned RDI acceptance scope. MVP-3 and MVP-4 are advanced research. SIDC admission requires additional cross-project evidence; it is not automatically granted by completing RDI.

## 12. Related work as context, not validation

Case-based reasoning provides established context for retrieval, reuse, testing and learning from prior cases. MapReduce provides established context for reusable distributed computing abstractions. Neither establishes RDI-specific performance or novelty. The comparative research document should examine overlap and differences before making priority claims.

- Aamodt, A., and Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications*, 7(1), 39–59. https://doi.org/10.3233/AIC-1994-7104
- Dean, J., and Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. *OSDI*, 137–150. https://www.usenix.org/conference/osdi-04/mapreduce-simplified-data-processing-large-clusters

## 13. Companion research documents

- [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md): versioned claim identities and dependencies.
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md): operational predictions and falsification conditions.
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md): fair comparisons and research context.
- [Open Questions](OPEN-QUESTIONS.md) and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md): unresolved boundaries and invitations.
- [Benchmarks and Evaluation Metrics](BENCHMARKS-AND-EVALUATION-METRICS.md): measurement protocols.
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md): implementation and evidence milestones.

See also [MVP Architecture and Acceptance Criteria](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md). Companion links are planned release paths and require repository-level link checking.

## 14. Relay invitation

Contributors are invited to reproduce a bounded claim, submit a counterexample, improve a baseline, or test a method in an independently chosen domain. A useful relay should state exactly which claim it addresses, what evidence it contributes, and what remains unresolved. Negative findings are valuable when they expose a genuine structural or methodological boundary.

**Let evidence qualify claims, let counterexamples localize residuals, and let qualified revisions grow the research program.**
