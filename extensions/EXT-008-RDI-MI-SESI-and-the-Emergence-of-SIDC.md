# EXT-008 — RDI, MI-SESI, and the Emergence of SIDC

**Residual and Directional Intelligence (RDI)**  
**Extension | v0.1.0 | Research proposal**

> From two application-driven intelligence systems to a qualified, reusable structural computing infrastructure.

![From RDI and MI-SESI to SIDC](../figures/Fig-014-From-RDI-and-MI-SESI-to-SIDC.png)

## 1. Purpose

This extension proposes a bottom-up route toward Structural Intelligence Data Computing (SIDC). Its starting points are two substantial application-oriented research projects: Residual and Directional Intelligence (RDI) and Market Informetrics (MI-SESI). They are complementary experimental environments, not evidence that a general-purpose structural computing system has already been realized.

The objective is to discover which computational roles, interfaces, execution contracts, and method-learning mechanisms remain useful across different application conditions. SIDC should emerge from demonstrated reuse, counterexamples, and qualified abstraction rather than from a premature universal architecture.

The proposed name SIDC is a research direction, not a new mandatory dependency or an announcement of a separate repository.

## 2. Two application anchors

| Dimension | MI-SESI | RDI |
|---|---|---|
| Primary evidence | Time series, events, event sequences, trajectory channels | Historical experience, metric observations, evidence records |
| Central questions | Where is a developing pattern? What may trigger a response? | What have I missed? What should I do next? |
| Structural emphasis | Temporal organization, triggering zones, subject intervention | Partial observations, local CCC, residual discovery, directional guidance |
| Feedback | Subsequent events and outcomes of authorized actions | Acquired observations and outcomes of authorized actions |
| Learning objects | Triggering and trading methods | Observation and guidance methods |
| Distinct constraints | Temporal leakage, nonstationarity, transaction costs, strategic interference | Observation availability, evidence validity, acquisition costs, domain authorization |

The distinction is one of emphasis, not an exclusive partition. Market analysis can benefit from residual discovery, and RDI can use temporal event structures. Both must distinguish structural compatibility from causal explanation and actual action effectiveness.

## 3. Shared structural computing skeleton

A candidate common skeleton is:

```text
Evidence and historical experience
  -> Perspective and metric representation
  -> Differential organization
  -> Multi-granularity CCC
  -> Candidate localization
  -> Two-Ways CCC and qualification
  -> Structured residuals
  -> Direction or triggering proposal
  -> Independently authorized execution / observation
  -> Actual feedback and method evidence
  -> Qualified structural or method evolution
```

This is a logical dependency pattern, not a compulsory linear execution schedule. Applications may revisit localization, compare perspectives, abstain, or terminate without proposing evolution. CCC is not restricted to a centroid or a statistical interval. The minimal reference profile uses such summaries only to make selected properties testable.

The common skeleton is a hypothesis about reusable computation. Domain adapters must preserve the semantics of evidence, time, costs, and action constraints. Shared names alone do not establish shared semantics.

## 4. Three levels of reuse

1. **Operator reuse:** the same versioned computational contract is implemented for different domain objects.
2. **Calling Path reuse:** a method structure is reused with explicitly mapped roles, parameters, and preconditions.
3. **Qualified method transfer:** target-domain evidence demonstrates that the adapted method meets its own effectiveness and safety criteria.

Success at one level does not imply success at the next. A shared distance function can be correct while the selected metric is unsuitable. A shared Calling Path can execute correctly while its proposed direction is ineffective. Source-domain performance is not proof of target-domain performance.

## 5. SI-SQL as an infrastructure bridge

The existing thirteen core operators in SPEC-008 provide a candidate executable vocabulary. This extension does not add mandatory operators.

| Role | Existing operators |
|---|---|
| Representation and comparison | `SI_METRIC_ENCODE`, `SI_DISTANCE` |
| Organization and evolution proposal | `SI_BUILD_DIFF_TREE`, `SI_UPDATE_TREE` |
| Commonality and inverse inference | `SI_CCC`, `SI_INVERSE_CCC` |
| Localization and residual discovery | `SI_LOCALIZE`, `SI_RESIDUAL` |
| Qualification and explanation | `SI_QUALIFY`, `SI_EXPLAIN` |
| Direction proposals | `SI_NEXT_OBSERVATION`, `SI_NEXT_ACTION` |
| Cross-perspective comparison | `SI_COMPARE_PERSPECTIVES` |

The SQL interface, structural execution engine, and physical storage layer remain distinct. A SQL-callable operator need not be implemented entirely in SQL. Data-local execution must be demonstrated by execution plans and measured resource use, not inferred from interface syntax.

A market-specific trigger evaluator or a geological evidence adapter may remain outside the core vocabulary until recurring structural semantics justify abstraction. No database engine or distributed framework is selected here.

## 6. MORR and structural computing

Map–Organize–Reduce–Residual (MORR) offers a candidate organization of shared computational roles:

