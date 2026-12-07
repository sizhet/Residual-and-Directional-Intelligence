# EXT-003 — Map–Organize–Reduce–Residual Computing

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Research extension; proposed computing abstraction, not a validated distributed runtime.

![MapReduce and SI computing primitives](../figures/Fig-010-MapReduce-and-SI-Computing-Primitives.png)

## 1. Motivation

MapReduce illustrates how a small vocabulary of reusable computing operations can support many applications while allowing execution to be organized near data. RDI asks whether a similarly economical vocabulary can support structural discovery, historical experience organization, residual discovery, and directional guidance.

The proposed Map–Organize–Reduce–Residual (MORR) abstraction is an investigation into this question. It is not a claim that MapReduce lacks structural computing capabilities, that four operators are universally sufficient, or that MORR is faster than existing data-processing systems. MapReduce, relational engines, and other execution frameworks may themselves implement portions of MORR.

The immediate objective is to identify reusable logical contracts through RDI experiments. A future Structural Intelligence Data Computing (SIDC) infrastructure should emerge bottom-up from qualified reuse across RDI, MI-SESI, and other applications rather than from premature generalization.

## 2. Four logical computing roles

| Role | Input | Output | Principal obligation |
|---|---|---|---|
| Map | Evidence and observation revisions | Perspective-specific metric points | Preserve semantic identity, missing states and lineage |
| Organize | Metric points and organization policy | Versioned tree, nodes, links and candidate scopes | Preserve distinctions relevant to the task |
| Reduce | A specified structural scope | CCC and supporting statistics | Declare aggregation semantics and information loss |
| Residual | Observation, CCC and comparison contract | Typed residual objects | Preserve discrepancies, uncertainty and candidate attribution |

These are logical roles rather than four mandatory physical stages. An implementation may fuse operations, reuse existing structures, or iterate over selected scopes. Map may be incremental; Organize and Reduce may alternate recursively; Residual may trigger another Map or Organize operation. The roles do not imply a global synchronization barrier.

## 3. Map: semantic mapping before numerical computation

Let E denote an evidence snapshot and p a registered Perspective revision. A mapping M_p produces metric point revisions:

`X_p = M_p(E)`.

Each point carries its observation reference, feature identities, metric revision, missing-state mask, and provenance. Normalization parameters are fitted on eligible historical data and pinned to the revision. An unknown value is not zero, an observed absence is not necessarily missing, and an inapplicable feature is excluded only under the declared policy.

Mapping may include SQL projection, joins, feature extraction, or domain-specific transformations. It need not be a one-record-to-one-record operation. Where a mapping combines evidence, shared dependencies must remain traceable.

## 4. Organize: structural scope as a computing object

`T = O(X_p, organization_policy)`

Organize produces a versioned structural organization, such as a differential tree. Its nodes define scopes for local computation; links record relationships or distinctions under a declared policy. A root, subtree and terminal node may each support different CCC computations.

Organization is not synonymous with the shuffle or grouping stage of MapReduce. Grouping by keys can implement a particular organization, but structural organization may additionally require recursive partitioning, distance evaluation, overlapping candidate scopes, or cross-perspective relationships.

An initial MVP may use a fixed, historical-only partition. Learned splits and multi-plane organization are subsequent research directions. Partition completeness, overlap, and membership rules must be explicit. A search optimization must not silently exclude valid candidates without a justified bound.

## 5. Reduce: commonality with declared loss

`C_s = R(X_p restricted to scope s, ccc_policy)`

A CCC is a policy-defined structural commonality object, not necessarily a centroid. A reference profile may contain count, feature sums, ranges, membership references, and conditional applicability information. More advanced profiles may include relationships, sequences, or rule structures.

Reduction is useful because many observations can be represented at an appropriate granularity. It is also potentially lossy. A global mean can conceal separated regimes; marginal ranges can conceal correlations; an aggregate may obscure minority evidence.

