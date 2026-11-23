<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# SNV Node Engines and Observers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/snv/VALIDATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md)
- [modules/snv-local-observer/INSTALL.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/snv-local-observer/INSTALL.md)
- [modules/srrapiv-runtime-cpp/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/FEATURES.md)
- [modules/srrapiv-runtime-cpp/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/SPEC.md)
- [modules/srrapiv-runtime-cpp/VERIFICATION.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/VERIFICATION.md)
- [modules/srrapiv-runtime-cpp/src/runtime.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/src/runtime.cpp)
- [modules/srrapiv-runtime-cpp/tests/runtime_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/srrapiv-runtime-cpp/tests/runtime_test.cpp)
- [tests/snv-qualification/README.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/README.md)
- [tests/snv-qualification/qualification.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go)
- [tests/snv-qualification/qualification_test.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification_test.go)
- [tests/snv-qualification/qualify.cmake](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualify.cmake)
- [tests/snv-qualification/run.sh](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh)
- [tests/snv-qualification/sdk-consumer/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt)
- [tests/snv-qualification/sdk-consumer/consumer.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp)

</details>



## Purpose and Scope

The Node Vector (`SNV`) subsystem provides sovereign infrastructure tracking for physical Node identity, local resource inventories, cluster memberships, name assignments, and runtime observation. This page details the architectural design and implementation of the SNV component family: five discrete semantic engines (`sniv-engine`, `snrv-engine`, `sciv-engine`, `scnv-engine`, and `snv-engine`), the native diagnostic collector (`snv-local-observer`), the shared C++ finite-process mechanics library (`snv-common-cpp`), and the integrated qualification harness (`tests/snv-qualification/`).

