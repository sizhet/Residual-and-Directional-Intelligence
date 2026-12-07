# Baselines and Related Work

**Residual and Directional Intelligence (RDI)**  
**Release target:** v0.1.0 · Comparative research framework · 2026-12-06

## 1. Purpose and research positioning

RDI investigates how historical experience can be organized to discover what a current observation has missed, propose what should be done next, and learn what the intelligence system itself needs to improve. Its candidate architecture combines metric observations, differential trees, multi-granularity CCC, two-phase localization, Two-Ways CCC, typed residuals, directional proposals, qualification and constrained evolution.

This document identifies established research neighbors and operational comparators. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). It is a selected conceptual bibliography and prospective comparison plan, not a systematic literature review or a claim of priority. No empirical evidence grade is promoted here.

RDI should be evaluated as a composition of capabilities rather than as a replacement for every component technique. A conventional implementation that achieves equivalent outcomes with lower cost is a legitimate successful baseline. Existing work may already combine several of the capabilities discussed below.

## 2. Related-work landscape

| Research family | Established capability | RDI comparison question |
|---|---|---|
| Case-based reasoning (CBR) | Retrieve, reuse, revise and retain cases | Does explicit residual attribution and directional acquisition improve case adaptation? |
| Metric learning and nearest neighbors | Learn or apply similarity and retrieve relevant examples | Does task-qualified structural organization improve retrieval at matched recall? |
| Hierarchical clustering and indexing | Organize observations at multiple scales | Do differential organization and local CCC preserve useful distinctions? |
| Anomaly and novelty detection | Identify departures from expected behavior | Do typed residuals support better subsequent decisions than anomaly scores alone? |
| Active learning and sensing | Select informative labels or observations | Does residual-directed acquisition improve utility under equal costs? |
| Bayesian decision and experimental design | Evaluate uncertainty and value of information | When is structural discrimination useful relative to probabilistic decision policies? |
| Database and distributed computing | Query, aggregate and process data near storage | Does SI-SQL/MORR preserve structural fidelity while reducing engineering or transport costs? |
| Transfer, continual and meta-learning | Reuse knowledge and adapt across tasks or time | Does explicit method structure and qualification improve adaptation and retention? |
| Program synthesis and LLM tool use | Generate executable programs or tool sequences | Does a typed SI vocabulary improve valid, useful calling paths? |
| Scientific workflow and provenance | Record execution and derivation | Does explicit execution evidence improve method diagnosis and controlled evolution? |

## 3. Experience retrieval and structural organization

CBR provides a particularly close conceptual neighbor. Aamodt and Plaza describe a cycle of retrieval, reuse, revision and retention [1]. RDI's experience-to-residual-to-direction loop overlaps substantially with this cycle. The proposed distinction is the explicit organization of partial observations, multi-granularity structural summaries, bidirectional conditional queries and separately qualified directions. These are hypotheses about useful integration, not claims that CBR lacks such capabilities.

Nearest-neighbor methods [2], learned metrics [3], hierarchical clustering and spatial indexes offer strong alternatives to a differential tree. BIRCH [4] illustrates incremental hierarchical summarization; HNSW [5] provides a practical approximate retrieval comparator. RDI does not assume that a differential tree is necessarily a metric index or that CCC is a centroid. CCC may preserve ranges, membership, relations, conditions and other declared structure.

Compare exhaustive retrieval, exact indexed retrieval where applicable, approximate retrieval at matched recall, and conventional hierarchical clustering with equivalent summaries. Fit normalization, metric and organization on training data only. Missing dimensions must receive the same information treatment across methods; pair-dependent masked dissimilarities do not automatically support metric pruning. Measure candidate recall before final qualification, and include index construction, update and memory costs.

## 4. Residual discovery, anomaly detection and bidirectional reasoning

Anomaly detection encompasses statistical, distance-based, density-based and other approaches [6]. Isolation Forest [7] is a useful scalable comparator. A high anomaly score is neither an explanation nor an action recommendation; conversely, conventional anomaly systems can be coupled to diagnostic and action policies. Compare such complete pipelines rather than a bare score against a fully equipped RDI system.

RDI proposes six nonexclusive residual classes: missing, deviation, contradiction, sequence, coverage and novelty. The residual may concern observation, experience, representation or their interaction. A missing value is not an observed zero, and a novel case is not necessarily an erroneous case. Independent adjudication must determine which distinctions are useful.

