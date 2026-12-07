# EXT-004 — Distributed CCC and Mergeable Structural Computation

**Project:** Residual and Directional Intelligence (RDI)  
**Version:** v0.1.0  
**Status:** Research extension; reference experiment, not a distributed runtime specification

![MORR computing roles](../figures/Fig-010-MapReduce-and-SI-Computing-Primitives.png)

## 1. Motivation

MORR (Map–Organize–Reduce–Residual) proposes reusable logical roles for structural computing. Its scalability depends partly on whether computations can be performed near historical evidence and combined without destroying distinctions needed for subsequent localization, qualification, direction selection and growth.

This extension asks whether CCC computations can be decomposed into local computations and qualified merges. It does not assume that a CCC is a centroid, that every CCC admits a finite sufficient statistic, or that a differential tree can be reconstructed from partition summaries. The goal is to identify precisely which information is preserved by each merge contract and which residuals require further access to evidence.

## 2. Four levels of mergeability

| Level | Object | Required guarantee |
|---|---|---|
| Statistical | Counts, sums, extrema, moments | Equivalence to a declared centralized statistic |
| Structural | CCC scopes, nodes, links, partitions | Semantic alignment and preservation of required distinctions |
| Residual | Residual records and evidence dependencies | No unsupported cancellation, duplication or completeness claim |
| Evolutionary | Candidate structure and method revisions | Independent qualification, conflict handling and reversible activation |

A guarantee at one level does not establish a guarantee at the next. In particular, an exact merged mean does not establish an exact merged CCC in the general SI sense.

## 3. Formal statistical merge contract

Let E be a finite collection of uniquely identified observation revisions in a pinned snapshot. Let E_i be disjoint partitions whose union is E. For a declared profile S and compatible merge operator ⊕, the target property is:

`S(E) = S(E_1) ⊕ ... ⊕ S(E_k)`.

For order-independent reduction, ⊕ should be associative and commutative on valid compatible summaries, with an identity for an empty partition. These properties concern the mathematical representation; floating-point arithmetic may introduce order-dependent rounding. Declare a numerical tolerance or use exact arithmetic where required.

For each numeric feature j, retain `(n_j, s_j, lo_j, hi_j)` over comparable observed values. Merge counts and sums by addition, minima by minimum and maxima by maximum. Empty extrema are undefined, not zero. The mean is `s_j/n_j` when `n_j > 0`. An optional second moment or stable centered-moment state supports variance; it must have its own merge and precision contract.

Missing, unknown, observed absence and not applicable are distinct states under SPEC-001. A domain adapter must explicitly define whether observed absence has a comparable numeric representation. Retain state counts and eligible denominators separately. Marginal feature counts cannot reconstruct arbitrary joint missingness or covariance. Pairwise statistics require pair-specific comparable counts and sums.

## 4. Unequal partition sizes and the mean-of-means error

For partition P containing C values 8, 8, 9, 2 and partition Q containing 2, 3:

| Partition | Count | Sum | Mean | Range |
|---|---:|---:|---:|---|
| P | 4 | 27 | 6.75 | [2,9] |
| Q | 2 | 5 | 2.5 | [2,3] |
| Merged | 6 | 32 | 5.333333 | [2,9] |

The unweighted average of partition means is 4.625, which is incorrect. Count-weighted aggregation is exact for this fixture. Nevertheless, the merged range [2,9] conceals the distinction between local ranges [2,3] and [8,9]. Exact statistical aggregation is therefore not sufficient for structural equivalence.

## 5. Scope-aware CCC merging

A merge request MUST identify the snapshot, Perspective revision, metric revision, feature semantics, normalization, CCC profile, scope definition and partition coverage. Only summaries with compatible contracts may be combined directly. A versioned bridge may enable conversion when its information requirements and loss are explicit; otherwise re-encode the source evidence or reject the merge.

A stable semantic scope is not merely a locally assigned cluster label. Two partitions may use the same label for different populations or different labels for equivalent populations. In the MVP, a fixed split A < 5 defines scope L and A >= 5 defines R across partitions. This permits exact aggregation of the declared statistics per scope. It does not establish a distributed algorithm for discovering that split.

For independently discovered scopes, candidate alignment should consider membership overlap, semantic constraints, cross-scope distances, provenance and residual evidence. Merge, retain separately, split, re-localize and defer are all valid outcomes. A high similarity score is not a sufficient merge authorization.

