# RDI-005 — Structural Residual Discovery and Classification

**From Qualified Historical Experience to Explicit, Evidence-Bearing Intelligence Residuals**

| Document metadata | Value |
|---|---|
| Project | Residual and Directional Intelligence (RDI) |
| Document | RDI-005 |
| Version | v0.1.0 |
| Status | Specification-first research proposal |
| Evidence status | Proposed mechanisms and synthetic examples; empirical validation pending |

![Structural residual taxonomy](../figures/Fig-005-Structural-Residual-Taxonomy.png)

*Figure 5. Proposed residual families, evidence qualification, and bidirectional attribution. The taxonomy is provisional and non-exclusive.*

## Abstract

Residual and Directional Intelligence (RDI) seeks to transform historical experience into guidance for a new or ongoing observation. Its first question, “What have I missed?”, cannot generally be answered by a scalar distance or a list of null values. A useful residual must identify the relevant expectation, the observed or unresolved difference, its evidence, its applicability, and the uncertainty of its interpretation. This paper proposes a typed Structural Residual Object and six initial residual families: Missing, Deviation, Contradiction, Sequence, Coverage, and Novelty. Residual discovery operates over candidate CCC at multiple granularities and under versioned Perspectives. It preserves alternative explanations and distinguishes shortcomings of the current observation from limitations of historical experience, representation, or comparison methods. Forward and inverse CCC operations support qualification without treating historical regularity as logical necessity. We present a reference algorithm, synthetic worked examples, SQL-facing contracts, evaluation criteria, and a path toward residual-driven experience and method evolution. The proposed architecture is not a report of validated performance.

**Keywords:** structural residual; CCC; differential tree; partial observation; Two-Ways CCC; residual attribution; SI-SQL; directional intelligence; growing intelligence.

## 1. Research motivation and boundary

[RDI-001](RDI-001-Residual-and-Directional-Intelligence-Overview.md) defines the two central questions of RDI. [RDI-002](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md) defines the observation substrate; [RDI-003](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md) organizes experience; [RDI-004](RDI-004-Partial-Observations-and-Two-Phase-Localization.md) discovers candidate experience under partial knowledge. This paper specifies the next logical operation: discovering meaningful differences relative to that experience.

A geologist may have measured surface properties but overlooked a diagnostic assay. A legal analyst may have collected documents without establishing a relevant temporal relation. An engineer may have recorded temperatures but omitted the operating load. A SQL analyst may have aggregated sales without examining a subgroup that could reverse the aggregate conclusion. The common problem is not merely missing data: it is discovering which missing or conflicting information matters in a particular context.

Residual discovery is distinct from direction selection. This paper produces qualified findings and unresolved questions. RDI-006 develops Two-Ways CCC qualification in greater detail; RDI-007 develops the transformation of residuals into candidate directions. Neither an identified residual nor a high ranking constitutes permission to execute an action.

## 2. Residual as a relational intelligence object

Let q denote a versioned observation, P a Perspective, C a candidate CCC, and g the declared investigation goal. Define the proposed interface:

```text
R(q, C | P, g, m) -> {Residual Object}
```

Here m identifies the comparison and residual extraction method, including its configuration. The output is a collection, potentially empty, rather than a single scalar. The same observation can yield different residuals under different qualified CCC, goals, or Perspectives.

For a numerical coordinate with an applicable expectation interval [l, u], a simple signed deviation can be defined as x − clamp(x, l, u). This operation is defined only for a comparable observed value x. It returns zero inside the interval, a negative value below it, and a positive value above it. A categorical mismatch, missing relation, unresolved temporal order, or unsupported assumption requires a different operator. Unknown values must not be assigned a numerical residual of zero.

The CCC abstraction is not reduced here to a mean or interval. A CCC may represent recurring attributes, relational patterns, conditional constraints, sequences, or other supported commonality structures. Each representation must declare which comparison and inverse operations are valid.

### 2.1 Three distinct deltas

| Delta | Compared objects | Purpose |
|---|---|---|
| Organizational Delta | Child and parent experience structures | Explain differentiation within the tree |
| Observation Residual | Current observation and candidate CCC | Discover relevant differences and information gaps |
| Evolution Delta | Previous and proposed experience versions | Record and validate structural change |

Organizational deltas can suggest what to examine, but they are not automatically observation residuals. An observation residual can motivate an evolution delta, but cannot authorize it by itself.

## 3. Observation states and omission semantics

The five states inherited from RDI-002 and RDI-004 remain authoritative for the initial reference design.

