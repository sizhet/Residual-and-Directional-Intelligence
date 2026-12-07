# RDI — Glossary

**Residual and Directional Intelligence (RDI)**  
*From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing*  
Version: v0.1.0 — specification-first research vocabulary

## 1. Purpose and reading conventions

This glossary defines the working vocabulary of RDI. Definitions are scoped to this research program, not asserted as universal standards. Established SI terms retain their broader research meaning; the descriptions here specify their roles in RDI. Candidate abstractions and future capabilities are not implemented capabilities. Consult [README](README.md), [START-HERE](START-HERE.md), and [CONTENTS](CONTENTS.md) for navigation. The specifications govern interface behavior; this glossary does not silently amend them.

## 2. Historical experience and observation

| Term | Working definition |
|---|---|
| Historical Experience | Versioned observations, context, evidence, actions and outcomes available at a declared decision cutoff. Historical occurrence alone does not establish applicability. |
| Evidence Record | Identifiable source-backed record with provenance, acquisition time, scope and access conditions. A digest establishes integrity, not truth. |
| Observation | A recorded description or measurement of an object, event or state under declared conditions. |
| Partial Observation | Observation with some eligible features not yet comparable. It is not a zero-filled complete point. |
| Observation Revision | Immutable version of an observation; new acquisition produces a new revision rather than overwriting history. |
| OBSERVED | A value was acquired, including a legitimate numerical zero. |
| OBSERVED_ABSENT | Evidence establishes absence under a declared observation protocol; not equivalent to missing data. |
| MISSING | An expected value is unavailable, including a failed acquisition when applicable. |
| UNKNOWN | The value or state has not been established. |
| NOT_APPLICABLE | A feature is outside the declared applicability conditions; exclusion from eligibility requires policy justification. |
| Event / Event Sequence | A context-bound occurrence / ordered collection of occurrences with temporal semantics. |
| SOS | An SI structural object representation used to organize subject-related structures and their relationships; consult the originating SI specifications for its full semantics. |
| Decision Cutoff | Latest permissible information time for a decision or replay; prevents future information leakage. |

## 3. Metric representation and organization

| Term | Working definition |
|---|---|
| Metric Point | Feature representation of an observation under a pinned perspective and metric definition, including observation-state masks and evidence references. |
| Metric Space | Representation equipped with a distance satisfying the metric axioms. A general dissimilarity space must not be mislabeled a metric space. |
| Metric Definition | Versioned feature scales, weights, normalization, comparability rules and distance computation. |
| Masked Distance | Distance-like comparison restricted to jointly comparable features; pair-dependent masks may violate metric axioms. |
| Coverage | Comparable eligible feature weight divided by total eligible feature weight; undefined if no eligible weight exists. |
| Perspective | Declared semantic view specifying feature roles, scope, representation and comparison conditions. |
| Organizational Plane | A dimension of structural organization, such as differential partitioning or calling–echoing–grouping; not simply another feature projection. |
| Perspective Bridge | Versioned alignment of meanings, identities or evidence between perspectives, with explicit limitations. |
| Differential Tree | Hierarchical organization that preserves selected distinctions among observations or other structural objects. Its split policy and granularity are explicit. |
| Organizational Delta | Difference used to organize or distinguish structural objects; distinct from a new observation residual. |
| Granularity | Resolution or scope at which distinctions and common structures are represented. |
| CCC | SI structural representation of commonality and constraints within a declared scope. It may include ranges, relationships, support and provenance; it is not defined as a centroid or a fixed statistical vector. |
| Multi-Granularity CCC | CCC representations at multiple organizational scopes, such as global, subtree and leaf scopes. |
| CCC Encoding | Encoding that preserves declared CCC-related structural semantics for downstream comparison, organization and method learning. |
| Structural Sufficiency | Adequacy of a representation for a declared downstream task, not universal losslessness. |
| Drill-Down | Retrieval of finer structural detail or source evidence when a summary is insufficient. |

## 4. Localization and qualification

