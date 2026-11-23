<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SBV: Simulation and Backtest Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cmake/SbvInterface.generated.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SbvInterface.generated.cmake)
- [knowledge/FEATURE-ADMINISTRATION-PROFILE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json)
- [knowledge/ssfv/REGISTRY.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md)
- [modules/sbv-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt)
- [modules/sbv-engine/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md)
- [modules/sbv-engine/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md)
- [modules/sbv-engine/OWNER-INTERFACE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/OWNER-INTERFACE.json)
- [modules/sbv-engine/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md)
- [modules/sbv-engine/include/symphony/sbv/sbv.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/include/symphony/sbv/sbv.hpp)
- [modules/sbv-engine/schemas/v1/admin.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json)
- [modules/sbv-engine/schemas/v1/admin.templates.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json)
- [modules/sbv-engine/src/experiment.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp)
- [modules/sbv-engine/src/result.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp)
- [tools/qxctl/internal/knowledgeengine/sbv.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go)
- [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go)

</details>



## Purpose and Scope

The `sbv-engine` module (`modules/sbv-engine`) provides the C++26 research, simulation, and backtest engine for QuanuX Symphony (`[modules/sbv-engine/CMakeLists.txt:1-49]`). It handles high-throughput market event replay, trade execution modeling, portfolio economics, multi-worker experiment trial graphs, and exact rational arithmetic without central network dependencies (`[modules/sbv-engine/SPEC.md:5-8]`). 

As a PARENT wiki page, this document outlines the high-level architecture, data admission protocols, and client SDK integrations of the SBV vector engine. Detailed technical mechanics are maintained in the respective child pages.

Sources: [`modules/sbv-engine/CMakeLists.txt:1-49`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L1-L49), [`modules/sbv-engine/SPEC.md:1-8`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L1-L8)

---

## High-Level System Architecture

The SBV engine bridges administrative command inputs (via `qxctl` and generated Go schemas) to native C++26 execution binaries (`symphony-sbv`) and dynamic C ABI libraries (`symphony-sbv-sdk`) (`[tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:1-56]`, `[modules/sbv-engine/CMakeLists.txt:43-46]`).

### Diagram: SBV Engine Dispatch and Interop Flow
```mermaid
graph TD
    A["qxctl"] -->|"Command Request"| B["knowledgeengine.SBVOperations"]
    B -->|"Execute Process"| C["symphony-sbv"]
    C -->|"Dispatch Switchboard"| D["sbv::seal_result"]
    D -->|"Shared C ABI"| E["symphony-sbv-sdk"]
```
Sources: [`tools/qxctl/internal/knowledgeengine/sbv.go:16-21`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go#L16-L21), [`modules/sbv-engine/CMakeLists.txt:43-46`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L43-L46), [`modules/sbv-engine/src/result.cpp:147-151`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L147-L151)

---

## 3.1 Engine Architecture: dispatch, result sealing, experiments

The source layout (`src/`) implements a modular dispatch switchboard that routes requests across diverse simulation tasks—ranging from simple event replay and markout evaluation to combinatorial joint distribution composition (`[modules/sbv-engine/CMakeLists.txt:38]`). Results are structured, validated against strict cryptographic boundaries, and sealed via `seal_result` (`[modules/sbv-engine/src/result.cpp:147-151]`).

Atomic result publication uses exclusive file staging and `linkat` operations (`[modules/sbv-engine/src/result.cpp:73-107]`). Readers observe either a fully synchronized output or no artifact at all, preventing partial JSON writes. Complex research pipelines utilize experiment trial graphs (`[modules/sbv-engine/src/experiment.cpp:73-160]`) managed through wide rational arithmetic and strict operation profiles (`[modules/sbv-engine/SPEC.md:10-31]`).

### Diagram: Experiment Trial Graph and Atomic Publication Pipeline
```mermaid
graph TD
    F["experiment_body"] -->|"Plan Validation"| G["experiment-plan.json"]
    G -->|"Trial Verification"| H["consumer::InputRows"]
    H -->|"Exclusive Staging"| I["create_file"]
    I -->|"linkat Publication"| J["result.json"]
```
Sources: [`modules/sbv-engine/src/experiment.cpp:73-154`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L73-L154), [`modules/sbv-engine/src/result.cpp:57-107`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L57-L107), [`modules/sbv-engine/SPEC.md:10-31`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L10-L31)

For detailed technical coverage, see [Engine Architecture: dispatch, result sealing, experiments](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Engine-Architecture-dispatch-result-sealing-experiments).

Sources: [`modules/sbv-engine/src/result.cpp:57-151`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L57-L151), [`modules/sbv-engine/src/experiment.cpp:73-160`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L73-L160), [`modules/sbv-engine/SPEC.md:10-31`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L10-L31)

---

## 3.2 Datasets, Partitioned Results, and Resource Admission

SBV ingests Databento binary data format (`DBN`) and Market By Order (`MBO`) feeds through high-performance ingestion layers (`[modules/sbv-engine/SPEC.md:7]`). Datasets can be memory-mapped for zero-copy parsing during large-scale historical backtests.

Partitioned results organize outputs into bundle directories and paged structures (`[modules/sbv-engine/INSTALL.md:48-50]`), bypassing single-file JSON constraints for massive simulation sweeps. Resource admission parameters—such as `memory_budget_bytes`, `max_source_bytes`, and worker thread pools—are strictly bounded per request to prevent host resource exhaustion (`[modules/sbv-engine/schemas/v1/admin.schema.json:141-201]`).

For detailed technical coverage, see [Datasets, Partitioned Results, and Resource Admission](https://github.com/QuanuX/Symphony/wiki/DeepWiki-Datasets-Partitioned-Results-and-Resource-Admission).

Sources: [`modules/sbv-engine/SPEC.md:5-8`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L5-L8), [`modules/sbv-engine/schemas/v1/admin.schema.json:141-201`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json#L141-L201), [`modules/sbv-engine/INSTALL.md:48-50`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md?plain=1#L48-L50)

---

## 3.3 SBV Clients, Schemas and Qualification

Command validation and payload generation rely on `OWNER-INTERFACE.json` alongside auto-generated bindings like `tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go` (`[tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:1-56]`). The Go client library (`libraries/sbv-go`) interfaces cleanly with the native binary and shared SDK.

Administrative templates (`[modules/sbv-engine/schemas/v1/admin.templates.json:1-46]`) define valid inputs for every supported vector operation. Launch boundary scripts (`tests/sbv-launch-boundary/run.sh`) and qualification frameworks verify IPC isolation, signal propagation, and version integrity across M2/M3 build pipelines (`[modules/sbv-engine/INSTALL.md:58-66]`, `[modules/sbv-engine/FEATURES.md:80-90]`).

For detailed technical coverage, see [SBV Clients, Schemas and Qualification](https://github.com/QuanuX/Symphony/wiki/DeepWiki-SBV-Clients-Schemas-and-Qualification).

Sources: [`tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:1-56`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L1-L56), [`modules/sbv-engine/schemas/v1/admin.templates.json:1-46`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json#L1-L46), [`modules/sbv-engine/INSTALL.md:52-66`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md?plain=1#L52-L66), [`modules/sbv-engine/FEATURES.md:80-90`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md?plain=1#L80-L90)