| State | Residual interpretation |
|---|---|
| OBSERVED_PRESENT | Compare the supported value or assertion |
| OBSERVED_ABSENT | Compare supported absence using domain semantics |
| UNKNOWN | Potential information gap; omission requires relevant expectation |
| UNAVAILABLE | Potential gap with acquisition restrictions |
| NOT_APPLICABLE | Exclude under the declared applicability contract |

A database NULL, missing row, unperformed test, negative test, and irrelevant test are not interchangeable. An absent row establishes absence only when a valid completeness contract supports that inference. Reliability, conflict, and uncertainty are separate attributes rather than additional observation states.

A Missing residual requires an applicable expectation and an unresolved observation. It says that information has not been established, not that the expected real-world feature exists. When applicability is unresolved, the finding must remain conditional. When evidence establishes absence, a contradiction or deviation may instead be appropriate, depending on the expectation's semantics.

## 4. Six initial residual families

| Family | Trigger | Example | Interpretation boundary |
|---|---|---|---|
| Missing | Relevant component or observation unresolved | No assay result | Does not establish mineral presence |
| Deviation | Comparable value outside a declared expectation | Temperature above reference interval | Not necessarily a fault |
| Contradiction | Evidence conflicts with an applicable claim or constraint | Mutually exclusive verified assertions | Requires explicit constraint semantics |
| Sequence | Expected order, transition, or temporal relation unresolved or inconsistent | Missing inspection before acceptance | Distinguish unknown order from violated order |
| Coverage | Insufficient coverage of a relevant structure or Perspective | Only aggregate sales examined | Does not prove any particular omitted pattern |
| Novelty | Evidence suggests a pattern inadequately represented by existing experience | Repeated coherent observations outside known groups | Candidate novelty, not a validated new class |

These families are non-exclusive. A missing timestamp may produce both a Missing and a Sequence finding. The implementation should preserve their relationship rather than count them as independent evidence. Coverage describes a broader limitation of the comparison; it can summarize several gaps without duplicating their contributions to a score.

### 4.1 Expectation modality

A residual must identify whether the expectation is a descriptive regularity, a conditional rule, a hard constraint, a normative requirement, or an explicitly stated investigation objective. These modalities are not interchangeable. A rare historical outcome may be perfectly valid; a hard engineering constraint may be violated even if similar violations were frequent historically. A legal requirement must be grounded in applicable authority, not inferred solely from case frequency.

### 4.2 Novelty and error

Novelty should initially be treated as a hypothesis. Measurement error, changed context, inappropriate normalization, poor candidate recall, insufficient experience coverage, and genuine new structure may produce similar residual signatures. Independent evidence and alternative Perspective checks are needed before structural promotion.

## 5. Structural Residual Object

The following conceptual record is a proposed interface, to be refined in SPEC-005. Identifiers and version references should follow the project's applicable UTN conventions rather than inventing incompatible naming systems.

```yaml
residual_id: r-001
family: Missing
subtype: unmeasured_diagnostic_attribute
observation_ref: q-017@1
candidate_ccc_ref: c-042@3
perspective_ref: p-geo@1
method_ref: residual-extractor@1
expectation:
  modality: descriptive_regularity
  target: assay_index
  applicability: conditional
observed_state: UNKNOWN
structural_difference:
  operator: unresolved_expected_attribute
  target: assay_index
  numeric_delta: null
evidence_refs: [e-101, e-102]
qualification_status: conditional
attribution_hypotheses: [observation_gap, candidate_mismatch]
uncertainty: uncalibrated
significance_components:
  goal_relevance: high
  evidence_support: moderate
  discriminating_potential: high
related_residual_refs: []
```

The record must preserve source and target roles, evidence provenance, comparison semantics, and version identity. A null numerical delta is intentional when arithmetic is not meaningful. Significance components are illustrative ordinal labels, not calibrated probabilities. A residual may carry a reference to a structured expression, subgraph, event relation, or evidence query instead of embedding large source data.

Lifecycle states may include proposed, conditional, supported, refuted, superseded, and unresolved. These are proposed residual states, not a replacement for observation states or the CCC qualification contract. A supported finding can still have uncertain attribution. A refuted finding should remain traceable to its original evidence and method version.

## 6. Multi-granularity residual discovery

Global CCC and subtree CCC provide different levels of expectation. A global CCC can reveal broad commonality, while a subtree CCC may expose a diagnostic attribute relevant only to a narrower population. Comparing only against a global summary can hide local structure; comparing only against the nearest leaf can overfit sparse experience.

