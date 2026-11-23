<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SBV Clients, Schemas and Qualification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cmake/SbvInterface.generated.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SbvInterface.generated.cmake)
- [knowledge/sbv/VALIDATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md)
- [libraries/sbv-go/IMPLEMENTATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md)
- [libraries/sbv-go/MANIFEST.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/MANIFEST.md)
- [libraries/sbv-go/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/README.md)
- [libraries/sbv-go/client.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go)
- [libraries/sbv-go/client_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client_test.go)
- [modules/sbv-engine/FOLLOW-ON.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md)
- [modules/sbv-engine/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md)
- [modules/sbv-engine/OWNER-INTERFACE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/OWNER-INTERFACE.json)
- [modules/sbv-engine/include/symphony/sbv/sbv.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/include/symphony/sbv/sbv.hpp)
- [modules/sbv-engine/tests/feedback_fixture.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/feedback_fixture.cpp)
- [tests/sbv-launch-boundary/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/CMakeLists.txt)
- [tests/sbv-launch-boundary/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/README.md)
- [tests/sbv-launch-boundary/fixture.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/fixture.cpp)
- [tests/sbv-launch-boundary/main.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/main.go)
- [tests/sbv-launch-boundary/main_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/main_test.go)
- [tests/sbv-launch-boundary/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/run.sh)
- [tools/qxctl/internal/knowledgeengine/sbv_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_test.go)

</details>



This page documents the administrative and client interfaces, generated schema assets, Go client library (`libraries/sbv-go`), launch boundary testing harnesses, and release qualification records for the Simulation and Backtest Engine (`sbv-engine`).

---

## 1. Owner Interfaces, Schemas, and Generated Targets

The native simulation engine exposes a declarative administration contract defined by `OWNER-INTERFACE.json` and compiled into build-system targets via generated CMake configurations. 

