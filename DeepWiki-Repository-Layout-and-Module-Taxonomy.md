<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Repository Layout and Module Taxonomy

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
- [modules/scabv-ibkr-tws-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/scabv-ibkr-tws-cpp/FEATURES.md)
- [modules/secure-identity-access-governance/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/secure-identity-access-governance/FEATURES.md)
- [modules/sqav-databento-reference-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-databento-reference-cpp/FEATURES.md)
- [modules/sqav-fred-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sqav-fred-cpp/FEATURES.md)
- [tests/launch-acceptance/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/README.md)
- [tests/launch-acceptance/prepare-review.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/launch-acceptance/prepare-review.cmake)
- [tools/qxctl/COMMANDS.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json)
- [tools/qxctl/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md)
- [tools/qxctl/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/MANIFEST.md)
- [tools/qxctl/cmd/qxctl/command_manifest_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go)

</details>



## Purpose and Scope

This document details the top-level directory layout, module taxonomy, vector naming scheme, and the Contract Quad (`INTENT`/`MANIFEST`/`SKILL`/`SPEC`) documentation convention utilized across the QuanuX Symphony codebase. Symphony is developed via **Vector-Graph Application Architecture (VGAA)**, organizing domain functionality into discrete vectors and independently installable or inspectable modules [README.md:19-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L19-L20).

Sources: [README.md:19-20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L19-L20)

---

## Top-Level Directory Architecture

The QuanuX Symphony monorepo is structured into six primary top-level directories, separating canonical knowledge, executable tools, domain runtime engines, shared libraries, tests, and build scaffolding.

| Directory | Purpose and Scope | Key Subpaths & Artifacts |
| :--- | :--- | :--- |
| `modules/` | Independently maintainable C++26, Go, and Swift domain engines and adapters. | `modules/sbv-engine/`, `modules/secure-identity-access-governance/`, `modules/sqav-databento-reference-cpp/` |
| `libraries/` | Reusable protocol, client, and helper SDKs consumed by native engines and tools. | `libraries/sbv-go/`, `libraries/knowledge-vector-engine-cpp/` |
| `tools/` | Administrative CLIs, validators, and transport adapters. | `tools/qxctl/`, `tools/symphony-validator/`, `tools/sov-stdio-adapter/` |
| `knowledge/` | Canonical declarative knowledge routing tables, governance, and vector trees. | `knowledge/skvi/`, `knowledge/sclv/`, `knowledge/ssfv/`, `knowledge/sodv/` |
| `tests/` | Qualification test harnesses, launch acceptance pipelines, and dependency verification. | `tests/launch-acceptance/`, `tests/mvp-dependencies/`, `tests/public-beta/` |
| `cmake/` | CMake helper modules, Install Receipt v2 specifications, and release candidate signers. | `cmake/release/`, `cmake/notices/` |

Sources: [README.md:19-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L19-L53), [knowledge/skvi/INDEX.md:111-126](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L111-L126)

---

## Vector Naming Scheme and Taxonomy

Symphony organizes administrative, domain, and assurance operations through strict vector acronyms. Each vector governs a specific dimension of source truth, state tracking, or infrastructure control.

```mermaid
flowchart TD
    subgraph Vectors["Vector Taxonomy & Domain Boundaries"]
        SKVI["SKVI\nSource Knowledge Vector Index"]
        SCLV["SCLV\nChange Log Vector Ledger"]
        SSFV["SSFV\nSemantic Feature Registry"]
        SODV["SODV\nPublication Truth"]
        SBV["SBV\nSimulation & Backtest Engine"]
        SQV["SQV\nQuantitative Data Vectors"]
        SHVSCV["SHV & SCV\nHardware & Source Knowledge Graphs"]
        SNVSOV["SNV & SOV\nNode & Cloud Operations"]
        SSIAGSTAV["SSIAG & STAV\nIdentity, Credentials & Audit"]
        SACVSAVSEV["SACV, SAV & SEV\nConformance, Authority & Evolution"]
    end

    SKVI --> SCLV --> SSFV --> SODV
```

Sources: [README.md:32-60](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L32-L60), [knowledge/skvi/INDEX.md:33-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L33-L45)

### Vector Reference Table

