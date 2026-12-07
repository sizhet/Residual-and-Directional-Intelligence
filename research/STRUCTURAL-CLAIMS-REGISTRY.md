# Structural Claims Registry

**Residual and Directional Intelligence (RDI)**  
**Release target:** v0.1.0 · Candidate research governance protocol · 2026-12-06

## 1. Purpose

This registry assigns stable identities to the thirty claims introduced in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md). It organizes claims, their research dependencies, qualification boundaries and revision histories. It is not an additional set of claims or a declaration of validated intelligence. The registry is intended to support incremental research, reproducible review and Collective Learning.

The companion evidence document remains the source of the initial claim wording and evidence policy. The registry adds governance metadata. The planned Testable Hypotheses document operationalizes predictions rather than silently changing claim meanings.

## 2. Identity and revision model

A claim has a stable local identifier, a semantic statement, a scope and immutable revisions. `RDI-C03@1` identifies revision 1 of claim RDI-C03. A release-qualified namespace such as `rdi:claim:RDI-C03@1` is a candidate UTN-compatible local expression, not a globally registered UTN. A DOI identifies a publication snapshot, not the truth of a claim.

Retain an ID for clarifications that preserve its central proposition. Assign a new ID when the proposition changes materially or splits into independently falsifiable propositions. Record `derived_from`, `narrows`, `supersedes` or `challenges` relationships. Never recycle an ID or erase a challenged revision. Initial revisions in this registry are numbered 1; no historical execution or approval record is implied.

## 3. Evidence and disposition

Use E0 Proposed, E1 Analytically Supported, E2 Reference Demonstrated, E3 Integrated Engineering Validated, E4 Domain Effectiveness Supported and E5 Cross-Domain or Longitudinal Support, as defined in the companion document. Targets are not achieved grades. A claim may be adequately supported by E1 within a mathematical scope; an E4 performance hypothesis cannot be established by a toy example.

Research dispositions are PROPOSED, SUPPORTED_WITHIN_SCOPE, CHALLENGED, CONFLICTED, INSUFFICIENT_EVIDENCE and SUPERSEDED. Keep disposition separate from evidence grade and from administrative activation of a registry revision. Runtime qualification outcomes in SPEC-007 remain separate. Initial E1 entries are bounded analytical or conceptual statements; all other entries remain E0 pending review. No independent audit of earlier examples is asserted here.

## 4. Canonical claim register

The following register preserves the original claim statements. `Research prerequisites` are proposed dependencies for planning evidence acquisition, not logical entailments or automatic transfers of evidence. All entries are revision 1. E1 entries have initial disposition SUPPORTED_WITHIN_SCOPE; E0 entries are PROPOSED. The companion evidence document supplies the detailed limitations and target experiments.


### Structural claims

| Claim | Canonical statement | Evidence now / target | Research prerequisites |
|---|---|---|---|
| RDI-C01 | Missing, unknown, observed absence, observed zero and not-applicable must remain distinguishable. | E0 contract; E2 target | None |
| RDI-C02 | Perspective-specific encoding and distance define the comparison space. | E0; E2 target | RDI-C01 |
| RDI-C03 | Local CCC can preserve distinctions erased by a global interval summary. | E1, Section 8; E2 target | RDI-C02 |
| RDI-C04 | Two-phase localization can separate candidate discovery from detailed comparison. | E0; E2 target | RDI-C02, RDI-C03 |
| RDI-C05 | Structural residuals can be represented as typed, provenance-bearing objects. | E0; E2 target | RDI-C01, RDI-C02, RDI-C03 |
| RDI-C06 | Forward and inverse CCC provide complementary conditional comparison roles. | E0; E2 target | RDI-C03, RDI-C05 |
| RDI-C07 | Similarity, compatibility and qualification are distinct judgments. | E1 conceptual distinction; E2 target | RDI-C02, RDI-C06 |
| RDI-C08 | Residuals can address observation, action, relocalization and evolution proposals. | E0; E2 target | RDI-C05, RDI-C07 |
| RDI-C09 | Coverage within a perspective does not imply sufficient discrimination. | E1, Section 8; E2 target | RDI-C02, RDI-C04 |
| RDI-C10 | Method and representation residuals can be retained separately from world-observation residuals. | E0 | RDI-C05, RDI-C08 |

### Engineering claims

