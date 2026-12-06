# RDI-008 — Active Observation and Interactive Guidance

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; empirical validation pending

![Active observation and guidance loop](../figures/Fig-008-Active-Observation-and-Guidance-Loop.png)

## Abstract

Residual and Directional Intelligence (RDI) transforms historical experience into structured residual discovery and directional guidance. This paper extends that architecture from passive analysis to active observation: the system identifies unresolved distinctions, proposes observations that could resolve them, interacts with an authorized observer or instrument, and revises its guidance in response to evidence. Differential trees, multi-granularity CCC, two-phase localization, and Two-Ways CCC jointly provide the structural basis for this process. Active observation is distinguished from solution action, and observation selection is distinguished from observation execution. A minimal implementation uses fixed perspectives, explicit candidate experience structures, auditable observation requests, and deterministic stopping rules. Longer-term research concerns the learning of observation methods, cross-perspective coordination, and the evolution of experience structures. The central hypothesis is that structural residuals can organize a reusable, evidence-directed observation process rather than merely describe discrepancies after observation has occurred.

**Keywords:** active observation, structural residual, directional intelligence, CCC, differential tree, interactive guidance, SI-SQL, method learning

## 1. From passive analysis to active intelligence

A conventional analytical workflow receives a dataset, performs a computation, and returns a result. Its input boundary is usually determined before computation begins. Yet many practical tasks are characterized by incomplete evidence: a geologist has not sampled a particular formation, an engineer has not tested a failure mechanism, or an analyst has not queried a relevant relation.

RDI treats the input boundary itself as an object of intelligence. Its three guiding questions are:

1. What have I missed?
2. What should I do next?
3. What should the intelligence system itself learn?

The first question discovers residuals. The second converts residuals into qualified directions. The third turns the outcomes of observation and action into evidence for structural and methodological evolution.

Active observation connects all three. It does not require an autonomous agent: a human can perform every measurement while the system selects and explains candidate observation directions.

## 2. Observation actions and solution actions

An observation action primarily changes the available evidence. A solution action primarily changes the target state in pursuit of a task objective. Reading a sensor, requesting a document, running a read-only SQL query, and measuring a mineral sample are observation actions. Replacing a component or changing a production process is ordinarily a solution action.

The distinction is functional, not physical. Drilling a borehole produces evidence but also changes the environment and incurs substantial cost. A diagnostic intervention can both reveal a mechanism and alter it. Such mixed actions require both observation and intervention contracts.

The four directional families established in [RDI-007](RDI-007-From-Residual-to-Directional-Intelligence.md) remain applicable: Observe, Act, Re-localize, and Evolve. An active observation loop can propose all four, but it must not silently convert an observation recommendation into permission to intervene.

## 3. Structural state of an observation loop

At iteration t, define the state

$$S_t=(O_t,P_t,C_t,R_t,Q_t,B_t,H_t).$$

Here O is the current observation and its evidence mask; P is the active perspective and metric version; C is the retained candidate CCC set; R is the residual set; Q is the qualification record; B is the remaining resource and authorization budget; and H is the interaction history.

The observation mask distinguishes measured values, explicit absence, missing information, and other unresolved observation states defined by the observation schema. Unknown values are not imputed as zero. Historical expectations are not recorded as current measurements.

Every state transition references immutable evidence identifiers and versioned structural assets. The system must be able to reconstruct why an observation was proposed under the knowledge available at that time, even after the experience structure changes.

## 4. Sources of active observation directions

The residual taxonomy in [RDI-005](RDI-005-Structural-Residual-Discovery-and-Classification.md) provides a first set of observation triggers.

| Residual family | Example observation direction |
|---|---|
| Missing | Acquire a relevant unobserved attribute |
| Deviation | Repeat a measurement or inspect a local exception |
| Contradiction | Retrieve independent evidence or verify provenance |
| Sequence | Recover a missing event or establish temporal order |
| Coverage | Sample an underrepresented region or condition |
| Novelty | Collect evidence that distinguishes a new pattern from noise |