The engine manifest (`modules/sbv-engine/OWNER-INTERFACE.json`) declares the active release version (`0.33.0-dev`), all supported native operations (e.g., `capabilities`, `run`, `compose`, `evaluate`, `dataset_load`, `job_create`), and strict contract versions for inputs and outputs [modules/sbv-engine/OWNER-INTERFACE.json:1-58](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/OWNER-INTERFACE.json#L1-L58). Contract versions follow the `symphony.sbv.<operation>-input.v1` and `symphony.sbv.<operation>.v1` naming taxonomy [modules/sbv-engine/OWNER-INTERFACE.json:62-157](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/OWNER-INTERFACE.json#L62-L157).

The build integration exposes these schema assets through `cmake/SbvInterface.generated.cmake`, which enumerates absolute paths to administrative schemas, templates, result specifications, pointer streams, and partitioned result definitions [cmake/SbvInterface.generated.cmake:1-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SbvInterface.generated.cmake#L1-L11).

```mermaid
graph TD
    A["OWNER-INTERFACE.json"] -->|Codegen| B["SbvInterface.generated.cmake"]
    B --> C["admin.schema.json"]
    B --> D["admin.templates.json"]
    B --> E["result.schema.json"]
    B --> F["partitioned-result.schema.json"]
    
    subgraph C++ Native Engine
        G["symphony::sbv::dispatch"]
        H["symphony::sbv::seal_result"]
        I["symphony::sbv::validate_result"]
    end
    
    C --> G
    E --> H
    H --> I
```
*Diagram 1: Schema and Owner Interface Dependency Topology*

Sources: [`modules/sbv-engine/OWNER-INTERFACE.json`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/OWNER-INTERFACE.json), [`cmake/SbvInterface.generated.cmake`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/cmake/SbvInterface.generated.cmake), [`modules/sbv-engine/include/symphony/sbv/sbv.hpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/include/symphony/sbv/sbv.hpp)

---

## 2. The Go Client Library (`libraries/sbv-go`)

The `libraries/sbv-go` module provides an experimental Go client (`v0.1.7-dev`) that transports exact requests through an explicitly selected, SHA256-pinned `qxctl` binary [libraries/sbv-go/client.go:22-40](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L22-L40). C++ native code owns all scientific calculation and admission; the Go adapter implements zero domain logic, dataset management, or publication policy [libraries/sbv-go/client.go:1-4](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L1-L4).

### Configuration and Security Validation
The `sbv.New` constructor enforces strict structural constraints on the client configuration [libraries/sbv-go/client.go:48-66](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L48-L66):
* `Executable`, `Prefix`, `WorkDir`, and `RequestDir` must be absolute, clean paths [libraries/sbv-go/client.go:52-56](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L52-L56).
* `RequestDir` must exist, be a directory, and enforce private permission bits (`0077` mask check) [libraries/sbv-go/client.go:57-60](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L57-L60).
* The executable file's SHA-256 hash must precisely match `ExecutableSHA256` [libraries/sbv-go/client.go:73-91](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L73-L91).

### Operation Mapping and IPC Execution
The client maps high-level operation names to underlying `qxctl sbv` CLI routes [libraries/sbv-go/client.go:69-106](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L69-L106). Request payloads are serialized into temporary mode-0600 files within `RequestDir` using `os.CreateTemp` and passed via the `--input` flag [libraries/sbv-go/client.go:156-167](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go#L156-L167).

```mermaid
sequenceDiagram
    participant Caller as Go Application
    participant Client as sbv.Client
    participant Temp as RequestDir (Mode-0600)
    participant Qxctl as qxctl Binary
    participant Native as sbs-engine (Native C++)

    Caller->>Client: Invoke(ctx, "evaluate", requestJSON)
    Client->>Client: verifyExecutable() (SHA-256 Check)
    Client->>Temp: os.CreateTemp() + Write(requestJSON)
    Client->>Qxctl: exec.CommandContext(ctx, qxctl, sbv evaluate, --input, tmpPath)
    Qxctl->>Native: IPC / Subprocess Dispatch
    Native-->>Qxctl: JSON Output
    Qxctl-->>Client: Stdout Capture
    Client->>Temp: cleanup() (Remove temp file)
    Client-->>Caller: json.RawMessage (Result)
```
*Diagram 2: `sbv-go` Execution and Transport Flow*

### API Mapping Table

| Go API Method | qxctl-first Mapping | Description |
| --- | --- | --- |
| `Operations`, `Invoke` | Exact 42 `qxctl sbv` native leaves | Caller supplies complete native input; no scientific values are recomputed [libraries/sbv-go/IMPLEMENTATION.md:8-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md?plain=1#L8-L10) |
| `Resource` | `sbv schema`, `sbv template --variant` | Exact installed schema/example; no inferred newest version [libraries/sbv-go/IMPLEMENTATION.md:11-12](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md?plain=1#L11-L12) |
| `Invoke(result_inspect/result_query)` | `sbv result inspect/query` flags | Closed read request fields become exact command-line flags [libraries/sbv-go/IMPLEMENTATION.md:13-14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md?plain=1#L13-L14) |
| `Stream(result_export)` | `sbv result export --format ndjson` | Legacy complete artifact, native inspection, and logical hash verification [libraries/sbv-go/IMPLEMENTATION.md:15-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md?plain=1#L15-L16) |

Sources: [`libraries/sbv-go/client.go`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client.go), [`libraries/sbv-go/IMPLEMENTATION.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/IMPLEMENTATION.md), [`libraries/sbv-go/client_test.go`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/libraries/sbv-go/client_test.go)

---

## 3. Launch Boundary Testing

The installed-process integration gate is driven by `tests/sbv-launch-boundary/run.sh` [modules/sbv-engine/INSTALL.md:58-66](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md?plain=1#L58-L66) and verified within the quantitative job pipeline [modules/sbv-engine/FOLLOW-ON.md:14-15](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L14-L15).

The test runner establishes an isolated controller and adapter process environment using receipt-admitted SBV binaries (`0.33.0-dev`), independently compiled `qxctl` (`0.1.0-dev`), and the SOV stdio adapter (`0.1.0-dev`) [modules/sbv-engine/FOLLOW-ON.md:16-17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L16-L17).

### Launch Boundary Characteristics
* **Same-Host IPC**: Controller and target execute as separate Unix processes under the same UID with private owner-filesystem configuration and pinned execution digests [modules/sbv-engine/FOLLOW-ON.md:17-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L17-L18).
* **Fixture Scope**: Uses a deterministic small-data profile (15 synthetic DBN v3 events, 1,200 bytes, one instrument, two selected signals) to exercise target dispatch, native calculation, journal persistence, and reconciliation [modules/sbv-engine/FOLLOW-ON.md:21-32](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L21-L32).
* **Fault Injection**: Verifies queued/running cancellation, real completed-reply loss, and blocked-worker `SIGKILL` scenarios without corrupting committed receipts [modules/sbv-engine/FOLLOW-ON.md:26-29](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L26-L29).

Sources: [`modules/sbv-engine/INSTALL.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/INSTALL.md), [`modules/sbv-engine/FOLLOW-ON.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md), [`tests/sbv-launch-boundary/run.sh`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/sbv-launch-boundary/run.sh)

---

## 4. M2/M3 Qualification and Validation Doctrine

Engine validation is governed by explicit qualification packets and audit ledgers stored in `knowledge/sbv/VALIDATION.md` and module closeout files.

### Validation Summary (R3.3 Closure)
* **Resource Exits & Gates**: All 18 resource/consumer exits and required R4 acceptance gates pass [knowledge/sbv/VALIDATION.md:3-5](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L3-L5). Of 96 original test cases, 91 pass within recorded profiles; five advanced positive capabilities remain deferred [knowledge/sbv/VALIDATION.md:8-11](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L8-L11).
* **Concurrency & RAM**: Caller-owned concurrency, optional RAM admission, and no default deadline are supported without an engine-imposed dataset capacity ceiling [knowledge/sbv/VALIDATION.md:13-14](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L13-L14).
* **Mechanical Chain**: The independent 65,537-signal mechanical chain verifies 25 selected scientific arrays through run, model creation, economics results, and composition [knowledge/sbv/VALIDATION.md:29-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L29-L31). Its execution log contains 148,072,342 logical body bytes and 6,291,737 exported value nodes [knowledge/sbv/VALIDATION.md:31-33](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L31-L33).
* **Artifact Integrity**: Qualification packets carry cryptographically verified SHA-256 indices (e.g., ARTIFACTS index `673faafa34821c96c7271bd577d5ec994c544b7018ccea3b753e9290c7beb957`) [knowledge/sbv/VALIDATION.md:58-60](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md?plain=1#L58-L60).

### Follow-On Lanes
The follow-on architecture roadmap tracks future non-MVP capability domains and required completion evidence [modules/sbv-engine/FOLLOW-ON.md:79-87](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md?plain=1#L79-L87):

```mermaid
graph TD
    A["SBV M3 Qualification Base"] --> B["Physical Hosts and WAN"]
    A --> C["Authority Isolation and Access"]
    A --> D["Cluster Resources and Storage"]
    A --> E["Checkpoint and Recovery"]
    A --> F["GPU / Tensor and Data Adapters"]

    B -->|Evidence| B1["Repeat Controller-Target Admission & Loss Tests"]
    C -->|Evidence| C1["Prove Permitted/Denied Scopes & Key Rotations"]
    D -->|Evidence| D1["Measure Correctness Under NUMA / Spill Policies"]
    E -->|Evidence| E1["Verify Resumed State vs Uninterrupted Provenance"]
    F -->|Evidence| F1["Zero-Copy Buffer Lifetime & Fence Tests"]
```
*Diagram 3: Follow-On Roadmap Lanes and Evidence Gates*

Sources: [`knowledge/sbv/VALIDATION.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sbv/VALIDATION.md), [`modules/sbv-engine/FOLLOW-ON.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FOLLOW-ON.md)
