# EX-006 — Engineering Design and Failure Analysis Lab

**Residual and Directional Intelligence (RDI)** · v0.1.0 · Reference experiment

![Cross-domain RDI applications](../figures/Fig-013-Cross-Domain-RDI-Applications.png)

## 1. Purpose and scope

This lab extends EX-001–EX-005 from partial-observation comparison to inverse engineering diagnosis. It asks what evidence is missing, which diagnostic observation should be acquired next, and what the system should learn from the resulting evidence. A fictional electromechanical drive provides a controlled test environment. All observations, fault labels, costs and reference intervals are synthetic. They are not operating limits, safety thresholds or instructions for servicing real machinery. No live equipment is controlled.

The experiment tests whether a common structural computing contract can retain multiple explanations of a residual and select a discriminating observation without confusing compatibility with causal proof.

## 2. Engineering perspective and evidence schema

Use a fixed perspective P-drive@1 and metric M-drive@1. Four dimensionless indices represent temperature rise T, vibration V, current I and cooling-flow indication F. Higher indices represent larger values of the corresponding feature, not necessarily greater danger. A real adapter would pin units, calibration, load, speed, ambient conditions, sensor location, sampling window and normalization. Here all records share one simulated operating regime. Comparisons outside that regime require requalification.

Each record carries a revision ID, evidence references, observation states, regime and independently assigned synthetic scenario label. The label is not an input feature. UNKNOWN and MISSING are not numeric zero; OBSERVED_ABSENT and NOT_APPLICABLE retain the meanings in SPEC-001. The reference program implements only OBSERVED and UNKNOWN for this lab.

## 3. Historical experience and differential organization

| ID | T | V | I | F | Synthetic scenario |
|---|---:|---:|---:|---:|---|
| n1 | 2 | 2 | 3 | 8 | N: nominal |
| n2 | 3 | 2 | 3 | 9 | N |
| n3 | 2 | 3 | 4 | 8 | N |
| c1 | 8 | 3 | 4 | 2 | C: cooling limitation |
| c2 | 9 | 3 | 4 | 3 | C |
| c3 | 8 | 4 | 5 | 2 | C |
| m1 | 8 | 3 | 8 | 8 | M: mechanical loading |
| m2 | 9 | 3 | 9 | 9 | M |
| m3 | 8 | 4 | 8 | 8 | M |

A fixed differential tree splits T at 5, then I at 6 within the high-T subtree. This is a reference partition, not a learned diagnostic rule. Each node retains membership, feature ranges, means, support and source revision references. Global and intermediate CCCs retain broad commonality; terminal CCCs preserve more specific experience. Labels annotate terminal profiles only after construction. A production implementation must test purity and mixed scenarios rather than assume them.

| CCC | T | V | I | F | Support |
|---|---|---|---|---|---:|
| Global | 2–9 | 2–4 | 3–9 | 2–9 | 9 |
| High-T | 8–9 | 3–4 | 4–9 | 2–9 | 6 |
| N | 2–3 | 2–3 | 3–4 | 8–9 | 3 |
| C | 8–9 | 3–4 | 4–5 | 2–3 | 3 |
| M | 8–9 | 3–4 | 8–9 | 8–9 | 3 |

A CCC is a structural experience object, not merely a centroid. Ranges and means are the deliberately limited profile used here; marginal ranges do not establish joint feasibility.

## 4. Partial observation and two-phase localization

New observation q@1 = (8,3,UNKNOWN,UNKNOWN). Phase 1 locates the high-T subtree. Phase 2 compares both terminal candidates using masked RMS distance to their mean vectors. The reference program also exhaustively compares all terminal profiles as a baseline. No pruning guarantee is inferred from masked distance.

For jointly observed coordinates J, d = sqrt(sum((q_j - mean_j)^2)/|J|). Coverage = |J|/4. Empty J yields undefined distance. Both C and M have T mean 25/3 and V mean 10/3, giving distance 1/3 and coverage 1/2. N has distance sqrt(293/18), approximately 4.0346. The high-T candidate set must retain C and M; a deterministic tie-break for display is not diagnostic evidence.

