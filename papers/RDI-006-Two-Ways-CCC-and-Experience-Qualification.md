# RDI-006 — Two-Ways CCC and Experience Qualification

**From Candidate Historical Experience to Evidence-Constrained, Bidirectional Structural Guidance**

| Document metadata | Value |
|---|---|
| Project | Residual and Directional Intelligence (RDI) |
| Document | RDI-006 |
| Version | v0.1.0 |
| Status | Specification-first research proposal |
| Evidence status | Proposed mechanisms and synthetic examples; empirical validation pending |

![Two-Ways CCC and experience qualification](../figures/Fig-006-Two-Ways-CCC-and-Experience-Qualification.png)

*Figure 6. Proposed bidirectional computation, counterevidence checking, candidate qualification, and feedback to experience evolution.*

## Abstract

Historical similarity does not establish the applicability of historical experience. Residual and Directional Intelligence (RDI) therefore requires an explicit qualification mechanism between candidate localization and actionable guidance. This paper develops Two-Ways CCC as a bidirectional computational interface: forward application generates conditional expectations from candidate experience, while reverse computation identifies compatible conditions, missing observations, competing explanations, and evidence capable of rejecting a candidate. The two directions are coupled through evidence-local comparison, constraint checking, and residual discovery. Reverse inference is generally set-valued and must not be confused with logical inversion or causal identification. Qualification is relative to an observation, Perspective, goal, experience version, and intended use. We propose qualification states, a reference algorithm, a synthetic numerical example, SQL-facing contracts, and an incremental feedback mechanism. The architecture supports both guidance of the observing subject and revision of the historical experience structure. Its empirical effectiveness remains to be established.

**Keywords:** Two-Ways CCC; experience qualification; structural intelligence; inverse inference; counterevidence; partial observation; residual discovery; SI-SQL.

## 1. Motivation: similarity is not qualification

[RDI-004](RDI-004-Partial-Observations-and-Two-Phase-Localization.md) identifies candidate experience structures through coarse discovery and evidence-local refinement. [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md) expresses meaningful differences as typed residual objects. Neither a short distance nor a large residual establishes which experience should guide the subject.

Consider an engineer investigating overheating. Historical cases involving overload may resemble the current observation. Yet a different cooling configuration, sensor failure, or operating regime may invalidate the analogy. The system must distinguish resemblance from applicability, and applicability from authorization to act.

Three questions must remain separate:

- Which historical structures are relevant enough to investigate?
- Which expectations from those structures are supported in this context?
- Which uses of those expectations are justified by the available evidence?

Qualification is the bridge between these questions. It is not a permanent certificate attached to a CCC independently of its context.

## 2. The qualification object and its context

Let q denote the current observation, C a candidate CCC, P a versioned Perspective, g the investigation goal, and u the intended use. Let E denote the available evidence snapshot and K the applicable constraints.

```text
Qualify(q, C, P, g, u, E, K) -> Qualification Record
```

A CCC can represent common attributes, relations, conditional patterns, temporal structures, or other supported commonalities. Its representation determines which forward and reverse operations are meaningful. This paper does not redefine CCC as a statistical centroid or as a universally valid logical rule.

The same candidate may be suitable for proposing a low-cost observation but unsuitable for recommending an irreversible intervention. A qualification record therefore identifies the permitted scope of use rather than merely attaching a confidence number to the candidate.

Qualification of a specific expectation can also differ from qualification of its containing CCC. A useful partial match need not justify all expectations associated with a historical group.

## 3. Forward CCC computation

Forward computation applies a candidate experience structure to known contextual conditions and generates conditional expectations.

```text
ForwardCCC(C, known_context, P, g) -> Expectation Set
```

Each expectation should carry its applicability conditions, representation type, evidence references, uncertainty, and method version. Typical outputs include a numerical interval, a categorical possibility, a required relation, an expected sequence, or a candidate observation requirement.

For example, a historical engineering pattern may associate a given equipment configuration and operating load with a temperature interval. The interval is a descriptive expectation unless an independently justified constraint gives it stronger semantics. Exceeding it may motivate investigation, but does not by itself prove a fault.

The forward operation must distinguish:

| Expectation semantics | Appropriate interpretation |
|---|---|
| Hard constraint | Violation may reject a candidate within the declared scope |
| Empirical regularity | Deviation is counterevidence of calibrated strength |
| Conditional expectation | Applies only if its antecedent is established or explicitly assumed |
| Exploratory hypothesis | May guide information acquisition without supporting a factual conclusion |

A forward computation must not silently fill missing antecedents with typical historical values.

## 4. Reverse CCC computation