- Map preserves semantic fidelity under a registered Perspective.
- Organize establishes useful structural distinctions and scopes.
- Reduce extracts commonality at a declared granularity.
- Residual preserves differences and uncertainties relevant to subsequent computation.

Direct and Grow are downstream roles that use these results. They need not be new primitive operators.

MapReduce provides an engineering analogy for reusable primitives and distributed execution, not a claim that MORR is a replacement or a superior framework. SQL engines, MapReduce-style systems, and other dataflow runtimes may support parts of MORR. Mergeable statistics do not establish mergeability of arbitrary CCCs, differential trees, or independently evolved methods. See EXT-003 and EXT-004.

## 7. Infrastructure admission and promotion

A candidate shared capability should pass explicit gates before promotion:

| Gate | Required evidence |
|---|---|
| Semantic identity | Stable meaning, typed inputs and outputs, versioned applicability |
| Computational correctness | Reference tests, boundary cases, reproducible results |
| Independent reuse | At least two distinct domain adapters using the same contract |
| Structural sufficiency | Relevant distinctions and residuals retained under declared loss |
| Execution integrity | Provenance, completeness, authorization and resource constraints |
| Effectiveness | Target-specific comparisons against appropriate baselines |
| Evolution integrity | Compatibility checks, regression tests and reversible activation where feasible |

These are proposed admission criteria, not completed milestones. A failed gate should yield a documented infrastructure residual. The capability may remain domain-specific, be revised, or be rejected. A shared abstraction is valuable only when it reduces duplication without concealing important differences.

## 8. Reference experiment: one residual contract, two domains

Consider two synthetic applications with a scalar observation and a qualified candidate interval. The RDI example represents a geophysical response index; the MI-SESI example represents a dimensionless event-pattern feature. Neither is real market or geological evidence.

For observed value x and interval [l,u], define a signed nearest-boundary residual: x-l below the interval, x-u above it, and zero inside. Unknown observations produce an undefined residual, not zero. Compatibility is only an interval-level diagnostic.

The following standard-library reference program uses one parameterized SQL query for both domains and checks the same residual contract. It is not an implementation of the full SI-SQL runtime.

```python
import sqlite3

con = sqlite3.connect(':memory:')
con.execute('CREATE TABLE profiles(domain TEXT PRIMARY KEY, lo REAL, hi REAL)')
con.executemany('INSERT INTO profiles VALUES (?,?,?)', [
    ('RDI', 8, 9), ('MI-SESI', 2, 4)
])

def residual(domain, x):
    row = con.execute('SELECT lo, hi FROM profiles WHERE domain=?',
                      (domain,)).fetchone()
    if row is None:
        raise ValueError('unregistered domain')
    lo, hi = row
    if x is None:
        return ('UNRESOLVED', None)
    r = x-lo if x < lo else x-hi if x > hi else 0
    return ('COMPATIBLE' if r == 0 else 'CHALLENGED', r)

cases = [
    ('RDI', None, ('UNRESOLVED', None)),
    ('RDI', 8, ('COMPATIBLE', 0)),
    ('RDI', 1, ('CHALLENGED', -7)),
    ('RDI', 0, ('CHALLENGED', -8)),
    ('MI-SESI', None, ('UNRESOLVED', None)),
    ('MI-SESI', 3, ('COMPATIBLE', 0)),
    ('MI-SESI', 6, ('CHALLENGED', 2)),
    ('MI-SESI', 0, ('CHALLENGED', -2)),
]
for domain, value, expected in cases:
    assert residual(domain, value) == expected
try:
    residual('unregistered', 3)
except ValueError:
    pass
else:
    raise AssertionError('unknown domain accepted')
print('8 residual cases and 1 registry rejection passed')
```

The experiment demonstrates only shared reference semantics and domain-specific parameter binding. It does not establish trading profitability, geological discovery performance, causal validity, or generalized method transfer. The interval profiles are manually supplied, not learned. A production implementation must additionally pin evidence snapshots, metric revisions, observation states, qualification policies, and execution context.

## 9. Temporal and domain-specific boundaries

MI-SESI requires decision-time availability of evidence. Event time, ingestion time, and decision cutoff must be distinguished. A later event cannot be used to construct a feature for an earlier decision unless the experiment explicitly concerns retrospective analysis. Evaluation should use chronological holdouts and account for costs, changing market regimes, and potential subject interference.

RDI requires evidence-specific applicability and acquisition constraints. Spatial support, legal admissibility, instrument reliability, and operational safety cannot be reduced to generic numeric similarity. An observation proposal is not permission to acquire evidence; a solution proposal is not permission to execute an intervention.

The shared infrastructure must expose these differences rather than normalize them away. Neither application may inherit the other's qualification thresholds without target-specific evidence.

## 10. Two coupled learning loops

The application loop learns from observations and outcomes. The method loop learns from actual execution records: task conditions, candidate methods, chosen Calling Path, resource use, outcome, and counterexamples.

