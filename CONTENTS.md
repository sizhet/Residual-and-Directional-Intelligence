# Contents — Residual and Directional Intelligence (RDI)

**From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing**

**Target release:** v0.1.0 · Specification-first research program

This inventory describes the planned release layout, not a verified filesystem manifest. Links are relative to the repository root. Examples are reference laboratories, not evidence of completed domain deployment. Start with [START-HERE.md](START-HERE.md) for selective reading.

## 1. Repository at a glance

| Asset group | Planned files |
|---|---:|
| Root documents and metadata | 14 |
| Papers | 14 |
| Specifications | 10 |
| Examples | 10 |
| Extensions | 8 |
| Research | 8 |
| Figures | 14 |
| Implementation and relay entry points | 2 |
| **Total** | **80** |

## 2. Root documents and release assets

| Asset | Purpose |
|---|---|
| [README.md](README.md) | Project overview and research positioning. |
| [START-HERE.md](START-HERE.md) | Goal-oriented reading paths and a minimal example. |
| [CONTENTS.md](CONTENTS.md) | Complete planned asset inventory (this document). |
| [GLOSSARY.md](GLOSSARY.md) | Canonical terminology and semantic boundaries. |
| [FIGURE-INDEX.md](FIGURE-INDEX.md) | Figure placement, interpretation and revision notes. |
| [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) | Long-term research and engineering opportunities. |
| [RELAY-INVITATION.md](RELAY-INVITATION.md) | Contribution and research handoff guidance. |
| [CHANGELOG.md](CHANGELOG.md) | Release history and changes. |
| [CITATION.cff](CITATION.cff) | Machine-readable citation metadata. |
| [LICENSE](LICENSE) | Repository license; confirm actual terms before release. |
| [zenodo.json](.zenodo.json) | Staging metadata; rename to .zenodo.json for the intended release workflow. |
| [GitHub-Release-Notes-v0.1.0.md](GitHub-Release-Notes-v0.1.0.md) | Initial specification-first release notes. |
| [ResearchGate-Description.txt](ResearchGate-Description.txt) | ResearchGate project description. |
| [RDI-v0.1.0-ResearchGate-Overview.pdf](RDI-v0.1.0-ResearchGate-Overview.pdf) | Standalone research overview. |

## 3. Research papers — conceptual and computational foundations

| Asset | Purpose |
|---|---|
| [RDI-001-Residual-and-Directional-Intelligence-Overview.md](papers/RDI-001-Residual-and-Directional-Intelligence-Overview.md) | Introduces the three fundamental questions and the bounded RDI loop. |
| [RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md](papers/RDI-002-Historical-Experience-and-Metric-Observation-Spaces.md) | Defines experience, observation states, perspectives and metric representations. |
| [RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md](papers/RDI-003-Differential-Trees-and-Multi-Granularity-CCC.md) | Organizes historical differences and local summaries while preserving drill-down. |
| [RDI-004-Partial-Observations-and-Two-Phase-Localization.md](papers/RDI-004-Partial-Observations-and-Two-Phase-Localization.md) | Separates coarse candidate discovery from evidence-local comparison. |
| [RDI-005-Structural-Residual-Discovery-and-Classification.md](papers/RDI-005-Structural-Residual-Discovery-and-Classification.md) | Defines residual objects, six provisional classes and attribution uncertainty. |
| [RDI-006-Two-Ways-CCC-and-Experience-Qualification.md](papers/RDI-006-Two-Ways-CCC-and-Experience-Qualification.md) | Connects conditional expectations, inverse candidate retrieval and qualification. |
| [RDI-007-From-Residual-to-Directional-Intelligence.md](papers/RDI-007-From-Residual-to-Directional-Intelligence.md) | Transforms residuals into observation, action, re-localization or evolution proposals. |
| [RDI-008-Active-Observation-and-Interactive-Guidance.md](papers/RDI-008-Active-Observation-and-Interactive-Guidance.md) | Studies bounded acquisition, verification, stopping and feedback. |
| [RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md](papers/RDI-009-Multi-Perspective-and-Cross-Plane-Intelligence.md) | Explores perspective-local semantics, explicit bridges and conflict preservation. |
| [RDI-010-MapReduce-and-Structural-Computing-Primitives.md](papers/RDI-010-MapReduce-and-Structural-Computing-Primitives.md) | Introduces the candidate Map–Organize–Reduce–Residual (MORR) abstraction. |
| [RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md](papers/RDI-011-SI-SQL-and-In-Situ-Structural-Computing.md) | Separates SQL interfaces, SI execution and storage; investigates data locality. |
| [RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md](papers/RDI-012-LLM-and-SI-Hybrid-Calling-Intelligence.md) | Distinguishes proposed calling paths from actual execution evidence. |
| [RDI-013-Residual-Driven-Experience-and-Method-Evolution.md](papers/RDI-013-Residual-Driven-Experience-and-Method-Evolution.md) | Develops qualified branching, method learning and reversible structural evolution. |
| [RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md](papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) | Positions RDI and MI-SESI as complementary sources of future shared infrastructure. |