For each retained candidate, evaluate applicable expectations at its own granularity. Preserve parent-child relationships and evidence overlap. A child-specific finding must not be promoted to a universal requirement. A parent expectation can remain useful even when the child assignment is uncertain.

When multiple candidates predict incompatible outcomes, return candidate-conditioned residuals rather than averaging incompatible expectations. The difference between candidate expectations can itself identify a discriminating observation. A candidate with weak support or low comparison coverage should not silently dominate a better-supported alternative.

## 7. Forward and inverse CCC operations

Forward CCC use exposes expectations, conditions, and constraints associated with a candidate experience structure. Inverse use investigates candidate missing components or conditions that could explain available evidence. Neither operation is assumed universally available: the CCC method must declare its supported semantics.

For a conditional relation A AND B implies C, observing C does not establish A or B. If A is established and B is unknown, B may be a useful investigation target only when the relation is applicable and the investigation goal warrants it. If A and B are established while C is reliably absent, a hard rule would be contradicted; a descriptive regularity would instead have a counterexample requiring qualification.

Reverse inference should return alternatives, assumptions, and evidence requirements. Boolean combinations of CCC may be useful when multiple conditions jointly determine applicability, but this remains an extension unless their operators and evidence semantics are explicitly defined. RDI-006 will develop these qualification interfaces.

## 8. Reference discovery algorithm

```text
DISCOVER_RESIDUALS(q, candidates, perspective, goal, budget):
    validate observation states, versions, and access rights
    findings = []
    for candidate in candidates within budget:
        load authorized candidate-local evidence
        evaluate applicability and supported comparison operators
        for expectation in candidate.expectations:
            if expectation is not applicable: continue
            result = compare_typed(q, expectation)
            if result is a relevant difference or unresolved gap:
                emit typed finding with evidence and qualification
        evaluate sequence and coverage constraints
        propose novelty hypotheses when warranted
    relate overlapping findings without deleting provenance
    preserve incompatible candidate-conditioned interpretations
    assess significance and alternative attribution hypotheses
    return findings, search completeness, unresolved questions
```

The reference algorithm does not require a full scan of historical data for every observation. Candidate-local evidence can be retrieved using differential-tree references and SQL predicates. Nevertheless, a restricted candidate set can miss relevant experience. Search truncation, unavailable evidence, and unsupported operators must be explicit in the output. An empty residual set under incomplete search is not proof of completeness.

For K retained candidates with E_i expectations each, the direct comparison count is proportional to the sum of E_i, excluding evidence retrieval, relation matching, inverse search, and candidate discovery. Those additional costs can dominate. No general sublinear complexity claim follows from the use of a differential tree.

## 9. Synthetic worked example

Consider two candidate experience groups under a fixed Perspective. All numerical values below are synthetic normalized quantities, not geological measurements or validated diagnostic thresholds.

| Attribute | Candidate A | Candidate B | Current observation q |
|---|---|---|---|
| Surface index | 0.60–0.80 | 0.60–0.85 | 0.72 |
| Magnetic index | 0.40–0.60 | 0.70–0.90 | 0.66 |
| Assay index | 0.70–0.90 | 0.10–0.30 | UNKNOWN |

Assume equal attribute weights, comparable scales, and descriptive expectation intervals. The current observation has two of three comparable attributes, giving coverage 2/3. Surface index lies within both intervals. Magnetic signed interval deviations are +0.06 for A and −0.04 for B. The assay has no numerical deviation because it is unknown.

| Finding | Candidate | Result |
|---|---|---|
| Missing | A | Assay unresolved; high interval expected conditionally |
| Missing | B | Assay unresolved; low interval expected conditionally |
| Deviation | A | Magnetic index +0.06 above interval |
| Deviation | B | Magnetic index −0.04 below interval |
| Coverage | Both | One of three attributes unresolved |

The smaller magnetic deviation for B does not establish B as the correct experience group. The assay intervals are disjoint and could help discriminate the candidates, subject to acquisition cost and reliability. If a later assay yields 0.80, the signed assay deviation is zero for A and +0.50 for B. Coverage becomes 1. This strengthens A relative to B under this toy comparison, but does not establish a causal interpretation or a mineral discovery.

If the assay instead yields 0.50, it lies outside both intervals. That outcome could motivate re-localization, measurement review, or a novelty hypothesis. It is not sufficient evidence to create a new CCC. This example illustrates how a residual can be useful even before the correct candidate is known.

## 10. Significance, uncertainty, and ranking