These are candidate transformations, not unconditional rules. A missing attribute may be irrelevant, inaccessible, or too expensive. A deviation may be a valid exception. A contradiction may arise from incompatible definitions rather than inconsistent reality.

Candidate CCC disagreement is another source. Two plausible experience structures may imply different expectations for an unobserved attribute. Measuring that attribute can refine localization even when neither candidate is currently contradicted.

Task requirements also generate observation directions. A safety constraint or required legal evidentiary condition can demand verification even when historical patterns agree.

## 5. Two-phase localization and active refinement

Phase I of localization retrieves plausible experience structures using inexpensive, available evidence. Phase II performs more detailed, evidence-local comparison and qualification. Active observation is a continuation of this process rather than a separate prediction pipeline.

A differential tree can identify the first unresolved structural distinction between retained branches. A coarse CCC can reveal a broad missing dimension, while a subtree CCC can identify a more specific measurement or query. Candidate retention matters: prematurely discarding a plausible branch may eliminate the very observation that would distinguish it from the preferred branch.

An observation request should therefore identify the structural scope at which it is expected to contribute. After a response, the system may update a local comparison, revisit an ancestor node, or reopen previously deferred branches. Global reconstruction is not required for every new observation, although local update correctness must be established for each implementation.

## 6. Two-Ways CCC as an observation generator

Forward CCC computes conditional expectations under a candidate experience structure and its applicability constraints. Inverse CCC searches for conditions, observations, or alternative structures consistent with the current evidence and the desired distinction.

For active observation, the inverse question can be formulated as: which feasible observation would help determine whether a candidate expectation applies? This is not necessarily a mathematical inverse function. The result may be a set of feasible tests, a constraint expression, or an unresolved search problem.

The forward operation can then evaluate hypothetical responses to those tests. For example, it can identify which candidate structures would remain compatible with each response category. Neither operation establishes causation merely from historical co-occurrence.

Multiple CCCs may be combined through explicit logical constraints when the representation supports such composition. The MVP need not implement arbitrary Boolean inverse reasoning; it should preserve the interface for later extension.

## 7. Observation Request Object

The observation request is an independent, versioned object rather than a natural-language suggestion alone. A candidate representation is:

```json
{
  "request_id": "obs-017",
  "state_id": "state-004",
  "direction_family": "Observe",
  "target": {"attribute": "C", "unit": "synthetic-unit"},
  "purpose": "Distinguish retained experience candidates",
  "residual_refs": ["res-009"],
  "candidate_refs": ["ccc-A-v1", "ccc-B-v1"],
  "perspective_ref": "p1-v1",
  "method_ref": "measure-C-v1",
  "expected_response_type": "numeric-or-unavailable",
  "constraints": {"max_cost_units": 2, "read_only": true},
  "authorization": "pending",
  "status": "proposed"
}
```

The read-only flag in this synthetic example applies to the target system; it does not imply that all physical measurements are harmless. Real observation methods must declare their side effects, access requirements, and applicable safety constraints.

A response object records the request identifier, actual observation state, value and unit if available, provenance, timestamp, method version, quality flags, and realized resource cost. It may report refusal, inability, or ambiguity instead of a value. The system must preserve these outcomes without treating them as negative evidence about the target.

The lifecycle is proposed, qualified, authorized, dispatched, responded, and evaluated, with explicit deferred, rejected, expired, and failed alternatives. Authorization and qualification are separate decisions.

## 8. Observation selection and resource allocation

The most uncertain attribute is not necessarily the most useful attribute to observe. A useful request should resolve a consequential residual, distinguish relevant candidates, verify a required constraint, or improve the quality of the next decision.

For a feasible observation a, an illustrative utility is

$$U(a)=w_dD(a)+w_rR(a)+w_gG(a)-w_cC(a)-w_lL(a).$$

D denotes candidate discrimination, R residual relevance, G task relevance, C resource cost, and L latency. All quantities require documented scales; weights are task policy, not universal constants. Hard safety, access, and authorization constraints are applied before ranking. A high score cannot override a prohibited action.