| Claim | Canonical statement | Evidence now / target | Research prerequisites |
|---|---|---|---|
| RDI-C11 | A typed SI-SQL interface can expose structural computing without prescribing one physical engine. | E0; E3 target | RDI-C01, RDI-C02, RDI-C05 |
| RDI-C12 | Shared operators and calling paths can be reused with domain-specific adapters. | E0; E2/E3 target | RDI-C11 |
| RDI-C13 | MORR separates mapping, organization, reduction and residual roles. | E0 | RDI-C03, RDI-C05, RDI-C11 |
| RDI-C14 | Selected sufficient statistics can be merged across disjoint partitions. | E1, Section 8; E3 target | RDI-C03, RDI-C13 |
| RDI-C15 | Provenance, versioning and execution contracts can support bounded replay. | E0; E3 target | RDI-C01, RDI-C11 |
| RDI-C16 | CDE can support controlled structural revisions and rollback. | E0; E3 target | RDI-C05, RDI-C15 |
| RDI-C17 | LLM proposals can be separated from authorized executable calling paths. | E0; E3 target | RDI-C07, RDI-C11, RDI-C15 |
| RDI-C18 | SQL views can express candidate perspectives subject to semantic qualification. | E0; E2/E3 target | RDI-C02, RDI-C15, RDI-C17 |

### Effectiveness and evolutionary hypotheses

| Claim | Canonical statement | Evidence now / target | Research prerequisites |
|---|---|---|---|
| RDI-C19 | Local structural organization improves relevant residual discovery. | E0; E4: global summary, nearest-neighbor and matched local models. | RDI-C03, RDI-C05 |
| RDI-C20 | Two-phase localization reduces cost at acceptable candidate recall. | E0; E3/E4: exhaustive comparison under equal recall constraints. | RDI-C04, RDI-C15 |
| RDI-C21 | Residual-directed observation improves information utility per cost. | E0; E4: random, fixed-order and uncertainty-based acquisition under equal budgets. | RDI-C08, RDI-C15 |
| RDI-C22 | Multiple perspectives improve discrimination and conflict discovery. | E0; E4: strongest single perspective, matched feature union and acquisition budgets. | RDI-C09, RDI-C18, RDI-C21 |
| RDI-C23 | In-situ computation reduces data movement without unacceptable loss or latency. | E0; E3/E4: equivalent centralized computation, actual bytes and end-to-end cost. | RDI-C11, RDI-C13, RDI-C14, RDI-C15 |
| RDI-C24 | Typed executable vocabulary improves valid method generation. | E0; E4: direct SQL generation and fixed templates with matched model and token budgets. | RDI-C11, RDI-C17 |
| RDI-C25 | Qualified branching improves adaptation while preserving prior capabilities. | E0; E4/E5: frozen, widened and rebuilt structures; temporal holdouts. | RDI-C10, RDI-C16, RDI-C19 |
| RDI-C26 | Active imitation lowers target-domain method learning cost. | E0; E4/E5: learning from scratch, generic templates and unadapted transfer. | RDI-C12, RDI-C17, RDI-C25 |
| RDI-C27 | Growing perspectives improve representation utility under constraints. | E0; E4/E5: fixed views, feature selection and matched automated feature construction. | RDI-C09, RDI-C18, RDI-C25 |
| RDI-C28 | Execution-evidence self-modeling improves method failure diagnosis. | E0; E4: static registry and trace-free proposal baseline. | RDI-C10, RDI-C15, RDI-C17 |
| RDI-C29 | Residual-addressed federated retrieval improves useful method coverage. | E0; E5: local-only and non-directed retrieval with matched communication budgets. | RDI-C12, RDI-C26 |
| RDI-C30 | RDI and MI-SESI can yield qualified reusable SIDC infrastructure. | E0; E5: independent application integration, maintenance cost and semantic conformance. | RDI-C12, RDI-C13, RDI-C23, RDI-C25, RDI-C26, RDI-C27 |

## 5. Traceability and challenge register

A traceability reference is a research location, not proof of a claim. The identifiers below refer to the planned repository inventory. For effectiveness hypotheses, the listed baselines are mandatory comparison candidates to refine in the evaluation protocol.