A reduction contract should declare retained statistics, omitted distinctions, eligible population, feature support, and the procedure for retrieving underlying evidence. Reduction must not silently replace raw evidence with an inferred value.

## 6. Residual: differences as first-class computing resources

`r = Delta(q, C_s, comparison_policy)`

Residual is a typed comparison result, not simply the arithmetic subtraction of two vectors. SPEC-005 defines MISSING, DEVIATION, CONTRADICTION, SEQUENCE, COVERAGE and NOVELTY. A residual may have several types and unresolved attribution.

For a known scalar x and a reference interval [l,u], one illustrative signed residual is x-l if x is below l, x-u if x is above u, and zero otherwise. For an unknown observation, the numerical residual is undefined; a missing or coverage residual may still be produced.

Residuals must retain the compared scope, evidence references, policy revision and uncertainty. A large residual is not automatically important, and a zero interval residual is not proof of full structural compatibility. Residuals can be organized and reduced in their own right, provided the original distinctions remain retrievable.

## 7. Relationship to MapReduce and relational computing

| Concern | MapReduce | Proposed MORR |
|---|---|---|
| Mapping | Emit intermediate key/value pairs | Produce semantically qualified observations or other structural objects |
| Organization | Framework grouping by intermediate key; additional logic possible | Explicit structural scopes and relationships |
| Reduction | User-defined computation per grouped key | Policy-defined commonality and declared loss |
| Residual | Can be implemented by application logic or additional jobs | Explicit output contract for structural discrepancies |
| Execution | Established distributed programming model | Logical abstraction; physical execution remains open |

The analogy concerns economy of primitives, reuse and data locality, not equivalence of semantics. SQL engines already support grouping, aggregation, recursive queries and user-defined functions. MORR should exploit these capabilities rather than reproduce them unnecessarily.

## 8. A minimal numerical experiment

Use the historical fixture from EX-001:

| ID | A | B | C |
|---|---:|---:|---:|
| h1 | 2 | 3 | 8 |
| h2 | 2 | 4 | 8 |
| h3 | 3 | 3 | 9 |
| h4 | 8 | 7 | 2 |
| h5 | 9 | 7 | 3 |
| h6 | 8 | 8 | 2 |

Map uses identity encoding under a fixed synthetic perspective. Organize partitions historical points by A < 5. Reduce produces two terminal CCC profiles: L has C range [8,9], R has C range [2,3]. The global C range [2,9] admits C=5 even though neither terminal range admits it. This is a concrete example of a distinction lost at global reduction granularity.

For q=(2,3,Unknown), masked RMS distance to the L centroid is 1/3, with coverage 2/3. Both terminal scopes are retained for comparison; no unsafe pruning is needed. Forward CCC provides the conditional reference C in [8,9]. Residual discovery reports missing C and incomplete coverage. An authorized observation may reveal C=8 (zero interval residual), C=1 (residual -7), or no usable record (undefined residual). The latter two outcomes must not be replaced by the CCC mean.

A single deviating observation is not sufficient to activate a new branch. EX-010 illustrates a separate evidence accumulation and qualification process.

## 9. Executable reference experiment

The following standard-library Python program uses SQLite for local aggregation. It is a small reference experiment, not an implementation of the complete SI-SQL API.