| Term | Working definition |
|---|---|
| Localization | Retrieval and narrowing of candidate structural scopes or experience objects relevant to a query. |
| Two-Phase Localization | Coarse candidate discovery followed by finer evidence-local comparison; pruning requires a valid bound under the actual comparison semantics. |
| Candidate CCC | Retrieved CCC whose relevance and applicability remain subject to qualification. |
| Forward CCC | Derivation of conditional expectations or constraints from a selected experience structure. |
| Inverse CCC | Retrieval or inference of candidate conditions, scopes or explanations compatible with observed constraints; may be ambiguous or empty. |
| Two-Ways CCC | Combined forward and inverse structural computation; not necessarily an algebraic inverse or a causal inference engine. |
| Qualification | Evidence-based assessment of a candidate experience, residual interpretation, direction, rule, method or evolution proposal under explicit criteria. |
| QUALIFIED | Declared qualification criteria are satisfied within the evaluated scope. |
| CONDITIONALLY_QUALIFIED | Qualification holds subject to explicit outstanding conditions. |
| INSUFFICIENT_EVIDENCE | Evidence does not support a definitive qualification decision. |
| DISQUALIFIED | A declared criterion is violated; rejection is scoped to that candidate and contract. |
| CONFLICTED | Relevant evidence or qualification conditions conflict and require resolution. |
| Search Completeness | Whether the required search scope was covered; independent of execution success and candidate compatibility. |
| Boolean CCC Composition | Candidate research direction combining multiple CCC conditions using logical operators; unknown evidence must not silently become false. |

## 5. Residual intelligence

| Term | Working definition |
|---|---|
| Residual | Structured discrepancy, omission or unresolved relation between observation, expectation and applicable experience. May be non-numeric. |
| MISSING Residual | An expected observation or evidence item has not been established. |
| DEVIATION Residual | Comparable observed value or structure differs from a qualified reference condition. |
| CONTRADICTION Residual | Evidence or applicable constraints are mutually incompatible under declared semantics. |
| SEQUENCE Residual | A discrepancy involving expected ordering, transition or temporal relation. |
| COVERAGE Residual | Insufficient comparable evidence for a declared scope or task. |
| NOVELTY Residual | Evidence challenges the adequacy of available experience structures; novelty is a candidate interpretation, not automatic proof of a new class. |
| Residual Attribution | Investigation of whether a residual originates in observation, experience, representation, joint causes or remains unresolved. |
| Signed Interval Residual | For an observed scalar x and reference interval [l,u], x-l below l, x-u above u, and zero within the interval. Undefined for an unknown value. |
| Residual Significance | Task-dependent importance of a residual, distinct from its magnitude. |
| Anomaly | A deviation flagged by a declared detection model; may be evidence for a residual but is not synonymous with the full residual object. |
| Residual-First Intelligence | Using unresolved discrepancies to address further computation, evidence acquisition and learning. |
| Residual Discovery | Identifying and characterizing discrepancies, including previously invisible ones. |
| Residual Resolution | Addressing or explaining discrepancies through qualified evidence or action. Discovery and resolution require separate evaluation. |

The six residual types are provisional, nonexclusive categories. Method and capability deficiencies may be investigated as additional loci in self-modeling research without silently adding new core residual types.

## 6. Directional intelligence and execution

| Term | Working definition |
|---|---|
| Direction | Structured proposal for a next observation, action, localization or evolution step, with rationale, constraints and expected evidence. |
| OBSERVE | Acquire or verify information. |
| ACT | Propose an intervention intended to change a task or world state. |
| RE_LOCALIZE | Reconsider candidate scopes, search strategy or representation. |
| EVOLVE | Propose a change to experience, structure or method; not automatic activation. |
| Observation Action | An action intended primarily to acquire evidence. |
| Solution Action | An intervention intended primarily to address the application problem. |
| Active Observation | Selection of an evidence acquisition step based on current residuals, uncertainty, cost and task constraints. |
| Information Utility | Expected or estimated usefulness of acquisition for a declared task; not necessarily a calibrated probability. |
| Authorization | Independent permission for a specific action, principal, target, scope, limits and validity period. Qualification alone grants no permission. |
| Execution | Actual performance of an authorized operation with recorded outcome and resource usage. |
| Feedback | Evidence obtained after an observation or action, including failures and unintended effects. |
| Stopping / Abstention | Explicit decision to stop, defer or decline a direction when evidence, utility, budget or authorization is inadequate. |
| Subject Intervention | Change caused by an acting subject, including the system itself or another actor; attribution requires evidence beyond similarity. |

## 7. SI-SQL and structural computing