## 5. Forward and inverse CCC

Forward CCC provides conditional expectations: under the C profile, I is in [4,5] and F in [2,3]; under M, I is in [8,9] and F in [8,9]. These are empirical reference intervals in the synthetic dataset, not physical laws or predictions with calibrated probabilities.

Inverse CCC starts with the observed high T and V and returns both compatible condition families. The missing I and F are discriminating features. The inverse result is a set of hypotheses with supporting and missing evidence, not an algebraic inverse or a causal diagnosis. Other explanations (sensor error, combined faults, changed regime, unseen mechanisms) remain possible.

## 6. Residual objects and attribution

For an observed value x and reference interval [l,u], signed residual is x-l if x<l, x-u if x>u, otherwise zero. For an unknown value the numeric residual is undefined. Missing and coverage residuals are emitted independently of numeric deviations. Residuals are candidate-relative: the same measurement may support one CCC and challenge another.

Example object (illustrative projection of SPEC-005, not a replacement schema):

```json
{"residual_id":"r-q1-I-C","observation_ref":"q@1","ccc_ref":"C@1","perspective_ref":"P-drive@1","metric_ref":"M-drive@1","feature":"I","types":["MISSING","COVERAGE"],"observation_state":"UNKNOWN","reference_interval":[4,5],"signed_residual":null,"coverage":0.5,"attribution":"UNRESOLVED","evidence_refs":["q@1","c1","c2","c3"]}
```

Potential attribution targets are observation acquisition, experience structure, representation, joint causes and unresolved causes. A residual against nominal experience is not automatically evidence for either known fault.

## 7. Direction generation and selection

The two candidate profiles disagree on I and F. Define an illustrative discrimination score D as the number of unordered candidate pairs whose feature intervals are disjoint. For two candidates, D=1 for both I and F. Use a synthetic benefit B=4D and cost K in common arbitrary utility units; rank by B-K only after qualification and budget checks. This is not expected information gain or a probability model.

| Direction | Family | B | K | Score | Qualification |
|---|---|---:|---:|---:|---|
| Retrieve archived I | OBSERVE | 4 | 1 | 3 | eligible in simulation |
| Retrieve archived F | OBSERVE | 4 | 2 | 2 | eligible in simulation |
| Re-localize | RE_LOCALIZE | 2 | 1 | 1 | eligible |
| Investigate profile limitation | EVOLVE | 2 | 2 | 0 | proposal only |
| Change drive settings immediately | ACT | 9 | 1 | 8 | disqualified |

With budget 2, retrieve archived I. With budget 0, no direction is selected. The action is a read-only simulated retrieval, not a command to operate machinery. Qualification, ranking, authorization and execution are distinct. Real engineering actions require appropriate safety procedures and competent review; no score overrides these requirements.

## 8. Feedback branches and design implications

| Independent feedback | Residual against C (I,F) | Residual against M (I,F) | Interpretation |
|---|---|---|---|
| I=4, F unknown | (0, undefined) | (-4, undefined) | C compatible; M challenged |
| I=8, F unknown | (3, undefined) | (0, undefined) | M compatible; C challenged |
| I=8, F=2 | (3,0) | (0,-6) | neither profile fully compatible |
| I unavailable | (undefined,undefined) | (undefined,undefined) | ambiguity remains |

The first two branches increase coverage from 1/2 to 3/4. The third reaches full coverage but exposes a structural limitation. Do not force a single label, infer a combined fault as fact, or automatically branch the tree. Propose independent evidence review, regime verification and model investigation. The design team may formulate cooling or load-related simulation hypotheses, but design changes require separate requirements, physical modeling and validation. In particular, an observation action can be valuable even when it increases residual magnitude.

## 9. Executable Python reference implementation

Run with Python 3, standard library only. The program constructs profiles from historical data, performs masked comparison, generates candidate-relative residuals, selects a direction and checks a simulated authorization gate.