```python
import sqlite3
from math import sqrt, isclose

rows = [('h1',2,3,8),('h2',2,4,8),('h3',3,3,9),
        ('h4',8,7,2),('h5',9,7,3),('h6',8,8,2)]
db = sqlite3.connect(':memory:')
db.execute('CREATE TABLE experience(id TEXT PRIMARY KEY,a REAL,b REAL,c REAL)')
db.executemany('INSERT INTO experience VALUES (?,?,?,?)', rows)
# Map: identity encoding for this fixed synthetic perspective.
# Organize: fixed historical partition, not a learned tree.
db.execute("CREATE VIEW organized AS SELECT *, CASE WHEN a < 5 THEN 'L' ELSE 'R' END AS scope FROM experience")
# Reduce: local sufficient statistics for this limited CCC profile.
profiles = db.execute('SELECT scope,COUNT(*),AVG(a),AVG(b),AVG(c),MIN(c),MAX(c) FROM organized GROUP BY scope ORDER BY scope').fetchall()
assert len(profiles) == 2
assert [p[1] for p in profiles] == [3,3]
assert [p[5:] for p in profiles] == [(8,9),(2,3)]

def compare(q, p):
    pairs = [(x,y) for x,y in zip(q,p[2:5]) if x is not None]
    return (sqrt(sum((x-y)**2 for x,y in pairs)/len(pairs)) if pairs else None,
            len(pairs)/len(q))

def residual(x, lo, hi):
    if x is None:
        return None
    return x-lo if x < lo else x-hi if x > hi else 0

q = (2,3,None)
ranked = sorted(profiles, key=lambda p: (compare(q,p)[0],p[0]))
assert ranked[0][0] == 'L'
assert isclose(compare(q,ranked[0])[0],1/3)
assert isclose(compare(q,ranked[0])[1],2/3)
assert compare((None,None,None),ranked[0]) == (None,0)
assert [residual(x,8,9) for x in (8,1,None,0)] == [0,-7,None,-8]
lo,hi = db.execute('SELECT MIN(c),MAX(c) FROM experience').fetchone()
assert residual(5,lo,hi) == 0
assert all(residual(5,p[5],p[6]) != 0 for p in profiles)
# Partition aggregation: counts and sums, not unweighted means of means.
parts = [rows[:2], rows[2:]]
merged_n = sum(len(part) for part in parts)
merged_sum = sum(sum(r[3] for r in part) for part in parts)
assert isclose(merged_sum/merged_n,db.execute('SELECT AVG(c) FROM experience').fetchone()[0])
print('MORR reference assertions passed; raw rows:',len(rows),'profiles:',len(profiles))
```

The six raw rows become two aggregate rows in this particular projection. This does not measure network bytes, latency, distributed speedup or total storage cost. Membership and evidence remain in the database.

## 10. SI-SQL realization

| MORR role | Existing candidate SI-SQL operators |
|---|---|
| Map | SI_METRIC_ENCODE, SI_DISTANCE |
| Organize | SI_BUILD_DIFF_TREE, SI_UPDATE_TREE |
| Reduce | SI_CCC |
| Residual | SI_LOCALIZE, SI_INVERSE_CCC, SI_RESIDUAL |
| Cross-cutting | SI_QUALIFY, SI_COMPARE_PERSPECTIVES, SI_EXPLAIN |
| Downstream direction | SI_NEXT_OBSERVATION, SI_NEXT_ACTION |

This is a role mapping, not a replacement for SPEC-008 signatures. Operators may serve several roles. Forward CCC is an explicit mode of SI_CCC. SI_UPDATE_TREE produces a proposal rather than automatically activating it. Direction and execution authorization remain separate.

The SQL interface, SI execution engine and physical storage are distinct layers. A SQL-facing operator may execute inside a database, in an extension, or in an external service. Execution locality must be measured, not inferred from interface syntax.

## 11. Data-local and distributed computation

A useful initial experiment compares raw extraction with local aggregation under the same snapshot and semantics. Record returned rows and bytes, execution time, memory, CPU, evidence drill-down cost and correctness. Include skewed partitions, missing data and small minority regimes.

For disjoint complete partitions, count and sum can be combined by addition; minimum and maximum can be combined by extrema. Means require support counts. Floating-point order may affect reproducibility. Overlapping partitions require deduplication or a justified alternative weighting policy. Missing partitions must be reported as incomplete.

Mergeability of a statistical CCC profile does not establish mergeability of its differential tree, learned split policy, or arbitrary relational CCC. EXT-004 investigates these algebraic and structural conditions separately.

## 12. Direction and growth beyond MORR

