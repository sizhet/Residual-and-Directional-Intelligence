# EXT-005 — SI-SQL as an Executable Method Vocabulary

**Residual and Directional Intelligence (RDI) — Research Extension**  
**Version:** v0.1.0 | **Status:** Proposed research framework with a minimal reference experiment

![SI-SQL hybrid architecture](../figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png)

## 1. Abstract

SI-SQL is proposed not only as an interface to structural computation but also as an executable vocabulary through which an intelligence system can express, compose, inspect, transfer, and improve methods. An operator is a word-like computational unit with a declared contract; a Calling Path is a structured composition of such units. The execution of a path produces evidence about its applicability and effectiveness. This evidence can itself become an object of structural computation and method learning.

This extension connects RDI with Language-Mediated Structural Intelligence (LMSI), Dynamic Growing Method Learning and Iterative Localization (DGML-IFL), Imitation-Based Method Transfer (IBMT), and Growing Rule and Method Intelligence (GRMI). It proposes a bounded engineering interpretation of Language Scaling: expanding the repertoire of expressible and qualified executable methods, rather than merely increasing linguistic fluency or vocabulary size. No empirical scaling law is asserted.

## 2. From language to executable method

Natural language can describe a method without making it executable. SQL can express many data operations precisely, but a query alone need not capture the applicability conditions, evidence requirements, branching decisions, or qualification of a method. SI-SQL offers a candidate bridge between these forms.

Three layers must remain distinct:

- **Semantic expression:** the task, intended method, assumptions, and desired outcome.
- **Executable expression:** typed operators, bound inputs, dependencies, branches, and stopping conditions.
- **Qualified method experience:** actual execution evidence, outcomes, counterexamples, costs, and applicability boundaries.

A plausible linguistic description is not an executable contract. A valid executable contract is not evidence of effectiveness. A successful execution is not automatically a transferable method.

## 3. The core vocabulary

The following roles reuse the thirteen operators of SPEC-008. The grouping is explanatory, not a change to their signatures.

| Operator | Method-level meaning |
|---|---|
| `SI_METRIC_ENCODE` | Express an observation under a registered perspective and metric. |
| `SI_DISTANCE` | Compare compatible representations with coverage diagnostics. |
| `SI_BUILD_DIFF_TREE` | Organize evidence into structural scopes. |
| `SI_UPDATE_TREE` | Propose a versioned organizational delta. |
| `SI_CCC` | Compute scoped commonality or forward expectations under its declared mode. |
| `SI_INVERSE_CCC` | Retrieve candidate conditions or scopes consistent with supplied constraints. |
| `SI_LOCALIZE` | Find candidate structural scopes. |
| `SI_RESIDUAL` | Discover structured differences, omissions, and unresolved comparisons. |
| `SI_QUALIFY` | Evaluate a candidate against explicit evidence and policy. |
| `SI_NEXT_OBSERVATION` | Propose an information-acquisition direction. |
| `SI_NEXT_ACTION` | Propose an action or evolution direction. |
| `SI_COMPARE_PERSPECTIVES` | Compare perspectives through explicit semantic bridges. |
| `SI_EXPLAIN` | Produce an evidence-linked account of results and limitations. |

Authorization, physical execution, registry administration, and activation of revisions remain separate control-plane responsibilities. A vocabulary word cannot confer authority merely by being called.

## 4. Vocabulary entries as governed objects

A candidate MethodVocabularyEntry contains a stable semantic identifier, operator revision, input and output types, preconditions, missing-data semantics, permitted effects, resource bounds, error semantics, provenance obligations, and known counterexamples. Names are not sufficient to establish equivalence. UTN-style identity and versioned contracts should distinguish synonyms, incompatible revisions, and domain-specific meanings.

An entry may have multiple implementations. Substitution is permissible only under a declared equivalence or refinement contract, including numerical tolerances and effects. A faster implementation that silently changes coverage semantics is not an equivalent word.

The vocabulary should retain deprecated and challenged entries for replay and investigation while preventing unauthorized use in new active paths.