## 6. Why differential trees are harder

Consider two partitions containing C values {2,8} and {3,9}. Each local tree might split at its own midpoint, or might remain unsplit under a minimum support rule. Neither local tree topology alone determines the centralized tree. Even identical counts, sums and extrema can describe distinct populations: {2,2,9,9} and {2,5,6,9} both have count 4, sum 22 and range [2,9]. Their internal distributions differ.

Three candidate implementation strategies are:

- Shared partition rules: aggregate into a versioned, globally declared tree topology.
- Federated candidate trees: preserve local trees, align scopes through explicit bridges and query them without forcing a single tree.
- Residual-driven reconstruction: request targeted evidence or richer summaries where local trees cannot support a qualified global decision.

The first strategy is the MVP reference. The latter two are research directions. Exact centralized reconstruction requires a separately established algorithm and sufficient information.

## 7. Residual preservation and cross-partition discovery

A residual is relative to an observation, scope, Perspective and comparison contract. Signed residuals from different objects must not be added and interpreted as absence of disagreement. For example, C=5 yields +2 against [2,3] and -3 against [8,9]; these are separate candidate-relative challenges, not a single residual of -1.

A local residual can disappear when a global range widens. Conversely, a cross-partition contradiction or sequence violation may be invisible to every local worker. Preserve candidate references, evidence identifiers, residual types, missingness, severity, attribution uncertainty and qualification status. Use targeted cross-partition joins or evidence retrieval when required.

A residual summary may retain counts, maximum absolute deviation, representative examples and protected rare-pattern references. Any bounded summary must declare truncation and its selection policy. No residual summary should be represented as a lossless substitute for the underlying evidence unless that property has been established.

## 8. Distributed execution and completeness

A coordinator pins a snapshot and expected partition manifest, dispatches compatible computations, checks returned identities and merges accepted results. Retries must be deduplicated. Addition is not idempotent: merging the same count twice doubles it. Disjointness must be guaranteed by the partition contract or verified through appropriate evidence identity mechanisms; a unique partition name alone is insufficient.

Missing partitions produce PARTIAL completeness, not an empty complete result. Failed, unauthorized and incompatible computations must remain distinguishable. A partial summary can support explicitly bounded conclusions but cannot establish global absence. A late result from a different snapshot cannot silently enter the active reduction.

A proposed summary envelope includes:

```json
{
  "snapshot_ref": "snapshot@1",
  "perspective_ref": "P@1",
  "metric_ref": "M@1",
  "profile_ref": "range-count-sum@1",
  "scope_ref": "L@1",
  "partition_ref": "partition-P@1",
  "execution_ref": "execution-P@1",
  "feature": "C",
  "observed_count": 3,
  "sum": 25,
  "minimum": 8,
  "maximum": 9,
  "completeness": "COMPLETE"
}
```

This is an illustrative projection, not a replacement for SPEC-008 or SPEC-009 envelopes. Local completeness does not establish global completeness. Provenance digests can support integrity checks but do not prove truth or independent evidence.

## 9. Data-local SI-SQL implementation

Use existing SI-SQL contracts rather than introducing a mandatory new operator. SI_METRIC_ENCODE pins representation; SI_BUILD_DIFF_TREE defines organization; SI_CCC computes scope-specific profiles; SI_LOCALIZE and SI_RESIDUAL discover candidate-relative differences; SI_QUALIFY validates proposed merges; SI_UPDATE_TREE proposes structural changes; SI_EXPLAIN exposes evidence and loss boundaries.

A physical implementation may push aggregation into SQL workers, combine summaries in a coordinator, and request drill-down only when needed. A logical SQL interface does not guarantee physical data locality. Measure actual bytes, query plans, network transfers, worker CPU, latency and retained state. Compare against centralized and ordinary distributed SQL baselines under identical semantics.

## 10. Executable reference experiment

The following standard-library Python and SQLite program uses the EX-001 fixture. It tests exact integer statistics, fixed-scope aggregation, empty partitions, duplicate delivery and incomplete manifests. It simulates partitions in one process; it is not a networked execution engine.

