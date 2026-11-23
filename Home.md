<!-- BEGIN Symphony DeepWiki index -->
<!-- DeepWiki snapshot 6c4f4d8de80a4987e4e32bc095c065c64bd12722eaa15039839aefe5f9f12b50 citation-commit 1033d7c8c06d812724ae99dcf91030638c710cad -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/LAUNCH.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/LAUNCH.md)
- [.github/RELEASE-GATES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/.github/RELEASE-GATES.md)
- [README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md)
- [assets/symphony-formal-specs.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-formal-specs.svg)
- [assets/symphony-hero-terminal.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-hero-terminal.svg)
- [assets/symphony-pillars-matrix.svg](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-pillars-matrix.svg)
- [knowledge/skvi/INDEX.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md)
- [knowledge/sov/SSH-CARRIER.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sov/SSH-CARRIER.md)
- [modules/sbv-engine/M2-M3-READINESS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M2-M3-READINESS.json)
- [modules/sbv-engine/M3-QUALIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md)
- [tests/launch-acceptance/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md)
- [tests/launch-acceptance/prepare-review.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/prepare-review.cmake)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)

</details>



QuanuX Symphony is an open-source quantitative operating system (quantOS) designed for quantitative research, trading systems, and user-owned sovereign infrastructure [README.md:11-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L11-L20). It is built upon **VGAA (Vector-Graph Application Architecture)**, an architectural paradigm that organizes quantitative data, replay feeds, hardware and infrastructure knowledge, and administrative controls into distinct domain vectors operated by independently installable modules [README.md:19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L19).

```mermaid
flowchart TD
    subgraph Control["Administrative & Knowledge Spine (Cold Path)"]
        QX["qxctl\n(tools/qxctl/cmd/qxctl/main.go)"]
        KSC["Knowledge Session Coordinator\n(tools/qxctl/internal/knowledgelifecycle/executor.go)"]
        VAL["symphony-validator\n(tools/symphony-validator/SPEC.md)"]
    end

    subgraph Governance["Identity, Authorization & Audit"]
        SSIAG["SSIAG Daemon\n(modules/secure-identity-access-governance/)"]
        STAV["STAV Audit Authority\n(modules/stav-protocol-go/)"]
    end

    subgraph Infra["Cloud, Hardware & Nodes"]
        SCVSHV["SCV & SHV DuckDB Connectors\n(modules/shv-engine/)"]
        SNVSOV["SNV Node Engines & SOV\n(modules/snv-engine/)"]
    end

    subgraph Quant["Quantitative Research & Backtest"]
        SQV["SQV C++ SDKs & Engines\n(knowledge/sqv/)"]
        SBV["SBV Native Backtest Engine\n(modules/sbv-engine/)"]
    end

    QX --> KSC & VAL
    QX --> SSIAG & STAV
    QX --> SCVSHV & SNVSOV
    QX --> SQV & SBV
    SSIAG --> STAV
```
*Diagram 1: Symphony Control and Domain Topology bridging natural language concepts to concrete code entities.*

Sources: [README.md:11-60](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L11-L60), [tools/qxctl/cmd/qxctl/main.go:1](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/main.go#L1), [modules/sbv-engine/M3-QUALIFICATION.md:1-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md?plain=1#L1-L30)

---

## Core Architectural Concepts

Symphony deviates from monolithic trading platforms by distributing responsibilities across bounded architectural constructs:

- **Node, Habitat, Nest**: **Nodes** represent raw compute and hardware resources; **Habitats** condition the operating system and package environment; **Nests** encapsulate user-purpose quantitative workloads and execution strategies [assets/symphony-pillars-matrix.svg:16-24](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/assets/symphony-pillars-matrix.svg#L16-L24).
- **Domain Vectors**: Explicit categorization protocols (such as `SBV`, `SQV`, `SHV`, `SNV`, `SCV`, `SOV`) that isolate domain boundaries, schemas, and verification requirements.
- **Cold Administrative Path**: Administrative operations, session planning, lifecycle convergence, and validation execute strictly on a cold, deterministic path via `qxctl` [README.md:31-37](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L31-L37), separating management planes from active trading loops.

```mermaid
flowchart LR
    NL[("Natural Language Domain\n'Inspect & Administer'")] --> QX["qxctl CLI\n(tools/qxctl/cmd/qxctl/commands.go)"]
    QX --> CmdReg["Command Registry\n(tools/qxctl/internal/commandregistry/)"]
    CmdReg --> Manifest["Command Manifest\n(tools/qxctl/COMMANDS.json)"]
    Manifest --> NativeEngine["Native Engine Bindings\n(tools/qxctl/internal/knowledgeengine/)"]

    subgraph CodeEntitySpace ["Code Entity Space"]
        QX
        CmdReg
        Manifest
        NativeEngine
    end
```
*Diagram 2: Mapping Natural Language administrative intents to concrete Go code entities and command manifests.*

Sources: [README.md:19](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L19), [tools/qxctl/COMMANDS.json:1-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L1-L41), [tools/qxctl/cmd/qxctl/command_manifest_test.go:16-52](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L52)

---

## Repository Layout and Module Taxonomy

The monorepo organizes its codebase into top-level functional directories: `modules/`, `libraries/`, `tools/`, `knowledge/`, `tests/`, and `cmake/`. Each functional module adheres to a standardized Contract Quad (`INTENT/MANIFEST/SKILL/SPEC`) documentation layout. 

For full details on top-level directory structures, the complete vector naming scheme (`SBV`, `SQV`, `SHV`, `SNV`, `SCV`, `SOV`, `SSIAG`, `STAV`, `SACV`, `SAV`, `SEV`, `SODV`, `SSFV`, `SKVI`, `SCLV`), and the Contract Quad convention, see [Repository Layout and Module Taxonomy](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Repository-Layout-and-Module-Taxonomy).

Sources: [README.md:1-104](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L1-L104), [knowledge/skvi/INDEX.md:1-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L1-L45)

---

## Getting Started and First Run

Building Symphony from source requires a compatible C++26 toolchain, CMake 3.30+, and Go 1.26.5 [modules/sbv-engine/M3-QUALIFICATION.md:33-40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md?plain=1#L33-L40). The workspace uses a Go multi-module workspace (`go.work`) to manage dependencies across tools and libraries, along with automated CMake integration maps.

For complete build instructions, CMake dependency maps, Go workspace configuration, and first-run security policies, see [Getting Started and First Run](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Getting-Started-and-First-Run).

Sources: [README.md:15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L15), [modules/sbv-engine/M3-QUALIFICATION.md:33-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/M3-QUALIFICATION.md?plain=1#L33-L53)

<!-- END Symphony DeepWiki index -->