* **`SKVI` (Source Knowledge Vector Index):** Declarative knowledge routing table indexing canonical Markdown surfaces and defining authority roles [knowledge/skvi/INDEX.md:8-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L8-L16).
* **`SCLV` (Change Log Vector Ledger):** Append-only change log recording historical modifications, status transitions, and tool boundaries.
* **`SSFV` (Semantic Feature Registry):** Declarative feature registry mapping capability identifiers, owner contracts, and evidence [tools/qxctl/FEATURES.md:1-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L12).
* **`SODV` (Publication Truth):** Release documentation evidence and read-only validator specifications governing public projections.
* **`SBV` (Simulation and Backtest Engine):** C++26 research and backtest engine managing trial graphs, dispatch switchboards, and bounded execution [README.md:51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L51).
* **`SQV` family (`SQAV`, `SQMV`, `SQFV`, `SQTV`, `SQDV`, `SQPV`):** Quantitative data capture, metadata, integer flow, conversion, delivery, and retained storage engines [README.md:50](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L50).
* **`SHV` and `SCV` (Hardware and Source Knowledge):** Hardware trace profiles, source catalogues, and DuckDB graph connectors [README.md:45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L45).
* **`SNV` (Node Engines):** Five node observation and verification engines (`sniv`, `snrv`, `scnv`, `sciv`, `snv-engine`) [README.md:46](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L46).
* **`SOV` (Cloud & Remote Carriers):** Remote execution transport profiles, SSH adapters, and process model supervision [README.md:46](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L46).
* **`SSIAG` (Secure Identity Access Governance):** Peer authentication, UNIX socket dispatch, policy grants, and credential store providers [README.md:40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L40).
* **`STAV` (Append Authority & Audit Ledger):** Append-only audit logging, `accordare-stav-producer`, and package lifecycle delegation [README.md:41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/README.md?plain=1#L41).
* **`SACV` (Conformance Assessment):** Structural interface and schema conformance verification.
* **`SAV` (Architecture Authority / Named Version):** Capsule checking, blueprint planning, and named version evaluation [tools/qxctl/command_manifest_test.go:143-154](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L143-L154).
* **`SEV` (Evolution / Change Impact):** Evolution case planning, impact analysis, and recalculation engines [tools/qxctl/command_manifest_test.go:155-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L155-L160).
* **`SCLV` / `SCLV-engine`:** Ledger machinery supporting change records.

Sources: [knowledge/skvi/INDEX.md:33-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L33-L45), [tools/qxctl/COMMANDS.json:10-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/COMMANDS.json#L10-L41), [tools/qxctl/FEATURES.md:1-62](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L62)

---

## The Contract Quad Documentation Convention

Every module within Symphony adheres to the **Contract Quad** documentation convention. Four canonical files define a module's lifecycle, requirements, interface, and behavioral boundaries:

1. **`INTENT.md`:** Declares the high-level purpose, operational boundaries, and non-claims of the module.
2. **`MANIFEST.md`:** Establishes formal machine-readable interface bindings, command structures, and dependency inventories [tools/qxctl/FEATURES.md:6-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L6-L10).
3. **`SKILL.md`:** Defines behavioral capabilities, interactions with other vectors, and operational verbs.
4. **`SPEC.md`:** Specifies rigorous technical implementation requirements, data structures, and validation protocols [knowledge/skvi/INDEX.md:73](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L73).

```mermaid
flowchart TD
    subgraph Quad["Contract Quad Convention"]
        INT["INTENT.md\nPurpose & Non-Claims"]
        MAN["MANIFEST.md\nMachine-Readable Interface"]
        SKI["SKILL.md\nBehavioral Capabilities"]
        SPE["SPEC.md\nTechnical Specifications"]
    end

    INT --> MAN --> SKI --> SPE
```

Sources: [knowledge/skvi/INDEX.md:39-40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L39-L40), [tools/qxctl/FEATURES.md:6-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L6-L10)

---

## Natural Language Space to Code Entity Space Mappings

To bridge natural language administrative surfaces and declarative routing indexes with underlying code implementations, the following architecture diagrams map vector declarations directly to concrete code symbols and file paths.

### Diagram 1: SKVI Routing to Code Execution Paths

```mermaid
flowchart TD
    SKVI["SKVI Index\nknowledge/skvi/INDEX.md"] --> Validator["Validator Engine\ntools/symphony-validator/SPEC.md"]
    SKVI --> CLI["qxctl CLI Root\ntools/qxctl/cmd/qxctl/commands.go"]
    
    CLI --> Cobra["Cobra Command Registry\ntools/qxctl/cmd/qxctl/command_manifest_test.go"]
    CLI --> Lifecycle["Lifecycle Host Executor\ntools/qxctl/internal/knowledgelifecycle/host.go"]
    
    Lifecycle --> SessionCoord["Knowledge Session Coordinator\ntools/qxctl/internal/knowledgelifecycle/executor.go"]
    SessionCoord --> NativeEngine["Installed Native Engine\nmodules/sbv-engine/"]
```

Sources: [knowledge/skvi/INDEX.md:114-126](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L114-L126), [tools/qxctl/FEATURES.md:70-79](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L70-L79), [tools/qxctl/cmd/qxctl/command_manifest_test.go:16-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L25)

### Diagram 2: Contract Quad to Feature Registry & Module Mapping

```mermaid
flowchart TD
    subgraph Canonical["Natural Language Space"]
        Intent["INTENT.md\nModule Purpose"]
        Manifest["MANIFEST.md\nContract Truth"]
    end

    subgraph CodeSpace["Code Entity Space"]
        FeatureFile["FEATURES.md\nssfv:symphony:qxctl"]
        Registry["commandregistry.Build()\ntools/qxctl/internal/commandregistry/"]
        MainExec["mainRootCommand\ntools/qxctl/cmd/qxctl/main.go"]
    end

    Intent --> FeatureFile
    Manifest --> FeatureFile
    FeatureFile --> Registry
    Registry --> MainExec
```

Sources: [knowledge/skvi/INDEX.md:33-45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/skvi/INDEX.md?plain=1#L33-L45), [tools/qxctl/FEATURES.md:1-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/FEATURES.md?plain=1#L1-L12), [tools/qxctl/cmd/qxctl/command_manifest_test.go:16-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/cmd/qxctl/command_manifest_test.go#L16-L29)