Sources: [knowledge/snv/VALIDATION.md:1-17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L1-L17), [tests/snv-qualification/README.md:1-10](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/README.md?plain=1#L1-L10)

---

## 1. The SNV Engine Family and Library Taxonomy

The SNV subsystem splits its domain boundaries into distinct compilation units and packages, built on top of the foundational knowledge vector engine library (`SymphonyKnowledgeVectorEngine`). Every semantic engine targets C++26 and shares neutral mechanics through `snv-common-cpp`.

| Package / Module | Semantic Domain | C++ Namespace / Target | Role |
| --- | --- | --- | --- |
| `sniv-engine` | Physical Node Identity | `Symphony::Sniv` | Physical node identity, materiality evidence, and participation transitions. |
| `snrv-engine` | Supplied Local Resources | `Symphony::Snrv` | Local resource inventories, qualified remote attachments, and typed resource transitions. |
| `sciv-engine` | Cluster Fabric Connectivity | `Symphony::Sciv` | Membership intent, temporal observations, and independently evidenced bus connectivity. |
| `scnv-engine` | Name Association & Scope | `Symphony::Scnv` | Assigned SNV names, declared scope, temporal association, and explicit ambiguity tracking. |
| `snv-engine` | Parent Reducer & Replay | `Symphony::Snv` | Original owner replay, typed relationship projection, portable evidence, and pure selected-view proposals. |
| `snv-common-cpp` | Neutral Mechanics | `Symphony::SnvCommon` | Finite-process dispatch mechanics, shared strict parsing, and installed process resources. |
| `snv-local-observer` | Native Node Diagnostics | `Symphony::Snv::LocalObserver` | Process-local capture of host proc/sysfs metrics with strict fallback policies. |

Sources: [knowledge/snv/VALIDATION.md:7-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L7-L16), [tests/snv-qualification/sdk-consumer/CMakeLists.txt:4-6](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt#L4-L6)

### Diagram: SNV Engine Taxonomy and SDK Dependencies

```mermaid
graph TD
  subgraph "Natural Language Space"
    ParentNode["Parent Node Reducer"]
    Identity["Physical Identity Engine"]
    Resources["Local Resources Engine"]
    Clusters["Cluster Fabric Engine"]
    Names["Name Association Engine"]
    Observer["Local Observer"]
  end

  subgraph "Code Entity Space"
    SnvTarget["Symphony::Snv (modules/snv-engine)"]
    SnivTarget["Symphony::Sniv (modules/sniv-engine)"]
    SnrvTarget["Symphony::Snrv (modules/snrv-engine)"]
    ScivTarget["Symphony::Sciv (modules/sciv-engine)"]
    ScnvTarget["Symphony::Scnv (modules/scnv-engine)"]
    ObserverTarget["Symphony::SnvLocalObserver (modules/snv-local-observer)"]
    CommonTarget["Symphony::SnvCommon (libraries/snv-common-cpp)"]
  end

  ParentNode --> SnvTarget
  Identity --> SnivTarget
  Resources --> SnrvTarget
  Clusters --> ScivTarget
  Names --> ScnvTarget
  Observer --> ObserverTarget

  SnvTarget --> CommonTarget
  SnivTarget --> CommonTarget
  SnrvTarget --> CommonTarget
  ScivTarget --> CommonTarget
  ScnvTarget --> CommonTarget
  ObserverTarget --> CommonTarget
```
Sources: [tests/snv-qualification/sdk-consumer/CMakeLists.txt:3-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt#L3-L16), [knowledge/snv/VALIDATION.md:7-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L7-L16)

---

## 2. Architecture of Semantic Reducers

Each child engine (`sniv`, `snrv`, `sciv`, `scnv`) exposes a uniform handler interface processing JSON operational payloads within strict resource limits. The parent engine (`snv-engine`) aggregates these records, providing orchestration, evidence bundle validation, and replay functionality.

### Core Handlers and Replay Execution

As implemented in the independent consumers and parent orchestrators, execution relies on map dispatches pointing to the engine handler functions:

```cpp
using Handler = Json(*)(std::string_view, const Json&, std::int64_t);
const std::map<std::string, Handler> owners{
  {"sniv", s::sniv::handle},
  {"snrv", s::snrv::handle},
  {"sciv", s::sciv::handle},
  {"scnv", s::scnv::handle}
};
```
*   **Artifact Processing**: When replaying bundles (`snv_inspect`), artifacts are extracted, verified for exact identity (`owner` and `owner_version == "0.1.0-dev"`), and processed through their respective handlers [tests/snv-qualification/sdk-consumer/consumer.cpp:38-44](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp#L38-L44).
*   **Parent Replay**: The parent reducer `s::snv::handle` processes the aggregate bundle after validating child artifacts, ensuring strict conformance without fabricating authorization or bypassing STAV auditing [tests/snv-qualification/sdk-consumer/consumer.cpp:46-47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp#L46-L47), [knowledge/snv/VALIDATION.md:24-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L24-L25).

Sources: [tests/snv-qualification/sdk-consumer/consumer.cpp:35-47](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp#L35-L47), [knowledge/snv/VALIDATION.md:16-25](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/snv/VALIDATION.md?plain=1#L16-L25)

---

## 3. `snv-local-observer` and Native Host Metrics

The `snv-local-observer` module gathers local system telemetry (such as CPU present/online states, available memory, and boot IDs) for Linux and macOS environments.

### The `SourceReader` Abstraction and Field Validation

Collection is structured around an extensible reader interface:

```cpp
struct Reader final : o::SourceReader {
  bool refreshed = false;
  o::Platform platform() const override { return {true, "synthetic", "synthetic"}; }
  o::ReadResult read(o::Source source, std::size_t, std::int64_t) override;
};
```
*   **Field Status Rules**: Captured fields carry distinct statuses (`observed`, `unavailable`, `permission_denied`, `unsupported_source`, `too_large`, `io_error`, `malformed`) [tests/snv-qualification/qualification.go:150-154](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go#L150-L154).
*   **Invariance Constraints**: Unseen or denied fields must remain `null` and cannot be converted to numerical zeros or fabricated values [tests/snv-qualification/qualification.go:156-162](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go#L156-L162).
*   **Platform Guardrails**: On Linux, captures must reflect actual system telemetry paths when executed natively; on macOS, the native observer must report itself as `unavailable` with zero observed fields [tests/snv-qualification/qualification.go:177-184](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go#L177-L184).

### Diagram: Local Observer Collection and Validation Flow

```mermaid
graph TD
  subgraph "Natural Language Space"
    StartCollect["Initiate Local Observation"]
    ReaderFn["SourceReader Implementation"]
    FieldEval["Field Status Evaluation"]
    ReflectCheck["Refresh Invariance Check"]
  end

  subgraph "Code Entity Space"
    CollectFn["o::collect (modules/snv-local-observer)"]
    VirtualRead["SourceReader::read (consumer.cpp)"]
    StatusSwitch["observer() Status Switch (qualification.go)"]
    AssertBound["Assertion & Invariance Verification"]
  end

  StartCollect --> CollectFn
  CollectFn --> VirtualRead
  VirtualRead --> FieldEval
  FieldEval --> StatusSwitch
  StatusSwitch --> ReflectCheck
  ReflectCheck --> AssertBound
```
Sources: [tests/snv-qualification/sdk-consumer/consumer.cpp:18-30](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/consumer.cpp#L18-L30), [tests/snv-qualification/qualification.go:116-197](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification.go#L116-L197)

---

## 4. SNV Qualification Harness

The qualification harness (`tests/snv-qualification/`) validates an installed prefix, checks cryptographic receipts, compiles isolated C++ SDK consumers, replays records via `qxctl`, and executes boundary failure tests.

### Harness Execution Sequence

1.  **Environment Check & Host Logging**: `run.sh` initializes a private work directory (`$work`), exports strict sandbox limits (`GOWORK=off`, `GOAUTH=off`), captures host info (`logs/host-info.log`), and verifies the Go toolchain [tests/snv-qualification/run.sh:21-55](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh#L21-L55).
2.  **CMake Driver Dispatch**: Invokes `qualify.cmake` against the installed prefix and executable `qxctl` path [tests/snv-qualification/run.sh:56-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh#L56-L57).
3.  **SDK Consumer Compilation**: Builds `sdk-consumer/consumer.cpp` linking strictly against the independent installed CMake targets (`Symphony::Sniv`, `Symphony::Snrv`, `Symphony::Sciv`, `Symphony::Scnv`, `Symphony::Snv`, `Symphony::SnvLocalObserver`) [tests/snv-qualification/sdk-consumer/CMakeLists.txt:15-16](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt#L15-L16).
4.  **Evidence and Boundary Tests**: Evaluates negative cases (such as altered field statuses, injected unauthorized identities, or missing parent records) using `qualification.go` and `qualification_test.go` [tests/snv-qualification/qualification_test.go:8-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification_test.go#L8-L53).

Sources: [tests/snv-qualification/run.sh:18-57](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/run.sh#L18-L57), [tests/snv-qualification/sdk-consumer/CMakeLists.txt:15-17](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/sdk-consumer/CMakeLists.txt#L15-L17), [tests/snv-qualification/qualification_test.go:8-53](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tests/snv-qualification/qualification_test.go#L8-L53)