Reverse computation starts from observed consequences, partial structures, or residuals and asks which candidate conditions remain compatible with them.

```text
InverseCCC(C, observed_evidence, P, K) -> Compatible Alternatives
```

Its output can include feasible assignments, intervals, unresolved antecedents, alternative candidate CCC, or an explanation that the evidence is insufficient. It can also identify conditions whose verification would reject a candidate.

For a deterministic relation y = f(x), the inverse feasible set under observed y and tolerance epsilon is:

`X_feasible = {x in D : distance(f(x), y) <= epsilon and K(x) holds}`.

The set can be empty, contain one element, contain multiple elements, or be continuous. For uncertain empirical relations, the result instead depends on the declared uncertainty model and decision criterion. A likelihood is not a posterior probability unless a justified prior and normalization are supplied.

Reverse computation is not necessarily a numerical inverse. It may be constraint solving, relational matching, graph traversal, search, or an evidence-backed proposal of alternative conditions. An implementation must report unsupported inverse operations rather than fabricating them.

### 4.1 The counterevidence direction

An important reverse question is not simply “What could explain this observation?” but “What evidence would make this experience inapplicable?” This counterevidence-oriented use of Two-Ways CCC prevents a system from only accumulating confirming evidence.

A proposed disqualifying observation must identify the relevant condition and the strength of the inference. A failed empirical expectation is not equivalent to violation of a hard constraint. Conversely, failure to find a contradiction is not proof of correctness.

## 5. Coupling the two directions

Forward and reverse computation form an iterative evidence-constrained loop rather than independent predictions.

```text
Candidate CCC + known observation
    -> forward conditional expectations
    -> structural comparison and residuals
    -> reverse feasible conditions and counterevidence targets
    -> evidence acquisition or evidence-local query
    -> revised qualification
```

The loop can terminate with several surviving candidates, a scoped qualified candidate, rejection, or abstention. It need not force convergence to a single explanation.

Two-Ways CCC is compatible with multiple granularities. A global CCC can provide broadly applicable constraints, while a subtree CCC offers more specific conditional expectations. Reverse computation can reveal that the evidence supports the parent structure but not a particular child. The system should then retain the parent as a possible guidance source and avoid unwarranted specificity.

## 6. Observation states and evidence discipline

The initial reference design inherits the five observation states from RDI-002 and RDI-005: OBSERVED_PRESENT, OBSERVED_ABSENT, UNKNOWN, UNAVAILABLE, and NOT_APPLICABLE.

UNKNOWN and UNAVAILABLE must not be treated as contradictions. OBSERVED_ABSENT requires evidence establishing absence under a valid completeness contract. NOT_APPLICABLE is excluded only when its applicability decision is itself supported. Conflicting observations retain separate provenance and must not be resolved merely by averaging.

Qualification should track evidence reliability, temporal relevance, independence, measurement uncertainty, and whether evidence was used to discover the candidate. Reusing discovery evidence for qualification is permissible for exploration, but it must not be presented as independent validation.

An unresolved antecedent may support a conditional residual: “If this operating regime applies, the load measurement is relevant and has not been established.” This is more defensible than asserting that a specific missing condition exists.

## 7. Qualification states and use boundaries

The following is a proposed reference state model, to be refined in SPEC-007.

| State | Meaning | Permitted interpretation |
|---|---|---|
| CANDIDATE | Discovered but not yet assessed | Investigate only |
| CONDITIONAL | Potentially applicable; relevant conditions unresolved | Conditional expectations and observation proposals |
| QUALIFIED | Evidence meets declared criteria for a specific use | Use only within recorded scope |
| REJECTED | Applicable rejection criterion satisfied | Exclude for this context and use |
| ABSTAIN | Evidence, representation, or computation insufficient | Report limitation; avoid unsupported guidance |

These states are not a universal linear lifecycle. New evidence may move a qualified record back to conditional or rejected. Rejection in one context does not delete the historical CCC. Qualification is versioned and can expire when observations, constraints, or methods change.

A score may help rank candidates, but must not override hard constraints or hide missing evidence. Confidence scores must not be labeled probabilities unless calibrated as such.

## 8. Reference qualification algorithm

```text
QUALIFY_CANDIDATES(q, candidates, P, goal, use, budget):
    records = []
    for C in candidates:
        verify versions, scope, and supported operations
        if required semantics are unsupported:
            record ABSTAIN; continue
        check applicability and hard constraints
        if a verified rejection criterion holds:
            record REJECTED with evidence; continue
        F = ForwardCCC(C, known_context(q), P, goal)
        R = DiscoverResiduals(q, C, F, P, goal)
        I = InverseCCC(C, evidence(q), P, constraints)
        identify unresolved conditions and counterevidence targets
        compare competing explanations without forcing uniqueness
        evaluate declared use-specific qualification criteria
        record state, scope, F, R, I, evidence, and limitations
    return records, unresolved discriminating observations
```