## 4. Specifications — candidate computing contracts

| Asset | Purpose |
|---|---|
| [SPEC-001-Metric-Observation-and-Experience-Schema.md](specs/SPEC-001-Metric-Observation-and-Experience-Schema.md) | Observation states, immutable revisions and evidence references. |
| [SPEC-002-Perspective-and-Metric-Definition-Interfaces.md](specs/SPEC-002-Perspective-and-Metric-Definition-Interfaces.md) | Versioned feature semantics, normalization, comparability and coverage. |
| [SPEC-003-Differential-Tree-and-CCC-Interfaces.md](specs/SPEC-003-Differential-Tree-and-CCC-Interfaces.md) | Tree, node, link and CCC contracts; candidate updates. |
| [SPEC-004-Localization-and-Candidate-CCC-Interfaces.md](specs/SPEC-004-Localization-and-Candidate-CCC-Interfaces.md) | Candidate retrieval, completeness and safe pruning conditions. |
| [SPEC-005-Structural-Residual-Object-and-Interfaces.md](specs/SPEC-005-Structural-Residual-Object-and-Interfaces.md) | Typed residuals, evidence, scope and attribution. |
| [SPEC-006-Directional-Guidance-and-Action-Interfaces.md](specs/SPEC-006-Directional-Guidance-and-Action-Interfaces.md) | Direction proposals, qualification and independent authorization. |
| [SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md](specs/SPEC-007-Two-Ways-CCC-and-Qualification-Interfaces.md) | Forward and inverse computation and qualification outcomes. |
| [SPEC-008-SI-SQL-API-Core-Specification.md](specs/SPEC-008-SI-SQL-API-Core-Specification.md) | Thirteen shared operators and common execution/result envelopes. |
| [SPEC-009-Evidence-Provenance-and-Execution-Contracts.md](specs/SPEC-009-Evidence-Provenance-and-Execution-Contracts.md) | Pinned snapshots, lineage, execution traces and replay boundaries. |
| [SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md](specs/SPEC-010-RDI-MVP-Architecture-and-Acceptance-Criteria.md) | Five MVP stages and canonical acceptance criteria. |

## 5. Examples — bounded reference laboratories

| Asset | Purpose |
|---|---|
| [EX-001-Minimal-Metric-Point-and-CCC-Lab.md](examples/EX-001-Minimal-Metric-Point-and-CCC-Lab.md) | Small historical fixture, local CCC and masked distance. |
| [EX-002-Missing-Observation-and-Residual-Discovery-Lab.md](examples/EX-002-Missing-Observation-and-Residual-Discovery-Lab.md) | Distinguishes unknown values, failed acquisition and observed deviations. |
| [EX-003-Residual-to-Direction-Transformation-Lab.md](examples/EX-003-Residual-to-Direction-Transformation-Lab.md) | Illustrative scoring, eligibility and budget constraints. |
| [EX-004-AI-Geometrics-Mineral-Exploration-Lab.md](examples/EX-004-AI-Geometrics-Mineral-Exploration-Lab.md) | Synthetic mineral-exploration observations and candidate guidance. |
| [EX-005-Legal-Evidence-and-Case-Analysis-Lab.md](examples/EX-005-Legal-Evidence-and-Case-Analysis-Lab.md) | Fictional evidence retrieval without automatic legal conclusions. |
| [EX-006-Engineering-Design-and-Failure-Analysis-Lab.md](examples/EX-006-Engineering-Design-and-Failure-Analysis-Lab.md) | Synthetic fault candidates and discriminating measurements. |
| [EX-007-SQL-Discovery-and-Next-Query-Lab.md](examples/EX-007-SQL-Discovery-and-Next-Query-Lab.md) | Missing evidence, authorized queries and query feedback. |
| [EX-008-Multi-Perspective-Active-Observation-Lab.md](examples/EX-008-Multi-Perspective-Active-Observation-Lab.md) | Complementary perspectives, shared evidence and conflicting candidates. |
| [EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md](examples/EX-009-SI-SQL-Calling-Path-and-Cross-Domain-Reuse-Lab.md) | Shared computational semantics with domain-specific adapters. |
| [EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md](examples/EX-010-Residual-Driven-CCC-Branching-and-Growth-Lab.md) | Candidate branching, retention, validation and rollback. |