MORR can provide a computational substrate for Direct and Grow roles, but these are not additional mandatory core operators. Direct selects candidate observations, actions, relocalization or evolution proposals. Grow accumulates qualified evidence and proposes versioned structural or method changes.

A residual may lead to a new mapping, a finer organization, a different reduction, or a revised comparison method. Feedback may also justify retaining the current structure. CDE governs activation and rollback; the computation of a residual does not authorize an external action.

## 13. Method learning and recursive application

A MORR calling path can itself be an observation object: record the input scope, operator versions, organization policy, aggregation choice, residuals, resource costs and qualified outcomes. Historical calling paths can then be organized and compared to discover reusable methods and their boundaries.

An LLM may propose a candidate path using the SI-SQL vocabulary, but a controller must validate types, scope, budgets and authorization before execution. Proposed paths are not execution evidence. Transfer to another domain requires renewed qualification, as illustrated in EX-009.

Recursive MORR over methods and residuals is a research direction, not a guarantee of convergence. Bound recursion, preserve unresolved residuals and stop when evidence or resources are insufficient.

## 14. Testable hypotheses

| ID | Hypothesis | Baseline and evaluation | Falsification condition |
|---|---|---|---|
| H-MORR-01 | Local CCC retains useful distinctions | Global aggregate; held-out regime discrimination | No improvement at matched cost |
| H-MORR-02 | Explicit residual retention improves follow-up | Same pipeline without retained residuals; discovery yield and cost | No improvement or harmful overhead |
| H-MORR-03 | Data-local reduction lowers transfer cost | Raw extraction; measured bytes and end-to-end latency | No savings under equivalent semantics |
| H-MORR-04 | Shared roles support cross-domain reuse | Domain-specific implementations; adapter effort and correctness | Reuse requires incompatible core semantics |
| H-MORR-05 | Mergeable profiles preserve declared statistics | Centralized aggregation; tolerance and completeness checks | Divergence beyond declared tolerance |
| H-MORR-06 | Residual-driven reorganization preserves useful minority regimes | Frozen and widened profiles; held-out coverage, discrimination and complexity | No benefit after complexity penalty |

These hypotheses are open. The toy program checks arithmetic and a limited loss-of-distinction example; it does not validate the hypotheses at application scale.

## 15. MVP and relay roadmap

MVP-0: reproduce the reference experiment and explicit missing-state semantics. MVP-1: implement the shared SI-SQL contracts and measure local aggregation against raw extraction. MVP-2: test the same contracts in at least two domains with independent adapters and domain qualification. MVP-3: investigate multi-perspective organization and active observation. MVP-4: investigate incremental and distributed structural growth, qualified method transfer and rollback.

Priority relay questions include the minimal sufficient operator vocabulary, organization/reduction scheduling, residual retention cost, distributed tree reconciliation, and whether MORR offers practical advantages over ordinary SQL or existing dataflow pipelines. Negative results should be retained as method evidence.

## 16. Related work and repository navigation

- Dean, J. and Ghemawat, S. (2004). *MapReduce: Simplified Data Processing on Large Clusters*. OSDI. Background reference; not a claim of endorsement or equivalence.
- [RDI-010 — MapReduce and Structural Computing Primitives](../papers/RDI-010-MapReduce-and-Structural-Computing-Primitives.md)
- [RDI-011 — SI-SQL and In-Situ Structural Computing](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md)
- [SPEC-005 — Structural Residual](../specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md)
- [SPEC-008 — SI-SQL Core](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [EX-009 — Cross-Domain Reuse](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)
- [EXT-004 — Distributed CCC](EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md)

**Relay invitation:** Test the abstraction against existing computing frameworks, identify unnecessary roles, propose stronger contracts, and publish reproducible counterexamples. The objective is qualified computing reuse, not preservation of the MORR name.

**Research principle:** Map with semantic fidelity, organize for structural distinction, reduce with declared loss, and preserve residuals as resources for subsequent intelligence.
