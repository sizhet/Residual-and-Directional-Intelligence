# Residual and Directional Intelligence (RDI) — v0.1.0

**From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing**

**Release type:** Initial research and specification release  
**Tag:** `v0.1.0`

## 1. Introducing RDI

Residual and Directional Intelligence (RDI) investigates how historical experience can be structurally organized and computationally reused to address three fundamental questions:

- **What have I missed?** — Discover missing observations, deviations, contradictions, sequence discrepancies, coverage limitations, and potentially novel structures.
- **What should I do next?** — Generate and qualify directions for further observation, action, re-localization, or structural evolution.
- **What should the intelligence system itself learn?** — Identify limitations in its representations, experience structures, methods, and demonstrated capabilities, and propose evidence-qualified improvements.

RDI is a specification-first research program within Structural Intelligence (SI). Its guiding design principle is a small computational skeleton, broad application scope, and open-ended, evidence-qualified growth.

## 2. The Computational Skeleton

```mermaid
flowchart TD
    A[Historical experience and evidence] --> B[Perspective and metric representation]
    B --> C[Differential trees and multi-granularity CCC]
    D[New or partial observation] --> E[Two-phase localization]
    C --> E
    E --> F[Two-Ways CCC and qualification]
    F --> G[Structural residual discovery]
    G --> H[Directional proposals]
    H --> I[Qualification and independent authorization]
    I --> J[Bounded observation or action]
    J --> K[Evidence and feedback]
    K --> E
    K --> L[Candidate experience or method evolution]
    L --> M[Independent validation and CDE governance]
    M -->|Accepted revision| C
```

The diagram represents logical dependencies and feedback paths rather than a mandatory physical execution schedule. A direction may be rejected, deferred, or terminated. A residual does not automatically authorize an action or a structural update.

## 3. Research Highlights

### Historical experience and structural organization

RDI proposes versioned observation and experience objects, explicit missing-state semantics, Perspective-dependent metric representations, differential organization, and multi-granularity CCC structures. CCC is not restricted to a centroid or a conventional statistical summary. The research asks which structural distinctions must survive reduction to support later tasks.

### Partial observations and Two-Ways CCC

Two-phase localization separates candidate discovery from evidence-local structural comparison. Forward CCC supports conditional expectations; inverse CCC supports the discovery of candidate conditions and missing evidence. Neither similarity nor compatibility alone establishes applicability, causation, or qualification.

### Structural residual discovery

Six provisional, potentially overlapping residual categories are introduced: Missing, Deviation, Contradiction, Sequence, Coverage, and Novelty. Residual attribution remains a separate investigation: a discrepancy may originate in the observation, historical experience, representation, or their interaction.

### Directional intelligence

Four direction families are proposed: Observe, Act, Re-localize, and Evolve. Direction generation, qualification, authorization, execution, and feedback remain distinguishable. An observation action may be valuable precisely because it reveals a larger discrepancy rather than immediately resolving one.

### Growing experience and method intelligence

RDI connects residual discovery to candidate structural branching, active imitation, method transfer, and Constrained Delta Evolution (CDE). Proposed changes require validation, provenance, capability-retention checks, and controlled activation. Method learning is distinguished from generating a plausible explanation or repeating a successful call sequence.

## 4. SI-SQL and Structural Computing

RDI introduces a proposed SI-SQL core of thirteen logical operators:

| Function | Operators |
|---|---|
| Representation | `SI_METRIC_ENCODE`, `SI_DISTANCE` |
| Organization | `SI_BUILD_DIFF_TREE`, `SI_UPDATE_TREE` |
| CCC computation | `SI_CCC`, `SI_INVERSE_CCC` |
| Discovery | `SI_LOCALIZE`, `SI_RESIDUAL` |
| Qualification | `SI_QUALIFY` |
| Direction | `SI_NEXT_OBSERVATION`, `SI_NEXT_ACTION` |
| Comparison and explanation | `SI_COMPARE_PERSPECTIVES`, `SI_EXPLAIN` |

These are proposed semantic contracts, not a claim that a complete SQL extension or database engine is already available. SQL interfaces, SI execution engines, and storage are distinct architectural responsibilities.

Inspired by the reusable computational primitives of MapReduce, RDI explores **MORR — Map–Organize–Reduce–Residual**. MORR is a candidate abstraction for structural computation; its roles may be interleaved, fused, or recursively composed. It is not asserted to be a replacement for MapReduce or to provide automatic scalability.

The research also investigates SI-SQL as an **Executable Method Vocabulary** for LLM–SI hybrid intelligence. An LLM can propose typed calling paths, while controlled execution and evidence-based qualification establish what was actually performed and what the method can support.

## 5. A Minimal Illustrative Example

Consider a synthetic historical CCC with a conditional feature range `C in [8, 9]` and a new observation `(A=2, B=3, C=UNKNOWN)`. Under an illustrative equal-weight three-feature representation, observed coverage is two thirds. The unknown feature is not treated as zero.

A qualified direction may request C from an authorized evidence source. Independent simulated outcomes illustrate different residual states:

| Feedback | Signed nearest-boundary residual | Interpretation |
|---|---:|---|
| C = 8 | 0 | Compatible with this interval |
| C = 1 | -7 | Challenges this conditional expectation |
| Acquisition fails | Undefined | Missing evidence remains unresolved |

