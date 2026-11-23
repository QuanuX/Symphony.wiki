<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Engine Architecture: dispatch, result sealing, experiments

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/FEATURE-ADMINISTRATION-PROFILE.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/FEATURE-ADMINISTRATION-PROFILE.json)
- [knowledge/ssfv/REGISTRY.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/ssfv/REGISTRY.md)
- [modules/sbv-engine/CMakeLists.txt](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt)
- [modules/sbv-engine/FEATURES.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/FEATURES.md)
- [modules/sbv-engine/SPEC.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md)
- [modules/sbv-engine/schemas/v1/admin.schema.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json)
- [modules/sbv-engine/schemas/v1/admin.templates.json](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json)
- [modules/sbv-engine/src/experiment.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp)
- [modules/sbv-engine/src/interface.generated.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/interface.generated.hpp)
- [modules/sbv-engine/src/operation_profiles.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/operation_profiles.hpp)
- [modules/sbv-engine/src/result.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp)
- [tools/qxctl/internal/knowledgeengine/sbv.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv.go)
- [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go)

</details>



## Purpose and Scope
This section details the internal architecture of the C++26 Simulation and Backtest Engine (`modules/sbv-engine`), focusing on its source directory layout (`src/`), dispatch switchboard, input descriptors, result sealing mechanics (`seal_result`), atomic file publication, experiment trial graphs, operation profiles, and exact rational arithmetic.

---

## 1. Source Layout and Component Architecture (`src/`)

The `sbv-engine` source layout organizes computations, IO boundaries, model execution, and verification into modular compilation units defined in `modules/sbv-engine/CMakeLists.txt` [modules/sbv-engine/CMakeLists.txt:38-46](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L38-L46). The engine provides three primary targets: the static library `sbv`, the standalone executable `symphony-sbv` (`src/main.cpp`), and the shared dynamic SDK library `symphony-sbv-sdk` (`src/sdk.cpp`).