A bounded search may stop before all candidates are assessed. The result must distinguish an exhausted candidate set from a truncated search. No candidate found within a budget is not evidence that no relevant experience exists.

## 9. Synthetic worked example: competing thermal experience

Consider a deliberately simplified equipment model. Let L denote normalized load, T temperature in degrees Celsius, and V a cooling configuration. Two historical candidate CCC contain the following deterministic reference relations with a tolerance of 2 degrees. These are invented for illustration, not engineering operating limits.

| Candidate | Applicability condition | Forward relation | Load domain |
|---|---|---|---|
| A | V = normal | T = 40 + 40L | 0 <= L <= 1 |
| B | V = restricted | T = 60 + 40L | 0 <= L <= 1 |

The current observation is T = 76, with L and V unknown. Forward computation cannot predict a unique temperature without load. Reverse computation yields:

- A: 74 <= 40 + 40L <= 78, hence L in [0.85, 0.95].
- B: 74 <= 60 + 40L <= 78, hence L in [0.35, 0.45].

Both candidates are feasible. Neither cooling configuration is established. The appropriate initial state is CONDITIONAL for both, not QUALIFIED for an intervention.

Suppose a reliable load observation establishes L = 0.40. Candidate A predicts 56 degrees and differs from the observed temperature by 20 degrees. Candidate B predicts 76 degrees and matches exactly. Under the stipulated deterministic tolerance, A is rejected for this observation. B remains conditional until its configuration condition is verified. In a real empirical model, the deviation would instead be assessed against the model's calibrated uncertainty.

If a subsequent observation establishes V = normal, B also fails its applicability condition. The system must not select B merely because its numerical fit is better. It should abstain from the two candidate explanations and consider sensor reliability, omitted variables, or a limitation of the historical experience model.

This example demonstrates the distinction between numerical fit, applicability, qualification, and novelty. It also shows why an unresolved residual can guide a discriminating observation without establishing a diagnosis.

## 10. Boolean combinations and structural alternatives

A reverse operation need not be restricted to a single CCC. A candidate explanation may require several commonality structures jointly, or admit alternatives.

```text
(C1 AND C2) OR (C3 AND NOT C4)
```

Such expressions are meaningful only when the predicates, scopes, and negation semantics are defined. NOT C4 cannot be inferred merely because C4 was not retrieved. With incomplete evidence, an unknown predicate must remain unknown under the declared logic.

For MVP purposes, a small explicitly enumerated set of conjunctions and alternatives is sufficient. General Boolean search, dependency-aware evidence aggregation, and constraint propagation are future extensions. Combinatorial expansion must be bounded and recorded.

## 11. From qualification to residual and direction

Qualification and residual discovery are mutually informative. Residuals can reveal applicability problems; qualification determines which residuals deserve attention. An iterative implementation should retain the provenance of each revision rather than overwrite earlier interpretations.

A qualified expectation can support a Missing residual when a relevant observation is unresolved. A conditional expectation produces a conditional residual. A rejected candidate should not supply ordinary guidance, although its rejection evidence can remain valuable for comparison or learning.

RDI-007 transforms these outputs into Direction Objects. Candidate directions include additional observation, re-localization, solution action, and experience evolution. A direction must carry the qualification scope and unresolved assumptions inherited from its supporting residuals. Qualification does not itself authorize execution.

## 12. SI-SQL interfaces and in-situ execution

The proposed SQL-facing interfaces separate forward computation, inverse computation, and qualification. The following is illustrative pseudocode, not executable SQL for an existing database product.

```sql
SELECT * FROM SI_FORWARD_CCC(:observation_id, :ccc_id, :perspective_version);
SELECT * FROM SI_INVERSE_CCC(:observation_id, :ccc_id, :constraint_version);
SELECT * FROM SI_QUALIFY(:observation_id, :ccc_id, :goal_id, :use_scope);
```

The interface should return typed rows rather than only narrative conclusions. A qualification record should include observation and CCC identifiers and versions, Perspective, goal, intended use, state, supporting and opposing evidence references, unresolved conditions, method version, and execution status.

Where practical, evidence joins, constraint checks, and candidate filtering should execute near the historical data. Complex inverse search may be delegated to a specialized SI engine through the same interface. SQL exposure alone does not guarantee data locality or scalability.

