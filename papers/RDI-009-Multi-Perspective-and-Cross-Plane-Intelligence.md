# RDI-009 — Multi-Perspective and Cross-Plane Intelligence

**Research program:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; empirical validation pending

![Multi-Perspective and Cross-Plane Intelligence](../figures/Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png)

## Abstract

Historical experience can be organized under multiple perspectives and through multiple organizational planes. A new observation may be ordinary under one representation, exceptional under another, and insufficiently observed under a third. RDI therefore requires more than the independent execution of residual discovery in several feature spaces. It requires explicit coordination of representation, localization, evidence, qualification, direction, and structural evolution across those spaces. This paper proposes a multi-perspective architecture in which differential trees and multi-granularity CCC structures remain locally meaningful while cross-plane calling paths enable complementary discovery and evidence-local verification. Cross-perspective disagreement is preserved as a candidate intelligence source rather than automatically averaged away. SQL views provide a practical initial representation of fixed perspectives, while qualified perspective generation remains an open method-learning problem. The proposed architecture supports mineral exploration, legal evidence analysis, engineering diagnosis, and SQL discovery without assuming that their metrics or evidential semantics are interchangeable.

**Keywords:** Structural Intelligence, Perspective, organizational plane, CCC, differential tree, Two-Ways CCC, Mountain-Echo Search, SI-SQL, active observation, method learning.

## 1. Motivation and research questions

RDI asks what an observation has missed, what should be done next, and what the intelligence system itself should learn. The preceding papers establish these questions within an identifiable experience structure. Yet the structure selected by a caller is itself a consequential choice. A geological sample may resemble historical samples chemically while differing in geological context. An engineering component may be normal under a static load model but abnormal under a temporal degradation model.

Three questions follow:

1. How can an observation be localized under several meaningful perspectives without destroying their distinct semantics?
2. How can complementary or conflicting residuals be transformed into qualified directions?
3. How can repeated failures reveal the need for a new perspective, organizational plane, or calling method?

The proposed answer is not to concatenate all available features into a single vector. Such a representation is a useful baseline, but it can conceal missingness, dilute rare signals, and conflate incompatible measurement scales. The research hypothesis is that preserving explicit perspective boundaries can improve discovery and guidance under suitable conditions.

## 2. Perspective and organizational plane

A Perspective is a versioned contract for interpreting an observation in relation to a task. A reference contract is

```text
Perspective = (identity, version, purpose, population,
               observation mapping, metric or comparison rule,
               missingness semantics, constraints, applicability)
```

An Organizational Plane is a computational organization through which evidence and candidate structures can be located. Examples include a differential-tree index, an event-sequence index, a spatial neighborhood structure, and a Calling–Echoing–Grouping organization.

These concepts are related but not identical. A perspective determines what is compared and why; a plane determines how candidate evidence is organized and reached. One perspective may use several planes, and one plane may serve several compatible perspectives. Neither implies an additional physical database or a Euclidean dimension.

| Concept | Primary responsibility | Example |
|---|---|---|
| Perspective | Interpretation and comparison | Chemical composition |
| Metric space | Formal representation and distance, when available | Normalized assay vectors |
| Organizational plane | Candidate discovery and evidence access | Differential tree or spatial index |
| CCC | Commonality and constraint representation at a selected granularity | Local assay ranges with support |
| Calling path | Coordination of computational operations | Chemistry → spatial context → evidence check |

The reference MVP uses explicitly registered perspectives. Dynamic creation is deferred until their utility and lifecycle can be evaluated.

## 3. Shared evidence and perspective-local representation

Let E denote a versioned collection of historical evidence and o a partial current observation. For perspective p, define a mapping phi_p from evidence to a perspective-local representation. The mapping may return a vector, event sequence, structured object, or a set of constraints. It also returns provenance and observation-state information.

```text
phi_p(o) -> (representation, observation states, provenance, applicability)
```

A distance d_p may be used where justified. When the comparison does not satisfy metric axioms, it must be identified as a dissimilarity or comparison function instead. Distances from different perspectives are not directly comparable merely because they are numerical.

All representations retain stable references to their underlying evidence. A transformation must not turn an unmeasured value into zero, an inaccessible record into a negative finding, or a derived assertion into an independent observation. Perspective-specific eligibility rules may exclude evidence; such exclusion must remain distinguishable from observed absence.

The shared evidence identity enables cross-plane joins without requiring identical schemas. A sample, case, component, or query session can have several representations, each with its own version and lineage. Entity alignment may itself be uncertain; ambiguous joins must remain candidate alignments rather than asserted identity.

