<!-- Generated from QuanuX/Symphony DeepWiki. Edit the source documentation for lasting changes. -->

# Datasets, Partitioned Results, and Resource Admission

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [knowledge/sclv/CHANGELOG.md](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/knowledge/sclv/CHANGELOG.md)
- [modules/sav-engine/tests/sav_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sav-engine/tests/sav_test.cpp)
- [modules/sbv-engine/tests/dataset_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/dataset_test.cpp)
- [modules/sbv-engine/tests/economics_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/economics_test.cpp)
- [modules/sbv-engine/tests/evaluate_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/evaluate_partitioned_test.cpp)
- [modules/sbv-engine/tests/execution_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/execution_partitioned_test.cpp)
- [modules/sbv-engine/tests/experiment_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/experiment_partitioned_test.cpp)
- [modules/sbv-engine/tests/models_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/models_test.cpp)
- [modules/sbv-engine/tests/planning_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/planning_test.cpp)
- [modules/sbv-engine/tests/provider_integration_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/provider_integration_test.cpp)
- [modules/sbv-engine/tests/research_partitioned_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp)
- [modules/sbv-engine/tests/research_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp)
- [modules/sbv-engine/tests/resource_admission_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/resource_admission_test.cpp)
- [modules/sbv-engine/tests/select_view_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/select_view_test.cpp)
- [modules/sbv-engine/tests/source_dataset_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp)
- [modules/sbv-engine/tests/split_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/split_test.cpp)
- [modules/sev-engine/tests/sev_test.cpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sev-engine/tests/sev_test.cpp)
- [tools/authoring-cpp/scv_interface.hpp](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/authoring-cpp/scv_interface.hpp)
- [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go)

</details>



## Purpose and Scope

This page details the implementation of Databento Binary Encoding (DBN) and Market By Order (MBO) ingestion, memory-mapped datasets, partitioned result bundles and pages, and resource admission/thread budgeting within the Symphony Simulation and Backtest Engine (`modules/sbv-engine`) and its administrative Go bindings (`tools/qxctl/internal/knowledgeengine/sbv_partitioned.go`).

---

## 1. DBN and MBO Dataset Ingestion & Inspection

The simulation engine ingests high-frequency market data formatted as Databento Binary Encoding (`.dbn`) files containing MBO (Market By Order) records [modules/sbv-engine/tests/source_dataset_test.cpp:70-82](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L70-L82). Dataset loading supports pageable residency, explicit memory budgeting, and dataset bounds verification [modules/sbv-engine/tests/source_dataset_test.cpp:107-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L107-L160).

### Dataset Loading Flow
Datasets can be loaded directly from file paths or via resident instance lifecycles (`dataset_load`, `dataset_release`, `dataset_inspect`). The core function `load_dataset` parses raw byte streams, inspects MBO metadata headers, validates sequence acknowledgements, and enforces strict dataset limits [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:53-68](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L53-L68).

```mermaid
graph TD
    A["Raw DBN File (.dbn)"] --> B["FileView::inspect_dataset"]
    B --> C["source_retain / dataset_load"]
    C --> D["load_dataset Implementation"]
    D --> E["MBO Event Buffer Allocation"]
    D --> F["Dataset Limits Verification"]
    
    style A fill:#fff,stroke:#000,stroke-width:1px
    style B fill:#fff,stroke:#000,stroke-width:1px
    style C fill:#fff,stroke:#000,stroke-width:1px
    style D fill:#fff,stroke:#000,stroke-width:1px
    style E fill:#fff,stroke:#000,stroke-width:1px
    style F fill:#fff,stroke:#000,stroke-width:1px
```
*Diagram 1: DBN/MBO Dataset Loading and Ingestion Pipeline (`load_dataset`, `dataset_load`, `FileView::inspect_dataset`)*

**Sources:** [`modules/sbv-engine/tests/source_dataset_test.cpp:70-160`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L70-L160), [`tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:53-68`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L53-L68)

### Dataset Constraints & Limits
When loading datasets, callers may impose strict limits to protect memory and processing allocations [modules/sbv-engine/tests/source_dataset_test.cpp:131-160](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L131-L160). The validation bounds include:
- `max_source_bytes`: Maximum allowed raw input byte size.
- `max_source_events`: Maximum number of parsed MBO events.
- `max_metadata_bytes`: Bound on header and descriptor metadata size.
- `memory_budget_bytes`: Explicit threshold for combined buffer allocation.

---

## 2. Partitioned Result Bundles and Pages

