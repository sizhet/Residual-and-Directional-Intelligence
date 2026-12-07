# RDI Research Relay

**Residual and Directional Intelligence (RDI)**  
*From Historical Experience to Residual Discovery, Directional Guidance, and In-Situ Structural Computing*  
Baseline: v0.1.0 — Research and Specification Release

## 1. Purpose

This directory is the entry point for incremental research beyond the initial RDI baseline. It supports independent investigation, counterexamples, computational experiments, implementation, cross-domain transfer, and collective learning without requiring every contribution to modify the original research corpus.

A Relay should preserve the supported research water mark, identify a meaningful residual, investigate a bounded direction, and return evidence that enables the next investigator to begin from a better-supported position. A negative result or a demonstrated capability boundary can be as valuable as a successful implementation.

Read the [research invitation](../RELAY-INVITATION.md) for participation principles and the [open residuals and relay register](../research/OPEN-RESIDUALS-AND-RELAY.md) for the candidate research agenda.

## 2. Current Status

The v0.1.0 baseline establishes the research framework, proposed computational contracts, illustrative laboratories, and validation roadmap. This directory initially contains an entry document rather than completed Relay Pieces. Candidate packages are research opportunities, not assignments or evidence of completed work.

The baseline remains independently citable. Subsequent contributions should identify the baseline release or commit on which they depend. A future DOI, when assigned, may be recorded alongside that identifier.

## 3. Research Relay as an RDI Application

The research process itself can be investigated through the RDI framework:

| RDI concept | Research counterpart |
|---|---|
| Historical Experience | Prior papers, specifications, experiments and counterexamples |
| Localization | Identification of the relevant claim, method or computational contract |
| Structural Residual | Missing evidence, contradiction, limitation or unresolved question |
| Direction | A bounded next investigation, experiment or implementation proposal |
| Qualification | Independent assessment of evidence and applicability |
| Evolution Delta | A proposed or accepted revision to research assets |

```mermaid
flowchart TD
    A[Supported research water mark] --> B[Localize an open residual]
    B --> C[Propose a research direction]
    C --> D[Conduct a bounded investigation]
    D --> E[Return evidence and counterexamples]
    E --> F{Independent qualification}
    F -->|Supported within scope| G[Accepted research delta]
    F -->|Unresolved or challenged| H[Preserve residual and limitations]
    G --> A
    H --> B
```

This is a proposed research-governance analogy, not a claim that research judgment has already been automated. Qualification may reject a proposed change while retaining its evidence and investigative value.

## 4. Candidate Relay Packages

The following identifiers abbreviate the RDI-RP01 through RDI-RP10 packages in the research register. They are distinct from identifiers assigned to actual Relay Pieces.

| Package | Investigation | Priority |
|---|---|---|
| RDI-RP01 | Observation Semantics and Safe Localization | P0 |
| RDI-RP02 | Differential Organization and Sufficient Reduction | P0 |
| RDI-RP03 | Residual Attribution and Two-Ways CCC | P0 |
| RDI-RP04 | Direction Utility and Stopping | P0 |
| RDI-RP05 | SI-SQL Contracts and In-Situ Execution | P0 |
| RDI-RP06 | Multi-Perspective and Growing Representations | P1 |
| RDI-RP07 | MORR and Distributed Structural Mergeability | P1 |
| RDI-RP08 | Branching, Method Identity and Active Imitation | P1 |
| RDI-RP09 | Intervention, Self-Modeling and Research Governance | P2 |
| RDI-RP10 | Federated Retrieval and SIDC Extraction | P2 |

P0 identifies foundational research priorities; P1 identifies important extensions; P2 identifies longer-horizon investigations. These priorities do not prohibit parallel work or independent proposals. A single package may produce several Relay Pieces, and a Relay Piece may address multiple packages if its scope is explicit.

## 5. Modular Relay Piece Organization

Use a self-contained subdirectory for each substantial contribution. The following is a suggested structure, not a set of directories already present:

```text
relay/
├── README.md
└── RP-<assigned-id>-<short-title>/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    └── figures/
```

Create only the directories required by the investigation. Code, fixtures, execution manifests, and benchmark results may be placed in an additional implementation directory when appropriate. Use stable identifiers and relative links. Assign actual Relay Piece identifiers only after checking for collisions with existing contributions.

A Relay Piece README should explain its scope, baseline, residual, principal contribution, evidence status, reading order, reproduction instructions, limitations, and remaining research directions. It should distinguish proposed interfaces from implemented interfaces and illustrative results from independently validated results.

## 6. Relay Context and Return Contract

A transferable context package should contain enough information for a new human or AI investigator to reconstruct the relevant research state without depending on an earlier conversation.