| Claim | Research trace or evaluation challenge |
|---|---|
| RDI-C01 | RDI-002; SPEC-001; EX-002; A source may not provide enough metadata to distinguish states; preserve uncertainty. |
| RDI-C02 | SPEC-002; RDI-002; Different normalization or feature semantics can reverse ranking. |
| RDI-C03 | RDI-003; EX-001; EXT-003; Poor partitions may erase distinctions or overfit. |
| RDI-C04 | RDI-004; SPEC-004; Unsafe pruning can discard the best candidate. |
| RDI-C05 | RDI-005; SPEC-005; EX-002; Attribution may remain unresolved; types may overlap. |
| RDI-C06 | RDI-006; SPEC-007; Inverse results may be nonunique, empty or underdetermined. |
| RDI-C07 | SPEC-007; EX-004; A close historical analogue may be inapplicable. |
| RDI-C08 | RDI-007; SPEC-006; EX-003; No feasible direction may exist under current constraints. |
| RDI-C09 | RDI-009; EX-008; EXT-006; A fully observed projection may map different cases to identical values. |
| RDI-C10 | RDI-013; EXT-002; EXT-006; Attribution can be joint or unresolved; do not overwrite original evidence. |
| RDI-C11 | RDI-011; SPEC-008; Implement equivalent contracts on distinct execution bindings. |
| RDI-C12 | EX-009; EXT-007; Test semantic mismatches, incompatible versions and domain leakage. |
| RDI-C13 | RDI-010; EXT-003; Compare alternative decompositions; test whether roles add unnecessary complexity. |
| RDI-C14 | EXT-004; Test overlap, retries, missing partitions and numerical tolerance. |
| RDI-C15 | SPEC-009; Test stale snapshots, inaccessible evidence and nondeterministic operators. |
| RDI-C16 | RDI-013; EX-010; Test concurrent updates, regressions and irreversible external effects. |
| RDI-C17 | RDI-012; EXT-005; Reject invalid types, dependencies, budgets and unauthorized effects. |
| RDI-C18 | EXT-006; SPEC-002; Test join fan-out, leakage, missing states and changed row grain. |
| RDI-C19 | E4: global summary, nearest-neighbor and matched local models. |
| RDI-C20 | E3/E4: exhaustive comparison under equal recall constraints. |
| RDI-C21 | E4: random, fixed-order and uncertainty-based acquisition under equal budgets. |
| RDI-C22 | E4: strongest single perspective, matched feature union and acquisition budgets. |
| RDI-C23 | E3/E4: equivalent centralized computation, actual bytes and end-to-end cost. |
| RDI-C24 | E4: direct SQL generation and fixed templates with matched model and token budgets. |
| RDI-C25 | E4/E5: frozen, widened and rebuilt structures; temporal holdouts. |
| RDI-C26 | E4/E5: learning from scratch, generic templates and unadapted transfer. |
| RDI-C27 | E4/E5: fixed views, feature selection and matched automated feature construction. |
| RDI-C28 | E4: static registry and trace-free proposal baseline. |
| RDI-C29 | E5: local-only and non-directed retrieval with matched communication budgets. |
| RDI-C30 | E5: independent application integration, maintenance cost and semantic conformance. |

## 6. Dependency semantics and evidence isolation

Distinguish four relationship types: RESEARCH_PREREQUISITE (planning order), USES_CONTRACT (implementation dependency), DERIVED_UNDER_ASSUMPTIONS (explicit derivation), and CHALLENGES (opposing evidence or proposition). Only the first is populated in the initial dependency graph. A derivation must name its assumptions and proof; a contract dependency must pin its version. A challenge may point across revisions and need not be acyclic.

The prerequisite graph is acyclic in this release. A downstream claim cannot inherit a grade merely because its prerequisites have evidence. For example, C03 establishes a bounded distinction between global and local intervals, while C19 asks whether local organization improves relevant residual discovery in independent domain evaluations. C03 does not prove C19. C14 concerns selected mergeable statistics, not arbitrary distributed CCC. C30 requires independent cross-project integration and cannot be established by accumulating E2 demonstrations.

When a prerequisite changes, mark dependent reviews as due. Do not automatically reject or downgrade every dependent claim: inspect whether the changed scope or contract is actually used. Shared fixtures and evidence sources must retain common lineage to prevent counting repeated demonstrations as independent replication.

## 7. Candidate claim revision object

The following JSON is an illustrative registry projection, not a mandatory SI-SQL runtime schema. Null approval and execution references explicitly indicate that no such record is attached.