Residual magnitude is not equivalent to importance. A small deviation in a safety constraint may matter more than a large deviation in an irrelevant descriptive feature. A missing inexpensive test may be valuable because it discriminates competing candidates, even though it has no numerical magnitude.

A reference ranking may combine normalized goal relevance, evidence support, constraint severity, and discriminating potential. Weights must be versioned and domain-specific. Missing components must remain unknown rather than defaulting to zero; hard constraints should be handled explicitly rather than traded away by arbitrary weighted averages. If scores are uncalibrated, present them as ranking heuristics, not probabilities.

Evidence support and severity should remain separate: a potentially severe but weakly supported finding may justify verification, not immediate corrective action. Acquisition cost belongs primarily to direction selection. Keeping it separate prevents an expensive but important gap from disappearing from the residual inventory.

## 11. Bidirectional attribution and self-modeling

The central RDI principle is that the current observation is not always the deficient party. A residual can expose a limitation of the historical experience or the computational representation itself.

| Attribution hypothesis | Possible investigation |
|---|---|
| Observation gap or error | Obtain missing evidence or repeat measurement |
| Candidate mismatch | Re-localize against alternative experience |
| Perspective or encoding loss | Inspect source evidence and compare Perspectives |
| Experience limitation | Examine population support, drift, and counterexamples |
| Method limitation | Review comparison operators, assumptions, and extraction logic |
| Legitimate new structure | Collect independent support for a candidate branch |

Attribution is a hypothesis set, not an automatic assignment of blame. Multiple causes can coexist. A new observation may expose both an incomplete record and an inadequate historical CCC. The system should preserve evidence for and against each explanation and abstain from attribution when unresolved.

This creates two feedback targets: the observing subject and the intelligence system. The former may acquire information or change an action; the latter may revise a Perspective, CCC, Rule, or Method after qualification. This distinction connects RDI to residual-first and self-modeling intelligence.

## 12. SI-SQL and evidence-local computation

The proposed SI-SQL interface should return relationally accessible residual objects rather than only a textual diagnosis. A logical residual relation may include identifiers, family, candidate reference, expectation reference, observation state, typed payload, qualification, method version, and evidence references. Separate relations can represent attribution hypotheses and links among findings.

```sql
-- Illustrative SI-SQL contract; not an implemented SQL dialect.
SELECT residual_id, family, candidate_ccc_ref,
       qualification_status, evidence_ref
FROM SI_RESIDUAL('q-017@1', 'candidate-set-03@1', 'p-geo@1')
WHERE family IN ('Missing', 'Coverage', 'Contradiction');
```

The function signature is conceptual and will be refined in SPEC-008. A database extension, table function, or data-local execution engine may implement the contract. SQL exposure alone does not establish in-situ execution; the implementation must measure data movement and identify where each operation runs.

A read-only discovery call should not mutate historical CCC or execute proposed actions. It should use a consistent snapshot, enforce authorization on source evidence and derived results, record configuration versions, and return explicit partial-result or error states. Persisting findings and applying evolution deltas require separate controlled operations.

## 13. Cross-domain interpretation

| Domain | Residual example | Qualification requirement |
|---|---|---|
| Mineral exploration | Missing diagnostic sampling | Geological context, measurement reliability, acquisition feasibility |
| Legal analysis | Missing evidence for a material element | Jurisdiction, applicable authority, procedural context |
| Engineering | Deviation from operating envelope | Units, load conditions, verified specification |
| SQL analytics | Missing subgroup or join coverage | Schema semantics, completeness, aggregation and query provenance |

The reusable computation concerns typed expectations, comparison, evidence, and qualification. Domain adapters supply the meaning of attributes, rules, costs, and applicability. Reuse does not imply that a geological expectation can be transferred directly to a legal case. Professional review remains necessary for consequential conclusions.

## 14. Residuals as inputs to directional intelligence

A residual is an input to a decision process, not a decision. Missing findings may suggest observation; deviations may suggest verification or action; contradictions may suggest constraint review; coverage gaps may suggest broader search; novelty may suggest experience review. Each mapping is conditional on the goal and available evidence.

The same finding may support multiple directions, including Observe, Act, Re-localize, and Evolve. RDI-007 will define candidate direction objects, constraints, costs, expected benefits, and feedback. A system should be able to return no actionable direction when evidence or authorization is insufficient.

## 15. Residual organization and growing method intelligence

Residual objects can themselves become historical experience. A residual collection may be organized by family, context, candidate CCC, attribution, and observed resolution. Differential trees and CCC over such collections may reveal recurring failure modes or useful investigation patterns. Direction objects and outcomes can subsequently be linked to those patterns.