## 4. Multi-perspective differential trees and CCC

For each registered perspective p, construct or reuse a differential organization T_p and a family of CCC objects C_p indexed by granularity. A CCC may represent intervals, common constraints, categorical relations, sequences, or other qualified commonality. It is not restricted to a centroid.

A global CCC supplies broad context. Subtree CCCs provide more localized expectations, while leaf evidence retains individual differences. The organization should preserve references needed to reconstruct or inspect the evidence behind each summary.

Cross-perspective coordination does not require merging these trees. Instead, a candidate CCC in one tree may point to evidence whose representations are accessible through another tree or plane. Such a relation is an evidence-supported alignment, not proof that the two CCCs are equivalent.

For example, a chemically coherent group may divide into two spatially distinct groups. This split can reveal a relevant geological distinction, a sampling artifact, or a difference in data coverage. Each interpretation remains provisional until qualified.

## 5. Two-phase localization across planes

Phase I discovers candidate structures through low-cost indexes, coarse representations, or summary comparisons. It retains multiple candidates and records the perspective, plane, granularity, coverage, and search budget associated with each candidate.

Phase II performs evidence-local comparison and qualification. It may inspect raw records, apply Two-Ways CCC, check hard constraints, or call another plane to resolve ambiguity. The second phase is not simply a reranking operation: it can reject the initial representation, recover a candidate through a different plane, or identify missing observations.

A cross-plane calling path can be represented as follows:

```mermaid
flowchart TD
    O[Partial observation] --> P[Registered perspectives]
    P --> A[Plane A: candidate discovery]
    P --> B[Plane B: candidate discovery]
    A --> Q[Evidence-local qualification]
    B --> Q
    Q --> R[Perspective-local and cross-perspective residuals]
    R --> D[Qualified directions]
    D --> F[Authorized observation or action and feedback]
    F --> O
    F --> G[Candidate structural or method evolution]
```

Search completeness is conditional on the indexes, bounds, and budgets employed. A candidate not retrieved by one plane must not be described as disproved. Where safe pruning cannot be established, the system records approximate retrieval and its limitations.

## 6. Cross-perspective residual discovery

The six residual families introduced in RDI-005 — Missing, Deviation, Contradiction, Sequence, Coverage, and Novelty — remain applicable. Cross-perspective discovery adds a relational context rather than replacing that taxonomy.

A cross-perspective residual links at least two perspective-local findings and records why their relationship matters. Four useful relationship classes are proposed:

| Relationship | Meaning | Possible response |
|---|---|---|
| Complementarity | One perspective supplies evidence absent in another | Retrieve or observe supporting evidence |
| Tension | Findings appear incompatible under an explicit alignment | Check mapping, constraints, and provenance |
| Granularity mismatch | A coarse regularity hides a local exception | Drill down or re-localize |
| Coverage asymmetry | One perspective is supported by substantially different evidence | Obtain comparable coverage or qualify separately |

These classes are nonexclusive annotations. A chemical similarity and a spatial dissimilarity are not automatically a contradiction. A contradiction requires a stated relation or constraint under which both findings cannot hold simultaneously.

A cross-perspective residual object should include source residual IDs, alignment assumptions, evidence references, applicable constraints, unresolved uncertainty, and proposed verification directions. The original residuals remain independently accessible.

## 7. Two-Ways CCC and cross-perspective qualification

Forward CCC computation derives conditional expectations from a candidate experience structure. Inverse CCC computation searches for conditions, observations, or candidate explanations compatible with a target finding. Neither direction alone establishes causal validity.

Across perspectives, a forward expectation from p may become a candidate constraint for q only when an explicit mapping or domain relation supports the transfer. An inverse computation in q can identify conditions under which the expectation from p would be compatible with observed evidence. It may return multiple possibilities, no feasible solution, or insufficient evidence.

Boolean combinations of CCC constraints are a further research opportunity. For example, a candidate experience may require chemical compatibility AND contextual compatibility, while an alternative may allow either of two independently qualified contextual patterns. The logical operators must be explicit, and unknown evidence must not be silently treated as false.

Qualification is scoped to a purpose, perspective version, evidence snapshot, and proposed use. A candidate can be suitable for suggesting another measurement while remaining unsuitable for recommending an expensive intervention. The qualification result must carry this distinction into directional guidance.

## 8. Worked example: mineral exploration

Consider a synthetic mineral exploration dataset. Chemical features A and B are dimensionless normalized assay descriptors; C is a third assay descriptor. A separate geological perspective records host-rock class and structural context. The example is illustrative and does not establish an ore-discovery model.