```json
{
  "claim_id": "RDI-C03",
  "revision": 1,
  "semantic_id": "rdi:claim:RDI-C03@1",
  "statement": "Local CCC can preserve distinctions erased by a global interval summary.",
  "scope": "Existential claim for the interval representation in the declared fixture",
  "claim_class": "STRUCTURAL",
  "evidence_grade": "E1",
  "disposition": "SUPPORTED_WITHIN_SCOPE",
  "target_grade": "E2",
  "research_prerequisites": ["RDI-C02@1"],
  "evidence_refs": ["CLAIMS-AND-EVIDENCE.md#8-bounded-analytical-evidence-and-reference-check"],
  "counterexample_boundary": "Poor partitions may erase distinctions or overfit.",
  "previous_revision": null,
  "approval_ref": null,
  "execution_record_ref": null
}
```

A production registry should also record authorship, review time, snapshot digest, evidence relation and scope, policy revision, open residuals and change rationale. A digest identifies content; it does not verify the claim.

## 8. Claim lifecycle and constrained revision

1. Propose a claim with scope, expected evidence and falsification conditions.
2. Register an immutable revision and inspect dependencies.
3. Attach supporting and challenging evidence with provenance.
4. Qualify the claim against its own scope and evidence requirements.
5. Localize residuals: ambiguity, missing evidence, contradiction, implementation failure, or applicability failure.
6. Propose clarification, narrowing, branching, supersession or further investigation.
7. Independently review and authorize the revision; retain the previous revision and its evidence.
8. Reassess affected dependencies and publish a versioned registry snapshot.

CDE is a candidate governance pattern for these transitions. Activation of a revised statement does not activate a runtime method. Rollback restores a selected registry revision, not the historical state of the world. An unfavorable result must not be deleted or retroactively excluded without a documented protocol change.

## 9. Worked claim residual

For C03, the global C interval [2,9] accepts probe 5 while local intervals [8,9] and [2,3] yield signed residuals -3 and +2. This supports the existential claim under the chosen representation. Suppose a future benchmark finds that a learned partition performs worse than a global model on held-out cases. That challenges the effectiveness hypothesis C19 under its declared conditions, but does not refute C03's existential example. If a new interval implementation fails to reproduce the fixture, investigate the implementation before attributing the failure to the mathematical statement.

A proposed new claim that local CCC always outperforms global summaries would require a distinct ID and is not supported by the existing evidence. A negative benchmark may motivate a conditional method: select local organization only when independently qualified for the task. Preserve both the original result and the new proposal.

## 10. Registry as an RDI research object

Claims may be organized by semantic role, assumptions, evidence requirements and failure modes. A differential organization can expose distinctions between structural, engineering and effectiveness claims. A claim CCC may summarize shared assumptions or recurring evidence gaps, but must not collapse distinct propositions or imply that consensus establishes truth.

Forward comparison can retrieve expected evidence requirements for a claim family; inverse comparison can retrieve candidate claims affected by a failed assumption. Residuals may then address research directions: OBSERVE (collect evidence), ACT (perform an authorized experiment), RE_LOCALIZE (inspect another explanation), or EVOLVE (propose a revision). These are candidate applications of RDI, not demonstrated autonomous scientific reasoning. Research actions remain subject to independent authorization and ethical constraints.

## 11. Registry integrity reference check

The following standard-library check validates the initial planning graph, not the truth of any claim. It also demonstrates that a change to a prerequisite creates a review obligation rather than an automatic grade change.