| Field | Expected content |
|---|---|
| Identity | Relay identifier, title, contributors, version |
| Baseline | Release or commit and exact source references |
| Water mark | Supported results and known applicability boundaries |
| Residual | Unresolved issue, counterexample or missing capability |
| Direction | Research question, alternatives and selected scope |
| Method | Algorithm, calling path, assumptions and execution conditions |
| Evidence | Fixtures, actual traces, results and provenance |
| Qualification | Evaluation protocol, baselines, outcomes and limitations |
| Delta | Proposed additions, revisions or explicit non-change |
| Next relay | Remaining residuals and suggested investigations |

For executable experiments, record environment versions, random seeds where applicable, data snapshots, commands, expected outputs and actual outputs. Record failures as well as successes. Do not present generated explanations as execution traces. Sensitive or restricted evidence should be referenced through authorized mechanisms rather than copied into a public repository.

## 7. Qualification and Integration

A contribution may be useful without qualifying a new structural claim or an implementation for deployment. Keep these decisions separate:

- **Relay qualification:** Is the contribution intelligible, relevant and sufficiently documented for further investigation?
- **Claim qualification:** Does the evidence support the stated claim within its declared scope?
- **Implementation qualification:** Does an implementation satisfy its applicable computational, operational and domain acceptance criteria?

Use the evidence levels and claim identifiers in [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) and the [Structural Claims Registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md). A synthetic example must not be promoted to domain effectiveness evidence merely because it is reproducible.

A suggested lifecycle is proposed, investigated, submitted, reviewed, and then accepted within scope, retained as unresolved, or rejected with reasons. These are proposed governance states, not an implemented review service. No contribution should silently overwrite a baseline claim or activate a new method. Where structural revisions are involved, preserve base revisions, evidence dependencies, validation results and rollback information in accordance with CDE principles. Reverting a repository revision does not reverse external actions.

## 8. Human–AI Collective Learning

Human researchers and AI systems can contribute complementary capabilities: context recovery, method proposal, code generation, counterexample search, structural localization, evidence organization and qualification. The actual allocation of these roles should depend on demonstrated capabilities and authorized access.

The SI-SQL vocabulary provides a candidate executable interface for method composition. A proposed calling path must remain distinct from the path actually executed. Transfer a method with its semantic identity, applicability conditions, parameter bindings, evidence and counterexamples, rather than merely transferring a textual description or a successful output.

A context package may act as a durable research messenger between investigators. Its usefulness should be evaluated through reconstruction fidelity, reproducibility and the cost of resuming research. No particular AI instance or persistent conversation is required for a Relay to remain usable.

## 9. Cross-Project Relay and Future SIDC

RDI and Market Informetrics (MI-SESI) are parallel research programs. RDI emphasizes partial observations, residual discovery and directional guidance; MI-SESI emphasizes event sequences, trajectories, triggering and subject intervention. Their common computational needs may motivate shared SI-SQL operators, differential organization, CCC computation, MORR and method-learning contracts.

Structural Intelligence Data Computing (SIDC) is a future bottom-up research direction. Cross-project Relay should document independent reuse, semantic compatibility, computational correctness, structural sufficiency, execution integrity, effectiveness and evolution integrity before proposing shared infrastructure. Similar terminology alone is not evidence of reusable computation. Preserve domain-specific evidence and authorization boundaries.

See [RDI-014](../papers/RDI-014-From-RDI-to-SIDC-Bottom-Up-Computing-Evolution.md) and [EXT-008](../extensions/EXT-008-RDI-MI-SESI-and-the-Emergence-of-SIDC.md).

## 10. Relay Piece Register

No completed Relay Pieces are registered in this initial entry document. Add entries when contributions are actually available, using the following suggested fields:

| Relay Piece | Baseline | Package | Scope | Evidence status | Remaining residuals |
|---|---|---|---|---|---|

Keep the register synchronized with actual subdirectories. Do not create placeholder links to nonexistent contributions. Preserve superseded entries and identify their replacements where appropriate.

## 11. Research and Implementation Navigation

- [Repository overview](../README.md) and [reading paths](../START-HERE.md)
- [Research asset index](../CONTENTS.md) and [glossary](../GLOSSARY.md)
- [Future directions](../FUTURE-DIRECTIONS.md) and [open questions](../research/OPEN-QUESTIONS.md)
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md) and [baselines](../research/BASELINES-AND-RELATED-WORK.md)
- [Benchmarks and evaluation metrics](../research/BENCHMARKS-AND-EVALUATION-METRICS.md)
- [Implementation entry](../implementation/README.md) and [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Citation](../CITATION.cff) and [version history](../CHANGELOG.md)

The initial implementation scope remains MVP-0 through MVP-2, with MVP-3 and MVP-4 as advanced research. Relay work may investigate advanced questions without implying that the basic acceptance criteria have already been satisfied.

## 12. Closing Principle

Research growth is not measured solely by the number of papers, methods, or accepted changes. It is also measured by the clarity of capability boundaries, the preservation of evidence, and the ability of independent investigators to continue from an improved research state.

**Preserve the water mark. Discover the residual. Qualify the direction. Return the evidence. Leave the next Relay a stronger starting point.**