```python
from math import sqrt, isclose
from itertools import combinations
H = [(2,2,3,8),(3,2,3,9),(2,3,4,8),
     (8,3,4,2),(9,3,4,3),(8,4,5,2),
     (8,3,8,8),(9,3,9,9),(8,4,8,8)]
def group(x):
    return 'N' if x[0]<5 else ('C' if x[2]<6 else 'M')
def profile(rows):
    cols=list(zip(*rows))
    return [(min(c),max(c),sum(c)/len(c)) for c in cols]
P={g:profile([x for x in H if group(x)==g]) for g in 'NCM'}
def distance(q,p):
    v=[(x-z[2])**2 for x,z in zip(q,p) if x is not None]
    return (sqrt(sum(v)/len(v)) if v else None,len(v)/4)
def residual(q,p):
    return tuple(None if x is None else x-l if x<l else x-u if x>u else 0
                 for x,(l,u,_) in zip(q,p))
q=(8,3,None,None)
assert all(isclose(distance(q,P[g])[0],1/3) for g in 'CM')
assert isclose(distance(q,P['N'])[0],sqrt(293/18))
assert distance(q,P['C'])[1]==.5
assert distance((None,)*4,P['C'])==(None,0)
candidates=['C','M']
def discrimination(j):
    return sum(P[a][j][1]<P[b][j][0] or P[b][j][1]<P[a][j][0]
               for a,b in combinations(candidates,2))
D=[('I',4*discrimination(2),1,True),('F',4*discrimination(3),2,True),
   ('relocalize',2,1,True),('investigate',2,2,True),('change_settings',9,1,False)]
def select(budget):
    eligible=[d for d in D if d[3] and d[2]<=budget and d[1]>d[2]]
    return sorted(eligible,key=lambda d:(-(d[1]-d[2]),d[0]))[0][0] if eligible else None
assert select(2)=='I' and select(0) is None
assert discrimination(2)==discrimination(3)==1
def retrieve(direction,authorized):
    if not authorized or direction!='I': raise PermissionError('not authorized')
    return 4  # simulated archived evidence
try:
    retrieve('I',False)
except PermissionError:
    pass
else:
    raise AssertionError('authorization bypass')
assert retrieve('I',True)==4
for x,rc,rm in [((8,3,4,None),(0,None),(-4,None)),
                ((8,3,8,None),(3,None),(0,None)),
                ((8,3,8,2),(3,0),(0,-6)),
                (q,(None,None),(None,None))]:
    assert residual(x,P['C'])[2:]==rc
    assert residual(x,P['M'])[2:]==rm
    print(x,rc,rm,distance(x,P['C'])[1])
print('Python reference assertions passed')
```

## 10. SQL reference experiment

The following SQLite-compatible query computes terminal CCC profiles and candidate distances in situ. It is an illustrative relational implementation, not the complete SI-SQL API. Squared RMS is returned to avoid relying on optional SQL math extensions.

```sql
WITH h(t,v,i,f) AS (VALUES
 (2,2,3,8),(3,2,3,9),(2,3,4,8),
 (8,3,4,2),(9,3,4,3),(8,4,5,2),
 (8,3,8,8),(9,3,9,9),(8,4,8,8)),
 grouped AS (SELECT *, CASE WHEN t<5 THEN 'N' WHEN i<6 THEN 'C' ELSE 'M' END AS g FROM h),
 ccc AS (SELECT g, COUNT(*) AS support, AVG(t) AS mt, AVG(v) AS mv,
 MIN(i) AS ilo, MAX(i) AS ihi, MIN(f) AS flo, MAX(f) AS fhi FROM grouped GROUP BY g)
SELECT g,support,((8-mt)*(8-mt)+(3-mv)*(3-mv))/2.0 AS rms_squared,
 0.5 AS coverage,ilo,ihi,flo,fhi FROM ccc ORDER BY rms_squared,g;
```

Expected order C, M, N; squared distances 1/9, 1/9, 293/18 respectively. The coverage constant is valid only for this fixed query mask. A general implementation derives it from feature states and eligibility. SQL aggregation does not itself demonstrate distributed mergeability or performance superiority.