For large-scale research sweeps, backtests, and experiment trials, SBV produces partitioned result bundles rather than monolithic JSON outputs [modules/sbv-engine/tests/experiment_partitioned_test.cpp:88-118](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/experiment_partitioned_test.cpp#L88-L118). Partitioned results separate output bundles from temporary workspaces and utilize page-based indexing [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:20-51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L20-L51).

### Partitioned Output Structure
A partitioned output specification declares:
- `kind`: Set to `"partitioned"`.
- `bundle_path`: Directory destination for sealed result shards.
- `workspace_path`: Isolated scratch directory during active generation (must be strictly disjoint from `bundle_path`) [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:43-51](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L43-L51).
- `write_options`: Parameters including `page_bytes` and `index_fanout` [modules/sbv-engine/tests/experiment_partitioned_test.cpp:88-94](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/experiment_partitioned_test.cpp#L88-L94).
- `scratch_read_options`: Options governing `max_page_bytes` and `cache_bytes` during subsequent analysis [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:23-41](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L23-L41).

```mermaid
graph TD
    A["Result Generation Request"] --> B["partitioned_result / spool"]
    B --> C["Workspace Directory (.workspace_path)"]
    C --> D["Page Sealing & Index Fanout"]
    D --> E["Bundle Directory (.bundle_path)"]
    E --> F["ResultReader / select_node"]
    
    style A fill:#fff,stroke:#000,stroke-width:1px
    style B fill:#fff,stroke:#000,stroke-width:1px
    style C fill:#fff,stroke:#000,stroke-width:1px
    style D fill:#fff,stroke:#000,stroke-width:1px
    style E fill:#fff,stroke:#000,stroke-width:1px
    style F fill:#fff,stroke:#000,stroke-width:1px
```
*Diagram 2: Partitioned Result Generation and Reading Lifecycle (`partitioned_result`, `ResultReader`, `scratch_read_options`)*

**Sources:** [`tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:20-51`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L20-L51), [`modules/sbv-engine/tests/experiment_partitioned_test.cpp:88-118`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/experiment_partitioned_test.cpp#L88-L118), [`modules/sbv-engine/tests/research_partitioned_test.cpp:43-74`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp#L43-L74)

### Result Reader and Spooling
The engine provides `result_store::ResultReader` to traverse partitioned outputs without loading entire datasets into memory [modules/sbv-engine/tests/evaluate_partitioned_test.cpp:147-151](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/evaluate_partitioned_test.cpp#L147-L151). Spooling utilities allow incremental row appending during generation [modules/sbv-engine/tests/research_partitioned_test.cpp:162-169](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp#L162-L169).

| Component | Class / Symbol | Responsibility |
| :--- | :--- | :--- |
| **Spooling** | `d::PartitionedOutput` / `spool` | Incremental writing of records to workspace storage |
| **Reading** | `s::result_store::ResultReader` | Traversing manifest references, page caches, and node values |
| **Verification** | `reader.verify_closure()` | Validating cryptographic integrity of partitioned result trees |

**Sources:** [`modules/sbv-engine/tests/evaluate_partitioned_test.cpp:147-151`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/evaluate_partitioned_test.cpp#L147-L151), [`modules/sbv-engine/tests/research_partitioned_test.cpp:162-169`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_partitioned_test.cpp#L162-L169)

---

## 3. Resource Admission, Budgets, and Thread Control

SBV operations enforce rigorous resource governance parameters across parallel runs, resampling jobs, and experiment trials [modules/sbv-engine/tests/research_test.cpp:61-124](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp#L61-L124).

### Budget Parameters
Operations accept explicit bounds for concurrency and memory usage:
- `workers`: Desired concurrency level (verified against actual worker allocation in result metrics) [modules/sbv-engine/tests/research_test.cpp:90-93](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp#L90-L93).
- `cache_bytes`: Memory pool size allocated for cached pages [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:31](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L31).
- `idle_timeout_ms`: Resident instance timeout before reclamation [modules/sbv-engine/tests/source_dataset_test.cpp:115](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L115).
- `worker_budget` / `max_concurrent_jobs`: Global throttling limits enforced by resident hosts [modules/sbv-engine/tests/source_dataset_test.cpp:113-114](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L113-L114).

**Sources:** [`modules/sbv-engine/tests/research_test.cpp:61-124`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/research_test.cpp#L61-L124), [`modules/sbv-engine/tests/source_dataset_test.cpp:107-116`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/modules/sbv-engine/tests/source_dataset_test.cpp#L107-L116)

---

## 4. Validation and Preflight Workflows (`qxctl` Integration)

Administrative tooling in Go (`tools/qxctl/internal/knowledgeengine/sbv_partitioned.go`) implements preflight verification for partitioned operations before dispatching payloads to the native C++ engine [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:110-200](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L110-L200).

### Preflight Protocol Validation
The `sbvPartitionedRequestPreflight` function checks operation payloads against protocol versions (e.g., `symphony.sbv.run-input.v1`, `symphony.sbv.evaluate-input.v1`) and ensures output specifications conform to the partitioned schema rules [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:110-127](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L110-L127). Supported producer operations include:
- `run`, `generate_census`, `evaluate`, `economics`, `compose_economics`, `result_select`, `analyze`, `resample`, `split`, `book`, `liquidity`, `queue_scenarios`, `account_simulate`, `allocation_economics`, `fit`, `predict`, `compare`, `research_history`, `experiment` [tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:12-18](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L12-L18).

**Sources:** [`tools/qxctl/internal/knowledgeengine/sbv_partitioned.go:12-200`](https://github.com/QuanuX/Symphony/blob/1033d7c8c06d812724ae99dcf91030638c710cad/tools/qxctl/internal/knowledgeengine/sbv_partitioned.go#L12-L200)