If calibrated outcome probabilities exist, expected information gain or expected decision improvement may be used. Without such probabilities, the system can use deterministic separation of candidate response sets, interval overlap, worst-case discrimination, or an explicit partial order. A heuristic score must not be described as a calibrated probability.

Requests can also be selected in batches. Parallel requests may reduce latency but waste resources when the first response would make later requests unnecessary. Sequential requests may save resources but increase interaction time. This is a method-selection problem that can itself be learned.

## 9. Minimal numerical example

Consider the historical observations used in the RDI overview:

| Record | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

The differential tree separates two branches at A = 5. Their illustrative CCCs contain the observed coordinate ranges:

- Branch A: A in [2,3], B in [3,4], C in [8,9].
- Branch B: A in [8,9], B in [7,8], C in [2,3].

Suppose the current observation is entirely incomplete except for an independently known task constraint that makes both branches relevant. Three feasible measurements have synthetic costs: A costs 4 units, B costs 3 units, and C costs 2 units. Each coordinate has disjoint historical ranges between branches. Under the simple policy of maximizing binary range separation per unit cost, their scores are 1/4, 1/3, and 1/2 respectively. The system proposes C.

If C = 8, Branch A is supported under the illustrative range model. If C = 2, Branch B is supported. If C = 5, neither historical range contains the result; the system should preserve the deviation, examine measurement quality, and consider re-localization rather than force a branch assignment. If C is unavailable, no value is fabricated; the system can propose B if the remaining budget permits.

For the overview's partial observation (2,3,unknown), Branch A is already strongly supported by A and B. Measuring C now serves primarily to test the local CCC expectation rather than distinguish equally plausible branches. C = 1 would create a substantial deviation, but would not by itself establish a new branch.

This example is deliberately synthetic. Observed ranges are not confidence intervals, and the binary discrimination score assumes reliable measurement and uses only the historical support represented by the toy CCCs. The example demonstrates a transparent selection policy, not a validated optimal policy.

## 10. Interactive guidance protocol

The interaction should expose the reason for a request, the expected contribution, the alternatives, and the cost or uncertainty when known. A human observer should be able to answer with a value, attach evidence, decline, correct the premise, or request another direction.

A useful interaction might be:

> The current evidence is consistent with two historical structures. Measuring C would distinguish their observed ranges at lower estimated cost than measuring A or B. Can C be measured under the current constraints?

A response of “C cannot be measured” is a feasibility update, not an observation of C. A response of “the historical C values use a different unit” is a perspective or mapping residual. A response of “C = 8” must still be linked to a measurement method and evidence source before it can support qualification.

The interaction protocol should support interruption and resumption. The user can change the objective or budget, and the system must re-evaluate affected directions rather than continue executing an obsolete plan. Guidance should distinguish evidence, conditional expectation, hypothesis, and recommended action.

## 11. Closed-loop reference algorithm

```text
ACTIVE_OBSERVE(state, policy):
    while within_budget(state) and within_iteration_limit(state):
        candidates = LOCALIZE(state.observation, state.perspective)
        qualification = QUALIFY(candidates, state.observation)
        residuals = DISCOVER_RESIDUALS(state.observation, candidates,
                                       qualification)
        if task_stop_condition(state, qualification, residuals):
            return guidance_with_unresolved_residuals(state)
        requests = PROPOSE_OBSERVATIONS(residuals, candidates, policy)
        feasible = CHECK_CONSTRAINTS(requests, state.budget, policy)
        if feasible is empty:
            return blocked_guidance(state, residuals)
        request = SELECT(feasible, policy)
        if not AUTHORIZE(request):
            record_decline_and_revise_feasibility(state, request)
            continue
        response = ACQUIRE_OR_REQUEST(request)
        state = APPEND_EVIDENCE_AND_UPDATE(state, request, response)
        RECORD_METHOD_OUTCOME(state, request, response)
    return bounded_guidance_with_open_residuals(state)
```

The algorithm is conceptual and does not assume that acquisition is synchronous. An implementation can persist the state and resume after an external response. Declined or failed requests consume an iteration and are tracked to avoid repeatedly requesting an unavailable observation. Budgets should include attempted requests where relevant.