## 5. Calling Paths as executable method expressions

A Calling Path is a typed dependency graph rather than a prose chain of thought. Nodes bind operator revisions and arguments; links express data dependencies, control conditions, or qualified alternatives. A bounded loop may revisit localization after new evidence arrives. A path must specify termination, resource budgets, and behavior on incomplete results.

A minimal RDI expression is:

```text
encode -> localize -> forward CCC -> residual -> qualify
    -> if missing evidence and permitted: propose next observation
    -> if deviation: propose verification or re-localization
    -> if unresolved: preserve uncertainty and stop or request evidence
    -> explain
```

This is a logical expression, not a mandatory physical execution order. The runtime may fuse or push down operations when it preserves their observable contracts. The full feedback loop requires a separately authorized observation service and a new observation revision.

## 6. A candidate MethodExpression object

The following JSON is illustrative metadata, not a new normative SI-SQL wire format. References resolve through a registry; the abbreviated nodes do not replace SPEC-008 argument contracts.

```json
{
  "method_ref": "rdi.missing-observation@1",
  "status": "CANDIDATE",
  "input_type": "ObservationRevision",
  "context_refs": ["snapshot", "perspective", "metric", "policy"],
  "nodes": [
    {"id": "encode", "operator": "SI_METRIC_ENCODE", "revision": "1"},
    {"id": "localize", "operator": "SI_LOCALIZE", "revision": "1", "depends_on": ["encode"]},
    {"id": "residual", "operator": "SI_RESIDUAL", "revision": "1", "depends_on": ["localize"]},
    {"id": "direction", "operator": "SI_NEXT_OBSERVATION", "revision": "1", "depends_on": ["residual"], "guard": "qualified_missing_evidence"}
  ],
  "max_steps": 4,
  "effects": "PROPOSAL_ONLY",
  "qualification_evidence": [],
  "unresolved_residuals": []
}
```

The guard is a symbolic reference to a registered predicate, not arbitrary executable text. An actual runtime must resolve all input bindings and qualification dependencies before execution.

## 7. LLM and SI division of labor

The LLM may interpret the task, retrieve vocabulary entries, propose candidate paths, explain alternatives, and suggest new methods. The controller validates types, versions, permissions, budgets, dependencies, and guards. The SI engine performs registered computation; the database executes eligible data-local operations. Independent qualification evaluates the resulting evidence.

LLM-generated SQL must be treated as untrusted input. Use parameter binding, restricted schemas, read-only roles where appropriate, and allowlisted operations. A syntactically valid query may still violate a temporal cutoff, reveal restricted evidence, or answer the wrong question. Neither an LLM proposal nor its narrative explanation substitutes for an actual execution record.

## 8. Language Scaling as a research direction

The proposed scaling object is the repertoire of qualified methods that can be expressed and reused under bounded resources. Increasing vocabulary size may improve expressiveness, but it may also increase ambiguity, search cost, and invalid compositions. Compositional growth is not guaranteed to be useful growth.

Candidate evaluation dimensions include task coverage, valid composition rate, independently qualified method count, transfer success, execution cost, counterexample retention, and the cost of learning a new method. Compare vocabulary expansion against better documentation, stronger retrieval, and additional examples at matched compute budgets.

A small vocabulary with strong contracts may outperform a large vocabulary with weak semantics. The objective is not maximum word count, but useful, governable computational expressiveness.

## 9. Method learning and structural organization

Treat a method execution as a historical experience: task conditions, perspective, path revision, actual operator trace, evidence, resource consumption, outcome, and failure diagnostics. Organize comparable experiences into differential structures and method CCCs.

Forward CCC can propose expected method outcomes under known conditions. Inverse CCC can retrieve candidate methods compatible with desired outcomes and constraints. Residuals can expose missing preconditions, inappropriate granularity, unavailable operators, or poor branch selection. These are candidate explanations, not causal conclusions.

Method representations should preserve both graph topology and node semantics. A bag of operator names loses ordering, dependencies, and guards. Graph similarity alone also does not establish method equivalence. Use explicit alignment and evidence-linked comparison.