## 6. Extensions — open research frontiers

| Asset | Purpose |
|---|---|
| [EXT-001-Functional-Biomimicry-of-Animal-Intelligence.md](extensions/EXT-001-Functional-Biomimicry-of-Animal-Intelligence.md) | Functional analogies without claims of biological equivalence. |
| [EXT-002-Residual-First-and-Self-Modeling-Intelligence.md](extensions/EXT-002-Residual-First-and-Self-Modeling-Intelligence.md) | Extends residual investigation to methods and capability boundaries. |
| [EXT-003-Map-Organize-Reduce-Residual-Computing.md](extensions/EXT-003-Map-Organize-Reduce-Residual-Computing.md) | Explores MORR roles and reusable computing primitives. |
| [EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md](extensions/EXT-004-Distributed-CCC-and-Mergeable-Structural-Computation.md) | Distinguishes statistical mergeability from structural sufficiency. |
| [EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md](extensions/EXT-005-SI-SQL-as-an-Executable-Method-Vocabulary.md) | Typed operator composition and qualified Language Scaling. |
| [EXT-006-Growing-Perspectives-and-SQL-View-Generation.md](extensions/EXT-006-Growing-Perspectives-and-SQL-View-Generation.md) | Candidate representation generation and controlled view evolution. |
| [EXT-007-Active-Imitation-and-Cross-Domain-Method-Transfer.md](extensions/EXT-007-Active-Imitation-and-Cross-Domain-Method-Transfer.md) | Residual-addressed borrowing, adaptation and negative-transfer tests. |
| [EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md](extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md) | Proposes evidence-gated extraction of shared infrastructure. |

## 7. Research — evidence and validation

| Asset | Purpose |
|---|---|
| [CLAIMS-AND-EVIDENCE.md](research/CLAIMS-AND-EVIDENCE.md) | Claim statements and evidence grading. |
| [STRUCTURAL-CLAIMS-REGISTRY.md](research/STRUCTURAL-CLAIMS-REGISTRY.md) | Stable claim identities, dependencies and revision governance. |
| [TESTABLE-HYPOTHESES.md](research/TESTABLE-HYPOTHESES.md) | Experimental protocols and falsification conditions. |
| [BASELINES-AND-RELATED-WORK.md](research/BASELINES-AND-RELATED-WORK.md) | Competitive comparison methods and representative literature. |
| [OPEN-QUESTIONS.md](research/OPEN-QUESTIONS.md) | Unresolved questions and bounded MVP resolutions. |
| [OPEN-RESIDUALS-AND-RELAY.md](research/OPEN-RESIDUALS-AND-RELAY.md) | High-water marks and candidate relay packages. |
| [BENCHMARKS-AND-EVALUATION-METRICS.md](research/BENCHMARKS-AND-EVALUATION-METRICS.md) | Benchmark protocols and multidimensional evaluation. |
| [MVP-VALIDATION-ROADMAP.md](research/MVP-VALIDATION-ROADMAP.md) | Dual-track implementation and acceptance roadmap. |

## 8. Figures — visual research navigation