Method outcomes are recorded for later qualification; the algorithm does not automatically promote a successful request into a universally valid method.

## 12. SI-SQL and evidence-local execution

A database-backed implementation can maintain observation requests, evidence responses, candidate CCC references, and execution records near historical data. SQL views can express fixed MVP perspectives. The SI execution engine supplies structural operations not naturally expressed by ordinary relational operators.

Illustrative logical relations include `observation_request`, `observation_response`, `candidate_ccc`, `residual`, and `calling_execution`. A candidate SI-SQL interface might be invoked as follows:

```sql
-- Illustrative API, not portable executable SQL.
SELECT * FROM SI_NEXT_OBSERVATION(:state_id, :policy_id);
SELECT * FROM SI_EXPLAIN(:request_id);
```

A request for missing relational evidence may generate a read-only SQL query as its proposed observation method. Query validation, parameter binding, access controls, and resource limits remain necessary. SQL text generated by an LLM is a candidate method, not an authorization token.

The engine can update candidate qualification after new evidence arrives. Transactional consistency and version pinning prevent comparisons from mixing incompatible CCC or perspective versions. Data-local execution is an engineering objective, not a guaranteed consequence of exposing a SQL API. Distributed execution and incremental update equivalence require separate experiments.

## 13. LLM and SI hybrid calling intelligence

The LLM can interpret an observer's description, propose a measurement or query, explain residuals, and generate alternative calling paths. SI structures supply explicit candidate references, metric comparisons, residual objects, qualification states, and execution constraints.

A hybrid calling path may proceed from natural-language task interpretation to perspective selection, localization, residual discovery, request proposal, qualification, authorization, response ingestion, and re-localization. Each step has an explicit input and output contract.

The LLM should not invent evidence, silently change units, or claim that an observation was executed. A structured response parser should retain the original response and flag ambiguous interpretations. The user can correct a proposed mapping before it becomes part of the observation state.

Language Scaling is a research opportunity here: a richer executable vocabulary of observation and structural methods may expand the range of tasks that a language-mediated caller can organize. This is distinct from a claim that increasing model size alone guarantees better observation policies.

## 14. Cross-domain guidance patterns

| Domain | Candidate residual | Observation request | Qualification boundary |
|---|---|---|---|
| AI Geometrics | Unresolved geological distinction | Retrieve a survey or propose a sample location | Access, geological context, sampling uncertainty, permits |
| Legal analysis | Missing or conflicting evidence | Retrieve a dated record or verify provenance | Jurisdiction, admissibility, confidentiality, professional review |
| Engineering | Competing failure hypotheses | Inspect a component or request a diagnostic test | Safety envelope, instrument quality, intervention effects |
| SQL discovery | Unresolved relationship or coverage gap | Propose a bounded read-only query | Schema semantics, permissions, query cost |

The common structure is residual to request to response to requalification. Domain-specific observation methods, risks, and evidence standards must not be erased by the shared API. Mineral exploration is a useful application, not the definition of RDI. These are design scenarios, not reported field results.

## 15. Learning observation methods and growing experience

The observation process creates a new class of historical experience: not only records of target states, but records of how uncertainty was resolved. A method experience can contain the initial state, candidate structures, residual, proposed observation, selection policy, actual response, resource expenditure, qualification change, and downstream outcome.

Such experiences can be organized by differential trees and CCCs at multiple granularities. A successful observation method in one domain may suggest a transferable structural method in another, such as measuring the least expensive discriminating attribute. Transfer requires qualification against the target domain rather than copying a domain-specific procedure.

Repeated failed requests may reveal a feasibility-model residual. Repeated unexpected responses may reveal a CCC or perspective residual. Counterexamples can motivate local method branching under constrained, reversible evolution. The distinction between an observation that failed to execute and an executed observation that failed to discriminate is essential for method learning.

A candidate method update should be evaluated on held-out or subsequent cases, with resource costs and failure cases retained. A single favorable outcome is insufficient for promotion. This connects RDI to dynamic growing method learning and iterative localization without assuming that the learning mechanism has already been implemented.