| Historical group | A range | B range | C range | Host class | Structural context |
|---|---|---|---|---|---|
| H1 | 2–3 | 3–4 | 8–9 | R1 | Near mapped structure |
| H2 | 2–3 | 3–4 | 1–2 | R2 | Away from mapped structure |
| H3 | 8–9 | 7–8 | 2–3 | R1 | Away from mapped structure |

The current observation has A=2, B=3, C unknown, host class R1, and structural context unknown. Chemistry retrieves H1 and H2 because both are compatible on the two observed assay dimensions. Geological context retrieves H1 and H3 on host class alone. Neither perspective has sufficient coverage to establish a unique historical analogue.

Under an explicitly chosen joint eligibility rule requiring compatibility with both observed chemical descriptors and host class, H1 is the only compatible group among these three summaries. This is a conditional intersection, not proof that H1 is the true geological model. H2 and H3 remain recorded as alternative or excluded candidates with reasons; unrepresented groups may also exist.

The system discovers a Missing residual for C, another Missing residual for structural context, and a cross-perspective coverage asymmetry. It proposes two observation directions: measure C and inspect the mapped structural context. Suppose C measurement costs 2 budget units and context inspection costs 1. A simple deterministic policy may prefer context inspection first if both are feasible and equally useful for the immediate qualification objective. If context inspection cannot reliably discriminate candidates, the assay may instead be preferred. No probabilities are inferred from these costs.

If C is measured as 1, the initial H1 expectation is contradicted by the synthetic interval, but the measurement does not by itself establish H2 or justify a new branch. The system checks assay quality, mapping, population coverage, and the relevance of host class before proposing structural evolution. This illustrates why cross-perspective intelligence must preserve counterevidence rather than force agreement.

## 9. Directional coordination and active observation

Each qualified residual can produce Observe, Act, Re-localize, or Evolve directions. Cross-perspective coordination may combine compatible observation requests, expose conflicting action recommendations, or identify an observation that resolves several residuals at once.

For a candidate observation a, a deterministic MVP may estimate utility using a declared scoring rubric:

```text
utility(a) = sum of weights of distinct unresolved objectives addressed
             - lambda * normalized cost(a)
```

The weights are task-policy parameters, not probabilities. Objectives must be deduplicated when several perspectives derive them from the same evidence. Hard feasibility, authorization, and safety constraints precede ranking. If a reliable utility comparison cannot be made, the system can present a partial order or request human selection.

The distinction between Observation Action and Solution Action remains essential. Obtaining an assay is not equivalent to authorizing drilling. Retrieving a legal document is not equivalent to recommending a legal conclusion. A direction is a proposal with evidence and qualification scope, not permission to execute.

## 10. Mountain-Echo Search and organizational planes

Mountain-Echo Search (MES-SI) provides a complementary organization based on Calling, Echoing, and Grouping. In RDI, a caller may direct a query toward one or more organizational planes and collect responses from relevant experience structures. Responses should contain evidence references, candidate scope, residuals, and limitations rather than only a scalar relevance score.

A cross-plane calling strategy can begin with a native differential tree, call an event-sequence or spatial plane when a residual warrants it, and aggregate responses at an evidence-local qualification boundary. This connects the choice of which organizational plane to call with the choice of which algorithm to execute at the responding structure.

Weak responses can accumulate into a useful lead, but correlated echoes must not be counted as independent confirmation. Shared provenance, repeated retrieval of the same record, and derived evidence require explicit handling. The value of a multi-plane organization is a testable hypothesis, not an assumption of improved search performance.

Related research: [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence).

## 11. SI-SQL and perspective registration

SQL provides a practical medium for fixed perspectives and evidence-local computation. A view can define a population, select fields, join related observations, and expose provenance. A view alone does not define the metric, qualification rules, or full perspective semantics; those belong in a registered contract.

The following is an illustrative logical schema, not a database-specific implementation:

```sql
CREATE TABLE perspective_registry (
    perspective_id VARCHAR(100) NOT NULL,
    version VARCHAR(40) NOT NULL,
    purpose VARCHAR(500) NOT NULL,
    view_name VARCHAR(200) NOT NULL,
    metric_ref VARCHAR(200),
    constraint_ref VARCHAR(200),
    status VARCHAR(40) NOT NULL,
    PRIMARY KEY (perspective_id, version)
);

CREATE TABLE plane_registry (
    plane_id VARCHAR(100) PRIMARY KEY,
    organization_type VARCHAR(100) NOT NULL,
    snapshot_ref VARCHAR(200) NOT NULL
);

CREATE TABLE perspective_plane_binding (
    perspective_id VARCHAR(100) NOT NULL,
    perspective_version VARCHAR(40) NOT NULL,
    plane_id VARCHAR(100) NOT NULL,
    PRIMARY KEY (perspective_id, perspective_version, plane_id),
    FOREIGN KEY (perspective_id, perspective_version)
        REFERENCES perspective_registry(perspective_id, version),
    FOREIGN KEY (plane_id) REFERENCES plane_registry(plane_id)
);
```