| Term | Working definition |
|---|---|
| SI | Structural Intelligence, the broader research program underlying RDI. |
| SI-SQL | Candidate typed SQL-facing interface to reusable SI computing operations; not a claim that every algorithm must be implemented in SQL. |
| SQL View | Executable relational projection or transformation; a carrier of a perspective, not its complete semantic definition. |
| SI Execution Engine | Runtime responsible for SI algorithms, contracts, planning and execution records. |
| Storage Layer | Persistent observations, evidence, structural revisions and associated metadata. |
| In-Situ Structural Computing | Computing with structural objects and evidence near their existing representation or storage where appropriate. Physical locality and efficiency require measurement. |
| MapReduce | Established distributed computation model based on map and reduce operations with key-based grouping. |
| MORR | Candidate logical decomposition: Map–Organize–Reduce–Residual. Roles may interleave or recur; not a replacement claim for MapReduce. |
| Map | Represent observations under declared semantic and metric contracts. |
| Organize | Preserve relevant distinctions through grouping, alignment or differential organization. |
| Reduce | Produce task-relevant structural summaries with declared information loss. |
| Residual (MORR role) | Compare observations and structures to expose unresolved distinctions and discrepancies. |
| Distributed CCC | CCC computation across partitions or federated resources under explicit merge and provenance contracts. |
| Mergeability | Ability to combine partial results with declared algebraic and semantic guarantees; mergeable statistics do not imply mergeable trees or methods. |
| Data Locality | Physical placement of computation relative to data; not guaranteed by SQL syntax or interface design. |
| Execution Context | Pinned request, snapshot, perspective, metric, method, policy, principal, budget and cutoff references. |
| Result Envelope | Typed result separating execution status, completeness, domain outcome, diagnostics and provenance. |

### Core SI-SQL vocabulary

The following 13 names identify the proposed core interface in SPEC-008. Signatures and normative behavior belong to that specification.

| Operator | Intended role |
|---|---|
| `SI_METRIC_ENCODE` | Encode an observation under a registered perspective and metric. |
| `SI_DISTANCE` | Compare compatible metric points with coverage. |
| `SI_BUILD_DIFF_TREE` | Construct a versioned differential organization. |
| `SI_UPDATE_TREE` | Propose a structural update; does not independently activate it. |
| `SI_CCC` | Construct or evaluate CCC, including declared forward mode. |
| `SI_INVERSE_CCC` | Retrieve candidate inverse conditions or scopes. |
| `SI_LOCALIZE` | Discover and refine candidate structural scopes. |
| `SI_RESIDUAL` | Produce structured residual objects. |
| `SI_QUALIFY` | Evaluate a candidate under explicit criteria. |
| `SI_NEXT_OBSERVATION` | Propose evidence acquisition directions. |
| `SI_NEXT_ACTION` | Propose other directions, including evolution where applicable. |
| `SI_COMPARE_PERSPECTIVES` | Compare views through explicit alignment contracts. |
| `SI_EXPLAIN` | Expose evidence, results and decision-relevant rationale. |

Authorization, external execution and activation are separate control-plane responsibilities, not additional core operators.

## 8. Method learning and growing intelligence

| Term | Working definition |
|---|---|
| Method | Identifiable, reusable computational procedure with inputs, conditions, effects and evidence of applicability. |
| Calling Path | Ordered or conditional composition of executable calls; distinct from generated prose or hidden reasoning. |
| Executable Method Vocabulary | Typed operators and contracts available for valid method composition. |
| Method SOS | Structured representation of a method and its related components or family within SI. |
| Method Reuse | Reapplication of an existing method under its declared contract. |
| Method Transfer | Adaptation of a method to a different context or domain, requiring target qualification. |
| Method Learning | Acquisition, revision or selection of reusable methods from experience and counterexamples, not merely parameter adjustment or a successful one-off call. |
| Active Imitation | Deliberate retrieval and controlled trial of external methods in response to a capability residual. |
| Negative Transfer | Degradation or excess cost caused by transferred methods. |
| Growing Perspective | Qualified creation or revision of representation views and their semantic contracts. |
| Growing Intelligence | Evidence-qualified acquisition of new capabilities with explicit evaluation of retained capabilities. |
| CDE | Constrained Delta Evolution: controlled proposals, validation, activation and rollback of structural changes. |
| Evolution Delta | Proposed or accepted change between structural revisions; distinct from an observation residual. |
| Branching | Creating differentiated structural alternatives while preserving lineage. |
| Widening | Broadening an existing scope or constraint; may conceal distinctions and must be compared with branching. |
| Rollback | Restoring an earlier active structural revision without erasing history; does not imply reversal of external actions. |
| Self-Modeling | Evidence-based representation of the system's own methods, capabilities and limitations; not a claim of consciousness. |
| UTN | Universal Type and Name: SI identity approach for typed, addressable objects. Local candidate identifiers are not automatically globally registered UTNs. |
| LLM | Large language model; can propose methods and interpretations, while actual execution and qualification remain separately recorded. |
| Language Scaling | Research direction concerning expansion of language-mediated capabilities and executable method expression; vocabulary size alone is not evidence of capability growth. |