Forward CCC estimates conditional expectations or admissible ranges from a qualified experience scope. Inverse CCC retrieves candidate conditions or scopes consistent with observed or desired outcomes. Inverse results may be multiple, incomplete or empty. Compare forward-only methods, rule-based backward reasoning, case retrieval with adaptation, and probabilistic inference where a defensible model exists. Neither direction establishes causation merely from similarity. A Bayesian posterior and a CCC compatibility score are not interchangeable.

## 5. Active observation and decision policies

Active learning [8] commonly selects informative examples for labeling. RDI's active observation can instead acquire a missing feature, inspect a record, verify a measurement or select a new perspective. Active feature acquisition and experimental design are therefore particularly relevant. Decision-theoretic value of information [9] offers a principled comparator when probabilities, utilities and costs can be estimated.

Use random acquisition, fixed ordering, uncertainty sampling, candidate-discrimination heuristics and value-of-information policies as appropriate. A cost-aware conventional baseline should receive the same eligible features, budgets, feedback and authorization constraints. Distinguish observation from solution action; acquisition success, information gain and downstream decision utility are different outcomes. A method that reveals a larger residual can still be valuable. Evaluate abstention and verification-aware stopping, not merely candidate elimination.

## 6. SQL, MapReduce and structural computing

MapReduce [10] provides a mature abstraction for distributed mapping and reduction. Data cube aggregation [11] and relational query optimization [12] provide established techniques for multidimensional summaries and efficient execution. RDI's candidate MORR (Map–Organize–Reduce–Residual) emphasizes explicit structural organization and preservation of task-relevant differences. It is a logical research decomposition, not a claim that existing systems cannot organize data or compute residuals.

SI-SQL is a proposed executable interface to structural computing. Separate SQL interface, SI execution engine and storage. A SQL call does not guarantee pushdown or data-local execution. Compare ordinary SQL aggregation and pushdown, centralized application code, shared libraries and distributed dataflow implementations. Use the same output semantics, evidence completeness and precision. Measure actual transport bytes, elapsed time, memory, retries, drill-down and maintenance effort. A reduction in result rows is not proof of reduced network traffic.

For mergeability, compare centralized sufficient statistics with partitioned aggregation. Count, sum and extrema under compatible semantics may merge; arbitrary CCC structures, learned trees and residual interpretations need not. Test skew, empty partitions, duplicate retries, incompatible versions and missing manifests. Do not infer structural equivalence from equality of a few summary statistics.

## 7. Transfer, continual learning and growing perspectives

Transfer learning [13] and meta-learning [14] provide mature research foundations for adaptation across tasks. Continual learning [15] addresses retention under sequential learning. RDI investigates explicit method objects, structural role alignment, active imitation, target-domain qualification and residual-driven branching. These complement rather than exclude parameter learning.

Compare training from scratch, generic templates, unadapted transfer and established task-appropriate adaptation. Include source retrieval, alignment, failed trials, verification and maintenance costs. For structural evolution compare frozen, widened, periodically rebuilt and residual-driven branching under matched update budgets. Test stationary streams as well as regime changes; unnecessary branching is a failure mode.

For growing perspectives, compare fixed views, conventional feature selection, automated feature construction and bounded residual-driven SQL view generation. A SQL view is only one executable component of a perspective; metric semantics, grain, provenance, missingness and applicability remain necessary. Reject leakage, unauthorized joins and evidence multiplication. Evaluate held-out task utility rather than SQL execution success alone.

## 8. LLM tool use, program synthesis and execution evidence

Program synthesis [16], ReAct [17] and Toolformer [18] provide relevant approaches to executable generation and tool use. RDI proposes a typed SI-SQL method vocabulary and versioned Calling Paths whose nodes, dependencies, branches and contracts can be independently inspected and executed. A generated explanation is not an actual execution trace. Calling Path learning is not defined as collecting private chain-of-thought.

Compare direct SQL generation, fixed templates, generic typed tools and SI-SQL vocabulary under identical model versions, task information, token budgets and tool permissions. Record rejected calls, retries, incorrect successful executions and abstentions. Evaluate independently correct task outcomes, not syntactic validity alone. The Language Scaling hypothesis concerns the qualified expressive and compositional capacity of executable methods; it is not a demonstrated neural scaling law.

Provenance standards such as W3C PROV [19] offer useful lineage concepts. Compare static capability registries, conventional trace-based diagnosis and execution-evidence self-modeling using injected failures with known causes. Provenance establishes derivation, not truth. No consciousness or biological mechanism claim follows from functional self-modeling.