## 10. Active imitation and cross-domain transfer

A source method may be retrieved, mapped through a domain bridge, and proposed for a target task. Transfer the computational contract and the method structure, not the source domain's thresholds or evidence qualification rules by default.

For example, a mineral exploration path that detects a missing geophysical measurement may inspire an engineering path that requests a missing current measurement. Both may share encoding, localization, residual discovery, and observation proposal. Their feature semantics, acquisition costs, safety constraints, and success criteria remain distinct.

The target method begins as a candidate. Evaluate it against target-domain baselines and independent evidence. Preserve failed transfers as method residuals. A negative result may indicate a missing bridge rather than a universally ineffective method.

## 11. Minimal executable reference experiment

The following standard-library Python experiment uses SQLite to demonstrate a tiny shared method vocabulary and typed-by-contract dispatch across two synthetic domains. It is an illustrative subset, not an implementation of the thirteen normative operators. A fixed scope stands in for localization; interval compatibility stands in for one narrow residual calculation. No real observation is acquired.

```python
import sqlite3

con = sqlite3.connect(':memory:')
con.execute('CREATE TABLE evidence(domain TEXT, c INTEGER)')
con.executemany('INSERT INTO evidence VALUES (?, ?)',
                [('geo', 8), ('geo', 9), ('eng', 3), ('eng', 4)])
DOMAINS = {'geo': 'geophysical_record', 'eng': 'current_record'}

def profile(ctx, state):
    lo, hi = con.execute(
        'SELECT MIN(c), MAX(c) FROM evidence WHERE domain=?',
        (ctx['domain'],)).fetchone()
    if lo is None:
        raise ValueError('empty scope')
    return {'range': (lo, hi)}

def residual(ctx, state):
    x = ctx['value']
    lo, hi = state['range']
    if x is None:
        return {'kind': 'MISSING', 'delta': None}
    d = x-lo if x < lo else x-hi if x > hi else 0
    return {'kind': 'DEVIATION' if d else 'COMPATIBLE', 'delta': d}

def direction(ctx, state):
    k = state['kind']
    if k == 'MISSING':
        proposal = ('OBSERVE', DOMAINS[ctx['domain']])
    elif k == 'DEVIATION':
        proposal = ('OBSERVE', 'independent_verification')
    else:
        proposal = ('STOP', 'no_interval_residual')
    return {'proposal': proposal, 'authorized': False}

REGISTRY = {'profile@1': profile, 'residual@1': residual,
            'direction@1': direction}
PATH = ('profile@1', 'residual@1', 'direction@1')

def run(domain, value, path=PATH, budget=3):
    if domain not in DOMAINS or type(budget) is not int or budget < 0:
        raise ValueError('invalid context')
    if value is not None and type(value) is not int:
        raise ValueError('invalid observation')
    if tuple(path) != PATH or any(op not in REGISTRY for op in path):
        raise ValueError('unregistered path or dependency order')
    if len(path) > budget:
        raise ValueError('budget exceeded')
    ctx = {'domain': domain, 'value': value}
    state, trace = {}, []
    for op in path:
        state.update(REGISTRY[op](ctx, state))
        trace.append(op)
    return state, tuple(trace)

for domain, compatible in [('geo', 8), ('eng', 3)]:
    missing, trace = run(domain, None)
    assert missing['kind'] == 'MISSING' and missing['delta'] is None
    assert missing['proposal'] == ('OBSERVE', DOMAINS[domain])
    assert trace == PATH and not missing['authorized']
    assert run(domain, compatible)[0]['kind'] == 'COMPATIBLE'
    assert run(domain, 0)[0]['kind'] == 'DEVIATION'
assert run('geo', 0)[0]['delta'] == -8
assert run('eng', 0)[0]['delta'] == -3
for args in [('unknown', None), ('geo', '8'),
             ('geo', None, ('profile@2',)),
             ('geo', None, PATH[::-1]), ('geo', None, PATH, 2)]:
    try:
        run(*args)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid request accepted')
print('Reference assertions passed: reuse, isolation, missing/zero, versions, order, budget, proposal-only.')
```