## 9. Research programs and validation

| Term | Working definition |
|---|---|
| RDI | Residual and Directional Intelligence: historical experience, residual discovery, directional guidance and qualified structural growth. |
| MI-SESI | Market Informetrics research project emphasizing events, trajectories, triggers, trading methods and subject intervention. A complementary project, not a required downstream instance of RDI. |
| AI Geometrics | Candidate RDI application to geological observations and mineral exploration guidance. |
| SIDC | Structural Intelligence Data Computing: future infrastructure research emerging bottom-up from independently qualified shared capabilities of RDI, MI-SESI and other projects. |
| DGML-IFL | Dynamic Growing Method Learning and Iterative Localization; related method-learning research. |
| MET | Method Evolution and Transfer. |
| IBMT | Imitation-Based Method Transfer. |
| GRMI | Growing Rule and Method Intelligence. |
| LMSI | Language-Mediated Structural Intelligence. |
| MES-SI | Mountain-Echo Search and Structural Intelligence; related calling, echoing and grouping research. |
| MSCWEA | Metric-space CCC/word encoding research and applications. |
| CICWE | Comparative Intelligence of CCC Encoding and Word Encoding. |
| Brain Unit (BU) | Candidate functional intelligence unit with declared capabilities and interfaces; not a biological neuron claim. |
| Collective Learning | Collaborative accumulation and qualification of evidence, methods and counterexamples. |
| Relay | Transfer of a bounded research contribution, its provenance, limitations and remaining questions. |
| Research High-Water Mark | Best explicitly documented understanding reached within a research scope, including unresolved limitations. |
| Baseline | Competitive comparison method evaluated under comparable conditions. |
| Benchmark | Reproducible task, data, protocol and metric configuration for evaluation. |
| Claim / Hypothesis | A stated research proposition / a testable prediction under specified conditions. |
| Evidence Grade | E0 proposed; E1 analytically supported; E2 reference demonstrated; E3 integrated engineering validated; E4 domain effectiveness supported; E5 cross-domain or longitudinal support. Grades apply to scoped claims. |
| MVP | Minimum viable product or prototype in this research context; a bounded engineering target, not a completed system claim. |

## 10. Distinctions that must survive implementation

| Do not conflate | Reason |
|---|---|
| Unknown and zero | Zero may be observed; unknown has no established numeric value. |
| Similarity and qualification | Nearby experience may be inapplicable. |
| Perspective and plane | Semantic view and organizational dimension serve different roles. |
| Residual and evolution delta | A discrepancy is evidence for investigation, not a structural change command. |
| Direction and authorization | A useful proposal may be impermissible. |
| SQL success and evidence success | A valid query may return no usable evidence. |
| Reference demonstration and domain effectiveness | Synthetic correctness does not establish real-world benefit. |
| Shared API and physical locality | Interface reuse does not establish execution placement or efficiency. |
| Reuse and learning | Repeating a method does not demonstrate acquisition of a new capability. |

## 11. Minimal semantic example

For the partial point `(2, 3, UNKNOWN)`, with three equally weighted eligible features, coverage is 2/3. Suppose a localized candidate CCC expects C in [8,9]. A proposed observation of C requires independent authorization. If acquired C=8, the signed interval residual is 0; if C=1, it is -7; if acquisition fails, it remains undefined. Both successful acquisitions improve coverage. Neither a compatible observation nor a deviation alone authorizes an evolution proposal. This is a synthetic illustration, not an empirical result.

## 12. Vocabulary governance and further reading

Keep stable semantic identities, version definitions, retain aliases and record incompatible changes. New terms should specify scope, inputs, outputs, assumptions, counterexamples and related contracts. Avoid silently changing the meaning of published identifiers. Proposed vocabulary changes should be reviewed against specifications and reference labs before adoption.

- [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Open questions](research/OPEN-QUESTIONS.md)
- [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md)
- [SI-SQL core specification](specs/SPEC-008-SI-SQL-API-Core-Specification.md)

MVP-0 through MVP-2 constitute the basic engineering target; MVP-3 and MVP-4 remain advanced research. SIDC extraction requires independent reuse and qualification. No vocabulary entry by itself establishes implementation, empirical effectiveness or novelty.

**Preserve semantic identity, expose structural differences, and qualify vocabulary growth through evidence.**