Candidate SI-SQL operations include `SI_LOCALIZE`, `SI_RESIDUAL`, `SI_QUALIFY`, `SI_COMPARE_PERSPECTIVES`, `SI_NEXT_OBSERVATION`, and `SI_EXPLAIN`. These are proposed interface names, not standard SQL functions. A reference engine may implement them through functions, procedures, or external execution services.

Data-local execution is desirable where it reduces unnecessary data movement while preserving access controls and evidence semantics. SQL syntax alone does not guarantee locality, distributed execution, or scalability. Execution plans and measured data movement must establish these properties.

## 12. LLM and SI hybrid calling intelligence

An LLM can propose a perspective, translate a natural-language question into a candidate calling path, or explain why two residuals appear related. The SI execution layer should resolve registered identifiers, validate arguments, enforce constraints, and return traceable results.

A proposed calling path is:

```text
resolve task and authorized scope
  -> select registered perspectives
  -> localize candidates per perspective and plane
  -> qualify against evidence
  -> compare perspective-local residuals
  -> propose directions
  -> explain evidence and unresolved uncertainty
```

Generated SQL and generated perspectives are proposals until validated. Read-only execution, parameter binding, approved identifiers, resource limits, and authorization checks are appropriate initial controls. The LLM must not manufacture evidence or upgrade a candidate perspective to qualified status through fluent explanation.

This division of labor makes the SI-SQL API a candidate executable method vocabulary. Language Scaling may expand the range of useful calling paths, while structural execution supplies explicit evidence and validation boundaries. The comparative advantage of this hybrid approach remains an empirical question.

## 13. Perspective lifecycle and residual-driven growth

The MVP begins with manually registered, version-fixed perspectives. Later research may allow the system to propose new perspectives when recurring residuals reveal a stable limitation of existing representations.

A proposed lifecycle is Candidate → Evaluated → Qualified for a declared scope → Active → Superseded or Retired. Evaluation can also reject a candidate. A qualified perspective is not universally valid; its scope and version remain explicit.

A candidate may introduce a feature mapping, a population restriction, a temporal representation, a new metric, or an alternative organizational plane. These are different evolution operations and should not be conflated. A SQL view change is one implementation possibility, not the entire evolution mechanism.

CDE-style reversible deltas can record proposed changes and enable comparison with the previous version. Evaluation should use held-out evidence, counterexamples, and resource measurements. An apparent improvement on the residuals that motivated the change is insufficient to demonstrate generalization. Existing perspective versions and their evidence must remain reproducible.

## 14. Method learning and cross-domain transfer

Repeated cross-plane calling paths can become method-learning objects. A method record should capture the task conditions, selected perspectives, plane sequence, candidate and residual transformations, qualification results, cost, and observed outcome. Failed paths are valuable counterexamples.

A differential organization of method records may reveal reusable commonality and context-dependent branches. For example, a strategy that resolves ambiguity through a cheap independent observation may transfer from engineering diagnosis to geological exploration, provided the domain-specific evidence contracts and action constraints are requalified.

This connects RDI to [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) and [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer). The transferable object is the qualified method structure, not an assumption that the domains share identical measurements or causal relationships.

## 15. Reference coordination algorithm

```text
INPUT: observation o, task t, registered perspectives P, budget B
OUTPUT: residuals, qualified direction proposals, trace

for each eligible p in P within B:
    map o under the versioned contract of p
    discover candidates through selected organizational planes
    retain candidate coverage and retrieval limitations
    qualify candidates against local evidence and constraints
    discover perspective-local residuals

align findings through evidence identities and declared relations
construct cross-perspective residuals without erasing local findings
if ambiguity warrants another plane and budget permits:
    call that plane and repeat evidence-local qualification
construct Observe, Act, Re-localize, and Evolve proposals
check qualification scope, feasibility, and authorization requirements
rank or partially order feasible proposals
return proposals, provenance, unresolved residuals, and trace
```

The caller must enforce finite budgets, detect repeated calls, and preserve partial results on termination. A stopped search is not evidence that no further residual exists. Execution of any external action is a separate authorized step.