Read-only qualification should be separated from structure updates and action execution. Permissions, snapshot consistency, resource limits, and parameterized queries belong to the execution contract. The LLM may propose a calling path and explain the returned evidence, but should not silently promote a conditional record to qualified.

## 13. Bidirectional attribution and growing experience

An unresolved mismatch may originate in the current observation, the historical CCC, the Perspective, the metric, or the comparison method. Two-Ways CCC helps localize these possibilities, but cannot generally identify a unique cause from a single residual.

Repeated independently supported mismatches may justify proposing a new subtree, refining an applicability condition, or revising a method. Such proposals are Evolution Deltas, distinct from Observation Residuals and Organizational Deltas.

A CDE-style update should preserve the prior structure, evaluate the proposed change on relevant positive and negative cases, and permit rollback. A new branch must not be promoted solely because it fits the example that motivated it. DGML-IFL and GRMI provide research directions for counterexample-driven method and rule evolution; IBMT provides a route for transferring qualification methods across domains.

## 14. Cross-domain interpretation

| Domain | Forward expectation | Reverse investigation | Qualification boundary |
|---|---|---|---|
| Mineral exploration | Conditional geological indicators | Compatible deposit models and discriminating assays | Does not establish a deposit or economic viability |
| Legal evidence | Applicable elements and evidence relations | Missing evidence and alternative interpretations | Historical resemblance is not legal authority |
| Engineering | Operating constraints and reference patterns | Feasible operating conditions and failure hypotheses | Safety-critical actions require independent authorization |
| SQL analytics | Expected relations or subgroup behavior | Missing joins, filters, or alternative aggregations | Query results depend on data completeness and semantics |

The reusable mechanism is the qualification interface, not a universal domain rule. Domain adapters must supply valid metrics, applicability semantics, and evidence requirements.

## 15. Failure modes and computational boundaries

Important failure modes include selection bias in historical cases, stale experience, correlated evidence counted repeatedly, overconfident inverse inference, leakage from outcomes, invalid negation, premature pruning, and circular qualification. A candidate CCC derived from a narrow population may be internally consistent yet unsuitable for a new population.

Forward evaluation can be inexpensive for fixed numerical or relational predicates. Reverse computation may require combinatorial search or optimization, and its cost depends on representation and constraints. No universal complexity or distributed mergeability claim is made. The MVP should use bounded candidate sets and explicit time and resource limits.

## 16. MVP validation and research hypotheses

The initial implementation should support fixed Perspectives, numerical interval or simple relational CCC, explicit applicability predicates, bounded reverse feasible sets, and evidence-bearing qualification records. It should reproduce the synthetic example, distinguish unknown from observed absence, reject a verified incompatible candidate, and abstain when all candidates fail.

Evaluation should compare distance-only retrieval, forward-only assessment, and Two-Ways CCC under identical data, candidate budgets, and evidence availability. Where appropriate, compare constraint-based reasoning and case-based reasoning baselines. Use held-out cases or controlled synthetic ground truth; prevent outcome leakage and report uncertainty across runs.

| Hypothesis | Evaluation measure |
|---|---|
| Bidirectional qualification reduces false candidate acceptance | False acceptance rate at matched coverage |
| Reverse alternatives improve active observation | Candidate elimination or uncertainty reduction per acquisition cost |
| Scoped qualification reduces unsupported guidance | Unsupported recommendation rate and abstention coverage |
| Evidence-local execution reduces unnecessary transfer | Bytes transferred, latency, and computation cost at equivalent output quality |

These are testable hypotheses, not demonstrated advantages. A method that rejects everything may have low false acceptance but no utility; coverage, false rejection, and acquisition costs must also be reported.

## 17. Conclusion

Two-Ways CCC provides a proposed computational bridge from historical similarity to evidence-constrained experience qualification. Forward computation identifies conditional expectations; reverse computation preserves compatible alternatives, unresolved conditions, and opportunities for counterevidence. Their coupling supports residual discovery, active observation, and revision of historical experience.

**Localize by similarity, qualify by evidence, and guide only within the qualified scope.**

The objective is not to force every observation into existing experience, but to discover when experience is useful, when it is insufficient, and when it should itself learn.

## Related repository documents

- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [RDI-007 — From Residual to Directional Intelligence](RDI-007-From-Residual-to-Directional-Intelligence.md)
- [SPEC-007 — Two-Ways CCC and Qualification Interfaces](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md)
- [SPEC-008 — SI-SQL API Core Specification](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [EX-008 — Multi-Perspective Active Observation Lab](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md)

*Forward references identify planned repository assets and do not imply implementation or empirical validation.*