Method CCC and Two-Ways CCC may support forward retrieval of suitable methods and inverse discovery of missing preconditions. The resulting candidates require independent qualification. A generated explanation is not an execution trace. A successful application outcome is not necessarily evidence that every step of its method was useful.

Residuals can address external method repositories or Brain Units, enabling controlled imitation and transfer as proposed in EXT-007. Transfer failures become learning evidence. A bounded Self-Model may record demonstrated capabilities and unresolved limitations (EXT-002). None of these mechanisms implies autonomous consciousness or unrestricted self-modification.

## 11. Bottom-up roadmap and stage gates

| Stage | Deliverable | Exit condition |
|---|---|---|
| MVP-0 | Minimal deterministic RDI labs | Reference calculations and evidence traces pass |
| MVP-1 | SI-SQL core contracts and data-local experiment | Shared contracts, bounded execution and authorization separation demonstrated |
| MVP-2 | At least two RDI domain adapters | Same core semantics reused without hidden domain assumptions |
| MVP-3 | Multi-perspective active observation | Cost-aware selection and independent evaluation |
| MVP-4 | Incremental CCC and method growth | Counterexample retention, qualification, regression and rollback |
| Cross-project relay | MI-SESI/RDI contract comparison | Independent implementations or adapters expose common and divergent semantics |
| SIDC candidate | Qualified shared infrastructure extraction | Reuse, cost, structural sufficiency and governance gates satisfied |

MVP-0 through MVP-2 remain the basic RDI acceptance scope; later stages are advanced research. The cross-project relay may begin early with contract comparison but must not claim infrastructure maturity before evidence is available. This roadmap does not require a separate SIDC repository now.

## 12. Evaluation design

Compare domain-specific implementations, shared operators, shared Calling Paths, and qualified adaptive methods under equivalent evidence and resource constraints. Use held-out data and independent domain evaluation. Report correctness, task effectiveness, adaptation effort, execution cost, residual retention, and regression separately.

For data locality, measure bytes transferred, query latency, compute time and memory with equivalent output semantics. Row-count reduction alone is not a network or scalability result. For distributed execution, test duplicate delivery, missing partitions, incompatible versions and incomplete evidence. For method transfer, compare target-only learning with source-assisted learning under matched budgets. Report negative transfer and abstention, not only successful cases.

## 13. Testable hypotheses

| ID | Hypothesis | Baseline and falsification condition |
|---|---|---|
| H-SIDC-01 | Shared operator contracts reduce duplicated implementation effort | Compare independent domain implementations; reject if adaptation and maintenance effort do not improve at equal correctness |
| H-SIDC-02 | Explicit structural roles improve Calling Path reuse | Compare name-based reuse; reject if valid target executions do not improve |
| H-SIDC-03 | Local CCC and preserved residuals improve relevant distinction retention | Compare global summaries at matched cost; reject if held-out distinction or residual recall does not improve |
| H-SIDC-04 | Data-local execution reduces transfer cost | Compare client-side computation with equivalent results; reject if measured transfer savings are absent or unacceptable costs arise |
| H-SIDC-05 | Qualified method transfer reduces target learning cost | Compare target-only learning under matched budgets; reject if target effectiveness or adaptation cost fails to improve |
| H-SIDC-06 | Versioned evolution protects established capabilities | Compare uncontrolled replacement; reject if regression and recovery outcomes do not improve |

These are proposed experiments. No empirical effect sizes or statistical significance are asserted.

## 14. Open residuals and relay opportunities

- What is the smallest stable vocabulary that supports both application families without semantic overloading?
- Which temporal and spatial structures require distinct organization primitives?
- What task-dependent information must survive reduction and distributed merging?
- How can cross-perspective bridges preserve evidence identity and avoid double counting?
- When should an infrastructure residual lead to a new operator rather than a new Calling Path or adapter?
- Can method retrieval and active imitation improve target learning under matched budgets?
- How should independent evolution across Brain Units be aligned without forcing premature convergence?

Relay contributors may implement a single operator, reproduce a counterexample, supply a domain adapter, benchmark a data-local execution plan, or propose a versioned method contract. Contributions should include reproducible evidence, known limitations, and the exact semantic scope of the claim.

## 15. Research relationships

Within RDI, consult [RDI-014](../papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md), [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md), and [EX-009](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md).

The broader research lineage includes MI-SESI, DGML-IFL, MET, IBMT, GRMI, LMSI, MSCWEA, MES-SI and CDE. These relationships identify conceptual dependencies and relay opportunities, not independently validated interoperability. Cross-repository versions and citations should be pinned during release review.

## 16. Conclusion

The two application projects provide complementary opportunities to discover reusable structural computation. Their differences are as important as their commonalities: they expose the boundaries of any proposed generalization.

SIDC should grow through a sequence of application evidence, shared contracts, cross-domain reuse, counterexamples, qualified abstraction, and controlled evolution. It should preserve the ability to retain distinct structures and domain-specific methods when unification is not justified.

**Build applications first; discover common computational roles through evidence; qualify abstractions before promoting them; let reusable infrastructure grow from demonstrated structural intelligence.**