## 16. Stopping, failure modes, and safeguards

Stopping can occur when the task-specific evidence threshold is satisfied, the relevant residual is resolved, no feasible request remains, the resource budget is exhausted, the user declines further observation, or the expected benefit is below a declared threshold. An unresolved state is a legitimate output.

Key failure modes include confirmation-biased observation selection, repeated low-value queries, premature candidate pruning, hidden measurement costs, treating missing responses as negative evidence, stale structural versions, and confusing prediction with observation. A further risk is feedback contamination: if the system influences which observations are collected, its resulting dataset may no longer represent the original population.

The system should log its selection policy and sampling decisions, preserve contradictory evidence, and allow independent review. High-impact physical, legal, or engineering actions require appropriate domain authorization and professional judgment. Active observation does not confer autonomous permission to access data or operate instruments.

## 17. MVP validation and testable hypotheses

The first lab should implement a small fixed-perspective dataset, explicit missingness, at least two candidate CCCs, a deterministic observation ranking policy, a simulated or human response interface, and an auditable state update. A second lab should reuse the same request and response contract in a different domain, such as SQL discovery.

Compare against full observation, random feasible observation, fixed attribute ordering, and a passive localization baseline. Where appropriate, compare against uncertainty sampling or expected information gain with equivalent access and cost budgets. Use held-out complete records to simulate hidden attributes, avoiding leakage from test values into the historical CCCs.

Measure candidate recall, correct qualification under declared ground truth, unresolved residual count, observation cost, number of requests, time to decision, false exclusion rate, and trace completeness. Report abstention and failure rates alongside successful outcomes.

The following hypotheses are open:

- H1: Structural discrimination-based observation reduces acquisition cost relative to fixed ordering at matched qualification quality.
- H2: Retaining multiple candidates improves recovery from ambiguous partial observations relative to premature single-candidate selection.
- H3: Residual-aware selection resolves task-relevant discrepancies more efficiently than uncertainty-only selection under matched budgets.
- H4: A shared request-response contract supports at least two domains without embedding domain-specific logic in the core state machine.
- H5: Qualified observation-method reuse improves subsequent performance on held-out tasks without increasing unacceptable false exclusions.

These hypotheses may fail. The benchmark should report conditions under which simpler baselines perform as well as or better than the proposed architecture.

## 18. Research boundaries and conclusion

Active observation has established relatives in active learning, sequential experimental design, Bayesian decision theory, diagnostic reasoning, and active sensing. RDI does not claim to originate those ideas. Its proposed contribution is their integration with explicit structural residual objects, differential organization, multi-granularity CCC, Two-Ways CCC qualification, and growing method intelligence in a reusable data-computing architecture.

Open questions include cross-perspective request coordination, non-probabilistic observation utility, distributed execution, causal intervention qualification, and learning under policy-dependent sampling. The present paper intentionally leaves these as research openings rather than requirements for the first implementation.

**Observe what matters, preserve what remains unknown, and learn how to observe better.**

The active observation loop turns historical experience from a passive reference into a conditional source of questions, tests, and guidance. Its value must ultimately be demonstrated by better evidence acquisition and qualified decisions under real resource constraints.

## Related repository documents

- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [RDI-006 — Two-Ways CCC and Experience Qualification](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [RDI-007 — From Residual to Directional Intelligence](RDI-007-From-Residual-to-Directional-Intelligence.md)
- [RDI-009 — Multi-Perspective and Cross-Plane Intelligence](RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md)
- [SPEC-006 — Directional Guidance and Action Interfaces](../specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md)
- [EX-008 — Multi-Perspective Active Observation Lab](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## Background reading

- Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648.
- Lindley, D. V. (1956). On a measure of the information provided by an experiment. *Annals of Mathematical Statistics*, 27(4), 986–1005.
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).
- [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer).

*Repository links refer to the planned v0.1.0 structure. API signatures, numerical examples, and state transitions are illustrative proposals pending specification alignment and implementation validation.*