| Asset | Primary placement (planned) |
|---|---|
| [Fig-001-RDI-Overview.png](figures/Fig-001-RDI-Overview.png) | RDI-001; README |
| [Fig-002-Historical-Experience-and-Metric-Spaces.png](figures/Fig-002-Historical-Experience-and-Metric-Spaces.png) | RDI-002 |
| [Fig-003-Differential-Trees-and-Multi-Granularity-CCC.png](figures/Fig-003-Differential-Trees-and-Multi-Granularity-CCC.png) | RDI-003 |
| [Fig-004-Partial-Observation-and-Two-Phase-Localization.png](figures/Fig-004-Partial-Observation-and-Two-Phase-Localization.png) | RDI-004 |
| [Fig-005-Structural-Residual-Taxonomy.png](figures/Fig-005-Structural-Residual-Taxonomy.png) | RDI-005; SPEC-005 |
| [Fig-006-Two-Ways-CCC-and-Experience-Qualification.png](figures/Fig-006-Two-Ways-CCC-and-Experience-Qualification.png) | RDI-006 |
| [Fig-007-Residual-to-Direction-Transformation.png](figures/Fig-007-Residual-to-Direction-Transformation.png) | RDI-007; SPEC-006 |
| [Fig-008-Active-Observation-and-Guidance-Loop.png](figures/Fig-008-Active-Observation-and-Guidance-Loop.png) | RDI-008 |
| [Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png](figures/Fig-009-Multi-Perspective-and-Cross-Plane-Intelligence.png) | RDI-009 |
| [Fig-010-MapReduce-and-SI-Computing-Primitives.png](figures/Fig-010-MapReduce-and-SI-Computing-Primitives.png) | RDI-010; EXT-003 |
| [Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png](figures/Fig-011-SI-SQL-and-In-Situ-Hybrid-Architecture.png) | RDI-011; RDI-012; SPEC-008 |
| [Fig-012-Residual-Driven-Experience-and-Method-Growth.png](figures/Fig-012-Residual-Driven-Experience-and-Method-Growth.png) | RDI-013 |
| [Fig-013-Cross-Domain-RDI-Applications.png](figures/Fig-013-Cross-Domain-RDI-Applications.png) | RDI-001; README |
| [Fig-014-From-RDI-and-MI-SESI-to-SIDC.png](figures/Fig-014-From-RDI-and-MI-SESI-to-SIDC.png) | RDI-014; FUTURE-DIRECTIONS |

Figures are explanatory illustrations, not experimental evidence. Before release, reconcile Fig-009 with perspective/plane semantics, Fig-010 with MORR, Fig-011 with the three-layer execution architecture and qualification before activation, Fig-013 with the formal RDI name, and Fig-014 with the formal SIDC name and parallel project relationship. See [FIGURE-INDEX.md](FIGURE-INDEX.md).

## 9. Implementation and relay entry points

| Asset | Purpose |
|---|---|
| [README.md](implementation/README.md) | Bounded implementation entry, dependencies and execution guidance. |
| [README.md](relay/README.md) | Research handoff entry and future modular Relay Pieces. |

## 10. Cross-asset reading and implementation map

| Research objective | Paper | Contract | Laboratory |
|---|---|---|---|
| Historical observation and organization | RDI-002–003 | SPEC-001–003 | EX-001 |
| Partial localization and residual discovery | RDI-004–006 | SPEC-004–005, 007 | EX-002 |
| Direction and active observation | RDI-007–008 | SPEC-006–007 | EX-003–007 |
| Multi-perspective intelligence | RDI-009 | SPEC-002, 004, 007 | EX-008 |
| Shared computing and calling paths | RDI-010–012 | SPEC-008–009 | EX-009 |
| Qualified growth | RDI-013 | SPEC-003, 007, 009 | EX-010 |
| Future SIDC extraction | RDI-014 | SPEC-008–010 | EX-009; independent MI-SESI reuse |

## 11. Scope and release integrity

MVP-0 through MVP-2 define the basic engineering acceptance scope; MVP-3 and MVP-4 remain advanced research. Track A develops RDI application intelligence; Track B develops SI-SQL infrastructure. RDI and MI-SESI are complementary projects, not a mandatory sequential derivation. SIDC means **Structural Intelligence Data Computing**, a future bottom-up infrastructure research direction. No independent SIDC repository or completed runtime is implied.

Before release, verify exact filenames and case, relative links, figure semantics, license and citation metadata, and the distinction between proposed, reference-demonstrated and independently validated claims. The planned inventory counts zenodo.json once; renaming it to .zenodo.json does not add another asset. Future relay subdirectories are not included in the 80-file baseline.

Keep the inventory synchronized with qualified additions and preserve the identities of existing research assets.
