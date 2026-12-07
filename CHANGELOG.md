# Changelog

**Residual and Directional Intelligence (RDI)**  
*From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing*

This document records notable changes to the RDI research program, its specifications, reference laboratories, and implementation roadmap. Research maturity and software implementation maturity are tracked separately.

## [Unreleased]

### Release preparation

- Audit repository completeness, relative links, citation metadata, and terminology consistency.
- Review the fourteen figures against the normative specifications and [FIGURE-INDEX.md](FIGURE-INDEX.md).
- Correct Fig-014 to identify SIDC as **Structural Intelligence Data Computing** and depict RDI and MI-SESI as parallel research programs contributing to candidate shared infrastructure.
- Review Fig-009 through Fig-013 for perspective/plane distinctions, MORR semantics, execution-layer boundaries, qualified evolution, and application terminology.
- Confirm licensing, author metadata, release date, and DOI after publication.

### Planned engineering work

- Establish the minimal reference runner and executable conformance tests.
- Implement the shared SI-SQL contracts and compare centralized and data-local execution.
- Evaluate reuse in at least two independently specified application domains.
- Preserve counterexamples, failed experiments, and unresolved residuals for subsequent research relays.

## [0.1.0] — Initial research and specification release (planned)

**Release status:** prepared research baseline; publication date and DOI pending confirmation. This entry describes the intended release contents, not a certification that every planned asset or implementation has been independently audited.

### Added — Research foundations

Fourteen papers establish the candidate RDI computational framework:

- RDI-001–003: historical experience, metric observation spaces, differential trees, and multi-granularity CCC.
- RDI-004–006: partial observation, two-phase localization, structural residual discovery, and Two-Ways CCC qualification.
- RDI-007–009: directional intelligence, active observation, interactive guidance, and multi-perspective organization.
- RDI-010–012: MapReduce-inspired structural computing primitives, SI-SQL, in-situ computing, and LLM–SI hybrid calling intelligence.
- RDI-013–014: residual-driven experience and method evolution, and the bottom-up research path toward SIDC.

The framework addresses three questions: What have I missed? What should I do next? What should the intelligence system itself learn?

### Added — Computational semantics

- Distinct observation states: OBSERVED, OBSERVED_ABSENT, MISSING, UNKNOWN, and NOT_APPLICABLE.
- Versioned perspectives, metric definitions, historical experience, and structural representations.
- Multi-granularity CCC and candidate localization under partial evidence, with explicit coverage and comparison limitations.
- Six provisional residual types: Missing, Deviation, Contradiction, Sequence, Coverage, and Novelty. Types may overlap; attribution remains a separate question.
- Four direction families: Observe, Act, Re-localize, and Evolve.
- Forward and inverse CCC computations, explicit qualification outcomes, and evidence-preserving feedback.
- Separation of organizational differences, observation residuals, and evolution deltas.
- Independent authorization for external actions and qualified CDE-based structural evolution.

### Added — Specifications

Ten specification documents (SPEC-001–010) define observation and experience schemas, perspective and metric interfaces, differential tree and CCC interfaces, localization, residual objects, directional guidance, Two-Ways CCC qualification, SI-SQL, provenance and execution contracts, and MVP acceptance criteria.

The proposed SI-SQL core contains thirteen operators:

| Operator | Responsibility |
|---|---|
| `SI_METRIC_ENCODE` | Metric representation |
| `SI_DISTANCE` | Distance and comparison coverage |
| `SI_BUILD_DIFF_TREE` | Differential organization |
| `SI_UPDATE_TREE` | Structural update proposal |
| `SI_CCC` | CCC construction and forward computation |
| `SI_INVERSE_CCC` | Inverse candidate conditions |
| `SI_LOCALIZE` | Candidate structural localization |
| `SI_RESIDUAL` | Residual discovery |
| `SI_QUALIFY` | Evidence-based qualification |
| `SI_NEXT_OBSERVATION` | Observation direction proposal |
| `SI_NEXT_ACTION` | Action or evolution direction proposal |
| `SI_COMPARE_PERSPECTIVES` | Cross-perspective comparison |
| `SI_EXPLAIN` | Evidence-linked explanation |

These are proposed logical contracts, not a claim that a production SQL extension exists. The SQL interface, SI execution engine, and storage layer remain distinct. Authorization, activation, and external execution are governed separately.

### Added — Reference laboratories

Ten examples (EX-001–010) cover minimal metric points and CCC, missing observations, residual-to-direction transformation, AI Geometrics, legal evidence, engineering failure analysis, SQL discovery, multi-perspective active observation, cross-domain calling-path reuse, and qualified CCC branching.

The examples use bounded synthetic fixtures and illustrative policies. They are intended to support reproducible reference computations and future tests; they do not establish field effectiveness, legal conclusions, industrial safety, or market performance.

### Added — Extensions

Eight extensions (EXT-001–008) explore functional biomimicry, residual-first self-modeling, Map–Organize–Reduce–Residual (MORR), distributed CCC and mergeability, executable method vocabulary, growing perspectives and SQL views, active imitation and method transfer, and the emergence of SIDC from RDI and MI-SESI.