## 9. Baseline registry aligned with experimental protocols

The following IDs are local comparator identifiers. They do not replace RDI-C01–C30 or RDI-H01–H18. Protocol-specific thresholds and evidence targets remain in TESTABLE-HYPOTHESES.md.

| ID | Comparator family | Protocols | Required comparison control |
|---|---|---|---|
| B01 | Hand-calculated oracle and exhaustive enumeration | H01–H03 | Identical typed states, inputs and tolerances |
| B02 | Centralized reference and conventional SQL adapter | H04 | Equivalent output, snapshot and completeness |
| B03 | Global summary, kNN, local anomaly model | H05 | Matched false-positive rate and information |
| B04 | Exhaustive and indexed retrieval | H06 | Matched candidate recall; include build/update cost |
| B05 | Forward-only CCC and qualified CBR | H07 | Same evidence and interpretation rubric |
| B06 | Random, fixed, uncertainty and value-of-information acquisition | H08 | Equal acquisition budget and eligibility |
| B07 | Best single view and matched feature union | H09 | Same feature access and independent adjudication |
| B08 | First-compatible and fixed-schedule stopping | H10 | Same cost and decision-loss policy |
| B09 | Centralized computation and ordinary SQL pushdown | H11 | Actual bytes and equivalent output fidelity |
| B10 | Direct SQL, fixed templates, generic typed tools | H12 | Same model, tasks, budgets and permissions |
| B11 | Independent implementations and conventional shared library | H13 | Matched acceptance tests and maintenance tasks |
| B12 | Frozen, widened and rebuilt structures | H14 | Equal update budget and retention test |
| B13 | From scratch, generic template, unadapted transfer | H15 | Equal target quality and full learning cost |
| B14 | Fixed views, feature selection, automated construction | H16 | Same available evidence and resource limits |
| B15 | Static registry, trace-free and trace-based diagnosis | H17 | Identical injected failures and trace access where applicable |
| B16 | Local-only, nondirected and centralized method retrieval | H18 | Equal communication and adaptation budget |

## 10. Fair comparison and ablation policy

Use strong, tuned comparators rather than intentionally weak implementations. Give each method a documented tuning budget and separate training, validation and test data. Freeze selection criteria before final evaluation. Match information access, authorization, resource ceilings and decision objectives. Report cases where matching is impossible rather than silently dropping them.

Ablate local organization, inverse CCC, residual-directed acquisition, perspective bridges, typed vocabulary and evolution separately. Compare the complete RDI pipeline with complete conventional pipelines, as well as individual components. Removing an authorization gate is permitted only in a no-effect sandbox. Report failures, abstentions, negative transfer, tail latency and historical capability loss. Use paired independent units, uncertainty intervals and registered practical effect thresholds. Do not treat failure to find significance as equivalence.

For AI Geometrics use spatially separated evaluation units; for legal evidence use independent case families and qualified adjudication; for engineering use separate equipment or episodes; for MI-SESI use chronological point-in-time evaluation including trading costs; for SQL discovery separate tasks and schema families. Synthetic fixtures establish conformance, not real-world effectiveness.

## 11. Minimal executable comparison fixture

The following standard-library example illustrates why a global interval and local intervals can yield different residuals. It also illustrates that an ordinary nearest-neighbor baseline can recover a distinction that a global interval loses. This is a deterministic counterexample, not a benchmark ranking.

```python
from statistics import mean
L = [8, 8, 9]
R = [2, 3, 2]

def residual(x, values):
    if x is None:
        return None
    lo, hi = min(values), max(values)
    return x-lo if x < lo else x-hi if x > hi else 0

def nearest_labels(x):
    pairs = [(abs(x-v), label) for label, vs in [('L', L), ('R', R)] for v in vs]
    best = min(d for d, _ in pairs)
    return {label for d, label in pairs if d == best}

assert residual(5, L+R) == 0
assert residual(5, L) == -3
assert residual(5, R) == 2
assert residual(None, L) is None
assert residual(0, L) == -8
assert nearest_labels(8) == {'L'}
assert nearest_labels(2) == {'R'}
assert mean(L+R) == 32/6
print('Eight reference assertions passed.')
```

The fixture deliberately omits feature learning, tree construction, candidate qualification, independent labels and performance measurement. Local interval residuals reveal an unsupported gap; nearest-neighbor retrieval alone still returns a nearest candidate. A nearest-neighbor pipeline with a rejection threshold may also identify the gap. A proper comparison must include that stronger baseline.

