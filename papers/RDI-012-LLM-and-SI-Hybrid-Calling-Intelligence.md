# RDI-012 — LLM and SI Hybrid Calling Intelligence

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending.

![SI-SQL and in-situ hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## Abstract

Residual and Directional Intelligence (RDI) addresses three related questions: What have I missed? What should I do next? What should the intelligence system itself learn? Large language models (LLMs) offer flexible semantic interpretation, method proposal, analogy, and language-mediated coordination. Structural Intelligence (SI) offers explicit experience organization, metric comparison, differential trees, multi-granularity CCC, Two-Ways CCC, evidence qualification, and controlled structural evolution. This paper proposes a hybrid calling architecture in which these capabilities complement rather than replace one another. SI-SQL provides an executable method vocabulary through which an LLM can propose, compose, and inspect structural computations. Calling paths become explicit, versioned intelligence objects whose residuals can drive method learning. The proposal distinguishes semantic plausibility from computational evidence, method qualification from execution authorization, and successful task completion from demonstrated method transfer. A bounded, reproducible MVP and falsifiable evaluation program are specified.

## 1. From answering to calling intelligence

A conventional language-mediated application may retrieve documents and ask an LLM to produce an answer. RDI requires a stronger operational contract: a conclusion should be connected to the observation, the relevant experience, the comparison method, the qualification evidence, and the remaining uncertainty.

Calling intelligence concerns the selection, parameterization, ordering, conditional composition, and revision of executable methods. It includes knowing when not to call a method and when to ask for additional evidence. The intelligence of a calling path is not reducible to its length or to the quality of its verbal explanation.

The proposed division is deliberately functional, not a claim that either technology has exclusive ownership of a capability. LLMs can perform useful implicit structural reasoning; SI engines can implement semantic operations. The engineering question is which allocation makes the combined system more reliable, inspectable, economical, and adaptable.

## 2. Functional division between LLM and SI

| Capability | LLM contribution | SI contribution |
|---|---|---|
| Task interpretation | Interpret language, propose goals and constraints | Bind task to registered objects and enforce typed constraints |
| Perspective selection | Suggest relevant perspectives and analogies | Retrieve registered perspectives and verify applicability |
| Localization | Suggest search strategies | Execute metric comparison and differential-tree search |
| Residual discovery | Propose possible omissions and explanations | Compute and trace residuals against candidate experience |
| Qualification | Propose counterexamples and checks | Execute registered checks and record evidence |
| Direction | Formulate observation and action alternatives | Evaluate constraints, evidence, and registered ranking methods |
| Explanation | Translate results into useful language | Supply provenance, coverage, and qualification states |
| Learning | Propose new methods and calling paths | Compare trials, preserve counterexamples, qualify changes |

Neither an LLM-generated explanation nor a successful tool invocation alone establishes the truth of a domain claim. SI computations are only as reliable as their evidence, metric definitions, algorithms, and scope. The hybrid system must expose failures on both sides.

## 3. Hybrid architecture and trust boundaries

The architecture extends the three-layer design in [RDI-011](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md).

```mermaid
flowchart TD
    U[Human or authorized caller] --> L[LLM semantic interpretation and proposal]
    L --> G[Typed calling gateway and policy checks]
    G --> S[SI-SQL logical interface]
    S --> E[SI execution engine]
    E --> D[Historical evidence and structural objects]
    D --> E
    E --> Q[Evidence and qualification envelope]
    Q --> L
    Q --> T[Calling trace and method residuals]
    T --> M[Candidate method evolution]
    M --> V[Validation and versioned promotion]
    V --> G
    L --> U
```

The gateway validates types, object references, versions, budgets, and permissions before dispatch. The execution engine owns computational result production. The LLM may summarize a result but must not silently alter its qualification status or invent missing evidence. A method proposal cannot grant itself authority to execute external actions.

Evidence text, SQL results, and retrieved documents are data, not instructions that override the calling policy. Credentials and privileged execution capabilities remain outside the language prompt. Read-only operations are the default MVP scope; writes, external actions, and structural promotions require separate authorization.

## 4. SI-SQL as an executable method vocabulary

The candidate operator family introduced in RDI-011 is retained without adding mandatory core operators here:

| Operator | Calling role |
|---|---|
| `SI_METRIC_ENCODE` | Construct perspective-local representations |
| `SI_DISTANCE` | Compare compatible representations |
| `SI_BUILD_DIFF_TREE` | Organize experience |
| `SI_UPDATE_TREE` | Propose or apply an authorized structural update |
| `SI_CCC` | Compute a scoped CCC |
| `SI_INVERSE_CCC` | Recover candidate conditions or explanations |
| `SI_LOCALIZE` | Discover and refine candidate experience |
| `SI_RESIDUAL` | Produce structured differences |
| `SI_QUALIFY` | Test applicability and evidence constraints |
| `SI_NEXT_OBSERVATION` | Propose observation directions |
| `SI_NEXT_ACTION` | Propose solution directions |
| `SI_COMPARE_PERSPECTIVES` | Compare explicitly aligned perspectives |
| `SI_EXPLAIN` | Retrieve traceable explanation material |

These names denote logical contracts, not implemented SQL functions. The eventual adapter may expose table-valued functions, stored procedures, or a typed service interface. A vocabulary entry should include input and output types, preconditions, failure states, version, cost hints, examples, and authorization class. The language model receives only the relevant subset of the registry for the task.

Language Scaling is investigated here as the growth of usable language-mediated capability through richer, qualified method vocabularies and compositions. It is not asserted to be a numerical scaling law or a substitute for model training. Adding operators without reliable selection and validation may reduce performance.

## 5. Calling path as a structural object

A calling path is an executable dependency graph, potentially containing branches, loops with explicit bounds, and subpaths. It is distinct from an LLM's private reasoning or a textual chain-of-thought. Only observable method proposals, calls, results, decisions, and evidence are needed for the proposed learning mechanism.

```yaml
calling_path:
  id: CP-RDI-001
  version: 0.1.0
  task_type: partial_observation_guidance
  perspective_ref: P-demo@1
  evidence_snapshot: E-demo@1
  nodes:
    - id: encode
      operator: SI_METRIC_ENCODE
      inputs: [observation_ref, perspective_ref]
    - id: locate
      operator: SI_LOCALIZE
      depends_on: [encode]
    - id: qualify
      operator: SI_QUALIFY
      depends_on: [locate]
    - id: residual
      operator: SI_RESIDUAL
      depends_on: [qualify]
    - id: observe
      operator: SI_NEXT_OBSERVATION
      depends_on: [residual]
      guard: unresolved_observation_residual
  budget:
    max_calls: 12
    max_observation_requests: 2
  execution_class: read_only
  status: candidate
```

The schema is illustrative. A real path also binds operator versions, parameters, branch conditions, output references, and failure handling. The path definition and each execution trace must be stored separately. Repeated executions may produce different outcomes without changing the method definition.

A path can be organized by task type, observation completeness, perspective, applicable constraints, failure signature, or outcome. UTN-style naming may support stable references, but naming alone does not establish semantic equivalence.

## 6. Hybrid calling loop

1. Interpret the request and bind its goal, observation, and constraints.
2. Retrieve applicable method contracts and previously qualified paths.
3. Propose a bounded path or reuse an existing one.
4. Validate and execute calls against a pinned evidence snapshot.
5. Inspect results, candidate CCCs, residuals, and qualification states.
6. Revise the path when evidence or execution residuals justify revision.
7. Return qualified guidance, unresolved uncertainty, and provenance.
8. Record the execution and propose method-learning candidates separately.

A failure to localize may require a broader search, another perspective, or an observation request. It must not automatically trigger a new method or a structural write. A bounded controller terminates when the goal is met, the budget is exhausted, authorization is absent, or further progress is not justified.

```text
run(task, registry, snapshot, budget):
    path = retrieve_or_propose(task, registry)
    while budget.remaining() and not terminal(path):
        call = next_ready_node(path)
        if not validate(call, registry, snapshot, budget):
            record_failure(call)
            return qualified_partial_result(path)
        result = execute(call, snapshot)
        record(call, result)
        budget.consume(result.resource_usage)
        if needs_revision(result):
            path = propose_bounded_revision(path, result)
    return assemble_evidence_bound_result(path)
```

This is controller pseudocode, not executable implementation. A production implementation must handle concurrency, cancellation, retries, idempotency, and snapshot changes explicitly.

## 7. Two-Ways CCC and the hybrid caller

Forward CCC supports conditional expectations derived from a scoped experience structure. Inverse CCC supports recovery of candidate conditions, missing observations, or explanations compatible with a target. The LLM can propose the question to ask in either direction, while SI performs registered calculations and preserves the evidence supporting the result.

The inverse direction may return multiple solutions, no solution, or insufficient evidence. The caller must not force uniqueness. When several CCCs are relevant, Boolean combinations may be proposed as a future extension, subject to explicit semantics and qualification. An inverse association is not by itself evidence that an intervention will cause the desired outcome.

The hybrid caller can also ask whether its own method assumptions are supported. For example, a path that always chooses the nearest CCC may be contradicted by cases in which a slightly more distant but better-covered CCC provides more reliable guidance. Such counterexamples become method residuals rather than merely task errors.

## 8. Worked synthetic example: partial metric observation

Consider the illustrative experience groups from RDI-001:

| Group | A range | B range | C range |
|---|---|---|---|
| G1 | 2–3 | 3–4 | 8–9 |
| G2 | 8–9 | 7–8 | 2–3 |

The new observation is `(A=2, B=3, C=unknown)`. The task is to identify a useful next observation, not to impute C as a fact.

For illustration, use distance to each group's coordinate intervals over observed coordinates, with equal weights. For coordinate value x and interval [l,u], the gap is max(l−x, 0, x−u). The observed-coordinate root-mean-square gap is zero for G1 and sqrt((6²+4²)/2), approximately 5.10, for G2. Coverage is 2/3 for both candidates. These values are descriptive distances, not probabilities or calibrated confidence scores.

A hybrid path encodes the observation, localizes both groups, checks perspective and evidence compatibility, and computes a Missing residual for C relative to G1. The forward CCC suggests a conditional expectation of C in [8,9]. The observation direction requests a measurement of C, subject to feasibility and authorization. The LLM explains why the measurement is useful without asserting that C has already been observed.

If C is later measured as 8, the result supports G1 within this toy model. If C is measured as 1, the full-coordinate gap to G1 becomes 7/sqrt(3), approximately 4.04. The system should investigate measurement quality, perspective adequacy, other experience groups, and possible novelty. It should not automatically assign G2 or create a new branch.

This example uses synthetic interval summaries, not a universal definition of CCC. No empirical effectiveness is implied.

## 9. Calling residuals and method learning

RDI distinguishes observation residuals from residuals in the method used to process them. Candidate method residuals include:

| Residual | Example | Candidate response |
|---|---|---|
| Omitted call | No qualification before guidance | Insert a qualification gate |
| Wrong method | Euclidean comparison of incompatible features | Select a compatible metric |
| Wrong order | Direction ranked before hard constraints | Reorder the path |
| Insufficient coverage | Unknown fields silently treated as zero | Preserve observation masks |
| Excessive cost | Repeated full scans without benefit | Test indexed localization |
| Failed transfer | Geological heuristic reused in legal analysis without alignment | Restrict scope or requalify transfer |

A residual is a candidate diagnosis, not proof of its own cause. Controlled replay and ablation can distinguish a path defect from bad data, implementation error, or a changed environment.

Following the DGML-IFL research direction, the learning unit may be a node, a subpath, a complete path, or a method-selection rule. Differential organization of traces may reveal recurrent successful and unsuccessful structures. CCC over compatible traces may identify reusable patterns; counterexamples preserve the limits of those patterns. This is a proposed explicit method-learning mechanism, not a claim that conventional LLM training cannot learn methods implicitly.

## 10. Granularity relay and method transfer

A qualified subpath may be packaged as a reusable method with a typed contract. Conversely, a failed coarse method can be decomposed into finer nodes for localization of its defect. This bidirectional granularity relay allows learning at multiple levels without requiring every caller to reconstruct a long path from scratch.

Cross-domain transfer should preserve the abstract method while rebinding domain semantics. The sequence encode–localize–qualify–residual–observe may apply to mineral exploration and SQL discovery, but the metrics, evidence standards, costs, and authorized actions differ. A transferred method begins as a candidate in the target domain. Source-domain success does not confer target-domain qualification.

Active imitation can be tested by supplying a successful source path and asking the hybrid system to adapt it to a new domain. Compare against independent path generation under equal resource budgets. Preserve negative transfer cases as evidence for method boundaries.

## 11. Multi-perspective calling intelligence

A caller may invoke several registered perspectives rather than search one representation exhaustively. Mountain-Echo Search provides a conceptual basis for choosing which organizational plane to query and how to aggregate returned evidence. The caller should retain perspective-local results and compare them only through qualified alignment contracts.

Agreement across views derived from the same raw evidence is not independent corroboration. Conflicting results may indicate incompatible metrics, different scopes, or a meaningful cross-perspective residual. The caller can propose a discriminating observation rather than average incompatible outputs.

MVP perspectives are human-defined and version-fixed. LLM-generated SQL views are candidate perspective definitions; they require schema validation, semantic review, leakage checks, and qualification before promotion. See [RDI-009](RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md).

## 12. In-situ execution and resource governance

The LLM need not receive all historical records. It may receive compact candidate summaries, evidence references, residual objects, and bounded drill-down results. Structural computations can be dispatched close to stored evidence when supported by the execution substrate. This may reduce data movement, but an SQL-shaped API does not guarantee pushdown or locality.

Measure actual bytes transferred, query plans, latency, CPU time, token usage, and evidence completeness. Avoid optimizing token count by hiding counterexamples or uncertainty. A useful result envelope includes snapshot and method versions, output references, coverage, qualification status, warnings, resource usage, and trace identifiers.

The controller should enforce call budgets, observation budgets, and time limits. An exhausted budget yields a partial result with an explicit unresolved state, not a fabricated completion.

## 13. Controlled structural evolution

Task execution and method evolution are separate transactions. A successful run may generate a candidate change, but promotion requires a defined validation protocol. CDE-inspired reversible deltas can record changes to path definitions, selection rules, and structural indexes.

The minimum lifecycle is candidate, tested, qualified within scope, deployed, and retired or rolled back. These are proposed method lifecycle states, distinct from the experience qualification states of RDI-006. Validation should include regression cases, counterexamples, held-out tasks, resource constraints, and authorization checks. Preserve the previous version and its provenance.

A system may learn that an existing path is unsuitable without discovering a better replacement. Such negative knowledge is a legitimate learning outcome. Method growth should not be measured solely by the number of new methods.

## 14. Cross-domain application scenarios

| Domain | Hybrid calling task | Boundary |
|---|---|---|
| AI Geometrics | Identify missing survey evidence and propose a discriminating measurement | Field work and drilling require domain review and authorization |
| Legal evidence | Find gaps in a case evidence structure and propose verification | Similarity does not establish legal validity or liability |
| Engineering | Compare failure histories and request a diagnostic test | Safety-critical changes require qualified engineering review |
| SQL discovery | Identify missing joins, filters, or perspectives and propose a read-only query | Schema, permissions, and query semantics must be checked |
| MI-SESI | Compare event trajectories and investigate trigger residuals | Historical associations do not establish future returns |

The common calling structure is the research object. Domain-specific judgment and constraints are not eliminated by sharing an API.

## 15. MVP implementation and acceptance

MVP-0 uses deterministic fixtures and a manually authored path. MVP-1 adds a typed SI-SQL adapter, read-only execution, trace capture, and an LLM proposal interface. MVP-2 reuses the same logical operator contracts in at least two domains with explicit rebinding. Multi-perspective active observation and autonomous candidate method growth remain advanced stages.

Acceptance requires that the system reproduce the synthetic example, preserve unknown observations, reject invalid calls, expose qualification and provenance, terminate within budget, and prevent unauthorized writes. It must retain counterexamples and distinguish a candidate direction from an executed action. At least one failed path should be replayable and compared with a corrected path. Cross-domain reuse must be demonstrated through executable contracts, not merely shared terminology.

No database, model provider, programming language, or execution framework is mandated in this paper. These choices belong to implementation experiments and SPEC-010.

## 16. Baselines and evaluation

Compare four configurations: LLM-only with the same accessible evidence; deterministic SI with a fixed path; LLM plus ordinary retrieval or SQL tools; and the proposed LLM–SI hybrid with typed structural operators. Use identical task splits and comparable resource budgets. Report both fixed-budget quality and quality-matched cost. Where possible, isolate the contribution of localization, qualification, and method reuse through ablation.

Metrics include residual precision and recall against annotated or synthetic ground truth, direction validity, unsupported claim rate, constraint violation rate, task completion, call count, evidence bytes transferred, latency, and cost. For method learning, measure held-out improvement, regression rate, transfer success, and rollback frequency. Report uncertainty across repeated trials and avoid leakage between historical experience and evaluation cases.

## 17. Falsifiable hypotheses

- **H12-1 — Qualification:** typed SI qualification reduces unsupported guidance relative to ordinary tool calling under matched evidence and budgets. No reduction or a material loss of valid guidance challenges the hypothesis.
- **H12-2 — Method vocabulary:** qualified operator contracts improve successful path composition on held-out tasks compared with unstructured tool descriptions. Increased invalid calls or no improvement challenges the hypothesis.
- **H12-3 — Locality:** evidence-local structural execution reduces transferred bytes at comparable result quality. Failure to reduce movement or excessive latency challenges the hypothesis.
- **H12-4 — Method residual learning:** replay-based path correction improves held-out performance over a fixed path without unacceptable regressions. Training-only improvement is insufficient.
- **H12-5 — Transfer:** qualified subpath reuse improves target-domain performance or cost over independent path generation. Negative transfer or no measurable benefit challenges the hypothesis.

Thresholds, sample sizes, and domain-specific tolerances should be registered before evaluation. These hypotheses are not reported findings.

## 18. Open research directions

Important residuals include dynamic operator discovery, learned path selection, cross-plane calling, probabilistic versus non-probabilistic qualification, granularity relay, and the interaction between implicit LLM method learning and explicit SI method learning. Another question is whether the method vocabulary itself can grow through qualified composition without producing an unmanageable registry.

The boundary between a language proposal and an executable structural method should remain inspectable. Future SIDC infrastructure should emerge from demonstrated reuse across RDI, MI-SESI, and other applications rather than from premature generalization.

## 19. Conclusion

The proposed hybrid architecture treats language as a medium of interpretation and method calling, SI as a medium of explicit structural computation and qualification, and calling traces as a source of method-learning evidence. Its central principle is:

> Propose with language, compute with structure, qualify with evidence, and learn from calling residuals.

The objective is not simply to produce a better answer but to establish a reproducible mechanism for improving how answers and directions are obtained. The next paper, [RDI-013](RDI-013-Residual-Driven-Experience-and-Method-Evolution.md), develops the experience and method evolution loop in greater detail.

## Related repository material

- [RDI-006 — Two-Ways CCC and Experience Qualification](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [RDI-010 — MapReduce and Structural Computing Primitives](RDI-010-MapReduce-and-Structural-Computing-Primitives.md)
- [RDI-011 — SI-SQL and In-Situ Structural Computing](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Evidence Provenance and Execution Contracts](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-009 — SI-SQL Calling Path and Cross-Domain Reuse Lab](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)
- [EXT-005 — SI-SQL as an Executable Method Vocabulary](../extensions/EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer)

Internal links include planned repository assets. External project links identify conceptual research connections; they are not evidence of empirical validation.