## 16. Failure modes and computational boundaries

Multi-perspective computation can increase latency, storage, and maintenance costs. With k perspectives, independent full scans over n records may require work proportional to k*n comparisons before alignment. Indexed retrieval may reduce candidate work under favorable conditions, but worst-case performance depends on the organization, missingness, and query distribution. Cross-plane joins may dominate the cost if evidence identities are poorly indexed or uncertain.

Other failure modes include metric incompatibility, duplicate evidence, conflicting snapshots, unstable entity alignment, perspective proliferation, and spurious correlations. A perspective may also encode biased historical sampling or omit important populations. Cross-perspective agreement does not remove shared bias.

Mitigations include versioned contracts, explicit alignment rules, evidence deduplication, resource budgets, local qualification, and comparison with simpler baselines. A system should be able to abstain when evidence or mapping quality is insufficient.

## 17. MVP and evaluation roadmap

The basic RDI MVP can use a single fixed perspective for its initial labs and a reusable SI-SQL core across at least two domains. Multi-perspective active observation is an advanced MVP stage, not a prerequisite for the earliest acceptance milestone.

A controlled multi-perspective lab should use two fixed perspectives over a shared synthetic evidence population, at least one distinct organizational plane, explicit missingness, and known planted residuals. It should demonstrate reproducible localization, evidence alignment, qualification, cross-perspective residual discovery, and an authorized observation feedback loop.

Compare against single-perspective retrieval, concatenated-feature retrieval, and independent multi-view retrieval without cross-plane qualification. Use equal observation and computational budgets where practical. Report candidate recall, residual precision and recall, observation cost, qualification errors, duplicate evidence handling, latency, and data movement. Separate synthetic ground truth from expert-adjudicated real-world findings.

| Hypothesis | Test and potential falsification |
|---|---|
| H1: Explicit perspectives preserve useful residuals | Compare residual recall at matched false-positive rates; no improvement weakens the claim |
| H2: Cross-plane calls improve candidate recovery | Compare recall at matched search budgets; lower recall or excessive cost challenges the design |
| H3: Coordinated observation reduces redundant work | Compare cost to resolve the same objectives; no savings or worse qualification challenges the claim |
| H4: Provenance-aware aggregation reduces false confirmation | Inject duplicated evidence and measure erroneous qualification; failure to reduce errors challenges the mechanism |
| H5: Residual-driven perspective evolution generalizes | Evaluate candidate versions on held-out tasks; gains limited to training residuals do not support generalization |

No empirical results are claimed in this release.

## 18. Open research and conclusion

Open questions include the selection of perspective granularity, cross-plane scheduling, alignment under uncertain identity, distributed CCC mergeability, and the conditions under which a new perspective should be generated rather than an existing method revised. Further work should examine whether the caller can learn to choose organizational planes and whether the resulting calling paths remain reproducible across changing evidence snapshots.

The central design principle is:

> Preserve perspective-local meaning, discover intelligence across perspectives, and qualify the bridge before transferring conclusions.

Multi-perspective RDI is intended to transform differences between representations into opportunities for observation, guidance, and learning. It does not require universal metric unification or automatic agreement. Its engineering value depends on whether explicit cross-plane coordination yields better qualified decisions at acceptable cost.

## Related repository documents

- [RDI-002 — Historical Experience and Metric Observation Spaces](RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md)
- [RDI-003 — Differential Trees and Multi-Granularity CCC](RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md)
- [RDI-004 — Partial Observations and Two-Phase Localization](RDI-004-Partial-Observations-and-Two-Phase-Localization.md)
- [RDI-005 — Structural Residual Discovery and Classification](RDI-005-Structural-Residual-Discovery-and-Classification.md)
- [RDI-006 — Two-Ways CCC and Experience Qualification](RDI-006-Two-Ways-CCC-and-Experience-Qualification.md)
- [RDI-008 — Active Observation and Interactive Guidance](RDI-008-Active-Observation-and-Interactive-Guidance.md)
- [RDI-011 — SI-SQL and In-Situ Structural Computing](RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [SPEC-002 — Perspective and Metric Definition Interfaces](../specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md)
- [EX-008 — Multi-Perspective Active Observation Lab](../examples/EX-008-Multi-Perspective-Active-Observation-Lab.md)
- [EXT-006 — Growing Perspectives and SQL View Generation](../extensions/EXT-006-Growing-Perspectives-and-SQL-View-Generation.md)

Some linked assets are planned components of the v0.1.0 repository and may not yet exist during assembly.