```python

deps = {'RDI-C01': [], 'RDI-C02': ['RDI-C01'], 'RDI-C03': ['RDI-C02'], 'RDI-C04': ['RDI-C02', 'RDI-C03'], 'RDI-C05': ['RDI-C01', 'RDI-C02', 'RDI-C03'], 'RDI-C06': ['RDI-C03', 'RDI-C05'], 'RDI-C07': ['RDI-C02', 'RDI-C06'], 'RDI-C08': ['RDI-C05', 'RDI-C07'], 'RDI-C09': ['RDI-C02', 'RDI-C04'], 'RDI-C10': ['RDI-C05', 'RDI-C08'], 'RDI-C11': ['RDI-C01', 'RDI-C02', 'RDI-C05'], 'RDI-C12': ['RDI-C11'], 'RDI-C13': ['RDI-C03', 'RDI-C05', 'RDI-C11'], 'RDI-C14': ['RDI-C03', 'RDI-C13'], 'RDI-C15': ['RDI-C01', 'RDI-C11'], 'RDI-C16': ['RDI-C05', 'RDI-C15'], 'RDI-C17': ['RDI-C07', 'RDI-C11', 'RDI-C15'], 'RDI-C18': ['RDI-C02', 'RDI-C15', 'RDI-C17'], 'RDI-C19': ['RDI-C03', 'RDI-C05'], 'RDI-C20': ['RDI-C04', 'RDI-C15'], 'RDI-C21': ['RDI-C08', 'RDI-C15'], 'RDI-C22': ['RDI-C09', 'RDI-C18', 'RDI-C21'], 'RDI-C23': ['RDI-C11', 'RDI-C13', 'RDI-C14', 'RDI-C15'], 'RDI-C24': ['RDI-C11', 'RDI-C17'], 'RDI-C25': ['RDI-C10', 'RDI-C16', 'RDI-C19'], 'RDI-C26': ['RDI-C12', 'RDI-C17', 'RDI-C25'], 'RDI-C27': ['RDI-C09', 'RDI-C18', 'RDI-C25'], 'RDI-C28': ['RDI-C10', 'RDI-C15', 'RDI-C17'], 'RDI-C29': ['RDI-C12', 'RDI-C26'], 'RDI-C30': ['RDI-C12', 'RDI-C13', 'RDI-C23', 'RDI-C25', 'RDI-C26', 'RDI-C27']}
assert len(deps) == 30
assert set(deps) == {f"RDI-C{i:02d}" for i in range(1,31)}
assert all(len(v) == len(set(v)) for v in deps.values())
assert all(d in deps and d != c for c, ds in deps.items() for d in ds)
visited, visiting = set(), set()
def visit(c):
    if c in visiting:
        raise ValueError("prerequisite cycle")
    if c in visited:
        return
    visiting.add(c)
    for d in deps[c]:
        visit(d)
    visiting.remove(c)
    visited.add(c)
for c in deps:
    visit(c)
assert len(visited) == 30
def affected(changed):
    due = set()
    while True:
        new = {c for c, ds in deps.items() if set(ds) & (due | {changed})}
        if new <= due:
            return due
        due |= new
assert "RDI-C19" in affected("RDI-C03")
assert "RDI-C30" in affected("RDI-C03")
assert "RDI-C03" not in affected("RDI-C03")
grades = {c: "E1" if c in {"RDI-C03","RDI-C07","RDI-C09","RDI-C14"} else "E0" for c in deps}
before = grades.copy()
review_due = affected("RDI-C03")
assert grades == before
assert sum(g == "E1" for g in grades.values()) == 4
print(f"Registry checks passed: {len(deps)} claims; {len(review_due)} downstream reviews for C03.")
```


## 12. Release acceptance and review protocol

For v0.1.0, require unique IDs, exact canonical wording, explicit scopes and evidence grades, resolvable prerequisite IDs, an acyclic prerequisite graph, preserved counterexample boundaries and no unsupported evidence promotion. Cross-check claim IDs in subsequent hypothesis, benchmark and roadmap documents. Record disagreements as evidence residuals rather than silently resolving them by majority vote.

For later releases, add immutable revision manifests, machine-readable evidence links, independent reviewer records, stale-dependency detection and regression checks. A registry implementation may use SQL tables for claims, revisions, relationships and evidence links; this does not require new mandatory SI-SQL operators. The reference check above does not implement persistence, authorization or concurrent updates.

## 13. Relay and open research

Investigate whether explicit claim dependencies reduce review effort, whether residual-addressed evidence retrieval improves falsification coverage, and whether claim organization preserves minority counterexamples better than flat summaries. Compare with a conventional issue tracker or evidence ledger at matched review budgets. These questions are proposed research directions, not additional canonical claim IDs.

Companion documents: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Open Questions](OPEN-QUESTIONS.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), [Benchmarks and Evaluation Metrics](BENCHMARKS-AND-EVALUATION-METRICS.md), and [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md). Links to later documents are planned until those files are generated.

**Research principle:** Give claims stable identities, preserve their evidence and counterexamples, distinguish dependency from proof, and evolve the registry through qualified revisions.