MORR is a candidate logical computing abstraction. Its roles may interleave or be fused. Distributed mergeability, physical data locality, and performance advantages require independent validation.

### Added — Research governance

Eight research documents establish claims and evidence, a structural claims registry, testable hypotheses, baselines and related work, open questions, open residuals and relay packages, benchmarks, and the MVP validation roadmap.

The release preserves proposed claims separately from demonstrated evidence. Synthetic reference results do not automatically elevate a claim to integrated engineering or domain-effectiveness status. Negative results and counterexamples are eligible research contributions.

### Added — Navigation and visual assets

The planned repository baseline comprises 80 files:

| Asset group | Count |
|---|---:|
| Root documents and metadata | 14 |
| Papers | 14 |
| Specifications | 10 |
| Examples | 10 |
| Extensions | 8 |
| Research documents | 8 |
| Figures | 14 |
| Implementation and relay entry points | 2 |
| **Total** | **80** |

Navigation is provided through [README.md](README.md), [START-HERE.md](START-HERE.md), [CONTENTS.md](CONTENTS.md), [GLOSSARY.md](GLOSSARY.md), and [FIGURE-INDEX.md](FIGURE-INDEX.md). The inventory is a planned release manifest, not an independent filesystem audit.

### Established — Two complementary engineering tracks

- **Track A: RDI applications.** Develop residual discovery, qualified directional guidance, and feedback-driven learning in bounded application laboratories.
- **Track B: SI-SQL infrastructure.** Develop reusable structural computing contracts, executable method vocabulary, and evidence-preserving execution.

The two tracks share a minimal computational skeleton while retaining domain-specific semantics and qualification policies.

### Established — MVP acceptance boundaries

| Stage | Intended scope | Acceptance criteria | Status |
|---|---|---|---|
| MVP-0 | Minimal reference runner | AC01–15 | Planned |
| MVP-1 | Shared SI-SQL core and locality experiment | AC16–24 | Planned |
| MVP-2 | Cross-domain reuse | AC25–26 | Planned |
| MVP-3 | Multi-perspective active intelligence | AC27–30 | Advanced research |
| MVP-4 | Qualified structural and method growth | AC31–34 | Advanced research |

MVP-0 through MVP-2 define the basic acceptance scope (26 criteria). MVP-3 and MVP-4 define eight additional advanced criteria. See [SPEC-010](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) and the [validation roadmap](research/MVP-VALIDATION-ROADMAP.md). No acceptance result is asserted by this changelog.

### Established — Bottom-up SIDC research direction

RDI and Market Informetrics (MI-SESI) are parallel application-driven research programs. Their independently demonstrated common capabilities may inform future **Structural Intelligence Data Computing (SIDC)** infrastructure. Neither program is treated as a subordinate implementation of the other. SIDC extraction remains conditional on semantic compatibility, correctness, independent reuse, structural sufficiency, execution integrity, effectiveness, and evolution integrity.

### Known limitations

- No production database, implementation language, deployment architecture, or delivery schedule has been selected by this release record.
- No integrated MVP acceptance, distributed scaling advantage, or real-world domain effectiveness is certified.
- Partial-observation dissimilarities need not satisfy metric axioms; pruning requires valid bounds.
- Similarity does not establish causation, applicability, authorization, or truth.
- Residual discovery does not automatically justify structural branching, method activation, or external action.
- Cross-perspective evidence dependencies, distributed mergeability, and negative method transfer remain open research concerns.
- Figure corrections and repository-wide link verification remain release-preparation tasks.

## Versioning and research evolution policy

Use `MAJOR.MINOR.PATCH` as a repository release convention, informed by Semantic Versioning. The initial `0.x` series permits evolving research contracts; compatibility is not guaranteed. The following are project conventions rather than an assertion of a stable public API:

- **PATCH:** editorial corrections, metadata or figure repairs, and clarifications that do not intentionally change computational contracts.
- **MINOR:** new research assets, substantive contract changes during the experimental `0.x` phase, new reference laboratories, or qualified capability additions.
- **MAJOR:** a declared major baseline transition, including incompatible changes to a subsequently stabilized public contract.

Record breaking semantic changes explicitly at any version. Distinguish changes to repository releases from revisions of individual perspectives, metrics, CCCs, methods, and evidence objects. Preserve immutable released snapshots; publish corrections in subsequent releases rather than silently replacing archived evidence.

## Future changelog entry template

```markdown
## [version] — YYYY-MM-DD

### Added
### Changed
### Fixed
### Deprecated / Removed
### Evidence and validation
### Compatibility and migration
### Open residuals and next relay
```

For substantive research changes, identify affected claims, hypotheses, specifications, reference experiments, evidence levels, and any compatibility or retention tests. A proposed evolution is not an accepted evolution until its applicable qualification and authorization conditions are satisfied.

## Related documents

- [Future directions](FUTURE-DIRECTIONS.md)
- [Relay invitation](RELAY-INVITATION.md)
- [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md)
- [Implementation entry point](implementation/README.md)
- [Relay entry point](relay/README.md)

---

*Preserve the research water mark, record the delta, qualify the evidence, and leave a reproducible starting point for the next relay.*