## 11. SI-SQL calling path and cross-domain reuse

Use SPEC-008 signatures and ResultEnvelope, with immutable references and pinned execution context. The conceptual calling path is SI_METRIC_ENCODE → SI_BUILD_DIFF_TREE → SI_CCC → SI_LOCALIZE → SI_INVERSE_CCC → SI_RESIDUAL → SI_QUALIFY → SI_NEXT_OBSERVATION / SI_NEXT_ACTION → SI_EXPLAIN. The actual execution trace must record operator revisions, inputs, evidence and outcomes. SI_DISTANCE supports explicit comparisons; SI_UPDATE_TREE is a proposal operation for later qualified evolution; SI_COMPARE_PERSPECTIVES is optional in this fixed-perspective experiment. Authorization and feedback ingestion belong to the independent control plane. These names describe intended integration, not functions implemented by the small scripts.

The same operators serve geological and legal examples. The engineering adapter adds operating-regime compatibility, feature calibration, safety policy and independent fault-label evidence. The reference implementation is a separate lab, not proof of a shared deployed core.

## 12. Residual-driven method learning and design review

Archive the candidate set, missing features, selection policy, actual observation cost, evidence quality, resulting compatibility and unresolved hypotheses. Organize these diagnostic episodes into a new differential tree and CCC family over method contexts. Compare policies on held-out episodes: fixed observation order, cheapest observation, discrimination-based selection and expert-defined baseline. Track acquisition cost, ambiguity reduction, missed hypotheses, incorrect exclusions and unsafe proposal rejection. Use independent scenario labels only for evaluation, not feature leakage. Split by equipment or operating episode in real datasets to avoid leakage across related measurements.

A repeated mixed-profile residual may justify a candidate CCC or revised perspective. CDE proposals must preserve the parent revision, evidence lineage, regression tests and rollback path. Do not activate a new fault family from one synthetic observation. A successful diagnostic method need not imply a successful design intervention.

## 13. Acceptance criteria

| ID | Test | Expected result |
|---|---|---|
| E01 | Partition nine records | Three terminal groups, three members each |
| E02 | Aggregate profiles | Ranges match section 3 |
| E03 | Partial localization | Both C and M retained |
| E04 | Masked distance | C and M each 1/3 |
| E05 | Empty mask | Undefined distance, zero coverage |
| E06 | Inverse candidates | Both condition families represented |
| E07 | Unknown I | Undefined numeric residual |
| E08 | Discrimination | I and F each score one pair |
| E09 | Budget two | Retrieve I |
| E10 | Budget zero | No selected direction |
| E11 | High-score unsafe proposal | Excluded before ranking |
| E12 | Missing authorization | Execution rejected |
| E13 | I=4 or I=8 | Candidate-relative residuals match section 8 |
| E14 | Mixed feedback | Neither profile fully compatible; no automatic activation |
| E15 | SQL parity | Same terminal ranges, squared distances and coverage |
| E16 | Full provenance and replay | Pinned evidence, policy, trace and revisions recoverable |

The reference scripts cover numerical and limited simulated-control checks. Full schema conformance, provenance, real safety governance, cross-domain integration and physical validation remain future acceptance work.

## 14. Research boundaries and related files

This lab uses a fixed synthetic partition, equal-weight masked RMS, interval profiles, deterministic discrimination and arbitrary costs. It does not establish causal fault identification, physical safety, calibrated uncertainty, or industrial effectiveness. Future work should examine multi-fault combinations, time-series residuals, correlated sensors, changing loads, model-based constraints, simulation-to-real transfer and independent validation. A real deployment requires appropriate engineering review and safety governance.

Related: [EX-003](EX-003-Residual-to-Direction-Transformation-Lab.md), [EX-004](EX-004-AI-Geometrics-Mineral-Exploration-Lab.md), [EX-005](EX-005-Legal-Evidence-and-Case-Analysis-Lab.md), [SPEC-007](../specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-010](../specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md). Figure reference is planned for repository assembly.