These are synthetic examples, not empirical findings. Compatibility is conditional on the selected representation and candidate experience. A discrepancy does not automatically establish novelty or justify branching.

## 6. Cross-Domain Research Laboratories

The release is organized around reference laboratories for metric points and CCC, missing observations, residual-to-direction transformation, AI Geometrics mineral exploration, legal evidence, engineering failure analysis, SQL discovery, multi-perspective active observation, cross-domain SI-SQL calling paths, and residual-driven structural growth.

AI Geometrics is a motivating application, not the limit of RDI. Domain adapters must preserve their own evidence semantics, constraints, and qualification policies. The laboratories are research and implementation guides, not validated professional decision systems or evidence of real-world effectiveness.

## 7. Two Complementary Engineering Tracks

**Track A — RDI applications:** implement the minimal observation-to-residual-to-direction loop and evaluate it in independently defined application domains.

**Track B — SI-SQL infrastructure:** implement shared computational contracts, investigate data-local execution, and measure reuse without assuming that an SQL interface guarantees physical locality.

| Stage | Intended milestone | Planned acceptance items |
|---|---|---:|
| MVP-0 | Minimal reference runner | 15 |
| MVP-1 | SI-SQL core and in-situ execution experiment | 9 |
| MVP-2 | Independent cross-domain reuse | 2 |
| MVP-3 | Multi-perspective active intelligence | 4 |
| MVP-4 | Growing structural and method intelligence | 4 |

MVP-0 through MVP-2 define the basic target; MVP-3 and MVP-4 are advanced research. These 34 planned acceptance items are not completed test results. See [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) and the [validation roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 8. From RDI and MI-SESI to SIDC

RDI and Market Informetrics (MI-SESI) are parallel research and engineering projects. RDI emphasizes observation, residual discovery, and directional guidance; MI-SESI emphasizes event sequences, trajectories, triggering, and subject intervention.

Both may contribute independently qualified computing capabilities toward **Structural Intelligence Data Computing (SIDC)**. Shared semantic contracts, computational correctness, structural sufficiency, independent reuse, execution integrity, effectiveness, and evolution integrity are proposed admission considerations for future infrastructure.

SIDC is a bottom-up research direction, not an implemented platform or a prerequisite for the present RDI MVP. No new independent SIDC repository is required by this release.

## 9. Release Asset Inventory

The planned v0.1.0 repository baseline contains 80 files:

| Asset category | Count |
|---|---:|
| Research papers | 14 |
| Computational specifications | 10 |
| Reference laboratories | 10 |
| Research extensions | 8 |
| Research and validation documents | 8 |
| Architecture figures | 14 |
| Root documents, metadata, and implementation/relay entry points | 16 |
| **Total** | **80** |

See [CONTENTS.md](CONTENTS.md) for the complete inventory. Counts describe the planned baseline and should be reconciled with the actual tagged repository before publication.

## 10. Getting Started

- [README.md](README.md) — overall research architecture and motivation.
- [START-HERE.md](START-HERE.md) — guided reading and implementation paths.
- [GLOSSARY.md](GLOSSARY.md) — working terminology and semantic boundaries.
- [FIGURE-INDEX.md](FIGURE-INDEX.md) — architecture illustrations and placement guidance.
- [Core SI-SQL specification](specs/SPEC-008-SI-SQL-API-Core-Specification.md) — logical operator contracts.
- [Minimal metric-point laboratory](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md) — a small computational starting point.
- [Implementation entry point](implementation/README.md) — engineering scope and implementation guidance.

## 11. Evidence Status and Known Limitations

This initial release establishes research propositions, working definitions, candidate interfaces, illustrative laboratories, and a validation program. It does not certify an integrated production system, physical execution locality, domain effectiveness, general method transfer, or autonomous structural evolution.

Important open issues include safe localization with incomplete observations, residual attribution, inverse ambiguity, utility and stopping criteria, sufficient structural reduction, distributed CCC mergeability, perspective alignment, and capability retention during growth.

Consult [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), and [Benchmarks and Evaluation Metrics](research/BENCHMARKS-AND-EVALUATION-METRICS.md). Evidence grades must not be upgraded solely because a specification, diagram, or synthetic example exists.

## 12. Invitation to Research Relay

Independent implementations, counterexamples, negative results, alternative algorithms, domain adaptations, and qualified method-transfer experiments are welcome.

The [Relay Invitation](RELAY-INVITATION.md), [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md), and [relay entry point](relay/README.md) describe candidate research packages and a proposed return contract. Contributions should preserve the existing research water mark, identify the residual addressed, document reproducible evidence, and state what remains unresolved.

See [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) for the longer-term research program.

## 13. Citation and Release Information

- Repository: https://github.com/sizhet/Residual-and-Directional-Intelligence
- Version: `0.1.0`
- Citation metadata: [CITATION.cff](CITATION.cff)
- Version history: [CHANGELOG.md](CHANGELOG.md)
- License: [LICENSE](LICENSE)

Use the DOI assigned to the archived version when available. No DOI or publication date is asserted in advance of the actual release.

---

**Discover what is missing. Qualify what should happen next. Learn what the intelligence system itself needs to become.**