```python
from dataclasses import dataclass
from fractions import Fraction
import sqlite3

rows = [("h1",2,3,8),("h2",2,4,8),("h3",3,3,9),
        ("h4",8,7,2),("h5",9,7,3),("h6",8,8,2)]
parts = {"P": rows[:4], "Q": rows[4:]}

@dataclass(frozen=True)
class Stats:
    n: int = 0
    total: int = 0
    lo: int | None = None
    hi: int | None = None

    def merge(self, other):
        lows = [x for x in (self.lo, other.lo) if x is not None]
        highs = [x for x in (self.hi, other.hi) if x is not None]
        return Stats(self.n + other.n, self.total + other.total,
                     min(lows) if lows else None,
                     max(highs) if highs else None)

    @property
    def mean(self):
        return Fraction(self.total, self.n) if self.n else None

def summarize(values):
    values = [v for v in values if v is not None]
    return Stats(len(values), sum(values), min(values) if values else None,
                 max(values) if values else None)

def scope(row):
    return "L" if row[1] < 5 else "R"

def residual(x, s):
    if x is None or not s.n:
        return None
    return x-s.lo if x < s.lo else x-s.hi if x > s.hi else 0

p, q = (summarize(r[3] for r in parts[k]) for k in ("P","Q"))
central = summarize(r[3] for r in rows)
assert p.merge(q) == central == Stats(6,32,2,9)
assert central.mean == Fraction(16,3)
assert (p.mean+q.mean)/2 == Fraction(37,8)
assert p.merge(q) == q.merge(p)
assert p.merge(q).merge(Stats()) == p.merge(q.merge(Stats()))
assert Stats().merge(p) == p
assert summarize([None,0]) == Stats(1,0,0,0)

local = {}
for k in ("L","R"):
    s = Stats()
    for partition in parts.values():
        s = s.merge(summarize(r[3] for r in partition if scope(r)==k))
    local[k] = s
    assert s == summarize(r[3] for r in rows if scope(r)==k)
assert local == {"L":Stats(3,25,8,9), "R":Stats(3,7,2,3)}
assert [residual(5,s) for s in (central,local["L"],local["R"])] == [0,-3,2]
assert residual(None,central) is None
assert summarize([2,2,9,9]) == summarize([2,5,6,9])

# Pinned fixture: coordinator accepts only the expected immutable payloads.
expected = {"P":p,"Q":q}
def collect(deliveries):
    accepted = {}
    for key, snapshot, summary in deliveries:
        if snapshot != "snapshot@1" or key not in expected:
            raise ValueError("incompatible delivery")
        if summary != expected[key]:
            raise ValueError("unexpected payload")
        accepted[key] = summary  # identical retry is idempotent here
    merged = Stats()
    for summary in accepted.values():
        merged = merged.merge(summary)
    return merged, "COMPLETE" if accepted.keys()==expected.keys() else "PARTIAL"
assert collect([("P","snapshot@1",p)]) == (p,"PARTIAL")
assert collect([("P","snapshot@1",p),("P","snapshot@1",p),
                ("Q","snapshot@1",q)]) == (central,"COMPLETE")
try:
    collect([("P","snapshot@2",p)])
except ValueError:
    pass
else:
    raise AssertionError("stale snapshot accepted")

con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE obs(id TEXT PRIMARY KEY, part TEXT, a INT,b INT,c INT)")
con.executemany("INSERT INTO obs VALUES (?,?,?,?,?)",
                [(r[0],k,*r[1:]) for k,rs in parts.items() for r in rs])
query = """
WITH local AS (
 SELECT part, CASE WHEN a<5 THEN 'L' ELSE 'R' END AS scope,
        COUNT(c) AS n, SUM(c) AS total, MIN(c) AS lo, MAX(c) AS hi
 FROM obs GROUP BY part,scope
)
SELECT scope,SUM(n),SUM(total),MIN(lo),MAX(hi)
FROM local GROUP BY scope ORDER BY scope
"""
assert {k:Stats(n,s,l,h) for k,n,s,l,h in con.execute(query)} == local
print("All reference assertions passed.")
print("Global:",central,"mean:",central.mean)
print("Local:",local)
```

The coordinator uses known fixture summaries to check payload identity. A real implementation needs authenticated execution records, partition membership guarantees and persistent retry tracking. SQL NULL handling here illustrates numeric aggregation only; it is not the complete observation-state contract.

## 11. Evolutionary mergeability and CDE