The experiment demonstrates identical dispatch structure with different domain profiles and acquisition targets. It deliberately uses an exact path allowlist rather than a general graph compiler. The trace records completed operator calls only; it is not a production provenance record. The toy budget counts steps rather than actual computational cost.

## 12. Residual-driven vocabulary growth

When a task cannot be expressed adequately, preserve the failed expression and investigate whether the deficit lies in operator availability, representation, composition, evidence, or qualification. A new operator is only one possible remedy; a new composition, perspective, adapter, or improved documentation may suffice.

Propose new vocabulary entries with contracts and counterexamples. Compare them with existing compositions, test backward compatibility, and activate only through authorized versioned evolution. CDE rollback restores the prior active registry without erasing the evidence of the attempted change. External effects are not necessarily reversible.

## 13. Relationship to MORR and future SIDC

MORR provides high-level computational roles; SI-SQL supplies candidate executable words; Calling Paths express methods using those words. RDI and MI-SESI offer distinct application settings in which shared contracts can be tested. The future SIDC infrastructure should emerge from demonstrated reuse rather than premature generalization.

Data-local execution, distributed mergeability, and method portability are separate properties. A portable expression may have different physical execution plans, and a mergeable summary may still be insufficient for the task.

## 14. Testable hypotheses

| ID | Hypothesis | Baseline and falsification condition |
|---|---|---|
| H-EV-01 | Typed vocabulary improves valid method generation. | Compare with free-form SQL generation at matched budgets; reject if validity does not improve. |
| H-EV-02 | Explicit path contracts reduce execution failures. | Compare with unvalidated compositions; reject if failure rate is not reduced without unacceptable task loss. |
| H-EV-03 | Qualified path reuse reduces target learning cost. | Compare with target-only learning; reject if equal-quality outcomes require no less evidence or compute. |
| H-EV-04 | Structural method organization improves retrieval. | Compare with flat text retrieval; reject if held-out method selection does not improve. |
| H-EV-05 | Residual-driven vocabulary growth improves useful coverage. | Compare with fixed vocabulary and indiscriminate expansion; reject if qualified task coverage fails to improve at matched cost. |
| H-EV-06 | Explicit provenance improves failure diagnosis. | Compare with narrative-only logs; reject if independently assessed diagnosis accuracy or time does not improve. |

Pre-register task splits, budgets, effect sizes, and acceptable regression limits. Use independent held-out tasks, report uncertainty, and distinguish execution validity from domain effectiveness.

## 15. MVP and open residuals

MVP-0: execute a fixed vocabulary subset and preserve actual traces. MVP-1: implement shared SPEC-008 contracts and test data-local execution. MVP-2: reuse qualified path structures across at least two domains with separate policies. MVP-3: investigate bounded candidate generation and multi-perspective method selection. MVP-4: investigate versioned vocabulary and method growth with independent qualification.

Open questions include typed graph composition, semantic identity across revisions, equivalence of alternative implementations, method granularity, search explosion, vocabulary redundancy, and evaluation of Language Scaling. No autonomous vocabulary growth or full SI-SQL runtime is demonstrated here.

## 16. Relay invitation and related work

Contributions are invited in typed method languages, SQL compilation, operator registries, graph-based method retrieval, independent qualification, cross-domain transfer benchmarks, and controlled vocabulary evolution. Report negative results and retain counterexamples alongside successful methods.

Internal reading: [RDI-011](../papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md), [RDI-012](../papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md), [SPEC-008](../specs/SPEC-008-SI-SQL-API-Core-Specification.md), [SPEC-009](../specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md), [EX-009](../examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md), and [EXT-003](EXT-003-Map-Organize-Reduce-Residual-Computing.md).

Related research programs: [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). These are research connections, not independent validation of the proposed framework. External links and planned repository figures have not been checked in this drafting pass.

**Research principle:** Make computational words explicit, compose them into executable methods, learn from actual execution evidence, and qualify every proposed expansion of the vocabulary.