## 12. Selected bibliography

The references below are selected foundational works, not an exhaustive or current survey. Bibliographic identifiers are supplied from established reference knowledge and should be checked against publisher records before release.

1. Aamodt, A., & Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications*, 7(1), 39–59. https://doi.org/10.3233/AIC-1994-7104
2. Cover, T. M., & Hart, P. E. (1967). Nearest Neighbor Pattern Classification. *IEEE Transactions on Information Theory*, 13(1), 21–27. https://doi.org/10.1109/TIT.1967.1053964
3. Weinberger, K. Q., & Saul, L. K. (2009). Distance Metric Learning for Large Margin Nearest Neighbor Classification. *JMLR*, 10, 207–244. https://www.jmlr.org/papers/v10/weinberger09a.html
4. Zhang, T., Ramakrishnan, R., & Livny, M. (1996). BIRCH: An Efficient Data Clustering Method for Very Large Databases. *SIGMOD*. https://doi.org/10.1145/233269.233324
5. Malkov, Y. A., & Yashunin, D. A. (2020). Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs. *IEEE TPAMI*, 42(4), 824–836. https://doi.org/10.1109/TPAMI.2018.2889473
6. Chandola, V., Banerjee, A., & Kumar, V. (2009). Anomaly Detection: A Survey. *ACM Computing Surveys*, 41(3). https://doi.org/10.1145/1541880.1541882
7. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *ICDM*. https://doi.org/10.1109/ICDM.2008.17
8. Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648.
9. Howard, R. A. (1966). Information Value Theory. *IEEE Transactions on Systems Science and Cybernetics*, 2(1), 22–26. https://doi.org/10.1109/TSSC.1966.300074
10. Dean, J., & Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. *OSDI*. https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/
11. Gray, J., et al. (1997). Data Cube: A Relational Aggregation Operator Generalizing Group-By, Cross-Tab, and Sub-Totals. *Data Mining and Knowledge Discovery*, 1, 29–53. https://doi.org/10.1023/A:1009726021843
12. Selinger, P. G., et al. (1979). Access Path Selection in a Relational Database Management System. *SIGMOD*. https://doi.org/10.1145/582095.582099
13. Pan, S. J., & Yang, Q. (2010). A Survey on Transfer Learning. *IEEE TKDE*, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191
14. Finn, C., Abbeel, P., & Levine, S. (2017). Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks. *ICML*. https://proceedings.mlr.press/v70/finn17a.html
15. Kirkpatrick, J., et al. (2017). Overcoming Catastrophic Forgetting in Neural Networks. *PNAS*, 114(13), 3521–3526. https://doi.org/10.1073/pnas.1611835114
16. Gulwani, S., Polozov, O., & Singh, R. (2017). Program Synthesis. *Foundations and Trends in Programming Languages*, 4(1–2), 1–119. https://doi.org/10.1561/2500000010
17. Yao, S., et al. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. *ICLR*. https://arxiv.org/abs/2210.03629
18. Schick, T., et al. (2023). Toolformer: Language Models Can Teach Themselves to Use Tools. *NeurIPS*. https://arxiv.org/abs/2302.04761
19. W3C (2013). PROV-DM: The PROV Data Model. W3C Recommendation. https://www.w3.org/TR/prov-dm/

## 13. Internal research connections and relay

RDI builds on the project's own proposed SI research vocabulary, including DGML-IFL, MET, IBMT, GRMI, LMSI, MSCWEA, CICWE, MES-SI and CDE. These are internal research dependencies, not independent external corroboration. Relevant local extensions include EXT-003 (MORR), EXT-004 (distributed CCC), EXT-005 (executable vocabulary), EXT-006 (growing perspectives), EXT-007 (active imitation) and EXT-008 (SIDC). See [Contents](../CONTENTS.md) for the planned document index.

Invite independent researchers to contribute stronger baselines, overlapping prior work, counterexamples, reproducible implementations and domain evaluation datasets. A newly discovered prior method may narrow a novelty claim, supply a better implementation, or become a source for qualified imitation. Record it rather than defend terminology. Maintain comparator revisions, configuration, provenance, licenses and failed runs alongside results.

MVP-0 through MVP-2 remain the basic RDI acceptance scope. Advanced method learning, federated retrieval and SIDC extraction remain research directions. No database engine or universal superiority claim is selected here. The goal is to discover which structural computing capabilities add value, under what conditions, and at what cost.