Independent workers may propose new CCC branches, changed Perspectives or improved methods. These are candidate revisions, not automatically active intelligence. A merge proposal must name its base revision, dependencies, affected scopes, validation evidence, conflicts and rollback target. Concurrent incompatible changes require rebase, explicit reconciliation or retention as alternative candidates. Compare merged candidates against frozen and independently evolved baselines on held-out evidence. Activation requires independent authorization and version checks. Rollback restores the active structural reference without deleting the evidence or audit history. External side effects are not necessarily reversible.

## 12. Benchmark design

Compare centralized raw-data computation, partitioned statistics with fixed scopes, federated local trees and residual-triggered drill-down. Vary partition count, imbalance, missingness, skew, rare-pattern frequency, network cost and snapshot churn. Measure statistical error, candidate recall against exhaustive comparison, rare-pattern recall, false compatibility, bytes transferred, latency, memory, qualification cost and recovery from missing partitions. Report resource and accuracy trade-offs separately. A reduction in returned rows alone is not a speedup or network measurement.

## 13. Testable hypotheses

| ID | Hypothesis | Baseline and falsification |
|---|---|---|
| H-DC-01 | Compatible sufficient statistics reproduce centralized profiles | Centralized exact arithmetic; any mismatch beyond declared tolerance refutes the claim for that contract |
| H-DC-02 | Scope-aware summaries preserve more candidate distinctions | Global summary; no improvement in held-out candidate recall at matched budget challenges the hypothesis |
| H-DC-03 | Targeted drill-down reduces transfer cost | Full evidence retrieval; no reduction in measured bytes at matched accuracy challenges the hypothesis |
| H-DC-04 | Rare-pattern retention improves long-tail recall | Frequency-only summary at equal storage; no recall gain challenges the hypothesis |
| H-DC-05 | Explicit completeness and deduplication prevent false global conclusions | Naive reduction under injected retries and missing partitions; undetected errors refute the tested contract |
| H-DC-06 | Qualified evolutionary merges preserve existing capabilities | Unqualified merge and frozen baseline; unacceptable regression or no useful gain challenges the method |

## 14. Research boundaries and roadmap

MVP-1: fixed scopes, exact or tolerance-bounded statistics, pinned manifests and a data-local SQL experiment. MVP-2: reuse the same contracts across two domains. MVP-3: federated candidate alignment and cross-perspective residual discovery. MVP-4: independently growing structures, conflict-aware CDE and method learning. These are proposed milestones, not completed implementation claims.

Open questions include sufficient representations for nonnumeric CCCs, overlapping scopes, nonmergeable statistics, dynamic tree topology, cross-partition sequence residuals, privacy-preserving summaries, numerical stability, and cost-aware choice of summary granularity. A merge can expose a new residual; that residual may itself trigger a better organization or a new merge method. Preserve this feedback as method experience rather than silently modifying the contract.

## 15. Related work and internal dependencies

- Dean and Ghemawat, *MapReduce: Simplified Data Processing on Large Clusters* (OSDI, 2004): distributed map and reduce execution.
- Gray et al., *Data Cube: A Relational Aggregation Operator Generalizing Group-By, Cross-Tab, and Sub-Totals* (Data Mining and Knowledge Discovery, 1997): aggregation classes and multidimensional summaries.
- [EXT-003 — MORR](EXT-003-Map-Organize-Reduce-Residual-Computing.md)
- [SPEC-003 — Differential Tree and CCC](../specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md)
- [SPEC-008 — SI-SQL Core](../specs/SPEC-008-SI-SQL-API-Core-Specification.md)
- [SPEC-009 — Provenance and Execution](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md)
- [EX-009 — Cross-Domain Reuse](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md)
- [EX-010 — CCC Growth](../examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md)

Background references are provided for orientation, not as evidence that MORR or general CCC mergeability has been validated.

## 16. Relay invitation

Contribute a merge contract for a specific CCC profile, a counterexample to a proposed structural merge, a reproducible distributed benchmark, or a qualified method for preserving rare residuals. State what is exact, approximate, lost, unresolved and recoverable. Include the centralized baseline, snapshot semantics, partition policy, evidence dependencies and failure tests.

**Merge what is provably mergeable; preserve what is structurally distinct; retrieve what the summary cannot establish; qualify what is proposed to evolve.**