| Compilation Unit / Path | Primary Responsibility |
|-------------------------|------------------------|
| `modules/sbv-engine/src/main.cpp` [modules/sbv-engine/CMakeLists.txt:43](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L43) | Standalone entry point, stdin/stdout request frame loop, and process supervision. |
| `modules/sbv-engine/src/sdk.cpp` [modules/sbv-engine/CMakeLists.txt:45](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L45) | Installed C/C++ ABI bindings (`symphony-sbv-sdk`). |
| `modules/sbv-engine/src/result.cpp` [modules/sbv-engine/src/result.cpp:1-170](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L1-L170) | Result sealing (`seal_result`), structural validation, and atomic staging/publication. |
| `modules/sbv-engine/src/experiment.cpp` [modules/sbv-engine/src/experiment.cpp:1-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L1-L160) | Experiment trial graph orchestration, plan revisions, and dependency resolution. |
| `modules/sbv-engine/src/run.cpp` / `run_partitioned.cpp` [modules/sbv-engine/CMakeLists.txt:38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L38) | Core simulation execution and partitioned dataset run pipelines. |
| `modules/sbv-engine/src/compose.cpp` / `compose_joint.cpp` [modules/sbv-engine/CMakeLists.txt:38](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt#L38) | Probability distribution composition and joint path calculus. |

Sources: [`modules/sbv-engine/CMakeLists.txt`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/CMakeLists.txt), [`modules/sbv-engine/src/result.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp), [`modules/sbv-engine/src/experiment.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp).

---

## 2. Dispatch Switchboard and Operation Profiles

The engine exposes a closed vocabulary of administration and operational commands validated against `admin.schema.json` [modules/sbv-engine/schemas/v1/admin.schema.json:1-213](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json#L1-L213) and registered via `sbv_interface_generated.go` [tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go:7-56](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go#L7-L56). Each incoming request carries a `protocol` string identifying its target operation.

The dispatch switchboard maps these incoming control frames to specific handlers. Through `qxctl sbv capabilities`, the engine exposes an `operation_profiles` matrix defining independent read/write capabilities, working memory scopes, and resource bounds for operations such as `run`, `evaluate`, `economics`, `compose_economics`, `experiment`, and `result_select` [modules/sbv-engine/SPEC.md:9-31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L9-L31).

```mermaid
graph TD
    sub5["Client Request (qxctl / SDK)"] -->|"symphony-sbv"| sub6["Dispatch Switchboard"]
    sub6 -->|"symphony.sbv.run.v1"| sub7["src/run.cpp"]
    sub6 -->|"symphony.sbv.experiment.v1"| sub8["src/experiment.cpp"]
    sub6 -->|"symphony.sbv.compose.v1"| sub9["src/compose.cpp"]
    sub6 -->|"symphony.sbv.capabilities.v1"| sub10["Operation Profiles Matrix"]
```
*Figure 1: SBV Dispatch Switchboard Bridge from Control Request to C++ Execution Units.*

Sources: [`tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_interface_generated.go), [`modules/sbv-engine/schemas/v1/admin.schema.json`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.schema.json), [`modules/sbv-engine/SPEC.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md).

---

## 3. Result Sealing and Atomic Publication

Result sealing and publication are implemented in `modules/sbv-engine/src/result.cpp` [modules/sbv-engine/src/result.cpp:1-151](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L1-L151). To guarantee that readers never observe partially written or corrupt JSON artifacts, the engine employs an exclusive staging and link-based publication protocol.

### Sealing Mechanics (`seal_result`)
Before persistence, computed result structures pass through `seal_result(Json r)` [modules/sbv-engine/src/result.cpp:147-151](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L147-L151). This function strips any existing `content_sha256` property, computes a fresh lowercase hexadecimal SHA-256 digest over the canonical JSON dump of the entire object, and attaches it as `content_sha256`:

```cpp
Json seal_result(Json r) {
  r.erase("content_sha256");
  r["content_sha256"] = e::sha256_hex(r.dump());
  return r;
}
```
[modules/sbv-engine/src/result.cpp:147-151](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L147-L151)

### Atomic Staging and Linkat Publication (`create_file`)
The `create_file` routine ensures atomic replacement semantics without race conditions:
1. **Exclusive Temporary File Creation**: A unique temporary file (`.sbv-<pid>-<hash>.tmp`) is opened inside the target directory with `O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC` and mode `0600` [modules/sbv-engine/src/result.cpp:75-79](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L75-L79).
2. **Buffering & Synchronization**: The serialized JSON bytes are written in chunks, followed by an explicit `::fsync(file.n)` [modules/sbv-engine/src/result.cpp:82-91](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L82-L91).
3. **Atomic Linkat Publication**: The temporary file is linked to its final destination name via `::linkat(dir.n, temp.c_str(), dir.n, leaf.c_str(), 0)` [modules/sbv-engine/src/result.cpp:93](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L93). Because `linkat` is atomic on POSIX filesystems, concurrent readers either see the complete file or no file at all.
4. **Cleanup**: The temporary file handle is unlinked (`::unlinkat`) [modules/sbv-engine/src/result.cpp:96](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L96) and parent directory metadata is synchronized (`::fsync(dir.n)`) [modules/sbv-engine/src/result.cpp:97](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp#L97).

Sources: [`modules/sbv-engine/src/result.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/result.cpp).

---

## 4. Experiment Trial Graphs and Execution

Experiment orchestration (`modules/sbv-engine/src/experiment.cpp`) manages parameterized batch trials, execution dependency graphs, stable ready waves, and revision histories [modules/sbv-engine/src/experiment.cpp:73-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L73-L160).

```mermaid
graph TD
    sub11["experiment_body"] -->|"Validate ID & Workers"| sub12["directory()"]
    sub12 -->|"Load Prior Plan / Revision"| sub13["verify() / Load Trials"]
    sub13 -->|"Construct Trial Dependency Graph"| sub14["Execute Ready Waves"]
    sub14 -->|"Seal & Persist Plan Results"| sub15["save()"]
```
*Figure 2: Experiment Trial Execution and Plan Reconciliation Flow.*

Key structural guarantees in `experiment.cpp`:
- **Bounded Experiment IDs**: Experiment IDs must match strict alphanumeric and hyphens/underscores constraints (max 80 characters) [modules/sbv-engine/src/experiment.cpp:65-71](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L65-L71).
- **Revision Chain Integrity**: Evolving experiment plans require a valid `revision` index and matching `previous_plan_sha256` digest verifying lineage continuity [modules/sbv-engine/src/experiment.cpp:119-134](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L119-L134).
- **Referenced Trials Verification**: Referenced trial inputs are verified against immutable dataset digests using exact cryptographic assertions [modules/sbv-engine/src/experiment.cpp:135-154](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp#L135-L154).

Sources: [`modules/sbv-engine/src/experiment.cpp`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/src/experiment.cpp).

---

## 5. Wide Rational Math and Numerical Determinism

The SBV engine avoids floating-point nondeterminism in financial calculations, distributions, and economic compositions by utilizing exact wide rational arithmetic.
- **Representation**: Probabilities, returns, weights, and markouts are stored as explicit integer numerator/denominator pairs (e.g., `probability_numerator`, `probability_denominator`) [modules/sbv-engine/schemas/v1/admin.templates.json:59-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json#L59-L68).
- **Overflow Checks**: Combinatorial and economic composition steps (`src/compose.cpp`, `src/compose_economics.cpp`) enforce exact rational bounds, rejecting overflows explicitly without silent approximation or numeric fallback [modules/sbv-engine/SPEC.md:20](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md?plain=1#L20).

Sources: [`modules/sbv-engine/SPEC.md`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/SPEC.md), [`modules/sbv-engine/schemas/v1/admin.templates.json`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/schemas/v1/admin.templates.json).