This creates a proposed method-learning loop: discover residual, propose direction, observe outcome, compare predicted and actual benefit, and qualify or revise the method. Counterexamples should be retained rather than overwritten. CDE can support reversible evolution deltas; DGML-IFL, MET, IBMT, and GRMI provide research directions for localization, transfer, and growing rules and methods.

Promotion of a candidate CCC branch should require adequate independent support, a documented comparison against alternatives, and evaluation on held-out observations. A single anomalous point should not automatically change a qualified experience structure. RDI-013 will develop this lifecycle further.

## 16. Evaluation and falsifiable hypotheses

A minimal experiment should construct observations with known attributes and controlled masking, then test whether the system identifies relevant withheld information without asserting that unknown facts are true. Additional cases should include observed absence, inapplicability, conflicting evidence, candidate mismatch, and genuinely out-of-distribution observations.

| Hypothesis | Evaluation |
|---|---|
| H-R005-01: local CCC improves relevant omission discovery | Compare precision and recall against global-only CCC on held-out cases |
| H-R005-02: typed residuals improve interpretation | Compare false omission and false contradiction rates against scalar distance and null detection |
| H-R005-03: candidate-conditioned findings improve uncertainty handling | Measure erroneous definitive claims and retention of relevant alternatives |
| H-R005-04: bidirectional attribution improves novelty handling | Compare false branch promotions and missed genuine shifts under controlled drift |
| H-R005-05: evidence-local extraction reduces unnecessary data movement | Measure bytes transferred, latency, and equivalent output quality against external processing |

Baselines should include null detection, nearest-neighbor comparison, anomaly detection, explicit rules, and LLM plus retrieval where appropriate. All methods should receive equivalent authorized evidence and comparable budgets. Evaluate per-family precision and recall, false-alert burden, provenance completeness, abstention behavior, and downstream direction utility separately. Ground truth for relevance may require domain experts and disagreement reporting.

Use temporal or group-aware splits to avoid leakage from future outcomes or near-duplicate cases. Synthetic masking is necessary for controlled tests but insufficient to establish real-world usefulness. Report negative results, uncertainty intervals where appropriate, and sensitivity to Perspective and candidate selection.

## 17. MVP acceptance and failure boundaries

The initial MVP should support Missing, Deviation, and Coverage for fixed numerical and categorical Perspectives, plus explicit constraint contradictions and simple sequence relations where the required semantics are available. Novelty should initially be reported as an unresolved hypothesis. Full dynamic taxonomy learning and automated experience promotion are not mandatory for the basic MVP.

Acceptance requires reproducible findings on synthetic cases; correct handling of all five observation states; candidate-conditioned outputs; evidence and version traceability; no arithmetic substitution for unknown values; explicit partial-search status; and a documented interface to direction generation. Demonstrate the same core residual interface in at least two domain adapters as part of the broader RDI MVP.

Failure modes include biased historical populations, inappropriate metrics, unsupported inverse operations, correlated evidence counted repeatedly, leakage, stale CCC, inaccessible evidence, and misleading confidence scores. The system must expose these limitations rather than manufacture a definitive answer. Database selection, thresholds, exact API signatures, and production performance targets remain open engineering decisions.

## 18. Conclusion

Structural Residual Discovery converts differences between a current observation and relevant historical experience into explicit intelligence objects. Its value lies not in maximizing the number of detected differences, but in identifying relevant, qualified, evidence-bearing differences while preserving uncertainty and alternative explanations.

The six-family taxonomy provides a starting vocabulary rather than a closed ontology. Multi-granularity CCC, differential trees, Two-Ways CCC, and SI-SQL provide candidate computational mechanisms. Bidirectional attribution opens a path from guiding the observing subject to improving the intelligence system itself.

**Discover what the observation may have missed, and preserve what the experience structure may have missed.**

## Related repository documents

- [RDI-001 — Overview](RDI-001-Residual-and-Directional-Intelligence-Overview.md)
- [RDI-002 — Historical Experience and Metric Observation Spaces](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [RDI-006 — Two-Ways CCC and Experience Qualification](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [RDI-007 — From Residual to Directional Intelligence](RDI-007-From-Residual-to-Directional-Intelligence.md)
- [SPEC-005 — Structural Residual Object and Interfaces](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md)
- [EX-002 — Missing Observation and Residual Discovery Lab](../examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md)

*Forward references identify planned repository assets. Their presence does not imply implementation or empirical validation.*
